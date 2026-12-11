# OpenAlice

OpenAlice is a local trading workspace for native coding-agent CLIs. Alice
launches Workspaces and injects trading context; the separate UTA process owns
broker credentials, connections, state, and every trading write. Persisted state
is file-backed rather than database-backed.

Current code, tests, rendered behavior, and GitHub state override stale prose.

## Product and Architecture Boundaries

- AliceProject is the runtime and state-isolation boundary. Each owns a complete
  `OPENALICE_HOME` and Guardian tree; Workspaces and Sessions live within it.
  The Supervisor registry lives outside project homes. Selecting a project
  must not implicitly move, copy, merge, or delete state.
- Native CLIs own the model loop; Alice owns launch and context injection.
  Do not add an in-process model loop or a parallel workflow engine.
- UTA is optional: non-trading startup, onboarding, and Chat must work without it.
- Workspaces are durable and reusable; new agent-facing capabilities belong in
  templates, skills, or satellite repositories.
- Released persisted-state changes require the appropriate migration mechanism,
  not one-off startup cleanup.
- Never put secrets in tracked files, logs, fixtures, PR bodies, or agent instructions.

## Delivery Authority

- Work from current `dev` on a focused feature branch; routine PRs target `dev`.
- After local verification, open and merge routine PRs (`gh pr merge --merge --delete-branch`)
  unless a review pause or feature-branch iteration hold applies. Pending CI
  alone does not block; known product or contract failures must be resolved first.
- A review pause blocks merging. A feature-branch iteration hold keeps work on
  one branch without opening or merging its PR until the maintainer accepts it.
- `master` is the release source; merging there does not publish. Never
  force-push or delete `dev` or `master`, or commit directly to `master`.
  Direct `dev` commits require an explicit integration request.

## Verification

Verify changes proportionally with the affected tests, owning typechecks, and
real surface before merging, and report actual results:

- Tests: `pnpm test:changed` (or `pnpm test` / `pnpm test:integration` for broader changes)
- Typechecks: root `npx tsc --noEmit`, UI `cd ui && npx tsc -b`, or package-local `build`/`typecheck`
- Website (`apps/landing/`): `pnpm --filter @traderalice/landing test && pnpm landing:build`

## Repository Records

- Concrete deferred defects go to GitHub Issues with symptom, reproduction,
  suspected subsystem, reason for deferral, and evidence. Do not create repo
  TODO files or Linear tasks; handle findings already owned by the current
  change in that change.
- Substantial multi-session work uses one canonical `plans/<topic>.md` entry indexed in `plans/index.md` (see [[PLANS.md]]). Never let plans grow unbounded; delete `plans/<topic>.md` and its `plans/index.md` bullet when the work completes.
- `docs/` holds user guides (`docs/guides/`) and architecture notes
  (`docs/architecture/`), indexed by `docs/SUMMARY.md`. Read `docs/architecture/`
  only when you need specific subsystem context, and **do not create or update
  architecture docs unless the user explicitly asks**.
- `README.md` is public positioning. Ask for product framing before rewriting
  its tagline, pillars, hero, or other marketing copy.

---

# OpenAlice 仓库说明

- **仓库**：`https://github.com/xiedamu/OpenAlice`（上游项目为 `TraderAlice/OpenAlice`）
- **分析版本**：`master` 分支，版本号 0.95.0，最近一次提交在 2026-11-22
- **分析日期**：2026-12-11
- **依据**：仓库内的代码、配置文件和自带文档。项目没有实际安装和运行，文中的运行方式来自文档和脚本定义。

## 一、项目定位

OpenAlice 是一个运行在本机的交易研究工作台。它把三样东西放进同一个环境：

1. 你已经在用的 AI 编程助手命令行工具，例如 Claude Code、Codex、OpenCode、Pi。
2. 行情、基本面、新闻、量化计算等市场数据和工具。
3. 交易账户。

典型用法是研究一家公司、验证一个想法、持续跟踪一个投资逻辑，最后为下单做准备。不连接交易账户也可以使用全部研究功能。

整个项目遵循三条设计原则：

- **AI 助手负责思考，OpenAlice 负责提供环境。** 对话和推理由原生编程助手工具完成，OpenAlice 不内置自己的模型推理循环。它负责启动这些工具、注入交易相关的上下文、提供数据工具。
- **所有状态都是文件。** 项目没有数据库。配置、会话、任务、交易记录都以 JSON、JSONL、Markdown 和 Git 仓库的形式保存在磁盘上，可以直接查看、编辑和备份。
- **交易默认需要人工批准。** AI 只能提出交易意图，默认要由人批准后才会发往券商。

## 二、功能模块

### 2.1 工作区

工作区是一个带 Git 历史的目录，AI 在里面读写文件、提交改动、留下研究产物。共有三种模板：

| 模板 | 用途 | 说明 |
|---|---|---|
| Chat | 通用研究 | 自由对话，查行情、写研究笔记、跟踪标的。 |
| AutoQuant | 量化研究 | 内置 Python 工具包 `autoquant`，用于获取数据、研究因子、回测。它强制划分训练集、验证集和留出集，防止过拟合。 |
| Auto Prediction | 预测市场研究 | 基于上游项目 Auto Prediction 的代码快照，研究预测市场的证据和假设。 |

一个工作区可以包含多个会话。每个会话有固定的身份，在终端界面和网页界面之间切换时，仍然是同一个对话。

### 2.2 任务与调度

- **Issue（任务）**：把后续工作写成任务卡片，记录负责人、说明和可选的执行时间。
- **定时执行**：给任务加上时间字段后，系统会按计划在后台自动运行，例如每天早晨的盘前扫描、每周的宏观复盘。
- **Inbox（收件箱）**：汇总各个工作区产出的报告、提问和更新，可以回复，也可以打开对应的研究文件。
- **Tracked（跟踪）**：把资产、话题、笔记和任务关联起来，查看支持某个观点的证据。
- **Workspace Manager（工作区管理器）**：查看每个工作区的负责人、计划任务和整体状态。
- **Office**：实验性功能，文档中对它的描述是让 AI 按班次处理工作。

### 2.3 市场数据与研究

数据可以来自 Yahoo Finance 等公开数据源、自建的 TraderHub 数据中心，或者通过交易账户获取的券商数据。实际能用哪些，取决于配置了哪些数据提供方。

| 类别 | 内容 |
|---|---|
| 行情与 K 线 | 股票、加密货币、外汇、商品、ETF、指数。单次最多返回 5000 根 K 线 |
| 基本面 | 公司概况、财报、估值比率、分析师预期、内部人交易、空头持仓 |
| 宏观 | 美联储、FRED、BLS、EIA 等机构的数据序列，以及财经日历 |
| 板块轮动 | 查看各板块的涨跌和资金在板块之间的流动 |
| 新闻归档 | 订阅 RSS 源并归档，供 AI 检索 |
| 回溯分析 | 把某只标的退回到过去的某个时点，只依据当时能获得的信息重新评估 |
| 技术指标与模拟 | 计算技术指标，模拟价格路径 |

### 2.4 交易（UTA）

UTA 是 Unified Trading Account 的缩写，即统一交易账户。它是交易部分的核心：AI 和界面只与 UTA 交互，由 UTA 对接各家券商。这样可以隔离不同券商在接口、订单类型和标识方式上的差异。

仓库中包含以下券商和交易所的适配实现：

| 实现 | 对接对象 |
|---|---|
| Alpaca | 美股券商，支持模拟盘 |
| IBKR | 盈透证券，覆盖股票、期权、期货、外汇等品种 |
| Longbridge | 长桥证券 |
| CCXT | 通过 CCXT 库对接加密货币交易所。仓库中有 Bitget、Bybit、Hyperliquid 三个适配 |
| LeverUp | 一个链上衍生品协议 |
| Mock | 内存中的模拟交易所，不连接真实交易所，用于测试 |

下单流程模仿 Git，称为 Trading as Git：

```
stage   暂存操作：下单、平仓、改单、撤单
commit  把一批操作连同理由打包，生成 8 位哈希
push    请求执行。默认等待人工批准
sync    从交易所获取真实的成交结果
```

交易权限分为三档：

- **Lite**：不连接交易服务，只能做研究。首次启动且没有配置交易账户时，默认使用这一档。
- **Readonly**：可以查看账户和行情，不能下单。
- **Pro**：完整的交易功能。默认每一笔推送仍然需要人工批准。

连接真实交易所的引擎不随核心一起安装，而是按需安装成独立的券商插件包（Broker Pack）。

官方文档明确说明交易功能处于测试阶段，建议先用模拟账户。

### 2.5 外部通知与远程访问

- **连接器服务**：把收件箱里的内容推送到 Telegram、Discord、Slack 或飞书，也能接收你从这些聊天工具发来的指令。每个平台只对接一个账号或私聊，不支持群发。
- **远程访问**：可以在远程服务器上运行，然后从本机通过浏览器或命令行操作。
- **MCP 服务**：把 OpenAlice 的工具以 MCP 协议开放，供其他支持 MCP 的 AI 工具调用。

## 三、目录结构

仓库由 pnpm 管理，是一个包含 17 个子包的单体仓库。共 4065 个文件，约 135 MB，其中 `.git` 目录占 74 MB。

```
OpenAlice/
├── src/                      Alice 主进程
│   ├── main.ts               启动入口：创建工具中心、注册工具、启动插件
│   ├── core/                 配置、凭据加密、路径、工具中心、收件箱、实体库
│   ├── domain/               市场数据（行情、K 线、参考数据）、新闻、分析
│   ├── tool/                 提供给 AI 使用的工具定义
│   ├── workspaces/           会话、任务、定时任务、模板，以及启动 AI 助手
│   │   ├── adapters/         各种 AI 助手命令行的启动和界面适配
│   │   ├── cli/              提供给 AI 的三个命令行工具：alice、alice-uta、traderhub
│   │   └── templates/        工作区模板的定义
│   ├── services/             登录认证、UTA 客户端、UTA 监控、连接器客户端
│   ├── server/               MCP 服务和本地工具网关
│   ├── webui/                HTTP 接口，使用 Hono 框架
│   ├── ai-providers/         AI 提供方的凭据目录和模型信息
│   └── migrations/           数据格式升级用的迁移脚本
├── services/                 独立运行的两个子服务
│   ├── uta/                  交易服务：券商适配、账户状态、审批流程、账户快照
│   └── connector/            连接器服务
├── packages/                 可以单独复用的库
│   ├── cli/                  openalice 命令行：安装、启动、查看状态、日志、远程连接
│   ├── guardian-runtime/     进程归属、写锁、心跳和故障恢复
│   ├── uta-protocol/         Alice 与交易服务之间的通信协议
│   ├── connector-protocol/   Alice 与连接器服务之间的通信协议
│   ├── ibkr/                 盈透 TWS API 的 TypeScript 移植，也作为交易类型的来源
│   ├── uta-broker-*/         各券商交易引擎的独立打包，共 5 个
│   ├── opentypebb/           行情数据提供方的兼容层
│   └── update-lifecycle/     版本识别和更新策略
├── ui/                       网页前端，使用 React 19 和 Vite
├── apps/
│   ├── desktop/              Electron 桌面客户端
│   └── landing/              官网、用户文档和博客，使用 Next.js
├── templates/                三种工作区模板：chat、auto-quant-v2、auto-prediction
├── default/                  内置技能和默认配置
├── docs/                     用户指南和架构文档
├── tests/                    集成测试和端到端测试
├── scripts/                  构建、打包、开发环境启动脚本
└── plans/                    进行中的大型改动的计划
```

### 3.1 各目录的规模

| 目录 | 文件数 | 体积 | 说明 |
|---|---|---|---|
| `packages/` | 1358 | 9.5 MB | 其中 `ibkr` 735 个文件，`opentypebb` 361 个 |
| `ui/` | 1161 | 17 MB | 前端界面 |
| `src/` | 626 | 6.0 MB | 后端核心，其中 `workspaces/` 238 个文件 |
| `tests/` | 178 | 2.7 MB | 测试 |
| `services/` | 165 | 2.0 MB | 交易服务和连接器服务 |
| `apps/` | 162 | 5.2 MB | 桌面客户端和官网 |
| `templates/` | 138 | 1.5 MB | 工作区模板 |
| `scripts/` | 91 | 852 KB | 构建和运维脚本 |
| `docs/` | 77 | 1.7 MB | 文档 |
| `default/` | 61 | 13 MB | 内置技能和贴纸图片，体积主要是图片 |

按语言统计，TypeScript 文件有 2294 个 `.ts` 和 541 个 `.tsx`，Python 文件 298 个，Protobuf 定义 203 个，Markdown 文档 178 个。

### 3.2 内置技能

`default/skills/` 下有 15 个技能。技能是写给 AI 看的使用说明，告诉 AI 在什么情况下、用什么命令完成任务。

| 技能 | 用途 |
|---|---|
| `alice` | 通用入口：查找标的、分析 K 线、会话协作、收件箱、任务 |
| `alice-uta` | 查询账户、持仓、行情、订单记录，以及走审批流程下单 |
| `alice-analysis` | 技术指标公式和快照 |
| `market-data` | 获取价格历史和 K 线，在对话中展示图表 |
| `traderhub` | 低频市场数据：宏观、异动榜、日历、基本面 |
| `build-thesis` | 针对一只股票建立可被证伪的投资逻辑 |
| `sector-rotation` | 查看整个市场的板块轮动 |
| `scan-value-chain` | 按产业链拆解一个投资主题，找出值得研究的公司 |
| `retrospective` | 回溯分析：回到过去的某个时点重新评估 |
| `delegate-autoquant` | 把量化研究任务交给 AutoQuant 工作区 |
| `self-scheduling` | 创建和编辑任务，设置定时执行 |
| `orchestration` | 把工作分派给其他会话并协调 |
| `workspace-manager` | 检查和协调所有工作区 |
| `file-delivery` | 在聊天回复中发送文件附件 |
| `opencli-reader` | 通过可选的社区工具 opencli 读取网页 |

## 四、运行方式

### 4.1 运行时由一个监管进程和三个服务组成

一个名为 Guardian 的监管进程负责启动和看护以下三个服务：

| 服务 | 作用 | 是否必需 |
|---|---|---|
| Alice | 管理工作区和 AI 助手进程，提供网页界面和接口 | 必需 |
| UTA | 保管券商凭据和交易状态，所有交易写入都经过它 | 可选 |
| Connector | 对接 Telegram 等外部聊天工具 | 可选 |

UTA 和 Connector 不启动时，研究、对话和收件箱照常工作，只是没有交易和消息推送功能。

### 4.2 默认端口

开发模式下执行 `pnpm dev`，各服务按以下端口启动。端口被占用时会自动改用下一个可用端口，以终端实际打印的地址为准。

| 服务 | 端口 | 说明 |
|---|---|---|
| UTA 交易服务 | 47333 | 只允许本机访问 |
| Alice 后端 | 47331 | 接口、工作区运行时、登录验证 |
| MCP 服务 | 47332 | 供外部 MCP 客户端和内部命令行工具调用 |
| 网页前端 | 5173 | 开发服务器，浏览器打开 `http://localhost:5173` |

### 4.3 数据保存在哪里

所有用户数据默认保存在 `~/.openalice` 目录下，不在代码仓库里。可以通过环境变量 `OPENALICE_HOME` 改到别的位置。

```
~/.openalice/
├── data/                     可移植的用户数据
│   ├── config/               配置文件
│   ├── inbox/                收件箱记录
│   ├── trading/              各账户的交易历史和快照
│   └── news-collector/       新闻归档
├── workspaces/               工作区，每个是一个 Git 仓库
├── provider-keys.json        AI 服务的密钥
└── sealing.key               加密券商凭据用的密钥，和本机绑定
```

备份时需要注意：`sealing.key` 能解密券商凭据，工作区状态里包含完整的对话内容，整个目录应当按敏感数据处理。

## 五、开发命令

### 5.1 环境要求

- Node.js 22.19.0 或更高版本
- pnpm。根目录的 `package.json` 指定版本为 11.7.0，开发文档写的是 10 以上
- Git
- 至少安装一个 AI 助手命令行工具并完成登录：`claude`、`codex`、`cursor-agent`、`agy`、`grok`、`omp`、`opencode`、`pi` 中的任意一个

### 5.2 常用命令

| 命令 | 作用 |
|---|---|
| `pnpm install` | 安装依赖 |
| `pnpm dev` | 启动开发环境 |
| `pnpm build` | 构建后端和前端 |
| `pnpm start` | 运行构建产物 |
| `pnpm cli` | 启动命令行管理界面 |
| `pnpm test` | 运行单元测试 |
| `pnpm test:integration` | 运行集成测试 |
| `pnpm test:e2e` | 运行端到端测试 |
| `pnpm electron:dev` | 以开发模式启动桌面客户端 |
| `pnpm electron:pack` | 打包桌面客户端 |

`openalice` 命令行工具提供的主要子命令有：`up`、`run`、`down`、`start`、`open`、`status`、`logs`、`doctor`、`tui`、`relay`、`exec`。带 `--remote` 或 `--machine` 参数时可以操作远程机器上的运行时。

### 5.3 主要技术栈

| 部分 | 技术 |
|---|---|
| 后端 | Node.js、TypeScript、Hono（HTTP 服务）、node-pty（终端）、WS（WebSocket） |
| 前端 | React 19、Vite、TypeScript、Tailwind CSS、Zustand、lightweight-charts、Recharts、xterm |
| 桌面客户端 | Electron 39、electron-builder、electron-updater |
| 官网 | Next.js、MDX |
| 交易 | CCXT、@alpacahq/alpaca-trade-api、longbridge、viem、自研的 IBKR 协议实现 |
| 数据 | Decimal.js（金融数值计算）、Zod（数据校验）、yfinance |
| 工程工具 | pnpm workspace、Turborepo、Vitest、tsup、tsd |

## 六、其他信息

- **许可证**：AGPL-3.0。修改后对外提供网络服务时，需要开放修改后的源代码。
- **开发历史**：首次提交在 2026-02-19，共 4771 次提交、12 位贡献者。提交最多的两位是 Ame（3151 次）和 angelkawai（1441 次）。
- **开发流程**：日常开发在 `dev` 分支进行，功能分支合并回 `dev`，`master` 是发布分支。仓库根目录的 `AGENTS.md` 是写给 AI 助手看的项目规范，说明了各模块的职责边界。
- **文档入口**：`docs/SUMMARY.md` 是全部文档的索引，`docs/guides/` 是用户指南，`docs/architecture/` 是架构说明。想深入了解某个模块，可以从这里入手。
- **代码阅读顺序建议**：先读 `README.md` 和 `AGENTS.md` 了解定位，再读 `docs/architecture/project-structure.md` 了解各目录的职责，然后从 `src/main.ts` 看后端如何组装，最后按需要进入 `src/workspaces/`、`services/uta/` 或 `ui/`。
