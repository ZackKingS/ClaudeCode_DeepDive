# Claude Code 架构深度解读

## 从原理到实践：打造企业级 AI 编程助手

---

**课程定价**: ¥688
**课程平台**: 极客时间
**预计课时**: 70+ 课时
**难度等级**: 高级 · 架构设计
**主讲人**: [技术专家]
**目标学员**: 中高级工程师、技术架构师、AI 工程化实践者

---

## 课程简介

本课程以 Claude Code Best (CCB) 开源项目为蓝本，深入剖析 AI 编程助手的核心架构设计与工程实践。项目完整复刻了 Anthropic Claude Code 的核心功能，是目前最具参考价值的 AI 编程助手学习样本。

通过本课程，你将掌握：

- AI 编程助手的整体架构设计思路
- 核心模块（查询引擎、工具系统、权限控制）的实现原理
- 企业级应用的工程化最佳实践
- 基于 MCP 协议扩展 AI 能力的实战技巧
- Prompt 工程与系统设计的高阶技巧
- 记忆系统与知识管理的实现原理
- Remote/Bridge 远程协作架构
- 从零构建自己的 AI 编程助手

---

## 课程大纲总览

| 模块 | 名称 | 课时 | 类型 |
|------|------|------|------|
| 一 | 开篇与背景 | 2 | 基础 |
| 二 | 架构设计精要 | 5 | 核心 |
| 三 | 查询引擎深度剖析 | 8 | 核心 |
| 四 | 工具系统设计与实现 | 7 | 核心 |
| 五 | MCP 协议与扩展 | 8 | 扩展 |
| 六 | 权限与安全系统 | 3 | 安全 |
| 七 | 上下文管理 | 4 | 管理 |
| 八 | Skills 与插件系统 | 2 | 扩展 |
| 九 | Prompt 工程与系统设计 | 4 | Prompt |
| 十 | 多模态与扩展能力 | 3 | 扩展 |
| 十一 | 部署与运维实践 | 2 | 运维 |
| 十二 | 高级调试与排错 | 3 | 调试 |
| 十三 | 第三方服务集成 | 3 | 集成 |
| 十四 | 工程化与最佳实践 | 3 | 工程 |
| 十五 | 实战与拓展 | 3 | 实战 |
| 十六 | 高级功能专题 | 6 | 专题 |
| 十七 | 记忆与知识管理 | 3 | 记忆 |
| 十八 | Remote/Bridge 架构 | 2 | 远程 |
| **总计** | | **71+** | |

---

## 详细课程大纲

### 模块一：开篇与背景 (2课时)

#### 第1课：AI 编程助手的演进与现状

- AI 编程助手发展历程回顾
- 从 Copilot 到 Claude Code 的技术跨越
- 当前主流 AI 编程助手的对比分析
- Claude Code 的核心竞争优势

#### 第2课：CCB 项目概述与学习路径

- Claude Code Best 项目介绍与设计哲学
- 项目架构概览与模块划分
- 学习本课程的前置知识要求
- 课程整体学习路径规划

---

### 模块二：架构设计精要 (5课时)

#### 第3课：整体架构设计解析

- 分层架构设计思想
- 入口层 → 核心层 → API 层的设计逻辑
- Monorepo 结构与包管理策略
- 模块边界与依赖管理

#### 第4课：状态管理与数据流

- React 18 useSyncExternalStore 的应用
- AppState 状态设计
- 消息流与状态同步机制
- 非阻塞状态更新的实现

#### 第5课：流式架构与响应式设计

- 流式 API 的核心价值
- 事件驱动的工具执行机制
- 异步迭代器在查询引擎中的应用
- 背压处理与资源控制

#### 第6课：Feature Flag 与条件编译

- 构建时死代码消除（DCE）策略
- Feature Flag 运行时机制
- `bun:bundle` 的高级用法
- 企业级功能开关设计模式

#### 第7课：CLI 入口与传输层设计

- 多 Entrypoint 架构（CLI/AgentSDK/MCP/Init）
- 快速路径处理（--version、--dump-system-prompt 等）
- 传输层抽象（SSE/WebSocket/Hybrid/Serial）
- Ink 终端渲染引擎与自定义 fork

---

### 模块三：查询引擎深度剖析 (8课时)

#### 第8课：QueryEngine 核心架构

- 查询生命周期的完整流程
- SDK 模式 vs Headless 模式
- 参数封装与类型安全
- 多 Provider 支持（AWS Bedrock、Vertex 等）

#### 第9课：查询循环实现原理

- 消息构建与上下文注入
- 模型调用的错误恢复机制
- max_output_tokens 恢复策略
- prompt_too_long 的优雅处理

#### 第10课：Thinking 机制深度解析

- Extended Thinking 的工作原理与信号量控制
- 实时推理展示与流式传输
- Thinking 内容的预算分配策略
- Thinking/非 Thinking 模式切换的成本考量

#### 第11课：Stream Event 处理与异步迭代器

- Stream Event 类型体系（message_start、content_block_delta 等）
- BetaRawMessageStreamEvent 的处理管线
- 异步迭代器在流处理中的应用
- 背压控制与资源释放

#### 第12课：Task Budget 与错误恢复

- 回合级 Token 预算控制机制
- API 错误分类（可重试 vs 不可重试）
- 退避重试策略与指数退避实现
- API 限流、超时、认证错误的优雅处理

#### 第13课：多层次上下文压缩

- Snip：历史消息裁剪
- Microcompact：API 缓存利用
- Autocompact：动态压缩触发
- Context Collapse：高级折叠策略
- 压缩效果的量化评估

#### 第14课：Token 与预算控制

- Token 计算模型
- USD 预算控制机制
- 实时使用量追踪
- 成本优化策略

#### 第15课：Hooks 系统与扩展点

- Pre-query hooks
- Post-response hooks
- Stop hooks 与终止条件
- Hook 链的执行顺序

---

### 模块四：工具系统设计与实现 (7课时)

#### 第16课：Tool 接口设计

- 泛型 Tool 类型定义
- 输入验证与 Schema 设计
- 工具元数据体系
- Tool 接口的扩展性设计

#### 第17课：内置工具集详解

- BashTool：安全的命令执行
- FileReadTool：智能大文件处理
- FileEditTool：精确编辑算法
- GlobTool & GrepTool：模式匹配与搜索
- 工具组合使用的最佳实践

#### 第18课：工具编排与并发控制

- 工具分区策略（读写分离）
- 并发安全判断逻辑
- 读操作并发执行
- 写操作串行执行
- 执行结果的合并与排序

#### 第19课：流式工具执行

- StreamingToolExecutor 实现
- 工具执行的实时反馈
- 进度回调机制
- 部分结果的提前返回

#### 第20课：AgentTool 与子 Agent

- Agent 创建与管理
- 父子 Agent 的通信机制
- 上下文隔离与共享
- Fork 子 Agent 的实现

#### 第21课：REPLTool 与嵌套执行

- REPL 模式的工作原理
- 嵌套执行的隔离策略
- 命令历史管理
- 会话状态维护

#### 第22课：调度与隔离工具

- Cron 定时任务工具集（Create/Delete/List）
- Worktree 工作目录隔离机制（EnterWorktreeTool/ExitWorktreeTool）
- Monitor 监控工具的实现
- 任务编排与生命周期管理

---

### 模块五：MCP 协议与扩展 (8课时)

#### 第23课：MCP 协议深度解读

- MCP 协议设计理念
- 传输层协议对比（stdio/SSE/HTTP/WS）
- 协议消息格式与编解码
- 会话管理与连接池

#### 第24课：MCP 传输层实现

- stdio 传输：子进程管理与管道通信
- SSE 传输：服务端事件流
- WebSocket 传输：双向实时通信
- InProcessTransport：进程内传输优化
- 传输层安全与重连策略

#### 第25课：MCP Client 架构

- McpManager 核心实现
- 工具发现与注册机制
- 动态工具调用
- 错误处理与重连策略

#### 第26课：MCP Server 连接状态管理

- Server 连接生命周期（发现→认证→就绪→维护→关闭）
- 连接池与并发控制
- 健康检查与心跳机制
- 诊断信息收集与展示（DevBar/DevChannels）

#### 第27课：MCP OAuth 认证系统

- OAuth 授权码流程实现
- 令牌管理与安全存储
- 动态凭证刷新
- 企业级 SSO 集成方案

#### 第28课：MCP Channel Permission Relay

- 跨渠道权限传递（TUI ↔ Web ↔ Remote）
- 权限桥接设计模式
- 双向权限同步机制
- 安全边界与审计

#### 第29课：MCP 适配器与工具桥接

- MCP 适配器架构设计
- 工具结果的标准化处理
- 错误处理与重试机制
- 性能优化策略

#### 第30课：第三方 MCP 服务器集成

- MCP Server 配置与管理
- 工具映射与参数转换
- 安全沙箱隔离
- 性能监控与调优

#### 第31课：自定义 MCP Server 开发

- Server 端实现模板
- 工具定义与响应处理
- 认证与授权
- 部署与运维最佳实践

---

### 模块六：权限与安全系统 (3课时)

#### 第32课：权限检查多层次设计

- 规则层：deny > ask > allow 优先级
- 工具层：tool.checkPermissions() 机制
- 模式层：bypass/auto/plan/dontAsk
- 分类器层：AI 辅助判断

#### 第33课：权限规则引擎

- 本地规则与项目规则
- 规则来源优先级
- 正则匹配与 glob 模式
- 动态规则更新

#### 第34课：安全防护与沙箱

- Bash 命令沙箱实现
- 文件系统访问控制
- 网络访问限制
- 恶意操作检测

---

### 模块七：上下文管理 (4课时)

#### 第35课：系统上下文构建

- CLAUDE.md 与 .claude 目录
- Git 状态注入
- 用户意图理解增强
- 记忆文件的组织策略

#### 第36课：Context Collapse 机制

- 渐进式上下文折叠 vs 一次性压缩
- 多层摘要策略（层级化折叠）
- 折叠触发的动态阈值
- 折叠效果的量化评估

#### 第37课：ReactiveCompact 与 Snip 深度解析

- 响应式压缩（ReactiveCompact vs Autocompact）
- Snip：尾部保护与 Token 阈值裁剪
- Microcompact：API 缓存感知压缩
- 三种压缩策略的协同工作

#### 第38课：消息历史管理

- 对话状态的持久化
- 上下文窗口的动态调整
- 关键信息的优先级排序
- 历史压缩与归档

---

### 模块八：Skills 与插件系统 (2课时)

#### 第39课：Skills 架构设计

- Skill 的定义与生命周期
- 内置 Skills 详解（verify/loop/batch/debug）
- Skill 目录与动态加载
- Skill 间的依赖管理

#### 第40课：插件系统实现

- Plugin 接口设计
- 插件发现与注册
- 生命周期钩子
- 插件隔离与通信

---

### 模块九：Prompt 工程与系统设计 (4课时)

#### 第41课：System Prompt 构建策略

- CLAUDE.md 的最佳实践
- 角色定义与约束注入
- 工具描述的撰写技巧
- 上下文注入的时机与方式

#### 第42课：CCB Prompt 构建流程详解

- 从源码追踪完整 Prompt 构建链路
- fetchSystemPromptParts 的多源合并
- 条件性 Prompt 片段注入
- Debug 模式下的 Prompt Dump 与分析

#### 第43课：Tool 描述优化

- 输入参数的描述艺术
- 示例与边界情况说明
- 错误提示的引导设计
- Tool 描述的 A/B 测试策略

#### 第44课：多轮对话的 Prompt 设计

- 对话状态的保持与传递
- 思维链（Chain of Thought）应用
- Few-shot 示例的选择策略
- Prompt 模板的设计与复用

---

### 模块十：多模态与扩展能力 (3课时)

#### 第45课：Computer Use 原理解析

- 屏幕截图与图像处理
- 键鼠控制的模拟
- UI 元素识别策略
- Computer Use 的安全考量

#### 第46课：Computer Use 跨平台实现

- 平台抽象层设计（Dispatcher + Backend 模式）
- macOS 后端：Swift 原生实现（CGImage、AXUIElement）
- Windows 后端：Win32 API 适配
- Linux 后端：X11/Wayland 支持
- 各平台后端能力对比

#### 第47课：Chrome Use 与浏览器自动化

- MCP Chrome Bridge 实现
- 表单填写与数据抓取
- 登录认证的处理
- 隐私与安全边界

---

### 模块十一：部署与运维实践 (2课时)

#### 第48课：Docker 部署指南

- 基础镜像选择
- 多架构构建
- 环境变量配置
- 健康检查与日志

#### 第49课：CI/CD 集成

- GitHub Actions 配置
- 自动化测试流程
- 构建产物的发布
- 版本管理与更新策略

---

### 模块十二：高级调试与排错 (3课时)

#### 第50课：常见问题与解决方案

- API 错误码解读
- Token 溢出处理
- 权限拒绝的排查
- 工具执行超时
- 上下文混乱的调试

#### 第51课：调试工具与技巧

- Langfuse 追踪分析
- Prompt Dump 与复现
- 请求/响应的日志分析
- 性能瓶颈定位

#### 第52课：Doctor 诊断与系统健康检查

- Doctor 命令架构与检查项体系
- 自动修复与建议生成
- 版本兼容性检查
- 网络连通性与 Provider 可达性验证

---

### 模块十三：第三方服务集成 (3课时)

#### 第53课：LLM Provider 集成

- AWS Bedrock 配置
- Google Vertex AI 集成
- Azure OpenAI 配置
- 本地模型（Ollama）集成
- Provider 对比与选型

#### 第54课：LSP 语言服务器集成（基础）

- LSP 协议在 AI 编程助手中的应用
- 诊断信息获取与代码分析
- 跳转定义与引用查询

#### 第55课：LSP Server 管理与路由

- LSPServerManager 核心实现
- 多语言服务器的路由策略
- 文件变更同步机制
- LSP Tool 的实现与优化

#### 第56课：外部服务集成案例

- GitHub MCP Server
- 数据库 MCP Server
- API 设计 MCP Server
- 企业内部系统集成

---

### 模块十四：工程化与最佳实践 (3课时)

#### 第57课：性能优化实战

- 快速路径优化
- 模块懒加载策略
- 缓存设计与实现
- 内存泄漏排查

#### 第58课：调试与可观测性

- Langfuse 追踪集成
- 链路追踪与 span 管理
- 关键指标采集
- 性能剖析工具

#### 第59课：测试策略与质量保障

- 单元测试策略
- 集成测试框架
- E2E 测试设计
- 回归测试自动化

---

### 模块十五：实战与拓展 (3课时)

#### 第60课：从零构建 AI 编程助手（一）

- 项目结构设计
- 核心模块选型
- 快速原型实现

#### 第61课：从零构建 AI 编程助手（二）

- 工具系统接入
- MCP 协议集成
- 交互体验优化

#### 第62课：企业级应用展望

- 多租户架构设计
- 数据隐私与合规
- 持续学习与模型升级
- 未来技术演进方向

---

### 模块十六：高级功能专题 (6课时)

#### 第63课：Vim 模式：终端编辑器的状态机设计

- Vim 模式状态机（Insert/Normal/Visual/Operator-pending）
- Motions、Operators、TextObjects 的实现
- 计数寄存器与命令组合
- Vim 模式与终端输入流的整合

#### 第64课：SSH 远程会话架构

- 远程连接管理与会话生命周期
- SSH 认证与密钥管理
- 安全的文件传输与命令执行
- Remote Session Manager 实现

#### 第65课：Proactive 主动模式

- AI 主动触发的场景识别
- 用户意图预判与建议生成
- 非侵入式交互设计
- 主动模式的安全考量

#### 第66课：Swarm 多 Agent 系统架构

- Coordinator Mode 星型架构原理
- Swarm 模式与蜂群协作机制
- Mailbox 消息系统设计与实现
- Worker Agent 生命周期管理
- Teammate 多后端支持（Tmux/iTerm/进程内）
- 任务竞争认领机制

#### 第67课：Buddy/BTW/Peer 协作系统

- Buddy 模式：实时结对编程
- BTW（By The Way）：上下文传递机制
- Peer 连接与会话共享
- 协作安全边界

#### 第68课：Voice 语音模式与 Teleport 跨设备

- Push-to-Talk 实现原理
- WebSocket 流式 STT 集成
- Teleport 跨设备会话续传
- Git 状态同步与仓库验证

---

### 模块十七：记忆与知识管理 (3课时) 🆕

#### 第69课：MEMORY.md 与长期记忆系统

- MEMORY.md 文件的设计理念
- 记忆扫描与索引机制
- 记忆优先级与衰减策略
- `.claude` 目录的完整组织

**对应源码**：
- `src/memdir/memdir.ts`
- `src/memdir/memoryScan.ts`
- `src/memdir/findRelevantMemories.ts`
- `src/memdir/memoryTypes.ts`

#### 第70课：团队记忆同步

- 团队记忆的共享机制
- 秘密扫描与安全边界
- 跨会话记忆复用策略
- Team Memory 的权限控制

**对应源码**：
- `src/services/teamMemorySync/`
- `src/memdir/teamMemPaths.ts`
- `src/memdir/teamMemPrompts.ts`

#### 第71课：Ultraplan 高级任务规划

- 三种规划模式（simple/visual/multi-agent）
- Web 端交互式规划界面
- 多 Agent 协作评估机制
- 规划结果的执行与回滚

**对应源码**：
- `src/utils/ultraplan/prompt.ts`
- `src/utils/ultraplan/ccrSession.ts`
- `src/commands/ultraplan.tsx`

---

### 模块十八：Remote/Bridge 架构 (2课时) 🆕

#### 第72课：Web Bridge 与远程控制架构

- WebSocket 桥接通信原理
- JWT 认证与会话管理
- 配对与信任设备机制
- 远程会话的生命周期

**对应源码**：
- `src/bridge/bridgeMain.ts`
- `src/bridge/bridgeApi.ts`
- `src/bridge/SessionsWebSocket.ts`
- `src/bridge/jwtUtils.ts`

#### 第73课：Direct Connect 与 Server 模式

- 直接连接协议解析
- 会话管理器实现
- 锁文件机制
- 远程调试接口

**对应源码**：
- `src/server/server.ts`
- `src/server/sessionManager.ts`
- `src/server/lockfile.ts`
- `src/daemon/main.ts`

---

## 版本变更记录

| 版本 | 日期 | 变更说明 |
|------|------|---------|
| v1.0 | 2025-xx-xx | 初始版本，49+ 课时 |
| v2.0 | 2026-04-27 | 新增 CLI 传输层、Thinking、Stream、TaskBudget、MCP 传输层/OAuth、Context Collapse、ReactiveCompact、CCB Prompt 构建、ComputerUse 跨平台、Doctor、LSP 集成、Vim、SSH、Proactive、Swarm、Buddy/BTW/Peer 等课程；总课时从 49+ 扩展至 65+ |
| v2.1 | 2026-04-27 | 新增模块十七（记忆与知识管理）、模块十八（Remote/Bridge 架构）、Ultraplan 高级规划、MCP 适配器等内容；总课时扩展至 71+ |

---

## 课程特色

### 1. 架构思维培养
不只是读代码，更是学习如何设计复杂系统。课程强调架构设计的思路和决策过程。

### 2. 工程化视角
从代码组织到性能优化，从测试策略到可观测性，全面提升工程化能力。

### 3. 实战导向
每个模块配有实战练习，提供完整的代码模板和最佳实践参考。

### 4. 深度与广度平衡
既有关键路径的深度剖析，也有全局视野的架构理解。

### 5. Prompt 工程高阶
深入讲解 Prompt 设计技巧，从"会用 AI"到"驾驭 AI"。

### 6. 企业级完整闭环
从开发到部署、从调试到运维，覆盖完整生命周期。

### 7. 记忆与知识管理
深入剖析 MEMORY.md 和团队记忆系统，理解 AI 的长期学习机制。

### 8. 远程协作架构
完整覆盖 Web Bridge、Direct Connect、Daemon 等远程协作核心模块。

---

## 学习路径

```
第一阶段：基础入门（模块一 ~ 模块二）
├── 了解 AI 编程助手发展历程
├── 掌握 CCB 项目架构全貌
├── 理解分层架构设计思想
└── CLI 入口与传输层设计

第二阶段：核心深入（模块三 ~ 模块四）
├── QueryEngine 核心剖析（含 Thinking/Stream/TaskBudget）
├── 工具系统设计与实现
├── 调度与隔离工具
└── 掌握 Agent 与工具编排

第三阶段：扩展能力（模块五 ~ 模块八）
├── MCP 协议深度解读（含传输层/OAuth/适配器）
├── 权限与安全系统
├── 上下文管理（含 ContextCollapse/ReactiveCompact）
├── Skills 与插件系统
└── 建立可扩展架构思维

第四阶段：工程高阶（模块九 ~ 模块十三）
├── Prompt 工程（含 CCB 构建流程详解）
├── 多模态与扩展能力（含 ComputerUse 跨平台）
├── 部署与运维实践
├── 调试与排错（含 Doctor 诊断）
└── 第三方服务集成（含 LSP Server 管理）

第五阶段：综合实战（模块十四 ~ 模块十五）
├── 性能优化与测试
├── 可观测性建设
└── 从零构建完整项目

第六阶段：高级专题（模块十六）
├── Vim 模式与 SSH 远程会话
├── Proactive 主动模式
├── Swarm 多 Agent 系统
├── Buddy/BTW 协作
├── Voice 语音模式与 Teleport 跨设备
└── 企业级高级特性全景

第七阶段：记忆与远程（模块十七 ~ 模块十八）
├── MEMORY.md 与长期记忆系统
├── 团队记忆同步
├── Ultraplan 高级任务规划
├── Web Bridge 远程控制架构
├── Direct Connect 与 Server 模式
└── Daemon 守护进程与 Worker 管理
```

---

## 学习收益

完成本课程后，你将能够：

| 能力维度 | 具体收益 |
|---------|---------|
| **架构设计** | 掌握复杂 AI 应用的分层架构设计方法 |
| **核心实现** | 深入理解查询引擎、工具系统的实现原理 |
| **工程实践** | 学会性能优化、测试策略等工程化最佳实践 |
| **扩展能力** | 能够基于 MCP 协议扩展 AI 能力 |
| **Prompt 工程** | 掌握高阶 Prompt 设计技巧 |
| **部署运维** | 具备企业级应用的部署与运维能力 |
| **调试排错** | 熟练使用调试工具定位和解决问题 |
| **记忆系统** | 理解 MEMORY.md 和知识管理的实现原理 |
| **远程协作** | 掌握 Web Bridge、Remote 协作架构 |
| **高级特性** | 精通 Vim/SSH/Proactive/Swarm 等高级功能实现 |
| **创新应用** | 具备从零构建类似系统的能力 |

---

## 适合人群

- **中高级工程师**：想深入理解 AI 应用架构
- **技术架构师**：需要设计 AI 相关系统的技术负责人
- **AI 工程化实践者**：正在从事 AI 应用开发的工程师
- **开源贡献者**：想参与 CCB 或类似项目的开发者
- **AI 产品经理**：想深入理解 AI 产品技术实现

---

## 先修知识

- 熟练掌握 TypeScript
- 了解 React 核心概念
- 有 Node.js/Bun 实际项目经验
- 熟悉命令行工具开发
- 了解 LLM 基本原理（可选）

---

## 课程资料

- 完整的课程源码（配套 CCB 项目）
- 每课的思考题与练习
- 架构图与时序图资料
- 延伸阅读书单
- 实战项目代码模板
- Docker 部署配置文件

---

## FAQ

**Q: 这门课和官方 Claude Code 文档有什么区别？**
A: 官方文档教你"如何使用"，这门课教你"如何实现"。我们从源码层面深度剖析 Claude Code 的架构设计，让你不仅会用，还能自己造。

**Q: 需要什么样的基础才能学习这门课？**
A: 建议有 TypeScript 开发经验，了解基本的设计模式。如果有 Node.js/Bun 开发经验更佳。

**Q: 学完后能达到什么水平？**
A: 你将具备从零构建一个类似 Claude Code 的 AI 编程助手的能力，同时掌握企业级应用开发的工程化实践。

**Q: 课程更新的频率是怎样的？**
A: 随着 CCB 项目和 AI 领域的发展，课程会持续更新，确保内容与时俱进。

**Q: 新增的记忆与知识管理模块有什么特色？**
A: 这部分深入剖析了 MEMORY.md、团队记忆同步、记忆扫描等核心机制，帮助你理解 AI 编程助手如何实现长期学习和知识积累。

**Q: Remote/Bridge 架构适合什么场景学习？**
A: 如果你需要实现远程协作、跨设备会话续传、Web 控制台集成等功能，这部分内容将提供完整的架构参考。

---

*本课程持续更新，敬请期待更多精彩内容。*
