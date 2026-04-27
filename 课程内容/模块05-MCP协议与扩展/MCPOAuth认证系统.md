# 第X课：MCP OAuth 认证系统

**课时长度**：约55分钟

---

## 一、OAuth 认证概述（10分钟）

### 1.1 为什么 MCP 需要 OAuth？

**MCP Server 可能需要认证来保护敏感资源。**

```
┌─────────────────────────────────────────────────────┐
│  MCP OAuth 认证场景                                     │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. 企业内部 MCP Server                              │
│     • 需要 SSO 登录                                  │
│     • 企业权限管理                                   │
│                                                     │
│  2. 云服务 MCP Server                              │
│     • AWS/GCP/Azure API 访问                       │
│     • OAuth 2.0 标准                               │
│                                                     │
│  3. 第三方服务集成                                  │
│     • GitHub API                                   │
│     • Slack API                                    │
│     • 数据库服务                                    │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 CCB 支持的认证类型

```typescript
// CCB MCP 认证类型

const AUTH_TYPES = {
  // 1. 无认证
  none: 'stdio 服务器，无需认证',

  // 2. OAuth 2.0 + PKCE
  oauth: 'OAuth 2.0 + PKCE 标准流程',

  // 3. XAA (Cross-App Access)
  xaa: '跨应用访问，单点登录',

  // 4. 预配置客户端
  preconfigured: '预配置的 client_id/client_secret',
}
```

---

## 二、OAuth 2.0 + PKCE 流程（15分钟）

### 2.1 标准 OAuth 流程

```
┌─────────────────────────────────────────────────────┐
│  OAuth 2.0 + PKCE 流程                                │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. 用户发起连接                                    │
│         ↓                                            │
│  2. CC 启动本地回调服务器 (localhost:port)           │
│         ↓                                            │
│  3. 打开浏览器进行授权                             │
│         ↓                                            │
│  4. 用户登录并授权                                  │
│         ↓                                            │
│  5. 授权服务器重定向到 localhost                     │
│         ↓                                            │
│  6. CC 获取 authorization_code                     │
│         ↓                                            │
│  7. 用 code 换取 access_token                      │
│         ↓                                            │
│  8. 保存 token 到安全存储                          │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 2.2 PKCE (Proof Key for Code Exchange)

```typescript
// PKCE 实现

class PKCEHelper {
  // 生成 code_verifier
  generateCodeVerifier(): string {
    // 43-128 个字符的随机字符串
    return randomBytes(64).toString('base64url')
  }

  // 生成 code_challenge
  generateCodeChallenge(verifier: string): string {
    // SHA-256 哈希，然后 Base64URL 编码
    return sha256(verifier).toString('base64url')
  }

  // 完整 PKCE 流程
  async initiatePKCEFlow(): Promise<void> {
    // 1. 生成 verifier 和 challenge
    const verifier = this.generateCodeVerifier()
    const challenge = this.generateCodeChallenge(verifier)

    // 2. 保存 verifier（稍后用于交换 token）
    await this.saveCodeVerifier(verifier)

    // 3. 构建授权 URL
    const authUrl = new URL('https://auth.example.com/authorize')
    authUrl.searchParams.set('client_id', this.clientId)
    authUrl.searchParams.set('response_type', 'code')
    authUrl.searchParams.set('redirect_uri', this.redirectUri)
    authUrl.searchParams.set('scope', this.scopes)
    authUrl.searchParams.set('code_challenge', challenge)
    authUrl.searchParams.set('code_challenge_method', 'S256')

    // 4. 打开浏览器
    await openBrowser(authUrl.toString())
  }
}
```

### 2.3 Token 管理

```typescript
// Token 存储和管理

interface TokenData {
  accessToken: string
  refreshToken?: string
  expiresAt: number
  scope?: string
  clientId?: string
  clientSecret?: string
}

// 安全存储
class SecureTokenStorage {
  // 保存 token
  async saveToken(serverKey: string, tokens: TokenData): Promise<void> {
    const storage = getSecureStorage()
    storage.update({
      mcpOAuth: {
        [serverKey]: tokens,
      },
    })
  }

  // 获取 token
  async getToken(serverKey: string): Promise<TokenData | null> {
    const storage = getSecureStorage()
    const data = storage.read()
    return data?.mcpOAuth?.[serverKey] ?? null
  }

  // 清除 token
  async clearToken(serverKey: string): Promise<void> {
    const storage = getSecureStorage()
    const data = storage.read()
    if (data?.mcpOAuth?.[serverKey]) {
      delete data.mcpOAuth[serverKey]
      storage.update(data)
    }
  }
}
```

---

## 三、Token 刷新机制（15分钟）

### 3.1 自动刷新

```typescript
// Token 刷新

class TokenRefreshManager {
  // 刷新阈值（5分钟）
  private readonly REFRESH_THRESHOLD_SECONDS = 300

  // 检查是否需要刷新
  shouldRefresh(tokenData: TokenData): boolean {
    const expiresIn = (tokenData.expiresAt - Date.now()) / 1000
    return expiresIn <= this.REFRESH_THRESHOLD_SECONDS
  }

  // 刷新 token
  async refreshToken(
    serverKey: string,
    refreshToken: string,
  ): Promise<TokenData> {
    // 1. 获取 OAuth 元数据
    const metadata = await this.fetchMetadata(serverKey)

    // 2. 调用 token 端点
    const response = await fetch(metadata.tokenEndpoint, {
      method: 'POST',
      headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
      body: new URLSearchParams({
        grant_type: 'refresh_token',
        refresh_token: refreshToken,
        client_id: this.clientId,
      }),
    })

    // 3. 解析响应
    const tokens = await response.json()

    // 4. 保存新 token
    const newTokenData: TokenData = {
      accessToken: tokens.access_token,
      refreshToken: tokens.refresh_token ?? refreshToken,
      expiresAt: Date.now() + tokens.expires_in * 1000,
      scope: tokens.scope,
    }

    await this.saveToken(serverKey, newTokenData)

    return newTokenData
  }
}
```

### 3.2 主动刷新策略

```typescript
// 主动刷新策略

const TOKEN_REFRESH_STRATEGY = {
  // 1. 过期前刷新
  proactiveRefresh: {
    trigger: 'expiresIn <= 5 minutes',
    action: '后台刷新，不阻塞请求',
  },

  // 2. 失败后重试
  retryOnFailure: {
    maxAttempts: 3,
    backoff: [1000, 2000, 4000],  // 指数退避
  },

  // 3. 跨进程同步
  crossProcessSync: {
    method: 'lockfile',
    lockPath: '.claude/mcp-refresh-{serverKey}.lock',
    timeout: 30000,
  },
}
```

### 3.3 刷新失败处理

```typescript
// 刷新失败处理

class RefreshFailureHandler {
  async handleRefreshFailure(
    error: Error,
    tokenData: TokenData,
  ): Promise<RefreshFailureResult> {
    // 1. 分类错误
    if (error instanceof InvalidGrantError) {
      // Refresh token 无效，可能被撤销
      return {
        action: 'needReauth',
        message: '请重新授权 MCP Server',
      }
    }

    if (error instanceof TransientError) {
      // 临时错误，重试
      return {
        action: 'retry',
        maxAttempts: 3,
        backoffMs: [1000, 2000, 4000],
      }
    }

    // 2. 检查其他进程是否已刷新
    const freshTokens = await this.checkOtherProcesses(serverKey)
    if (freshTokens) {
      return {
        action: 'useFreshTokens',
        tokens: freshTokens,
      }
    }

    // 3. 无法恢复
    return {
      action: 'needReauth',
      message: '认证已过期，请重新授权',
    }
  }
}
```

---

## 四、XAA (Cross-App Access)（10分钟）

### 4.1 XAA 概述

**XAA 允许跨多个 MCP Server 共享一次认证。**

```
┌─────────────────────────────────────────────────────┐
│  XAA 跨应用访问                                        │
├─────────────────────────────────────────────────────┤
│                                                     │
│  传统方式：                                          │
│  每个 MCP Server 都需要单独授权                       │
│  → 用户体验差，重复登录                             │
│                                                     │
│  XAA 方式：                                         │
│  一次 IdP 登录 → 多个 Server 共用                   │
│  → 用户体验好，单点登录                             │
│                                                     │
│  流程：                                             │
│  1. IdP 登录获取 id_token                          │
│  2. 用 id_token 交换各 Server 的 access_token       │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 4.2 XAA 配置

```typescript
// XAA 配置

interface XAAConfig {
  // IdP 设置
  issuer: string           // https://idp.example.com
  clientId: string
  clientSecret: string

  // 服务器配置
  servers: Array<{
    name: string
    url: string
    scopes: string[]
  }>
}

// MCP Server XAA 配置
interface McpServerWithXaa {
  type: 'sse' | 'http'
  url: string
  oauth: {
    xaa: true  // 启用 XAA
    clientId: string
    clientSecret?: string
  }
}
```

### 4.3 XAA 流程实现

```typescript
// XAA 流程

class XAAAuthenticator {
  // 1. 获取 IdP id_token
  async getIdToken(): Promise<string> {
    // 检查缓存
    const cached = await this.getCachedIdToken()
    if (cached && !this.isExpired(cached)) {
      return cached.token
    }

    // 执行 OIDC 授权码流程
    return await this.performOidcFlow()
  }

  // 2. 用 id_token 换取各 Server token
  async exchangeForServers(
    idToken: string,
    servers: McpServerWithXaa[],
  ): Promise<Map<string, TokenData>> {
    const results = new Map<string, TokenData>()

    for (const server of servers) {
      // RFC 7523 JWT Bearer 授权
      const tokens = await this.jwtBearerGrant(
        server.url,
        {
          clientId: server.oauth.clientId,
          clientSecret: server.oauth.clientSecret,
          idToken,
        },
      )

      results.set(server.name, tokens)
    }

    return results
  }

  // 3. 缓存 id_token
  async cacheIdToken(token: string, expiresAt: number): Promise<void> {
    await this.keychainStorage.set('xaa-id-token', token, expiresAt)
  }
}
```

---

## 五、安全考虑（5分钟）

### 5.1 敏感信息脱敏

```typescript
// 敏感信息脱敏

const SENSITIVE_OAUTH_PARAMS = [
  'state',           // 防 CSRF
  'nonce',           // 防重放
  'code_challenge',  // PKCE
  'code_verifier',   // PKCE
  'code',           // 授权码
]

// URL 日志脱敏
function redactSensitiveUrlParams(url: string): string {
  const parsed = new URL(url)

  for (const param of SENSITIVE_OAUTH_PARAMS) {
    if (parsed.searchParams.has(param)) {
      parsed.searchParams.set(param, '[REDACTED]')
    }
  }

  return parsed.toString()
}
```

### 5.2 CSRF 防护

```typescript
// CSRF 防护

class CSRFProtection {
  // 生成 state 参数
  generateState(): string {
    return randomBytes(32).toString('base64url')
  }

  // 验证 state 参数
  validateState(received: string, expected: string): boolean {
    // 使用 timingSafeEqual 防止时序攻击
    return crypto.timingSafeEqual(
      Buffer.from(received),
      Buffer.from(expected),
    )
  }
}
```

### 5.3 Token 安全存储

```typescript
// 安全存储策略

const TOKEN_STORAGE = {
  // macOS: Keychain
  macos: 'getSecureStorage() → Keychain',

  // Linux: libsecret
  linux: 'getSecureStorage() → libsecret',

  // Windows: Credential Manager
  windows: 'getSecureStorage() → win-credstore',

  // 加密: 所有 token 都加密存储
  encryption: 'AES-256-GCM',
}
```

---

## 六、本课小结

```
┌─────────────────────────────────────┐
│         第X课 关键概念               │
├─────────────────────────────────────┤
│ ✅ OAuth 2.0 + PKCE 流程         │
│ ✅ Token 刷新机制              │
│ ✅ XAA 跨应用访问             │
│ ✅ 安全考虑与脱敏             │
└─────────────────────────────────────┘

OAuth 流程要点：
┌─────────────────────────────────────┐
│  1. PKCE 保证安全              │
│  2. 自动刷新避免中断          │
│  3. XAA 实现单点登录        │
│  4. 敏感信息必须脱敏        │
└─────────────────────────────────────┘
```

---

*第X课完成*
