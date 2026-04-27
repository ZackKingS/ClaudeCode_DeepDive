# 第X课：UserContext 与 SystemContext

**课时长度**：约45分钟

---

## 一、两种上下文的区别（10分钟）

### 1.1 概念对比

```
┌─────────────────────────────────────────────────────┐
│  UserContext vs SystemContext                            │
├─────────────────────────────────────────────────────┤
│                                                     │
│  UserContext：                                     │
│  • 来源：getUserContext()                          │
│  • 位置：API 请求的 user 参数                      │
│  • 内容：动态信息（Git 状态、最近文件等）          │
│  • 用途：补充用户输入                              │
│                                                     │
│  SystemContext：                                    │
│  • 来源：getSystemContext()                        │
│  • 位置：System Prompt 的附加内容                  │
│  • 内容：静态信息（架构图、项目知识等）            │
│  • 用途：提供系统级上下文                          │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 数据流向

```typescript
// 数据流向

interface ContextFlow {
  // 1. UserContext → prependUserContext → API user 参数
  userContext: {
    source: 'getUserContext()',
    target: 'API user parameter',
    position: 'messages[0]',
  }

  // 2. SystemContext → appendSystemContext → System Prompt
  systemContext: {
    source: 'getSystemContext()',
    target: 'System Prompt',
    position: 'system_prompt suffix',
  }
}
```

---

## 二、UserContext 详解（15分钟）

### 2.1 UserContext 内容

```typescript
// UserContext 内容

interface UserContext {
  // Git 状态
  git_status?: string
  git_branch?: string
  git_uncommitted?: string

  // 目录结构
  directory_structure?: string
  recent_files?: string

  // 项目信息
  project_name?: string
  language?: string

  // 其他
  cwd?: string
  hostname?: string
}

// 获取 UserContext
async function getUserContext(): Promise<{ [k: string]: string }> {
  const context: { [k: string]: string } = {}

  // 1. Git 状态
  context.git_status = await getGitStatus()

  // 2. 目录结构
  context.directory_structure = await getDirectoryStructure()

  // 3. 最近修改的文件
  context.recent_files = await getRecentFiles()

  // 4. 项目信息
  context.project_name = getProjectName()
  context.language = detectLanguage()

  return context
}
```

### 2.2 Git 状态注入

```typescript
// Git 状态注入

async function getGitStatus(): Promise<string> {
  const [branch, status, recentCommits] = await Promise.all([
    git.branch(),
    git.status(),
    git.log({ n: 3 }),
  ])

  return `
Current branch: ${branch}

Status:
${status}

Recent commits:
${recentCommits.map(c => `- ${c.hash.slice(0, 7)} ${c.message}`).join('\n')}
  `.trim()
}
```

### 2.3 目录结构

```typescript
// 目录结构

async function getDirectoryStructure(maxDepth = 3): Promise<string> {
  const structure = await generateDirectoryTree('.', {
    maxDepth,
    exclude: [
      'node_modules',
      '.git',
      'dist',
      'build',
      '__pycache__',
    ],
  })

  return structure
}

// 格式化目录树
function formatDirectoryTree(
  entries: DirectoryEntry[],
  indent = 0,
): string {
  let result = ''

  for (const entry of entries) {
    result += '  '.repeat(indent) + entry.name + '\n'

    if (entry.children && entry.depth < maxDepth) {
      result += formatDirectoryTree(entry.children, indent + 1)
    }
  }

  return result
}
```

---

## 三、SystemContext 详解（15分钟）

### 3.1 SystemContext 内容

```typescript
// SystemContext 内容

interface SystemContext {
  // 架构图
  architecture_diagram?: string

  // 代码所有权
  code_ownership?: string

  // 项目知识
  project_knowledge?: string

  // 额外上下文
  additional_context?: string
}

// 获取 SystemContext
async function getSystemContext(): Promise<{ [k: string]: string }> {
  const context: { [k: string]: string } = {}

  // 1. 架构图
  if (fs.existsSync('.claude/architecture.md')) {
    context.architecture_diagram = await fs.readFile(
      '.claude/architecture.md',
      'utf-8'
    )
  }

  // 2. 代码所有权
  if (fs.existsSync('CODEOWNERS')) {
    context.code_ownership = await fs.readFile('CODEOWNERS', 'utf-8')
  }

  // 3. 项目知识
  if (fs.existsSync('.claude/knowledge.md')) {
    context.project_knowledge = await fs.readFile(
      '.claude/knowledge.md',
      'utf-8'
    )
  }

  return context
}
```

### 3.2 SystemContext 注入

```typescript
// SystemContext 注入

function appendSystemContext(
  systemPrompt: SystemPrompt,
  systemContext: { [k: string]: string },
): SystemPrompt {
  const contextParts: string[] = []

  for (const [key, value] of Object.entries(systemContext)) {
    contextParts.push(`## ${formatKey(key)}\n\n${value}`)
  }

  if (contextParts.length === 0) {
    return systemPrompt
  }

  const contextText = contextParts.join('\n\n')

  return asSystemPrompt([...systemPrompt, `\n\n## Additional Context\n\n${contextText}`])
}

// 格式化 key
function formatKey(key: string): string {
  return key
    .split('_')
    .map(word => word.charAt(0).toUpperCase() + word.slice(1))
    .join(' ')
}
```

---

## 四、上下文注入时机（5分钟）

### 4.1 注入流程

```typescript
// 上下文注入流程

async function prepareContext() {
  // 1. 获取 UserContext
  const userContext = await getUserContext()

  // 2. 获取 SystemContext
  const systemContext = await getSystemContext()

  // 3. 组合到 System Prompt
  const systemPrompt = asSystemPrompt([
    ...defaultSystemPrompt,
    appendSystemContext('', systemContext),
  ])

  // 4. UserContext 注入到消息
  const messagesWithContext = prependUserContext(
    messages,
    userContext
  )

  return {
    systemPrompt,
    messages: messagesWithContext,
  }
}

// UserContext 注入
function prependUserContext(
  messages: Message[],
  userContext: { [k: string]: string },
): Message[] {
  if (Object.keys(userContext).length === 0) {
    return messages
  }

  const contextText = Object.entries(userContext)
    .map(([key, value]) => `${formatKey(key)}:\n${value}`)
    .join('\n\n')

  const contextMessage: Message = {
    type: 'user',
    uuid: crypto.randomUUID(),
    timestamp: Date.now(),
    message: {
      role: 'user',
      content: `## Context\n\n${contextText}`,
    },
  }

  return [contextMessage, ...messages]
}
```

---

## 五、最佳实践（5分钟）

### 5.1 上下文优化原则

```typescript
// 上下文优化原则

const CONTEXT_OPTIMIZATION = {
  // 1. UserContext 保持简洁
  userContext: [
    '只包含动态变化的信息',
    '避免重复内容',
    '限制长度',
  ],

  // 2. SystemContext 保持结构化
  systemContext: [
    '使用 Markdown 格式',
    '分层组织内容',
    '定期更新',
  ],

  // 3. 避免冗余
  avoidRedundancy: [
    '不要在两处都写相同内容',
    '静态信息放 SystemContext',
    '动态信息放 UserContext',
  ],
}
```

---

## 六、本课小结

```
┌─────────────────────────────────────┐
│         第X课 关键概念               │
├─────────────────────────────────────┤
│ ✅ UserContext vs SystemContext  │
│ ✅ UserContext 内容与注入       │
│ ✅ SystemContext 内容与注入     │
│ ✅ 上下文注入时机             │
│ ✅ 最佳实践                 │
└─────────────────────────────────────┘

选择原则：
┌─────────────────────────────────────┐
│  UserContext: 动态信息          │
│  SystemContext: 静态信息        │
└─────────────────────────────────────┘
```

---

*第X课完成*
