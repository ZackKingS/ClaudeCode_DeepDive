# 第49课：Computer Use 跨平台实现

**课时长度**：约55分钟

## 一、Computer Use 概述（10分钟）

### 1.1 什么是 Computer Use？

**【关键】Computer Use 让 AI 能够"看到"屏幕并控制鼠标和键盘，实现桌面自动化**

```
┌─────────────────────────────────────────────────────┐
│  Computer Use 核心能力                                  │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐     │
│  │ Screenshot │───►│  AI     │───►│ Control  │     │
│  │  屏幕截图 │    │ 分析    │    │ 键鼠控制 │     │
│  └──────────┘    └──────────┘    └──────────┘     │
│                                                     │
│  能力清单：                                          │
│  • 屏幕截图与图像处理                                │
│  • 鼠标移动/点击/拖拽                               │
│  • 键盘输入/快捷键                                  │
│  • 窗口管理                                         │
│  • 应用切换                                         │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 架构概览

```
┌─────────────────────────────────────────────────────────────┐
│                    Computer Use 架构                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Claude Code (TypeScript)                                   │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                 Executor (src/utils/computerUse/)       │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │  │
│  │  │  setup.ts  │  │ executor.ts │  │ common.ts   │  │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  │  │
│  └─────────────────────────┬─────────────────────────────┘  │
│                            │                                │
│         ┌──────────────────┼──────────────────┐              │
│         ▼                  ▼                  ▼              │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐   │
│  │   input    │    │   swift     │    │  platform   │   │
│  │  (enigo)   │    │  (Native)   │    │  (抽象层)   │   │
│  └─────────────┘    └─────────────┘    └─────────────┘   │
│                                                             │
│  平台实现：                                                 │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐             │
│  │  darwin   │  │  win32    │  │  linux    │             │
│  │  (macOS)  │  │ (Windows) │  │  (Linux)  │             │
│  └───────────┘  └───────────┘  └───────────┘             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 二、核心执行器实现（15分钟）

### 2.1 CLI Executor 架构

```typescript
// src/utils/computerUse/executor.ts

/**
 * CLI `ComputerExecutor` implementation. Wraps two native modules:
 *   - `@ant/computer-use-input` (Rust/enigo) — mouse, keyboard, frontmost app
 *   - `@ant/computer-use-swift` — SCContentFilter screenshots, NSWorkspace apps, TCC
 *
 * Contract: The reference impl is Cowork's executor.ts
 */

// 主要功能
const computerExecutor: ComputerExecutor = {
  // 截图
  async screenshot(displayIndex) {
    // 获取屏幕截图
  },

  // 鼠标操作
  async moveMouse(x, y) {
    // 移动鼠标
  },

  async click(x, y, button) {
    // 点击操作
  },

  // 键盘操作
  async key(name, action) {
    // 按键操作
  },

  async typeText(text) {
    // 文本输入
  },

  // 显示信息
  async displaySize(displayIndex) {
    // 获取显示器尺寸
  },
}
```

### 2.2 跨平台剪贴板

```typescript
// 跨平台剪贴板操作
async function readClipboardViaPbpaste(): Promise<string> {
  if (process.platform === 'win32') {
    // Windows: 使用 PowerShell
    const { stdout, code } = await execFileNoThrow(
      'powershell',
      ['-NoProfile', '-Command', 'Get-Clipboard'],
      { useCwd: false }
    )
    if (code !== 0) {
      throw new Error(`PowerShell Get-Clipboard exited with code ${code}`)
    }
    return stdout
  }
  
  if (process.platform === 'linux') {
    // Linux: 使用 xclip
    const { stdout, code } = await execFileNoThrow(
      'xclip',
      ['-selection', 'clipboard', '-o'],
      { useCwd: false }
    )
    // ...
  }
  
  // macOS: 使用 pbpaste
  const { stdout, code } = await execFileNoThrow('pbpaste', [], {
    useCwd: false,
  })
  return stdout
}
```

---

## 三、平台后端实现（20分钟）

### 3.1 macOS 后端

```typescript
// src/utils/computerUse/platforms/darwin.ts

/**
 * macOS platform backend for Computer Use.
 *
 * Delegates to @ant/computer-use-input (enigo keyboard/mouse) and
 * @ant/computer-use-swift (screenshots, display, apps).
 */

// Input — 委托给 @ant/computer-use-input
const input: InputPlatform = {
  async moveMouse(x, y) {
    const api = requireComputerUseInput()
    await api.moveMouse(x, y, false)
  },

  async click(x, y, button) {
    const api = requireComputerUseInput()
    await api.moveMouse(x, y, false)
    await api.mouseButton(button, 'click', 1)
  },

  async typeText(text) {
    const api = requireComputerUseInput()
    await api.typeText(text)
  },

  async key(name, action) {
    const api = requireComputerUseInput()
    await api.key(name, action)
  },

  async scroll(amount, direction) {
    const api = requireComputerUseInput()
    await api.mouseScroll(amount, direction)
  },
}

// Screenshot — 委托给 @ant/computer-use-swift
const screenshot: ScreenshotPlatform = {
  async captureScreen(displayId) {
    const swift = requireComputerUseSwift()
    return swift.screenshot.captureExcluding(
      [], undefined, undefined, undefined, displayId
    )
  },

  async captureRegion(x, y, w, h) {
    const swift = requireComputerUseSwift()
    return swift.screenshot.captureRegion([], x, y, w, h)
  },
}

// Display — 委托给 @ant/computer-use-swift
const display: DisplayPlatform = {
  listAll() {
    const swift = requireComputerUseSwift()
    return swift.display.listAll()
  },

  getSize(displayId) {
    const swift = requireComputerUseSwift()
    return swift.display.getSize(displayId)
  },
}
```

### 3.2 平台模块对比

| 功能 | macOS | Windows | Linux |
|------|-------|---------|-------|
| **Input** | enigo (CoreGraphics) | enigo | enigo |
| **Screenshot** | Swift (SCContentFilter) | GDI+ | Xlib/XDamage |
| **Display** | CGDirectDisplayID | DeviceContext | XRR |
| **Apps** | NSWorkspace | Win32 API | Xlib |

### 3.3 Windows 后端路径

```
src/utils/computerUse/platforms/win32.ts   # Windows 平台实现
src/utils/computerUse/win32/
├── virtualCursor.ts     # 虚拟光标
├── windowMessage.ts     # 窗口消息
└── appDispatcher.ts     # 应用调度
```

---

## 四、MCP 集成与安全（10分钟）

### 4.1 MCP Server 设置

```typescript
// src/utils/computerUse/setup.ts

/**
 * Build the dynamic MCP config + allowed tool names.
 * The `mcp__computer-use__*` tools are added to `allowedTools`
 * so they bypass the normal permission prompt.
 */
export function setupComputerUseMCP(): {
  mcpConfig: Record<string, ScopedMcpServerConfig>
  allowedTools: string[]
} {
  // 构建允许的工具列表
  const allowedTools = buildComputerUseTools(
    CLI_CU_CAPABILITIES,
    getChicagoCoordinateMode(),
  ).map(t => buildMcpToolName(COMPUTER_USE_MCP_SERVER_NAME, t.name))

  // CLI 模式使用 --computer-use-mcp 参数
  const args = isInBundledMode()
    ? ['--computer-use-mcp']
    : [
        join(fileURLToPath(import.meta.url), '..', 'cli.js'),
        '--computer-use-mcp',
      ]

  return {
    mcpConfig: {
      [COMPUTER_USE_MCP_SERVER_NAME]: {
        type: 'stdio',
        command: process.execPath,
        args,
        scope: 'dynamic',
      } as const,
    },
    allowedTools,
  }
}
```

### 4.2 安全考量

**【关键】Computer Use 涉及系统级控制，需要多层安全防护**

| 安全措施 | 说明 |
|---------|------|
| **TCC 权限** | macOS Transparency, Consent, and Control 框架 |
| **权限审批** | 用户必须审批 Computer Use 操作 |
| **ESC 热键** | 紧急停止 (`ESC`) |
| **沙箱隔离** | MCP Server 独立进程运行 |
| **剪贴板过滤** | 敏感数据脱敏 |

---

## 五、任务系统 V2 概述（不完整）

### 5.1 任务类型体系

```typescript
// 7种任务类型
src/tasks/
├── LocalMainSessionTask.ts    // 主会话任务
├── RemoteAgentTask/           // 远程 Agent 任务
├── LocalAgentTask/           // 本地 Agent 任务
├── LocalWorkflowTask/         // 工作流任务
├── LocalShellTask/           // Shell 任务
├── InProcessTeammateTask/     // 进程内 Teammate 任务
└── DreamTask/                // 创意任务
```

### 5.2 Cron 定时任务

```typescript
// 定时任务调度
src/utils/cron.ts
src/utils/cronTasks.ts
src/utils/cronScheduler.ts

// 使用 cron 表达式调度任务
cron('0 9 * * *', async () => {
  await runScheduledTask('morning-report')
})
```

---

## 本课小结

```
┌─────────────────────────────────────┐
│      第49课 关键概念                 │
├─────────────────────────────────────┤
│ ✅ Computer Use 架构设计            │
│ ✅ CLI Executor 实现原理            │
│ ✅ macOS/Windows/Linux 平台后端    │
│ ✅ MCP Server 集成                 │
│ ✅ 安全防护措施                     │
│ ✅ 任务系统 V2 体系                │
│ ✅ Cron 定时任务调度                │
└─────────────────────────────────────┘
```

---

## 课后思考

1. **跨平台实现**：不同平台的截图和键鼠控制有何差异？
2. **性能优化**：截图片段传输如何减少带宽？
3. **安全边界**：Computer Use 的安全边界如何定义？
4. **任务系统**：7种任务类型各自的适用场景是什么？
