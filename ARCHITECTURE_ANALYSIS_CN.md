# OpenClaw 项目架构深度分析

> 这份文档面向初学者，详细解析 OpenClaw 项目的架构设计和先进实践，帮助你构建类似的多通道消息平台。

## 目录

1. [项目概览](#项目概览)
2. [核心架构设计](#核心架构设计)
3. [先进的技术实践](#先进的技术实践)
4. [插件系统详解](#插件系统详解)
5. [消息路由机制](#消息路由机制)
6. [如何构建类似产品](#如何构建类似产品)
7. [学习路线图](#学习路线图)

---

## 项目概览

### 基本信息

- **项目规模**: 1,652+ 源文件
- **语言**: TypeScript (ESM)
- **运行时**: Node.js 22+ / Bun
- **包管理**: pnpm (主要) / Bun
- **测试**: Vitest + V8 Coverage (70% 覆盖率)
- **代码质量**: Oxlint + Oxfmt

### 架构特点

OpenClaw 是一个**多通道消息平台**，核心特点包括：

1. **统一的消息抽象层** - 支持 10+ 种消息平台（Telegram, Discord, Slack, Signal, WhatsApp, iMessage 等）
2. **插件化架构** - 42+ 扩展插件，易于添加新通道
3. **智能路由系统** - 基于会话的消息路由和状态管理
4. **依赖注入** - 松耦合的模块化设计
5. **事件驱动** - 异步消息处理和生命周期管理

---

## 核心架构设计

### 1. 分层架构

```
┌─────────────────────────────────────────────┐
│           CLI Layer (用户界面)                │
│   src/cli/ + src/commands/                  │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│      Application Layer (业务逻辑)            │
│   src/agents/ + src/infra/                  │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│      Channel Layer (通道抽象)                │
│   src/channels/ + src/routing/              │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│      Plugin Layer (具体实现)                 │
│   extensions/* (telegram, discord, etc.)    │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│      Gateway Layer (运行时)                  │
│   src/gateway/                              │
└─────────────────────────────────────────────┘
```

### 2. CLI 系统 - 简洁而强大

#### 核心设计模式

OpenClaw 的 CLI 系统展示了**关注点分离**的最佳实践：

```typescript
// src/cli/program/build-program.ts (仅 18 行!)
export function buildProgram() {
  const program = new Command();
  const ctx = createProgramContext();
  const argv = process.argv;

  configureProgramHelp(program, ctx);           // 1. 配置帮助系统
  registerPreActionHooks(program, ctx);         // 2. 注册前置钩子
  registerProgramCommands(program, ctx, argv);  // 3. 注册命令

  return program;
}
```

**亮点分析**：
- ✅ **单一职责** - 每个函数只做一件事
- ✅ **可测试性** - 每个步骤可独立测试
- ✅ **可扩展性** - 添加新功能只需添加注册器

#### 命令注册表 - 声明式设计

```typescript
// src/cli/program/command-registry.ts
export const commandRegistry: CommandRegistration[] = [
  {
    id: "setup",
    register: ({ program }) => registerSetupCommand(program),
  },
  {
    id: "agent",
    register: ({ program, ctx }) =>
      registerAgentCommands(program, {
        agentChannelOptions: ctx.agentChannelOptions
      }),
    routes: [routeAgentsList],  // 快速路径优化
  },
  // ... 更多命令
];
```

**先进之处**：
1. **路由快速路径** - 常用命令可跳过完整框架加载
2. **声明式配置** - 易于理解和维护
3. **延迟加载** - 按需加载命令实现

---

### 3. 依赖注入系统 - 简洁实用

#### 核心依赖定义

```typescript
// src/cli/deps.ts (42 行)
export type CliDeps = {
  sendMessageWhatsApp: typeof sendMessageWhatsApp;
  sendMessageTelegram: typeof sendMessageTelegram;
  sendMessageDiscord: typeof sendMessageDiscord;
  sendMessageSlack: typeof sendMessageSlack;
  sendMessageSignal: typeof sendMessageSignal;
  sendMessageIMessage: typeof sendMessageIMessage;
};

export function createDefaultDeps(): CliDeps {
  return {
    sendMessageWhatsApp,
    sendMessageTelegram,
    sendMessageDiscord,
    sendMessageSlack,
    sendMessageSignal,
    sendMessageIMessage,
  };
}
```

**优势**：
- ✅ **可测试** - 轻松注入 mock 实现
- ✅ **解耦** - CLI 层不依赖具体实现
- ✅ **灵活** - 运行时可替换实现

#### 桥接适配器

```typescript
// 将 CLI 依赖转换为 Outbound 依赖
export function createOutboundSendDeps(deps: CliDeps): OutboundSendDeps {
  return {
    sendWhatsApp: deps.sendMessageWhatsApp,
    sendTelegram: deps.sendMessageTelegram,
    sendDiscord: deps.sendMessageDiscord,
    sendSlack: deps.sendMessageSlack,
    sendSignal: deps.sendMessageSignal,
    sendIMessage: deps.sendMessageIMessage,
  };
}
```

**设计原则**：
- 适配器模式连接不同层
- 类型安全的依赖转换
- 清晰的数据流向

---

### 4. 配置管理系统 - 工业级实现

#### 核心特性

OpenClaw 的配置系统是一个**完整的配置管理解决方案**：

```typescript
// src/config/io.ts (614 行)
export function loadConfig(configPath: string): OpenClawConfig {
  // 1. JSON5 解析 - 支持注释和更灵活语法
  const parsed = JSON5.parse(raw);

  // 2. Include 指令 - 组合多个配置文件
  const resolved = resolveConfigIncludes(parsed, configPath, { ... });

  // 3. 环境变量替换 - ${VAR} 语法
  const substituted = resolveConfigEnvVars(resolved, process.env);

  // 4. 插件验证 - 确保配置符合 schema
  const validated = validateConfigObjectWithPlugins(substituted);

  // 5. 应用默认值链
  const config = applyModelDefaults(
    applyCompactionDefaults(
      applyContextPruningDefaults(
        applyAgentDefaults(
          applySessionDefaults(
            applyLoggingDefaults(
              applyMessageDefaults(validated.config)
            )
          )
        )
      )
    )
  );

  return config;
}
```

#### 高级功能

**1. 配置缓存**
```typescript
// 200ms TTL，避免频繁读取
const CONFIG_CACHE_TTL = 200;
```

**2. 备份轮转**
```typescript
// 保留 5 个历史版本
const MAX_BACKUP_COUNT = 5;
```

**3. Include 指令**
```json5
{
  "$include": "./base-config.json5",
  "agents": { /* 覆盖基础配置 */ }
}
```

**4. 环境变量替换**
```json5
{
  "telegram": {
    "botToken": "${TELEGRAM_BOT_TOKEN}"
  }
}
```

**5. 版本检查**
```typescript
// 警告来自未来版本的配置
if (configVersion > currentVersion) {
  console.warn("Config from newer version detected");
}
```

---

## 先进的技术实践

### 1. 适配器模式 - 统一多通道接口

#### ChannelPlugin 接口

这是 OpenClaw 架构的核心 - 所有消息通道都实现相同的接口：

```typescript
// src/channels/plugins/types.plugin.ts
export type ChannelPlugin<ResolvedAccount = any> = {
  id: ChannelId;                          // 通道标识
  meta: ChannelMeta;                      // 元数据（名称、图标等）
  capabilities: ChannelCapabilities;       // 功能声明

  // 核心适配器
  config: ChannelConfigAdapter<ResolvedAccount>;
  onboarding?: ChannelOnboardingAdapter;
  setup?: ChannelSetupAdapter;
  pairing?: ChannelPairingAdapter;
  security?: ChannelSecurityAdapter<ResolvedAccount>;

  // 消息处理
  outbound?: ChannelOutboundAdapter;      // 发送消息
  messaging?: ChannelMessagingAdapter;     // 消息操作
  streaming?: ChannelStreamingAdapter;     // 流式消息
  threading?: ChannelThreadingAdapter;     // 线程支持

  // 群组和权限
  groups?: ChannelGroupAdapter;
  mentions?: ChannelMentionAdapter;
  actions?: ChannelMessageActionAdapter;

  // 网关集成
  gateway?: ChannelGatewayAdapter<ResolvedAccount>;
  status?: ChannelStatusAdapter<ResolvedAccount>;

  // 工具扩展
  agentTools?: ChannelAgentToolFactory | ChannelAgentTool[];
};
```

#### 能力声明系统

```typescript
export type ChannelCapabilities = {
  chatTypes: Array<"direct" | "group" | "channel" | "thread">;
  polls?: boolean;          // 支持投票
  reactions?: boolean;      // 支持表情回应
  edit?: boolean;           // 支持编辑消息
  unsend?: boolean;         // 支持撤回消息
  reply?: boolean;          // 支持回复
  effects?: boolean;        // 支持特效
  groupManagement?: boolean; // 支持群组管理
  threads?: boolean;        // 支持线程
  media?: boolean;          // 支持媒体文件
  nativeCommands?: boolean; // 支持原生命令
  blockStreaming?: boolean; // 阻止流式消息
};
```

**设计优势**：
- ✅ **多态性** - 所有通道可互换使用
- ✅ **可发现性** - 通过 capabilities 了解通道特性
- ✅ **类型安全** - TypeScript 确保实现完整

#### 真实示例 - Telegram 插件

```typescript
// extensions/telegram/index.ts
export const telegramPlugin: ChannelPlugin<ResolvedTelegramAccount> = {
  id: "telegram",
  meta: {
    label: "Telegram",
    systemImage: "paperplane",
    docsPath: "/channels/telegram",
  },

  capabilities: {
    chatTypes: ["direct", "group", "channel", "thread"],
    reactions: true,
    threads: true,
    media: true,
    nativeCommands: true,
    blockStreaming: true,
  },

  // 配置适配器
  config: {
    listAccountIds: (cfg) => listTelegramAccountIds(cfg),
    resolveAccount: (cfg, accountId) =>
      resolveTelegramAccount({ cfg, accountId }),
    defaultAccountId: (cfg) =>
      resolveDefaultTelegramAccountId(cfg),
  },

  // 安全适配器
  security: {
    resolveDmPolicy: ({ cfg, accountId, account }) => ({
      policy: account.config.dmPolicy ?? "pairing",
      allowFrom: account.config.allowFrom ?? [],
      approveHint: "Use /approve to allow this user",
    }),
  },

  // 消息发送适配器
  outbound: {
    deliveryMode: "direct",
    chunker: (text, limit) =>
      chunkMarkdownText(text, limit),
    chunkerMode: "markdown",
    textChunkLimit: 4000,

    sendText: async ({ to, text, accountId, replyToId }) => {
      // 调用 Telegram Bot API
      const result = await bot.sendMessage(to, text, {
        parse_mode: "MarkdownV2",
        reply_to_message_id: replyToId,
      });
      return { success: true, messageId: String(result.message_id) };
    },

    sendMedia: async ({ to, text, mediaUrl, accountId }) => {
      // 处理媒体发送
      // ...
    },
  },

  // 网关适配器 - 监听消息
  gateway: {
    startAccount: async (ctx) => {
      return monitorTelegramProvider({
        token: ctx.account.config.botToken,
        accountId: ctx.account.accountId,
        config: ctx.cfg,
        runtime: ctx.runtime,
        abortSignal: ctx.abortSignal,
      });
    },
  },
};
```

**学习要点**：
1. **接口实现** - 只需实现需要的适配器
2. **渐进式增强** - 从基础功能开始，逐步添加高级特性
3. **运行时注入** - 通过 `runtime` 访问核心功能

---

### 2. 插件系统 - 完整的扩展机制

#### 插件加载流程

```typescript
// src/plugins/loader.ts
export function loadOpenClawPlugins(options: PluginLoadOptions): PluginRegistry {
  // 1. 发现插件
  const discovery = discoverOpenClawPlugins({
    workspaceDir: options.workspaceDir,
    extraPaths: normalized.loadPaths,
  });

  // 2. 加载 manifest
  const manifestRegistry = loadPluginManifestRegistry({
    config: cfg,
    candidates: discovery.candidates,
  });

  // 3. 使用 jiti 加载插件模块
  const jiti = createJiti(import.meta.url, {
    interopDefault: true,
    alias: { "openclaw/plugin-sdk": pluginSdkPath },
  });

  // 4. 验证配置
  const validatedConfig = validatePluginConfig({
    schema: manifestRecord.configSchema,
    value: entry?.config,
  });

  // 5. 调用 register 函数
  const api = createApi(record, {
    config: cfg,
    pluginConfig: validatedConfig.value,
  });
  register(api);

  return registry;
}
```

#### 插件结构

**最简插件示例**：

```typescript
// extensions/telegram/index.ts
import type { OpenClawPluginApi } from "openclaw/plugin-sdk";
import { emptyPluginConfigSchema } from "openclaw/plugin-sdk";
import { telegramPlugin } from "./src/channel.js";
import { setTelegramRuntime } from "./src/runtime.js";

const plugin = {
  id: "telegram",
  name: "Telegram",
  description: "Telegram channel plugin",
  configSchema: emptyPluginConfigSchema(),

  register(api: OpenClawPluginApi) {
    // 1. 注入运行时
    setTelegramRuntime(api.runtime);

    // 2. 注册通道
    api.registerChannel({ plugin: telegramPlugin });
  },
};

export default plugin;
```

#### 运行时注入模式

```typescript
// extensions/telegram/src/runtime.ts (15 行)
let runtime: PluginRuntime | null = null;

export function setTelegramRuntime(next: PluginRuntime) {
  runtime = next;
}

export function getTelegramRuntime(): PluginRuntime {
  if (!runtime) {
    throw new Error("Telegram runtime not initialized");
  }
  return runtime;
}
```

**为什么这样设计**：
- ✅ 插件可以访问核心功能（配置、日志、工具等）
- ✅ 保持松耦合 - 运行时由核心注入
- ✅ 类型安全 - TypeScript 确保 API 正确使用

#### 插件注册表 - 全局单例

```typescript
// src/plugins/runtime.ts (58 行)
const REGISTRY_STATE = Symbol.for("openclaw.pluginRegistryState");

type RegistryState = {
  registry: PluginRegistry | null;
  key: string | null;
};

export function setActivePluginRegistry(
  registry: PluginRegistry,
  cacheKey?: string
) {
  state.registry = registry;
  state.key = cacheKey ?? null;
}

export function requireActivePluginRegistry(): PluginRegistry {
  if (!state.registry) {
    state.registry = createEmptyRegistry();
  }
  return state.registry;
}
```

**注册表结构**：
```typescript
const createEmptyRegistry = (): PluginRegistry => ({
  plugins: [],          // 插件记录
  tools: [],           // AI 工具
  hooks: [],           // 钩子
  typedHooks: [],      // 类型化钩子
  channels: [],        // 通道插件
  providers: [],       // 提供者
  gatewayHandlers: {}, // 网关处理器
  httpHandlers: [],    // HTTP 处理器
  httpRoutes: [],      // HTTP 路由
  cliRegistrars: [],   // CLI 命令注册器
  services: [],        // 服务
  commands: [],        // 命令
  diagnostics: [],     // 诊断信息
});
```

---

### 3. 消息路由系统 - 会话管理的核心

#### 路由解析器

```typescript
// src/routing/resolve-route.ts
export type ResolveAgentRouteInput = {
  cfg: OpenClawConfig;
  channel: string;
  accountId?: string | null;
  peer?: RoutePeer | null;       // 对话 ID
  parentPeer?: RoutePeer | null; // 线程继承
  guildId?: string | null;       // Discord 服务器
  teamId?: string | null;        // MS Teams 团队
};

export type ResolvedAgentRoute = {
  agentId: string;          // 分配的 AI 代理
  channel: string;
  accountId: string;
  sessionKey: string;       // 会话密钥
  mainSessionKey: string;   // 主会话密钥
  matchedBy:                // 匹配方式
    | "binding.peer"        // 对话级别
    | "binding.peer.parent" // 线程继承
    | "binding.guild"       // 服务器级别
    | "binding.team"        // 团队级别
    | "binding.account"     // 账户级别
    | "binding.channel"     // 通道级别
    | "default";            // 默认
};
```

#### 路由优先级

OpenClaw 实现了一个**分层路由系统**：

```typescript
// 优先级从高到低
function resolveAgentRoute(input: ResolveAgentRouteInput): ResolvedAgentRoute {
  // 1. Peer 绑定 - 直接匹配对话 ID
  const peerBinding = findBindingByPeer(cfg, channel, accountId, peer);
  if (peerBinding) {
    return createRoute(peerBinding, "binding.peer");
  }

  // 2. Parent Peer 绑定 - 线程继承父对话绑定
  if (parentPeer) {
    const parentBinding = findBindingByPeer(cfg, channel, accountId, parentPeer);
    if (parentBinding) {
      return createRoute(parentBinding, "binding.peer.parent");
    }
  }

  // 3. Guild 绑定 - Discord/Slack 服务器级别
  if (guildId) {
    const guildBinding = findBindingByGuild(cfg, channel, accountId, guildId);
    if (guildBinding) {
      return createRoute(guildBinding, "binding.guild");
    }
  }

  // 4. Team 绑定 - MS Teams 团队级别
  if (teamId) {
    const teamBinding = findBindingByTeam(cfg, channel, accountId, teamId);
    if (teamBinding) {
      return createRoute(teamBinding, "binding.team");
    }
  }

  // 5. Account 绑定 - 账户级别
  const accountBinding = findBindingByAccount(cfg, channel, accountId);
  if (accountBinding) {
    return createRoute(accountBinding, "binding.account");
  }

  // 6. Channel 绑定 - 通道级别（支持 * 通配符）
  const channelBinding = findBindingByChannel(cfg, channel);
  if (channelBinding) {
    return createRoute(channelBinding, "binding.channel");
  }

  // 7. 默认路由
  return createDefaultRoute(cfg);
}
```

#### 会话密钥生成

```typescript
// src/routing/session-key.ts
export function buildAgentSessionKey(params: {
  agentId: string;
  channel: string;
  accountId?: string | null;
  peer?: RoutePeer | null;
  dmScope?: "main" | "per-peer" | "per-channel-peer" | "per-account-channel-peer";
  identityLinks?: Record<string, string[]>;
}): string {
  const { agentId, channel, accountId, peer, dmScope } = params;

  // 根据 dmScope 决定会话隔离级别
  switch (dmScope) {
    case "main":
      // 所有对话共享会话
      return `${agentId}::main`;

    case "per-peer":
      // 每个对话独立会话
      return `${agentId}::${channel}:${normalizeId(peer.id)}`;

    case "per-channel-peer":
      // 每个通道的对话独立会话
      return `${agentId}::${channel}:${accountId}:${normalizeId(peer.id)}`;

    case "per-account-channel-peer":
      // 每个账户-通道-对话独立会话
      return `${agentId}::${channel}:${accountId}:${normalizeId(peer.id)}`;

    default:
      return `${agentId}::main`;
  }
}
```

**学习要点**：
1. **分层匹配** - 从具体到通用的匹配策略
2. **会话隔离** - 灵活的会话作用域控制
3. **线程继承** - 子对话继承父对话的路由

---

### 4. 网关服务器 - 事件驱动架构

#### 通道生命周期管理

```typescript
// src/gateway/server-channels.ts
export type ChannelManager = {
  getRuntimeSnapshot: () => ChannelRuntimeSnapshot;
  startChannels: () => Promise<void>;
  startChannel: (channel: ChannelId, accountId?: string) => Promise<void>;
  stopChannel: (channel: ChannelId, accountId?: string) => Promise<void>;
  markChannelLoggedOut: (channelId: ChannelId, cleared: boolean, accountId?: string) => void;
};

export function createChannelManager(opts: ChannelManagerOptions): ChannelManager {
  const channelStores = new Map<ChannelId, ChannelRuntimeStore>();

  const startChannel = async (channelId: ChannelId, accountId?: string) => {
    const plugin = getChannelPlugin(channelId);
    const startAccount = plugin?.gateway?.startAccount;

    // 并行启动所有账户
    await Promise.all(
      accountIds.map(async (id) => {
        const account = plugin.config.resolveAccount(cfg, id);

        // 1. 检查启用状态
        const enabled = plugin.config.isEnabled
          ? plugin.config.isEnabled(account, cfg)
          : isAccountEnabled(account);
        if (!enabled) return;

        // 2. 检查配置状态
        const configured = await plugin.config.isConfigured?.(account, cfg) ?? true;
        if (!configured) return;

        // 3. 创建 AbortController
        const abort = new AbortController();
        store.aborts.set(id, abort);

        // 4. 更新运行时状态
        setRuntime(channelId, id, {
          running: true,
          lastStartAt: Date.now()
        });

        // 5. 启动账户
        const task = startAccount({
          cfg,
          account,
          runtime,
          abortSignal: abort.signal
        });
        store.tasks.set(id, task);
      })
    );
  };

  const stopChannel = async (channelId: ChannelId, accountId?: string) => {
    const store = getStore(channelId);

    for (const [id, abort] of store.aborts.entries()) {
      if (accountId && id !== accountId) continue;

      // 触发取消
      abort.abort();

      // 等待任务完成
      const task = store.tasks.get(id);
      if (task) {
        await task.catch(() => {});
      }

      // 清理状态
      store.aborts.delete(id);
      store.tasks.delete(id);
      setRuntime(channelId, id, { running: false });
    }
  };

  return {
    getRuntimeSnapshot,
    startChannels,
    startChannel,
    stopChannel,
    markChannelLoggedOut
  };
}
```

**优雅取消机制**：
```typescript
// 使用 AbortController 管理生命周期
const abort = new AbortController();

const task = startAccount({
  cfg,
  account,
  runtime,
  abortSignal: abort.signal,  // 传递取消信号
});

// 需要停止时
abort.abort();
await task.catch(() => {});  // 等待清理完成
```

**学习要点**：
1. **并行启动** - 使用 `Promise.all` 提升性能
2. **优雅关闭** - AbortController 标准化取消机制
3. **状态追踪** - 完整的运行时状态管理

---

### 5. 测试策略 - 多层次覆盖

#### 测试金字塔

```
         /\
        /  \
       / E2E \          Docker 环境集成测试
      /-------\
     /  Live   \        真实 API 测试
    /-----------\
   /    Unit     \      单元测试 (70% 覆盖率)
  /---------------\
```

#### Vitest 配置

```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    testTimeout: 120_000,
    pool: "forks",
    maxWorkers: isCI ? 4 : 16,
    include: [
      "src/**/*.test.ts",
      "extensions/**/*.test.ts"
    ],

    coverage: {
      provider: "v8",
      reporter: ["text", "lcov"],
      thresholds: {
        lines: 70,
        functions: 70,
        branches: 55,
        statements: 70,
      },

      // 策略性排除
      exclude: [
        "src/**/*.test.ts",
        "src/cli/**",       // CLI 由烟雾测试覆盖
        "src/commands/**",  // 命令由 E2E 覆盖
        "src/gateway/**",   // 网关由集成测试覆盖
        "src/wizard/**",    // 向导由手动测试覆盖
        // 通道实现主要通过集成/手动测试
      ],
    },
  },
});
```

#### 测试类型

**1. 单元测试**
```typescript
// src/plugin-sdk/index.test.ts
describe("plugin-sdk exports", () => {
  it("does not expose runtime modules", () => {
    const forbidden = [
      "chunkMarkdownText",
      "loadConfig",
      "sendMessageSlack",
      // ...
    ];
    for (const key of forbidden) {
      expect(Object.prototype.hasOwnProperty.call(sdk, key)).toBe(false);
    }
  });

  it("exposes channel types", () => {
    expect(typeof sdk.getChatChannelMeta).toBe("function");
  });
});
```

**2. E2E 测试**
```bash
# Docker 环境的完整流程测试
pnpm test:docker:onboard        # 入门流程
pnpm test:docker:live-gateway   # 网关集成
pnpm test:docker:live-models    # 模型 API
```

**3. Live 测试**
```bash
# 真实 API 集成测试（需要凭证）
CLAWDBOT_LIVE_TEST=1 pnpm test:live
```

---

## 如何构建类似产品

### 第一阶段：核心架构 (2-3 个月)

#### 步骤 1: 搭建基础 CLI 框架

```typescript
// src/cli/program.ts
import { Command } from "commander";

export function buildProgram() {
  const program = new Command()
    .name("myapp")
    .version("1.0.0")
    .description("Multi-channel messaging platform");

  // 注册命令
  program
    .command("send")
    .description("Send a message")
    .option("-c, --channel <channel>", "Channel to use")
    .option("-t, --to <recipient>", "Recipient")
    .option("-m, --message <text>", "Message text")
    .action(async (options) => {
      await sendMessage(options);
    });

  return program;
}

// src/index.ts
import { buildProgram } from "./cli/program.js";

const program = buildProgram();
program.parse();
```

**学习资源**：
- Commander.js 文档: https://github.com/tj/commander.js
- Chalk (终端样式): https://github.com/chalk/chalk
- Inquirer (交互式提示): https://github.com/SBoudrias/Inquirer.js

#### 步骤 2: 实现配置管理

```typescript
// src/config/loader.ts
import JSON5 from "json5";
import fs from "node:fs/promises";
import path from "node:path";

export interface AppConfig {
  channels: {
    telegram?: {
      botToken: string;
      enabled: boolean;
    };
    discord?: {
      botToken: string;
      enabled: boolean;
    };
  };
}

export async function loadConfig(configPath: string): Promise<AppConfig> {
  // 1. 读取文件
  const raw = await fs.readFile(configPath, "utf-8");

  // 2. JSON5 解析
  const parsed = JSON5.parse(raw);

  // 3. 环境变量替换
  const resolved = resolveEnvVars(parsed);

  // 4. 验证
  const validated = validateConfig(resolved);

  return validated;
}

function resolveEnvVars(obj: any): any {
  if (typeof obj === "string") {
    return obj.replace(/\$\{([^}]+)\}/g, (_, key) => {
      return process.env[key] || "";
    });
  }
  if (Array.isArray(obj)) {
    return obj.map(resolveEnvVars);
  }
  if (obj && typeof obj === "object") {
    const result: any = {};
    for (const [key, value] of Object.entries(obj)) {
      result[key] = resolveEnvVars(value);
    }
    return result;
  }
  return obj;
}
```

**学习资源**：
- JSON5: https://json5.org/
- Zod (运行时验证): https://zod.dev/

#### 步骤 3: 定义通道接口

```typescript
// src/channels/types.ts
export interface ChannelAdapter {
  id: string;
  name: string;

  // 发送消息
  sendText(params: {
    to: string;
    text: string;
    accountId?: string;
  }): Promise<SendResult>;

  // 发送媒体
  sendMedia?(params: {
    to: string;
    text?: string;
    mediaUrl: string;
    accountId?: string;
  }): Promise<SendResult>;

  // 启动监听
  start?(params: {
    config: any;
    onMessage: (message: InboundMessage) => void;
    abortSignal: AbortSignal;
  }): Promise<void>;
}

export interface SendResult {
  success: boolean;
  messageId?: string;
  error?: string;
}

export interface InboundMessage {
  channel: string;
  accountId: string;
  from: {
    id: string;
    name?: string;
  };
  chat: {
    id: string;
    type: "direct" | "group";
  };
  text: string;
  timestamp: number;
}
```

#### 步骤 4: 实现第一个通道 (Telegram)

```typescript
// src/channels/telegram.ts
import TelegramBot from "node-telegram-bot-api";
import type { ChannelAdapter, SendResult, InboundMessage } from "./types.js";

export class TelegramChannel implements ChannelAdapter {
  id = "telegram";
  name = "Telegram";

  async sendText({ to, text, accountId }): Promise<SendResult> {
    const bot = this.getBot(accountId);
    try {
      const result = await bot.sendMessage(to, text, {
        parse_mode: "Markdown",
      });
      return {
        success: true,
        messageId: String(result.message_id)
      };
    } catch (error) {
      return {
        success: false,
        error: String(error)
      };
    }
  }

  async start({ config, onMessage, abortSignal }): Promise<void> {
    const bot = new TelegramBot(config.botToken, { polling: true });

    bot.on("message", (msg) => {
      if (abortSignal.aborted) return;

      onMessage({
        channel: "telegram",
        accountId: "default",
        from: {
          id: String(msg.from?.id),
          name: msg.from?.username,
        },
        chat: {
          id: String(msg.chat.id),
          type: msg.chat.type === "private" ? "direct" : "group",
        },
        text: msg.text || "",
        timestamp: msg.date * 1000,
      });
    });

    // 等待取消信号
    await new Promise<void>((resolve) => {
      abortSignal.addEventListener("abort", () => {
        bot.stopPolling();
        resolve();
      });
    });
  }

  private getBot(accountId?: string): TelegramBot {
    // 从配置获取 bot
    // ...
  }
}
```

**学习资源**：
- Telegram Bot API: https://core.telegram.org/bots/api
- node-telegram-bot-api: https://github.com/yagop/node-telegram-bot-api

---

### 第二阶段：插件系统 (1-2 个月)

#### 步骤 5: 设计插件接口

```typescript
// src/plugins/types.ts
export interface PluginDefinition {
  id: string;
  name: string;
  version: string;

  // 注册函数
  register(api: PluginApi): void;
}

export interface PluginApi {
  // 注册通道
  registerChannel(channel: ChannelAdapter): void;

  // 注册命令
  registerCommand(command: {
    name: string;
    description: string;
    action: () => void;
  }): void;

  // 访问配置
  getConfig(): any;

  // 日志
  logger: {
    info(msg: string): void;
    error(msg: string): void;
  };
}
```

#### 步骤 6: 实现插件加载器

```typescript
// src/plugins/loader.ts
import { createJiti } from "jiti";
import fs from "node:fs";
import path from "node:path";

export interface PluginRegistry {
  plugins: PluginRecord[];
  channels: Map<string, ChannelAdapter>;
}

export interface PluginRecord {
  id: string;
  name: string;
  version: string;
  source: string;
  enabled: boolean;
}

export function loadPlugins(pluginsDir: string): PluginRegistry {
  const registry: PluginRegistry = {
    plugins: [],
    channels: new Map(),
  };

  // 1. 发现插件目录
  const entries = fs.readdirSync(pluginsDir, { withFileTypes: true });
  const pluginDirs = entries
    .filter(e => e.isDirectory())
    .map(e => path.join(pluginsDir, e.name));

  // 2. 使用 jiti 加载插件
  const jiti = createJiti(import.meta.url);

  for (const dir of pluginDirs) {
    const entryPoint = path.join(dir, "index.ts");
    if (!fs.existsSync(entryPoint)) continue;

    try {
      // 加载插件模块
      const mod = jiti(entryPoint);
      const plugin = mod.default as PluginDefinition;

      // 创建 API
      const api = createPluginApi(registry);

      // 调用注册函数
      plugin.register(api);

      // 记录插件
      registry.plugins.push({
        id: plugin.id,
        name: plugin.name,
        version: plugin.version,
        source: entryPoint,
        enabled: true,
      });
    } catch (error) {
      console.error(`Failed to load plugin from ${dir}:`, error);
    }
  }

  return registry;
}

function createPluginApi(registry: PluginRegistry): PluginApi {
  return {
    registerChannel(channel) {
      registry.channels.set(channel.id, channel);
    },

    registerCommand(command) {
      // 注册到 CLI
    },

    getConfig() {
      // 返回配置
    },

    logger: {
      info(msg) { console.log(msg); },
      error(msg) { console.error(msg); },
    },
  };
}
```

**学习资源**：
- jiti (运行时 TypeScript 加载): https://github.com/unjs/jiti

---

### 第三阶段：消息路由 (2-3 周)

#### 步骤 7: 实现路由系统

```typescript
// src/routing/router.ts
export interface RoutingConfig {
  bindings: RouteBinding[];
  defaultAgent: string;
}

export interface RouteBinding {
  channel: string;
  accountId?: string;
  chatId?: string;      // 特定对话
  groupId?: string;     // 特定群组
  agent: string;
}

export interface Route {
  agent: string;
  sessionKey: string;
  matchedBy: "chat" | "group" | "account" | "channel" | "default";
}

export function resolveRoute(params: {
  config: RoutingConfig;
  channel: string;
  accountId: string;
  chatId: string;
  chatType: "direct" | "group";
}): Route {
  const { config, channel, accountId, chatId, chatType } = params;

  // 1. 尝试匹配对话级别
  const chatBinding = config.bindings.find(b =>
    b.channel === channel &&
    b.accountId === accountId &&
    b.chatId === chatId
  );
  if (chatBinding) {
    return {
      agent: chatBinding.agent,
      sessionKey: `${chatBinding.agent}::${channel}:${accountId}:${chatId}`,
      matchedBy: "chat",
    };
  }

  // 2. 尝试匹配账户级别
  const accountBinding = config.bindings.find(b =>
    b.channel === channel &&
    b.accountId === accountId &&
    !b.chatId &&
    !b.groupId
  );
  if (accountBinding) {
    return {
      agent: accountBinding.agent,
      sessionKey: `${accountBinding.agent}::${channel}:${accountId}:${chatId}`,
      matchedBy: "account",
    };
  }

  // 3. 尝试匹配通道级别
  const channelBinding = config.bindings.find(b =>
    b.channel === channel &&
    !b.accountId &&
    !b.chatId &&
    !b.groupId
  );
  if (channelBinding) {
    return {
      agent: channelBinding.agent,
      sessionKey: `${channelBinding.agent}::${channel}:${accountId}:${chatId}`,
      matchedBy: "channel",
    };
  }

  // 4. 使用默认代理
  return {
    agent: config.defaultAgent,
    sessionKey: `${config.defaultAgent}::${channel}:${accountId}:${chatId}`,
    matchedBy: "default",
  };
}
```

---

### 第四阶段：消息处理 (2-3 周)

#### 步骤 8: 实现消息处理器

```typescript
// src/messaging/handler.ts
import type { InboundMessage } from "../channels/types.js";
import type { Route } from "../routing/router.js";

export interface MessageHandler {
  handle(message: InboundMessage, route: Route): Promise<void>;
}

export class DefaultMessageHandler implements MessageHandler {
  async handle(message: InboundMessage, route: Route): Promise<void> {
    try {
      // 1. 加载会话
      const session = await this.loadSession(route.sessionKey);

      // 2. 添加消息到历史
      session.messages.push({
        role: "user",
        content: message.text,
        timestamp: message.timestamp,
      });

      // 3. 调用 AI (例如 OpenAI)
      const response = await this.callAI({
        agent: route.agent,
        messages: session.messages,
      });

      // 4. 保存会话
      session.messages.push({
        role: "assistant",
        content: response.text,
        timestamp: Date.now(),
      });
      await this.saveSession(route.sessionKey, session);

      // 5. 发送回复
      const channel = this.getChannel(message.channel);
      await channel.sendText({
        to: message.chat.id,
        text: response.text,
        accountId: message.accountId,
      });
    } catch (error) {
      console.error("Failed to handle message:", error);
      // 可以发送错误消息给用户
    }
  }

  private async loadSession(key: string): Promise<Session> {
    // 从文件系统或数据库加载
    // ...
  }

  private async saveSession(key: string, session: Session): Promise<void> {
    // 保存到文件系统或数据库
    // ...
  }

  private async callAI(params: {
    agent: string;
    messages: Message[];
  }): Promise<{ text: string }> {
    // 调用 AI API (OpenAI, Anthropic, etc.)
    // ...
  }

  private getChannel(channelId: string): ChannelAdapter {
    // 从注册表获取通道
    // ...
  }
}

interface Session {
  messages: Message[];
}

interface Message {
  role: "user" | "assistant";
  content: string;
  timestamp: number;
}
```

---

### 第五阶段：网关服务器 (1-2 个月)

#### 步骤 9: 实现网关服务器

```typescript
// src/gateway/server.ts
import type { ChannelAdapter, InboundMessage } from "../channels/types.js";
import type { MessageHandler } from "../messaging/handler.js";
import type { RoutingConfig } from "../routing/router.js";
import { resolveRoute } from "../routing/router.js";

export interface GatewayServer {
  start(): Promise<void>;
  stop(): Promise<void>;
}

export function createGatewayServer(params: {
  channels: Map<string, ChannelAdapter>;
  handler: MessageHandler;
  routingConfig: RoutingConfig;
  config: any;
}): GatewayServer {
  const { channels, handler, routingConfig, config } = params;

  const abortControllers = new Map<string, AbortController>();

  async function start(): Promise<void> {
    console.log("Starting gateway server...");

    // 启动所有通道
    for (const [channelId, channel] of channels.entries()) {
      if (!channel.start) continue;

      const channelConfig = config.channels[channelId];
      if (!channelConfig?.enabled) continue;

      const abort = new AbortController();
      abortControllers.set(channelId, abort);

      // 启动监听
      channel.start({
        config: channelConfig,
        onMessage: async (message: InboundMessage) => {
          // 解析路由
          const route = resolveRoute({
            config: routingConfig,
            channel: message.channel,
            accountId: message.accountId,
            chatId: message.chat.id,
            chatType: message.chat.type,
          });

          // 处理消息
          await handler.handle(message, route);
        },
        abortSignal: abort.signal,
      });

      console.log(`Started channel: ${channelId}`);
    }

    console.log("Gateway server started");
  }

  async function stop(): Promise<void> {
    console.log("Stopping gateway server...");

    // 触发所有通道停止
    for (const abort of abortControllers.values()) {
      abort.abort();
    }

    abortControllers.clear();

    console.log("Gateway server stopped");
  }

  return { start, stop };
}
```

---

## 学习路线图

### 1. 基础知识 (1-2 个月)

**必学技能**：
- ✅ TypeScript 高级特性
  - 泛型、条件类型、工具类型
  - 类型推断和类型守卫
  - 模块系统 (ESM)
- ✅ Node.js 核心 API
  - fs/promises、path、process
  - EventEmitter、AbortController
  - 流 (Streams)
- ✅ 异步编程
  - Promise、async/await
  - 并发控制
  - 错误处理

**推荐资源**：
- TypeScript Handbook: https://www.typescriptlang.org/docs/handbook/intro.html
- Node.js 文档: https://nodejs.org/docs/latest/api/
- You Don't Know JS (Async): https://github.com/getify/You-Dont-Know-JS

### 2. 架构模式 (1 个月)

**必学模式**：
- ✅ 依赖注入 (Dependency Injection)
- ✅ 适配器模式 (Adapter Pattern)
- ✅ 工厂模式 (Factory Pattern)
- ✅ 策略模式 (Strategy Pattern)
- ✅ 观察者模式 (Observer Pattern)

**推荐资源**：
- Refactoring.Guru: https://refactoring.guru/design-patterns
- Clean Architecture (书籍)
- Domain-Driven Design (书籍)

### 3. 工具链 (2 周)

**必备工具**：
- ✅ Vitest - 测试框架
- ✅ Commander.js - CLI 框架
- ✅ Zod - 运行时验证
- ✅ jiti - TypeScript 运行时加载
- ✅ JSON5 - 配置解析

**推荐实践**：
- 从第一天开始写测试
- 使用 ESLint + Prettier
- 配置 Git hooks (husky, lint-staged)

### 4. 消息平台 API (按需学习)

**主要平台**：
- ✅ Telegram Bot API
- ✅ Discord.js
- ✅ Slack SDK
- ✅ WhatsApp (Baileys)
- ✅ Signal CLI

**学习策略**：
1. 先实现一个最简单的 bot
2. 理解每个平台的消息模型
3. 抽象出共同接口
4. 逐步添加高级功能

---

## 总结：OpenClaw 的先进之处

### 1. 架构层面

✅ **模块化设计** - 清晰的分层和职责分离
✅ **插件化架构** - 易于扩展和维护
✅ **依赖注入** - 松耦合、可测试
✅ **适配器模式** - 统一多通道接口
✅ **事件驱动** - 异步、非阻塞

### 2. 工程实践

✅ **类型安全** - 严格的 TypeScript 使用
✅ **高测试覆盖率** - 70% 单元测试 + E2E + Live 测试
✅ **代码质量控制** - 行数限制、linting、formatting
✅ **配置管理** - 完整的配置加载、验证、缓存机制
✅ **错误处理** - 类型化错误、优雅降级

### 3. 性能优化

✅ **路由快速路径** - 常用命令跳过完整框架加载
✅ **配置缓存** - 200ms TTL 减少 I/O
✅ **懒加载** - 按需加载插件和命令
✅ **并行启动** - 多账户并发启动

### 4. 开发体验

✅ **清晰的约定** - 一致的命名和结构
✅ **完善的文档** - 内联注释 + 外部文档
✅ **开发工具** - CLI、诊断、日志系统
✅ **渐进式复杂度** - 从简单到复杂的增量学习曲线

---

## 下一步行动

### 对初学者的建议

1. **从小做起** - 先实现一个简单的 Telegram bot
2. **逐步迭代** - 每次添加一个新功能
3. **多写测试** - 测试驱动开发 (TDD)
4. **阅读源码** - 深入学习 OpenClaw 的实现细节
5. **构建原型** - 快速验证想法，不追求完美

### 推荐的学习顺序

1. 实现一个基础的 CLI 工具 (1 周)
2. 添加配置管理 (1 周)
3. 实现第一个消息通道 (Telegram) (2 周)
4. 添加依赖注入 (1 周)
5. 实现插件系统 (2-3 周)
6. 添加消息路由 (2 周)
7. 实现网关服务器 (2-3 周)
8. 添加第二个通道 (Discord/Slack) (1-2 周)
9. 优化和重构 (持续)

**总计**: 约 3-4 个月可以构建一个基础版本

---

## 参考资源

### 官方文档
- OpenClaw 文档: https://docs.openclaw.ai/
- OpenClaw GitHub: https://github.com/openclaw/openclaw

### 技术栈
- TypeScript: https://www.typescriptlang.org/
- Node.js: https://nodejs.org/
- Vitest: https://vitest.dev/
- Commander.js: https://github.com/tj/commander.js
- Zod: https://zod.dev/

### 设计模式
- Refactoring.Guru: https://refactoring.guru/
- Patterns.dev: https://www.patterns.dev/

### 消息平台 API
- Telegram: https://core.telegram.org/bots/api
- Discord: https://discord.js.org/
- Slack: https://api.slack.com/

---

**祝你构建出色的产品！** 🚀
