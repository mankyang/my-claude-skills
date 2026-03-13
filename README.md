# My Claude Skills

个人自定义的 Claude Skills 集合。

## Skills 列表

### wechat-article-gen

自动生成高质量微信公众号文章。输入一个主题/事件/动态，自动联网采集可靠资讯，生成一篇 1500-3000 字的 Markdown 文章。

**特性**：
- 三级信源分级策略（P0 官方源 → P1 权威媒体 → P2 泛搜索），确保信息可靠
- 支持两种文章类型：产品动态、行业分析
- 支持三种写作风格：轻松科普（默认）、严肃深度、短平快
- 自动判断时效性并调整写作策略
- 内置信息充分性检查和质量自检流程

**使用方式**：

在 Claude 对话中直接说：
- "帮我写一篇关于 OpenAI 发布 GPT-5 的公众号文章"
- "写篇文章聊聊 2025 年大模型落地趋势"
- "帮我写一下 XX 的报道"

## 安装

### Claude.ai 网页版

1. 下载 [Releases](../../releases) 中的 `.skill` 文件
2. 打开 Claude.ai → Customize → Skills → 上传 `.skill` 文件
3. 确认 Skill 开关已开启

> 需要 Pro/Max/Team/Enterprise 计划，且开启 Code execution and file creation。

### Claude Code

```bash
# 全局安装
git clone https://github.com/YOUR_USERNAME/my-claude-skills.git
cp -r my-claude-skills/wechat-article-gen ~/.claude/skills/

# 或项目级安装
cp -r my-claude-skills/wechat-article-gen .claude/skills/
```

## 目录结构

```
my-claude-skills/
├── README.md
└── wechat-article-gen/
    ├── SKILL.md              # Skill 主文件
    └── references/
        └── sources.md        # 信源分级参考列表
```

## License

MIT
