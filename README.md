# nba-weibo-writer

> NBA 热点很多，真正难的是写出有判断、有证据、又不像新闻摘要的中文内容。
>
> Turn NBA games, players, and news into original Chinese posts with clear opinions, verified facts, and narrative weight.

<p align="center">
  <a href="https://github.com/tianyayu6/nba-weibo-writer/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/tianyayu6/nba-weibo-writer?style=flat-square" /></a>
  <a href="https://github.com/tianyayu6/nba-weibo-writer/network/members"><img alt="Forks" src="https://img.shields.io/github/forks/tianyayu6/nba-weibo-writer?style=flat-square" /></a>
  <a href="https://github.com/tianyayu6/nba-weibo-writer/commits/main"><img alt="Last commit" src="https://img.shields.io/github/last-commit/tianyayu6/nba-weibo-writer?style=flat-square" /></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square" /></a>
</p>

```bash
npx skills add tianyayu6/nba-weibo-writer
```

**中文** | [English](#english)

## 中文

`nba-weibo-writer` 是一个面向中文 NBA 账号的 Agent Skill。它能把比赛、球员和联盟热点写成即时短评、赛后复盘、人物故事或深度长文。

它不靠堆数据或强行金句。默认先核验事实，再提出一个可辩护的判断，用战术、数据和具体比赛画面逐层证明，最后落到球员或球队更长的命运线上。

### 输出预览

> 看起来是最后两分钟输掉的球，其实第三节那次被迫缩短轮换时，答案已经写了一半。
>
> 对手真正击中的不是某一次错位，而是替补阵容无法同时守住空间和篮板的矛盾。最后时刻只是把此前累积的问题，集中显示在比分上。

Skill 默认提供 3 个标题候选和一版可直接发布的正文。

### 支持的内容

- 40 至 180 字的即时短评
- 300 至 800 字的标准微博
- 800 至 1600 字的赛后复盘
- 1200 至 3000 字的人物长文
- 带切口、判断与证据需求的选题策划
- 交易、伤病、纪录和舆论热点评论

### 安装

1. 确认已安装 Node.js 和 npm：

   ```bash
   node --version
   npm --version
   ```

2. 安装 Skill：

   ```bash
   npx skills add tianyayu6/nba-weibo-writer
   ```

3. 查看可发现的 Skill：

   ```bash
   npx skills add tianyayu6/nba-weibo-writer --list
   ```

### 你可以这样说

- “使用 `$nba-weibo-writer`，写一篇 800 字的湖人赛后复盘。”
- “围绕约基奇策划 5 个适合微博篮球账号的选题。”
- “把这组比赛数据写成一条有明确观点的 NBA 微博，不要写成新闻摘要。”

### 前置条件

- [ ] 使用支持 Agent Skills 的工具，如 Codex 或 Claude Code
- [ ] 需要实时内容时，允许 Agent 搜索并核验最新赛果、数据与伤病信息
- [ ] 发布前人工复核数字、引语和具有争议的判断

### 写作取向

风格档案以公开 NBA 中文内容为研究样本，主要提炼以下高层机制：

- 先给判断，再解释比赛表象背后的结构原因
- 让数据服务论点，而不是罗列统计表
- 把战术变化与球员职业处境连接起来
- 使用历史类比和生活化细节增加纵深
- 保持原创，不复制样本作者的独特句子、口头禅或段落结构

参考样本来自[陈深的十日谈](https://weibo.com/u/6148363232?tabtype=article)、[段冉在线](https://weibo.com/n/%E6%AE%B5%E5%86%89%E5%9C%A8%E7%BA%BF?tabtype=article)和[张佳玮写字的地方](https://weibo.com/u/5104872102)。本项目与上述作者无隶属或合作关系。

### 限制

- Skill 不会自动保证赛果、伤病、交易或引语真实，Agent 必须在写作前核验实时事实。
- 战术分析包含解释和推断，不应伪装成球队内部信息。
- 涉及伤病时不提供医学诊断。
- 生成内容应在发布前由账号运营者最终审阅。

### Troubleshooting

| 问题 | 解决方法 |
|---|---|
| `No valid skills found` | 检查安装来源是否为 `tianyayu6/nba-weibo-writer`，并升级 `npx skills` |
| 没有自动触发 Skill | 在请求中明确写出 `$nba-weibo-writer` |
| 文章像新闻摘要 | 提供希望表达的核心立场，或要求“从一个反直觉判断切入” |
| 实时数据不准确 | 要求 Agent 先搜索官方技术统计，并在正文前列出事实卡 |

## License

MIT

<a name="english"></a>
## English

`nba-weibo-writer` is an Agent Skill for original Chinese NBA content. It supports quick reactions, post-game analysis, player profiles, long-form stories, and topic planning.

The workflow verifies current facts first, develops one defensible thesis, and supports it with tactical details, statistics, and concrete game moments. It studies high-level writing mechanisms from public Chinese NBA content without copying distinctive phrases or passages.

Install:

```bash
npx skills add tianyayu6/nba-weibo-writer
```

Example prompts:

- “Use `$nba-weibo-writer` to write an 800-character post-game analysis.”
- “Plan five Chinese Weibo topics about Nikola Jokic.”
- “Turn these verified stats into an opinionated NBA post, not a news summary.”

Real-time scores, injuries, transactions, statistics, and quotations must be verified before publication.
