# Claude Code 源码深度解读

> 基于 `claude-code-main/src` 目录，全面剖析 Anthropic 官方 CLI 工具的架构设计、核心模块与实现细节。

---

## 目录

1. [项目概览与技术栈](#1-项目概览与技术栈)
2. [整体架构分层](#2-整体架构分层)
3. [启动流程全解析](#3-启动流程全解析)
4. [全局状态管理](#4-全局状态管理)
5. [终端 UI 框架 — 自定义 Ink 引擎](#5-终端-ui-框架--自定义-ink-引擎)
6. [Query 循环 — LLM 交互核心](#6-query-循环--llm-交互核心)
7. [工具系统 — Tool 架构](#7-工具系统--tool-架构)
8. [工具编排与并发执行](#8-工具编排与并发执行)
9. [Agent 系统 — 多智能体协作](#9-agent-系统--多智能体协作)
10. [Slash Command 系统](#10-slash-command-系统)
11. [Context 压缩与 Token 管理](#11-context-压缩与-token-管理)
12. [权限系统](#12-权限系统)
13. [Bridge / Remote Control 远程控制](#13-bridge--remote-control-远程控制)
14. [MCP (Model Context Protocol) 集成](#14-mcp-model-context-protocol-集成)
15. [Skill 系统](#15-skill-系统)
16. [Memory 系统 — CLAUDE.md](#16-memory-系统--claudemd)
17. [状态管理 — AppState 与 Store](#17-状态管理--appstate-与-store)
18. [Build 系统与 Feature Flag](#18-build-系统与-feature-flag)
19. [关键设计模式总结](#19-关键设计模式总结)

---

## 1. 项目概览与技术栈

Claude Code 是 Anthropic 官方的命令行 AI 编程助手，核心是一个**在终端中运行的 React 应用**。

| 维度 | 技术选型 |
|------|---------|
| 语言 | TypeScript + TSX |
| 运行时 | Bun（自带编译器、打包器） |
| UI 框架 | 自定义 Ink（React 终端渲染器，非 npm 版本） |
| CLI 框架 | Commander.js |
| Schema 校验 | Zod v4 |
| LLM SDK | `@anthropic-ai/sdk`（Beta Messages API） |
| 分析 | OpenTelemetry + GrowthBook（Feature Flag） |
| 包管理 | lodash-es（ESM 版本） |

项目源码约 **800+ 个文件**，按功能划分为清晰的模块层级。

---

## 2. 整体架构分层

```
┌─────────────────────────────────────────────────┐
│                  Entry Layer                     │
│   entrypoints/cli.tsx → main.tsx → REPL.tsx     │
├─────────────────────────────────────────────────┤
│                  State Layer                     │
│   bootstrap/state.ts (全局) + AppState (React)   │
├─────────────────────────────────────────────────┤
│                  UI Layer                        │
│   ink/ (渲染引擎) + components/ + screens/       │
├─────────────────────────────────────────────────┤
│                  Query Layer                     │
│   query.ts (主循环) + QueryEngine.ts             │
├─────────────────────────────────────────────────┤
│                  Tool Layer                      │
│   tools/ (44个工具) + toolOrchestration.ts       │
├─────────────────────────────────────────────────┤
│                  Command Layer                   │
│   commands/ (100+ 斜杠命令)                      │
├─────────────────────────────────────────────────┤
│                  Service Layer                   │
│   server/ (API, MCP, OAuth, Voice, Analytics)    │
├─────────────────────────────────────────────────┤
│                  Utility Layer                   │
│   utils/ (250+ 工具模块)                         │
└─────────────────────────────────────────────────┘
```

---

## 3. 启动流程全解析

### 3.1 入口文件：`entrypoints/cli.tsx`

这是应用的**第一个执行文件**。它的设计哲学是**"快路径优先"** — 尽可能少加载模块来处理简单请求：

```typescript
// entrypoints/cli.tsx 核心逻辑（简化）

async function main(): Promise<void> {
  const args = process.argv.slice(2);

  // 快路径1: --version 直接返回，零模块加载
  if (args.length === 1 && (args[0] === '--version' || args[0] === '-v')) {
    console.log(`${MACRO.VERSION} (Claude Code)`);
    return;
  }

  // 快路径2: --dump-system-prompt 输出系统提示词
  if (feature('DUMP_SYSTEM_PROMPT') && args[0] === '--dump-system-prompt') { ... }

  // 快路径3: Chrome MCP 模式
  if (args[2] === '--claude-in-chrome-mcp') { ... }

  // 快路径4: Daemon Worker 模式
  if (feature('DAEMON') && args[0] === '--daemon-worker') { ... }

  // 快路径5: Remote Control 模式
  if (feature('BRIDGE_MODE') && args[0] === 'remote-control') { ... }

  // 正常路径: 委托给 main.tsx
  const { renderAndRun } = await import('./interactiveHelpers.js');
  // ...
}
```

**关键设计点**：
- 所有 `import()` 都是动态的，最小化冷启动时间
- `feature()` 调用是**编译期** dead code elimination，外部构建中不存在的特性会被完全移除
- 启动过程使用 `profileCheckpoint` 进行性能分析

### 3.2 初始化：`entrypoints/init.ts`

`init()` 函数是**全局单次初始化**入口（通过 `memoize` 确保只执行一次），负责：

1. **配置启用** — `enableConfigs()` 验证并加载用户配置
2. **环境变量注入** — `applySafeConfigEnvironmentVariables()` 安全地设置环境变量
3. **CA 证书** — `applyExtraCACertsFromConfig()` 在 TLS 连接前注入证书
4. **优雅关闭** — `setupGracefulShutdown()` 注册退出时的清理逻辑
5. **分析系统** — 初始化 1P Event Logger + GrowthBook
6. **OAuth 预取** — 异步填充 OAuth 账户信息
7. **代理配置** — `configureGlobalAgents()` 设置 HTTP 代理
8. **mTLS** — 配置全局 mTLS 设置
9. **远程管理设置** — 初始化远程配置加载

### 3.3 CLI 定义：`main.tsx`（~800KB）

这是**最大的单文件之一**，使用 Commander.js 定义了完整的 CLI：

```typescript
// main.tsx 核心结构（简化）
const program = new Command();

program
  .name('claude')
  .description('Claude Code - AI coding assistant')
  .version(MACRO.VERSION)
  // ... 数十个选项定义

// 子命令注册
program.command('update').action(updateAction);
program.command('mcp').action(mcpAction);
program.command('remote-control').action(bridgeAction);
// ... 更多子命令

// 默认命令: 启动交互式 REPL
program.action(async () => {
  // 配置解析、认证、工具加载、MCP 连接...
  const root = createRoot();
  await launchRepl(root, appProps, replProps, renderAndRun);
});
```

### 3.4 REPL 启动：`replLauncher.tsx`

这是一个精简的桥接文件，负责将 React 组件挂载到 Ink 渲染引擎：

```typescript
export async function launchRepl(root, appProps, replProps, renderAndRun) {
  const { App } = await import('./components/App.js');
  const { REPL } = await import('./screens/REPL.js');
  await renderAndRun(root,
    <App {...appProps}>
      <REPL {...replProps} />
    </App>
  );
}
```

`App` 组件提供全局上下文（状态、主题、通知等），`REPL` 组件包含完整的交互式聊天界面。

---

## 4. 全局状态管理

### 4.1 `bootstrap/state.ts`（~56KB）

这是**应用的全局可变状态中心**，文件顶部明确警告：

```
// DO NOT ADD MORE STATE HERE - BE JUDICIOUS WITH GLOBAL STATE
```

它持有从启动到退出的全程状态：

```typescript
type State = {
  originalCwd: string           // 原始工作目录
  projectRoot: string           // 稳定的项目根目录（不随 worktree 变化）
  totalCostUSD: number          // 累计费用
  totalAPIDuration: number      // API 调用总耗时
  sessionId: SessionId          // 会话唯一标识
  cwd: string                   // 当前工作目录
  modelUsage: Record<string, ModelUsage>  // 模型使用统计
  meter: Meter | null           // OpenTelemetry 指标
  sessionCounter: AttributedCounter | null // 会话计数器
  lastAPIRequest: ...           // 最后一次 API 请求（用于调试）
  agentColorMap: Map<string, AgentColorName>  // Agent 颜色分配
  invokedSkills: Map<string, ...>   // 已触发的 Skills
  registeredHooks: ...          // 已注册的钩子
  // ... 更多状态字段
}
```

**设计特点**：
- 通过 `createSignal()` 实现**发布-订阅**模式，状态变化可被 React 组件订阅
- 使用 `SessionId` 类型确保会话标识的类型安全
- 计数器（`AttributedCounter`）用于 OpenTelemetry 遥测数据收集
- 通过 `resetStateForTests()` 支持测试间的状态重置

---

## 5. 终端 UI 框架 — 自定义 Ink 引擎

### 5.1 架构概述

Claude Code **没有使用 npm 上的 `ink` 包**，而是在 `ink/` 目录下实现了一个**高度定制的终端渲染引擎**。核心文件 `ink/ink.tsx` 约 252KB。

```
ink/
├── ink.tsx          # 主渲染引擎（252KB）
├── reconciler.ts    # React 协调器
├── dom.ts           # DOM 节点树
├── screen.ts        # 屏幕缓冲区
├── render-node-to-output.ts  # 节点→输出转换
├── output.ts        # 输出管理
├── styles.ts        # 样式系统
├── selection.ts     # 文本选择
├── focus.ts         # 焦点管理
├── components/      # 终端组件
├── layout/          # 布局引擎（Yoga/Flexbox）
├── termio/          # 终端 I/O（CSI/DEC/OSC 转义序列）
└── events/          # 键盘/鼠标事件
```

### 5.2 Ink 类核心

```typescript
class Ink {
  private container: FiberRoot;      // React Fiber 根节点
  private rootNode: dom.DOMElement;  // 虚拟 DOM 根
  private renderer: Renderer;        // 渲染器
  private stylePool: StylePool;      // 样式池
  private charPool: CharPool;        // 字符池
  private frontFrame: Frame;         // 前缓冲区
  private backFrame: Frame;          // 后缓冲区（双缓冲）
  private terminalColumns: number;
  private terminalRows: number;
}
```

**关键技术点**：

1. **双缓冲渲染** — `frontFrame` 和 `backFrame` 实现终端级双缓冲，避免闪烁
2. **Yoga 布局引擎** — 使用 Facebook 的 Flexbox 实现（`native-ts/yoga-layout/`）进行终端布局计算
3. **React 协调器** — 自定义 `reconciler.ts` 实现 React 到终端 DOM 的映射
4. **帧率控制** — `FRAME_INTERVAL_MS` 常量控制渲染帧率
5. **Alt Screen 支持** — 完整的终端 Alt Screen（全屏模式）切换

### 5.3 终端输出管线

```
React 组件树
    → React Fiber 协调
    → Yoga 布局计算
    → render-node-to-output (节点→字符网格)
    → optimize (优化差异)
    → writeDiffToTerminal (差量更新终端)
```

### 5.4 文本选择与搜索

Ink 实现了**终端内的文本选择系统**：

```typescript
// selection.ts 中的选择操作
startSelection / extendSelection / clearSelection
getSelectedText  // 获取选中文本
selectWordAt / selectLineAt  // 词/行选择
applySelectionOverlay  // 渲染选中高亮
```

还支持**全局搜索**（`searchHighlight.ts`），可以在终端输出中高亮搜索结果。

---

## 6. Query 循环 — LLM 交互核心

### 6.1 `query.ts` 概述

这是 Claude Code 的**核心引擎**，管理用户输入到 AI 响应的完整生命周期。文件约 69KB，实现了一个 **AsyncGenerator** 模式的查询循环。

### 6.2 核心流程

```typescript
export async function* query(params: QueryParams) {
  const consumedCommandUuids: string[] = [];
  const terminal = yield* queryLoop(params, consumedCommandUuids);
  // 完成后通知命令生命周期
  for (const uuid of consumedCommandUuids) {
    notifyCommandLifecycle(uuid, 'completed');
  }
  return terminal;
}
```

### 6.3 查询循环状态机

```typescript
type State = {
  messages: Message[]                    // 消息历史
  toolUseContext: ToolUseContext         // 工具使用上下文
  autoCompactTracking: ...              // 自动压缩跟踪
  maxOutputTokensRecoveryCount: number   // token 恢复计数
  hasAttemptedReactiveCompact: boolean   // 是否尝试过响应式压缩
  stopHookActive: boolean | undefined    // 停止钩子状态
  turnCount: number                      // 轮次计数
  transition: Continue | undefined       // 上次转换原因
}
```

### 6.4 循环体核心逻辑

```typescript
while (true) {
  // 1. 内存预取 — 异步查找相关 CLAUDE.md 记忆
  using pendingMemoryPrefetch = startRelevantMemoryPrefetch(messages, toolUseContext);

  // 2. 技能发现预取
  const pendingSkillPrefetch = skillPrefetch?.startSkillDiscoveryPrefetch(...);

  // 3. 发送流请求开始事件
  yield { type: 'stream_request_start' };

  // 4. 调用 API（流式）
  //    - 构建 system prompt + 消息历史
  //    - 处理 token 预算
  //    - 处理 context 压缩

  // 5. 处理响应
  //    - assistant 消息 → 收集 tool_use blocks
  //    - 执行工具调用
  //    - 处理 tool_results

  // 6. 判断是否继续循环或终止
}
```

### 6.5 Thinking 处理

代码中有一个有趣的注释详细说明了 thinking block 的规则：

```typescript
/**
 * The rules of thinking are lengthy and fortuitous.
 * 1. A message with thinking must have max_thinking_length > 0
 * 2. Thinking block may not be the last message
 * 3. Thinking blocks must be preserved for the duration of an assistant trajectory
 *
 * Heed these rules well, young wizard...
 */
```

### 6.6 QueryParams 类型

```typescript
type QueryParams = {
  messages: Message[]
  systemPrompt: SystemPrompt
  userContext: { [k: string]: string }
  systemContext: { [k: string]: string }
  canUseTool: CanUseToolFn
  toolUseContext: ToolUseContext
  fallbackModel?: string
  querySource: QuerySource
  maxOutputTokensOverride?: number
  maxTurns?: number
  taskBudget?: { total: number }  // API task_budget
}
```

---

## 7. 工具系统 — Tool 架构

### 7.1 Tool 类型定义 (`Tool.ts`)

每个工具都遵循统一的接口定义：

```typescript
export type Tool = {
  name: string
  description: string
  inputSchema: z.ZodSchema          // Zod schema 定义输入参数
  prompt: SystemPrompt              // 写入系统提示词的工具描述
  call: (input, context) => ...     // 执行逻辑
  renderToolUseMessage: ...         // UI: 工具调用消息
  renderToolUseProgressMessage: ... // UI: 进度显示
  renderToolResultMessage: ...      // UI: 结果显示
  isConcurrencySafe: boolean        // 是否可并发执行
  // ...
}
```

### 7.2 工具注册 (`tools.ts`)

`tools.ts` 是工具注册中心，导入并导出所有工具：

```typescript
import { AgentTool } from './tools/AgentTool/AgentTool.js';
import { BashTool } from './tools/BashTool/BashTool.js';
import { FileEditTool } from './tools/FileEditTool/FileEditTool.js';
import { FileReadTool } from './tools/FileReadTool/FileReadTool.js';
import { FileWriteTool } from './tools/FileWriteTool/FileWriteTool.js';
import { GlobTool } from './tools/GlobTool/GlobTool.js';
import { WebFetchTool } from './tools/WebFetchTool/WebFetchTool.js';
import { WebSearchTool } from './tools/WebSearchTool/WebSearchTool.js';
// ... 44 个工具目录
```

### 7.3 工具目录结构

每个工具都是一个**自包含的目录**，以 `BashTool` 为例：

```
tools/BashTool/
├── BashTool.tsx          # 工具定义与执行逻辑
├── prompt.ts             # 工具描述（写入系统提示词）
├── UI.tsx                # React UI 组件
├── bashPermissions.ts    # 权限检查
├── commandSemantics.ts   # 命令语义分析
├── readOnlyValidation.ts # 只读约束检查
├── sedEditParser.ts      # sed 编辑命令解析
├── utils.ts              # 工具函数
└── toolName.ts           # 工具名称常量
```

### 7.4 BashTool 实现要点

`BashTool.tsx`（约 50KB）展示了工具实现的完整模式：

1. **Zod Schema 定义输入**：
   ```typescript
   const inputSchema = z.object({
     command: z.string().describe('The bash command to run'),
     timeout: z.number().optional().describe('Timeout in ms'),
     // ...
   });
   ```

2. **安全检查**：
   ```typescript
   parseForSecurity(command);  // AST 级别的安全分析
   checkReadOnlyConstraints(command);  // 只读约束
   ```

3. **命令分类**：定义了多个 Set 用于智能展示：
   ```typescript
   BASH_SEARCH_COMMANDS = new Set(['find', 'grep', 'rg', 'ag', ...]);
   BASH_READ_COMMANDS = new Set(['cat', 'head', 'tail', ...]);
   BASH_LIST_COMMANDS = new Set(['ls', 'tree', 'du']);
   ```

4. **沙箱支持**：`SandboxManager` 提供沙箱执行环境

5. **后台任务管理**：支持前台/后台任务切换

---

## 8. 工具编排与并发执行

### 8.1 `toolOrchestration.ts`

这是工具执行的**编排层**，实现了智能的并发策略：

```typescript
export async function* runTools(
  toolUseMessages: ToolUseBlock[],
  assistantMessages: AssistantMessage[],
  canUseTool: CanUseToolFn,
  toolUseContext: ToolUseContext,
): AsyncGenerator<MessageUpdate, void> {
  // 将工具调用分区为批次
  for (const { isConcurrencySafe, blocks } of partitionToolCalls(toolUseMessages, context)) {
    if (isConcurrencySafe) {
      // 并发执行只读工具批次
      for await (const update of runToolsConcurrently(blocks, ...)) {
        yield { message: update.message, newContext: currentContext };
      }
    } else {
      // 串行执行写入工具批次
      for await (const update of runToolsSerially(blocks, ...)) {
        yield { message: update.message, newContext: currentContext };
      }
    }
  }
}
```

### 8.2 分区策略

```typescript
function partitionToolCalls(toolUseMessages, context): Batch[] {
  // 将工具调用分区：
  // 1. 单个非只读工具 → 独立批次（串行）
  // 2. 多个连续只读工具 → 合并批次（并发）
  return toolUseMessages.reduce((acc, toolUse) => {
    const tool = findToolByName(context.options.tools, toolUse.name);
    const isConcurrencySafe = tool?.isConcurrencySafe(input);
    // ... 分区逻辑
  }, []);
}
```

**最大并发数**由环境变量 `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` 控制（默认 10）。

---

## 9. Agent 系统 — 多智能体协作

### 9.1 AgentTool 概述

`AgentTool`（约 100KB+）是 Claude Code 中**最复杂的工具**，支持创建子 Agent 来并行处理任务。

### 9.2 Agent 类型

```typescript
// 内置 Agent 类型
const GENERAL_PURPOSE_AGENT = 'general-purpose';  // 通用代理
const ONE_SHOT_BUILTIN_AGENT_TYPES = [...];       // 一次性代理

// Agent 定义加载
// tools/AgentTool/built-in/ 包含内置 Agent 定义
// 用户可通过 .claude/agents/ 定义自定义 Agent
```

### 9.3 Agent 生命周期

```typescript
// 注册 Agent 任务
registerAsyncAgent(taskState);

// 运行 Agent
runAsyncAgentLifecycle(agentTask, ...);

// 进度跟踪
updateProgressFromMessage(tracker, message);
emitTaskProgress(agentId, progress);

// 完成/失败
completeAsyncAgent(taskState);
failAsyncAgent(taskState, error);
```

### 9.4 后台执行

Agent 支持**后台执行**模式：

```typescript
// 自动后台化（默认 120 秒后）
function getAutoBackgroundMs(): number {
  if (isEnvTruthy(process.env.CLAUDE_AUTO_BACKGROUND_TASKS) ||
      getFeatureValue('tengu_auto_background_agents', false)) {
    return 120_000;
  }
  return 0;
}
```

### 9.5 Worktree 隔离

每个 Agent 可以获得独立的 Git Worktree：

```typescript
createAgentWorktree(agentId);   // 创建隔离的工作目录
removeAgentWorktree(agentId);   // 清理工作目录
```

---

## 10. Slash Command 系统

### 10.1 命令注册 (`commands.ts`)

100+ 个斜杠命令通过统一的注册机制：

```typescript
import clear from './commands/clear/index.js';
import compact from './commands/compact/index.js';
import config from './commands/config/index.js';
import memory from './commands/memory/index.js';
import resume from './commands/resume/index.js';
import review from './commands/review.js';
// ... 100+ 命令导入

// 条件导入（Dead Code Elimination）
const proactive = feature('PROACTIVE') || feature('KAIROS')
  ? require('./commands/proactive.js').default
  : null;
```

### 10.2 命令结构

每个命令是一个目录，典型结构：

```
commands/compact/
├── index.ts    # 命令定义
└── ...
```

### 10.3 命令分类

| 分类 | 命令 |
|------|------|
| 核心 | `/clear`, `/compact`, `/config`, `/context`, `/cost`, `/diff`, `/help`, `/status` |
| Git | `/commit`, `/commit-push-pr`, `/branch` |
| 认证 | `/login`, `/logout`, `/oauth-refresh` |
| MCP/插件 | `/mcp`, `/plugin`, `/skills` |
| IDE | `/ide`, `/desktop`, `/mobile`, `/chrome` |
| Agent | `/agents`, `/tasks`, `/teleport` |
| 配置 | `/permissions`, `/keybindings`, `/hooks`, `/model`, `/effort`, `/fast`, `/theme`, `/vim` |
| 其他 | `/memory`, `/doctor`, `/insights`, `/share`, `/export`, `/voice`, `/security-review` |

---

## 11. Context 压缩与 Token 管理

### 11.1 自动压缩

`query.ts` 中的循环持续监控 token 使用量：

```typescript
// services/compact/autoCompact.ts
calculateTokenWarningState(response);
isAutoCompactEnabled();
```

### 11.2 压缩策略

```typescript
// services/compact/compact.ts
buildPostCompactMessages(messages, summary);

// 响应式压缩（Feature Flag）
reactiveCompact?.compact(messages, context);

// 上下文折叠（Feature Flag）
contextCollapse?.collapse(messages);

// 历史裁剪（Feature Flag）
snipModule?.snip(messages);
```

### 11.3 Token 预算

```typescript
// query/tokenBudget.ts
createBudgetTracker();
checkTokenBudget(budget, tokens);

// API task_budget 参数
taskBudget?: { total: number }
```

---

## 12. 权限系统

### 12.1 权限上下文

```typescript
type ToolPermissionContext = {
  mode: PermissionMode  // 'default' | 'bypassPermissions' | ...
  additionalWorkingDirectories: Map<string, AdditionalWorkingDirectory>
  alwaysAllowRules: ToolPermissionRulesBySource
  alwaysDenyRules: ToolPermissionRulesBySource
  alwaysAskRules: ToolPermissionRulesBySource
  isBypassPermissionsModeAvailable: boolean
}
```

### 12.2 权限检查流程

1. **Hook 检查** — `useCanUseTool.tsx` 是 React Hook，工具调用前触发
2. **规则匹配** — `alwaysAllowRules` / `alwaysDenyRules` / `alwaysAskRules`
3. **分类器** — 自动模式下的权限决策
4. **用户确认** — 弹出权限对话框

### 12.3 权限模式

```typescript
// utils/permissions/PermissionMode.ts
PERMISSION_MODES = ['default', 'bypassPermissions', ...]
```

---

## 13. Bridge / Remote Control 远程控制

### 13.1 架构

`bridge/` 目录实现了**远程控制**功能，允许一个 Claude Code 实例控制另一个实例：

```
bridge/
├── bridgeMain.ts    # 主入口（116KB）
├── replBridge.ts    # REPL 桥接（101KB）
├── bridgeApi.ts     # API 层
├── bridgeMessaging.ts  # 消息层
├── bridgeUI.ts      # UI 层
├── createSession.ts    # 会话创建
├── sessionRunner.ts    # 会话运行器
├── jwtUtils.ts     # JWT 工具
├── trustedDevice.ts    # 信任设备
└── workSecret.ts   # 工作密钥
```

### 13.2 传输层

```
cli/transports/
├── SSETransport.ts         # Server-Sent Events
├── WebSocketTransport.ts   # WebSocket
├── HybridTransport.ts      # 混合传输
├── SerialBatchEventUploader.ts  # 批量上传
└── WorkerStateUploader.ts  # Worker 状态上传
```

---

## 14. MCP (Model Context Protocol) 集成

### 14.1 MCP 服务端

`entrypoints/mcp.ts` 启动 MCP Server 模式，将 Claude Code 的工具暴露为 MCP 服务：

```typescript
// 通过 claude mcp 命令启动
// 暴露 Claude Code 工具给其他 MCP 客户端
```

### 14.2 MCP 客户端

`server/mcp/` 管理 MCP 服务端连接：

- 工具发现与注册
- 资源读取（`ListMcpResourcesTool`, `ReadMcpResourceTool`）
- 认证（`McpAuthTool`）
- WebSocket 传输（`utils/mcpWebSocketTransport.ts`）

---

## 15. Skill 系统

### 15.1 Skill 加载

```typescript
// skills/loadSkillsDir.ts (34KB)
// 从磁盘加载 skills 目录中的技能定义

// skills/bundledSkills.ts
// 17 个内置技能
```

### 15.2 内置 Skills

```
skills/bundled/
├── batch/          # 批处理
├── claudeApi/      # Claude API 使用
├── keybindings/    # 快捷键配置
├── loop/           # 循环执行
├── remember/       # 记忆管理
├── simplify/       # 简化代码
├── skillify/       # 技能化
├── stuck/          # 问题诊断
├── updateConfig/   # 配置更新
└── verify/         # 验证
```

### 15.3 MCP Skill

`mcpSkillBuilders.ts` 支持从 MCP 服务端加载技能。

---

## 16. Memory 系统 — CLAUDE.md

### 16.1 记忆目录

```typescript
// memdir/memdir.ts (21KB)
// 管理 .claude/ 目录下的记忆文件

// CLAUDE.md 文件的发现与加载
// 项目级记忆 + 用户级记忆
```

### 16.2 记忆类型

```typescript
// memdir/memoryTypes.ts (23KB)
// 定义记忆的分类和结构
```

### 16.3 记忆预取

在 Query 循环中，记忆预取与 API 调用**并行执行**：

```typescript
using pendingMemoryPrefetch = startRelevantMemoryPrefetch(messages, toolUseContext);
// ... API 调用期间预取完成 ...
// API 返回后消费预取结果
```

---

## 17. 状态管理 — AppState 与 Store

### 17.1 AppStateProvider

```typescript
// state/AppState.tsx
export function AppStateProvider({ children, initialState, onChangeAppState }) {
  const [store] = useState(() => createStore(
    initialState ?? getDefaultAppState(),
    onChangeAppState
  ));
  // 提供 AppStoreContext 给子组件
  return (
    <AppStoreContext.Provider value={store}>
      <MailboxProvider>
        <VoiceProvider>{children}</VoiceProvider>
      </MailboxProvider>
    </AppStoreContext.Provider>
  );
}
```

### 17.2 Store 结构

`AppStateStore.ts` 定义了 React 状态的完整类型：

```typescript
type AppState = {
  toolPermissionContext: ToolPermissionContext
  messages: Message[]
  // ... UI 状态、模式状态等
}
```

### 17.3 状态变更

```typescript
// onChangeAppState.ts 监听状态变化
// selectors.ts 提供状态选择器
// applySettingsChange() 应用设置变更
```

---

## 18. Build 系统与 Feature Flag

### 18.1 Bun Bundler

项目使用 **Bun** 作为打包器，利用 `bun:bundle` 的 `feature()` 函数实现**编译期 dead code elimination**：

```typescript
import { feature } from 'bun:bundle';

// 条件导入 — 非激活特性在编译时被完全移除
const proactive = feature('PROACTIVE')
  ? require('./commands/proactive.js').default
  : null;

// 条件代码块
if (feature('BRIDGE_MODE') && args[0] === 'remote-control') {
  // 远程控制逻辑 — 外部构建中不存在
}
```

### 18.2 主要 Feature Flags

| Flag | 功能 |
|------|------|
| `BRIDGE_MODE` | 远程控制/桥接模式 |
| `DAEMON` | 守护进程模式 |
| `COORDINATOR_MODE` | 多 Agent 协调模式 |
| `KAIROS` | 助手模式 |
| `PROACTIVE` | 主动模式 |
| `AGENT_TRIGGERS` | Agent 触发器 |
| `VOICE_MODE` | 语音模式 |
| `HISTORY_SNIP` | 历史裁剪 |
| `REACTIVE_COMPACT` | 响应式压缩 |
| `CONTEXT_COLLAPSE` | 上下文折叠 |
| `TOKEN_BUDGET` | Token 预算管理 |
| `TEMPLATES` | 模板系统 |
| `EXPERIMENTAL_SKILL_SEARCH` | 技能搜索 |

### 18.3 启动性能优化

```typescript
// main.tsx 顶部的 side-effect import
profileCheckpoint('main_tsx_entry');
startMdmRawRead();       // 并行 MDM 读取
startKeychainPrefetch(); // 并行 Keychain 预取

// 动态 import 最小化冷启动时间
const { renderAndRun } = await import('./interactiveHelpers.js');
```

---

## 19. 关键设计模式总结

### 19.1 AsyncGenerator 模式

Query 循环和工具执行都使用 **AsyncGenerator** 实现流式处理：

```typescript
async function* query(params): AsyncGenerator<StreamEvent | Message, Terminal> {
  yield { type: 'stream_request_start' };
  // ... 流式处理
  yield assistantMessage;
  yield toolResult;
  return terminal;
}
```

这使得 UI 可以**实时渲染**流式响应，无需等待完整结果。

### 19.2 React + Terminal 融合

Claude Code 创造性地将 **React 组件模型** 应用于终端 UI：

- 组件化构建界面（`Messages`, `Spinner`, `StatusLine`）
- Hook 管理副作用（`useCanUseTool`, `useVoice`, `useTypeahead`）
- Context 共享状态（`AppStoreContext`, `StatsContext`）
- 自定义 reconciler 实现 React → Terminal DOM 的映射

### 19.3 分层工具架构

每个工具都是**自包含的模块**，包含：
- 定义（Schema + 执行逻辑）
- UI（React 组件）
- 权限（检查逻辑）
- 提示词（系统提示词注入）

### 19.4 Feature Flag 驱动的代码分割

通过 `feature()` 实现：
- 编译期 dead code elimination
- 运行时特性开关（GrowthBook）
- 安全的特性灰度

### 19.5 并发优先

- 工具执行：只读工具自动并发
- Agent：支持后台执行
- 启动：MDM/Keychain/Config 并行初始化
- 记忆预取：与 API 调用并行

### 19.6 性能优化

- **快路径优先**：`--version` 零模块加载
- **动态导入**：大模块按需加载
- **双缓冲渲染**：避免终端闪烁
- **差量更新**：只重绘变化部分
- **Memoize**：`init()` 函数只执行一次
- **启动性能分析**：`profileCheckpoint` 追踪每个阶段

---

## 附录：关键文件速查表

| 文件 | 大小 | 作用 |
|------|------|------|
| `main.tsx` | ~800KB | CLI 定义，命令行参数解析 |
| `screens/REPL.tsx` | ~896KB | 交互式聊天界面（最大单文件） |
| `ink/ink.tsx` | ~252KB | 终端渲染引擎 |
| `cli/print.ts` | ~213KB | 输出格式化 |
| `hooks/useTypeahead.tsx` | ~213KB | 自动补全 |
| `utils/ansiToPng.ts` | ~215KB | ANSI → PNG 转换 |
| `utils/messages.ts` | ~193KB | 消息处理工具 |
| `utils/sessionStorage.ts` | ~181KB | 会话存储 |
| `utils/hooks.ts` | ~159KB | Hook 系统 |
| `components/Stats.tsx` | ~153KB | 统计显示 |
| `components/VirtualMessageList.tsx` | ~149KB | 虚拟消息列表 |
| `components/Messages.tsx` | ~148KB | 消息列表 |
| `bridge/bridgeMain.ts` | ~116KB | 远程控制主逻辑 |
| `hooks/useReplBridge.tsx` | ~116KB | REPL 桥接 |
| `commands/insights.ts` | ~116KB | 洞察命令 |
| `bridge/replBridge.ts` | ~101KB | REPL 桥接实现 |
| `hooks/useVoiceIntegration.tsx` | ~99KB | 语音集成 |
| `query.ts` | ~69KB | 查询循环核心 |
| `utils/auth.ts` | ~65KB | 认证逻辑 |
| `utils/config.ts` | ~64KB | 配置管理 |
| `ink/render-node-to-output.ts` | ~63KB | 节点→输出转换 |
| `screens/ResumeConversation.tsx` | ~60KB | 恢复会话界面 |

---

> **总结**：Claude Code 是一个工程设计极其精良的 CLI 应用。它将 React 组件模型创新性地应用于终端 UI，通过 AsyncGenerator 实现流式 LLM 交互，用 Feature Flag 驱动的编译期优化来管理功能复杂度，并通过分层架构（Entry → State → UI → Query → Tool → Service → Utils）保持了良好的代码组织。其工具系统、Agent 系统和权限系统的设计都体现了对安全性和可扩展性的深度思考。
