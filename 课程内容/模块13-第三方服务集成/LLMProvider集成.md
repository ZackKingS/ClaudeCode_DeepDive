# 第38课：LLM Provider 集成

**课时长度**：约55分钟

---

## 一、多 Provider 架构概述（10分钟）

### 1.1 为什么需要多 Provider？

```
┌─────────────────────────────────────────────────────┐
│  多 Provider 架构价值                                     │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. 成本优化                                        │
│     • 简单任务用便宜模型                              │
│     • 复杂任务用强大模型                            │
│                                                     │
│  2. 可靠性保障                                     │
│     • 主备切换                                      │
│     • 负载均衡                                      │
│                                                     │
│  3. 合规需求                                       │
│     • 数据本地化                                    │
│     • 私有化部署                                    │
│                                                     │
│  4. 功能差异                                       │
│     • 不同 Provider 支持不同功能                     │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 CCB Provider 架构

```typescript
// CCB Provider 架构

interface LLMProvider {
  name: string
  models: Model[]

  // 核心能力
  chat(messages: Message[]): Promise<ChatResponse>
  embed(text: string): Promise<Embedding>
  countTokens(text: string): number

  // 配置
  configure(config: ProviderConfig): void
}

class ProviderRegistry {
  private providers: Map<string, LLMProvider> = new Map()

  register(name: string, provider: LLMProvider) {
    this.providers.set(name, provider)
  }

  get(name: string): LLMProvider {
    const provider = this.providers.get(name)
    if (!provider) {
      throw new Error(`Provider not found: ${name}`)
    }
    return provider
  }

  // 自动选择
  selectForModel(model: string): LLMProvider {
    for (const provider of this.providers.values()) {
      if (provider.models.includes(model)) {
        return provider
      }
    }
    throw new Error(`No provider for model: ${model}`)
  }
}
```

---

## 二、AWS Bedrock 配置（15分钟）

### 2.1 Bedrock 集成概述

```typescript
// AWS Bedrock Provider

class BedrockProvider implements LLMProvider {
  name = 'aws-bedrock'
  models = [
    'anthropic.claude-3-5-sonnet-20241022-v1:0',
    'anthropic.claude-3-opus-20240229-v1:0',
    'anthropic.claude-3-haiku-20240307-v1:0',
  ]

  private client: BedrockRuntimeClient
  private region: string

  constructor(config: BedrockConfig) {
    this.region = config.region || 'us-east-1'

    this.client = new BedrockRuntimeClient({
      region: this.region,
      credentials: config.credentials,
    })
  }

  async chat(messages: Message[]): Promise<ChatResponse> {
    const body = this.buildRequestBody(messages)

    const command = new InvokeModelCommand({
      modelId: this.modelId,
      contentType: 'application/json',
      accept: 'application/json',
      body: JSON.stringify(body),
    })

    const response = await this.client.send(command)
    const responseBody = JSON.parse(
      new TextDecoder().decode(response.body)
    )

    return this.parseResponse(responseBody)
  }

  private buildRequestBody(messages: Message[]): BedrockRequest {
    return {
      anthropic_version: 'bedrock-2023-05-31',
      max_tokens: this.maxTokens,
      messages: messages.map(this.formatMessage),
    }
  }
}

// Bedrock 配置
interface BedrockConfig {
  region: string
  credentials?: AwsCredentials
  modelId?: string
}
```

### 2.2 Bedrock 认证配置

```typescript
// Bedrock 认证配置

// 方式1: 使用默认凭证链
const provider1 = new BedrockProvider({
  region: 'us-east-1',
  // 使用环境变量 AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY
})

// 方式2: 使用凭证对象
const provider2 = new BedrockProvider({
  region: 'us-east-1',
  credentials: {
    accessKeyId: process.env.AWS_ACCESS_KEY_ID,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY,
  },
})

// 方式3: 使用 IAM Role (ECS/Lambda)
const provider3 = new BedrockProvider({
  region: 'us-east-1',
  credentials: fromIni({ profile: 'bedrock-profile' }),
})

// 方式4: 使用 Web Identity
const provider4 = new BedrockProvider({
  region: 'us-east-1',
  credentials: fromTokenFile(),
})
```

### 2.3 Bedrock 区域支持

```typescript
// Bedrock 区域配置

const BEDROCK_REGIONS = {
  // 支持 Claude 的区域
  'us-east-1': {
    claude3: true,
    claude35: true,
  },
  'us-west-2': {
    claude3: true,
    claude35: true,
  },
  'eu-west-1': {
    claude3: true,
    claude35: false,
  },
  'ap-southeast-1': {
    claude3: true,
    claude35: true,
  },
}

// 选择最佳区域
function selectBestBedrockRegion(): string {
  const latency = measureLatency(BEDROCK_REGIONS.keys())
  return Object.entries(latency)
    .sort((a, b) => a[1] - b[1])[0][0]
}
```

---

## 三、Google Vertex AI 集成（10分钟）

### 3.1 Vertex AI 配置

```typescript
// Google Vertex AI Provider

class VertexProvider implements LLMProvider {
  name = 'google-vertex'
  models = [
    'claude-3-5-sonnet@20241022',
    'claude-3-opus@20240229',
    'claude-3-haiku@20240307',
  ]

  private client: VertexAI
  private projectId: string
  private location: string

  constructor(config: VertexConfig) {
    this.projectId = config.projectId
    this.location = config.location || 'us-central1'

    this.client = new VertexAI({
      project: this.projectId,
      location: this.location,
    })
  }

  async chat(messages: Message[]): Promise<ChatResponse> {
    const result = await this.client.messages.generate({
      model: `claude-3-5-sonnet@20241022`,
      config: {
        maxOutputTokens: this.maxTokens,
      },
      messages: messages.map(this.formatMessage),
    })

    return this.parseResponse(result)
  }
}

// Vertex 配置
interface VertexConfig {
  projectId: string
  location?: string
  credentials?: GoogleCredentials
}
```

### 3.2 Vertex 认证

```typescript
// Vertex 认证配置

// 方式1: 使用服务账号
const vertexProvider = new VertexProvider({
  projectId: 'my-project',
  credentials: GoogleAuth.loadCredentials({
    keyFilename: './service-account.json',
  }),
})

// 方式2: 使用 Application Default Credentials
// 设置环境变量 GOOGLE_APPLICATION_CREDENTIALS
const vertexProvider2 = new VertexProvider({
  projectId: 'my-project',
})

// 方式3: 使用 OAuth2
const vertexProvider3 = new VertexProvider({
  projectId: 'my-project',
  credentials: {
    clientId: process.env.GOOGLE_CLIENT_ID,
    clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    refreshToken: process.env.GOOGLE_REFRESH_TOKEN,
  },
})
```

---

## 四、Azure OpenAI 配置（10分钟）

### 4.1 Azure OpenAI 配置

```typescript
// Azure OpenAI Provider

class AzureOpenAIProvider implements LLMProvider {
  name = 'azure-openai'
  models = [
    'gpt-4o',
    'gpt-4-turbo',
    'gpt-4',
    'gpt-35-turbo',
  ]

  private endpoint: string
  private apiKey: string
  private deployment: string

  constructor(config: AzureConfig) {
    this.endpoint = config.endpoint  // https://xxx.openai.azure.com
    this.apiKey = config.apiKey
    this.deployment = config.deployment
  }

  async chat(messages: Message[]): Promise<ChatResponse> {
    const response = await fetch(
      `${this.endpoint}/openai/deployments/${this.deployment}/chat/completions?api-version=2024-02-15-preview`,
      {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'api-key': this.apiKey,
        },
        body: JSON.stringify({
          messages: messages.map(this.formatMessage),
          max_tokens: this.maxTokens,
        }),
      }
    )

    const data = await response.json()
    return this.parseResponse(data)
  }
}

// Azure 配置
interface AzureConfig {
  endpoint: string
  apiKey: string
  deployment: string
}
```

---

## 五、本地模型（Ollama）集成（5分钟）

### 5.1 Ollama 配置

```typescript
// Ollama Provider

class OllamaProvider implements LLMProvider {
  name = 'ollama'
  models = []  // 动态获取

  private baseUrl: string
  private availableModels: Model[] = []

  constructor(config: OllamaConfig) {
    this.baseUrl = config.baseUrl || 'http://localhost:11434'
  }

  async initialize(): Promise<void> {
    // 获取可用模型列表
    const response = await fetch(`${this.baseUrl}/api/tags`)
    const data = await response.json()

    this.availableModels = data.models.map(m => m.name)
    this.models = this.availableModels
  }

  async chat(messages: Message[]): Promise<ChatResponse> {
    const response = await fetch(`${this.baseUrl}/api/chat`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        model: this.currentModel,
        messages: messages.map(this.formatMessage),
        stream: false,
      }),
    })

    const data = await response.json()
    return this.parseResponse(data)
  }

  async countTokens(text: string): Promise<number> {
    // Ollama 没有内置 token 计数，使用估算
    return Math.ceil(text.length / 4)
  }
}
```

---

## 六、Provider 对比与选型（5分钟）

### 6.1 Provider 对比

```
┌─────────────────────────────────────────────────────┐
│  LLM Provider 对比表                                       │
├─────────────────────────────────────────────────────┤
│                                                     │
│  Provider      │ 成本    │ 延迟   │ 可用性  │ 功能  │
│  ───────────────────────────────────────────────────  │
│  Anthropic     │ 中高    │ 低     │ 高      │ 完整  │
│  AWS Bedrock   │ 中     │ 中     │ 高      │ 完整  │
│  Vertex AI     │ 中     │ 中     │ 高      │ 完整  │
│  Azure OpenAI  │ 中     │ 中     │ 高      │ 完整  │
│  Ollama        │ 低     │ 低     │ 取决于  │ 有限  │
│  OpenRouter   │ 变化   │ 变化   │ 变化    │ 变化  │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 6.2 选型建议

```typescript
// Provider 选型建议

const PROVIDER_SELECTION = {
  // 场景1: 追求性价比
  cost_optimization: {
    recommended: ['Ollama', 'Bedrock'],
    reason: 'Ollama 免费本地运行，Bedrock 按需付费',
  },

  // 场景2: 追求稳定性
  reliability: {
    recommended: ['Anthropic', 'Bedrock', 'Vertex'],
    reason: '官方服务和主流云厂商 SLA 有保障',
  },

  // 场景3: 合规要求
  compliance: {
    recommended: ['Bedrock', 'Vertex', 'Ollama'],
    reason: 'Bedrock/Vertex 支持数据本地化，Ollama 完全离线',
  },

  // 场景4: 快速开发
  rapid_development: {
    recommended: ['Anthropic'],
    reason: '官方 SDK，文档完善，集成最简单',
  },
}
```

---

## 七、本课小结

```
┌─────────────────────────────────────┐
│         第38课 关键概念               │
├─────────────────────────────────────┤
│ ✅ 多 Provider 架构                 │
│ ✅ AWS Bedrock 配置               │
│ ✅ Google Vertex AI 集成          │
│ ✅ Azure OpenAI 配置              │
│ ✅ Ollama 本地模型集成            │
│ ✅ Provider 对比与选型            │
└─────────────────────────────────────┘

Provider 选择原则：
┌─────────────────────────────────────┐
│  1. 成本 > 性能                    │
│  2. 合规 > 便利                    │
│  3. 简单 > 复杂                    │
│  4. 主备 > 单点                    │
└─────────────────────────────────────┘
```

---

*第38课完成*
