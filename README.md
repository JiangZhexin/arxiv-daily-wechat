# arXiv 每日论文速览 → 微信推送 + 网页推文

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

每天自动抓取 arXiv 上 **微分几何（math.DG）、一般拓扑（math.GN）、几何拓扑（math.GT）、群论（math.GR）、度量几何（math.MG）、数论（math.NT）、动力系统（math.DS）** 的新论文，用 **DeepSeek 生成 AI 总结与中英文摘要**，通过**微信公众号测试号**推送 **1 条汇总消息** 到你的微信，点击即可跳转到 **GitHub Pages 推文网页**（按分区列出全部论文，每篇含 AI 总结、中文摘要翻译、英文摘要原文与 arXiv 链接）。

- 完全免费（GitHub Actions 定时 + DeepSeek 日均约 0.02 元）
- 不需要服务器、不需要电脑开机
- 每天北京时间 12:25 自动推送（GitHub 定时不保证准时，故由任务自己等到点再推送），也可手动触发

## 效果一览

**微信收到（每天 1 条）**：
```
📚 arXiv 每日论文速览
共 128 篇 | 2026-08-24
微分几何、一般拓扑、几何拓扑、群论、度量几何、数论

微分几何：39 篇
一般拓扑：3 篇
几何拓扑：15 篇
群论：22 篇
度量几何：10 篇
数论：39 篇

📌 点击消息查看全部论文的 AI 总结、中英文摘要与 arXiv 链接
```

**点开消息 → GitHub Pages 网页**：按分区列出全部论文，每篇展开可看：
- 👥 **作者**（arXiv 原文作者，保持原文不翻译）
- 🤖 **AI 总结**（3-5 句：研究问题、方法、结果、意义）
- 📖 **中文摘要**（AI 翻译）
- 🌐 **English Abstract**（原文）
- 👉 **arXiv 链接**（点击直达原文）

**⭐ 关注命中（可选）**：配置关键词/作者后，命中的论文会**额外单独推一条提醒**，网页上也会加 ⭐ 标记，并支持「只看命中」一键筛选。详见[第五节](#五关注关键词与作者可选)。

## 目录结构

```
arxiv-daily-wechat/
├── main.py                  # 主流程：抓取 → 总结 → 生成网页 → 推送
├── arxiv_fetcher.py         # arXiv RSS 抓取（与网页实时同步，无索引延迟）
├── summarizer.py            # DeepSeek 批量生成中文标题/总结/AI总结/摘要翻译
├── page_builder.py          # 生成每日 HTML 推文页（含作者、命中星标、历史索引）
├── filters.py               # 关注筛选：关键词 / 作者命中检测（用于额外提醒与标星）
├── wechat_push.py           # 微信公众号测试号 / PushPlus 推送
├── tools/wait_until.py      # 等到指定北京时间再推送（抵消 GitHub 定时延迟）
├── tools/backfill_authors.py # 给「加作者之前」生成的历史页面补作者（可选，手动跑）
├── config.example.json      # 本地配置模板（复制为 config.json 使用）
├── requirements.txt         # 依赖（仅 requests）
└── .github/workflows/daily.yml  # GitHub Actions 定时任务 + Pages 部署
```

## 一、准备工作（10 分钟）

### 1. DeepSeek API Key

1. 注册 [DeepSeek 开放平台](https://platform.deepseek.com/)（手机号即可）
2. 进入「API Keys」→ 创建一个 key，形如 `sk-xxxxxxxx`，**复制保存好**（只显示一次）
3. 充值几块钱就够用很久（每天约 0.02 元）

### 2. 微信公众号测试号（免费、个人可申请）

1. 打开 [微信测试号申请页](https://mp.weixin.qq.com/debug/cgi-bin/sandbox?t=sandbox/login)，用**你的微信扫码登录**
2. 登录后页面显示 **appID** 和 **appsecret**，先复制保存
3. 在「测试号二维码」区域，**用手机微信扫码关注**，你的 openid 会出现在下方「测试者」列表里，复制保存
4. 在「模板消息」→「新增测试模板」，**模板标题**填 `arXiv 每日论文速览`，**模板内容**填下面这段（字段名保持 `first`/`keyword1`/`keyword2`/`keyword3`/`remark` 不变）：
   ```
   {{first.DATA}}
   分类：{{keyword1.DATA}}
   {{keyword2.DATA}}
   {{keyword3.DATA}}
   {{remark.DATA}}
   ```
   提交后复制生成的**模板 ID**（`**` 开头）

> 💡 置顶建议：在微信里找到测试号对话（订阅号消息 → 微信测试号），右上角「···」→ **置顶聊天**，以后从微信顶部直接进入，不用每次翻找。

### 3. GitHub 账号

注册 [GitHub](https://github.com/)（免费），并安装好 [Git](https://git-scm.com/)。

## 二、部署到 GitHub Actions（20 分钟）

### 第 1 步：上传项目

在 GitHub 网页上点 **New repository** 新建一个仓库（如 `arxiv-daily-wechat`），然后在你电脑上执行：

```bash
cd "你的项目目录"
git init
git add .
git commit -m "init"
git branch -M main
git remote add origin https://github.com/<你的用户名>/arxiv-daily-wechat.git
git push -u origin main
```

> 注意：`config.example.json` 不含密钥；密钥全部通过下面的 Secrets 配置，不会泄露到仓库。

### 第 2 步：配置密钥（Secrets）

仓库 → **Settings → Secrets and variables → Actions → New repository secret**，逐个添加：

| Secret 名称 | 填什么 |
|---|---|
| `DEEPSEEK_API_KEY` | DeepSeek 的 key（sk- 开头） |
| `WECHAT_APP_ID` | 测试号 appID |
| `WECHAT_APP_SECRET` | 测试号 appsecret |
| `WECHAT_TEMPLATE_ID` | 测试号模板 ID |
| `WECHAT_OPENID` | 你的 openid |

### 第 3 步：配置 Variables（非敏感，可选）

切到 **Variables** 标签添加（不配置则用代码默认值）：

| Variable 名称 | 默认值 | 作用 |
|---|---|---|
| `ARXIV_CATEGORIES` | `math.DG,math.GN,math.GT,math.GR,math.MG,math.NT,math.DS` | 抓哪些分类 |
| `ARXIV_HOURS_BACK` | `30` | 回看最近多少小时的论文（临时想看历史可调大，如 `120`） |
| `ARXIV_MAX_PAPERS` | `200` | 单次最多推送多少篇 |
| `WECHAT_MODE` | `digest` | `digest`=每天 1 条汇总；`detailed`=每篇 1 条含中英文摘要 |
| `DEEPSEEK_MODEL` | `deepseek-chat` | 使用的模型 |
| `FILTER_SCOPE` / `FILTER_LOGIC` | `title_abstract` / `or` | 关注筛选的机制参数（含个人偏好的三项请放 **Secrets**，见「五、关注关键词与作者」） |

### 第 4 步：启用 GitHub Pages（重要）

仓库 → **Settings → Pages** → **Source 选择「GitHub Actions」** → Save。

> ⚠️ 不选这项，工作流里的"部署到 Pages"步骤会失败。启用后页面会显示部署地址：`https://<用户名>.github.io/arxiv-daily-wechat/`

### 第 5 步：手动测试

仓库 → **Actions** → 左侧选 **arxiv-daily-wechat** → 点 **Run workflow**。

> 💡 **只想预览、不想真发微信**：点 Run workflow 时勾上 **dry_run** 再运行。日志里会把这次要发的消息内容（各分区统计、关注命中）完整打印出来，但不会发出去，适合用来核对配置有没有生效。
>
> 注意：手动触发**不会**执行「等到 12:25」那一步（那是给定时任务用的），所以手动跑是立即开始的。

等 1-2 分钟跑完，日志末尾应看到：
```
[完成] 已发送 1 条消息到微信
✅ 推文页面已部署
📌 访问地址: https://jiangzhexin.github.io/arxiv-daily-wechat/
```

之后每天自动运行：**默认在北京时间 12:25 收到推送**，arXiv 新论文在北京时间凌晨发布，周末不发布。

> **关于「准点」**：GitHub Actions 的 `schedule` 不保证准时——实测这个仓库的定时任务会比设定时间**晚 2~5 小时**触发（官方文档也说明高负载时会延迟）。所以本项目**不靠 cron 卡点**，而是反过来利用它：
>
> 1. `daily.yml` 里的 cron 故意设在目标时刻**之前**；
> 2. 任务触发后先执行 `tools/wait_until.py`，**等到北京时间 12:25** 再开始抓取和推送。
>
> 这样无论 GitHub 延迟 1 小时还是 5 小时，推送都落在同一时刻，而且抓的是等待之后的**最新**论文。想换时刻就在 Variables 里建一个 `PUSH_AT`（值形如 `08:30`，北京时间，24 小时制）；不建就用默认的 `12:25`。
>
> 另外配了一个兜底 cron（北京时间 11:00），只有在主任务整个没跑起来时才会在午后补推；两次之间有去重机制，不会重复推送同一批论文。

## 三、本地运行（可选，方便调试）

```bash
cd "你的项目目录"
pip install -r requirements.txt

# 方式 A：复制配置模板并填写（config.json 已在 .gitignore 中，不会上传）
cp config.example.json config.json
python main.py --dry-run      # 先预览，不发微信
python main.py                # 正式运行（本地跑需要配置环境变量/密钥）

# 方式 B：或直接用环境变量
DEEPSEEK_API_KEY=sk-xxx WECHAT_APP_ID=wx... python main.py --dry-run
```

## 四、如何修改抓取的分区（分类）

系统默认抓取 7 个数学分区。改分区有**两种方法**，推荐方法一（不用动代码）。

### 方法一：在 GitHub Variables 里改（推荐，不用改代码）

仓库 → **Settings → Secrets and variables → Actions → Variables** → 编辑 `ARXIV_CATEGORIES`，填你要的分区代码，**逗号分隔**，例如：

```
math.DG,math.GN,math.GT,math.GR,math.MG,math.NT,math.DS
```

改完点 **Run workflow** 即可生效。

### 方法二：改代码默认值

编辑 `main.py` 顶部的 `DEFAULT_CATEGORIES`（和 `page_builder.py` 一样维护一份），提交后自动生效。

### 常用 arXiv 数学分区代码

| 代码 | 名称 | 代码 | 名称 |
|---|---|---|---|
| `math.DG` | 微分几何 | `math.GR` | 群论 |
| `math.GN` | 一般拓扑 | `math.MG` | 度量几何 |
| `math.GT` | 几何拓扑 | `math.NT` | 数论 |
| `math.AP` | 分析学 | `math.AG` | 代数几何 |
| `math.AT` | 代数拓扑 | `math.AC` | 交换代数 |
| `math.CO` | 组合数学 | `math.CV` | 复分析 |
| `math.FA` | 泛函分析 | `math.LO` | 数理逻辑 |
| `math.OA` | 算子代数 | `math.PR` | 概率论 |
| `math.RT` | 表示论 | `math.SG` | 辛几何 |
| `math.DS` | 动力系统 | `nlin.CD` | 元胞自动机 / 格子气体 |
| `math.SP` | 谱理论 | `math.ST` | 统计理论 |

完整列表见 [arXiv 分类大全](https://arxiv.org/category_taxonomy)。

### ⚠️ 重要：新增分区后如何显示中文名

- 直接用方法一改变量**立刻能用**，但新分区在消息/网页里会显示**英文代码**（如 `math.AP`）。
- 想要中文名：在 `main.py` 和 `page_builder.py` 两个文件的 `CATEGORY_NAMES` 字典里各加一行，例如：
  ```python
  "math.AP": "分析学",
  ```
  提交 push 后再 Run workflow 即可。

### 其他相关设置

- `ARXIV_HOURS_BACK`：回看最近多少小时的论文（默认 30；临时想看历史可调大到 120）
- `ARXIV_MAX_PAPERS`：单次最多推送多少篇（默认 30）

## 五、关注关键词与作者（可选）

除了每天的全量速览，还可以配置**关注关键词**和**关注作者**。命中的论文会在微信里**额外单独推一条「⭐ 关注命中」提醒**（原有的全量汇总照常推送，不受影响）；网页上也会给命中项加 ⭐ 与命中原因，并多出一个「只看命中 / 显示全部」的切换按钮。

### 配置方式

这些配置分两处放，区别很重要（**放错了会把你的关注方向公开**）：

**① 放 Secrets**（`Settings → Secrets and variables → Actions → Secrets`）——含个人偏好，靠 GitHub 打码保护：

| Secret 名称 | 填什么 | 示例 |
|---|---|---|
| `FILTER_KEYWORDS` | 关注关键词，**逗号分隔**（多个关键词之间是「或」） | `Calabi-Yau,Ricci flow` |
| `FILTER_AUTHORS` | 关注作者，逗号分隔；**只写姓氏也能匹配**，**姓/名顺序随意** | `Shing-Tung Yau,Terence Tao` |
| `FILTER_AUTHOR_CATEGORIES` | 作者条件**只在哪些分区生效**；填多个时**命中任一个即算**（留空 = 抓取的全部分区，推荐留空） | `math.DG,math.MG` |

**② 放 Variables**（同一页面的 Variables 标签）——只是机制参数，不含隐私：

| Variable 名称 | 说明 | 示例 |
|---|---|---|
| `FILTER_SCOPE` | 关键词匹配范围：`title`（仅标题）/ `title_abstract`（标题 + 摘要，默认）/ `all`（连作者、分区等元数据一起匹配） | `title_abstract` |
| `FILTER_LOGIC` | 关键词与作者的关系：`or`（任一命中即可，默认）/ `and`（两类都命中才算） | `or` |

> 🔒 **为什么不全部放 Variables？**
> 因为 GitHub 会把每个 run 步骤的 `env` **明文打印进运行日志**——Secrets 会被打码成 `***`，而 **Variables 不会**。
> 公开仓库的 Actions 日志**任何人可见**（`https://github.com/<用户名>/<仓库>/actions/runs/<运行号>`），
> 把关键词和作者名放进 Variables 再注入 `env`，等于把它们公开贴在日志里。
> 所以本项目把这些值放在 **Secrets**（自动打码），workflow 里也只写 `${{ secrets.FILTER_KEYWORDS }}` 这样的引用。
>
> 顺带一提：GitHub 的 job token（`GITHUB_TOKEN`）即使给了 `actions: read` 也**读不了**仓库 Variables（实测 403），
> 所以「运行时用 API 偷偷读 Variables」这条路是走不通的 —— 放 Secrets 是唯一的干净做法。
>
> 想改关键词时：到 Secrets 页面点该名称 → **Update**，贴上新的值即可（Secret 创建后无法回看原值，这是 GitHub 的设计）。

`FILTER_AUTHOR_CATEGORIES` 建议**留空**：arXiv 上同一位作者可能同时出现在多个分区（例如微分几何 `math.DG`、度量几何 `math.MG`），限定单一分区会漏掉一部分论文。只有在你确实只想盯某一个分区时才填。

本地调试时也可以写在 `config.json` 的 `filter` 段里（参考 `config.example.json`）。

### 规则说明

- **关键词**：在标题 + 摘要里做**不区分大小写**的子串匹配。写 `Ricci flow` 会匹配「两个词连在一起」的写法；想更宽松就只写单个词（如 `Ricci`）。
  - 注意**词形/搭配差异**：写 `Ricci flow` 匹配不到 `Ricci soliton`（中间少了 `flow`）。这类主题建议写较短的核心词（如 `Ricci`），或同时列几个（`Calabi-Yau,Ricci flow`），命中范围取并集。
- **作者**：不区分大小写、**忽略音标**（写 `Lopez` 也能匹配 `López`），支持只写姓氏（`Yau` 匹配 `Shing-Tung Yau`）。
  - **姓与名的顺序可以颠倒**：写 `Yau Shing-Tung` 能命中 arXiv 上的 `Shing-Tung Yau`（arXiv 一律「名 姓」排列，中文作者的拼音名常被写成反的）。
  - 多词名字要求**每个词都出现**，因此单写一个短姓氏只会命中真正姓这个的人，不会误命中更长的相似姓氏（写 `Zhu` 不会命中 `Zhukov`）。
  - 命中后，提醒里显示的是 **arXiv 上的真实作者名**（如查询 `Yau Shing-Tung` 会显示 `Shing-Tung Yau`），便于核对是哪一位。
- **作者的分区限定**：`FILTER_AUTHOR_CATEGORIES` **只作用于作者条件**。论文**只要属于其中任意一个分区**就参与作者匹配——是「任一即可」，不需要同时满足所有分区。
  - 留空（推荐）= 你抓取的所有分区都参与作者匹配。
  - 填 `math.DG,math.MG` = 只要论文在微分几何**或**度量几何里，就按作者找；关键词条件仍照常在所有分区生效。
  - 注意交叉列出的论文按它挂的**全部**分区判断（例如主分类 `math.DG`、同时挂 `math.NT`，填 `math.NT` 也算命中）。
- **命中太多/太少**：关键词越短命中越多（如 `hyperbolic` 会命中很多几何论文）；建议用较具体的术语。提醒消息每 5 篇一条，自动拆条，不会刷屏。
- **抓取窗口**：命中检测是在当天抓到的论文里做的，不会回顾历史页面。

### 效果示例

微信里会多出这样一条独立提醒：

```
⭐ 关注命中 · 7 篇
关键词 / 作者命中

[2609.36717] Tensile minimal surfaces and thread boundary problems（微分几何）
👥 Romane Boutillier、Laurent Hauswirth、Magdalena Rodríguez
🎯 关键词 minimal surface

[2609.37549] Smoothing polyhedral spaces via Ricci flow（微分几何）
👥 Richard H. Bamler、Esther Cabezas-Rivas
🎯 关键词 Ricci flow
```

网页顶部则会出现「⭐ 关注命中 7 篇（关键词 / 作者），已在下方标星 · 只看命中」，点「只看命中」可以只留命中项。

### 一个完整的配置示例

比如你关注「卡拉比-丘流形」这个方向，同时想盯着某位作者（下面只是示例，请换成你自己的）：

| 放哪里 | 名称 | 填什么 |
|---|---|---|
| Secret | `FILTER_KEYWORDS` | `Calabi-Yau,Ricci flow` |
| Secret | `FILTER_AUTHORS` | `Shing-Tung Yau` |
| Secret | `FILTER_AUTHOR_CATEGORIES` | *（留空 = 不建这个 Secret）* |
| Variable | `FILTER_SCOPE` | `title_abstract` |
| Variable | `FILTER_LOGIC` | `or` |

含义：标题或摘要里出现 `Calabi-Yau`（或 `Ricci flow`），**或者**你抓取的六个分区里任何一篇的作者是 `Shing-Tung Yau`，都会额外提醒一条。

配置是否生效，看这一次 Actions 运行的日志，会打印这两行：

```
      [关注] 命中 1 篇（关键词/作者）
      [关注] 另加 1 条命中提醒消息
```

如果显示 `[关注] 未配置关键词/作者，跳过命中检测`，说明配置没传进脚本——检查三件事：

1. 名称拼写是否完全一致（`FILTER_KEYWORDS` 全大写）；
2. 含个人偏好的三项是否建在 **Secrets**（不是 Variables）；
3. 建完之后**要重新触发一次运行**才会生效（Secrets 改了不会自动重跑）。

### 一个安全检查（建议每次改完做一次）

下载一次真实运行日志，确认里面没有明文关键词/作者：

```bash
# 需要先装 gh 并登录；也可以在 Actions 页面点某次运行 → 右上角 Download log archive
gh run view <运行号> --repo <用户名>/arxiv-daily-wechat --log | grep -i -E "FILTER_KEYWORDS|你的关键词"
```

日志里这几项应该显示成 `FILTER_KEYWORDS: ***`。**只要看到明文，就说明位置放错了**（放成 Variables 了）。

## 六、常见问题

**Q1：微信收到消息但字段显示空白/错位？**
不同模板的字段名可能不同。确保模板内容用的是 `{{first.DATA}}`、`{{keyword1.DATA}}`…`{{remark.DATA}}` 这套命名；如果你自定义了字段名，把对应关系填到 `config.json` 的 `template_fields` 映射里（或改 `main.py` 的 `DEFAULT_TEMPLATE_FIELDS`）。

**Q2：发送报错 `errcode: 40001`？**
access_token 失效会自动重试；持续失败则检查 `WECHAT_APP_ID` / `WECHAT_APP_SECRET` 是否复制完整（appsecret 很长，容易漏字符）。

**Q3：为什么周末收不到论文？**
arXiv 周六、周日不发布新论文，属正常现象；周一早上也会显示"没有新论文"。

**Q4：网页根地址打不开（404）？**
确认仓库 Settings → Pages 的 Source 是「GitHub Actions」，并且工作流日志显示"✅ 推文页面已部署"；部署后等 1 分钟再访问。

**Q5：微信点开消息是空白/打不开网页？**
模板消息需要配置 url 跳转。检查 `PAGE_BASE_URL`（在 `daily.yml` 里）是否等于你的 Pages 地址 `https://<用户名>.github.io/arxiv-daily-wechat`。

**Q6：想换总结语言或模型？**
`DEEPSEEK_MODEL` 换成 `deepseek-reasoner` 等即可；提示词在 `summarizer.py` 的 `SYSTEM_PROMPT` 里改。

**Q7：历史页面怎么保留？**
每天生成的 `daily-YYYY-MM-DD.html` 会提交回仓库（工作流自动完成），网页顶部有"📅 历史速览"入口可回看。

**Q8：早先生成的页面没有作者行，能补吗？**
能。跑一次回填脚本即可（它会用 arXiv API 按论文 id 查作者，然后写回页面文件）：

```bash
python tools/backfill_authors.py            # 处理 pages/ 目录下所有 daily-*.html
python tools/backfill_authors.py 某个目录    # 或指定目录
```

脚本是幂等的：已有作者行的页面会自动跳过，重复跑不会重复插入。补完把 `pages/` 提交回仓库即可。

## 七、隐私与公开说明（重要，请 copy/fork 本项目的同学阅读）

> ⚠️ 这个项目默认是 **Public（公开）仓库 + GitHub Pages 公开网页**，请知悉以下情况：

1. **网页和页面文件是公开的**：每天生成的论文推文页（`pages/daily-*.html`）会由工作流自动提交回仓库，同时部署为公开网页。**任何人都能 clone 仓库或直接访问网页**，看到这些页面。
2. **公开的内容不含隐私**：页面内容 = arXiv 公开论文的标题 + AI 生成的总结与摘要 + arXiv 链接。这些都是全球公开的学术信息，**不包含你的任何个人信息**。
3. **你的密钥绝对安全**：DeepSeek Key、微信测试号 appID/appsecret、openid 全部存放在 GitHub **Secrets** 中（不可见、不随仓库分发），`config.json` 也被 `.gitignore` 排除——**任何方式都不会泄露**。
4. **请勿提交真实密钥**：改代码时不要把真实密钥写进源码或配置文件再 push，一律放到 Secrets。
5. **想彻底不公开怎么办**：
   - 仓库改 **Private**：他人无法 clone，但注意**免费版 GitHub 的 Private 仓库 Pages 网页需要登录才能访问**，会导致微信里点开论文网页打不开（网页推文功能失效）。
   - 去掉工作流里"提交页面回仓库"的步骤（`daily.yml` 中 `git add -f pages/` 那一段）：仓库里不再保留历史页面文件，但 **Pages 网页本身依然公开**（这是 GitHub Pages 的性质），且会失去历史回看功能。
   - 如果你 fork 后想保留历史页面但不想公开源码：可改为仅 `pages/` 目录在公开仓库、代码在私有仓库（自行调整结构）。

## 费用说明

- GitHub Actions：免费（每月 2000 分钟额度，本项目每天跑 1-2 分钟）
- DeepSeek：每天 30-130 篇论文（含 AI 总结与摘要翻译），日均成本约 **0.02-0.05 元**
- 微信公众号测试号：免费，无条数限制
- GitHub Pages：免费

## 参考与致谢

本项目在设计与实现过程中参考了以下社区项目（思路参考，代码为独立编写）：

- [AIForerunner/daily-arXiv-ai-enhanced](https://github.com/AIForerunner/daily-arXiv-ai-enhanced) —— 采用 GitHub Actions + DeepSeek 做 arXiv 每日论文抓取与 AI 总结的思路
- [dw-dengwei/daily-arXiv-ai-enhanced](https://github.com/dw-dengwei/daily-arXiv-ai-enhanced) —— 上述项目所 fork 的原始仓库

感谢这些开源作者的分享。本项目在此基础上改为**微信公众号测试号推送 + GitHub Pages 网页推文**的形态。

## License

本项目使用 [MIT License](LICENSE) 开源，欢迎自由使用、修改和分发。
