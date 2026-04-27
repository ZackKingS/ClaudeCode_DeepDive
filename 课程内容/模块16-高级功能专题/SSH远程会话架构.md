# 模块十六：高级功能专题

## 第62课：SSH 远程会话架构

**课时长度**：约50分钟

---

### 一、SSH 远程连接管理（15分钟）

#### 1.1 为什么需要 SSH 支持？

**Claude Code 的 SSH 功能允许 AI Agent 直接操作远程服务器**，这在以下场景中非常关键：

- 远程服务器维护
- 云环境部署
- 无法直接访问的开发环境
- 分布式团队协作

```
┌─────────────────┐     SSH 连接      ┌──────────────────┐
│  Claude Code    │ ◄──────────────►  │  远程服务器      │
│  (本地终端)     │                    │                  │
│                 │   加密通道         │  - 代码仓库      │
│  AI Agent       │                    │  - 容器环境      │
│  BashTool       │                    │  - 云服务        │
│  FileReadTool   │                    │  - 数据库        │
└─────────────────┘                    └──────────────────┘
```

**【关键】SSH 集成的本质**：将远程服务器的文件系统和 Shell 能力透明地桥接到本地 Agent 的工具系统中。

#### 1.2 SSH 命令体系

```typescript
// src/commands/ssh/ 中的命令
program
  .command('ssh')
  .description('通过 SSH 连接到远程环境')
  .argument('<host>', '远程主机地址（user@host）')
  .option('-p, --port <port>', 'SSH 端口', '22')
  .option('-i, --identity <file>', '私钥文件')
  .option('--password', '使用密码认证')
  .action(async (host, options) => {
    const session = await SSHSession.create(host, options)
    await startAgentSession(session)
  })
```

---

### 二、SSH 会话生命周期（15分钟）

#### 2.1 会话状态

```
会话生命周期:

  ┌─────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
  │  CONNECT │──►│ AUTH     │──►│ READY    │──►│ CLOSED   │
  │  (连接)  │   │ (认证)   │   │ (就绪)   │   │ (关闭)   │
  └─────────┘   └──────────┘   └──────────┘   └──────────┘
       │              │              │
       │ 连接失败      │ 认证失败      │ 断开连接
       ▼              ▼              ▼
   ┌─────────┐   ┌──────────┐   ┌──────────┐
   │  ERROR  │   │  ERROR   │   │  CLOSED  │
   └─────────┘   └──────────┘   └──────────┘
```

#### 2.2 SSH 会话管理器

```typescript
class SSHManager {
  private sessions: Map<string, SSHSession> = new Map()

  async createConnection(config: SSHConfig): Promise<SSHSession> {
    const session = new SSHSession(config)

    // 事件监听
    session.on('error', (err) => {
      console.error(`SSH 错误 (${config.host}):`, err.message)
    })

    session.on('close', () => {
      this.sessions.delete(session.id)
    })

    // 建立连接
    await session.connect()
    this.sessions.set(session.id, session)

    return session
  }

  async closeSession(sessionId: string) {
    const session = this.sessions.get(sessionId)
    if (session) {
      await session.close()
      this.sessions.delete(sessionId)
    }
  }

  getSession(sessionId: string): SSHSession | undefined {
    return this.sessions.get(sessionId)
  }

  // 获取所有活跃会话
  getActiveSessions(): SSHSession[] {
    return Array.from(this.sessions.values())
      .filter(s => s.status === 'ready')
  }
}
```

#### 2.3 SSH 传输封装

```typescript
class SSHSession {
  private client: SSHClient
  private sftpChannel: SFTPChannel | null = null
  private shellChannel: ShellChannel | null = null

  async connect() {
    this.client = new SSHClient()

    // 配置认证
    const config = {
      host: this.config.host,
      port: this.config.port || 22,
      username: this.config.username,
      // 优先使用私钥，其次密码
      privateKey: this.config.identity
        ? await fs.readFile(this.config.identity)
        : undefined,
      password: this.config.password,
      // 主机密钥验证
      hostHash: 'sha256',
      hostVerifier: this.verifyHostKey.bind(this)
    }

    await this.client.connect(config)
    this.status = 'ready'
  }

  // 执行远程命令
  async execCommand(command: string): Promise<CommandResult> {
    const result = await this.client.exec(command)
    return {
      stdout: result.stdout,
      stderr: result.stderr,
      exitCode: result.code
    }
  }

  // 读取远程文件
  async readFile(remotePath: string): Promise<string> {
    if (!this.sftpChannel) {
      this.sftpChannel = await this.client.sftp()
    }
    const data = await this.sftpChannel.readFile(remotePath)
    return data.toString()
  }

  // 写入远程文件
  async writeFile(remotePath: string, content: string): Promise<void> {
    if (!this.sftpChannel) {
      this.sftpChannel = await this.client.sftp()
    }
    await this.sftpChannel.writeFile(remotePath, content)
  }

  async close() {
    this.shellChannel?.close()
    this.sftpChannel?.close()
    this.client.disconnect()
    this.status = 'closed'
  }

  // 主机密钥验证（安全考量）
  private verifyHostKey(hostKey: Buffer): boolean {
    const fingerprint = crypto
      .createHash('sha256')
      .update(hostKey)
      .digest('base64')

    console.log(`主机密钥指纹: SHA256:${fingerprint}`)
    // 首次连接：询问用户是否信任
    // 后续连接：与 known_hosts 比对
    return this.checkKnownHosts(this.config.host, fingerprint)
  }
}
```

---

### 三、远程工具桥接（12分钟）

#### 3.1 工具执行路由

**SSH 会话的关键设计：将本地工具的执行路由到远程服务器**：

```typescript
// 远程环境中的工具执行
class RemoteToolExecutor {
  constructor(private session: SSHSession) {}

  // 远程执行 Bash 命令
  async execBash(command: string): Promise<ToolResult> {
    const result = await this.session.execCommand(command)
    return {
      stdout: result.stdout,
      stderr: result.stderr,
      exitCode: result.exitCode
    }
  }

  // 远程读取文件
  async execFileRead(path: string): Promise<ToolResult> {
    // 路径转换为远程路径
    const remotePath = this.toRemotePath(path)
    const content = await this.session.readFile(remotePath)
    return { content }
  }

  // 远程文件编辑
  async execFileEdit(path: string, edits: Edit[]): Promise<ToolResult> {
    // 1. 读取远程文件
    const remotePath = this.toRemotePath(path)
    let content = await this.session.readFile(remotePath)

    // 2. 应用编辑
    for (const edit of edits) {
      content = applyEdit(content, edit)
    }

    // 3. 写回远程
    await this.session.writeFile(remotePath, content)
    return { success: true }
  }

  // 路径转换：本地路径 → 远程路径
  private toRemotePath(localPath: string): string {
    // 如果配置了远程工作目录映射
    if (this.config.remoteRoot) {
      return localPath.replace(this.config.localRoot, this.config.remoteRoot)
    }
    return localPath
  }
}
```

#### 3.2 Prompt 中的远程上下文

**当 Agent 通过 SSH 连接时，系统 Prompt 会注入远程环境信息**：

```typescript
function buildSSHContext(session: SSHSession): string {
  return `
你当前通过 SSH 连接到远程服务器:
  主机: ${session.config.host}${session.config.port !== 22 ? `:${session.config.port}` : ''}
  用户: ${session.config.username}
  远程目录: ${session.remoteCwd}
  操作系统: ${session.remoteOS}
  IP 地址: ${session.remoteIP}

所有 Bash 命令、文件操作都在远程服务器上执行。
路径以远程服务器为准。`
}
```

---

### 四、安全与最佳实践（8分钟）

#### 4.1 安全考量

```
SSH 安全策略
├── 主机密钥验证
│   ├── 首次连接：提示用户验证指纹
│   └── 后续连接：known_hosts 自动比对
├── 认证方式优先级
│   ├── 私钥认证（推荐）
│   ├── SSH Agent 转发
│   └── 密码认证（最后选择）
├── 会话隔离
│   ├── 每个 SSH 连接独立会话
│   └── 会话结束时清理所有资源
└── 权限控制
    ├── 远程命令同样受权限规则约束
    └── 敏感操作需用户确认
```

#### 4.2 断开重连

```typescript
class ReconnectingSSHSession {
  private maxRetries = 3
  private retryDelay = 1000

  async executeWithRetry<T>(
    operation: () => Promise<T>,
    context: string
  ): Promise<T> {
    for (let attempt = 1; attempt <= this.maxRetries; attempt++) {
      try {
        return await operation()
      } catch (e) {
        if (!isConnectionError(e) || attempt === this.maxRetries) {
          throw e
        }

        console.warn(
          `SSH 操作失败 (${context}), ` +
          `第 ${attempt} 次重试...`
        )

        // 尝试重连
        await this.reconnect()
        await sleep(this.retryDelay * attempt)
      }
    }
    throw new Error('Max retries exceeded')
  }

  private async reconnect() {
    try {
      await this.close()
      await this.connect()
      console.log('SSH 重连成功')
    } catch {
      console.error('SSH 重连失败')
    }
  }
}
```

---

## 课后练习

1. 使用 `claude ssh user@host` 连接到远程服务器
2. 在 SSH 会话中执行文件读取和命令操作
3. 理解主机密钥验证的工作原理

## 延伸阅读

- SSH 协议详解 (RFC 4251-4254)
- SSH 密钥管理与安全最佳实践
- SFTP 协议实现
