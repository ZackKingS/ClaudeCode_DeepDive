# 模块二：架构设计精要

## 第6课：Feature Flag 与条件编译

**课时长度**：约45分钟

### 一、Feature Flag 概述（10分钟）

#### 1.1 什么是 Feature Flag？

Feature Flag（功能开关）是一种技术，允许你动态开启或关闭功能，而无需重新部署代码。

```
传统模式：
代码 ──────► 构建 ──────► 测试 ──────► 部署

Feature Flag 模式：
代码 ──────► 构建 ──────► 测试 ──────► 部署 ──────► 运行时控制
                                      │
                                      ▼
                                   [Flag ON/OFF]
```

#### 1.2 Feature Flag 的价值

**【关键】Feature Flag 的四大价值**

| 价值 | 说明 | 示例 |
|-----|------|-----|
| **降低风险** | 新功能可以渐进式发布 | A/B 测试 |
| **快速回滚** | 问题功能可立即关闭 | 紧急开关 |
| **灵活发布** | 功能可以随时开启/关闭 | 灰度发布 |
| **持续交付** | 代码始终可部署 | Trunk-based |

#### 1.3 Feature Flag 的类型

```
Feature Flag 类型：

┌─────────────────────────────────────────┐
│ 1. 静态 Feature Flag                    │
│    构建时决定，运行时不可改变             │
│    (CCB 使用的方式)                     │
├─────────────────────────────────────────┤
│ 2. 动态 Feature Flag                    │
│    运行时可动态切换                      │
│    (需要远程配置)                        │
├─────────────────────────────────────────┤
│ 3. 实验性 Feature Flag                  │
│    用于 A/B 测试                        │
├─────────────────────────────────────────┤
│ 4. 权限 Feature Flag                    │
│    基于用户角色控制功能可见性             │
└─────────────────────────────────────────┘
```

---

### 二、构建时 DCE 策略（15分钟）

#### 2.1 什么是 DCE？

**DCE（Dead Code Elimination）**：死代码消除，是编译器优化的一种，去除永远不会执行的代码。

```
DCE 示例：

// 原始代码
if (false) {
  console.log('This will never run')  // 永远不执行
}
console.log('Always runs')

// DCE 后
console.log('Always runs')
```

#### 2.2 CCB 的 DCE 实现

**CCB 使用 `bun:bundle` 的 `feature()` API 实现构建时 DCE**

```typescript
// src/features.ts
import { feature } from 'bun:bundle'

// 定义所有功能
export const FEATURES = {
  VOICE_MODE: 'VOICE_MODE',
  TOKEN_BUDGET: 'TOKEN_BUDGET',
  ULTRAPLAN: 'ULTRAPLAN',
  DAEMON: 'DAEMON',
  FORK_SUBAGENT: 'FORK_SUBAGENT',
} as const

// 使用 feature() 检查
export function isFeatureEnabled(featureName: string): boolean {
  return feature(featureName)
}
```

**在代码中使用**：

```typescript
// src/cli.tsx

// 如果 VOICE_MODE 功能未启用，整个代码块都会被消除
if (feature(FEATURES.VOICE_MODE)) {
  const { VoiceProvider } = await import('../context/voice.js')
  // 只有启用了 VOICE_MODE，这段代码才会被包含
}

// 构建配置
// build.config.js
export default {
  features: {
    VOICE_MODE: true,
    TOKEN_BUDGET: true,
    DAEMON: false,
  }
}
```

#### 2.3 构建产物对比

**启用所有功能时的构建**：

```bash
$ bun build src/cli.tsx --outdir=dist --all

dist/
├── cli.js           # 包含所有功能
└── size: 2.5MB
```

**启用特定功能时的构建**：

```bash
$ bun build src/cli.tsx --outdir=dist \
  --feature:VOICE_MODE=false \
  --feature:DAEMON=false

dist/
├── cli.js           # 不包含 voice 和 daemon 代码
└── size: 1.8MB     # 减少了 700KB
```

#### 2.4 条件编译的优势

**【关键】CCB 条件编译的优势**

| 优势 | 说明 |
|-----|------|
| **产物最小化** | 不需要的功能代码完全不进入产物 |
| **启动速度** | 更少的代码 = 更快的启动 |
| **安全性** | 敏感功能可以完全不编译 |
| **维护性** | 同一代码库支持多种配置 |

---

### 三、CCB Feature Flag 实现（15分钟）

#### 3.1 Feature 定义

```typescript
// src/features.ts

export const FEATURES = {
  // 语音模式
  VOICE_MODE: 'VOICE_MODE',

  // Token 预算控制
  TOKEN_BUDGET: 'TOKEN_BUDGET',

  // 高级计划功能
  ULTRAPLAN: 'ULTRAPLAN',

  // 后台守护进程
  DAEMON: 'DAEMON',

  // Fork 子 Agent
  FORK_SUBAGENT: 'FORK_SUBAGENT',

  // 穷鬼模式（限制资源使用）
  POOR: 'POOR',

  // 远程触发器
  AGENT_TRIGGERS_REMOTE: 'AGENT_TRIGGERS_REMOTE',
} as const

export type FeatureName = typeof FEATURES[keyof typeof FEATURES]
```

#### 3.2 Feature 的使用模式

**模式一：条件导入**：

```typescript
// 只有启用 VOICE_MODE 才导入语音模块
if (feature('VOICE_MODE')) {
  const { VoiceProvider } = await import('../context/voice.js')
  const voice = new VoiceProvider(config)
  // ...
}
```

**模式二：条件执行**：

```typescript
// 只有启用 TOKEN_BUDGET 才检查预算
if (feature('TOKEN_BUDGET')) {
  const budget = await getBudget(config)
  if (exceedsBudget(budget, usage)) {
    throw new BudgetExceededError()
  }
}
```

**模式三：条件编译整个模块**：

```typescript
// src/daemon/daemon.ts
// 只有启用 DAEMON 才编译此模块

import { feature } from 'bun:bundle'

if (!feature('DAEMON')) {
  throw new Error('DAEMON feature is not enabled')
}

export class Daemon {
  // daemon 实现
}
```

#### 3.3 默认 Feature 配置

```typescript
// build/defaults.ts

export const DEFAULT_FEATURES: Record<FeatureName, boolean> = {
  VOICE_MODE: false,       // 默认关闭
  TOKEN_BUDGET: true,       // 默认开启
  ULTRAPLAN: false,         // 默认关闭
  DAEMON: false,            // 默认关闭
  FORK_SUBAGENT: true,      // 默认开启
  POOR: false,              // 默认关闭
  AGENT_TRIGGERS_REMOTE: false,
}
```

#### 3.4 Feature 编译流程

```
┌─────────────────────────────────────────────────────────────┐
│                    Feature 编译流程                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. 定义 Features                                           │
│     FEATURES = { VOICE_MODE, DAEMON, ... }                  │
│                                                             │
│  2. 配置默认状态                                             │
│     DEFAULT_FEATURES = { VOICE_MODE: false, ... }          │
│                                                             │
│  3. 构建时指定                                               │
│     bun build --feature:VOICE_MODE=true                     │
│                                                             │
│  4. Bun 编译器处理                                           │
│     feature('VOICE_MODE') → true/false (常量)              │
│                                                             │
│  5. DCE 消除死代码                                          │
│     if (false) { ... } → 完全消除                           │
│                                                             │
│  6. 生成优化产物                                            │
│     不包含未启用功能的代码                                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

### 四、企业级应用场景（5分钟）

#### 4.1 A/B 测试

```typescript
// 根据 feature flag 分组用户
function getFeatureGroup(userId: string, feature: string): 'A' | 'B' {
  const hash = hashString(`${userId}:${feature}`)
  return hash % 2 === 0 ? 'A' : 'B'
}

// A/B 测试示例
async function handleRequest(req: Request) {
  const group = getFeatureGroup(req.userId, 'new_ui')

  if (group === 'A') {
    return renderOldUI(req)
  } else {
    return renderNewUI(req)  // 新 UI
  }
}
```

#### 4.2 灰度发布

```typescript
// 灰度百分比
async function isFeatureEnabledForUser(
  feature: string,
  userId: string,
  percentage: number
): Promise<boolean> {
  // 基于用户 ID 确定哈希，确保一致性
  const hash = hashString(`${feature}:${userId}`)
  const bucket = hash % 100

  return bucket < percentage
}

// 灰度发布示例
async function rollout(feature: string, percentage: number) {
  const users = await getAllUsers()

  for (const user of users) {
    if (await isFeatureEnabledForUser(feature, user.id, percentage)) {
      await enableFeatureForUser(feature, user.id)
    }
  }
}
```

#### 4.3 快速回滚

```typescript
// 紧急回滚
async function rollback(feature: string) {
  // 1. 立即关闭功能
  await configService.set(`features.${feature}`, false)

  // 2. 通知相关服务
  await eventBus.emit('feature_disabled', { feature })

  // 3. 记录审计日志
  await auditLog.record({
    action: 'FEATURE_ROLLBACK',
    feature,
    timestamp: Date.now(),
    operator: getCurrentUser()
  })
}
```

---

### 五、本课小结

#### 5.1 关键概念

```
┌─────────────────────────────────────┐
│           第6课 关键概念              │
├─────────────────────────────────────┤
│ ✅ Feature Flag 定义与类型            │
│ ✅ 构建时 DCE 原理                   │
│ ✅ bun:bundle feature() API          │
│ ✅ 条件编译的优势                    │
│ ✅ 企业级应用场景                    │
└─────────────────────────────────────┘
```

#### 5.2 CCB Feature 总结

```
┌─────────────────────────────────────┐
│         CCB Feature 系统             │
├─────────────────────────────────────┤
│                                     │
│  定义 → 配置 → 编译 → DCE           │
│    │         │         │           │
│    ▼         ▼         ▼           │
│  FEATURES  defaults  feature()      │
│                           │         │
│                           ▼         │
│                       if (false)    │
│                           │         │
│                           ▼         │
│                       代码消除       │
│                                     │
└─────────────────────────────────────┘
```

#### 5.3 下节预告

**模块二完成**

**下一模块：查询引擎深度剖析**
- QueryEngine 核心架构
- 查询循环实现原理
- 多层次上下文压缩

---

*模块二完成*
