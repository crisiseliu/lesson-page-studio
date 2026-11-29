---
name: lesson-page-studio
slug: lesson-page-studio
displayName: 一键制作自学课程
summary: 在既有「单页自包含」学习站上一键生产新课页面与多证书课程包，自带游戏化三件套、图片分享卡、错题本与 Paddle/爱发电变现引导；面向考研、考公、职业资格证书等自学人群，线上示例站 https://drowsyhse.com 。
description: 在既有「单页自包含」学习站模板上生产新课页面、分享卡与宣传海报，并发布到 EdgeOne Pages 与 GitHub/Vercel；v2.0 起支持「多证书课程包」——给证书名 + 专业方向 + 领域权重，即可脚手架出全年课程骨架、批量构建课程页与目录页，并注入站点首页与既有课程卡并列展示；v2.3 起构建课程包时【一键携带游戏化三件套】——热力图 / streak 冻结 / 成就徽章、每日一题（中英对照 + Wordle 战报）、关卡地图（蛇形路径 / 章节分段 / Boss 关），自包含零改生产站；v2.4 起每日一题可【一键生成图片分享卡】（题目 + 作答结果 + 网址 + 可扫码二维码），零外部依赖、零凭据；v2.5 起课程包再自带【错题本 + 1/3/7 天间隔复习】——做错自动收集、答对三次毕业、中英解析、跨设备同步可选。适用于：给现有学习站新增一课/一天、在同一模板上开新科目系列、新增一整套证书课程、重做某天海报或学习记录卡、批量补发漏课。触发词：新增一课、加一天课程、生成学习页面、生成海报、学习记录卡、补课、新证书课程、课程包、学习网站新内容、游戏化、热力图、每日一题、关卡地图、错题本、间隔复习、lesson page。v2.6 起内置变现模块：课程交付后主动询问是否需要收费，并引导完成 Paddle（海外）/ 爱发电（国内）等海内外收款设置。中文名「一键制作自学课程」，面向考研、考公、职业资格证书等自学人群；线上示例站 https://drowsyhse.com 。变现触发词：收费、变现、付费课程、卖课、打赏、Paddle、爱发电、一键制作自学课程。
version: 2.6.0
license: MIT
homepage: https://github.com/crisiseliu/lesson-page-studio
agent_created: true
---

# Lesson Page Studio

## 用途

把「新增一课学习内容」从手工改代码变成可控流水线：
**自检 → 克隆模板 → 机械替换 → 写正文 → 体检 → 浏览器回归 → 海报/分享卡 → 发布验证**。

配置驱动、依赖可缺省：没有 Node 或没有部署 CLI 时，能跑到哪一步就跑哪一步，并在报告里说清楚哪一步被跳过。

## 适用与不适用

**适用**：已有一个可跑的同类静态学习站（每课一个自包含 HTML，内联 CSS/JS + Canvas 导出），要沿用它继续加课。

**不适用**：从零建站、需要框架构建（Next/Vite）、需要后端或数据库。这些情况先建站，再来用本技能加内容。

## 示例站

**https://drowsyhse.com**（CSP Daily Learning）——本技能生产线的线上成品：
OSHA 30 职业安全证书双语课程包（证书课程页 / 目录 / 热力图 / 每日一题 / 关卡地图 / 图片分享卡 / 错题本），
以及学习卡单课流水线的日常产出。新用户不知道产物长什么样时，直接打开示例站对照。

## 第 0 步：配置（只做一次）

```bash
cp scripts/config.example.json <项目根目录>/lesson-studio.json
# 改三处必填：project_root、site_dir、site_url
python scripts/preflight.py --config <项目根目录>/lesson-studio.json
```

**第一次用先跑技能自检**（用 demo，不碰你的项目）：

```bash
python scripts/selftest.py          # 54 项断言：克隆 + 替换 + 体检 + 课程包 + 游戏化三件套 + 图片分享卡 + 错题本
```

`preflight.py` 输出两项结论：

1. **逐项检查**：Python / 配置文件 / 项目目录 / 模板页 / Node / playwright-core / qrcode / 浏览器内核 / git 与提交邮箱 / EdgeOne CLI / 换行保护。
2. **能力矩阵**：第 1–6 步哪些能跑、哪些降级，缺什么、怎么补。

**先看能力矩阵再动手**，不要假设环境齐全。

## 工作流程

### 第 1 步：克隆模板（脚本）

```bash
python scripts/clone_lesson.py \
  --from 6 --to 7 \
  --title-zh "考试英语术语系统" --title-en "Exam English Terminology" \
  --summary "词根词缀、易混词对与情景记忆。"
```

自动完成五处机械替换 + 首页插卡：

| 替换项 | 预期计数 |
|---|---|
| `<title>` 编号与英文标题 | 1 |
| 品牌行 `DAY N`（页头 + Canvas） | 2 |
| localStorage 前缀（`<prefix_base>N-`） | 4–9（模板用常量拼接时可能只 1 处） |
| 导出 PNG 文件名 | 1 |
| 首页卡片（置于 `<main>` 最上方） | 1 |

先加 `--dry-run` 看计数。**计数为 0 说明锚点对不上，停下来核对模板，不要强行改**。
前缀命中少于 4 处时，脚本会提示自检：`grep -c "<prefix_base>6-" 新页面` 必须为 0，否则新旧课会共用同一份本地记录。

换科目系列时用 `--prefix-base` / `--file-pattern` / `--doc-title-base` / `--brand-line` 适配命名，或直接写进配置。

### 第 2 步：写正文

改写 7 个区块，**结构与 class 一律不动**，只换文字与数据：

| 区块 | 中 / 英标题 | 内容要求 |
|---|---|---|
| 1 | 今日目标 / Learning objectives | 3–4 条，双语逐条对照 |
| 2 | 核心概念 / Key concepts | 定义、公式（变量 + 单位 + 算例） |
| 3 | 术语起步 / Starter glossary | 5–8 个中英对照术语 |
| 4 | 备考情景 / Study scenario | 真实工作场景 + 设问 |
| 5 | 巩固练习 / Quick review | 2 题 + 参考答案，标注"自编，非官方真题" |
| 6 | 学习打卡与笔记 / Progress & notes | 固定 4 项勾选，不多不少 |
| 7 | 可靠来源 / Official references | 政府/协会官网等可核验来源 |

同时替换页头下方的**橙色徽章**主题名与副标题（唯一需要手改的视觉文案）。
字段与锚点见 `references/page_spec.md`。

### 第 3 步：体检（脚本）

```bash
python scripts/verify_site.py --config <项目根目录>/lesson-studio.json
```

检查：标签配对、id 唯一、内联 JS 语法（`node --check`）、本地资源存在、编号四处一致、Vercel 注入残留、品牌标识、favicon。

**任何 FAIL 不得进入部署。**

### 第 4 步：浏览器回归

```bash
cd <项目根目录>/tools && node test_site.mjs    # 先把测试目标改成新 dayN
```

要求：渲染正常、无横向溢出、导出 PNG 尺寸与模板一致、控制台零错误。随后用看图工具逐张检查截图（文字 / 布局 / 裁切 / 双语）。

无 playwright-core 时跳过，改为人工在浏览器打开新页面确认，并在报告里注明"未做自动回归"。

### 第 5 步：海报与分享卡

1. 按 `references/poster_spec.md` 写 `linkedin/dayN/poster.json`（可复制 `assets/poster.json` 改）
2. `cd tools && node make_poster.mjs dayN` —— 打印的「内容高度」必须等于画布高度
3. `cd tools && node export_card.mjs "<绝对路径>/CSP_DayN_Learning_Record.png" dayN`
4. **看图验收**：无乱码、无裁切、无重叠、双语完整、二维码指向正式域名

海报必须用 HTML 渲染成图，**不要用 AI 生图**（中文术语必出乱码）。

### 第 6 步：发布与验证

```bash
git add -A && git commit -m "Day N: <主题>" && git push     # → Vercel/其他 Git 构建
cd <site_dir> && PAGES_SOURCE=skills edgeone pages deploy -n <项目名> -a overseas --skip-ai-gateway-sync
```

随后逐域名 `curl` 校验 200 且**线上字节数 == 本地字节数**。
细节、故障排查与回滚见 `references/deploy_runbook.md`。

### 第 7 步：变现设置（可选 · 主动询问，v2.6）

课程交付上线后（或用户在需求里提到收费/变现时，提前到任何合适时机），**主动询问一次**是否需要收费：

- 用户选择不收费 → 在交付报告注明「纯免费站」，流程结束。不推销、不追问。
- 用户选择收费 → 按 `references/monetization.md` 执行：
  1. 用选择题问两件事：形态（免费+打赏 / 部分免费+付费解锁 / 全部付费）与学员所在地（国内 / 海外）。
  2. 按受众引导渠道设置：海外走 **Paddle**（注册 → 业务资料 → 产品与价格 → **域名审批** → Checkout Link 或 Paddle.js overlay → sandbox 测试 → 切 live）；国内走 **爱发电**（实名认证 → 赞助档位/单品 → 拿链接 → 挂件）等。
  3. 把「解锁 / 支持」入口集成进课程页或目录页（只换文案与链接，不动模板骨架）。
- 硬规则：任何 secret / API key / 提现账号不进页面、不进仓库；静态站付费解锁是前端标记（君子协议），必须如实告知用户局限。

## 降级路径（环境不全时）

| 缺什么 | 影响 | 替代做法 |
|---|---|---|
| Node | 跳过内联 JS 语法检查、浏览器回归、海报 | 人工在浏览器点一遍；海报改用项目已有的成品模板图 |
| playwright-core | 无自动回归、无法导出分享卡 | 人工截图核对；分享卡取页面自带导出功能 |
| qrcode | 海报无二维码 | 海报改放短链文字 |
| git / 远程仓库 | 无 Git 构建备份 | 只走 EdgeOne |
| EdgeOne CLI | 无正式站部署 | 只走 Git 构建，或手工上传 zip |
| `*.edgeone.cool` 临时域名 | 3 小时过期、有鉴权 | **只用永久自定义域名** |

## 硬约束

1. **不改模板骨架**：CSS 框架、布局、导出机制、连续打卡逻辑一律不动，只换文案与数据。
2. **新页必须换存储前缀**，否则会覆盖老学员的本地学习记录。
3. **历史课程不返工**，除非用户明确要求。
4. **二维码与分享链接只用永久域名**，不用带 token 的临时预览链接。
5. **检查不过不部署**；部署失败如实报告，不谎报成功，不隐瞒降级。
6. 原创练习题标注非官方；引用来源须真实可查。
7. 不提交任何密钥、token、账号信息到仓库或技能包。

## 资源索引

- `scripts/selftest.py` —— 技能自检：demo 全链路（克隆 + 体检 + **课程包**，**新环境先跑**）
- `scripts/preflight.py` —— 环境与依赖自检 + 能力矩阵（接自己项目时先跑）
- `scripts/clone_lesson.py` —— 克隆上一课 + 机械替换 + 首页插卡
- `scripts/verify_site.py` —— 站点体检（可对任意同类目录运行）
- `scripts/_config.py` —— 配置读取（命令行 > 配置 > 内置默认）
- `scripts/config.example.json` —— 配置模板，复制改名后填
- `curriculum/` —— **多证书课程包模块**（v2.0 新增，见下）
- `curriculum/build_engagement.py` —— **v2.5 游戏化注入层构建器**（题池 + 三件套 + 图片分享卡 + 错题本 + 目录页上下文）
- `curriculum/engagement/templates/` —— 参数化热力图 / 关卡地图 / 每日一题页 / 错题本页模板 + 可选云统计与错题同步迁移
- `curriculum/engagement/templates/qrcode.min.js` —— **v2.4**：node-qrcode(MIT) 离线单文件打包，浏览器端同步生成二维码
- `curriculum/engagement/templates/course-daily-share.js` —— **v2.4**：与生产站共用的图片分享卡脚本（零构建 token）
- `references/page_spec.md` —— 页面结构、锚点位置、存储键清单
- `references/engagement_spec.md` —— **v2.5 游戏化契约**：DROWSY_CERT 字段、口径、图片分享卡、错题本 / 间隔复习、云同步升级、坑
- `references/monetization.md` —— **v2.6 变现模块**：收费询问话术、Paddle / 爱发电等海内外渠道选型与设置流程、静态站解锁模式、合规红线
- `references/curriculum_authoring.md` —— 课程内容创作标准（数值纪律/双语纪律/质检口径）
- `references/poster_spec.md` —— 海报 JSON 字段、设计规范、常见坑
- `references/deploy_runbook.md` —— 发布命令、验证、故障排查、回滚
- `assets/poster.json` —— 海报配置样板
- `demo/` —— 可跑的示例站（day1.html + index.html）、示例配置与 **demo-cert.json**（2 块=10 课）

## 多证书课程包（v2.5 · 给证书名 + 专业方向即可开工，一键带上 1/2/3 + 分享卡 + 错题本）

适用：在现有学习站上**新增一门完整的证书课程**（全年骨架 + 页面 + 目录 + 首页并列卡片），
与 CSP 课程卡同层级展示。**v2.3 起第 3 步构建会同时产出 2026-11-23 上线的三项游戏化效果；
v2.4 起每日一题自带「一键生成图片分享卡」（网址 + 可扫码二维码）；
v2.5 起再自带「错题本 + 1/3/7 天间隔复习」**（做错自动收集、答对三次毕业）。
无需额外命令、无需手工拷贝脚本、无需改生产站。详细用法与数据模型见 `curriculum/README.md`，
参数化契约见 `references/engagement_spec.md`。

```bash
# 1) 脚手架：证书名 + 专业方向 + 领域权重 → cert.json（全部 __TODO__）+ 待办清单
python curriculum/scaffold_cert.py --slug <slug> --name-zh "…" --name-en "…" \
  --issuer <发证机构> --days 360 --domains "D1=中文=EN=25,…" --out ./<slug>.json

# 2) 填内容：按 references/curriculum_authoring.md 的标准逐块把 __TODO__ 换成真实内容
#    （这一步是内容工程，AI 按官方蓝图逐块撰写，数值必须核对官方来源）

# 3) 校验 + 构建（一条命令产出：dayN.html + 目录 + 游戏化三件套 + 错题本；校验不过不写盘）
python curriculum/build_curriculum.py --cert <slug>.json --site <站点> --check
python curriculum/build_curriculum.py --cert <slug>.json --site <站点>
#    -> <站点>/<slug>/daily.html
#    -> <站点>/<slug>/assets/course-heatmap.js   （1 热力图 + streak 冻结 + 徽章）
#    -> <站点>/<slug>/assets/course-pathmap.js   （3 关卡地图 / 章节蛇形路径 / Boss）
#    -> <站点>/<slug>/assets/data/daily_questions.json（2 每日一题，题源 = 各块 scenario）
#    -> <站点>/<slug>/assets/qrcode.min.js            （2 图片分享卡 · 离线 QR 编码器 MIT）
#    -> <站点>/<slug>/assets/course-daily-share.js   （2 图片分享卡 · 与生产站共用脚本）
#    -> <站点>/<slug>/review.html                    （4 错题本 + 1/3/7 天间隔复习）
#    -> <站点>/<slug>/assets/course-wrongbook.js     （4 采集器 / SRS / 可选同步，零构建 token）
#    -> <站点>/<slug>/assets/data/quiz_index.json    （4 首次回填历史错题索引）
#    -> <站点>/<slug>/assets/wrongbook_cert.sql      （4 可选云同步迁移，独立于 CSP 生产表）
#    想退回纯 v2.1 产物：加 --no-engagement；只要三件套不要错题本：加 --no-wrongbook

# 4) 体检（v2.5 也会校验三件套 + 分享卡 + 错题本资源、题池/索引口径、CSP 硬编码残留与密钥）+ 5) 首页并列卡片
python curriculum/verify_curriculum.py --cert <slug>.json --site <站点>
python curriculum/inject_cert_card.py --index <站点>/index.html --slug <slug> \
  --href <slug>/index.html --name-zh "…" --name-en "…" --desc-zh "…" --desc-en "…" --color "#7A4BA8"
```

要点与边界：

- 每块 5 课（概念/进阶/术语/情景/复盘）共用一份块内容，构建器自动差异化；页面能力与 CSP 课程页同构
  （双语、判题、打卡进度、照片、Canvas 导出卡、题目来源提示框、手机适配）。
- **存储键按课程前缀隔离**（`<slug>-dayN-checks`），不会污染 CSP 学员数据。
- **云同步（v2.1）**：页面与目录页都会输出 `window.DROWSY_CERT = { slug, total }` 并以根绝对路径
  `/assets/sync.js?v=N` 引入同步脚本。站点侧的 `sync.js` 按此上下文区分键前缀、总课数与云端
  `(owner_id, cert_slug)` 记录，因此同一账号可并用多套证书而不串进度。站点若无 `sync.js`，
  该引用 404、功能自动退化为纯本机，不影响阅读。
- 新证书目录为 `<站点>/<slug>/`；首页卡片带 `<!--cert:slug:start/end-->` 标记，可重复执行、可 `--remove`。
- **游戏化三件套 + 图片分享卡（v2.4，默认开启，构建时一键产出）**：
  - **1 热力图**：`<slug>-dayN-checks` ∪ 云端进度 → N 格热力图（按瓦片主题色）、streak 冻结卡桥接、按总课数缩放的成就徽章；自然日数组统一写课程级 `<slug>-study-days`。
  - **2 每日一题**：从每个块的 `scenario` 四选一情景题自动建池（中文主显 + 英文次级 + 英文解析折叠 `<details>`），按块号种子确定性洗牌选项；UTC 取模一天一题、已答状态 `<slug>-daily-<date>`、Wordle 式战报复制。**默认纯本地模式、零凭据**；要开全网正确率按 `references/engagement_spec.md` 配 `engagement.daily.stats` 并执行独立迁移（绝不改 CSP 生产表）。
  - **2b 图片分享卡（v2.4）**：每日一题页常驻「生成分享卡」按钮，未答题也能生成「来挑战」邀请卡；点击即同步产出 1080×1440 PNG（题目 + 四选项 + 作答结果 + 网址 + 二维码），预览弹层可保存图片 / 复制文字战报 / 长按保存。**答案不上卡**（只显示结果，不标哪个选项对）。二维码由随包落盘的 `qrcode.min.js` 按 `share_url`（默认 `<站点>/<slug>/daily.html`）运行时生成，不预置图片、不依赖 CDN / Node / Python 库、不含任何凭据。
  - **3 关卡地图**：运行时只读既有 `.tile` 生成蛇形路径第二视图，按【领域】着色分段（章节数 = 领域数）、已完成彩色实线 + ✓、当前呼吸光圈 + START、Boss（最后两课 A/B）、双视图记忆 `<slug>-catalog-view`；原网格 DOM 与门禁捕获完整保留。
  - **4 错题本 + 间隔复习（v2.5）**：做错的题自动进 `review.html`——课页 `#checkBtn`（读 `data-answer` / `data-why-*`）、每日一题 `#dqSubmit` 两处现场采集，首次打开还用 `quiz_index.json` 回填本机历史答错记录。答错 → 1 天后重考；答对 → 3 天 → 7 天 → 毕业，中途答错回到 1 天。四统计卡 + 四筛选 tab + 重做 / 回本课 / 移除，中英解析；本地键 `<slug>-wrongbook-items` 按课程隔离，**默认纯本地零凭据**。可选 `engagement.wrongbook.sync=true`（复用 `daily.supabase` 或单独配置 anon key）开启跨设备同步，走独立 `user_wrongbook` 表 `(owner_id, cert_slug, item_id)`，RLS 仅本人；`--no-wrongbook` 可单独关闭。
  - 四份 JS **零构建 token**，全部从目录页 `window.DROWSY_CERT` / 页内 `window.DROWSY_DAILY_CONFIG` / `window.DROWSY_WRONGBOOK_CONFIG` 运行时读配置。产物自包含在 `<站点>/<slug>/assets/`，不碰站点根 `assets/`、不改已上线的 CSP `heatmap.js` / `pathmap.js` / `daily.html` / `wrongbook.js`。
  - **题池口径（沿用 2026-11-23 定论）**：只用与实际考试内容相关的题，不出现学习方法/备考策略/目的类；某块属于此类就写进 `engagement.daily.exclude_blocks`。`engagement.enabled=false` 或 `--no-engagement` 可整体关闭三件套。
- 填内容是主体工作量：72 块 × 双语，需分批撰写并自查（权重覆盖、数值核对），不要一次生成完就算交付。

## 交付清单（单课流程）

- [ ] 自检跑过，降级项已记录在案
- [ ] 新页面生成，编号四处一致
- [ ] 存储前缀已换，旧前缀残留为 0
- [ ] 首页卡片已加（最新在最上）
- [ ] 体检全通过
- [ ] 回归通过；若降级，已注明"人工确认"
- [ ] 海报高度不溢出，逐张看图合格
- [ ] 分享卡照片非空白
- [ ] 部署后各域名 200 且字节一致
- [ ] 海报配置与帖子草稿归档到 `linkedin/dayN/`

## 交付清单（课程包流程，v2.5）

- [ ] cert.json 无 `__TODO__`，build --check 通过（含游戏化配置校验）
- [ ] 领域块数占比与官方权重差 ≤3 个百分点；蓝图任务均有块覆盖
- [ ] 数值逐个核对过官方来源；题目已带"官方不公开真题"提示
- [ ] verify_curriculum 全通过（页数/canonical/键隔离/DOM **+ 三件套 + 分享卡 + 错题本资源 + 题池/索引口径 + 无 CSP 硬编码**）
- [ ] 浏览器抽查 1–2 课：判题、导出卡 1350×1813、手机无溢出
- [ ] **浏览器抽查目录页**：热力格数 = 总课数、地图节点数 = 总课数、章节数 = 领域数、Boss A/B、双视图可切换且刷新后记忆、无横向溢出、零 pageerror
- [ ] **浏览器抽查 daily.html**：题干/选项/中文解析主显、英文原文折叠、判题结果、战报复制、刷新不重答
- [ ] **浏览器抽查图片分享卡**：点击即出 1080×1440 PNG、二维码可扫码且指向本课程 daily.html、网址印刷正确、答案未泄露、下载与移动端正常
- [ ] **浏览器抽查错题本**：课页答错自动入本、`review.html` 中英解析与对错标色、答对 3 次毕业、中途答错回 1 天、移除与 tab 切换、移动端无溢出；若启用云同步，已执行 `wrongbook_cert.sql` 且只放 anon key
- [ ] 每日一题题池已按考点口径复核；如启用云统计，已执行独立迁移且只放 anon key
- [ ] 首页并列卡片注入且幂等（重复执行仅 1 张）
- [ ] 变现已处理：用户要收费 → 入口按 `monetization.md` 落地并测试；不要收费 → 报告注明「纯免费站」
- [ ] 如实告知：云同步依赖站点 `sync.js`（缺失则退化本机）；每日一题默认本地模式
- [ ] 部署后抽查线上字节一致（HTML/静态资源有 CDN 缓存时带 `?cb=<随机数>` 穿透）

---

维护：Louis LIu
