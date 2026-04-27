# 模块二：架构设计精要

## 第7课：CLI 入口与传输层设计

**课时长度**：约50分钟

---

### 一、多 Entrypoint 架构（15分钟）

#### 1.1 为什么需要多个 Entrypoint？

**Claude Code 不是只有一个入口，而是面向多种场景设计了多个入口点。**

```
┌──────────────────────────────────────────────────────────────────────┐
│                       Entrypoint 架构总览                              │
│                                                                      │
│  src/entrypoints/                                                    │
│  ├── cli.tsx          ← 主 CLI 入口（默认）                            │
│  ├── init.ts          ← 首次初始化入口                                  │
│  ├── mcp.ts           ← MCP Server 独立入口                            │
│  ├── agentSdkTypes.ts ← Agent SDK 类型定义（SDK 模式）                  │
│  ├── sdk/             ← Agent SDK 入口                                │
│  └── sandboxTypes.ts  ← 沙箱模式类型                                    │
└──────────────────────────────────────────────────────────────────────┘
```

**【关键】多 Entrypoint 的设计是为了**：
- **职责分离**：CLI、SDK、MCP 各自独立
- **快速路径**：高频操作跳过完整初始化
- **按需加载**：避免不必要的模块加载开销

#### 1.2 cli.tsx：主入口的实现

`src/entrypoints/cli.tsx`（约 323 行）是真正的主入口。其 `main()` 函数采用**优先级链**模式处理不同的启动参数：

```typescript
// 抽象后的 main() 逻辑
async function main() {
  // 1. 快速路径 —— 零模块加载
  if (args['--version'] || args['-v']) { printVersion(); return }
  if (args['--dump-system-prompt']) { dumpSystemPrompt(); return }

  // 2. 独立 MCP Server 模式
  if (args['--claude-in-chrome-mcp']) { startChromeMCP(); return }
  if (args['--computer-use-mcp']) { startComputerUseMCP(); return }

  // 3. Daemon 后台进程模式（feature-gated）
  if (args['--daemon-worker']) { startDaemonWorker(args['--daemon-worker']); return }

  // 4. 远程控制 / Bridge 模式（feature-gated）
  if (args['remote-control'] || args['rc']) { startRemoteControl(); return }
  if (args['bridge']) { startBridgeMode(); return }

  // 5. 后台会话管理
  if (args['ps']) { listProcesses(); return }
  if (args['attach']) { attachToSession(); return }

  // 6. 默认路径：加载完整 CLI
  await loadMainCLI()
}
```

**快速路径的价值**：
- `--version`：0 模块加载，直接输出版本号
- `--dump-system-prompt`：仅加载 Prompt 相关模块
- 大多数快速路径在 100ms 内完成

#### 1.3 init.ts：首次初始化

`src/entrypoints/init.ts` 处理首次使用的初始化流程：

```typescript
// 初始化流程
async function initialize() {
  // 1. 遥测同意/拒绝
  await promptTelemetryConsent()

  // 2. 全局配置初始化
  await initGlobalConfig()

  // 3. 可信设备设置
  await setupTrustedDevice()

  // 4. API Key 验证
  await verifyApiKey()
}
```

---

### 二、main.tsx：命令注册与分发（15分钟）

#### 2.1 Commander.js 命令体系

`src/main.tsx`（约 6970 行）是 CLI 的核心定义文件。它使用 Commander.js 注册了大量子命令：

```
claude
├── mcp            ← MCP 管理（serve/add/remove/list...）
├── server         ← 启动服务
├── ssh            ← SSH 远程连接
├── open           ← 在浏览器中打开
├── auth           ← 认证管理
├── plugin         ← 插件管理
├── agents         ← Agent 管理
├── auto-mode      ← 自动模式配置
├── doctor         ← 系统诊断
├── update         ← 自动更新
├── config         ← 配置管理
├── remote-setup   ← 远程设置
├── ...

# 非交互式用法
echo "hello" | claude -p     ← Pipe 模式
claude --model sonnet         ← 指定模型
```

**【关键】Commands 的多层架构**：

```typescript
// commands/ 目录结构（约 110+ 个命令目录/文件）
src/commands/
├── mcp/               ← MCP 管理命令
├── doctor/            ← 诊断命令  
├── config/            ← 配置命令
├── ssh/               ← SSH 命令
├── voice/             ← 语音命令
├── plan/              ← 规划模式
├── fork/              ← 子 Agent 分支
├── buddy/             ← 结对编程
├── peers/             ← 对等连接
├── teleport/          ← 跨设备续传
├── ...
```

#### 2.2 .action() 主处理器

Commander 的主 `.action()` 处理器负责启动前的准备工作：

```typescript
program.action(async () => {
  // 1. 权限初始化
  await setupPermissions()

  // 2. MCP 客户端连接
  await connectMCPClients()

  // 3. 会话恢复检查
  if (hasSavedSession()) {
    await promptSessionResume()
  }

  // 4. 分发到 REPL 或 Headless 模式
  if (isREPLMode()) {
    startREPL()
  } else {
    startHeadless()
  }
})
```

---

### 三、传输层抽象设计（15分钟）

#### 3.1 为什么需要传输层？

**Claude Code 需要在多种 I/O 模式下工作**：

| 模式 | 交互方式 | 适用场景 |
|------|---------|---------|
| REPL (TUI) | 终端全屏交互 | 日常开发 |
| Pipe | stdin/stdout | 脚本、管道 |
| Headless | 无界面 API | SDK 集成 |
| Remote | WebSocket | 远程控制 |
| Bridge | 自定义传输 | Bridge 模式 |

#### 3.2 传输层实现

`src/cli/transports/` 目录实现了多种传输方式：

```
src/cli/transports/
├── Transport.ts              ← 传输层抽象接口
├── WebSocketTransport.ts     ← WebSocket 传输
├── SSETransport.ts           ← Server-Sent Events 传输
├── HybridTransport.ts        ← 混合传输
├── SerialBatchEventUploader.ts ← 串行批处理上传
├── WorkerStateUploader.ts    ← Worker 状态上传
├── ccrClient.ts              ← CCR 客户端
└── transportUtils.ts         ← 工具函数
```

**Transport 接口设计**：

```typescript
// 简化的 Transport 接口
interface Transport {
  // 发送消息
  send(message: OutgoingMessage): Promise<void>

  // 接收消息（回调）
  onMessage(handler: (msg: IncomingMessage) => void): void

  // 连接管理
  connect(): Promise<void>
  disconnect(): Promise<void>

  // 状态
  isConnected(): boolean
}
```

#### 3.3 WebSocket 传输

WebSocket 传输用于远程控制场景：

```typescript
class WebSocketTransport implements Transport {
  private ws: WebSocket | null = null
  private messageHandlers: Set<(msg: IncomingMessage) => void> = new Set()

  async connect(url: string): Promise<void> {
    this.ws = new WebSocket(url)

    this.ws.onmessage = (event) => {
      const msg = JSON.parse(event.data)
      for (const handler of this.messageHandlers) {
        handler(msg)
      }
    }

    // 等待连接就绪
    await new Promise<void>((resolve, reject) => {
      this.ws!.onopen = () => resolve()
      this.ws!.onerror = (e) => reject(e)
    })
  }

  async send(message: OutgoingMessage): Promise<void> {
    this.ws?.send(JSON.stringify(message))
  }

  onMessage(handler: (msg: IncomingMessage) => void): void {
    this.messageHandlers.add(handler)
  }
}
```

---

### 四、Ink 终端渲染引擎（10分钟）

#### 4.1 Ink 框架的工作原理

Claude Code 使用 Ink（React for CLI）来渲染终端用户界面。

**Ink 的核心概念**：

```typescript
// Ink 将 React 组件渲染到终端
import { render, Text, Box } from '@anthropic/ink'

// 终端中的 React 组件
function App() {
  return (
    <Box flexDirection="column">
      <Text color="green">Claude Code</Text>
      <Messages />
      <PromptInput />
    </Box>
  )
}

// render 将虚拟 DOM 输出到终端
render(<App />)
```

#### 4.2 自定义 Ink Fork

CCB 项目 fork 了 Ink 框架，位于 `packages/@ant/ink/`：

```
packages/@ant/ink/
├── src/
│   ├── components/    ← 自定义终端组件
│   ├── core/          ← 核心渲染引擎
│   ├── hooks/         ← React Hooks
│   ├── keybindings/   ← 键绑定系统
│   ├── theme/         ← 主题系统
│   └── utils/         ← 工具函数
```

**自定义 fork 的原因**：
- 支持更复杂的键绑定（Vim 模式）
- 自定义主题系统
- 性能优化（增量渲染）
- 终端尺寸变化处理

#### 4.3 关键 UI 组件

```typescript
// src/components/ 中的关键组件
src/components/
├── App.tsx                    ← Root 组件（AppState、Stats、FpsMetrics 提供者）
├── Messages.tsx               ← 对话消息渲染
├── MessageRow.tsx             ← 单条消息渲染
├── PromptInput/               ← 用户输入处理
├── permissions/               ← 工具权限审批 UI
│   ├── PermissionDialog.tsx
│   ├── PermissionPrompt.tsx
│   └── PermissionRequest.tsx
├── design-system/             ← 复用 UI 组件
│   ├── Dialog.tsx
│   ├── FuzzyPicker.tsx
│   ├── ProgressBar.tsx
│   └── ThemeProvider.tsx
└── Spinner.tsx                ← 加载状态指示器
```

**【关键】Ink 组件和 React 组件一样**：有状态、有生命周期、可组合。核心区别是输出目标是终端而不是 DOM。

---

## 课后练习

1. 尝试在 cli.tsx 中添加一个新的快速路径参数 `--my-mode`
2. 阅读 Transport.ts 接口，理解所有传输类型的共性
3. 在 Ink 中创建一个简单的自定义组件并渲染到终端

## 延伸阅读

- [Ink 官方文档](https://github.com/vadimdemedes/ink)
- Commander.js 命令行框架
- WebSocket 协议详解
