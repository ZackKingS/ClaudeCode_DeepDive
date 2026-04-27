# 第34课：Docker 部署指南

**课时长度**：约55分钟

---

## 一、Docker 部署概述（10分钟）

### 1.1 为什么需要 Docker 部署？

```
┌─────────────────────────────────────────────────────┐
│  Docker 部署的优势                                       │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. 环境一致性                                      │
│     开发环境 = 测试环境 = 生产环境                    │
│                                                     │
│  2. 隔离性                                          │
│     不同项目使用不同依赖版本，互不影响                 │
│                                                     │
│  3. 可移植性                                        │
│     一次构建，到处运行                              │
│                                                     │
│  4. 资源控制                                        │
│     精确控制 CPU、内存、网络                         │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 CCB Docker 部署架构

```dockerfile
# CCB Docker 部署架构

┌─────────────────────────────────────────────────────┐
│  CCB Docker 容器                                      │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │           CCB Application                   │   │
│  │  ├── Claude Code Best CLI                  │   │
│  │  ├── React/Ink UI                         │   │
│  │  └── Built-in Tools                       │   │
│  └─────────────────────────────────────────────┘   │
│                        │                              │
│  ┌─────────────────────────────────────────────┐   │
│  │           Bun Runtime                         │   │
│  │  └── Node.js 兼容层                         │   │
│  └─────────────────────────────────────────────┘   │
│                        │                              │
│  ┌─────────────────────────────────────────────┐   │
│  │           Base Image: oven/bun               │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 二、基础镜像选择（15分钟）

### 2.1 镜像选择原则

**【关键】选择合适的镜像是部署的第一步。**

```dockerfile
# CCB 基础镜像选择

# ❌ 不推荐：使用 Node.js
FROM node:20-alpine
# 问题：体积大，启动慢，不支持部分 Bun 特性

# ❌ 不推荐：使用过时 Bun 版本
FROM oven/bun:1.0.0-alpine
# 问题：版本过旧，可能缺少安全补丁

# ✅ 推荐：使用最新稳定版 Bun
FROM oven/bun:1.1.0-alpine
# 优点：体积小，启动快，安全性好

# ✅ 最佳：使用 Debian 版本（兼容性更好）
FROM oven/bun:1.1.0-debian
# 优点：兼容性最好，适合复杂项目
```

### 2.2 多架构构建

```dockerfile
# 多架构构建支持

# 使用 Buildx 支持多架构
FROM --platform=$BUILDPLATFORM oven/bun:1.1.0 AS base

# 设置平台特定的依赖
ARG TARGETOS
ARG TARGETARCH

# 安装平台特定工具
RUN if [ "$TARGETOS" = "linux" ] && [ "$TARGETARCH" = "amd64" ]; then \
      apt-get update && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        git \
      && rm -rf /var/lib/apt/lists/*; \
    fi

# 多平台构建命令
# docker buildx build \
#   --platform linux/amd64,linux/arm64 \
#   --tag claude-code-best:latest \
#   --push \
#   .
```

### 2.3 完整 Dockerfile 示例

```dockerfile
# CCB 完整 Dockerfile

# Stage 1: Builder
FROM oven/bun:1.1.0 AS builder

WORKDIR /app

# 复制 package.json
COPY package.json bun.lockb* ./

# 安装依赖（利用缓存）
RUN bun install --frozen-lockfile

# 复制源码
COPY . .

# 构建
RUN bun run build

# Stage 2: Runner
FROM oven/bun:1.1.0 AS runner

# 安装运行时依赖
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    curl \
    git \
    less \
    && rm -rf /var/lib/apt/lists/*

# 创建非 root 用户
RUN groupadd -r ccb && useradd -r -g ccb ccb

WORKDIR /app

# 从 builder 复制构建产物
COPY --from=builder --chown=ccb:ccb /app/dist ./dist
COPY --from=builder --chown=ccb:ccb /app/node_modules ./node_modules
COPY --from=builder --chown=ccb:ccb /app/package.json ./package.json

# 切换到非 root 用户
USER ccb

# 健康检查
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1

# 默认命令
ENTRYPOINT ["bun", "run", "dist/cli.js"]
CMD ["--help"]
```

---

## 三、环境变量配置（10分钟）

### 3.1 环境变量最佳实践

```dockerfile
# 环境变量配置

# ❌ 不推荐：硬编码密钥
ENV ANTHROPIC_API_KEY=sk-ant-xxxxxxx
# 风险：密钥暴露在镜像中

# ✅ 推荐：运行时注入
ENV ANTHROPIC_API_KEY=""
# 运行时通过 docker run -e 或 secrets 注入

# ✅ 最佳：使用 Docker Secrets
ENV API_KEY_FILE=/run/secrets/api_key

# 多环境配置
ARG ENVIRONMENT=production
ENV NODE_ENV=${ENVIRONMENT}

# 条件配置
RUN if [ "$ENVIRONMENT" = "development" ]; then \
      bun install; \
    fi
```

### 3.2 Docker Compose 配置

```yaml
# docker-compose.yml

version: '3.8'

services:
  claude-code:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: claude-code
    environment:
      # API 配置
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - ANTHROPIC_BASE_URL=${ANTHROPIC_BASE_URL:-https://api.anthropic.com}

      # 功能开关
      - FEATURE_VOICE_MODE=${FEATURE_VOICE_MODE:-false}
      - FEATURE_TEAMMATE=${FEATURE_TEAMMATE:-false}

      # 监控配置
      - LANGFUSE_PUBLIC_KEY=${LANGFUSE_PUBLIC_KEY}
      - LANGFUSE_SECRET_KEY=${LANGFUSE_SECRET_KEY}
      - LANGFUSE_HOST=${LANGFUSE_HOST:-https://cloud.langfuse.com}

      # 日志配置
      - LOG_LEVEL=${LOG_LEVEL:-info}
      - SENTRY_DSN=${SENTRY_DSN}

    volumes:
      # 持久化数据
      - claude-data:/home/ccb/.claude
      - ./projects:/projects

    ports:
      - "8080:8080"  # HTTP API
      - "9229:9229"  # Debug port

    restart: unless-stopped

    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s

    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 2G
        reservations:
          cpus: '0.5'
          memory: 512M

volumes:
  claude-data:
```

### 3.3 配置管理策略

```typescript
// 配置管理策略

interface ConfigManagement {
  // 1. 分层配置
  layers: {
    base: '基础配置，默认值',
    environment: '环境特定配置',
    secret: '敏感配置，通过 secrets 注入',
    runtime: '运行时配置，通过 -e 注入',
  }

  // 2. 配置优先级
  priority: [
    '命令行参数 > 环境变量 > 配置文件 > 默认值',
  ]

  // 3. 配置验证
  validation: {
    required: ['ANTHROPIC_API_KEY'],
    optional: ['LOG_LEVEL', 'LANGFUSE_HOST'],
    types: {
      'ANTHROPIC_API_KEY': 'string',
      'LOG_LEVEL': 'debug|info|warn|error',
      'MAX_TOKENS': 'number',
    },
  }
}
```

---

## 四、健康检查与日志（10分钟）

### 4.1 健康检查实现

```typescript
// 健康检查端点

// src/health.ts

import express from 'express'

const app = express()

// 健康检查端点
app.get('/health', async (req, res) => {
  const checks = {
    uptime: process.uptime(),
    timestamp: new Date().toISOString(),
    checks: {
      api: await checkAPI(),
      database: await checkDatabase(),
      disk: checkDisk(),
      memory: checkMemory(),
    },
  }

  const isHealthy = Object.values(checks.checks).every(
    check => check.status === 'ok'
  )

  res.status(isHealthy ? 200 : 503).json({
    status: isHealthy ? 'healthy' : 'unhealthy',
    ...checks,
  })
})

// 检查函数
async function checkAPI(): Promise<HealthCheck> {
  try {
    // 检查 API 连接
    const response = await fetch('https://api.anthropic.com/health')
    return { status: response.ok ? 'ok' : 'error' }
  } catch {
    return { status: 'error', message: 'API unreachable' }
  }
}

function checkMemory(): HealthCheck {
  const usage = process.memoryUsage()
  const heapUsedMB = Math.round(usage.heapUsed / 1024 / 1024)
  const heapTotalMB = Math.round(usage.heapTotal / 1024 / 1024)

  return {
    status: heapUsedMB / heapTotalMB < 0.9 ? 'ok' : 'warning',
    heapUsedMB,
    heapTotalMB,
  }
}
```

### 4.2 日志配置

```typescript
// 日志配置

// src/utils/logger.ts

import pino from 'pino'

const logLevel = process.env.LOG_LEVEL || 'info'

export const logger = pino({
  level: logLevel,
  formatters: {
    level: (label) => ({ level: label }),
  },
  timestamp: pino.stdTimeFunctions.isoTime,
  base: {
    pid: process.pid,
    hostname: process.env.HOSTNAME,
  },
  // 生产环境输出 JSON
  ...(process.env.NODE_ENV === 'production' && {
    transport: {
      target: 'pino-pretty',
      options: {
        colorize: false,
        translateTime: 'SYS:standard',
      },
    },
  }),
})

// Docker 日志格式
export const dockerLogger = {
  log: (level: string, message: string, meta?: object) => {
    console.log(JSON.stringify({
      log: message,
      level,
      ...meta,
      time: new Date().toISOString(),
    }))
  },
}
```

### 4.3 日志收集

```yaml
# Docker Logging 配置

# docker-compose.yml
services:
  claude-code:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
        labels: "service"

    # 使用 Fluentd 收集日志
    # logging:
    #   driver: "fluentd"
    #   options:
    #     fluentd-address: localhost:24224
    #     tag: claude-code.{{.Name}}
```

---

## 五、Docker 最佳实践（10分钟）

### 5.1 安全最佳实践

```dockerfile
# Docker 安全最佳实践

# 1. 使用非 root 用户
RUN groupadd -r appgroup && useradd -r -g appgroup appuser
USER appuser

# 2. 只使用必要的权限
RUN apt-get install -y --no-install-recommends \
    curl \
    ca-certificates

# 3. 不缓存包管理器缓存
RUN apt-get update && \
    apt-get install -y --no-install-recommends && \
    rm -rf /var/lib/apt/lists/*

# 4. 不在镜像中存储密钥
# 使用运行时环境变量或 Docker Secrets

# 5. 使用特定版本的包
RUN bun install --frozen-lockfile

# 6. 扫描漏洞
# docker scout cves claude-code:latest
```

### 5.2 性能最佳实践

```dockerfile
# Docker 性能最佳实践

# 1. 利用构建缓存
# 总是先复制依赖文件，再复制源码

# ❌ 错误
COPY . .
RUN bun install

# ✅ 正确
COPY package.json bun.lockb* ./
RUN bun install
COPY . .

# 2. 多阶段构建
# 减小最终镜像大小

# 3. 使用 .dockerignore
# .dockerignore
# node_modules
# dist
# .git
# *.md
# tests

# 4. 并行处理
RUN bun install --parallel

# 5. 优化层数
# 合并 RUN 指令
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    curl \
    git \
    && rm -rf /var/lib/apt/lists/*
```

### 5.3 完整部署清单

```bash
#!/bin/bash
# deploy.sh - 部署脚本

set -e

# 1. 构建镜像
echo "Building Docker image..."
docker build -t claude-code:${VERSION} .

# 2. 运行测试
echo "Running tests..."
docker run --rm claude-code:${VERSION} bun test

# 3. 推送到镜像仓库
echo "Pushing to registry..."
docker tag claude-code:${VERSION} ${REGISTRY}/claude-code:${VERSION}
docker push ${REGISTRY}/claude-code:${VERSION}

# 4. 部署到服务器
echo "Deploying..."
docker-compose -f docker-compose.yml up -d

# 5. 健康检查
echo "Health check..."
for i in {1..10}; do
  if curl -f http://localhost:8080/health; then
    echo "Deployment successful!"
    exit 0
  fi
  echo "Waiting for service to be ready..."
  sleep 5
done

echo "Health check failed!"
exit 1
```

---

## 六、本课小结

```
┌─────────────────────────────────────┐
│         第34课 关键概念               │
├─────────────────────────────────────┤
│ ✅ Docker 部署优势                 │
│ ✅ 基础镜像选择                   │
│ ✅ 多架构构建                     │
│ ✅ 环境变量配置                   │
│ ✅ 健康检查与日志               │
│ ✅ 安全与性能最佳实践           │
└─────────────────────────────────────┘

Dockerfile 最佳实践：
┌─────────────────────────────────────┐
│  1. 使用非 root 用户              │
│  2. 多阶段构建减小体积           │
│  3. 利用构建缓存                │
│  4. 敏感信息通过 secrets 注入   │
│  5. 添加健康检查               │
│  6. 使用 .dockerignore         │
└─────────────────────────────────────┘
```

---

*第34课完成*
