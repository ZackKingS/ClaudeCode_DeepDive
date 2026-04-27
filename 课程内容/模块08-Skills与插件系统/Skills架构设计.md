# 第27课：Skills 架构设计

**课时长度**：约55分钟

### 一、Skill 的概念（10分钟）

```
┌─────────────────────────────────────────────────────┐
│  Skill vs Tool vs Plugin                           │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Tool: 单一操作                                     │
│  • Read: 读取文件                                  │
│  • Bash: 执行命令                                  │
│                                                     │
│  Skill: 复合能力                                   │
│  • verify: 验证代码正确性                          │
│  • loop: 循环执行直到成功                          │
│  • batch: 批量处理任务                             │
│                                                     │
│  Plugin: 系统扩展                                   │
│  • 提供新工具集                                    │
│  • 提供新功能模块                                  │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

### 二、Skill 生命周期（15分钟）

```typescript
// Skill 定义
interface Skill<Input, Output> {
  name: string
  description: string

  // 生命周期
  onLoad?(): Promise<void>
  onUnload?(): Promise<void>

  // 执行
  execute(input: Input, context: SkillContext): Promise<Output>
}

// Skill 加载
class SkillManager {
  private skills: Map<string, Skill> = new Map()

  async loadSkills(): Promise<void> {
    // 1. 发现 Skill
    const skillPaths = await this.discoverSkills()

    // 2. 加载并初始化
    for (const path of skillPaths) {
      const skill = await import(path)
      await skill.onLoad?.()
      this.skills.set(skill.name, skill)
    }
  }

  async unloadSkills(): Promise<void> {
    for (const skill of this.skills.values()) {
      await skill.onUnload?.()
    }
    this.skills.clear()
  }
}
```

---

### 三、内置 Skills 详解（15分钟）

```typescript
// 内置 Skills

// verify Skill - 代码验证
const verifySkill: Skill<VerifyInput, VerifyOutput> = {
  name: 'verify',
  description: 'Verify code correctness',

  async execute(input, context) {
    // 运行测试
    const testResult = await runCommand('npm test')

    // 检查覆盖率
    const coverage = await checkCoverage()

    // 返回验证结果
    return {
      passed: testResult.success && coverage >= 80,
      testResult,
      coverage,
    }
  }
}

// loop Skill - 循环执行
const loopSkill: Skill<LoopInput, LoopOutput> = {
  name: 'loop',
  description: 'Loop until condition met',

  async execute(input, context) {
    let attempts = 0

    while (attempts < input.maxAttempts) {
      const result = await input.task()
      if (input.condition(result)) {
        return { success: true, result, attempts }
      }
      attempts++
      await sleep(input.delayMs)
    }

    return { success: false, attempts }
  }
}

// batch Skill - 批量处理
const batchSkill: Skill<BatchInput, BatchOutput> = {
  name: 'batch',
  description: 'Process items in batch',

  async execute(input, context) {
    const results = []

    for (const batch of chunk(input.items, input.batchSize)) {
      const batchResults = await Promise.all(
        batch.map(item => input.process(item))
      )
      results.push(...batchResults)

      // 报告进度
      context.reportProgress(results.length / input.items.length)
    }

    return { results, total: results.length }
  }
}
```

---

### 四、本课小结

```
┌─────────────────────────────────────┐
│         第27课 关键概念               │
├─────────────────────────────────────┤
│ ✅ Skill 概念与工具的区别           │
│ ✅ Skill 生命周期管理               │
│ ✅ 内置 Skills 详解                 │
└─────────────────────────────────────┘
```

---

*第27课完成*
