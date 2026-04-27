# 模块十六：高级功能专题

## 第61课：Vim 模式：终端编辑器的状态机设计

**课时长度**：约55分钟

---

### 一、Vim 模式概述（10分钟）

#### 1.1 为什么要在 CLI 中实现 Vim 模式？

**Claude Code 的 Vim 模式不是简单的键映射，而是一个完整的状态机实现**，位于 `src/vim/` 目录中。

```
Vim 模式的演进层次：
┌─────────────────────────────────────────────────────┐
│  第1层：基本键映射                                    │
│  → j/k 上下移动，i 进入插入模式                        │
├─────────────────────────────────────────────────────┤
│  第2层：Motions + Operators                          │
│  → dw, y3j, ci" 等组合命令                           │
├─────────────────────────────────────────────────────┤
│  第3层：Text Objects                                 │
│  → iw, i", a(, it 等文本对象选择                     │
├─────────────────────────────────────────────────────┤
│  第4层：计数 + 重复 + 寄存器                          │
│  → 3dw, 2yy, "ayw 等高级组合                         │
└─────────────────────────────────────────────────────┘
```

**【关键】Vim 模式的核心价值**：让 Vim 用户在 Claude Code 中获得一致的编辑体验，无需切换思维模式。

#### 1.2 状态机总览

```typescript
// src/vim/types.ts — Vim 模式状态机类型定义
type VimState =
  | { mode: 'insert'; insertedText: string }
  | { mode: 'normal'; commandState: CommandState }

type CommandState =
  | { kind: 'idle' }
  | { kind: 'operator'; operator: Operator; count?: number }
  | { kind: 'count'; count: number }
  | { kind: 'find'; findChar: string; direction: 'forward' | 'backward' }
  | { kind: 'g' }
  | { kind: 'replace'; replacement: string }
  | { kind: 'indent'; direction: 'left' | 'right' }
  | { kind: 'operatorCount'; operator: Operator; count: number }
  | { kind: 'operatorTextObj'; operator: Operator; type: 'inner' | 'around' }
  | { kind: 'operatorFind'; operator: Operator; findChar: string }
```

---

### 二、状态机实现详解（20分钟）

#### 2.1 Vim 模式的状态转换

```
                        VimState
   ┌──────────────────────────────┬──────────────────────────────┐
   │  INSERT                      │  NORMAL                      │
   │  (tracks insertedText)       │  (CommandState 子状态机)      │
   │                              │                              │
   │                              │  idle ──┬─[d/c/y]──► operator│
   │                              │         ├─[1-9]────► count   │
   │                              │         ├─[fFtT]───► find    │
   │                              │         ├─[g]──────► g      │
   │                              │         ├─[r]──────► replace │
   │                              │         └─[><]─────► indent  │
   │                              │                              │
   │                              │  operator ─┬─[motion]──► execute
   │                              │            ├─[0-9]────► operatorCount
   │                              │            ├─[ia]─────► operatorTextObj
   │                              │            └─[fFtT]───► operatorFind
   └──────────────────────────────┴──────────────────────────────┘
```

#### 2.2 Normal Mode 输入处理

```typescript
// src/vim/transitions.ts — 状态转换逻辑
function handleNormalModeInput(
  state: CommandState,
  key: string
): { state: CommandState; action?: VimAction } {
  switch (state.kind) {
    case 'idle': {
      // 操作键 (d/c/y)
      if (isOperator(key)) {
        return {
          state: { kind: 'operator', operator: key as Operator }
        }
      }
      // 数字 → 计数
      if (isDigit(key)) {
        return {
          state: { kind: 'count', count: parseInt(key) }
        }
      }
      // motion 键 → 直接执行
      if (isMotion(key)) {
        return {
          state: { kind: 'idle' },
          action: { type: 'motion', motion: key as Motion, count: 1 }
        }
      }
      // 进入插入模式
      if (key === 'i') {
        return {
          state: { kind: 'idle' },
          action: { type: 'enterInsertMode' }
        }
      }
      break
    }

    case 'operator': {
      // motion 键 → 执行操作+motion
      if (isMotion(key)) {
        return {
          state: { kind: 'idle' },
          action: {
            type: 'operatorMotion',
            operator: state.operator,
            motion: key as Motion,
            count: state.count || 1
          }
        }
      }
      // i/a → 文本对象
      if (key === 'i' || key === 'a') {
        return {
          state: {
            kind: 'operatorTextObj',
            operator: state.operator,
            type: key === 'i' ? 'inner' : 'around'
          }
        }
      }
      break
    }

    case 'find': {
      // 下一个字符 = 定位目标
      return {
        state: { kind: 'idle' },
        action: {
          type: 'find',
          char: key,
          direction: state.direction,
          count: state.count || 1
        }
      }
    }
  }

  // 未匹配 → 回退到 idle
  return { state: { kind: 'idle' } }
}
```

#### 2.3 Motions 实现

```typescript
// src/vim/motions.ts — 光标移动
type Motion =
  | 'h' | 'j' | 'k' | 'l'      // 基本移动
  | 'w' | 'b' | 'e'             // 单词移动
  | '0' | '$' | '^'             // 行内移动
  | '{' | '}'                    // 段落移动
  | 'gg' | 'G'                   // 文件移动
  | '%'                          // 匹配括号
  | '/' | '?' | 'n' | 'N'        // 搜索

function executeMotion(
  motion: Motion,
  count: number,
  context: EditorContext
): CursorPosition {
  switch (motion) {
    case 'j': // 向下移动
      return {
        line: Math.min(context.line + count, context.totalLines - 1),
        col: context.col
      }
    case 'w': // 向前一个单词
      return moveWordForward(context, count)
    case 'b': // 向后一个单词
      return moveWordBackward(context, count)
    case '0': // 行首
      return { line: context.line, col: 0 }
    case '$': // 行尾
      return { line: context.line, col: context.lineLength - 1 }
    case 'gg': // 文件开头
      return { line: 0, col: 0 }
    case 'G': // 文件末尾
      return { line: context.totalLines - 1, col: 0 }
    // ...
  }
}
```

#### 2.4 Operators 实现

```typescript
// src/vim/operators.ts — 编辑操作
type Operator =
  | 'd'   // 删除
  | 'c'   // 修改（删除并进入插入模式）
  | 'y'   // 复制
  | '>'   // 向右缩进
  | '<'   // 向左缩进
  | '='   // 自动缩进
  | 'g~'  // 大小写反转
  | 'gu'  // 小写
  | 'gU'  // 大写

function executeOperatorMotion(
  operator: Operator,
  range: TextRange,
  context: EditorContext
): EditResult {
  switch (operator) {
    case 'd': // 删除
      return {
        edits: [{ type: 'delete', range }],
        cursor: { line: range.start.line, col: range.start.col }
      }
    case 'c': // 修改 = 删除 + 进入插入模式
      return {
        edits: [{ type: 'delete', range }],
        cursor: { line: range.start.line, col: range.start.col },
        enterInsertMode: true
      }
    case 'y': // 复制（不修改文本）
      return { yank: getText(range, context) }
    // ...
  }
}
```

#### 2.5 Text Objects 实现

```typescript
// src/vim/textObjects.ts — 文本对象
type TextObject =
  | 'w'   // 单词
  | 'W'   // 单词（含符号）
  | 's'   // 句子
  | 'p'   // 段落
  | '"'   // 双引号内
  | "'"   // 单引号内
  | '(' | ')' | 'b'  // 括号内
  | '[' | ']'         // 方括号内
  | '{' | '}' | 'B'   // 花括号内
  | '<' | '>'         // 尖括号内
  | 't'               // XML 标签内

function findTextObjectRange(
  type: 'inner' | 'around',
  object: TextObject,
  context: EditorContext
): TextRange {
  switch (object) {
    case 'w': // 单词
      return findWordRange(context)
    case '"': // 双引号字符串
      return findQuotedRange('"', type === 'inner', context)
    case '(':
    case 'b': // 括号
      return findBracketRange('(', ')', type === 'inner', context)
    case '{':
    case 'B': // 花括号
      return findBracketRange('{', '}', type === 'inner', context)
    // ...
  }
}
```

---

### 三、Vim 模式与终端输入流整合（15分钟）

#### 3.1 输入事件处理管线

```
终端输入 → KeyBuffer → VimStateMachine → Action → Editor
```

```typescript
// 输入处理 Hook
function useVimInput() {
  const [vimState, setVimState] = useState<VimState>({
    mode: 'normal',
    commandState: { kind: 'idle' }
  })

  const handleKey = (key: string) => {
    if (vimState.mode === 'insert') {
      // 插入模式：直接输入文本
      if (key === 'Escape') {
        setVimState({
          mode: 'normal',
          commandState: { kind: 'idle' }
        })
        return
      }
      // 处理文本输入
      appendText(key)
      setVimState({
        mode: 'insert',
        insertedText: vimState.insertedText + key
      })
      return
    }

    // Normal 模式：状态机处理
    if (vimState.mode === 'normal') {
      const result = handleNormalModeInput(vimState.commandState, key)
      setVimState({ mode: 'normal', commandState: result.state })

      if (result.action) {
        executeVimAction(result.action)
      }
    }
  }

  return { vimState, handleKey }
}
```

#### 3.2 转义序列处理

**终端按键会生成转义序列，需要正确解析**：

```typescript
// 终端输入解析
function parseTerminalInput(raw: string): ParsedKey {
  // 常见转义序列
  const ESC = '\x1b'

  const sequences: Record<string, string> = {
    // 方向键
    '[A': 'ArrowUp',
    '[B': 'ArrowDown',
    '[C': 'ArrowRight',
    '[D': 'ArrowLeft',
    // 功能键
    '[H': 'Home',
    '[F': 'End',
    '[2~': 'Insert',
    '[3~': 'Delete',
    // 组合键
    'b': 'Alt+Left',
    'f': 'Alt+Right',
  }

  if (raw.startsWith(ESC)) {
    const seq = raw.slice(1)
    return { type: 'special', value: sequences[seq] || `Unknown(${seq})` }
  }

  return { type: 'char', value: raw }
}
```

---

### 四、Vim 模式的扩展与配置（10分钟）

#### 4.1 自定义键绑定

```typescript
// 用户可以通过 keybindings.json 自定义 Vim 键绑定
interface VimKeybinding {
  // 在 Vim 模式的哪个状态下生效
  mode: 'normal' | 'insert' | 'visual'
  // 触发按键
  keys: string
  // 执行动作
  action: string
}

// 示例配置
{
  "vim": {
    "leader": "<Space>",
    "keybindings": [
      { "mode": "normal", "keys": "j", "action": "gj" },  // j → 视觉行向下
      { "mode": "normal", "keys": "H", "action": "^" },   // H → 行首
      { "mode": "normal", "keys": "L", "action": "$" },   // L → 行末
      { "mode": "insert", "keys": "jk", "action": "<Esc>" }  // jk → 退出插入
    ]
  }
}
```

#### 4.2 Vim 模式的视觉反馈

```typescript
// Vim 状态在 UI 中的显示
function VimIndicator({ state }: { state: VimState }) {
  const label = state.mode === 'normal'
    ? `NORMAL${state.commandState.kind !== 'idle'
        ? ` (${formatCommandState(state.commandState)})`
        : ''}`
    : 'INSERT'

  const color = state.mode === 'normal' ? 'green' : 'cyan'

  return <Text color={color}>{label}</Text>
}
```

---

## 课后练习

1. 阅读 `src/vim/types.ts` 完整状态机类型定义
2. 添加一个新的 motion（如 `ge` — 单词末尾向后）
3. 实现 `dtx`（删除到字符 x）的 operator+motion 组合

## 延伸阅读

- Vim 官方文档： motion.txt, operator.txt, text-objects.txt
- `src/vim/types.ts` — 状态机类型定义（注释中已有完整的状态图）
- 终端转义序列详解
