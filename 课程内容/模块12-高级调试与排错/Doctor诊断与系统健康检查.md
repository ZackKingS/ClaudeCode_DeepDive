# 模块十二：高级调试与排错

## 第51课：Doctor 诊断与系统健康检查

**课时长度**：约45分钟

---

### 一、Doctor 命令架构（12分钟）

#### 1.1 什么是 Doctor？

**Doctor 是 Claude Code 的系统诊断工具**，类似于 `brew doctor` 或 `git doctor`，用于：

- 检查系统配置是否正确
- 发现问题并给出修复建议
- 验证网络连通性
- 报告环境信息

```
┌─────────────────────────────────────────────────┐
│  doctor 诊断流程                                  │
│                                                  │
│  claude doctor                                   │
│       │                                          │
│       ▼                                          │
│  ┌─────────┐  ┌──────────┐  ┌──────────────┐     │
│  │ 环境检查 │→│ 配置检查  │→│ 网络连通性检查 │     │
│  └─────────┘  └──────────┘  └──────────────┘    │
│       │             │               │            │
│       ▼             ▼               ▼            │
│  ┌─────────┐  ┌──────────┐  ┌──────────────┐   │
│  │ 权限检查 │→│ Provider │→│ 依赖完整性    │   │
│  └─────────┘  └──────────┘  └──────────────┘   │
│                                                  │
└─────────────────────────────────────────────────┘
```

#### 1.2 命令入口

```typescript
// src/commands/doctor/doctor.tsx
import { Command } from 'commander'

program
  .command('doctor')
  .description('诊断系统问题并给出修复建议')
  .option('--verbose', '显示详细信息')
  .option('--fix', '自动修复可解决的问题')
  .action(async (options) => {
    const doctor = new Doctor(options)
    await doctor.run()
  })
```

**【关键】Doctor 的设计哲学**：**安全的自检** —— 只读取不修改（除非显式传入 --fix）

---

### 二、检查项体系（15分钟）

#### 2.1 检查项接口设计

```typescript
// 每个检查项是一个独立的模块
interface CheckItem {
  // 唯一标识
  name: string

  // 检查项描述
  description: string

  // 严重级别
  severity: 'error' | 'warning' | 'info'

  // 执行检查
  check(): Promise<CheckResult>

  // 可选：自动修复
  fix?(): Promise<FixResult>
}

type CheckResult = {
  status: 'pass' | 'fail' | 'warn'
  message: string
  details?: string
}

type FixResult = {
  success: boolean
  message: string
}
```

#### 2.2 主要检查项

**环境检查**：

```typescript
class BunVersionCheck implements CheckItem {
  name = 'bun_version'
  description = '检查 Bun 运行时版本'
  severity = 'error'

  async check(): Promise<CheckResult> {
    const version = process.versions.bun
    const required = '1.0.0'

    if (!version) {
      return {
        status: 'fail',
        message: '未检测到 Bun 运行时'
      }
    }

    if (semver.lt(version, required)) {
      return {
        status: 'warn',
        message: `Bun 版本 ${version} 低于建议版本 ${required}`
      }
    }

    return { status: 'pass', message: `Bun ${version}` }
  }

  async fix(): Promise<FixResult> {
    // 建议升级命令
    return {
      success: true,
      message: '请运行: bun upgrade'
    }
  }
}
```

**配置检查**：

```typescript
class ConfigCheck implements CheckItem {
  name = 'config_integrity'
  description = '检查配置文件完整性'
  severity = 'warning'

  async check(): Promise<CheckResult> {
    const issues: string[] = []

    // 检查 settings.json
    if (!fs.existsSync(getSettingsPath())) {
      issues.push('settings.json 不存在，将使用默认配置')
    }

    // 检查 API Key
    if (!process.env.ANTHROPIC_API_KEY) {
      issues.push('ANTHROPIC_API_KEY 未设置')
    }

    // 检查 CLAUDE.md
    if (!fs.existsSync('.claude/CLAUDE.md')) {
      // 可选，不强制
    }

    if (issues.length === 0) {
      return { status: 'pass', message: '配置完整' }
    }

    return {
      status: issues.length > 2 ? 'fail' : 'warn',
      message: `发现 ${issues.length} 个问题`,
      details: issues.join('\n')
    }
  }
}
```

**网络连通性检查**：

```typescript
class NetworkCheck implements CheckItem {
  name = 'network_connectivity'
  description = '检查 API endpoint 连通性'
  severity = 'error'

  async check(): Promise<CheckResult> {
    const endpoints = [
      { name: 'Anthropic API', url: 'https://api.anthropic.com' },
      { name: 'MCP Registry', url: 'https://registry.mcp.com' },
    ]

    const results = await Promise.all(
      endpoints.map(async (ep) => {
        try {
          const resp = await fetch(ep.url, { method: 'HEAD' })
          return `${ep.name}: ${resp.status}`
        } catch {
          return `${ep.name}: 不可达`
        }
      })
    )

    const failures = results.filter(r => r.includes('不可达'))
    if (failures.length > 0) {
      return {
        status: 'warn',
        message: `部分端点不可达`,
        details: failures.join('\n')
      }
    }

    return { status: 'pass', message: '所有端点可达' }
  }
}
```

---

### 三、检查项注册与执行（10分钟）

#### 3.1 注册机制

```typescript
class Doctor {
  private checks: CheckItem[] = []

  constructor() {
    // 注册所有检查项
    this.checks = [
      new BunVersionCheck(),
      new ConfigCheck(),
      new NetworkCheck(),
      new PermissionCheck(),
      new ProviderCheck(),
      new DependencyCheck(),
      // ...
    ]
  }

  async run() {
    console.log('🔍 Claude Code 系统诊断\n')

    for (const check of this.checks) {
      process.stdout.write(`  ${check.description}... `)

      try {
        const result = await check.check()

        // 根据状态输出不同颜色
        switch (result.status) {
          case 'pass':
            process.stdout.write('✓ 通过\n')
            break
          case 'fail':
            process.stdout.write('✗ 失败\n')
            break
          case 'warn':
            process.stdout.write('! 警告\n')
            break
        }

        if (result.status !== 'pass' && result.details) {
          console.log(`    ${result.details}`)
        }
      } catch (e) {
        process.stdout.write('✗ 异常\n')
        console.log(`    ${(e as Error).message}`)
      }
    }
  }
}
```

#### 3.2 自动修复

```typescript
async function autoFix(checks: CheckItem[]) {
  let fixed = 0
  let failed = 0

  for (const check of checks) {
    const result = await check.check()
    if (result.status === 'pass') continue

    if (check.fix) {
      console.log(`\n  尝试修复: ${check.description}`)
      try {
        const fixResult = await check.fix()
        if (fixResult.success) {
          console.log(`  ✓ ${fixResult.message}`)
          fixed++
        } else {
          console.log(`  ✗ ${fixResult.message}`)
          failed++
        }
      } catch {
        console.log(`  ✗ 自动修复失败`)
        failed++
      }
    }
  }

  console.log(`\n  修复完成: ${fixed} 成功, ${failed} 失败`)
}
```

---

### 四、诊断信息的输出与报告（8分钟）

#### 4.1 输出格式

```
$ claude doctor

🔍 Claude Code 系统诊断

  检查 Bun 运行时版本... ✓ 通过
  检查配置文件完整性... ✓ 通过
  检查 API endpoint 连通性... ! 警告
    Anthropic API: 200
    MCP Registry: 不可达
  检查文件权限... ✓ 通过
  检查 Provider 配置... ✓ 通过
  检查依赖完整性... ✓ 通过

结果: 1 个警告 (可通过 --verbose 查看详情)
```

#### 4.2 Machine-readable 输出

```typescript
// --json 参数输出 JSON 格式
interface DoctorReport {
  timestamp: string
  version: string
  summary: {
    pass: number
    fail: number
    warn: number
  }
  checks: Array<{
    name: string
    status: 'pass' | 'fail' | 'warn'
    message: string
    details?: string
  }>
  environment: {
    platform: string
    bunVersion: string
    nodeVersion: string
    memoryUsage: number
  }
}
```

---

## 课后练习

1. 运行 `claude doctor` 查看你的系统诊断结果
2. 添加一个新的检查项：验证 CLAUDE.md 文件是否存在
3. 实现一个简单的诊断工具，检查项目的 package.json 依赖完整性

## 延伸阅读

- `brew doctor` 的设计模式
- 系统健康检查的最佳实践
- 可观测性工程模式

