# 第17课：REPLTool 与嵌套执行

**课时长度**：约45分钟

## 一、REPL 模式概述（10分钟）

REPLTool 允许在主会话中嵌套一个交互式 REPL 环境。

```
使用场景：
• 交互式 Python/Debug 会话
• 渐进式代码测试
• 实时状态检查
```

---

## 二、嵌套执行机制（15分钟）

```typescript
export class REPLTool implements Tool<REPLInput, REPLOutput, REPLProgress> {
  name = 'REPL'
  description = 'Start an interactive REPL session'

  async call(args: REPLInput, context: ToolContext): Promise<ToolResult<REPLOutput>> {
    const repl = spawn(args.interpreter, [], {
      cwd: context.cwd,
      env: context.env,
    })

    // 交互式输入
    for (const command of args.commands) {
      repl.stdin.write(command + '\n')
      await this.waitForOutput(repl, command)
    }

    repl.stdin.end()
    const output = await this.collectOutput(repl)

    return { success: true, data: { output } }
  }
}
```

---

## 三、本课小结

```
┌─────────────────────────────────────┐
│           第17课 关键概念            │
├─────────────────────────────────────┤
│ ✅ REPL 模式概念                    │
│ ✅ 嵌套执行机制                     │
│ ✅ 状态隔离与协调                   │
└─────────────────────────────────────┘
```
