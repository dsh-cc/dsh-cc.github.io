---
title: Plugins（插件）
description: dsh-cc 如何通过 dsh profile 与 bundle 完成自身组合，以及如何加载磁盘上已有的 Claude Code 插件。
---

# Plugins（插件）

在 dsh-cc 中，"插件"有两个互补的含义，本页两者都讲：

- **故事 A —— dsh 原生组合。** dsh-cc 本身以普通 dsh 插件的形式安装，按 `@dsh-cc/bundle-*` 包分组并挂载到 dsh profile 中。你的本地微调放在 `cordis.patch.yml` 文件里。
- **故事 B —— 加载 Claude Code 插件。** 通过 cc-plugin-loader，dsh-cc 可以发现并挂载磁盘上已有的 Claude Code 插件（一个 `plugin.json` 清单加若干组件目录），让你手头的插件资产继续可用。

前置条件：dsh >= 0.3.0-rc.2，并安装 `@dsh-cc/cli` 启动器（`npm install -g @dsh-cc/cli`）。

## 故事 A：dsh profile 与 bundle

### dsh-cc 是如何安装的

`dsh-cc` 启动器会创建并启动面向 CC 的 `tui` profile。如果不想依赖启动器，也可以显式组合这个 profile：

```sh
$ dsh plugin --profile tui add \
    @dsh-cc/bundle-permissions \
    @dsh-cc/bundle-shell \
    @dsh-cc/bundle-tui
$ dsh --profile tui
```

同一套后端也可以配合 dsh 的 Web UI 使用：

```sh
$ dsh plugin --profile web add \
    @dsh-cc/bundle-permissions \
    @dsh-cc/bundle-shell
$ dsh web
```

上面命令中挂载的三个可安装 bundle 包是
`@dsh-cc/bundle-permissions`、`@dsh-cc/bundle-shell` 和 `@dsh-cc/bundle-tui`
（`web` profile 不含 `bundle-tui`，因为它没有终端界面）。

官方包只来自 `@dsh-cc` npm scope。

### 用 cordis.patch.yml 做本地微调

你的 profile 仍然是普通的 dsh 组合。本地微调可以放在：

```text
~/.dsh/profiles/tui/cordis.patch.yml
```

它们在已安装的 bundle 之后生效，所以 patch 文件是你调整或覆盖 bundle 所挂载内容的地方，无需 fork 任何东西。

::: tip
把 bundle 包当作"已安装的基础"，把 `cordis.patch.yml` 当作其上的一层薄薄的本地配置。通过 `dsh plugin ... add` 升级 bundle；patch 文件里只保留真正属于你个人的内容。
:::

## 故事 B：加载 Claude Code 插件

dsh-cc 内置一个兼容插件加载器，读取 Claude Code 插件的 `plugin.json` 清单，并把每个组件作为内存中的 dsh 插件挂载。它本身不是一个运行时：它产出类型化的挂载点和结构化报告，把执行留给它注册到的主机接缝（seam）。

### 插件在哪里被发现

默认情况下，发现逻辑遵循磁盘布局，且插件状态是**双 home 制**：dsh home（`$DSH_HOME`，回退到 `~/.dsh`）是写入根目录，而 Claude home（`$CLAUDE_CONFIG_DIR`，回退到 `~/.claude`）保持完全可读。

- 启用集合是 `enabledPlugins`（按 claude-user → dsh-user → project → local 的 settings 级联，后读文件按键覆盖）与两个 home 合并后的 `plugins/installed_plugins.json` 的交集。键必须是精确的 `name@marketplace` 形式。
- 当两个 home 持有相同的键时，dsh 条目获胜——dsh 的 `enabledPlugins` 条目遮蔽 Claude 侧的对应项，dsh 的 `installed_plugins.json` 条目列表（即使是空列表）也会遮蔽该插件 id 的 Claude 侧条目。
- 无法读取的 JSON 和缺失的 `installPath` 会被跳过，而不是报错。

值得知道的几个后果：这个分叉是单向的（dsh-cc 能看到两个 home；真正的 Claude Code 只看到自己的）；一旦 dsh-cc 把某个 id 写入 dsh 的 `installed_plugins.json`，之后 Claude 侧对该 id 的改动对 dsh-cc 不可见（接管陈旧化）；`CLAUDE_CONFIG_DIR` 不再能搬移写入位置——所有 `/plugin` 修改都落在 dsh home 下，如需换位置请改用 `DSH_HOME`。

如果改为配置显式插件目录，这些目录会被扁平化：目录本身，或其一级子目录，只要包含 `.claude-plugin/plugin.json` 或顶层 `plugin.json`，就会作为插件根。仅包含 marketplace 的目录不是扁平化根。空列表表示禁用发现。

### 清单的几种形式

对每个插件根，清单按以下顺序解析：

1. `${root}/.claude-plugin/plugin.json` —— 首选的 Claude Code 路径。
2. `${root}/plugin.json` —— 旧式 / 显式插件目录形式。
3. `${root}/.claude-plugin/marketplace.json` 且匹配插件名 —— 合成 overlay 并取代默认的 `skills/` 扫描。marketplace 文件匹配不到名字就是硬性未命中，绝不会回落。
4. 否则加载器按插件根目录名合成一个清单，因此没有清单也能挂载默认目录。

加载器会校验 `name`（必填，kebab-case）、`version`、`description`、`author`，以及组件字段 `commands`、`agents`、`skills`、`hooks`、`mcpServers`、`settings`。格式错误的清单会在加载时抛错并带上插件名。未知的顶层字段会被忽略，与 Claude Code 的宽容处理一致。

### 会挂载什么

| 组件 | 来源 | 行为 |
| --- | --- | --- |
| `commands` | 清单条目；清单未声明 `commands` 时默认扫描 `commands/*.md` | 注册每个斜杠命令；处理器返回命令内容。嵌套的命令子目录会被跳过并说明原因；显式声明的 `commands` 会取代默认目录扫描。 |
| `agents` | `agents/` 目录或清单路径 | 加载为 agent 定义，并把每个注册为以插件名为命名空间的具名子代理提供者——Task 工具通过限定 id `plugin:agent` 派发它们（见 [Subagents](/zh/guide/subagents)）。 |
| `skills` | `skills/` 目录或清单路径 | 发现 `SKILL.md`，解析 frontmatter，并把每个注册为运行时技能。 |
| `hooks` | `hooks/hooks.json` 或内联 | 注入按事件划分的 hook 映射；在发布部署中 hook 桥提供该接缝，插件 hooks 会被合并并真正触发。 |
| `mcpServers` | 内联记录或 `.mcp.json` | 注册每个 MCP 服务器；在发布部署中 cc-shell 胶水提供该接缝，插件服务器会真正挂载。 |
| `settings` | 清单记录 | 按允许列表过滤（当前为 `agent`）后应用。 |
| `rules` | `rules/*.mdc`（仅 cursor 味插件） | 解析成带类型的条目并经 `rules` 接缝合并；渲染为一段 `cc:plugin-rules` 系统提示——见下方 Cursor 方言一节。 |

::: warning
`settings` 组件仍依赖部署方提供的接缝：没有它时会报告为 `skipped`。`mcpServers` 与 `hooks` 在发布部署中无需额外配置即可工作。被跳过的组件不会让整个插件加载失败——每个组件的结果都会单独报告。
:::

### 在会话中管理插件

`/plugin` 在会话内管理 marketplace、安装与各作用域的启用状态。输出为纯文本（无交互菜单）；远程来源的安装与 marketplace 添加会附一行静态信任警告，代替交互式确认提示（本地目录来源不打印）。所有修改都写入 dsh home 下。

| 命令 | 作用 |
| --- | --- |
| `/plugin` | 裸命令：已挂载插件视图。未知子命令会路由到帮助块。 |
| `/plugin list [--enabled\|--disabled]` | 列出已安装插件，可按状态过滤。 |
| `/plugin install\|uninstall\|enable\|disable\|update <plugin[@mkt]> [--scope user\|project\|local]` | 管理已安装插件；`--scope` 决定启用状态写入的作用域。 |
| `/plugin marketplace list` | 列出已知 marketplace。 |
| `/plugin marketplace add <source> [--scope user\|project\|local]` | 添加 marketplace。 |
| `/plugin marketplace remove <name>` | 移除 marketplace。 |
| `/plugin marketplace update [name]` | 更新一个或全部 marketplace。 |
| `/reload-plugins` | 重新读取 `enabledPlugins` 级联并重新扫描；项目级与本地 `enabledPlugins` 以启动时工作目录为准 |

### Cursor 插件方言

同一个加载器也接受 Cursor 味的插件——一条宽容的解析管线，而不是第二个加载器。清单按以下顺序探测：`.claude-plugin/plugin.json` → `.cursor-plugin/plugin.json` → 顶层 `plugin.json`，第一个命中生效。两种方言清单同时存在时使用 CC 的那份，报告会带上警告 `cursor manifest ignored: cc manifest takes precedence`。胜出的方言（`cc` 或 `cursor`）记录在清单和加载报告上。

**Rules。** `rules/*.mdc` 文件——清单声明的 `rules` 路径或默认的 `rules/` 目录——渲染成每个插件一段的 `cc:plugin-rules` 系统提示：`alwaysApply` 条目原样出现在 "Rules from plugin `<name>`" 之下，带 glob 的条目渲染为 "When editing files matching `<globs>`: `<body>`"，无作用域条目作为一般性指引出现并附带一条警告。每个插件有 4000 字符预算，超限会明确截断。运行期按轮次激活 glob（Claude Code 的逐次编辑匹配）没有实现——带作用域的规则以条件指令的形式交付。

**Turn rules。** 带 `trigger`（JS 正则源）的规则在正则命中已完成的工具调用/结果或用户提示词之前不占任何上下文。首次命中时，规则正文会在那个位置作为建议性提醒注入：

```yaml
---
description: Prefer Arc<str> over Box::leak in production paths
trigger: \bBox::leak\b          # JS regex source; quote it if it contains YAML-significant characters
triggerOn: [tool-results, user-prompts]   # default: both
repeat: once                    # once | after-gap (default: once)
repeatGap: 10                   # turn stops before re-arm; default 10
---
```

`repeat: after-gap` 会在 `repeatGap` 次轮次结束后重新武装规则。不带 `trigger` 的规则行为与上文完全相同。只有顶层会话会触发 turn rules，而且它们从不阻止工具调用。该引擎由用户层 settings 文件中的 `cc-turn-rules` 命名空间调优（见[设置](/zh/reference/settings)）。除基于文件和触发器的规则外，v0.8.3 还内置了一条 repeat-reminder 规则——当顶层 agent 连续多次以完全相同的参数重复同一个工具调用时，它会发出一条提醒（仅提示，不阻断）。该规则默认关闭，通过 `cc-turn-rules.repeat-reminder` 键调优（见“设置”）。

**Hooks。** camelCase 的 Cursor 事件映射到 CC 事件：

| Cursor 事件 | CC 事件 |
|---|---|
| `sessionStart` | `SessionStart` |
| `sessionEnd` | `SessionEnd` |
| `preToolUse` | `PreToolUse` |
| `postToolUse` | `PostToolUse` |
| `postToolUseFailure` | `PostToolUseFailure` |
| `subagentStart` | `SubagentStart` |
| `subagentStop` | `SubagentStop` |
| `beforeSubmitPrompt` | `UserPromptSubmit` |
| `preCompact` | `PreCompact` |
| `stop` | `Stop` |

未映射的事件（`beforeShellExecution`、`afterShellExecution`、`beforeMCPExecution`、`beforeReadFile`、`afterFileEdit`、`afterAgentResponse`、`afterAgentThought`，以及 Tab 和 app 类 hook）会跳过并警告；`loop_limit` 也会警告。hook 命令串里的 `${CURSOR_PLUGIN_ROOT}` 展开为插件根目录。

**Commands。** 除 `.md` 外，`.txt` 命令文件在 cursor 味插件上也会以纯文本挂载。

**MCP。** 插件根目录下的 `mcp.json` 默认就会被发现，无需清单声明；`mcpServers` 也接受 Cursor 的数组形式。某个未解析的 `${VAR}` 只让那一个服务器失败，并给出点名警告。`dir/**` 形式的 glob 路径递归展开；其他 glob 形式会跳过并警告。

**仅警告。** `minClientVersions`（不执行客户端版本门槛）和 `variables`（不做提示式输入；通过环境变量设置）只产生警告，其余忽略。

管理侧通过 `add`/`update`/`install`/`enable` 以同样的方式消费 `.cursor-plugin` marketplace 与清单；状态文件字节不变。

## 官方插件

七个官方插件通过 `dsh-cc` marketplace 发布：子代理通道、文档写作工具包、上下文分流门禁、两条外部模型桥接、数学研究，以及 dsh-cc 工作模式。

### dsh-cc-agents —— critic、executor 与 marathon 子代理

包含三个子代理和五个技能——一个在子代理之间做路由，一个用于数据分析工作，一个用于带证据核验的写作，一个用于有界形式化设计，一个用于无人值守的批量评审：

- **`dsh-cc-agents:critic`** —— 重推理工作：复杂分析、架构决策、对抗性方案评审、根因分析。运行在 `opus` 模型别名上，默认后台运行。
- **`dsh-cc-agents:executor`** —— 执行已获批、完全明确的计划中的机械性工作：格式化、简单重构、样板代码、改名、测试、文档、检查。运行在 `sonnet` 模型别名上，默认前台运行。
- **`dsh-cc-agents:marathon`** —— 长周期、模糊或全仓库级的复杂任务：架构重设计、跨模块重构、没有明显线索的长时间调试，以及在主线方案失败后的重新进攻。运行在 `fable` 模型别名上（未配置时继承主线程路由）；会执行修改操作的人设，与 executor 一样默认前台运行。

- **`dsh-cc-agents-orchestration` 技能**——在子代理之间做选择的路由表、后台不对称性，以及它们的报告契约。
- **`data-analysis` 技能**——数据分析编排（数据分析/口径/对账）：带有口径存疑、对账、外部报告问题的数据分析任务经 critic/executor 处理，评审/核验/执行元规则内联进派发提示词。
- **`vwa-writing` 技能**——带证据核验的文档写作与评审：来源快照、论断标记、论证图和语义评审通道，适用于需要可追溯论断的研究文章、历史或文学分析、技术报告。见 [VWA 写作与评审](/zh/guide/vwa-writing)。
- **`formal-design` 技能**——在既有设计评审之前，做有界 TLA+ 模型检查，并在 Lean 中证明高影响的确定性规则。TLA+ 适合涉及共享状态顺序、重试、崩溃恢复或异步所有权的协议或状态机改动；事件顺序、重试与恢复走这条路径。TLC 检查要求 PATH 上有 Java >=17，钉定版本的 TLC JAR 随插件发布，无需单独下载或配置 JAR。Lean 检查需要单独、一次性用 `lean-provision.mjs` 提供的钉定 Lean 工具链——启动和检查时都不会下载任何东西。Lean 覆盖高影响的确定性行为：带明确不变量的权限/策略/资格或配置组合；带明确守恒、边界或顺序要求的预算/配额/分配或排序算术；有明确一般正确性要求的确定性变换；或显式的 Lean 请求。安装插件并不会启用它——需要由人把项目规则片段采纳进生效的项目规则（显式请求和已加载的编排技能也可以选中它）。插件更新后请重启 dsh，以使用更新后的技能和运行器。
- **`vwa-batch` 技能**——无人值守的多页 VWA 评审批次：给出一条指令加一份页面清单，整个循环无需逐页交互即可跑完——每页一个项目、评审、一次冻结的评估、一个修复并出报告的提交、推送、PR、CI，最后是 `docs/vwa-reports/batch-<batchId>.md` 上的批次账本。驱动者是 agent：没有 runner，也没有守护进程，批次状态存放在 `.dsh/vwa/batches/<batchId>/` 下。唯一的用户操作是 `/permissions grant .dsh/vwa/batches/<batchId>/grant-descriptor.json`。见 [VWA 写作与评审](/zh/guide/vwa-writing)。

在会话内安装，然后重启会话：

```text
/plugin marketplace add dsh-cc/dsh-cc
/plugin install dsh-cc-agents@dsh-cc
```

更新需要两条命令——仅重新拉取 marketplace 并不会刷新已安装的插件缓存：

```text
/plugin marketplace update dsh-cc
/plugin update dsh-cc-agents@dsh-cc
```

注意：

- 如果你的 workspace 定义了名为 `deep-reasoner` 或 `fast-worker` 的文件型 agent，裸名会解析到你的 workspace 定义；插件副本只能通过精确的限定 id 寻址。两者都会出现在 agent 目录中，插件副本可通过其描述区分。
- 这三个 agent 请求 `opus` / `sonnet` / `fable` 别名但不要求其存在：未配置的别名会退化为继承父级路由——功能不受影响，只是失去快慢通道分离。

critic 对计划或设计的评审以 `VERDICT` 开头——`GO`、`GO-WITH-CHANGES` 或 `NO-GO`；当它被要求阅读的材料缺失或不匹配时为 `BLOCKED`——随后是按严重度排序、锚定到 `file:line` 的问题清单。派发时请给出材料的路径和钉定版本，并附上这份输出契约；只写一句“评审一下”，得到的是附和，不是缺陷。

在开发检出（dev checkout）中不需要那两条 `/plugin update` 命令：`scripts/sync-local-profile.sh` 同步完 `@dsh-cc` 的库之后会自行刷新已安装的插件缓存，因此重新构建加一次同步就够了。刷新会比较插件源码的指纹与缓存目录中的戳记，并在同一版本下就地重建缓存——正是版本未变时 `/plugin update` 跳过的那一步——所以那两条命令只适用于正式发布安装。

### Serena hooks（带门槛）

插件还附带可选的 Serena 代码智能 hooks：PreToolUse 提醒挂在 `read`/`grep`（以及 serena 工具调用）上，在一连串原始读取/grep 之后把模型往符号工具方向推一把——短 deny 加提醒，每个会话内严格限频——SessionEnd 则清理该会话的 hook 状态目录 `<project>/.serena/hook_data/<session-id>/`。

两者都是双重门槛下的静默空操作，除非当前会话的项目已完成 serena 接入（从会话工作目录向上、经过 git 顶层找到 `.serena/project.yml`）**并且** `serena-hooks` 在 `PATH` 上可解析：

```sh
uv tool install git+https://github.com/oraios/serena@v2.1.0
```

所固定的安装版本提供 `serena`、`serena-agent` 和 `serena-hooks`；健康检查和索引使用已安装的 `serena` 二进制，而不是通过 `uvx` 重新解析一个可能不同的版本。

门槛包装器把 `SERENA_HOME` 钉在 `<repo>/.serena`：serena 默认的 `~/.serena/hook_data` 在会话沙箱之外，而 serena 会吞掉写入失败——不钉住的话计数器永远不落盘，hooks 静默失效。`.serena/hook_data/` 已加入 gitignore；状态按会话 id 存放，会话结束时移除。

两条运行注意事项：

- **一种行为只留一个通道。** 如果仓库自己的 `hooks.json` 里也有 serena-remind 条目，两处都会触发，共享计数器会重复计数。提醒只留在一个地方——本插件或仓库，二选一。
- 非 serena 项目每次 Read/Grep 多付一次短暂的门槛化 node 进程。想彻底省掉就禁用本插件；dsh-cc 发版后跑一次 `/plugin update` 以获取 hook 变更。

### dsh-cc-writing —— 文章写作、评审与语言编辑

面向中英文文章的写作、评审和语言编辑的官方插件。它提供三个公开技能——**`article-writing`**（规划论证、起草章节、修改结构）、**`article-review`**（报告结构、逻辑和文风问题，不改正文）和 **`language-editing`**（以局部编辑提升清晰度、简洁度和文体）——外加支撑性的 **`writing-workflow`** 技能，它承载共享的运行协议、schema、profile 和脚本，从不作为独立任务出现。

在会话内安装，然后重启：

```text
/plugin marketplace add dsh-cc/dsh-cc
/plugin install dsh-cc-writing@dsh-cc
```

每次运行会把它的工作简报、计划、评审、编辑建议和保全检查写到磁盘上一个伴生目录下（`runs/<runId>/`；对 `docs/articles/port.md`，默认伴生目录是 `docs/articles/port.writing/`），正文停留在指定路径。普通模式无需任何 VWA 安装，也不依赖 `dsh-cc-agents`；证据模式使用 VWA 运行时（见 [VWA 写作与评审](/zh/guide/vwa-writing)），并把它自己的编辑报告与 VWA 报告分开保存。

更新遵循与其他插件相同的两步流程——只更新 marketplace 并不会更新已安装的插件，`/plugin update dsh-cc-writing@dsh-cc` 之后要重启 dsh。

关键限制：

- 不做翻译；不编辑 DOCX 或 PDF 文件。
- 每个正文只支持一个协作写作者——使用默认伴生目录，脚本会拒绝并发运行。
- 编辑结果永远不会设置 VWA 等级；只有 VWA 运行时及其用户命令决定评审状态。

### dsh-cc-shunt —— 让大文件内容不进入主上下文

内置两条硬性 PreToolUse 门禁（Read 与 Bash），拦截对大文件的整文件读取，并引导转向 `bulk-reader` / `code-writer` 技能，由它们把活委派给插件的廉价通道 worker——`shunt-reader`（跨大文件回答问题，返回结构化摘要）与 `shunt-writer`（写入测试/配置/桩文件，只返回一行确认）。主上下文只收到摘要或一行确认。

在 `settings.json` 中启用：

```json
{
  "enabledPlugins": { "dsh-cc-shunt@dsh-cc": true }
}
```

通过 settings.json 顶层的 `"env"` 对象配置：

| 变量 | 默认值 | 含义 |
| --- | --- | --- |
| `SHUNT_MIN_LINES` | `350` | 行数阈值；超过它的整文件读取会被拦截 |
| `SHUNT_MAX_BYTES` | `100000` | 字节阈值；无论行数多少都会拦截压缩/单行文件 |
| `SHUNT_DISABLED` | 未设置 | 设为 `1`/`true`/`yes` 可完全关闭两条门禁 |

shunt worker 固定 `model: haiku`。如果你的部署没有配置 haiku 别名，worker 会静默继承父级路由——功能不受影响，但**省不到任何 token**。请配置 haiku 别名以获得实际节省。

子代理调用方会绕过两条门禁：来自存活子代理的 hook payload 带有 `agent_id`（由 hooks bridge 注入，无法通过 `tool_input` 设置），因此 critic、executor、marathon 以及 shunt worker 等可以自由读文件。Read 门禁还会嗅探图片魔数（PNG、JPEG、GIF、WEBP），大图片无论多大都放行；名为 `*.png` 的大文本文件仍会被拦截。

### cc-codex-bridge 与 cc-grok-bridge —— 免审批通道

每个 bridge 让会话无需权限询问即可运行恰好一种规范化、锁死的调用 `node <launcher> [--last] <prompt>`：一个 PreToolUse hook 自动放行这一种命令形式，其他任何形式都回落到正常的审批流程。dsh 外层沙箱仍是唯一的写边界（工作区加临时目录）。

| 插件 | 通道 | 命令 |
| --- | --- | --- |
| `cc-codex-bridge` | Codex rescue。Codex 在关闭内部沙箱的情况下运行，因为嵌套沙箱无法叠加。 | `/cc-codex-bridge:rescue` |
| `cc-grok-bridge` | Grok review。运行期间绕过 Grok 自身的工具审批。 | `/cc-grok-bridge:review` |

```text
/plugin install cc-codex-bridge@dsh-cc
/plugin install cc-grok-bridge@dsh-cc
```

- 一个 SessionStart hook 会注入 `cc-codex-bridge:` 或 `cc-grok-bridge:` 块，说明通道是 **ARMED**（附带确切的规范调用）还是 **NOT armed**（附带原因）。块缺失或显示 NOT armed 时，通道回落到需要审批的路径。
- Grok 侧的内联提示词必须是单行，且不得以 `-` 开头；多行或以连字符开头的提示词走 `--prompt-file <path>`（Codex 通道的 `--prompt-file` 规则仅针对多行），文件放在工作区或规范 tmpdir 中。只有在你明确要求继续上一次运行时才使用 `--last`。
- 对 Grok，`grok login --device-code` 会写入 `~/.grok/auth.json`，bridge 每次运行时把它植入按工作区划分的影子 `GROK_HOME`；环境中的 `XAI_API_KEY` 也会透传。Grok 通道没有轮次上限；每次成功运行会在 stderr 打印一行 `grok-review: session=… cost_usd=… turns=…`。已针对 grok 1.0.41 验证。
- 非空的 `BASH_ENV` 或 `ENV` 会解除通道武装。在 dsh-cc 自身仓库的开发会话中会拒绝武装（`anchor-under-writable-root`）。

**安全模型。** 安装 bridge 意味着对这一种命令形式放弃人工检查点。无人值守的 CLI 可以运行外层沙箱允许的任何子进程，包括 git push、ssh、云 CLI 和不受限的网络；只有文件系统写边界成立。恶意的提示词或仓库内容可以读取影子凭据。卸载或禁用插件就是关闭开关。

### dsh-cc-math —— 用 Lean 4 做数学研究

官方数学研究插件。它提供一个技能 **`math-research`**（`/plugin install dsh-cc-math@dsh-cc`）：把自然语言命题转成 Lean 4 陈述并记录分级的形式化保真结论，在固定预算下借助 Mathlib 前提检索搜索证明，并运行只有通过独立评估器才接受结果的发现循环。只有 Lean 内核是证明的权威；保真判定是分级给出的，不默认成立。

建议使用 Node 24：前提检索和经验库使用 `node:sqlite` 的 FTS5，缺失时脚本以版本诊断失败退出，而不是静默降级。插件会在工作区的 `.math/env/` 下一次性准备固定版本的 Lean 4 与 Mathlib——这是唯一的联网步骤，也不会写入主目录。Python `>=3.10` 加 `sympy` 可选，用于计算检查：缺少时 `computation_verified` 为 `not-applicable`，不会是 `pass`。

### dsh-cc-mode —— dsh-cc 工作模式

增加 dsh-cc 工作模式，输入 `/dsh-cc-mode` 即可激活（`/plugin install dsh-cc-mode@dsh-cc`）：计划优先门禁、对不可逆或高成本选择的三席评审、证据纪律，以及覆盖 8 个 playbook 的路由化工作——`investigation`、`bug-fix`、`feature`、`refactoring`、`design-doc`、`ship-pr`、`long-run` 和 `pause-safely`。它还提供面向普通子代理的 worker 契约。

不可逆操作是被逐一列举的，且只有顶层处于该模式中的 agent 可以执行，执行时必须由操作者确认具体操作。该模式没有持久化标志：模式状态是对话上下文、todo 列表，以及长时间运行时的一个 goal 目标，因此再次输入 `/dsh-cc-mode` 即可重建。

## 编写一个插件

一个最小的 Claude Code 插件是一个包含清单和你实际使用的组件目录的目录。按加载器的解析规则，两种清单位置都可以，除 `name` 以外一切都是可选的：

```text
my-plugin/
  .claude-plugin/
    plugin.json        # name (kebab-case, required), version, description, author
  commands/            # optional; one slash command per .md file
    review.md
  agents/              # optional; agent definition files
  skills/              # optional; SKILL.md directories
  hooks/
    hooks.json         # optional; per-event hook map
  .mcp.json            # optional; inline mcpServers alternative
```

给作者的提示：

- `name` 是清单中唯一必填的字段，且必须是 kebab-case。
- 清单未声明 `commands` 时，加载器扫描 `commands/*.md`；`commands/` 的嵌套子目录会被跳过。
- 技能遵循 [Skills](/zh/guide/skills) 中描述的 `SKILL.md` 约定。
- 接缝不可用的组件会被报告为 `skipped` 而不是破坏加载，所以你可以渐进式地发布插件。

## 下一步

- [Skills](/zh/guide/skills) —— `SKILL.md` 技能如何工作，包括从插件挂载的技能。
- [Subagents](/zh/guide/subagents) —— agent 定义与派发，包括插件提供的 agent。
- [Extension formats](/zh/reference/extension-formats) —— dsh-cc 读取的磁盘格式。
- [Settings](/zh/reference/settings) —— settings 级联，包括 `enabledPlugins`。
