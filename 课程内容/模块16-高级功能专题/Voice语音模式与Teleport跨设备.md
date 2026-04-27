# 第48课：Voice 语音模式与 Teleport 跨设备

**课时长度**：约55分钟

## 一、Voice 语音模式概述（15分钟）

### 1.1 什么是 Push-to-Talk？

**【关键】Voice 模式通过"按键说话"实现语音输入，释放后自动提交**

```
┌─────────────────────────────────────────────────────┐
│  Push-to-Talk 工作流程                               │
├─────────────────────────────────────────────────────┤
│                                                     │
│  按住空格键 ──► 开始录音 ──► 释放空格键 ──► 停止录音 │
│       │                                                 │
│       │                                                 │
│       ▼                                                 │
│  ┌─────────────────────────────────────────────┐    │
│  │           WebSocket 流式传输                    │    │
│  │                                              │    │
│  │  ┌────────┐    ┌────────┐    ┌────────┐ │    │
│  │  │  麦克风 │───►│  编码  │───►│ WS传输 │ │    │
│  │  └────────┘    └────────┘    └────────┘ │    │
│  │                                   │        │    │
│  │                                   ▼        │    │
│  │                              ┌────────┐ │    │
│  │                              │  STT   │ │    │
│  │                              │ 服务器  │ │    │
│  │                              └────────┘ │    │
│  └─────────────────────────────────────────────┘    │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 三层门控机制

```typescript
// src/voice/voiceModeEnabled.ts

/**
 * Full runtime check: auth + GrowthBook kill-switch.
 */
export function isVoiceModeEnabled(): boolean {
  return hasVoiceAuth() && isVoiceGrowthBookEnabled()
}

/**
 * Auth-only check for voice mode.
 * Returns true when the user has a valid Anthropic OAuth token.
 */
export function hasVoiceAuth(): boolean {
  // Voice mode requires Anthropic OAuth
  if (!isAnthropicAuthEnabled()) {
    return false
  }
  const tokens = getClaudeAIOAuthTokens()
  return Boolean(tokens?.accessToken)
}

/**
 * Kill-switch check for voice mode.
 * Returns true unless the GrowthBook flag is flipped off.
 */
export function isVoiceGrowthBookEnabled(): boolean {
  return feature('VOICE_MODE')
    ? !getFeatureValue_CACHED_MAY_BE_STALE('tengu_amber_quartz_disabled', false)
    : false
}
```

**三层门控总结**：

| 层级 | 检查 | 说明 |
|------|------|------|
| **Feature Flag** | `feature('VOICE_MODE')` | 构建时条件编译 |
| **GrowthBook** | `tengu_amber_quartz_disabled` | 运行时killswitch |
| **OAuth Auth** | `getClaudeAIOAuthTokens()` | 用户认证状态 |

---

## 二、WebSocket 流式 STT 实现（20分钟）

### 2.1 语音流服务架构

```typescript
// src/services/voiceStreamSTT.ts

/**
 * Anthropic voice_stream speech-to-text client for push-to-talk.
 *
 * Connects to Anthropic's voice_stream WebSocket endpoint using the same
 * OAuth credentials as Claude Code. The endpoint uses conversation_engine
 * backed models for speech-to-text.
 *
 * Designed for hold-to-talk: hold the keybinding to record,
 * release to stop and submit.
 */

// 回调接口
export type VoiceStreamCallbacks = {
  onTranscript: (text: string, isFinal: boolean) => void
  onError: (error: string, opts?: { fatal?: boolean }) => void
  onClose: () => void
  onReady: (connection: VoiceStreamConnection) => void
}

// 连接接口
export type VoiceStreamConnection = {
  send: (audioChunk: Buffer) => void
  finalize: () => Promise<FinalizeSource>
  close: () => void
  isConnected: () => boolean
}
```

### 2.2 连接建立流程

```typescript
// 连接语音流
export async function connectVoiceStream(
  callbacks: VoiceStreamCallbacks,
  options?: { language?: string; keyterms?: string[] },
): Promise<VoiceStreamConnection | null> {
  // 1. 确保 OAuth token 是最新的
  await checkAndRefreshOAuthTokenIfNeeded()

  const tokens = getClaudeAIOAuthTokens()
  if (!tokens?.accessToken) {
    return null
  }

  // 2. 构建 WebSocket URL
  const wsBaseUrl = process.env.VOICE_STREAM_BASE_URL ||
    getOauthConfig()
      .BASE_API_URL.replace('https://', 'wss://')

  // 3. 设置参数
  const params = new URLSearchParams({
    encoding: 'linear16',
    sample_rate: '16000',
    channels: '1',
    endpointing_ms: '300',
    utterance_end_ms: '1000',
    language: options?.language ?? 'en',
  })

  // 4. 建立 WebSocket 连接
  const ws = new WebSocket(
    `${wsBaseUrl}${VOICE_STREAM_PATH}?${params}`,
    {
      headers: {
        Authorization: `Bearer ${tokens.accessToken}`,
        'User-Agent': getUserAgent(),
      },
    }
  )

  // ... 消息处理逻辑
}
```

### 2.3 音频格式与参数

| 参数 | 值 | 说明 |
|------|-----|------|
| **encoding** | linear16 | PCM 16位线性编码 |
| **sample_rate** | 16000 | 16kHz采样率 |
| **channels** | 1 | 单声道 |
| **endpointing_ms** | 300 | 端点检测阈值 |
| **utterance_end_ms** | 1000 | 语句结束静默时长 |

### 2.4 消息协议

```typescript
// 服务端消息类型
type VoiceStreamTranscriptText = {
  type: 'TranscriptText'
  data: string  // 转录文本
}

type VoiceStreamTranscriptEndpoint = {
  type: 'TranscriptEndpoint'  // 语句结束标记
}

type VoiceStreamTranscriptError = {
  type: 'TranscriptError'
  error_code?: string
  description?: string
}

// 客户端消息
const KEEPALIVE_MSG = '{"type":"KeepAlive"}'
const CLOSE_STREAM_MSG = '{"type":"CloseStream"}'
```

---

## 三、语音状态管理（10分钟）

### 3.1 语音状态定义

```typescript
// src/context/voice.tsx

export type VoiceState = {
  voiceState: 'idle' | 'recording' | 'processing'
  voiceError: string | null
  voiceInterimTranscript: string  // 中间转录结果
  voiceAudioLevels: number[]     // 音频电平
  voiceWarmingUp: boolean        // 是否正在预热
}

const DEFAULT_STATE: VoiceState = {
  voiceState: 'idle',
  voiceError: null,
  voiceInterimTranscript: '',
  voiceAudioLevels: [],
  voiceWarmingUp: false,
}
```

### 3.2 状态转换

```
┌─────────────────────────────────────────────────────┐
│  语音状态转换图                                        │
├─────────────────────────────────────────────────────┤
│                                                     │
│       ┌────────────────────────────────────┐      │
│       │              idle                   │      │
│       │     (等待用户按下空格键)              │      │
│       └──────────────┬─────────────────────┘      │
│                      │ keydown                     │
│                      ▼                             │
│       ┌────────────────────────────────────┐      │
│       │           recording                 │◄─────┐│
│       │        (正在录音)                    │      ││
│       │                                     │      ││
│       │  voiceState='recording'            │      ││
│       │  voiceInterimTranscript 实时更新    │      ││
│       │  voiceAudioLevels 显示音量          │      ││
│       └──────────────┬─────────────────────┘      ││
│                      │ keyup                      ││
│                      ▼                            ││
│       ┌────────────────────────────────────┐      ││
│       │          processing                 │──────┘│
│       │        (处理中)                      │  重置│
│       └──────────────┬─────────────────────┘      │
│                      │ 完成                         │
│                      ▼                             │
│              返回 idle                             │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 四、Teleport 跨设备会话概述（10分钟）

### 4.1 Teleport 核心功能

**【关键】Teleport 允许跨设备恢复 Claude Code 会话**

```
┌─────────────────────────────────────────────────────┐
│  Teleport 使用场景                                    │
├─────────────────────────────────────────────────────┤
│                                                     │
│  设备 A（笔记本）                                    │
│  ┌─────────────────────────────────────────────┐   │
│  │ $ claude                                    │   │
│  │ > 正在开发一个电商项目...                    │   │
│  │ > 完成了用户认证模块                         │   │
│  │                                             │   │
│  │ $ /teleport                                 │   │
│  │ Session ID: abc123                          │   │
│  └─────────────────────────────────────────────┘   │
│                        │                             │
│                        │ 设备切换                     │
│                        ▼                             │
│  设备 B（台式机）                                    │
│  ┌─────────────────────────────────────────────┐   │
│  │ $ claude --teleport abc123                  │   │
│  │ > 正在开发一个电商项目...                    │   │
│  │ > 完成了用户认证模块                         │   │
│  │                                             │   │
│  │ > 继续之前的开发...                          │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 4.2 核心文件结构

```typescript
// 核心模块路径
src/utils/teleport/
├── api.ts                  // Teleport API 封装
├── environments.ts         // 环境配置
├── environmentSelection.ts  // 环境选择 UI
├── gitBundle.ts           // Git Bundle 处理
└── oauth/client.ts        // OAuth 认证

// React 组件
src/hooks/
├── useTeleportResume.tsx   // 会话恢复钩子
└── useRemoteSession.ts     // 远程会话钩子

src/components/
├── TeleportStash.tsx           // 暂存组件
├── TeleportResumeWrapper.tsx   // 恢复包装器
├── TeleportRepoMismatchDialog.tsx  // 仓库不匹配对话框
├── TeleportProgress.tsx         // 进度显示
└── TeleportError.tsx           // 错误处理
```

### 4.3 两种同步模式

| 模式 | 说明 | 适用场景 |
|------|------|---------|
| **Git Clone** | 通过 Git 仓库同步代码状态 | 有网络连接 |
| **Git Bundle** | 生成 .bundle 文件传输 | 离线环境 |

---

## 五、Git 状态同步（不完整，仅概述）

Teleport 支持通过 Git Bundle 模式同步代码状态：

```typescript
// 简化示例
async function syncWithGitBundle(sessionId: string) {
  // 1. 在源设备创建 bundle
  const bundle = await createGitBundle(cwd)
  
  // 2. 上传到远程服务
  await uploadBundle(sessionId, bundle)
  
  // 3. 在目标设备下载并应用
  await applyGitBundle(sessionId, cwd)
}
```

---

## 本课小结

```
┌─────────────────────────────────────┐
│      第48课 关键概念                 │
├─────────────────────────────────────┤
│ ✅ Push-to-Talk 实现原理            │
│ ✅ 三层门控机制（Feature+GB+OAuth）│
│ ✅ WebSocket 流式 STT 协议         │
│ ✅ 音频参数与消息格式               │
│ ✅ 语音状态管理                     │
│ ✅ Teleport 跨设备会话             │
└─────────────────────────────────────┘
```

---

## 课后思考

1. **语音延迟**：Push-to-Talk 的延迟主要来自哪里？如何优化？
2. **认证要求**：为什么语音模式需要 OAuth 而非 API Key？
3. **中间转录**：voiceInterimTranscript 的用户体验价值是什么？
4. **Teleport 安全性**：跨设备会话如何保证数据安全？
