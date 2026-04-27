# 模块十六：高级功能专题

## 第63课：Proactive 主动模式

**课时长度**：约50分钟

---

### 一、Proactive 模式概述（12分钟）

#### 1.1 什么是 Proactive 模式？

**传统的 AI 编程助手是被动的**：用户提问 → AI 回答。但 Proactive 模式让 AI **主动观察环境、识别机会、提出建议**。

```
传统（被动）模式:
  用户: "帮我看看这个 bug"
  AI:  "好的，我来分析..."

Proactive（主动）模式:
  AI:  "我注意到你刚修改了 API 路由，需要我同步更新对应的测试文件吗？"
  用户: "好的"
  AI:  "已更新测试文件，覆盖了新增的 3 个端点"
```

**【关键】Proactive 的本质**：从 **pull（用户拉取）** 变为 **push（AI 推送）**，在不打断用户的前提下提供有价值的建议。

#### 1.2 Proactive 的能力边界

```
Proactive 触发场景
├── 代码变更感知
│   ├── 文件保存后识别变更模式
│   └── Git 提交后分析变更影响
├── 环境状态感知
│   ├── 编译错误自动诊断
│   ├── 测试失败分析
│   └── 依赖更新提醒
├── 用户行为模式
│   ├── 重复操作发现
│   ├── 常用命令预测
│   └── 工作流识别
└── 时机控制
    ├── 非侵入式提醒
    ├── 用户空闲时触发
    └── 可配置的打扰阈值
```

---

### 二、Proactive 核心实现（18分钟）

#### 2.1 架构设计

`src/proactive/` 目录实现了完整的主动模式：

```typescript
// src/proactive/index.ts
class ProactiveEngine {
  private observers: Observer[] = []
  private suggestions: Suggestion[] = []
  private isEnabled: boolean = false

  // 启动主动监控
  start() {
    this.isEnabled = true
    for (const observer of this.observers) {
      observer.start()
    }
  }

  // 停止主动监控
  stop() {
    this.isEnabled = false
    for (const observer of this.observers) {
      observer.stop()
    }
  }

  // 注册观察者
  registerObserver(observer: Observer) {
    this.observers.push(observer)
  }

  // 接收建议
  receiveSuggestion(suggestion: Suggestion) {
    this.suggestions.push(suggestion)
    this.evaluateAndPresent()
  }
}
```

#### 2.2 观察者模式

**Proactive 使用观察者模式（Observer Pattern）监听各类事件**：

```typescript
// 观察者接口
interface Observer {
  name: string
  start(): void
  stop(): void
}

// Git 变更观察者
class GitChangeObserver implements Observer {
  name = 'git_change'
  private watcher: FSWatcher | null = null

  start() {
    // 监听 .git 目录变更
    this.watcher = chokidar.watch('.git/HEAD', {
      ignoreInitial: true
    })

    this.watcher.on('change', async () => {
      const recentCommits = await this.getRecentCommits()
      if (this.shouldSuggest(recentCommits)) {
        const suggestion = await this.analyzeChanges(recentCommits)
        ProactiveEngine.receiveSuggestion(suggestion)
      }
    })
  }

  stop() {
    this.watcher?.close()
  }

  private async getRecentCommits() {
    const result = await exec('git log --oneline -5')
    return result.stdout.split('\n').filter(Boolean)
  }

  private shouldSuggest(commits: string[]): boolean {
    // 只在有一定数量提交时触发
    return commits.length >= 2
  }

  private async analyzeChanges(commits: string[]) {
    // 分析提交内容，生成建议
    return {
      type: 'git_review',
      priority: 'medium',
      message: `你最近有 ${commits.length} 个提交，需要生成变更摘要吗？`
    }
  }
}

// 文件系统观察者
class FileChangeObserver implements Observer {
  name = 'file_change'
  private watcher: FSWatcher | null = null
  private debounceTimer: Timer | null = null

  start() {
    this.watcher = chokidar.watch('src/**/*.{ts,tsx}', {
      ignoreInitial: true,
      interval: 1000
    })

    this.watcher.on('change', (path) => {
      // 防抖：文件频繁保存时不重复触发
      if (this.debounceTimer) clearTimeout(this.debounceTimer)
      this.debounceTimer = setTimeout(() => {
        this.handleFileChange(path)
      }, 3000)
    })
  }

  private async handleFileChange(path: string) {
    // 获取文件变更
    const diff = await exec(`git diff ${path}`)

    if (!diff.stdout) return

    // 检测特定模式
    if (diff.stdout.includes('function') || diff.stdout.includes('async')) {
      ProactiveEngine.receiveSuggestion({
        type: 'code_review',
        priority: 'low',
        message: `检测到 ${path} 有函数变更，需要帮你检查测试覆盖吗？`
      })
    }
  }

  stop() {
    this.watcher?.close()
  }
}

// 编译/测试结果观察者
class BuildResultObserver implements Observer {
  name = 'build_result'

  start() {
    // 监听终端输出中的错误模式
    process.on('build:error', (error) => {
      ProactiveEngine.receiveSuggestion({
        type: 'build_fix',
        priority: 'high',
        message: `检测到编译错误: ${error.message}，需要帮助修复吗？`
      })
    })
  }

  stop() {}
}
```

#### 2.3 建议优先级与去重

```typescript
class SuggestionQueue {
  private queue: Suggestion[] = []
  private shownIds = new Set<string>()

  // 评估并加入队列
  enqueue(suggestion: Suggestion) {
    // 去重：同一类型不重复显示
    const dedupKey = `${suggestion.type}:${suggestion.message.slice(0, 50)}`
    if (this.shownIds.has(dedupKey)) return

    // 频率控制：同类建议每分钟最多一次
    if (this.isThrottled(suggestion.type)) return

    this.queue.push(suggestion)
    this.queue.sort((a, b) => this.priorityScore(b) - this.priorityScore(a))

    // 限制队列长度
    if (this.queue.length > 10) {
      this.queue = this.queue.slice(0, 10)
    }

    this.shownIds.add(dedupKey)
    this.processQueue()
  }

  private priorityScore(s: Suggestion): number {
    const base = { high: 100, medium: 50, low: 10 }
    return base[s.priority] || 0
  }

  private isThrottled(type: string): boolean {
    const lastShown = this.lastShownTime.get(type)
    if (!lastShown) return false
    return Date.now() - lastShown < 60_000 // 1 分钟冷却
  }
}
```

---

### 三、用户交互设计（12分钟）

#### 3.1 非侵入式提示

**Proactive 提示的设计原则：不打断，可忽略，易操作**：

```
提示样式:

┌─────────────────────────────────────────────────────────┐
│  ┌──────────────────────────────────────────────────┐   │
│  │ 💡 检测到你刚修改了 user.ts 中的登录逻辑          │   │
│  │    需要同步更新对应的测试文件吗？                  │   │
│  │                                                  │   │
│  │    [Y 是]  [N 否]  [S 稍后提醒]  [ 不再提示 ]    │   │
│  └──────────────────────────────────────────────────┘   │
│                                                         │
│  (当前对话继续，不会被中断)                              │
└─────────────────────────────────────────────────────────┘
```

```typescript
// 提示组件的实现
function ProactiveSuggestion({ suggestion }: { suggestion: Suggestion }) {
  const [dismissed, setDismissed] = useState(false)

  if (dismissed) return null

  return (
    <Box
      borderStyle="round"
      borderColor="yellow"
      paddingX={1}
      marginY={1}
    >
      <Text>
        <Text color="yellow">💡</Text>
        {' '}
        <Text bold>{suggestion.message}</Text>
      </Text>

      <Box marginTop={1}>
        <Button onPress={() => accept(suggestion)}>
          <Text color="green">Y 是</Text>
        </Button>
        <Button onPress={() => setDismissed(true)}>
          <Text>N 否</Text>
        </Button>
        <Button onPress={() => snooze(suggestion)}>
          <Text>S 稍后提醒</Text>
        </Button>
        <Button onPress={() => disableType(suggestion.type)}>
          <Text>不再提示</Text>
        </Button>
      </Box>
    </Box>
  )
}
```

#### 3.2 用户反馈与学习

```typescript
class ProactiveLearner {
  private feedback: Map<string, Feedback[]> = new Map()

  // 记录用户反馈
  recordFeedback(suggestionId: string, action: 'accepted' | 'dismissed' | 'snoozed') {
    const history = this.feedback.get(suggestionId) || []
    history.push({ action, timestamp: Date.now() })
    this.feedback.set(suggestionId, history)
  }

  // 根据历史调整优先级
  adjustPriority(type: string): number {
    const history = this.feedback.get(type) || []
    if (history.length < 3) return 50 // 默认

    const acceptRate = history.filter(h => h.action === 'accepted').length / history.length

    if (acceptRate < 0.2) return 0     // 几乎从不接受 → 不显示
    if (acceptRate < 0.4) return 20    // 很少接受 → 低优先级
    if (acceptRate < 0.7) return 50    // 正常
    return 80                           // 经常接受 → 高优先级
  }
}
```

---

### 四、配置与最佳实践（8分钟）

#### 4.1 Proactive 配置

```typescript
// User 配置
interface ProactiveConfig {
  enabled: boolean          // 总开关
  priority: 'high' | 'medium' | 'low'  // 最低显示优先级
  types: {
    git_review: boolean      // Git 提交审查
    code_review: boolean     // 代码变更审查
    build_fix: boolean       // 编译错误修复
    test_fail: boolean       // 测试失败分析
    dependency: boolean      // 依赖更新提醒
    suggestion: boolean      // 通用建议
  }
  throttling: {
    cooldownSeconds: number  // 同类建议冷却时间
    maxPerHour: number       // 每小时最大建议数
  }
}
```

#### 4.2 最佳实践

```
Proactive 模式设计原则

DO:
✓ 提供明确的可操作建议
✓ 保持非侵入式（不打断当前操作）
✓ 学习用户偏好
✓ 提供"不再提示"选项

DON'T:
✗ 频繁弹出（考虑冷却与节流）
✗ 提供模糊无用的建议
✗ 在用户忙碌时打扰
✗ 重复相同的建议
```

---

## 课后练习

1. 阅读 `src/proactive/index.ts` 了解完整实现
2. 实现一个简单的文件变更观察者
3. 设计一个 Proactive 规则：当 TypeScript 编译错误超过 5 个时，自动建议运行 `tsc --noEmit`

## 延伸阅读

- 观察者模式详解
- 用户意图预测算法
- 非侵入式 UI 设计模式
