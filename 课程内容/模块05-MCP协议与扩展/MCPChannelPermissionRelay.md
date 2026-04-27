# 第X课：MCP Channel Permission Relay

**课时长度**：约50分钟

---

## 一、Channel Permission Relay 概述（10分钟）

### 1.1 什么是 Channel Permission Relay？

**Channel Permission Relay 是一种跨渠道的权限传递机制。**

```
┌─────────────────────────────────────────────────────┐
│  权限传递问题                                          │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Claude Code (TUI)     Claude.ai (Web)              │
│       │                        │                    │
│       │  用户授权读取文件        │                    │
│       │ ─────────────────────► │                    │
│       │                        │                    │
│       │  如何在 Web 界面复用     │                    │
│       │  TUI 中的授权状态？      │                    │
│       │                        │                    │
│  问题：跨渠道的权限状态无法共享                      │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 核心概念

```
┌─────────────────────────────────────────────────────┐
│  Channel Permission Relay 原理                         │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. 用户在 TUI 授权某个操作                         │
│         ↓                                            │
│  2. TUI 生成一个短 ID（如 "ABC12"）               │
│         ↓                                            │
│  3. 用户在 Web 界面输入这个 ID                      │
│         ↓                                            │
│  4. Web 验证 ID 有效                               │
│         ↓                                            │
│  5. Web 获得对应权限                               │
│                                                     │
│  优势：                                            │
│  • 无需重新授权                                    │
│  • 权限有有效期                                    │
│  • 可审计可追溯                                   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.3 应用场景

```typescript
// 应用场景

const PERMISSION_RELAY_SCENARIOS = {
  // 1. MCP Server 认证
  mcpAuth: {
    description: 'Web 界面复用 TUI 中的 MCP OAuth 认证',
    example: '用户在 TUI 完成 GitHub OAuth 登录，Web 也可访问 GitHub MCP',
  },

  // 2. 权限传递
  toolPermission: {
    description: '跨渠道传递工具执行权限',
    example: 'TUI 授权读取的文件，Web 也可读取',
  },

  // 3. 会话共享
  sessionShare: {
    description: '不同客户端共享会话上下文',
    example: 'TUI 开始的对话，Web 可继续',
  },

  // 4. 临时权限
  tempPermission: {
    description: '生成临时权限供其他渠道使用',
    example: '一次性查看敏感信息的临时链接',
  },
}
```

---

## 二、短 ID 生成机制（15分钟）

### 2.1 为什么使用短 ID？

```
┌─────────────────────────────────────────────────────┐
│  短 ID 的优势                                         │
├─────────────────────────────────────────────────────┤
│                                                     │
│  长 UUID 例子:                                       │
│  550e8400-e29b-41d4-a716-446655440000              │
│  → 36 字符，难以手动输入                            │
│                                                     │
│  短 ID 例子:                                        │
│  ABC12                                              │
│  → 5 字符，易于记忆和输入                          │
│                                                     │
│  设计考虑:                                          │
│  • 长度：5-8 字符足够                              │
│  • 格式：字母数字混合                              │
│  • 冲突：使用块列表过滤                           │
│  • 安全：添加有效期                               │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 2.2 短 ID 生成算法

```typescript
// 短 ID 生成

class ShortIdGenerator {
  private readonly BLOCKLIST = new Set([
    // 不适当的单词
    'FUCK', 'SHIT', 'ASS', 'DAMN', 'HELL',
    'CUNT', 'COCK', 'DICK', 'PISS', 'CUNT',
    // 常见缩写冲突
    'ADMIN', 'ROOT', 'USER', 'NULL', 'UNDEF',
  ])

  // 生成短 ID
  generate(length: number = 5): string {
    const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789'
    let id = ''
    let attempts = 0
    const maxAttempts = 100

    while (attempts < maxAttempts) {
      id = this.randomString(chars, length)

      // 检查块列表
      if (!this.isBlocked(id)) {
        return id
      }

      attempts++
    }

    // 兜底：添加随机后缀
    return id + this.randomChar(chars)
  }

  // 生成随机字符串
  private randomString(chars: string, length: number): string {
    let result = ''
    const randomValues = crypto.randomBytes(length)

    for (let i = 0; i < length; i++) {
      result += chars[randomValues[i] % chars.length]
    }

    return result
  }

  // 随机字符
  private randomChar(chars: string): string {
    return chars[crypto.randomInt(0, chars.length)]
  }

  // 检查是否在块列表中
  private isBlocked(id: string): boolean {
    return this.BLOCKLIST.has(id.toUpperCase())
  }
}

// 使用
const generator = new ShortIdGenerator()
const shortId = generator.generate()  // "ABC12"
```

### 2.3 块列表管理

```typescript
// 块列表管理

class BlocklistManager {
  private blocklist: Set<string> = new Set()

  constructor() {
    // 加载默认块列表
    this.loadDefaultBlocklist()
  }

  // 加载默认块列表
  private loadDefaultBlocklist(): void {
    // 脏话
    const profanity = ['FUCK', 'SHIT', 'ASS', 'DAMN', 'HELL']
    profanity.forEach(w => this.blocklist.add(w))

    // 系统关键词
    const systemKeywords = ['ADMIN', 'ROOT', 'USER', 'NULL', 'UNDEF', 'TEST']
    systemKeywords.forEach(k => this.blocklist.add(k))

    // 数字组合（容易被误用）
    const numberCombos = ['12345', '00000', '11111', '66666']
    numberCombos.forEach(n => this.blocklist.add(n))
  }

  // 添加到块列表
  add(word: string): void {
    this.blocklist.add(word.toUpperCase())
  }

  // 从块列表移除
  remove(word: string): void {
    this.blocklist.delete(word.toUpperCase())
  }

  // 检查
  isBlocked(word: string): boolean {
    return this.blocklist.has(word.toUpperCase())
  }

  // 动态更新（从远程加载）
  async updateFromRemote(url: string): Promise<void> {
    const response = await fetch(url)
    const words = await response.json()

    for (const word of words) {
      this.blocklist.add(word.toUpperCase())
    }
  }
}
```

---

## 三、权限传递流程（15分钟）

### 3.1 完整流程

```
┌─────────────────────────────────────────────────────┐
│  权限传递完整流程                                       │
├─────────────────────────────────────────────────────┤
│                                                     │
│  TUI 端:                                            │
│  ┌────────────────────────────────────────────┐   │
│  │ 1. 用户执行需要权限的操作                   │   │
│  │ 2. 弹出权限提示                            │   │
│  │ 3. 用户同意                                │   │
│  │ 4. 创建 PermissionGrant                    │   │
│  │ 5. 生成 ShortId                            │   │
│  │ 6. 显示 ShortId 给用户                     │   │
│  │ 7. 存储到 PermissionStore                 │   │
│  └────────────────────────────────────────────┘   │
│                    ↓                                │
│              ShortId: "ABC12"                       │
│                    ↓                                │
│  Web 端:                                            │
│  ┌────────────────────────────────────────────┐   │
│  │ 8. 用户输入 ShortId                        │   │
│  │ 9. 查询 PermissionStore                    │   │
│  │ 10. 验证 ID 有效且未过期                   │   │
│  │ 11. 返回权限信息                          │   │
│  │ 12. Web 使用权限                          │   │
│  └────────────────────────────────────────────┘   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 3.2 权限授予存储

```typescript
// 权限授予

interface PermissionGrant {
  id: string              // 内部 UUID
  shortId: string         // 短 ID
  channel: 'tui' | 'web'  // 授权来源渠道
  permissions: string[]   // 权限列表
  mcpServer?: string      // MCP Server 名称
  expiresAt: number       // 过期时间
  createdAt: number       // 创建时间
  usedBy?: string         // 使用者标识
}

// 权限存储
class PermissionStore {
  private grants: Map<string, PermissionGrant> = new Map()
  private shortIdIndex: Map<string, string> = new Map()

  // 创建权限授予
  createGrant(params: {
    channel: 'tui' | 'web'
    permissions: string[]
    mcpServer?: string
    ttlSeconds: number
  }): PermissionGrant {
    const id = crypto.randomUUID()
    const shortId = new ShortIdGenerator().generate()

    const grant: PermissionGrant = {
      id,
      shortId,
      channel: params.channel,
      permissions: params.permissions,
      mcpServer: params.mcpServer,
      expiresAt: Date.now() + params.ttlSeconds * 1000,
      createdAt: Date.now(),
    }

    // 存储
    this.grants.set(id, grant)
    this.shortIdIndex.set(shortId, id)

    // 设置过期清理
    setTimeout(() => this.cleanupExpired(), params.ttlSeconds * 1000)

    return grant
  }

  // 通过短 ID 获取授予
  getByShortId(shortId: string): PermissionGrant | null {
    const id = this.shortIdIndex.get(shortId)
    if (!id) return null

    const grant = this.grants.get(id)
    if (!grant) return null

    // 检查过期
    if (Date.now() > grant.expiresAt) {
      this.revoke(id)
      return null
    }

    return grant
  }

  // 撤销授予
  revoke(grantId: string): void {
    const grant = this.grants.get(grantId)
    if (grant) {
      this.shortIdIndex.delete(grant.shortId)
      this.grants.delete(grantId)
    }
  }

  // 清理过期授予
  private cleanupExpired(): void {
    const now = Date.now()
    for (const [id, grant] of this.grants) {
      if (now > grant.expiresAt) {
        this.shortIdIndex.delete(grant.shortId)
        this.grants.delete(id)
      }
    }
  }
}
```

### 3.3 权限验证

```typescript
// 权限验证

class PermissionValidator {
  constructor(private store: PermissionStore) {}

  // 验证并使用权限
  async validateAndUse(
    shortId: string,
    requiredPermission: string,
  ): Promise<ValidationResult> {
    // 1. 查询权限授予
    const grant = this.store.getByShortId(shortId)

    if (!grant) {
      return {
        valid: false,
        error: 'PERMISSION_NOT_FOUND',
        message: '权限不存在或已过期',
      }
    }

    // 2. 检查权限范围
    if (!grant.permissions.includes(requiredPermission)) {
      return {
        valid: false,
        error: 'PERMISSION_DENIED',
        message: `需要权限: ${requiredPermission}`,
      }
    }

    // 3. 检查 MCP Server 匹配
    if (grant.mcpServer) {
      const isValid = await this.validateMcpServer(grant.mcpServer)
      if (!isValid) {
        return {
          valid: false,
          error: 'MCP_SERVER_UNAVAILABLE',
          message: 'MCP Server 不可用',
        }
      }
    }

    // 4. 记录使用
    grant.usedBy = getCurrentUserId()

    // 5. 返回权限
    return {
      valid: true,
      grant,
    }
  }

  // 验证 MCP Server 可用性
  private async validateMcpServer(serverName: string): Promise<boolean> {
    const connection = mcpManager.getConnection(serverName)
    return connection?.type === 'connected'
  }
}
```

---

## 四、跨渠道客户端过滤（5分钟）

### 4.1 为什么需要过滤？

```
┌─────────────────────────────────────────────────────┐
│  客户端过滤必要性                                      │
├─────────────────────────────────────────────────────┤
│                                                     │
│  问题：                                              │
│  多个 Claude Code 实例运行中                         │
│  用户 A 在实例 1 授权                                │
│  用户 B 在实例 2 尝试使用该权限                      │
│                                                     │
│  风险：                                              │
│  • 用户 B 可能获得用户 A 的权限                      │
│  • 需要验证请求来源                                  │
│                                                     │
│  解决方案：                                          │
│  • 客户端标识验证                                   │
│  • 权限与客户端绑定                                 │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 4.2 客户端标识

```typescript
// 客户端标识

interface ClientIdentity {
  clientId: string      // 客户端唯一 ID
  clientType: 'tui' | 'web' | 'cli'
  userId: string        // 用户 ID
  sessionId: string     // 会话 ID
  allowed: boolean      // 是否允许中继
}

// 客户端注册
class ClientRegistry {
  private clients: Map<string, ClientIdentity> = new Map()

  // 注册客户端
  register(identity: ClientIdentity): void {
    this.clients.set(identity.clientId, identity)
  }

  // 验证客户端
  validate(clientId: string): ClientIdentity | null {
    return this.clients.get(clientId) ?? null
  }

  // 检查是否允许中继
  canRelay(clientId: string): boolean {
    const client = this.clients.get(clientId)
    return client?.allowed ?? false
  }

  // 获取所有可中继的客户端
  getRelayableClients(): ClientIdentity[] {
    return Array.from(this.clients.values())
      .filter(c => c.allowed)
  }
}

// 中继过滤器
class RelayFilter {
  constructor(private registry: ClientRegistry) {}

  // 过滤可中继的客户端
  filterAllowedClients(
    requesterId: string,
    grant: PermissionGrant,
  ): ClientIdentity[] {
    const allClients = this.registry.getRelayableClients()

    return allClients.filter(client => {
      // 1. 必须是不同客户端
      if (client.clientId === requesterId) return false

      // 2. 必须是同一用户
      if (client.userId !== getCurrentUserId()) return false

      // 3. 权限范围匹配
      if (!this.matchesPermissionScope(client, grant)) return false

      return true
    })
  }

  private matchesPermissionScope(
    client: ClientIdentity,
    grant: PermissionGrant,
  ): boolean {
    // TUI 授权 → 所有 TUI 客户端可用
    if (grant.channel === 'tui' && client.clientType === 'tui') {
      return true
    }

    // Web 授权 → Web 客户端可用
    if (grant.channel === 'web' && client.clientType === 'web') {
      return true
    }

    return false
  }
}
```

---

## 五、安全考虑（5分钟）

### 5.1 攻击面分析

```typescript
// 安全考虑

const SECURITY_CONSIDERATIONS = {
  // 1. 短 ID 枚举
  enumeration: {
    risk: '高',
    mitigation: [
      '限制生成速率',
      '短期有效期',
      '连续失败锁定',
    ],
  },

  // 2. 权限提升
  privilegeEscalation: {
    risk: '中',
    mitigation: [
      '权限范围明确限定',
      '不传递敏感权限',
      '操作审计日志',
    ],
  },

  // 3. 跨用户攻击
  crossUser: {
    risk: '高',
    mitigation: [
      '用户绑定验证',
      '会话隔离',
      '权限只能由所有者使用',
    ],
  },

  // 4. 重放攻击
  replay: {
    risk: '中',
    mitigation: [
      '一次性使用选项',
      '时间戳验证',
      'nonce 检查',
    ],
  },
}
```

### 5.2 安全最佳实践

```typescript
// 安全最佳实践

class SecurePermissionRelay {
  // 1. 速率限制
  private rateLimiter = new RateLimiter({
    maxAttempts: 10,
    windowMs: 60000,  // 1 分钟内最多 10 次
  })

  // 2. 连续失败锁定
  private failureTracker = new Map<string, { count: number; lockedUntil: number }>()

  // 3. 审计日志
  private auditLog = new AuditLogger()

  // 验证并中继
  async relay(
    request: RelayRequest,
  ): Promise<RelayResponse> {
    // 速率检查
    if (!this.rateLimiter.check(request.clientId)) {
      throw new Error('RATE_LIMITED')
    }

    // 锁定检查
    const failure = this.failureTracker.get(request.shortId)
    if (failure && failure.lockedUntil > Date.now()) {
      throw new Error('ACCOUNT_LOCKED')
    }

    try {
      // 执行中继
      const result = await this.performRelay(request)

      // 成功：重置失败计数
      this.failureTracker.delete(request.shortId)

      // 审计日志
      this.auditLog.log({
        action: 'RELAY_SUCCESS',
        shortId: request.shortId,
        clientId: request.clientId,
        timestamp: Date.now(),
      })

      return result
    } catch (error) {
      // 失败：增加计数
      this.recordFailure(request.shortId)

      // 审计日志
      this.auditLog.log({
        action: 'RELAY_FAILED',
        shortId: request.shortId,
        clientId: request.clientId,
        error: error.message,
        timestamp: Date.now(),
      })

      throw error
    }
  }

  private recordFailure(shortId: string): void {
    const current = this.failureTracker.get(shortId) ?? { count: 0, lockedUntil: 0 }
    const newCount = current.count + 1

    if (newCount >= 5) {
      // 5 次失败后锁定 5 分钟
      this.failureTracker.set(shortId, {
        count: newCount,
        lockedUntil: Date.now() + 5 * 60 * 1000,
      })
    } else {
      this.failureTracker.set(shortId, {
        count: newCount,
        lockedUntil: 0,
      })
    }
  }
}
```

---

## 六、与 MCP OAuth 的集成

### 6.1 认证流程中的权限中继

```typescript
// 认证流程中的权限中继

class OAuthPermissionRelay {
  // OAuth 授权后生成短 ID
  async createPermissionAfterOAuth(
    serverKey: string,
    tokens: TokenData,
  ): Promise<string> {
    // 1. 存储 tokens
    await tokenStorage.saveToken(serverKey, tokens)

    // 2. 创建权限授予
    const grant = permissionStore.createGrant({
      channel: 'tui',
      permissions: ['mcp:use', `mcp:${serverKey}`],
      mcpServer: serverKey,
      ttlSeconds: 3600,  // 1 小时
    })

    // 3. 返回短 ID
    return grant.shortId
  }

  // Web 端使用短 ID 获取权限
  async usePermissionOnWeb(shortId: string): Promise<TokenData | null> {
    // 1. 验证权限
    const grant = permissionStore.getByShortId(shortId)
    if (!grant) return null

    // 2. 验证 MCP Server
    if (grant.mcpServer) {
      return await tokenStorage.getToken(grant.mcpServer)
    }

    return null
  }
}
```

---

## 七、本课小结

```
┌─────────────────────────────────────┐
│         第X课 关键概念               │
├─────────────────────────────────────┤
│ ✅ Channel Permission Relay 概念   │
│ ✅ 短 ID 生成机制              │
│ ✅ 权限传递流程             │
│ ✅ 跨渠道客户端过滤        │
│ ✅ 安全考虑              │
└─────────────────────────────────────┘

Permission Relay 要点：
┌─────────────────────────────────────┐
│  1. 短 ID 方便用户输入           │
│  2. 块列表过滤不当词汇        │
│  3. 权限与用户绑定            │
│  4. 有效期限制防止滥用        │
│  5. 速率限制防止枚举攻击      │
└─────────────────────────────────────┘
```

---

*第X课完成*
