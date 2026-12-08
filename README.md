**简体中文** · [English](README.en.md)

# TripCheat · AI 行程规划专家

> 把散落的航班截图、酒店确认单、会议议程和攻略，变成**一页手机上随手能查的行程**：
> **行程时间线 · 清单 · 手册**，双时区、地图深链、二维码票券，一个文件或一个静态站点。

**License** MIT · **Runtime** Node.js ≥ 18 · **在线演示** <https://yuanmenghe.github.io/trip-cheat-sheet-skill/>（单文件版：<https://yuanmenghe.github.io/trip-cheat-sheet-skill/tripcheat-single.html>）· **Agent Skill** `trip-cheat-sheet`

> 徽章暂用文字占位（不使用第三方徽章图片）。截图来自示例数据的真实渲染，更多效果见 demo 站点。

## 这是什么

TripCheat 是一个开源的 [Agent Skill](https://agentskills.io)：装进 Claude Code、Codex、Cursor、OpenCode、DSH、OpenClaw 等支持 Agent Skills 的客户端后，你只要把行程资料交给 Agent（截图 / PDF / 邮件 / 链接 / 聊天记录），它就会：

1. **深度调研**（航班、机场交通、门票预约、支付、紧急电话……），区分「已确认」与「待核实」；
2. 写成一份结构化的 `trip.json`（唯一数据契约）；
3. 用自带的 `build.mjs` 生成一个**双时区、可离线打开、可部署**的随身网页；
4. 用 `verify.mjs` 校验后交付，并给出部署与分享方式。

它不是又一个「攻略生成器」——它生成的是**到了现场能照着执行**的东西：几点出门、为什么这样排、放弃什么、出问题找谁。

## 功能截图

**截图见 demo 站点：<https://yuanmenghe.github.io/trip-cheat-sheet-skill/>**

| 行程时间线（双时区） | 清单 | 手册 |
|---|---|---|
| ![行程时间线：日期切换、当前/下一件事高亮、目的地时间与常驻地时间](docs/screenshots/mobile-itinerary.png) | ![清单：按阶段分组、可勾选、可一键复制](docs/screenshots/mobile-checklist.png) | ![手册：章节搜索、交通/网络/支付/安全](docs/screenshots/mobile-handbook.png) |

> 上图为示例数据的真实构建产物截图（`docs/screenshots/`）；桌面端、深色主题、票券页等更多截图见同目录，完整交互见 demo 站点。

## 特性

- **三视图与书签**：行程时间线 / 清单 / 手册，底部标签一页切换；「当前 / 下一件事」高亮；日期与视图自动同步 URL hash（`#d=YYYY-MM-DD`、`#checklist`、`#handbook`），刷新直达当前位置。
- **双时区**：目的地实时时钟 + 常驻地时钟，每条事件显示起止时段与「目的地时间 → 常驻地时间」换算；航班、中转、跨日（`+1`）与夏令时（DST）边界单独处理。
- **单文件 / 多文件**：默认输出一个自包含 HTML（本地二维码自动内联，真正单个文件直发）；`--multi` 输出可部署静态站点，含离线缓存 `sw.js` 与每人独立的 `ticket-<id>.html`。
- **票券页**：二维码放大展示、按人分享、屏幕提示；示例仓库只放占位二维码。
- **真实路线深链**：按 `meta.mapProvider`（或事件级 `map.provider`）生成 Google `/maps/dir/`（含出行方式）、高德导航/定位、Apple 地图链接，支持 `lat`/`lng` 坐标防搜偏。
- **清单、备注与日历导出**：勾选与事件随手备注只存本机浏览器（localStorage），支持一键清除本机记录；`copy` 字段在清单、手册和事件卡片上一键复制；页脚支持导出标准 `.ics` 日历文件导入手机日程。
- **手册**：支持搜索，HTML 白名单清洗，适合写「怎么走 / 怎么付 / 出问题找谁」。
- **调研有标准与工具路由**：路线必须用地图软件核验（时间区间、末班车、步行距离）；餐厅参考平台评分 + 小红书真实体验（只作个人体验）并确认能否预约；住宿写清通勤、夜间生活便利与报销（发票/标准/押金）条件，以及选址取舍；[`research-tools.md`](skills/trip-cheat-sheet/references/research-tools.md) 定义各平台 MCP/CLI 的分工与配额边界。
- **公差 / 私差 / 混合三条路径**：`meta.tripType` 影响的是**怎么规划**——公差把会议/航班硬约束固定、景点让位、住宿按公司标准；私差重体验与预算；混合分段规划。报销类只在清单里**提醒**（Agent 可代问代记），不做字段与合计。页面头部会显示对应徽章。
- **时间与上下文细节**：同一时区（如新加坡与北京同为 UTC+8）自动只显示一个时间、顶部标「同时区」；远期行程不会自动滚动跳走，保留日期条与出发提示；事件支持可选 `status` 核验状态角标。
- **主题与字号**：paper（暖纸）/ slate（冷灰）/ night（夜间）三种主题，小/标准/大/特大四种字号，默认跟随系统深色模式，首屏绘制前脚本避免闪烁。
- **PWA**：可加到手机主屏（`--multi` 模式带离线 `sw.js`，`--no-pwa` 可关闭）。
- **密码门**：`--gate-password` 前端 SHA-256 校验 + 首屏绘制前遮罩 + 本机记忆，熟人分享级保护（边界见 [deploy.md](skills/trip-cheat-sheet/references/deploy.md)）。
- **零后端**：纯静态产物，可部署 GitHub Pages / Cloudflare Pages / 任意静态托管。
- **数据契约 + 校验器**：`trip-schema.md` 定义字段，`verify.mjs` 检查引用、时区、时间重叠与跨日连续性、转场缓冲、链接、HTML 白名单，并做去 URL 干扰的隐私扫描（手机号/长编号/邮箱）。

## 安装

通用约定：**每个 skill 一个目录，目录里必须有 `SKILL.md`**。把本仓库的 `skills/trip-cheat-sheet/` 整个目录复制到对应客户端的 skills 目录即可（保留 `references/`、`scripts/`、`templates/`、`examples/`，它们是 skill 的一部分）。

```bash
git clone https://github.com/YuanMenghe/trip-cheat-sheet-skill.git
```

| 客户端 | 安装位置（全局 / 项目） | 说明 |
|---|---|---|
| **Antigravity** | `~/.agents/skills/trip-cheat-sheet/` / 仓库内 `.agents/skills/trip-cheat-sheet/` | 自动扫描跨工具 `.agents/skills/` 目录 |
| **Claude Code** | `~/.claude/skills/trip-cheat-sheet/` / `.claude/skills/trip-cheat-sheet/` | 个人 skill 全部项目可用；项目 skill 随仓库共享 |
| **Codex**（OpenAI） | `~/.agents/skills/trip-cheat-sheet/` / 仓库内 `.agents/skills/trip-cheat-sheet/` | Codex 会从当前目录向上扫描 `.agents/skills`；用 `$` 或 `/skills` 触发 |
| **Cursor** | `~/.cursor/skills/trip-cheat-sheet/` 或 `~/.agents/skills/trip-cheat-sheet/` / `.cursor/skills/`、`.agents/skills/` | Cursor 自动发现 `.agents/skills` 与 `.cursor/skills` |
| **OpenCode** | `~/.config/opencode/skills/trip-cheat-sheet/` / `.opencode/skills/trip-cheat-sheet/` | 也兼容 `~/.agents/skills`；用 `@<skill-id>` 触发 |
| **DSH**（DeepSeek Harness） | `~/.agents/skills/trip-cheat-sheet/`（Windows：`%USERPROFILE%\.agents\skills\`） | 也扫描项目内 `.dsh/skills`、`.agents/skills` 与 `$DSH_HOME/skills` |
| **OpenClaw** | `~/.agents/skills/trip-cheat-sheet/`（个人）或 `<workspace>/skills/`（工作区） | 也可 `openclaw skills install ./skills/trip-cheat-sheet --global` |
| **其他 agentskills.io 客户端** | 该客户端的 skills 目录 | 遵循 [Agent Skills 规范](https://agentskills.io/specification)：一个目录 + `SKILL.md`，其余目录可选 |

复制示例（macOS / Linux）：

```bash
mkdir -p ~/.agents/skills
cp -R trip-cheat-sheet-skill/skills/trip-cheat-sheet ~/.agents/skills/
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Copy-Item -Recurse "trip-cheat-sheet-skill\skills\trip-cheat-sheet" "$HOME\.agents\skills\"
```

> 不确定用哪个目录时，先看对应客户端文档中「skills」的路径；再不行就装到 `~/.agents/skills/`（多数新客户端都认这个跨工具目录）。

## 3 分钟快速开始

要求：Node.js ≥ 18（需要完整 `Intl` 时区数据）。

```bash
# 1) 克隆
git clone https://github.com/YuanMenghe/trip-cheat-sheet-skill.git
cd trip-cheat-sheet-skill

# 2) 进入 skill 目录（脚本与示例都在这里）
cd skills/trip-cheat-sheet

# 3) 构建示例行程（东京学术会议，5 天 4 夜）
node scripts/build.mjs examples/tokyo-conference/trip.json --out dist

# 4) 校验（可选但推荐；发布前用 --strict）
node scripts/verify.mjs examples/tokyo-conference/trip.json

# 5) 打开 dist/index.html（macOS：open dist/index.html；Windows：start dist\index.html）
```

构建成功后输出类似：

```text
✅ TripCheat 已生成（单文件页面，主题 paper）
   输出：.../skills/trip-cheat-sheet/dist
   - index.html  ...
```

想生成可部署的多文件站点（每张票券一个独立页面）：

```bash
node scripts/build.mjs examples/tokyo-conference/trip.json --multi --out dist
```

**用 Agent 生成你自己的行程**：装好 skill 后，直接说：

> 「我 11 月 20–24 日去东京开学术会议，这是航班、酒店和议程截图，帮我做一个手机上能看的行程页，双时区，能勾清单，能部署。」

Agent 会按 `SKILL.md` 的 6 步工作流收集资料 → 调研 → 写 `trip.json` → 构建 → 校验 → 给出部署方式。

## 常用命令

在 skill 根目录执行（路径按当前工作目录解析，也可在任意目录用完整路径）：

```bash
# 单文件（默认）
node scripts/build.mjs <trip.json> --out dist

# 多文件站点（index.html + ticket-<id>.html + assets/）
node scripts/build.mjs <trip.json> --multi --out dist

# 换主题 / 加密码门 / 关 PWA / 覆盖非空输出 / 安静模式
node scripts/build.mjs <trip.json> --theme night --gate-password "your-password" --out dist
node scripts/build.mjs <trip.json> --no-pwa --out dist
node scripts/build.mjs <trip.json> --force --quiet --out dist

# 校验：errors 失败（退出码 1）；--strict 把 warnings 也算失败
node scripts/verify.mjs <trip.json> [--strict] [--quiet]

# 本地预览多文件站点
npx serve dist
```

完整参数与字段说明：[`trip-schema.md`](skills/trip-cheat-sheet/references/trip-schema.md)。

## 目录结构

```text
trip-cheat-sheet-skill/
├── README.md                        # 简体中文
├── README.en.md                     # English
├── LICENSE                          # MIT
├── .github/workflows/pages.yml      # push main 时构建示例并发布 Pages
├── docs/screenshots/                # README 截图（示例数据的真实渲染）
└── skills/trip-cheat-sheet/
    ├── SKILL.md                     # skill 入口：何时用、6 步工作流、质量红线
    ├── references/
    │   ├── trip-schema.md           # 唯一数据契约（字段 / 时区 / 命令）
    │   ├── content-guide.md         # 内容写作规范（六要素 / 双时区 / 手册章节 / 标注）
    │   ├── research-tools.md        # 调研工具路由表（地图 / 订票 / 点评 / 天气）
    │   └── deploy.md                # 部署与分享（Pages / Cloudflare / 票券 / 密码门）
    ├── scripts/
    │   ├── build.mjs                # trip.json → 网页
    │   └── verify.mjs               # trip.json 校验器
    ├── templates/                   # 页面模板与样式（build 时内联或复制）
    │   ├── index.html
    │   ├── ticket.html
    │   ├── style.css
    │   └── app.js
    └── examples/tokyo-conference/   # 可直接构建的示例（虚构、脱敏）
        ├── trip.json
        └── assets/qr-a.svg, qr-b.svg
```

## 文档

- [SKILL.md](skills/trip-cheat-sheet/SKILL.md)：skill 的完整说明与工作流
- [trip-schema.md](skills/trip-cheat-sheet/references/trip-schema.md)：`trip.json` 数据契约
- [content-guide.md](skills/trip-cheat-sheet/references/content-guide.md)：内容写作规范（事件六要素、双时区、手册章节、研究优先级）
- [research-tools.md](skills/trip-cheat-sheet/references/research-tools.md)：调研工具路由与配额边界
- [deploy.md](skills/trip-cheat-sheet/references/deploy.md)：GitHub Pages / Cloudflare Pages / 静态托管、单多文件、票券分享、密码门

## License

[MIT](LICENSE)。示例行程（`examples/tokyo-conference/`）为完全虚构的演示数据：航班、酒店、编号、票码均为占位，不构成任何真实预订；二维码为不可扫的占位图。使用真实数据时，请自行确认并妥善保管个人隐私与票券凭证。

## 贡献

欢迎 issue 与 PR：

- 新增示例行程：在 `skills/trip-cheat-sheet/examples/<name>/` 下放 `trip.json`（必要时加占位二维码），先跑 `node scripts/verify.mjs <trip.json> --strict`，再跑一遍 `build.mjs` 确认可构建；
- 改数据契约：同步更新 `references/trip-schema.md`、`scripts/build.mjs`、`scripts/verify.mjs`、示例与文档，并在 PR 里说明兼容性；
- 改进内容规范或部署文档：保持中文为主，涉及新客户端时同步更新安装表；
- **不要提交真实票码、二维码、证件号、手机号或他人隐私**；截图请打码或使用示例数据；
- 提交前自测：`verify.mjs --strict` 通过 + 浏览器里打开构建产物检查行程/清单/手册/票券四类页面。

---

> English version: [README.en.md](README.en.md)
