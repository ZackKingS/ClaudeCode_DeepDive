# 第33课：Chrome Use 与浏览器自动化

**课时长度**：约50分钟

---

## 一、Chrome Use 概述（10分钟）

### 1.1 什么是 Chrome Use？

**Chrome Use 让 AI 能够控制 Chrome 浏览器进行网页操作。**

```
┌─────────────────────────────────────────────────────┐
│  Chrome Use vs Computer Use                              │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Computer Use：                                       │
│  • 控制整个桌面                                    │
│  • 适用于任何应用                                  │
│  • 需要处理复杂的 UI                              │
│                                                     │
│  Chrome Use：                                        │
│  • 只控制浏览器                                    │
│  • 专为 Web 应用设计                              │
│  • 有更精确的元素定位                             │
│                                                     │
│  适用场景：                                        │
│  • 网页自动化测试                                 │
│  • 表单填写与提交                                 │
│  • 数据抓取                                       │
│  • Web 应用操作                                   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 CCB Chrome Use 架构

```typescript
// CCB Chrome Use 架构

class ChromeUseManager {
  // Chrome 连接管理
  private chromeConnection: ChromeConnection

  // CDP 协议客户端
  private cdpClient: CDPClient

  // 工具集
  private tools: ChromeTools

  async initialize(): Promise<void> {
    // 1. 启动 Chrome 或连接到已有实例
    this.chromeConnection = await this.connectToChrome()

    // 2. 建立 CDP 连接
    this.cdpClient = await this.chromeConnection.createCDPClient()

    // 3. 注册工具
    this.registerTools()
  }
}
```

---

## 二、MCP Chrome Bridge 实现（15分钟）

### 2.1 MCP Chrome Bridge 架构

```typescript
// MCP Chrome Bridge 架构

class ChromeBridge {
  // MCP 协议适配器
  private mcpAdapter: MCPAdapter

  // Chrome CDP 客户端
  private cdpClient: CDPClient

  // 连接管理
  async connect(config: ChromeBridgeConfig): Promise<void> {
    // 1. 启动 Chrome 并开启调试端口
    await this.startChromeWithDebugPort(config.port)

    // 2. 建立 WebSocket 连接
    this.wsConnection = await this.createWebSocket(
      `ws://localhost:${config.port}/devtools`
    )

    // 3. 创建 MCP 适配器
    this.mcpAdapter = new MCPAdapter({
      transport: this.wsConnection,
      protocol: 'chrome-debugging',
    })
  }
}

// MCP Chrome Bridge 配置
interface ChromeBridgeConfig {
  port: number              // 调试端口
  userDataDir?: string     // Chrome 数据目录
  headless?: boolean       // 是否无头模式
  extensions?: string[]   // 加载的扩展
}
```

### 2.2 CDP 命令封装

```typescript
// CDP 命令封装

class CDPClient {
  private socket: WebSocket

  // 发送 CDP 命令
  async sendCommand<T>(
    method: string,
    params?: Record<string, unknown>
  ): Promise<T> {
    const id = this.nextId++

    this.socket.send(JSON.stringify({
      id,
      method,
      params,
    }))

    return new Promise((resolve, reject) => {
      this.pendingRequests.set(id, { resolve, reject })

      // 超时处理
      setTimeout(() => {
        if (this.pendingRequests.has(id)) {
          this.pendingRequests.delete(id)
          reject(new Error(`CDP command timeout: ${method}`))
        }
      }, 30000)
    })
  }

  // 常用命令封装

  // 导航到 URL
  async navigateTo(url: string): Promise<void> {
    await this.sendCommand('Page.navigate', { url })
  }

  // 执行 JavaScript
  async evaluate(script: string): Promise<unknown> {
    const result = await this.sendCommand('Runtime.evaluate', {
      expression: script,
      returnByValue: true,
    })
    return result.result.value
  }

  // 获取元素属性
  async getElementAttributes(
    selector: string
  ): Promise<Record<string, string>> {
    return await this.evaluate(`
      (() => {
        const el = document.querySelector('${selector}')
        if (!el) return null
        const attrs = {}
        for (const attr of el.attributes) {
          attrs[attr.name] = attr.value
        }
        return attrs
      })()
    `)
  }
}
```

### 2.3 事件监听

```typescript
// CDP 事件监听

class CDPEventListener {
  private listeners: Map<string, Set<EventHandler>> = new Map()

  // 订阅事件
  subscribe(event: string, handler: EventHandler): void {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, new Set())
      this.enableEvent(event)
    }
    this.listeners.get(event)!.add(handler)
  }

  // 取消订阅
  unsubscribe(event: string, handler: EventHandler): void {
    const handlers = this.listeners.get(event)
    if (handlers) {
      handlers.delete(handler)
      if (handlers.size === 0) {
        this.disableEvent(event)
        this.listeners.delete(event)
      }
    }
  }

  // 启用事件
  private enableEvent(event: string): void {
    this.cdpClient.sendCommand('DOMDebugger.enable')
    this.cdpClient.sendCommand(`${event}.enable`)
  }

  // 处理收到的消息
  handleMessage(message: CDPMessage): void {
    if (message.method && message.params) {
      const handlers = this.listeners.get(message.method)
      if (handlers) {
        for (const handler of handlers) {
          handler(message.params)
        }
      }
    }
  }
}

// 常用事件
const CHROME_EVENTS = {
  // 页面加载事件
  Page.loadEventFired: '页面加载完成',
  Page.frameStoppedLoading: '帧停止加载',

  // DOM 事件
  DOM.documentUpdated: '文档更新',
  DOM.attributeModified: '属性修改',

  // 控制台事件
  Console.messageAdded: '控制台消息',

  // 网络事件
  Network.requestWillBeSent: '请求即将发送',
  Network.responseReceived: '收到响应',
}
```

---

## 三、表单填写与数据抓取（15分钟）

### 3.1 智能表单填写

**【关键】表单填写需要处理各种复杂的表单元素。**

```typescript
// 智能表单填写

class SmartFormFiller {
  // 填写表单
  async fillForm(
    formSelector: string,
    data: Record<string, string>
  ): Promise<void> {
    // 1. 找到表单
    const form = await this.findForm(formSelector)

    // 2. 识别表单字段
    const fields = await this.identifyFields(form)

    // 3. 智能匹配数据到字段
    for (const [key, value] of Object.entries(data)) {
      const field = this.matchField(fields, key)

      if (field) {
        await this.fillField(field, value)
      }
    }

    // 4. 触发变更事件
    await this.dispatchChangeEvents(form)
  }

  // 匹配字段
  private matchField(
    fields: FormField[],
    key: string
  ): FormField | null {
    // 精确匹配
    const exact = fields.find(f =>
      f.name === key || f.id === key || f.label === key
    )
    if (exact) return exact

    // 模糊匹配
    const fuzzy = fields.find(f =>
      f.name.includes(key) ||
      f.id.includes(key) ||
      f.label.includes(key)
    )
    return fuzzy || null
  }

  // 填写字段
  private async fillField(
    field: FormField,
    value: string
  ): Promise<void> {
    switch (field.type) {
      case 'text':
      case 'email':
      case 'password':
      case 'number':
        await this.fillInput(field, value)
        break

      case 'textarea':
        await this.fillTextarea(field, value)
        break

      case 'select':
        await this.selectOption(field, value)
        break

      case 'checkbox':
        await this.setCheckbox(field, value === 'true')
        break

      case 'radio':
        await this.selectRadio(field, value)
        break

      case 'file':
        await this.uploadFile(field, value)
        break
    }
  }
}
```

### 3.2 数据抓取

```typescript
// 数据抓取

class DataScraper {
  // 抓取表格数据
  async scrapeTable(
    selector: string
  ): Promise<TableData> {
    return await this.evaluate(`
      (() => {
        const table = document.querySelector('${selector}')
        if (!table) return null

        const headers = Array.from(
          table.querySelectorAll('thead th, thead td')
        ).map(th => th.textContent.trim())

        const rows = Array.from(
          table.querySelectorAll('tbody tr')
        ).map(tr => {
          return Array.from(tr.querySelectorAll('td')).map(
            td => td.textContent.trim()
          )
        })

        return { headers, rows }
      })()
    `)
  }

  // 抓取列表
  async scrapeList(
    selector: string,
    itemSelector: string
  ): Promise<ListData> {
    return await this.evaluate(`
      (() => {
        const container = document.querySelector('${selector}')
        if (!container) return null

        const items = Array.from(
          container.querySelectorAll('${itemSelector}')
        ).map(item => {
          return {
            title: item.querySelector('.title')?.textContent?.trim(),
            link: item.querySelector('a')?.href,
            description: item.querySelector('.description')?.textContent?.trim(),
          }
        })

        return { items, count: items.length }
      })()
    `)
  }

  // 滚动加载内容抓取
  async scrapeInfiniteScroll(
    containerSelector: string,
    itemSelector: string,
    maxItems: number = 100
  ): Promise<Item[]> {
    const items: Item[] = []

    while (items.length < maxItems) {
      // 获取当前可见项
      const currentItems = await this.evaluate(`
        Array.from(
          document.querySelectorAll('${itemSelector}')
        ).slice(${items.length})
        .map(item => ({ /* ... */ }))
      `)

      if (currentItems.length === 0) break

      items.push(...currentItems)

      // 滚动到底部
      await this.evaluate(`
        ${containerSelector}.scrollTop = ${containerSelector}.scrollHeight
      `)

      // 等待加载
      await this.waitForNetworkIdle()
      await this.sleep(1000)
    }

    return items.slice(0, maxItems)
  }
}
```

---

## 四、登录认证的处理（5分钟）

### 4.1 登录流程处理

```typescript
// 登录认证处理

class AuthHandler {
  // 处理登录
  async handleLogin(
    loginPage: string,
    credentials: Credentials
  ): Promise<AuthState> {
    // 1. 导航到登录页
    await this.navigateTo(loginPage)

    // 2. 检测登录状态
    const loginForm = await this.findLoginForm()

    if (!loginForm) {
      // 已经登录
      return await this.getCurrentAuthState()
    }

    // 3. 填写登录表单
    await this.fillLoginForm(loginForm, credentials)

    // 4. 提交登录
    await this.submitLogin(loginForm)

    // 5. 等待登录完成
    await this.waitForLoginComplete()

    // 6. 获取认证状态
    return await this.getCurrentAuthState()
  }

  // 处理 OAuth 登录
  async handleOAuth(
    oauthUrl: string,
    provider: OAuthProvider
  ): Promise<AuthState> {
    // 1. 打开 OAuth 窗口
    await this.navigateTo(oauthUrl)

    // 2. 等待授权页面
    await this.waitForElement('.oauth-authorize-button')

    // 3. 点击授权
    await this.click('.oauth-authorize-button')

    // 4. 等待回调
    await this.waitForCallback()

    // 5. 获取 Token
    return await this.extractOAuthToken()
  }

  // 处理 MFA
  async handleMFA(
    mfaSelector: string
  ): Promise<string> {
    // 等待 MFA 输入框
    await this.waitForElement(mfaSelector)

    // 提示用户输入验证码
    const code = await this.promptUser('请输入 MFA 验证码')

    // 填写验证码
    await this.fillInput(mfaSelector, code)

    // 提交
    await this.click('button[type="submit"]')

    return code
  }
}
```

---

## 五、隐私与安全边界（5分钟）

### 5.1 安全风险识别

```typescript
// 安全风险识别

class ChromeSecurityScanner {
  // 检测敏感数据
  async scanForSensitiveData(): Promise<SensitiveData[]> {
    const issues: SensitiveData[] = []

    // 1. 检测密码字段
    const passwords = await this.evaluate(`
      Array.from(document.querySelectorAll('input[type="password"]')).map(
        el => ({
          type: 'password',
          id: el.id,
          name: el.name,
          page: location.href,
        })
      )
    `)
    issues.push(...passwords)

    // 2. 检测信用卡字段
    const creditCards = await this.evaluate(`
      Array.from(document.querySelectorAll('input[name*="card"], input[name*="credit"]')).map(
        el => ({
          type: 'credit_card',
          id: el.id,
          name: el.name,
          page: location.href,
        })
      )
    `)
    issues.push(...creditCards)

    // 3. 检测 API Key 字段
    const apiKeys = await this.evaluate(`
      Array.from(document.querySelectorAll('input[name*="api"], input[name*="key"], input[name*="secret"]')).map(
        el => ({
          type: 'api_key',
          id: el.id,
          name: el.name,
          page: location.href,
        })
      )
    `)
    issues.push(...apiKeys)

    return issues
  }

  // 检测钓鱼页面
  async detectPhishing(): Promise<PhishingReport> {
    const indicators = []

    // 1. URL 异常检测
    const url = await this.getCurrentUrl()
    if (this.isSuspiciousUrl(url)) {
      indicators.push({
        type: 'suspicious_url',
        url,
        reason: 'URL 包含可疑字符或域名',
      })
    }

    // 2. 表单 action 检测
    const forms = await this.evaluate(`
      Array.from(document.querySelectorAll('form')).map(f => ({
        action: f.action,
        method: f.method,
      }))
    `)

    for (const form of forms) {
      if (this.isExternalForm(form.action)) {
        indicators.push({
          type: 'external_form',
          action: form.action,
          reason: '表单提交到外部域名',
        })
      }
    }

    return {
      isPhishing: indicators.length > 0,
      indicators,
      recommendations: this.generateRecommendations(indicators),
    }
  }
}
```

### 5.2 安全策略

```typescript
// Chrome Use 安全策略

const CHROME_USE_SECURITY = `
Chrome Use 安全策略：

1. 数据过滤
   - 密码字段内容不发送给 AI
   - 信用卡信息脱敏处理
   - API Key 不在截图中显示

2. 访问控制
   - 白名单域名列表
   - 黑名单域名拦截
   - HTTPS 强制验证

3. 操作限制
   - 禁止访问本地文件系统
   - 禁止访问内部网络
   - 禁止自动下载文件

4. 日志审计
   - 记录所有页面访问
   - 记录所有表单提交
   - 记录敏感操作

5. 实时监控
   - 检测异常行为模式
   - 检测可疑输入
   - 实时告警机制
`
```

---

## 六、本课小结

```
┌─────────────────────────────────────┐
│         第33课 关键概念               │
├─────────────────────────────────────┤
│ ✅ Chrome Use 概述                 │
│ ✅ MCP Chrome Bridge 实现        │
│ ✅ 表单填写与数据抓取            │
│ ✅ 登录认证处理                  │
│ ✅ 隐私与安全边界                │
└─────────────────────────────────────┘

Chrome Use vs Computer Use：
┌─────────────────────────────────────┐
│  Chrome Use          │ Computer Use  │
├─────────────────────┼───────────────┤
│  浏览器专用          │  桌面通用    │
│  CDP 协议           │  图像识别    │
│  元素精确定位       │  坐标点击    │
│  JavaScript 执行    │  模拟键鼠    │
│  网络请求拦截       │  全局控制    │
└─────────────────────┴───────────────┘
```

---

*第33课完成*

---

## 模块十总结

```
┌─────────────────────────────────────┐
│    模块十：多模态与扩展能力            │
├─────────────────────────────────────┤
│                                     │
│  第32课：Computer Use 原理解析      │
│  ├── 屏幕截图与图像处理             │
│  ├── 键鼠控制的模拟                 │
│  ├── UI 元素识别策略               │
│  └── Computer Use 安全考量         │
│                                     │
│  第33课：Chrome Use 与浏览器自动化 │
│  ├── MCP Chrome Bridge 实现         │
│  ├── 表单填写与数据抓取            │
│  ├── 登录认证处理                  │
│  └── 隐私与安全边界               │
│                                     │
└─────────────────────────────────────┘
```

*模块十完成*
