<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/labs-dark-horizontal.svg">
  <img alt="潮汐之上 TidaltoLabs" src="./assets/labs-light-horizontal.svg" width="340">
</picture>

**在 AI 能力之上构建可控、可依赖的应用与集成**

[![Labs 站点](https://img.shields.io/badge/%E7%AB%99%E7%82%B9-Labs-4E7EE0?labelColor=18357A&style=flat-square)](https://resume.icdat.top/labs/)
[![npm 组织包](https://img.shields.io/badge/npm-%40tidaltolabs-CB3837?labelColor=18357A&style=flat-square)](https://www.npmjs.com/org/tidaltolabs)
[![PyPI 生态包](https://img.shields.io/badge/PyPI-tidaltolabs-3775A9?labelColor=18357A&style=flat-square)](https://pypi.org/search/?q=tidaltolabs)
[![联系邮箱](https://img.shields.io/badge/%E8%81%94%E7%B3%BB-contact%40tidalto.com-FF6B4A?labelColor=18357A&style=flat-square)](mailto:contact@tidalto.com)

</div>

---

TidaltoLabs 是潮汐之上旗下工作室品牌，围绕 **Agent 生态**、**Markdown 文档引擎生态** 与 **工程治理工具** 三个方向持续沉淀可复用的开源基础设施（共 28 个公开项目仓库、34 个 `@tidaltolabs/*` npm 包、10 个 `tidaltolabs-*` PyPI 包与多架构容器镜像）。

```mermaid
flowchart TB
    Org["TidaltoLabs 开源生态"]

    subgraph Agent["Agent 生态"]
        AgentKit["agent-kit 协同总仓"]
        AgentL0["L0 契约与底座：agent-protocol · agent-llm · safe-sql"]
        AgentL1["L1 内核与无头前端：agent-core · agent-runtime · agent-web-core"]
        AgentL2["L2 能力与样板：agent-plugins · agent-web-demo"]
        Plugins["tidalto-plugins 多宿主 Agent 插件市场"]
        AgentKit --> AgentL0 --> AgentL1 --> AgentL2
    end

    subgraph Doc["Markdown 文档引擎生态"]
        Apps["宿主应用与无头服务：MorphDoc · morphdoc-server"]
        MdKit["markdown-kit 协同总仓（14 子仓）"]
        MdCore["L1/L2 核心与导出：markdown-document · markdown-docx · paging-engine · paging-pdf · markdown-block-styler"]
        MdBase["L0 渲染与基础：markdown-stream · markdown-themes · markdown-font-pack · markdown-echarts · markdown-mermaid · table-export"]
        MdPy["L0 Python 配套：markdown-echarts-py · markdown-mermaid-py · morphdoc-py"]
        Apps -. 消费公开包 .-> MdKit
        MdKit --> MdCore
        MdKit --> MdBase
        MdKit --> MdPy
    end

    subgraph Gov["工程治理与通用工具"]
        AccessReg["access-registry RBAC 权限真源治理"]
    end

    Org --> Agent
    Org --> Doc
    Org --> Gov
    MdKit -. 图表、流式渲染与 PDF 导出 .-> AgentL2
```

---

## Agent 生态

Server-Driven 分层控制平面、跨语言 SSE v1 契约、多宿主插件市场与参考工作台。权威文档入口：[生态架构](https://github.com/TidaltoLabs/agent-kit/blob/main/docs/ARCHITECTURE.md) · [版本兼容矩阵](https://github.com/TidaltoLabs/agent-kit/blob/main/docs/COMPATIBILITY.md) · [协议与核心规格](https://github.com/TidaltoLabs/agent-kit/tree/main/docs/specs) · [协同发版手册](https://github.com/TidaltoLabs/agent-kit/blob/main/docs/RELEASING.md)。

### Agent 控制平面与运行时（agent-kit）

| 项目 | 层级 | 分发包（PyPI / npm） | 说明 |
| --- | --- | --- | --- |
| [agent-kit](https://github.com/TidaltoLabs/agent-kit) | 协同总仓 | —（多仓聚合） | Agent 控制平面、多协议模型路由与运行时生态协同总仓（聚合以下 8 个子仓） |
| [agent-protocol](https://github.com/TidaltoLabs/agent-protocol) | L0 | PyPI [`tidaltolabs-agent-protocol`](https://pypi.org/project/tidaltolabs-agent-protocol/)<br>npm [`@tidaltolabs/agent-protocol`](https://www.npmjs.com/package/@tidaltolabs/agent-protocol) | 跨语言同源 SSE v1 事件帧（18 类事件）、Canonical 消息、动态表单 HITL、`TurnSnapshot` 与双审计契约 |
| [agent-llm](https://github.com/TidaltoLabs/agent-llm) | L0 | PyPI [`tidaltolabs-agent-llm`](https://pypi.org/project/tidaltolabs-agent-llm/) | 通用三层模型与决策路由层（统一纳管 Chat / SystemOne Decision / Embedding / Rerank 与热配置槽位） |
| [safe-sql](https://github.com/TidaltoLabs/safe-sql) | L0 | PyPI [`tidaltolabs-safe-sql`](https://pypi.org/project/tidaltolabs-safe-sql/)（extras: `[ast]`） | 零业务状态参数化 SQL 模板校验、强类型字面量渲染与 sqlglot AST 静态沙箱（可独立用于任意项目） |
| [agent-core](https://github.com/TidaltoLabs/agent-core) | L1 | PyPI [`tidaltolabs-agent-core`](https://pypi.org/project/tidaltolabs-agent-core/) | System 0/1/2 控制平面内核、五大决策 Hook、KV 前缀保鲜与 3 层压缩、ReAct 循环、Subagent 分治、输出守卫与 MCP 适配 |
| [agent-runtime](https://github.com/TidaltoLabs/agent-runtime) | L1 | PyPI [`tidaltolabs-agent-runtime`](https://pypi.org/project/tidaltolabs-agent-runtime/)（extras: `[redis]`, `[fastapi]`, `[sqlalchemy]`） | 跨 Worker SSE 断点续流 Broker（Redis / 内存降级）、会话/任务/产物/审计存储、可选 7 表套表与 Alembic 零冲突守卫、Cron 调度 |
| [agent-web-core](https://github.com/TidaltoLabs/agent-web-core) | L1 | npm [`@tidaltolabs/agent-client`](https://www.npmjs.com/package/@tidaltolabs/agent-client)<br>npm [`@tidaltolabs/agent-state`](https://www.npmjs.com/package/@tidaltolabs/agent-state) | 框架无关无头 SSE v1 续流客户端、18 类 `TurnViewModel` 归约机与会话/任务看板控制器（兼容 React / Vue） |
| [agent-plugins](https://github.com/TidaltoLabs/agent-plugins) | L2 | PyPI [`tidaltolabs-agent-plugins`](https://pypi.org/project/tidaltolabs-agent-plugins/)（extras: `[report]`, `[excel]`, `[pdf]`, `[scheduler]`, `[eval]`, `[all]`） | 可插拔官方能力积木：四阶段专项报告、流式双 Sheet 画像导出、MorphDoc 委托、定时任务与评测 |
| [agent-web-demo](https://github.com/TidaltoLabs/agent-web-demo) | Demo | —（参考样板，不发包） | Vue 3 参考工作台样板工程：SSE 断点续流、事件卡片折叠、动态表单 HITL、双审计台账与 `markdown-kit` 集成 |

### 多宿主 Agent 插件市场

| 项目 | 形态 | 支持宿主与插件 | 说明 |
| --- | --- | --- | --- |
| [tidalto-plugins](https://github.com/TidaltoLabs/tidalto-plugins) | 多宿主插件市场 | Claude Code / Codex / Cursor / Copilot / Antigravity / ZCode / Qoder / MiniMax Code / DSH | 官方统一多宿主 Agent 插件市场，包含 [`eng-system`](https://github.com/TidaltoLabs/tidalto-plugins/blob/main/packages/eng-system/README.md)（7 技能工程文档体系）与 [`brand-kit-maker`](https://github.com/TidaltoLabs/tidalto-plugins/blob/main/packages/brand-kit-maker/README.md)（品牌套件制作）；详见 [安装方式](https://github.com/TidaltoLabs/tidalto-plugins#安装方式) |

---

## Markdown 文档引擎

围绕 [墨呈 MorphDoc](https://github.com/TidaltoLabs/MorphDoc)、无头渲染服务 [morphdoc-server](https://github.com/TidaltoLabs/morphdoc-server) 与跨仓协同总仓 [markdown-kit](https://github.com/TidaltoLabs/markdown-kit) 构建的跨端文档排版、流式渲染与高保真导出生态。权威文档入口：[markdown-kit 版本兼容矩阵](https://github.com/TidaltoLabs/markdown-kit/blob/main/docs/COMPATIBILITY.md) · [MorphDoc 工程文档](https://github.com/TidaltoLabs/MorphDoc/blob/main/docs/README.md) · [morphdoc-server 服务架构](https://github.com/TidaltoLabs/morphdoc-server/blob/main/docs/architecture/A1-service-architecture.md)。

### 宿主应用、无头服务与协同总仓

| 项目 | 分发形态 / 镜像 | 说明 |
| --- | --- | --- |
| [MorphDoc](https://github.com/TidaltoLabs/MorphDoc) | Web / Docker + Windows / macOS（[Releases](https://github.com/TidaltoLabs/MorphDoc/releases)） | 墨呈：一稿多式，即写即呈。面向结构化 Markdown 的主题化文档创作与发布工具，支持 PDF 与可编辑 DOCX |
| [morphdoc-server](https://github.com/TidaltoLabs/morphdoc-server) | npm [`@tidaltolabs/morphdoc-server`](https://www.npmjs.com/package/@tidaltolabs/morphdoc-server)（导出 `.` / `./cli`）<br>[GHCR 多架构镜像](https://github.com/TidaltoLabs/morphdoc-server/pkgs/container/morphdoc-server)（标准版 / `-full`） | 无业务状态同源分页 Markdown 渲染、异步 PDF 与高保真 DOCX 导出无头服务（支持 SSE 阶段流、受校验字体包与可插拔端口） |
| [markdown-kit](https://github.com/TidaltoLabs/markdown-kit) | —（协同总仓） | Markdown 与文档引擎生态协同总仓，统一聚合以下 14 个 npm / PyPI 组件子仓并提供同步、跨语言契约校验与版本矩阵脚本 |

### 文档核心、分页与导出引擎（L1 / L2）

| 项目 | 层级 | 分发包（npm） | 说明 |
| --- | --- | --- | --- |
| [markdown-document](https://github.com/TidaltoLabs/markdown-document) | L2 | [`@tidaltolabs/markdown-document`](https://www.npmjs.com/package/@tidaltolabs/markdown-document)（导出 `.` / `./config` / `./semantic` / `./renderer` / `./browser`） | 宿主无关 ExportConfig v4、语义文档结构、安全 HTML 渲染与连续/分页双模式预览运行底座 |
| [markdown-docx](https://github.com/TidaltoLabs/markdown-docx) | L2 | [`@tidaltolabs/markdown-docx`](https://www.npmjs.com/package/@tidaltolabs/markdown-docx)（导出 `.` / `./config` / `./theme` / `./engine` / `./browser`） | 宿主无关高保真 Word（DOCX）引擎：CSS 主题 Token 归一化、OOXML 变换、字体嵌入与 Pandoc 运行时 |
| [paging-engine](https://github.com/TidaltoLabs/paging-engine) | L1 | [`@tidaltolabs/paging-engine`](https://www.npmjs.com/package/@tidaltolabs/paging-engine)（含 `./content-blocks`）<br>[`@tidaltolabs/markdown-paging`](https://www.npmjs.com/package/@tidaltolabs/markdown-paging)<br>[`@tidaltolabs/markdown-paging-mermaid`](https://www.npmjs.com/package/@tidaltolabs/markdown-paging-mermaid)<br>[`@tidaltolabs/markdown-paging-echarts`](https://www.npmjs.com/package/@tidaltolabs/markdown-paging-echarts) | 基于 Paged.js 的通用浏览器分页引擎及 Markdown、Mermaid、ECharts 分页内容块扩展（[工程文档](https://github.com/TidaltoLabs/paging-engine/blob/main/docs/README.md)） |
| [paging-pdf](https://github.com/TidaltoLabs/paging-pdf) | L2 | [`@tidaltolabs/paging-pdf`](https://www.npmjs.com/package/@tidaltolabs/paging-pdf)（导出 `.` / `./playwright` / `./electron`） | 基于分页结果的 Node.js（Playwright）与 Electron PDF 导出驱动 |
| [markdown-block-styler](https://github.com/TidaltoLabs/markdown-block-styler) | L1 | [`@tidaltolabs/markdown-block-styler`](https://www.npmjs.com/package/@tidaltolabs/markdown-block-styler)（含 `./styles.css`） | `markdown-it` 声明式块级渲染注册表与可扩展自定义围栏插件 |

### 流式渲染、主题、字体、图表与表格导出（L0 · TypeScript / CSS）

| 项目 | 分发包（npm） | 说明 |
| --- | --- | --- |
| [markdown-stream](https://github.com/TidaltoLabs/markdown-stream) | [`@tidaltolabs/markdown-stream`](https://www.npmjs.com/package/@tidaltolabs/markdown-stream) | 框架无关的 Markdown 流式增量分块、尾部语法防闪烁修补与富文本/自定义围栏渲染引擎 |
| [markdown-themes](https://github.com/TidaltoLabs/markdown-themes) | [`@tidaltolabs/markdown-themes-engine`](https://www.npmjs.com/package/@tidaltolabs/markdown-themes-engine)（导出 `.` / `./node` / `./markdown-it`）<br>[`@tidaltolabs/markdown-theme-assets`](https://www.npmjs.com/package/@tidaltolabs/markdown-theme-assets)<br>+ 15 套独立主题包（见下方明细） | Markdown 主题引擎、公共资产与 15 套独立主题包（[内置主题清单](https://github.com/TidaltoLabs/markdown-themes/blob/main/docs/THEMES.md)） |
| [markdown-font-pack](https://github.com/TidaltoLabs/markdown-font-pack) | [`@tidaltolabs/markdown-font-pack`](https://www.npmjs.com/package/@tidaltolabs/markdown-font-pack)（含 `./builder` 与 CLI） | 宿主无关受校验字体包协议、安全加载注册表与离线打包工具（WOFF2 + TrueType / SHA-256） |
| [markdown-echarts](https://github.com/TidaltoLabs/markdown-echarts) | [`@tidaltolabs/markdown-echarts`](https://www.npmjs.com/package/@tidaltolabs/markdown-echarts)（含 `./browser` / `./build` / `./styles.css` 与 CLI） | 为 Markdown 增加安全、可验证的 ECharts YAML 围栏，并在浏览器中渲染为 SVG / PNG |
| [markdown-mermaid](https://github.com/TidaltoLabs/markdown-mermaid) | [`@tidaltolabs/markdown-mermaid`](https://www.npmjs.com/package/@tidaltolabs/markdown-mermaid) | 面向 AI 与 Markdown 工作台的 Mermaid 安全沙箱校验、ELK 优先降级 Dagre、串行渲染队列与 SVG / PNG 导出 |
| [table-export](https://github.com/TidaltoLabs/table-export) | [`@tidaltolabs/table-export`](https://www.npmjs.com/package/@tidaltolabs/table-export) | 零运行时依赖的浏览器与 Node 通用 CSV / OOXML XLSX 表格导出库（公式注入防御、多工作表、冻结表头与 CJK 列宽自适配，可独立使用） |

<details>
<summary>展开查看 markdown-themes 全部 17 个独立 npm 包（引擎 + 公共资产 + 15 套主题）</summary>

- **引擎与公共资产（2）**：[`@tidaltolabs/markdown-themes-engine`](https://www.npmjs.com/package/@tidaltolabs/markdown-themes-engine) · [`@tidaltolabs/markdown-theme-assets`](https://www.npmjs.com/package/@tidaltolabs/markdown-theme-assets)
- **政企红头主题（4）**：[`@tidaltolabs/markdown-theme-gov-red-standard`](https://www.npmjs.com/package/@tidaltolabs/markdown-theme-gov-red-standard)（标准文件） · [`@tidaltolabs/markdown-theme-gov-red-letter`](https://www.npmjs.com/package/@tidaltolabs/markdown-theme-gov-red-letter)（标准信函） · [`@tidaltolabs/markdown-theme-enterprise-red-simple`](https://www.npmjs.com/package/@tidaltolabs/markdown-theme-enterprise-red-simple)（企业简版） · [`@tidaltolabs/markdown-theme-red-briefing`](https://www.npmjs.com/package/@tidaltolabs/markdown-theme-red-briefing)（纪要简报）
- **政企正式主题（3）**：[`@tidaltolabs/markdown-theme-formal-feasibility`](https://www.npmjs.com/package/@tidaltolabs/markdown-theme-formal-feasibility)（可研报告） · [`@tidaltolabs/markdown-theme-formal-report`](https://www.npmjs.com/package/@tidaltolabs/markdown-theme-formal-report)（工作报告） · [`@tidaltolabs/markdown-theme-formal-regulation`](https://www.npmjs.com/package/@tidaltolabs/markdown-theme-formal-regulation)（规章制度）
- **标书正式主题（3）**：[`@tidaltolabs/markdown-theme-tender-classic`](https://www.npmjs.com/package/@tidaltolabs/markdown-theme-tender-classic)（经典黑白） · [`@tidaltolabs/markdown-theme-tender-business-blue`](https://www.npmjs.com/package/@tidaltolabs/markdown-theme-tender-business-blue)（商务蓝） · [`@tidaltolabs/markdown-theme-tender-blind`](https://www.npmjs.com/package/@tidaltolabs/markdown-theme-tender-blind)（技术暗标）
- **通用与技术阅读（5）**：[`@tidaltolabs/markdown-theme-github`](https://www.npmjs.com/package/@tidaltolabs/markdown-theme-github)（GitHub） · [`@tidaltolabs/markdown-theme-slate`](https://www.npmjs.com/package/@tidaltolabs/markdown-theme-slate)（Slate） · [`@tidaltolabs/markdown-theme-typora-like`](https://www.npmjs.com/package/@tidaltolabs/markdown-theme-typora-like)（Clean） · [`@tidaltolabs/markdown-theme-pixyll`](https://www.npmjs.com/package/@tidaltolabs/markdown-theme-pixyll)（Pixyll） · [`@tidaltolabs/markdown-theme-whitey`](https://www.npmjs.com/package/@tidaltolabs/markdown-theme-whitey)（Whitey）

</details>

### Python 配套工具与 SDK（L0 · Python）

| 项目 | 分发包（PyPI） | 说明 |
| --- | --- | --- |
| [markdown-echarts-py](https://github.com/TidaltoLabs/markdown-echarts-py) | [`tidaltolabs-markdown-echarts`](https://pypi.org/project/tidaltolabs-markdown-echarts/) | 安全可验证的 ECharts Markdown 围栏解析与 AI 图表工具包（与 `markdown-echarts` 协议同源） |
| [markdown-mermaid-py](https://github.com/TidaltoLabs/markdown-mermaid-py) | [`tidaltolabs-markdown-mermaid`](https://pypi.org/project/tidaltolabs-markdown-mermaid/) | 零外部依赖的 Mermaid 安全校验、语法引号保护与 AI Tool Schema 工具包 |
| [morphdoc-py](https://github.com/TidaltoLabs/morphdoc-py) | [`tidaltolabs-morphdoc`](https://pypi.org/project/tidaltolabs-morphdoc/) | `morphdoc-server` 官方异步 Python SDK（零 Agent 依赖，支持分页 HTML 预览、PDF / DOCX 与异步任务） |

---

## 工程治理与通用工具

| 项目 | 分发包（PyPI） | 说明 |
| --- | --- | --- |
| [access-registry](https://github.com/TidaltoLabs/access-registry) | [`tidaltolabs-access-registry`](https://pypi.org/project/tidaltolabs-access-registry/)（extras: `[pg]`，CLI `access-registry`） | 面向前后端分离系统的 RBAC 权限注册表统一真源治理工具：YAML 校验、Python/Kotlin/Vue 三端静态扫描对账、权限矩阵 Markdown 与幂等 SQL 生成 |

> 此外，[`safe-sql`](https://pypi.org/project/tidaltolabs-safe-sql/)（PyPI）与 [`table-export`](https://www.npmjs.com/package/@tidaltolabs/table-export)（npm）均为零业务状态独立基础库，除服务上述生态外，也可直接在任意工程中按需引入。

---

## 快速安装与组合消费

- **包命名约定**：npm 包统一归属 `@tidaltolabs/*` scope；PyPI 包统一使用 `tidaltolabs-*` 分发名并共享 PEP 420 命名空间 `tidaltolabs.*`（均通过 GitHub Actions OIDC 发布）。
- **消费原则**：下游应用直接通过 `pyproject.toml` / `package.json` 安装公开包，无需挂载多仓源码子模块。

```bash
# 1. Python Agent 服务端积木（按需选择 runtime / plugins extras）
pip install tidaltolabs-agent-protocol tidaltolabs-agent-llm tidaltolabs-agent-core
pip install "tidaltolabs-agent-runtime[redis,fastapi,sqlalchemy]"
pip install "tidaltolabs-agent-plugins[report,excel,pdf]" "tidaltolabs-safe-sql[ast]"

# 2. 前端无头 Agent + 流式渲染 / 图表 / 表格导出
pnpm add @tidaltolabs/agent-protocol @tidaltolabs/agent-client @tidaltolabs/agent-state \
  @tidaltolabs/markdown-stream @tidaltolabs/markdown-echarts @tidaltolabs/markdown-mermaid @tidaltolabs/table-export

# 3. 主题分页文档引擎 + 无头渲染服务 & Python SDK
pnpm add @tidaltolabs/markdown-document @tidaltolabs/markdown-docx \
  @tidaltolabs/paging-engine @tidaltolabs/markdown-paging @tidaltolabs/paging-pdf \
  @tidaltolabs/markdown-themes-engine @tidaltolabs/markdown-theme-formal-feasibility
docker pull ghcr.io/tidaltolabs/morphdoc-server:full
pip install tidaltolabs-morphdoc

# 4. RBAC 权限治理 CLI 与多宿主 Agent 插件市场
pip install tidaltolabs-access-registry
claude plugin marketplace add TidaltoLabs/tidalto-plugins
# 或 Codex: codex plugin marketplace add TidaltoLabs/tidalto-plugins
# 或 Antigravity: agy plugin install https://github.com/TidaltoLabs/tidalto-plugins/tree/main/plugins/eng-system/antigravity
```

---

## 文档导航

- **Agent 生态**：[`agent-kit` 生态架构](https://github.com/TidaltoLabs/agent-kit/blob/main/docs/ARCHITECTURE.md) · [版本兼容矩阵](https://github.com/TidaltoLabs/agent-kit/blob/main/docs/COMPATIBILITY.md) · [权威设计规格（01/02/03）](https://github.com/TidaltoLabs/agent-kit/tree/main/docs/specs) · [协同发版手册](https://github.com/TidaltoLabs/agent-kit/blob/main/docs/RELEASING.md)
- **Markdown 文档生态**：[`markdown-kit` 版本兼容矩阵](https://github.com/TidaltoLabs/markdown-kit/blob/main/docs/COMPATIBILITY.md) · [`MorphDoc` 工程文档](https://github.com/TidaltoLabs/MorphDoc/blob/main/docs/README.md) · [主题开发指南](https://github.com/TidaltoLabs/MorphDoc/blob/main/docs/THEMES.md) · [内置主题清单](https://github.com/TidaltoLabs/markdown-themes/blob/main/docs/THEMES.md) · [`morphdoc-server` 部署与接口](https://github.com/TidaltoLabs/morphdoc-server#readme) · [服务架构规格](https://github.com/TidaltoLabs/morphdoc-server/blob/main/docs/architecture/A1-service-architecture.md)
- **插件与治理工具**：[`tidalto-plugins` 多宿主安装指南](https://github.com/TidaltoLabs/tidalto-plugins#安装方式) · [`access-registry` 使用指南](https://github.com/TidaltoLabs/access-registry#readme)

## 联系

- 站点：[Labs](https://resume.icdat.top/labs/) · [潮汐之上](https://resume.icdat.top/)
- 邮箱：[contact@tidalto.com](mailto:contact@tidalto.com)
- 安全披露：参见组织默认安全政策 [SECURITY.md](https://github.com/TidaltoLabs/.github/blob/main/SECURITY.md)
