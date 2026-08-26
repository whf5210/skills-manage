# skills-manage 项目分析报告

> 仓库：https://github.com/whf5210/skills-manage.git
> 版本：v0.10.0（Apache-2.0，非官方第三方工具）
> 分析时间：2026-08-26

## 1. 项目定位

`skills-manage` 是一个**跨平台 AI 编程 Agent 技能（Skill）管理桌面应用**，基于 Tauri v2 构建。它的核心价值是：把分散在 Claude Code、Cursor、Codex、Trae、WorkBuddy 等 20+ 个 Agent/平台的本地技能目录，统一到 `~/.agents/skills/` 这个「中央技能库」，再通过**符号链接（symlink）/ 复制**一键分发到各平台，实现「一处维护、多处生效」。

它同时支持：技能详情浏览（Markdown 预览 + 原始源码 + AI 解释）、集合（Collections）批量管理、本地项目技能发现（含 Obsidian 仓库扫描）、以及从 GitHub 远程导入技能市场（Marketplace）。

## 2. 技术架构（三层）

```
React 前端 (src/)  ──Tauri IPC (invoke)──▶  Rust 后端 (src-tauri/src/)  ──SQLx──▶  SQLite
```

| 层 | 技术栈 |
|----|--------|
| 桌面框架 | Tauri v2（Rust + WebView2） |
| 前端 | React 18 + TypeScript + Vite 6 + Tailwind CSS 4 |
| UI 组件 | shadcn/ui、Lucide 图标、Base UI |
| 状态管理 | Zustand（每个业务域一个独立 store） |
| 路由 | react-router-dom v7 |
| Markdown | react-markdown + remark-gfm |
| 国际化 | react-i18next（中英双语） |
| 主题 | Catppuccin 3 系（Mocha/Frappe/Latte）+ 14 种 accent |
| 后端 | Rust（serde / sqlx / chrono / uuid / reqwest） |
| 数据库 | SQLite（WAL 模式），位于 `~/.skillsmanage/db.sqlite` |
| 网络 | reqwest（GitHub API 同步、AI 解释生成，Claude/GLM/MiniMax/Kimi/DeepSeek/OpenRouter） |

## 3. 核心业务模型

- **技能（Skill）**：带 YAML frontmatter 的 `SKILL.md` 文件，是最小管理单元。
- **中央目录**：`~/.agents/skills/` 唯一真实来源（canonical source）。
- **平台安装**：通过 symlink 把中央技能挂到各平台目录（如 `~/.claude/skills/`）；非中央技能会经 `ensure_centralized` 自动「中央化」后再分发。
- **集合（Collection）**：技能分组，支持批量安装与 JSON 导入/导出。
- **发现（Discover）**：递归扫描磁盘项目级技能；UI 主从布局（左项目列表 + 右技能详情）。
- **市场（Marketplace）**：三 Tab（推荐 / 官方源目录 / 我的源）浏览并远程安装 GitHub 仓库技能。

## 4. 目录结构

```
skills-manage/
├── src/                      # React 前端
│   ├── components/           # UI 组件（central/collection/discover/marketplace/platform/settings/skill/ui/layout）
│   ├── i18n/                 # 中英文案
│   ├── lib/                  # 前端工具（tauri 封装、frontmatter、path、search…）
│   ├── pages/                # 路由页面（8 个主视图）
│   ├── stores/               # Zustand 状态（每域一个 store，内部调用 invoke）
│   ├── data/                 # 静态数据（officialSources.ts 70+ 源、aiProviders.ts 7 个 AI 预设）
│   ├── test/                 # Vitest + RTL 测试（370+）
│   └── types/                # 共享类型
├── src-tauri/                # Rust 后端
│   ├── src/commands/         # IPC 命令（scanner/agents/linker/skills/collections/discover/settings/marketplace）
│   ├── db.rs                 # SQLite schema + 迁移 + 查询
│   ├── lib.rs / main.rs
│   └── tauri.conf.json       # 打包配置（windows wix / macos / linux appimage+deb+rpm）
├── public/                   # 静态资源
├── docs/                     # 设计文档、调研报告
├── release-notes/            # 各版本发布说明
└── 配置：package.json / vite.config.ts / tsconfig*.json / components.json / .eslintrc.cjs
```

## 5. IPC 命令模块（Rust 后端，40+ 命令）

| 模块 | 职责 |
|------|------|
| `scanner.rs` | 扫描目录并解析 SKILL.md 的 YAML 前缀 |
| `agents.rs` | 平台 CRUD（27 内置 + 自定义，coding/lobster 分类） |
| `linker.rs` | symlink/复制方式安装与卸载（`ensure_centralized` 保证非中央技能可分发） |
| `skills.rs` | 技能查询与 Markdown 内容读取 |
| `collections.rs` | 集合管理、批量安装、导入导出 |
| `discover.rs` | 全磁盘项目扫描与导入（含 `/Applications`） |
| `settings.rs` | 扫描目录与应用设置的 KV 存储 |
| `marketplace.rs` | GitHub 源同步、远程安装、AI 解释生成 |

## 6. 页面路由

| 路由 | 页面 | 布局 |
|------|------|------|
| `/central` | 中央技能库 | 两列技能卡片 |
| `/platform/:agentId` | 平台技能视图 | 两列卡片 |
| `/skill/:skillId` | 技能详情 | 双栏：左 SKILL.md 预览（全高）+ 右 sidebar |
| `/collections` | 技能集合 | 上卡片横排 + 下技能列表 |
| `/discover` | 项目技能库 | 左项目列表 + 右技能详情 |
| `/marketplace` | 技能市场 | 三 Tab |
| `/settings` | 设置 | 卡片分区 |

## 7. 构建与部署方式

| 模式 | 命令 | 依赖 | 产物 |
|------|------|------|------|
| 开发（纯前端调试） | `pnpm dev` | Node + pnpm | Vite 开发服务器（端口 24200） |
| 完整桌面应用 | `pnpm tauri dev` / `pnpm tauri build` | **Rust 工具链 + 系统依赖（WebView2、MSVC）** | 桌面可执行（msi/dmg/appimage…） |
| 前端构建 | `pnpm build`（`tsc && vite build`） | Node + pnpm | `dist/` 静态资源（可被 Tauri 或任意静态服务器托管） |

## 8. 关键限制与注意事项

1. **Rust 后端缺位时功能受限**：所有真正的文件操作（扫描、安装、卸载、数据库）依赖 Rust 命令。前端在浏览器环境（`isTauriRuntime()===false`）会回退到内置 fixture 假数据，**UI 可渲染但技能操作不可用**。
2. **隐私**：本地优先，无遥测；GitHub PAT 与 AI API Key 存于本地 SQLite，且**应用层不加密**。
3. **免责声明**：非 Anthropic/OpenAI/GitHub 等官方产品，未获背书。
4. **本机环境限制（本次部署）**：当前沙箱**无 Rust 工具链**，且 Tauri 桌面构建还需 WebView2/MSVC 系统依赖，因此**无法产出原生桌面二进制**。可行的部署是「前端 Web 构建 + 静态托管（vite preview）」作为可预览的部署形态；若需完整桌面版，需在装有 Rust + 系统依赖的环境中执行 `pnpm tauri build`。

## 9. 跨平台支持（节选）

内置 27 个平台，覆盖 Claude Code、Codex、Cursor、Gemini、Trae、Windsurf、Qoder、Kiro、CodeBuddy、WorkBuddy（`~/.workbuddy/skills-marketplace/skills/`）、以及 Lobster 系列（OpenClaw/QClaw/EasyClaw/AutoClaw 等）。可在 Settings 添加自定义平台。
