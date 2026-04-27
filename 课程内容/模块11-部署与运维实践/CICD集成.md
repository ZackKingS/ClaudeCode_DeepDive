# 第35课：CI/CD 集成

**课时长度**：约50分钟

---

## 一、CI/CD 概述（10分钟）

### 1.1 为什么需要 CI/CD？

```
┌─────────────────────────────────────────────────────┐
│  CI/CD 带来的价值                                      │
├─────────────────────────────────────────────────────┤
│                                                     │
│  持续集成（CI）：                                     │
│  • 每次提交自动运行测试                              │
│  • 快速发现集成问题                                  │
│  • 保证代码质量                                      │
│                                                     │
│  持续部署（CD）：                                     │
│  • 自动部署到测试环境                                │
│  • 快速发布新功能                                    │
│  • 减少人工错误                                      │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 CCB CI/CD 流程

```
┌─────────────────────────────────────────────────────┐
│  CCB CI/CD 流程                                       │
├─────────────────────────────────────────────────────┤
│                                                     │
│  代码提交 → 构建镜像 → 运行测试                       │
│                    ↓                                  │
│              代码审查 ←─ Lint/TypeCheck               │
│                    ↓                                  │
│              单元测试                                  │
│                    ↓                                  │
│              集成测试                                  │
│                    ↓                                  │
│              E2E 测试                                 │
│                    ↓                                  │
│              构建产物 → 推送到镜像仓库                 │
│                    ↓                                  │
│              部署到测试环境                           │
│                    ↓                                  │
│              部署到生产环境（需要审批）               │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 二、GitHub Actions 配置（15分钟）

### 2.1 基础配置

```yaml
# .github/workflows/ci.yml

name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  BUN_VERSION: '1.1.0'

jobs:
  # 代码检查
  lint:
    name: Lint & TypeCheck
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Bun
        uses: oven-sh/setup-bun@v1
        with:
          bun-version: ${{ env.BUN_VERSION }}

      - name: Install dependencies
        run: bun install --frozen-lockfile

      - name: Lint
        run: bun run lint

      - name: TypeCheck
        run: bun run typecheck

      - name: Check unused dependencies
        run: bun run check:unused

  # 单元测试
  test:
    name: Unit Tests
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v4

      - name: Setup Bun
        uses: oven-sh/setup-bun@v1
        with:
          bun-version: ${{ env.BUN_VERSION }}

      - name: Install dependencies
        run: bun install --frozen-lockfile

      - name: Run tests
        run: bun test --coverage

      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          files: ./coverage/lcov.info
          fail_ci_if_error: false

  # E2E 测试
  e2e:
    name: E2E Tests
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v4

      - name: Setup Bun
        uses: oven-sh/setup-bun@v1
        with:
          bun-version: ${{ env.BUN_VERSION }}

      - name: Install dependencies
        run: bun install --frozen-lockfile

      - name: Build
        run: bun run build

      - name: Run E2E tests
        run: bun run test:e2e
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}

  # 构建 Docker 镜像
  docker:
    name: Build Docker Image
    runs-on: ubuntu-latest
    needs: e2e
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:latest
            ghcr.io/${{ github.repository }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

### 2.2 高级配置

```yaml
# .github/workflows/advanced.yml

name: Advanced CI/CD

on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Deployment environment'
        required: true
        type: choice
        options:
          - staging
          - production

# 防止并发部署
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  # Matrix 构建
  test-matrix:
    name: Test on ${{ matrix.os }}
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
        node-version: [18, 20]
        exclude:
          - os: macos-latest
            node-version: 18
    steps:
      - uses: actions/checkout@v4
      - name: Use Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      - name: Run tests
        run: bun test

  # 性能测试
  performance:
    name: Performance Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Bun
        uses: oven-sh/setup-bun@v1
      - name: Build
        run: bun run build
      - name: Run benchmarks
        run: bun run benchmark
      - name: Upload results
        uses: actions/upload-artifact@v4
        with:
          name: benchmark-results
          path: benchmark.json

  # 安全扫描
  security:
    name: Security Scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Trivy
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'sarif'
          output: 'trivy-results.sarif'
      - name: Upload to GitHub Security
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'
```

---

## 三、自动化测试流程（10分钟）

### 3.1 测试分层策略

```typescript
// 测试分层配置

const TEST_LAYERS = {
  // 1. 单元测试
  unit: {
    pattern: '**/*.test.ts',
    coverage: true,
    parallel: true,
    timeout: 10000,
  },

  // 2. 集成测试
  integration: {
    pattern: '**/integration/**/*.test.ts',
    coverage: false,
    parallel: false,
    timeout: 60000,
  },

  // 3. E2E 测试
  e2e: {
    pattern: '**/e2e/**/*.test.ts',
    coverage: false,
    parallel: false,
    timeout: 300000,
  },
}
```

### 3.2 自动化测试流程

```yaml
# 测试流程配置

name: Test Pipeline

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Bun
        uses: oven-sh/setup-bun@v1

      - name: Run unit tests
        run: bun run test:unit --reporter=junit > test-results.xml

      - name: Run integration tests
        run: bun run test:integration

      - name: Publish JUnit results
        uses: dorny/test-reporter@v1
        with:
          name: Unit Tests
          path: test-results.xml
          reporter: java-junit

      - name: Generate coverage report
        run: bun run test:coverage
        if: always()

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v4
        with:
          token: ${{ secrets.CODECOV_TOKEN }}
```

### 3.3 测试报告

```typescript
// 测试报告生成

interface TestReport {
  summary: {
    total: number
    passed: number
    failed: number
    skipped: number
    duration: number
  }

  coverage: {
    statements: number
    branches: number
    functions: number
    lines: number
  }

  failures: Array<{
    test: string
    error: string
    stack: string
  }>

  timeline: Array<{
    timestamp: number
    event: string
  }>
}

// 生成报告
function generateTestReport(results: TestResults): TestReport {
  return {
    summary: {
      total: results.tests.length,
      passed: results.passed,
      failed: results.failed,
      skipped: results.skipped,
      duration: results.duration,
    },

    coverage: calculateCoverage(results),

    failures: results.failures.map(f => ({
      test: f.name,
      error: f.error.message,
      stack: f.error.stack,
    })),

    timeline: results.events,
  }
}
```

---

## 四、构建产物的发布（10分钟）

### 4.1 发布流程

```yaml
# .github/workflows/release.yml

name: Release

on:
  push:
    tags:
      - 'v*.*.*'

jobs:
  release:
    name: Create Release
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Get version
        id: version
        run: echo "VERSION=${tag#v}" >> $GITHUB_OUTPUT
        env:
          tag: ${{ github.ref_name }}

      - name: Setup Bun
        uses: oven-sh/setup-bun@v1

      - name: Install dependencies
        run: bun install --frozen-lockfile

      - name: Build
        run: bun run build

      - name: Run tests
        run: bun test

      - name: Create ZIP artifact
        run: |
          mkdir -p release
          zip -r release/claude-code-${{ steps.version.outputs.VERSION }}-linux-x64.zip dist/

      - name: Create checksum
        run: |
          cd release
          sha256sum *.zip > checksums.txt

      - name: Create GitHub Release
        uses: softprops/action-gh-release@v1
        with:
          files: release/*
          generate_release_notes: true
          draft: false
          prerelease: ${{ contains(github.ref, 'alpha') || contains(github.ref, 'beta') }}

      - name: Publish to NPM
        if: steps.version.outputs.VERSION != '0.0.0'
        run: |
          echo "//registry.npmjs.org/:_authToken=${{ secrets.NPM_TOKEN }}" >> ~/.npmrc
          npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}

      - name: Publish to Docker Hub
        uses: docker/metadata-action@v5
        with:
          images: claude-code-best/claude-code
          tags: type=semver,pattern={{version}}
        env:
          DOCKER_BUILDKIT: 1
        with:
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

### 4.2 版本管理

```bash
#!/bin/bash
# release.sh - 自动化发布脚本

set -e

# 1. 确保在 main 分支
git checkout main
git pull origin main

# 2. 确定版本号
CURRENT_VERSION=$(git describe --tags --abbrev=0)
echo "Current version: $CURRENT_VERSION"

# 3. 选择发布类型
echo "Select release type:"
echo "1. Patch (bug fixes)"
echo "2. Minor (new features)"
echo "3. Major (breaking changes)"
read -p "Enter choice: " choice

# 4. 计算新版本
case $choice in
  1) NEW_VERSION=$(semver bump patch $CURRENT_VERSION);;
  2) NEW_VERSION=$(semver bump minor $CURRENT_VERSION);;
  3) NEW_VERSION=$(semver bump major $CURRENT_VERSION);;
  *) echo "Invalid choice"; exit 1;;
esac

echo "New version: $NEW_VERSION"

# 5. 更新版本文件
sed -i "s/\"version\": \"$CURRENT_VERSION\"/\"version\": \"$NEW_VERSION\"/" package.json

# 6. 提交更改
git add package.json
git commit -m "chore: bump version to $NEW_VERSION"

# 7. 创建标签
git tag v$NEW_VERSION

# 8. 推送
git push origin main --tags

echo "Release $NEW_VERSION created and pushed!"
```

---

## 五、版本管理与更新策略（5分钟）

### 5.1 语义化版本

```
┌─────────────────────────────────────────────────────┐
│  语义化版本 (Semantic Versioning)                         │
├─────────────────────────────────────────────────────┤
│                                                     │
│  主版本.次版本.修订版本                              │
│  MAJOR  .MINOR  .PATCH                              │
│                                                     │
│  MAJOR: 不兼容的 API 变更                          │
│  MINOR: 向后兼容的新功能                            │
│  PATCH: 向后兼容的问题修复                          │
│                                                     │
│  示例：                                            │
│  1.2.3 → 1.2.4 (补丁版本)                        │
│  1.2.3 → 1.3.0 (次版本)                         │
│  1.2.3 → 2.0.0 (主版本)                          │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 5.2 渐进式更新策略

```yaml
# 渐进式更新配置

# canary-deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: claude-code-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: claude-code
      track: canary
  template:
    spec:
      containers:
        - name: claude-code
          image: claude-code:latest
          resources:
            limits:
              cpu: "500m"
              memory: "512Mi"
---
# 生产部署
apiVersion: apps/v1
kind: Deployment
metadata:
  name: claude-code-production
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: claude-code
      track: production
  template:
    spec:
      containers:
        - name: claude-code
          image: claude-code:stable
```

---

## 六、本课小结

```
┌─────────────────────────────────────┐
│         第35课 关键概念               │
├─────────────────────────────────────┤
│ ✅ CI/CD 概述与价值                 │
│ ✅ GitHub Actions 配置             │
│ ✅ 自动化测试流程                 │
│ ✅ 构建产物发布                   │
│ ✅ 版本管理策略                   │
└─────────────────────────────────────┘

CI/CD 最佳实践：
┌─────────────────────────────────────┐
│  1. 每次提交都运行测试           │
│  2. 保持构建快速                │
│  3. 使用语义化版本              │
│  4. 渐进式部署                 │
│  5. 保持环境一致              │
└─────────────────────────────────────┘
```

---

*第35课完成*

---

## 模块十一总结

```
┌─────────────────────────────────────┐
│    模块十一：部署与运维实践           │
├─────────────────────────────────────┤
│                                     │
│  第34课：Docker 部署指南           │
│  ├── 基础镜像选择                 │
│  ├── 多架构构建                   │
│  ├── 环境变量配置                 │
│  ├── 健康检查与日志               │
│  └── Docker 最佳实践             │
│                                     │
│  第35课：CI/CD 集成               │
│  ├── GitHub Actions 配置          │
│  ├── 自动化测试流程              │
│  ├── 构建产物发布                │
│  └── 版本管理策略                │
│                                     │
└─────────────────────────────────────┘
```

*模块十一完成*
