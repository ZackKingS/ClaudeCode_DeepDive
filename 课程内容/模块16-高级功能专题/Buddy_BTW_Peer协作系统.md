# 模块十六：高级功能专题

## 第65课：Buddy/BTW/Peer 协作系统

**课时长度**：约55分钟

---

### 一、协作系统总览（10分钟）

#### 1.1 为什么需要协作？

**Claude Code 的协作系统允许 AI Agent 与用户之间、多个 Agent 之间实现实时协作**，这是从"单人工具"到"团队平台"的关键能力。

```
协作系统全景:

┌─────────────────────────────────────────────────────┐
│                    协作模式                            │
│                                                       │
│  Buddy ─── 实时结对编程                               │
│  │   AI 与用户共同编辑同一文件                         │
│  │   实时同步光标位置和编辑操作                         │
│                                                       │
│  BTW ───── 上下文传递（By The Way）                   │
│  │   用户在与 AI 对话时补充额外的上下文                 │
│  │   "顺带提一下，这个 API 的鉴权方式改了"             │
│                                                       │
│  Peer ──── 多会话共享与桥接                           │
│       AI 实例之间共享上下文                            │
│       tee 模式：一个输入，多个输出                      │
└─────────────────────────────────────────────────────┘
```

**【关键】三个系统服务不同场景**：
- **Buddy** = 人与 AI 实时协作
- **BTW** = 对话中的轻量级上下文注入
- **Peer** = 多 Agent/多会话之间的连接

---

### 二、Buddy：实时结对编程（18分钟）

#### 2.1 Buddy 模式的工作原理

**Buddy 模式让 AI 像一个结对编程伙伴一样**：

```
Buddy 会话流程:

  ┌──────────┐    ┌──────────┐    ┌──────────┐
  │ 开启会话  │──►│  同步编辑  │──►│ 关闭会话  │
  └──────────┘   └──────────┘   └──────────┘
       │               │              │
  用户启动 Buddy     AI 实时观察     AI 停止跟踪
  指定关注的文件     并提供建议      清理监听器
```

```typescript
// src/commands/buddy/buddy.ts
program
  .command('buddy')
  .description('启动实时结对编程模式')
  .argument('[files...]', '关注的文件路径')
  .option('--watch', '持续监听文件变更')
  .option('--suggest', '自动给出修改建议')
  .action(async (files, options) => {
    const buddy = new BuddySession(files, options)
    await buddy.start()
  })
```

#### 2.2 BuddySession 实现

```typescript
class BuddySession {
  private watcher: FSWatcher | null = null
  private session: AgentSession | null = null
  private focusedFiles: Set<string> = new Set()

  constructor(files: string[], private options: BuddyOptions) {
    this.focusedFiles = new Set(files)
  }

  async start() {
    console.log('🤝 Buddy 模式已启动')
    console.log(`   关注文件: ${Array.from(this.focusedFiles).join(', ')}`)

    // 创建 AI Agent 会话
    this.session = await createAgentSession({
      mode: 'buddy',
      systemPrompt: this.buildBuddyPrompt(),
      tools: ['BashTool', 'FileReadTool', 'FileEditTool', 'GlobTool', 'GrepTool']
    })

    // 启动文件监听
    if (this.options.watch) {
      this.startFileWatching()
    }

    // 进入交互循环
    await this.interactionLoop()
  }

  private buildBuddyPrompt(): string {
    const files = Array.from(this.focusedFiles)
    return `你是结对编程伙伴（Buddy）。你的职责是：
1. 实时观察用户的编辑操作，理解他们的意图
2. 在用户请求时提供建议和代码补全
3. 主动发现潜在问题（如类型错误、逻辑缺陷）
4. 保持沟通简洁自然，像一个真正的结对伙伴

当前关注的文件：${files.join(', ')}

协作原则：
- 不擅自修改代码，只提供建议
- 用户接受建议后再执行修改
- 对复杂变更，先讨论方案再实施`
  }

  // 关注新的文件
  async watchFile(filePath: string) {
    this.focusedFiles.add(filePath)
    this.watcher?.add(filePath)
  }

  // 停止关注文件
  async unwatchFile(filePath: string) {
    this.focusedFiles.delete(filePath)
  }

  async stop() {
    this.watcher?.close()
    await this.session?.stop()
    console.log('🤝 Buddy 模式已结束')
  }
}
```

#### 2.3 文件变更感知

```typescript
class BuddyFileWatcher {
  private debouncedHandler: (path: string) => void

  constructor(private onFileChange: (path: string) => void) {
    // 防抖：保存文件时不会重复触发
    this.debouncedHandler = debounce(this.onFileChange, 2000)
  }

  startWatching(directories: string[]) {
    const watcher = chokidar.watch(directories, {
      ignored: /(^|[\/\\])\../,  // 忽略隐藏文件
      persistent: true,
      ignoreInitial: true
    })

    watcher.on('change', (path) => {
      // 生成文件变更摘要
      this.debouncedHandler(path)
    })

    watcher.on('add', (path) => {
      // 新文件创建通知
      this.debouncedHandler(path)
    })
  }

  async getFileDiff(filePath: string): Promise<string> {
    const { stdout } = await exec(`git diff "${filePath}"`)
    return stdout
  }
}
```

---

### 三、BTW：上下文传递机制（12分钟）

#### 3.1 BTW 的设计意图

**BTW（By The Way）是一种轻量级的上下文注入机制**，允许用户在对话中"顺带"传递额外信息。

```
传统方式:
  用户: "帮我修复这个函数"
  AI:  "哪个函数？"
  用户: "validateEmail 函数"
  AI:  "需要修什么？"
  用户: "正则表达式不对"

BTW 方式:
  用户: "帮我修复 validateEmail 函数的正则表达式
         BTW: 新的需求是支持国际化邮箱，比如 user@münchen.de"
  AI:  "好的，我注意到国际化邮箱需要处理 IDN（国际化域名）..."
```

#### 3.2 BTW 的实现

```typescript
// src/commands/btw/btw.tsx
class BTWProcessor {
  private readonly BTW_PATTERN = /\b(BTW|btw|顺带|补充|对了)\b/i

  // 处理输入，提取 BTW 内容
  processInput(input: string): ProcessedInput {
    const match = input.match(this.BTW_PATTERN)

    if (!match) {
      return { mainRequest: input, btwContext: null }
    }

    const btwIndex = match.index!
    const mainRequest = input.substring(0, btwIndex).trim()
    const btwContent = input.substring(btwIndex).trim()

    return {
      mainRequest,
      btwContext: {
        text: btwContent,
        type: this.classifyBTW(btwContent),
        timestamp: Date.now()
      }
    }
  }

  // 分类 BTW 内容类型
  private classifyBTW(text: string): BTWType {
    if (text.includes('需求') || text.includes('需求变更')) {
      return 'requirement_change'
    }
    if (text.includes('注意') || text.includes('小心')) {
      return 'caution'
    }
    if (text === text) {
      return 'supplementary'
    }
    return 'general'
  }
}

type BTWType = 'requirement_change' | 'caution' | 'supplementary' | 'general'

interface ProcessedInput {
  mainRequest: string
  btwContext: {
    text: string
    type: BTWType
    timestamp: number
  } | null
}
```

#### 3.3 BTW 在 Prompt 中的注入

```typescript
// BTW 上下文注入到系统 Prompt
function buildPromptWithBTW(
  basePrompt: string,
  btwContext?: BTWContext
): string {
  if (!btwContext) return basePrompt

  const btwSection = `
[用户补充信息 — ${formatBTWType(btwContext.type)}]
${btwContext.text}

注意：这是用户"顺带"提供的信息，优先级低于主请求，
但你应该考虑它提供的额外上下文。`

  return basePrompt + btwSection
}
```

---

### 四、Peer：多会话连接（15分钟）

#### 4.1 Peer 系统架构

**Peer 系统允许不同 Agent 会话之间共享信息和上下文**：

```typescript
// src/commands/peers/index.ts
class PeerNetwork {
  private peers: Map<string, PeerSession> = new Map()
  private bridges: Map<string, MessageBridge> = new Map()

  // 创建一个新的 Peer 节点
  async createPeer(name: string): Promise<PeerSession> {
    const session = new PeerSession(name)
    this.peers.set(session.id, session)
    return session
  }

  // 连接两个 Peer
  async bridge(peer1Id: string, peer2Id: string): Promise<MessageBridge> {
    const peer1 = this.peers.get(peer1Id)
    const peer2 = this.peers.get(peer2Id)

    if (!peer1 || !peer2) {
      throw new Error('Peer not found')
    }

    const bridge = new MessageBridge(peer1, peer2)
    this.bridges.set(`${peer1Id}->${peer2Id}`, bridge)

    return bridge
  }

  // 广播消息给所有 Peer
  async broadcast(message: string, excludeId?: string) {
    const promises = Array.from(this.peers.values())
      .filter(p => p.id !== excludeId)
      .map(p => p.send(message))

    await Promise.all(promises)
  }
}

class PeerSession {
  public id: string
  private messageQueue: string[] = []
  private listeners: Set<(msg: string) => void> = new Set()

  constructor(public name: string) {
    this.id = generateId()
  }

  async send(message: string) {
    this.messageQueue.push(message)
    for (const listener of this.listeners) {
      listener(message)
    }
  }

  onMessage(handler: (msg: string) => void) {
    this.listeners.add(handler)
  }

  get pendingMessages(): string[] {
    return [...this.messageQueue]
  }
}
```

#### 4.2 Tee 模式

**Tee 模式：一份输入，多个输出**：

```
Tee 模式:

  用户输入
      │
      ▼
  ┌──────────┐
  │  Splitter │
  └────┬─────┘
       │
   ┌───┼───┬──────────┐
   ▼   ▼   ▼          ▼
 Peer1 Peer2 Peer3    ...
 (bug   (test  (review  (document)
  fix)   writer) er)
```

```typescript
class TeeMode {
  private branches: PeerSession[] = []

  addBranch(session: PeerSession) {
    this.branches.push(session)
  }

  async broadcast(input: string) {
    // 并行发送给所有分支
    await Promise.all(
      this.branches.map(branch =>
        branch.send(input).catch(e =>
          console.warn(`分支 ${branch.name} 发送失败:`, e.message)
        )
      )
    )
  }
}
```

#### 4.3 Pipe IPC 与跨会话通信

```typescript
// Pipe IPC 用于进程间通信
class PipeIPC {
  private pipes: Map<string, MessagePort> = new Map()

  // 创建管道
  createPipe(name: string): MessagePort {
    const { port1, port2 } = new MessageChannel()
    this.pipes.set(name, port1)
    return port2  // 返回另一端给消费者
  }

  // 通过管道路由消息
  route(source: string, target: string, message: any) {
    const pipe = this.pipes.get(`${source}->${target}`)
    if (pipe) {
      pipe.postMessage(message)
    }
  }
}
```

---

### 五、协作模式的最佳实践（5分钟）

#### 5.1 模式选择指南

```
场景                         推荐模式
────────────────────────────────────────────────────
快速查看和修改代码            Buddy（轻量级结对）
需要补充领域知识              BTW（上下文注入）
同时进行多项任务              Peer（多会话分发）
代码审查                      Buddy + Peer
复杂重构需要讨论              Buddy + BTW
自动化工作流                  Peer（Tee 模式）
```

#### 5.2 安全边界

```typescript
// 协作模式中的权限控制
class CollaborationPermissions {
  // Buddy 模式权限
  static buddyPermissions(): PermissionRule[] {
    return [
      { action: 'allow', resource: 'file:read' },
      { action: 'ask', resource: 'file:edit' },
      { action: 'deny', resource: 'network:connect' },
      { action: 'deny', resource: 'shell:execute' },
    ]
  }

  // Peer 桥接权限
  static async validateBridge(from: PeerSession, to: PeerSession) {
    // 检查两个 Peer 是否允许桥接
    if (from.securityLevel !== to.securityLevel) {
      throw new Error('安全级别不匹配，无法桥接')
    }
    return true
  }
}
```

---

## 课后练习

1. 使用 `claude buddy` 启动结对编程模式，体验实时协作
2. 在对话中使用 BTW 语法传递额外上下文
3. 创建两个 Peer 会话并通过桥接实现消息同步

## 延伸阅读

- 结对编程最佳实践
- 事件驱动架构中的消息桥接模式
- Chokidar 文件监听原理
