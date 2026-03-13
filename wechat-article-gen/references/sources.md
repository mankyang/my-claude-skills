# 信源分级参考列表

本文件供采集阶段参考，用于判断搜索结果属于哪个信源等级，以及如何针对性搜索各级信源。

## P0 — 官方源

官方源是可信度最高的信息来源，直接来自事件当事方。

### 常见官方源类型

- 公司官方博客（如 openai.com/blog、blog.google、developer.apple.com）
- 官方新闻稿 / Press Release
- 官方社交媒体账号（Twitter/X 认证账号、官方微博）
- GitHub 官方仓库的 Release Notes 或 README
- SEC 文件、监管公告
- 官方文档站点

### 搜索策略

```
[公司/产品名] official blog [关键词]
[公司/产品名] announcement [关键词]
[公司/产品名] press release [关键词]
site:[official-domain.com] [关键词]
```

如果已知官方博客 URL，直接用 web_fetch 获取。

### 判断标准

- 域名属于事件当事方
- 内容以第一人称或官方口吻发布
- 有明确的发布日期和作者标注

---

## P1 — 权威媒体

经过编辑审核的专业媒体报道，可信度高但非第一手信息。

### 英文权威媒体

**综合科技**：
- TechCrunch (techcrunch.com)
- The Verge (theverge.com)
- Ars Technica (arstechnica.com)
- Wired (wired.com)
- The Information (theinformation.com)

**商业财经**：
- Reuters (reuters.com)
- Bloomberg (bloomberg.com)
- Wall Street Journal (wsj.com)
- Financial Times (ft.com)

**AI / 深度技术**：
- MIT Technology Review (technologyreview.com)
- IEEE Spectrum (spectrum.ieee.org)
- Nature / Science 新闻版块

### 中文权威媒体

**综合科技**：
- 36氪 (36kr.com)
- 极客公园 (geekpark.net)
- 品玩 (pingwest.com)
- 爱范儿 (ifanr.com)

**AI / 深度技术**：
- 机器之心 (jiqizhixin.com)
- 量子位 (qbitai.com)

**财经商业**：
- 财新 (caixin.com)
- 第一财经 (yicai.com)
- 界面新闻 (jiemian.com)

### 搜索策略

```
[主题关键词]                          — 通用搜索，然后从结果中筛选 P1 媒体
[关键词] TechCrunch                   — 针对特定媒体
[关键词] 36氪                         — 针对中文媒体
[中文关键词] site:36kr.com            — 精确搜索某个媒体
```

对于重要报道，使用 web_fetch 获取全文，搜索摘要的信息量往往不够。

### 判断标准

- 域名在上述列表中
- 有署名记者/编辑
- 有编辑审核流程（区别于自媒体/博客）

---

## P2 — 泛搜索补充

非官方、非权威媒体的其他来源。可信度一般，仅作为补充。

### 常见 P2 来源类型

- 搜索引擎排名靠前的综合结果
- 知名个人博客、行业 KOL 文章
- 社区讨论：Hacker News、Reddit、知乎高赞回答
- 微信公众号其他作者的文章
- YouTube / B站 科技频道内容

### 搜索策略

```
[主题关键词]                          — 宽泛搜索
[关键词] reddit/hacker news           — 社区讨论
[关键词] 分析/观点/看法               — 寻找评论性内容
```

### 使用注意

- **仅在 P0 + P1 信息不足时使用**
- P2 信息不作为核心事实依据，仅用于补充视角或佐证
- 引用 P2 信息时措辞需留余地（"有观点认为……""社区讨论中提到……"）
- 如果 P2 信息与 P0/P1 矛盾，以 P0/P1 为准

---

## 域名快速识别表

下表帮助快速判断搜索结果的信源等级：

| 域名 | 等级 | 类型 |
|------|------|------|
| openai.com, blog.google, developer.apple.com 等 | P0 | 官方 |
| techcrunch.com | P1 | 英文科技 |
| theverge.com | P1 | 英文科技 |
| arstechnica.com | P1 | 英文科技 |
| wired.com | P1 | 英文科技 |
| reuters.com | P1 | 英文财经 |
| bloomberg.com | P1 | 英文财经 |
| technologyreview.com | P1 | AI/技术 |
| 36kr.com | P1 | 中文科技 |
| geekpark.net | P1 | 中文科技 |
| pingwest.com | P1 | 中文科技 |
| jiqizhixin.com | P1 | 中文 AI |
| qbitai.com | P1 | 中文 AI |
| caixin.com | P1 | 中文财经 |
| 其他 | P2 | 需个案判断 |
