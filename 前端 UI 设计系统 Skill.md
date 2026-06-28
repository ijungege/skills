---
name: frontend-ui-design
description: 前端 UI 设计系统 Skill。基于 awesome-design-md 仓库 73 个真实品牌 DESIGN.md 的分析，提炼出 12 种设计原型、37 条设计规律、8 大设计决策模型和完整 DESIGN.md 生成规范。帮助用户精准匹配设计风格并指导 AI Agent 生成视觉一致的高质量 UI。
arguments:
  - name: action
    description: 操作类型 — select（匹配设计风格）, create（生成完整 DESIGN.md）, analyze（分析现有设计并给出建议）, guide（基于 DESIGN.md 指导 AI 生成 UI）
    required: false
  - name: style
    description: 目标设计风格参考或原型名称
    required: false
  - name: industry
    description: 目标行业（developer-tool, saas, fintech, ecommerce, luxury, media, automotive, enterprise, creative, database, crypto, ai-platform）
    required: false
---

# 前端 UI 设计系统

基于对 [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) 仓库中 73 个真实品牌 DESIGN.md 文件的分析。每个 DESIGN.md 都解析了真实网站（Apple、Stripe、Vercel、Shopify 等）的完整视觉语言。本 Skill 将这些分析结果提炼为可复用的设计规律和决策模型。

## 第一部分：设计系统原型（12 种）

经过对 73 个品牌的多维聚类分析，现代 Web 设计可归纳为 12 种底层原型。每种原型定义了色调策略、字体权重哲学、圆角体系、阴影策略和独特签名元素。

### 原型 1: 摄影画廊 (Photography Gallery)

**核心理念**: UI 是展框，产品是展品。界面极度后退，让全幅摄影承载所有视觉重量。

| 维度 | 特征 |
|------|------|
| **代表品牌** | Apple, Nike, SpaceX, Tesla, Airbnb, Pinterest |
| **画布策略** | 白底或黑底全幅 tile 交替，无渐变无装饰边框 |
| **强调色** | 单一，极度克制（Apple `#0066cc`, Nike `#111111`, Tesla `#3E6AE1`） |
| **字体权重** | 500-600 Semibold 标题，绝不超 700 |
| **典型标题字号** | 40-96px，负字间距 (-0.28px 到 -2.4px) |
| **圆角策略** | 双轨制——CTA 用 pill (9999px)，tile 用 0px 全幅直角 |
| **阴影策略** | 零投影或仅产品图单一阴影 (Apple `0 3px 5px 30px rgba(0,0,0,0.22)`) |
| **签名元素** | 全幅产品摄影，alternating light/dark tiles，双 CTA pill 配对 |
| **禁忌** | 渐变背景、卡片阴影、多种按钮颜色、装饰性边框 |

**关键规律**: 这 6 个品牌的共同点是——标题 weight 从未超过 600（Nike 的 96px Futura 除外，用纯黑大写维持力量）。渐变装饰为零。色彩来源是摄影而非 CSS。

### 原型 2: 编辑杂志 (Editorial Magazine)

**核心理念**: 页面像高端印刷杂志。衬线标题、暖米色画布、编辑性文字密度营造"阅读而非扫描"体验。

| 维度 | 特征 |
|------|------|
| **代表品牌** | Claude (Anthropic), Mistral AI, Resend, The Verge, WIRED, Mastercard |
| **画布策略** | 暖米/奶油色 (Claude `#faf9f5`, Resend 纯黑 `#000000`) 替代纯白 |
| **强调色** | 暖调 (Claude 珊瑚 `#cc785c`, Mistral 橙 `#fa520f`) |
| **字体配对** | 衬线展示 + 人文无衬线正文（Claude: Tiempos Headline + StyreneB） |
| **字体权重** | 展示级 300-400 Light/Regular（编辑轻盈感） |
| **圆角策略** | 中等 8-12px，非 pill |
| **阴影策略** | 零或极轻——深度来自画布色 + 照片 |
| **签名元素** | 衬线标题、杂志式大图文章卡片、日落渐变色带 (Mistral)、酸性色彩块 (The Verge) |
| **禁忌** | 粗重无衬线标题、冷灰色画布 |

**关键规律**: 这 6 个品牌用字体的"编辑感"而非颜色的"科技感"建立调性。衬线标题是与 SaaS 竞品最显著的差异信号。权重 400 标题在 64px+ 产生"书本封面"质感。

### 原型 3: 渐变大气 (Gradient Atmosphere)

**核心理念**: 多彩渐变网格是品牌的全部装饰系统，占据页面顶部三分之一。CTA 极度克制，一个页面只出现一个填充按钮。

| 维度 | 特征 |
|------|------|
| **代表品牌** | Stripe, Vercel, Together.ai, Replicate, ElevenLabs, MiniMax |
| **画布策略** | 白色为主，渐变仅 hero 区域 |
| **强调色** | 靛蓝/黑/橙作 CTA，渐变中有 3-5 个色彩停止点 |
| **字体权重** | 300 Light (Stripe) 或 600 Semibold (Vercel)——两种分化 |
| **典型标题字号** | 48-128px，Stripe -1.4px, Vercel -2.4px 负间距 |
| **圆角策略** | 大 pill 按钮 (9999px/100px)，中等 12px 卡片 |
| **阴影策略** | 轻量堆叠阴影 (Vercel 5 级微偏移) 或渐变即深度 (Stripe) |
| **签名元素** | 多彩网格渐变 hero，合成产品 UI mockup 拼贴 |
| **禁忌** | 缩小渐变到色板尺寸、用纯色 hero、增加第二强调色 |

**关键规律**: 渐变网格实现为 SVG/大背景图而非 CSS gradient（有机色块形状）。Vercel 的阴影系统用的是"堆叠微影"（多个 0-2px 偏移 + inset hairline）而非 Material Design 单重重影。

### 原型 4: 开发者终端 (Developer Terminal)

**核心理念**: 全站深色模式。UI 词汇来自代码编辑器、终端和 IDE。等宽字体是品牌嗓音。

| 维度 | 特征 |
|------|------|
| **代表品牌** | Vercel, Warp, Raycast, VoltAgent, Cursor, OpenCode, Sanity, Supabase |
| **画布策略** | 近黑/纯黑 (`#101010`, `#0a0a0a`, `#2b2622`)，部分品牌暖调 |
| **强调色** | 单一 (绿 `#00d992`/翠绿 `#3ecf8e`/橙 `#f54e00`/珊瑚 `#f36458`) |
| **字体配对** | 无衬线展示 + 等宽代码（Geist + Geist Mono, Inter + JetBrains Mono） |
| **字体权重** | 400 Regular 展示标题（Warp `64px@400`, xAI `96px@400`） |
| **圆角策略** | 紧方角——按钮 3-8px，非 pill |
| **阴影策略** | 零或发丝线边框（`1px rgba(255,255,255,0.06)`） |
| **签名元素** | 终端/代码 mockup 卡片，`npx`/`curl` 命令片段，半透明边框 |
| **禁忌** | 白底画布、pill 按钮、大圆角卡片、投影 |

**关键规律**: OpenCode 是极端案例——全站仅用 Berkeley Mono 一种字体，marketing 页即 man page。Warp 用 okLCH 暖棕调 `#2b2622` 而非纯黑，是"开发者阅读模式"的微温感。

### 原型 5: 温暖人文 (Warm Human)

**核心理念**: 暖调画布（从不是纯白），柔和圆角，亲和力优先于科技感。

| 维度 | 特征 |
|------|------|
| **代表品牌** | Notion, PostHog, Zapier, Wise, Mastercard, Cursor, Lovable |
| **画布策略** | 暖奶油 `#f7f4ed` / 鼠尾草 `#e8ebe6` / 暖米 `#fffefb` |
| **强调色** | 暖橙 `#ff4f00` / 青柠绿 `#9fe870` / 紫 `#5645d4` |
| **字体权重** | 400-500 Medium 标题，460 非标权重 (Superhuman) |
| **圆角策略** | 24px 大圆角 (Wise/Mastercard)，12px (Zapier/Notion) |
| **阴影策略** | 轻量——表面色对比即可，少数轻投影 |
| **签名元素** | 手绘吉祥物 (PostHog 刺猬)，轨道圆点 (Mastercard) |
| **禁忌** | 纯白 `#ffffff` 画布、冷灰色 `#f5f5f5` |

**关键规律**: 暖调是区分度最高的信号——在 73 个品牌中仅约 15% 用非白色画布，而正是这 15% 最具识别度。PostHog 的 `#eeefe9` 与 Opencode 的 `#fdfcfc` 仅差几个色度，但前者是有意为之的品牌选择。

### 原型 6: 纯黑剧场 (Black Theater)

**核心理念**: 极致黑底，白色字，零色彩或仅金/红单色点缀。深度来自摄影和留白。

| 维度 | 特征 |
|------|------|
| **代表品牌** | Bugatti, Lamborghini, Ferrari, BMW M, Runway, Resend, Revolut |
| **画布策略** | 纯黑 `#000000` 或近黑 `#181818` |
| **强调色** | 金 `#FFC000` / 红 `#da291c` / 零色彩 |
| **字体权重** | 全大写标题 (Bugatti 400 贯穿, Ferrari 500) |
| **圆角策略** | 0px 全直角——按钮、卡片、容器全锐角 |
| **阴影策略** | 零投影——深度来自表面层级 (`#000`→`#181818`→`#202020`) |
| **签名元素** | 全幅汽车摄影，UPPERCASE 导航，锐角矩形按钮 |
| **禁忌** | 圆角、彩色按钮、白色画布 hero |

**关键规律**: 豪华品牌的设计哲学是"否定的艺术"——Bugatti 没有品牌色（唯一彩色是淡冰蓝链接色 `#c3d9f3`），SpaceX 只有纯黑+白。每拿掉一个元素，品牌就更强一分。

### 原型 7: 信任金融 (Trust & Finance)

**核心理念**: 蓝色系信任色，极简 UI，强调数据可读性和专业严谨。

| 维度 | 特征 |
|------|------|
| **代表品牌** | Stripe, Coinbase, Binance, Kraken, Wise, Mastercard, Revolut |
| **画布策略** | 白底 + 深海军 hero，或深黑全站 |
| **强调色** | 蓝 `#0052ff` / 紫 `#7132f5` / 绿 `#9fe870` |
| **字体权重** | 400-500 Medium 标题，正文字距宽松 |
| **圆角策略** | 分化：Coinbase pill 100px, Wise 24px 大圆角, Binance 6-8px |
| **阴影策略** | 轻量投影或零 |
| **签名元素** | 等宽数字 (tnum)，兑换/汇率卡片，数据表格 |

**关键规律**: Stripe 使用 `tnum` OpenType 特性在金融数据上——每处金额都等宽排版，是品牌的无声金融 DNA 信号。

### 原型 8: 企业系统 (Enterprise System)

**核心理念**: 严谨的设计系统驱动，组件库级一致性，多产品线统一框架。

| 维度 | 特征 |
|------|------|
| **代表品牌** | IBM (Carbon), HashiCorp, HP, MongoDB, ClickHouse, VMware 系 |
| **画布策略** | 白底 + 深灰/海军带交替 |
| **强调色** | 蓝 `#0f62fe` / 黑 / 多产品各自色 (HashiCorp) |
| **字体权重** | IBM: 300 Light 标题（76px/60px 全 300 字重） |
| **圆角策略** | IBM: 0px 全直角 (Carbon 承诺)。HP: 4px 锐角 |
| **阴影策略** | 零或发丝线——IBM 用 2px 聚焦底线代替传统阴影 |
| **签名元素** | 多产品色身份 (HashiCorp), 蓝色 V 形装饰 (HP) |

**关键规律**: IBM 300 Light 在 76px 标题 + 正文 0.16px 正字距是 Carbon 系统的精度美学。HP 的 4px 按钮与 16px 卡片分裂半径体系是消费品+企业的混血。

### 原型 9: 散乱文艺 (Eclectic Creative)

**核心理念**: 非传统几何，大胆色彩块，3D 插画/动画，打破 SaaS 排版常规。

| 维度 | 特征 |
|------|------|
| **代表品牌** | Figma, Clay, Webflow, Miro, Airtable, Spotify |
| **画布策略** | 黑/白画布轮换，大饱和度色彩块插入 |
| **强调色** | 多色系统 (Webflow 5 色，Clay 6 色)，但每个页面仅 1-2 色 |
| **字体权重** | 可变多级权重（Figma 6 档 320-700），Clay 圆角定制字体 |
| **圆角策略** | Figma 50px pill CTA, Clay 24px 大圆角 |
| **签名元素** | 3D 黏土吉祥物 (Clay)，色彩区块便签 (Figma)，白板截图 (Miro) |

### 原型 10: 游戏/娱乐 (Gaming & Entertainment)

**核心理念**: 沉浸式，大对比度，视频和动态为主，UI 跟随主机/平台美学。

| 维度 | 特征 |
|------|------|
| **代表品牌** | PlayStation, Nintendo 2001, Spotify, ElevenLabs |
| **画布策略** | 深色为主导，强色彩分段 |
| **强调色** | PlayStation 蓝 `#0070d1` + 电商橙 `#d53b00` |
| **字体权重** | PlayStation 300 Light 标题（游戏品牌罕见），Nintendo 全 Arial Black |
| **圆角策略** | PlayStation 全 pill CTA，Nintendo 锐角切角 |
| **签名元素** | 金色渐变 (PS Plus)，Y2K 斜面金属板 (Nintendo) |

### 原型 11: 反设计 (Anti-Design)

**核心理念**: 刻意反对主流 SaaS 设计规范，以"不像一个网站"为正交信号。

| 维度 | 特征 |
|------|------|
| **代表品牌** | OpenCode, Ollama, Dell 1996, Nintendo 2001, SpaceX |
| **画布策略** | 极端极简（Ollama: 纯白 720px 窄列，零装饰） |
| **强调色** | 零品牌色 (SpaceX/Ollama)，或单色等宽 (OpenCode) |
| **字体策略** | 全站仅等宽 (OpenCode Berkeley Mono) 或 SF Pro Rounded (Ollama) |
| **圆角策略** | 全 pill (Ollama) 或全直角 (SpaceX) |
| **签名元素** | ASCII 像素标识、curl 安装命令即 Hero、手绘羊驼吉祥物 |
| **关键洞察** | "页面是 README"——Ollama 的整个 landing page 排版就是一个 Markdown 文档 |

### 原型 12: 零售目录 (Retail Catalog)

**核心理念**: 产品 SKU 展示优先，摄影为主的商品卡片网格，促销标记和价格信号。

| 维度 | 特征 |
|------|------|
| **代表品牌** | Meta, Shopify, Starbucks, Nike, Airbnb, HP |
| **画布策略** | 白/奶油底色，摄影优先 |
| **强调色** | 绿 `#006241` / 黑 / 蓝 `#0064E0`，红色仅促销标记 |
| **圆角策略** | 32px+ 大圆角 (Meta)，pill 药丸按钮 (Shopify) |
| **阴影策略** | 轻量——星巴克耳语级叠影 `0 0 0.5px rgba(0,0,0,0.14)` |
| **签名元素** | 产品网格卡片，价格标签，双 CTA 体系（营销+购买） |

---

## 第二部分：37 条跨品牌设计规律

### 色调与色彩规律

**规律 1: 单色强调律** — 73 个品牌中 58 个 (79%) 使用单一品牌色作为 UI 中的唯一彩色事件。多色系统通常仅用于产品分类标签（HashiCorp 每产品一色）或数据可视化（Notion 粉彩色谱），而主 CTA 始终是单一颜色。

**规律 2: 暖色非白律** — 使用非纯白画布的品牌（`#faf9f5`, `#f7f4ed`, `#eeefe9`, `#fdfcfc`）区分度显著高于纯白品牌。暖调画布 1-3% 的色偏在感知上产生"有温度的纸"质感。

**规律 3: 暗色不纯黑律** — 深色系品牌极少使用 `#000000`。常用近黑：`#0a0a0a` (xAI), `#101010` (VoltAgent), `#181818` (Ferrari), `#2b2622` (Warp-暖棕), `#150f23` (Sentry-深紫)。Bugatti/Lamborghini/SpaceX 用纯黑是少数例外（且与品牌极简定位一致）。

**规律 4: 文字不纯黑律** — 浅色画布上正文从不使用 `#000000`。Apple 用 `#1d1d1f`，Vercel 用 `#171717`，Supabase 用 `#171717`，IBM 用 `#161616`。几乎所有品牌选用 #111-1d 区间的近黑色。

**规律 5: 强调色稀缺律** — CTA 按钮数量和页面区域数呈反比——英雄区 1 个 CTA 最佳，2 个可接受，3 个稀释品牌。Stripe/Apple 每视觉带仅 1 个填充按钮。

### 字体规律

**规律 6: 负字间距律** — 73 个品牌中 67 个 (92%) 在展示级标题使用负 letter-spacing。值范围从 -0.28px (Apple 56px) 到 -5.5px (Framer 110px)。规则：字号越大，负间距越大。

**规律 7: 权重 500 缺席律** — 多家品牌刻意跳过了 weight 500。Apple 用 300/400/600/700（500 缺席），BMW 用 300/400/700（500 缺席）。Weight 500 被视为"不伦不类"的妥协值。

**规律 8: 等宽技术信号律** — 71% 的开发者工具品牌使用等宽字体作为技术标签/眉毛/代码块的嗓音。单独一行的 `Geist Mono 12px 大写 +1.4px tracking` 已成为开发者工具的设计"制服"。

**规律 9: 三家族分立律** — 高设计成熟度的品牌通常使用 3 种字体家族：Display（展示）、Text（正文/UI）、Mono（代码/标签）。如 Bugatti (Display + Text衬线 + Monospace)、Resend (Domaine Display衬线 + ABC Favorit + Geist Mono)、Cohere (CohereText + Unica77 + CohereMono)。

**规律 10: 专有字体律** — 89% 的被分析品牌使用自定义/专有字体（SF Pro, Sohne, Circular, Geist, UberMove 等）。开源替代需要权衡：Inter 是最通用的替代（55% 品牌提及），Inter 需启用 `ss01`/`ss03` 风格集 + 微调 letter-spacing 才能接近品牌特征。

### 圆角规律

**规律 11: 双轨圆角律** — 76% 的品牌在按钮和卡片上使用不同的圆角值。最常见的组合是：按钮 pill (9999px) + 卡片 8-12px (Apple, Stripe, Airbnb, Shopify)。方角按钮 (0-6px) + 卡片 12px 的组合也常见 (Supabase, IBM, Tesla)。

**规律 12: 豪华锐角律** — 7 个豪华/汽车品牌中，5 个使用 0px 全直角按钮（Bugatti, Ferrari, Lamborghini, BMW, BMW M）。锐角=精密工程感的强信号。例外是 Aston Martin 系（未分析）和 Renault (2px 锐角)。

**规律 13: Pill 主导律** — Pill (9999px) 按钮占据被分析品牌的 45%。其中，营销级 CTA 多用 100-9999px pill，应用内/导航级按钮多用 4-8px 方角。两者共存于同一系统 (Vercel: nav 6px + marketing 100px)。

**规律 14: 圆角层级律** — 品牌通常定义 5-8 个圆角令牌：`none(0) → xs(2-4) → sm(6) → md(8) → lg(12-16) → xl(20-32) → pill(9999)`。The Verge 有 8 个层级，是最多的；SpaceX 仅 3 个。

### 阴影/深度规律

**规律 15: 零投影趋势律** — 约 38% 的品牌完全不使用 box-shadow。深度通过颜色块交替 (Apple, Ferrari, Nike, PostHog, Tesla, SpaceX, Runway, OpenCode)、发丝线边框 (Supabase, VoltAgent)、或半透明边框 (Resend, xAI) 实现。

**规律 16: 堆叠影律** — 使用阴影的品牌中，Vercel 和 Webflow 采用"堆叠微影"——3-5 层微小偏移叠加（`0px 1px 1px #00000005, 0px 2px 2px #0000000a, ...`），而非单层大模糊阴影。效果更接近自然光，不似 Material Design。

**规律 17: 内凹边框律** — 卡片边框常用 `inset 0 0 0 1px rgba(0,0,0,0.08)` 或更透明的变体。配合堆叠阴影，使卡片"坐在页面上"。

### 布局规律

**规律 18: 色彩分段律** — 约 55% 的品牌使用全幅色块交替（白→浅灰→深→白...）作为节段分割，完全不用 `<hr>` 或装饰分隔线。色彩本身即分隔符。

**规律 19: Section 间距律** — Marketing 页 section 的垂直 padding 集中在 64-96px。豪华品牌偏大 (Bugatti 120px)，开发者工具偏小 (Ollama 88px)。

**规律 20: 产品即装饰律** — 约 35% 的品牌把真实产品 UI 截图/合成 mockup 作为营销页的视觉装饰（Supabase, Vercel, Expo, PostHog, ClickHouse, Cursor, Intercom, Raycast, Lovable），无需插画师。这是"秀出产品"哲学的视觉表达。

### 按钮规律

**规律 21: 双 CTA 配对律** — 主要 CTA (填充) + 次要 CTA (透明或描边) 是标准配对。Apple 双蓝色 pill ("了解更多"+"购买")，Stripe "Start now"+"Contact sales"。永远不同时出现 3 个 CTA。

**规律 22: Ghost 按钮律** — 深色背景上的按钮通常用"幽灵"样式（透明+1px 描边）而非色彩填充。SpaceX 在营销页只有一个白色幽灵描边 pill。

**规律 23: 全大写按钮律** — 约 20% 品牌对按钮文字使用全大写 + 正字距（BMW, Sentry, Bugatti, SpaceX, Shopify, Lamborghini）。大写按钮是"精确、工程、权威"信号。

### 深色/浅色模式规律

**规律 24: 双极性律** — 约 35% 品牌同时使用深色和浅色画布（Stripe, Vercel, Revolut, Shopify, Binance, Playstation, Superhuman, Notion, Slack, Mistral AI）。方式有两种：深色 Hero → 浅色正文（最常见），或深色主题贯穿 + 白色定价/文档面。

**规律 25: 深色不暗律** — 深色品牌的卡片/表面阶梯非常微妙——前景（画布）和卡片之间仅差 3-5% 亮度。ClickHouse: `#0a0a0a` 画布 vs `#1a1a1a` 卡片。Warp: `#2b2622` 画布 vs `#383330` 卡片。这种微差是"工程级"面板的视觉信号。

### 导航规律

**规律 26: 超薄导航律** — Apple 全局导航仅 44px 高，纯黑。Vercel 64px。导航高度与品牌极简程度负相关——越简越薄。

**规律 27: 导航双 CTAs 律** — 大多数品牌导航栏右侧是 2 个 CTA："登录" + "开始"（或等价的"Sign In"+"Get Started"）。第一个是 ghost/描边，第二个是填充。三 CTA 导航罕见 (Vercel 有 "Ask AI"+"Log In"+"Sign Up")。

### 排版规律

**规律 28: 超大标题律** — 16 个品牌使用 ≥96px Hero 标题（Cohere 96px, Replicate 128px, Vodafone 144px, Wise 126px, Shopify 96px, xAI 96px, Nike 96px, The Verge 107px）。超大标题配极紧行高 (0.79-1.0) 是"宣告"而非"说明"的排版姿态。

**规律 29: 句子首字母大写律** — 约 30% 品牌使用 Sentence case 而非 Title Case 作为标题格式，包括 Apple、Vercel、xAI。Vercel 标题还以句号结尾 ("Build and deploy on the AI Cloud.")——句号是品牌嗓音。

**规律 30: 正文 16-18px 律** — 97% 的品牌正文字号落在 16-18px 区间。Apple 的 17px 与 Stripe 的 15px 是两端极值。

### 特殊元素规律

**规律 31: 渐变色不可微缩律** — 多彩渐变网格仅用于 hero 级尺寸（Stripe, Vercel, Replicate, MiniMax）。绝不能缩小到色板或图标尺寸。Vercel 的 3 对渐变（Develop/Preview/Ship）是一个整体对象，不可拆分。

**规律 32: 产品图片阴影律** — Apple 的设计系统中，唯一的阴影不是给 UI 元素，而是给产品渲染图——模拟产品"放在桌面上"的物理重量。

**规律 33: 关键词高亮律** — Sentry 和 PostHog 在标题中用品牌色高亮包裹关键词（石灰/黄色），仿佛开发者在终端中标注文字。

**规律 34: 吉祥物律** — PostHog（刺猬）、Ollama（羊驼）、Sentry（太空人/怪物/锥筒贴纸）、Clay（3D 黏土角色）——手绘/3D 吉祥物是打破 SaaS 冰冷感的最高效武器。

**规律 35: 代码即插画律** — ClickHouse、Supabase、VoltAgent、Warp、Resend、OpenCode——开发者工具品牌用真实代码块/TUI mockup 作为营销插画，建立"这是给开发者看的"信号。

**规律 36: 引号/括号图标律** — OpenCode 用 `[+]`/`[-]`/`[x]` 代替项目符号。Mastercard 用手绘感橙色弧线连接圆形肖像。Vodafone 用引号红色圆形 orb 锚定 hero。这些"非标准"视觉锚点是品牌识别的密码。

**规律 37: 微交互动画律** — Apple 全站按钮按下态统一 `transform: scale(0.95)`。Starbucks 相同。这 0.05 的缩放是品牌的微交互签名。

---

## 第三部分：8 大设计决策模型

### 决策 1: 画布色选择

```
你的产品更像是"工具"还是"体验"?
├── 工具 (开发者/企业使用)
│   ├── 需要展示代码? → 深色终端原型 (Warp, VoltAgent, Sanity)
│   └── 文档/知识型? → 暖调白画布 (PostHog, OpenCode, Mintlify)
├── 体验 (消费者/品牌感知)
│   ├── 高端/奢侈? → 纯黑剧场原型 (Bugatti, Ferrari, Lamborghini)
│   ├── 温暖/人文? → 暖调画布 (Claude, Zapier, Wise, Mastercard)
│   └── 大众/现代? → 纯白画布 (Apple, Airbnb, Notion)
└── 混合 (SaaS + 品牌)
    └── 双极性切换 (Stripe, Vercel, Linear, Revolut)
```

### 决策 2: 品牌色数量

```
你的品牌有几个需要传达的情绪?
├── 1 个 → 单色强调 (79% 品牌的策略)
│   颜色 = 品牌识别。选 1 个，坚持用。
├── 2-3 个 → 主色 + 语义色 (成功/错误/警告)
│   需要仪表盘/交易/表单验证的场合
└── 5+ 个 → 多产品色 (HashiCorp) 或类别色 (Webflow)
    每色 = 一个产品/类别。绝不用于主 CTA。
```

### 决策 3: 字体权重哲学

```
你的品牌调性是?
├── 轻盈编辑感 → 300 Light 展示标题 (Stripe, IBM, PlayStation, ElevenLabs)
├── 精准工程感 → 500 Medium 展示标题 (Supabase, Linear, Lovable)
├── 有力品牌感 → 600 Semibold 展示标题 (Apple, Vercel, Notion, PostHog)
├── 权威宣告感 → 700+ Bold 展示标题 (Nike, BMW M, Vodafone, Wise 900)
└── 极致克制 → 400 贯穿 (Bugatti, OpenCode, xAI, Warp)
```

### 决策 4: 圆角哲学

```
你的产品是?
├── 消费者/友好 → Pill 按钮 (9999px) + 12-24px 卡片
│   代表: Apple, Stripe, Airbnb, Shopify, Wise (24px), Mastercard (40px)
├── 专业/工具 → 8-12px 统一圆角
│   代表: Linear, Notion, Verbel (卡片), Resend, Zapier (12px)
├── 技术/精准 → 4-6px 方角按钮
│   代表: Supabase (6px), Vercel-nav (6px), VoltAgent (6px)
├── 工程/精密 → 0-4px 锐角
│   代表: Tesla (4px), NVIDIA (2px), HP (4px)
└── 豪华/奢侈 → 0px 全直角
    代表: Bugatti, Ferrari, Lamborghini, BMW, WIRED
```

### 决策 5: 阴影/深度策略

```
你的设计需要怎样的"空间感"?
├── 纯平面 → 色彩块切换 = 深度 (Apple, Nike, Runway, SpaceX)
│   规则: 零投影。色彩分段即层次。
├── 轻微抬升 → 发丝线边框 + 单微影
│   规则: 1px hairline + 0 1px 3px rgba(0,0,0,0.06)
│   代表: Supabase, Coinbase, IBM
├── 堆叠自然影 → 多微偏移叠加 + inset hairline
│   规则: 3-5 层微影 + inset 1px 边框
│   代表: Vercel, Webflow
├── 氛围深度 → 渐变/摄影本身 = 深度
│   规则: 不用 box-shadow，用背景渐变或摄影景深
│   代表: Stripe, Replicate, ElevenLabs
└── 重投影 → 单层大偏移阴影
    规则: 0 8px 24px rgba(0,0,0,0.12)
    代表: Spotify, Shopify (深色面), 一些移动端 app shell
```

### 决策 6: 导航风格

```
导航栏 = "穿什么出门":
├── 超薄纯黑帽 (Apple: 44px) → 极简品牌
├── 毛玻璃悬浮 (Apple 子导航, Vercel) → 现代 SaaS
├── 深色全高帽 (Stripe, Supabase: 64px) → 标准 SaaS
├── 透明幽灵帽 (SpaceX, Bugatti) → 摄影优先
└── 暗色命令栏 (Warp, Raycast) → 产品即导航
```

### 决策 7: Hero 区策略

```
首页第一屏怎么设计?
├── 产品摄影满版 (Apple, Nike, Tesla, Airbnb)
│   规则: 全视口摄影 + 4-8 个词标题 + 1-2 个 CTA pill
├── 渐变大气 + 产品 mockup (Stripe, Vercel, Replicate)
│   规则: 多彩渐变背景 + 居中标题 + 1 个黑 CTA + 代码/产品截图
├── 深色沉浸 + 终端/代码 (Warp, VoltAgent, Sanity)
│   规则: 纯黑背景 + 大标题 + curl/npx 示范命令 + 深色 CTA
├── 编辑杂志大图 (Claude, Mistral AI, Resend)
│   规则: 大图/摄影 + 衬线标题 + 1 个暖色 CTA
├── 彩色卡片入口 (Webflow, Miro, Clay)
│   规则: 多色彩卡片网格 = 产品分类入口
└── 反设计零装饰 (Ollama, OpenCode)
    规则: 纯白/纯黑 + 居中标题 = 完整页面
```

### 决策 8: 字体配对策略

```
你的品牌需要几副"嗓音"?
├── 单一家族 (绝大多数品牌)
│   一字体多权重覆盖全部角色。代表: Apple (SF Pro), Vercel (Geist), Stripe (Sohne)
│   实现: 权重400正文 + 权重600标题 + 等宽变体代码
├── 双家族 (约 25% 品牌)
│   衬线标题 + 无衬线正文 = 编辑感 (Claude, Resend, Wise, Mistral AI)
│   定制 Display + Inter 正文 = 品牌识别 + 可读性 (Replicate, Lovable, Zapier)
│   人文 + 几何混搭 (The Verge: Manuka + PolySans + FK Roman)
└── 三家族 (高设计成熟度)
    展示 + 正文 + 等宽。代表: Bugatti, Resend, Cohere, WIRED, The Verge
```

---

## 第四部分：完整 DESIGN.md 生成规范

### 4.1 YAML Frontmatter 完整模板

```yaml
---
version: alpha
name: {项目名}-design-analysis
description: {一句话概括设计语言——包含画布策略、色彩哲学、字体特征}

colors:
  # ── Brand & Accent ──
  primary: "#hex"              # 主 CTA 色，每页仅出现 1-2 次
  primary-deep: "#hex"         # 按下/悬停加深
  primary-soft: "#hex"         # 浅色背景变体 (badge/tag 背景)
  # ── Surface ──
  canvas: "#hex"               # 默认画布背景
  canvas-soft: "#hex"          # 次级表面 (3-8% 深于 canvas)
  canvas-elevated: "#hex"      # 卡片/模态表面 (如需)
  # ── Text ──
  ink: "#hex"                  # 正文 (#111-1d, 绝不 #000)
  ink-secondary: "#hex"        # 辅助文字
  ink-mute: "#hex"             # 三级文字/占位符
  ink-faint: "#hex"            # 禁用态
  on-primary: "#hex"           # 主色上的文字 (白/近黑)
  # ── Borders ──
  hairline: "#hex"             # 分割线/卡片边框
  hairline-strong: "#hex"      # 强调边框
  # ── Semantic ──
  success: "#hex"
  error: "#hex"
  warning: "#hex"
  # ── Gradient (可选) ──
  gradient-start: "#hex"
  gradient-mid: "#hex"
  gradient-end: "#hex"
  # ── Accent Colors (可选, 多产品/多彩品牌) ──
  accent-1: "#hex"
  accent-2: "#hex"

typography:
  # 展示级 (28-144px, 负字间距)
  display-xxl:
    fontFamily: "{display字体}, {fallback}, sans-serif"
    fontSize: {56-144}px
    fontWeight: {300-700}
    lineHeight: {0.79-1.15}
    letterSpacing: {-5.5 到 -0.28}px
    fontFeature: "{OpenType特性}"  # 可选: ss01, tnum
  display-xl:
    fontFamily: "..."
    fontSize: 48-64px
    fontWeight: 500-600
    lineHeight: 1.07-1.12
    letterSpacing: -0.96 到 -2.4px
  display-lg:
    fontFamily: "..."
    fontSize: 32-40px
    fontWeight: 500-600
    lineHeight: 1.1-1.15
    letterSpacing: -0.64 到 -1.28px
  display-md:
    fontFamily: "..."
    fontSize: 24-28px
    fontWeight: 500-600
    lineHeight: 1.12-1.2
    letterSpacing: -0.42 到 -0.96px

  # 标题级 (18-24px)
  heading-lg:
    fontFamily: "{UI字体}, {fallback}, sans-serif"
    fontSize: 20-22px
    fontWeight: 500-600
    lineHeight: 1.2-1.4
    letterSpacing: 0 到 -0.22px
  heading-md:
    fontFamily: "..."
    fontSize: 18-20px
    fontWeight: 500-600
    lineHeight: 1.4
    letterSpacing: 0

  # 正文级 (13-18px)
  body-lg:
    fontFamily: "..."
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.5-1.55
    letterSpacing: 0
  body-md:
    fontFamily: "..."
    fontSize: 16px          # 正态正文 (Apple 17px, Stripe 15px)
    fontWeight: 400
    lineHeight: 1.4-1.5
    letterSpacing: 0
  body-sm:
    fontFamily: "..."
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0

  # 按钮
  button-lg:
    fontFamily: "{UI字体}, {fallback}, sans-serif"
    fontSize: 16-18px
    fontWeight: 400-600
    lineHeight: 1.0
    letterSpacing: 0
  button-md:
    fontFamily: "..."
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.0
    letterSpacing: 0

  # 辅助级
  caption:
    fontFamily: "..."
    fontSize: 12-13px
    fontWeight: 400
    lineHeight: 1.45
    letterSpacing: 0
  micro:
    fontFamily: "..."
    fontSize: 10-12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0

  # 代码级
  code:
    fontFamily: "{等宽字体}, monospace"
    fontSize: 13-14px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0
  caption-mono:
    fontFamily: "{等宽字体}, monospace"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0 到 1.4px  # 正字距 = "技术标签"信号

rounded:
  none: 0px
  xs: 2-4px
  sm: 4-6px
  md: 8-10px
  lg: 12-16px
  xl: 16-32px
  pill: 9999px     # 或 50-100px (半 pill)
  full: 9999px     # 圆形元素(头像/图标按钮)

spacing:
  xxs: 2px
  xs: 4px
  sm: 8px
  md: 12-16px
  lg: 16-24px
  xl: 24-32px
  2xl: 32-48px
  3xl: 48-64px
  4xl: 64-80px
  section: 64-128px

components:
  # 必须覆盖 default + pressed 两种状态
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: 8px 16px
  button-primary-pressed:
    backgroundColor: "{colors.primary-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button-md}"
    rounded: "{rounded.pill}"
    padding: 8px 16px
  # ... 完整组件定义
---
```

### 4.2 Body/Markdown 标准结构

#### 第一节: Overview

必须包含的内容：
1. **一句话概括** —— 用一个比喻描述设计语言（"博物馆展廊"、"编辑杂志"、"开发者终端"）
2. **Key Characteristics** (5-7 条) —— 每条都是可操作的设计决策，用 Token 语言书写
3. **画布策略说明** —— 是否有浅色/深色双轨？是否有浅灰交替？

示例（Apple 风格）:
```
Apple 的网页设计是"摄影优先的博物馆展廊"——全幅产品摄影，UI 完全后退。
Key Characteristics:
- 单蓝色 Action Blue (#0066cc) 承载所有交互，无第二品牌色
- 全幅 tile 交替 (白→深灰→羊皮纸)，色彩变化即是分隔符
- 唯一的阴影是产品渲染图下方的软投影像体重量
- SF Pro Display 600 标题 + SF Pro Text 400 正文，Weight 500 被刻意缺席
- 双蓝色 pill CTA ("了解更多"+"购买") 是品牌动作信号
```

#### 第二节: Colors

按 5 个子层次组织：
1. **Brand & Accent** — 品牌色（1-2 个），CTA 色，梯度变体
2. **Surface** — 画布色，卡片色，模态色（3-5 个阶梯）
3. **Text** — 正文色，辅助色，禁用色（4-6 个阶梯）
4. **Borders & Hairlines** — 边框色，分割线（2-3 个）
5. **Semantic** — 成功/错误/警告（3-5 个）
6. **Brand Gradient** — 如有渐变，定义停止点

#### 第三节: Typography

1. **Font Family** — 主字体+备用栈+等宽字体+开源替代方案
2. **Hierarchy Table** — 完整 Token | Size | Weight | LineHeight | LetterSpacing | Use 表
3. **Principles** — 4-6 条字体设计原则（如 Apple 的"负字间距仅标题、正文 17px 非 16px"）
4. **Font Substitutes** — 专有字体的开源替代及微调参数

#### 第四节: Layout

1. **Spacing Scale** — 基础单位和所有 Token
2. **Grid & Container** — 最大宽度，响应式列数，Card 间距
3. **Whitespace Philosophy** — 留白原则

#### 第五节: Elevation & Depth

层级表 (Level 0-5) 定义：Flat → Hairline → Subtle → Float → Modal，每层精确的 box-shadow + border 组合。

**重点**: 声明"深度来自什么"——阴影？色彩交替？摄影？渐变？还是多种组合。

#### 第六节: Shapes

1. **Border Radius Scale** — 每个 Token 值和用途
2. **Photography/Image Geometry** — 图片比例、圆角、是否有阴影

#### 第七节: Components

最少覆盖以下组件模板：

```
Buttons: primary, secondary, ghost, icon-circular (含 pressed 态)
Cards: feature, pricing, pricing-featured, dashboard-mockup
Inputs: text-input (含 focus 态)
Navigation: nav-bar, nav-link, nav-cta (含 layout 描述)
Layout: hero-band, footer, logo-strip
Misc: badge, tag, link-inline, code-block
```

每个组件的 YAML 定义必须引用 `{colors.xxx}`, `{typography.xxx}`, `{rounded.xxx}`, `{spacing.xxx}` 令牌。

#### 第八节: Do's and Don'ts

- **Do** (5-8 条): 强制遵守的设计规则，每条引用 Token
- **Don't** (5-8 条): 常见的破坏品牌一致性的反模式

#### 第九节: Responsive Behavior

1. **Breakpoints Table** (含 pixel 断点和关键变化)
2. **Touch Targets** (最小 44x44px 移动端 CTA)
3. **Collapsing Strategy** (每个组件的移动端行为)
4. **Image Behavior** (srcset, art direction, lazy loading)

#### 第十节: Iteration Guide

为后续维护 DESIGN.md 的开发者提供 5-7 条迭代原则。

---

## 第五部分：行业设计模板速查

### 开发者工具 (Developer Tool)
```
原型: 开发者终端 或 渐变大气
画布: #0a0a0a 或 #fafafa
品牌色: 绿 #00d992 / 翠绿 #3ecf8e / 蓝 #0070f3
字体展示: 400-600, 负字距 -0.5 到 -2.4px
字体正文: Inter 或 Geist, 16px
代码字体: JetBrains Mono / Geist Mono, 13px
CTA 圆角: 6px 方角或 pill
卡片圆角: 8-12px
阴影: 零或发丝线边框
签名: 终端 mockup, npx/curl 命令, 半透明边框
参考: Vercel, Warp, VoltAgent, Supabase, Raycast
```

### SaaS/API 平台
```
原型: 渐变大气 或 温暖人文
画布: #ffffff + 渐变 hero
品牌色: 靛蓝 #533afd / 紫 #7928ca / 橙 #ff4f00
字体展示: 300 (编辑感) 或 500-600
字体正文: Inter/Sohne, 15-16px
代码字体: JetBrains Mono / Source Code Pro
CTA 圆角: 9999px pill
卡片圆角: 12px
阴影: 轻量堆叠或渐变代深度
签名: 多彩渐变 hero, 产品 UI mockup 拼贴
参考: Stripe, Vercel, Linear, Zapier
```

### 金融科技 (Fintech)
```
原型: 信任金融
画布: #ffffff + 深海军 hero, 或深黑全站
品牌色: 蓝 #0052ff / 绿 #9fe870 / 紫 #494fdf
字体展示: 400-500
字体正文: 16px + tnum (等宽数字)
CTA 圆角: pill (Coinbase 100px) 或 24px (Wise)
卡片圆角: 12-24px
阴影: 轻量或无
签名: 等宽数字排版, 汇率/兑换交互卡片, 数据表
参考: Stripe, Coinbase, Wise, Revolut, Kraken
```

### 电商/零售 (Ecommerce)
```
原型: 零售目录 或 摄影画廊
画布: #ffffff / #fbfbf5 (暖米)
品牌色: 黑 #000000 / 绿 #006241 / 蓝 #0064E0
字体展示: 500-700 (Starbucks SoDoSans, Meta Optimistic)
字体正文: 16px
CTA 圆角: 50px pill (Starbucks) 或 100px (Meta)
卡片圆角: 12-32px
阴影: 耳语级叠影 (Starbucks) 或轻量 (Shopify)
签名: 产品网格, 价格标签, 购买/营销双 CTA, 摄影商品卡
参考: Shopify, Meta, Starbucks, Nike, Airbnb
```

### 企业/基础设施 (Enterprise)
```
原型: 企业系统
画布: #ffffff + 浅灰带交替
品牌色: 蓝 #0f62fe (IBM) / 黑 / 多产品色 (HashiCorp)
字体展示: 300 Light (IBM) 或 600
字体正文: 16px, 正字距 (IBM 0.16px)
CTA 圆角: 0-4px 锐角
卡片圆角: 0-12px
阴影: 零——2px 底线聚焦 (IBM) 或发丝线边框
签名: 设计系统驱动, 多产品色, 精准企业排版
参考: IBM, HashiCorp, HP, MongoDB
```

### 豪华/汽车 (Luxury/Automotive)
```
原型: 纯黑剧场
画布: #000000 或 #181818
品牌色: 红 #da291c / 金 #FFC000 / 零色彩
字体展示: 500-700, 全大写, 正字距
字体正文: 400, 全大写或正常
CTA 圆角: 0px 全直角
卡片圆角: 0px
阴影: 零
签名: 全幅电影级汽车摄影, 锐角按钮, UPPERCASE 导航
参考: Ferrari, Lamborghini, Bugatti, BMW, Tesla
```

### 媒体/内容 (Media/Content)
```
原型: 编辑杂志 或 散乱文艺
画布: #131313 (The Verge) / #ffffff (WIRED)
品牌色: 酸性绿 #3cffd0 + 紫外光 #5200ff / 纯黑
字体展示: 高对比衬线 (WIRED) 或 900 重工业体 (The Verge 107px)
字体正文: 衬线 (WIRED BreveText) 或无衬线 (The Verge PolySans)
CTA 圆角: 0px (WIRED) 或 24-40px (The Verge)
卡片圆角: 0-24px
阴影: 零
签名: 故事卡片, 时间线, 大写标签, 酸性色彩块
参考: The Verge, WIRED, Resend (开发者版杂志)
```

### AI/ML 平台
```
原型: 编辑杂志 或 反设计
画布: 暖米 (Claude #faf9f5) 或 纯黑 (xAI #0a0a0a) 或 奶油 (OpenCode #fdfcfc)
品牌色: 珊瑚 #cc785c / 橙 #fa520f / 热橙 #ea2804
字体展示: 衬线 400 (Claude) 或 无衬线 400 (xAI, 96px), Berkeley Mono 等宽 (OpenCode)
字体正文: 400 无衬线
CTA 圆角: 8-12px (Claude/Mistral) 或 9999px pill (xAI) 或 4px (OpenCode)
卡片圆角: 12-24px
阴影: 零或氛围渐变
签名: 日落渐变带 (Mistral), 代码 mockup, 径向星标 (Claude), ASCII 标识 (OpenCode)
参考: Claude, Mistral AI, Replicate, OpenCode, xAI
```

---

## 第六部分：执行流程

### 步骤 1: 诊断项目

向用户了解以下信息（每次最多 3 个问题）：
1. **产品类型** —— 开发者工具? SaaS? 电商? 品牌站? 内容/媒体?
2. **目标用户** —— 开发者? 企业? 消费者?
3. **品牌调性偏好** —— 极简? 温暖? 高端? 科技? 清新?

### 步骤 2: 匹配原型

根据项目特征从 12 种设计原型中推荐 1-2 个最匹配的原型，并解释匹配理由。

### 步骤 3: 选择参考品牌

从推荐原型的代表性品牌中选择 1-2 个作为 DESIGN.md 参考，获取其完整 DESIGN.md 文件作为模板基础。

### 步骤 4: 生成 DESIGN.md

按照第四部分的完整规范生成项目专属的 DESIGN.md。所有令牌须使用 `{colors.xxx}` 等引用格式，详细描述每个设计决策的理由。

### 步骤 5: 指导 AI 使用

向用户交付 DESIGN.md 时说明：
1. 将文件放入项目根目录 `/project-root/DESIGN.md`
2. 向 AI Agent 发出指令时引用令牌：`使用 {colors.primary} 作为 CTA 颜色`
3. 关键指令模式见下方

### AI 指令模式参考

```
# 页面生成
根据项目根目录下的 DESIGN.md，帮我构建一个 [页面描述]。
确保所有颜色从 {colors.xxx}、字体从 {typography.xxx}、
圆角从 {rounded.xxx}、间距从 {spacing.xxx} 令牌引用。

# 组件生成
根据 DESIGN.md 中的 {components.button-primary} 定义
生成一个 CTA 按钮。背景 {colors.primary}，字体
{typography.button-md}，圆角 {rounded.pill}，
内边距 {spacing.sm} {spacing.lg}。

# Hero 区生成
参考 DESIGN.md 的 Hero Section 设计——{colors.canvas}
画布 + {typography.display-xxl} 标题 + 1 个
{components.button-primary} CTA。标题负字间距 -1.4px。
```

## 执行要求

1. 所有颜色/字体/圆角/间距必须通过 `{xxx.yyy}` 令牌引用，禁止内联 hex/pixel 值
2. 组件定义必须包含 default + pressed 两种状态
3. 字体层级至少覆盖 display-lg/md, heading, body-lg/md/sm, button, caption, code 共 9-13 个角色
4. Do's and Don'ts 每条约 1 行，引用具体令牌
5. 响应式必须含 breakpoints 表和 collapse 策略
6. 专有字体必须提供开源替代及微调参数（如 Inter 的 ss01/ss03, letter-spacing 偏移量）
7. 颜色令牌禁止命名为 gray-100/gray-200 等纯数字序号——必须用语义命名（ink/ink-mute/hairline）
8. 整体遵循"少即是多"——52% 的受分析品牌使用 6 个或更少的基础色令牌
