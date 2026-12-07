# make-knowledge-card

## 项目解决什么问题

读完一篇文章后，重点常分散在不同段落里，同一个结论也可能反复出现。这个 Codex Skill 把值得理解和记忆的内容整理成中文知识卡片，方便逐张复习和自测。

## 主要功能

- 读取粘贴的文章正文，或读取本地 `.md`、`.markdown`、`.txt` 文件。
- 从完整正文筛选关键知识、合并重复内容，每张卡只讲一个知识点。材料充足时通常输出 5–8 张，信息不足时按实际数量输出。
- 在对话中返回 Markdown 卡片。每张包含标题、核心知识、简明解释，以及一个原文已有的例子或一道可根据原文回答的自测题。
- 保留原文的数字、适用范围和不确定性。暂不支持网页抓取、PDF、Anki 导出和独立图形界面。

## 安装方法

准备好 Codex 和本项目的本地副本。在项目根目录运行以下命令，将 Skill 安装到当前项目。项目没有额外的软件包依赖。

```sh
mkdir -p .agents/skills
cp -R skills/make-knowledge-cards .agents/skills/
```

在 Codex 中打开项目根目录并开始新对话，即可使用 `$make-knowledge-card` 调用。安装位置参见 [OpenAI 的 Codex Skill 安装说明](https://developers.openai.com/api/reference/cli#use-the-cli-from-a-coding-agent)。

## 使用方法

**粘贴文章**：在 Codex 中输入下面这句话，并在同一条消息里附上正文。

```text
请用 $make-knowledge-card 把下面的文章整理成知识卡片。
```

**读取本地文件**：把示例路径换成 Codex 可以读取的文件路径。

```text
请用 $make-knowledge-card 把 ./读书笔记.md 整理成知识卡片。
```

在项目内也可以直接让 Codex 按 [SKILL.md](skills/make-knowledge-cards/SKILL.md) 整理正文或本地文件，无需复制安装。

## 输入示例

> 我们试用了两种提示牌。周一用蓝牌，周二用白牌，周二问路的人更少。周二问路次数确实较少。两天客流也不同，尚不能判断颜色的作用。

## 输出示例

### 1. 两天的记录能说明提示牌颜色有效吗？

- **核心知识**：仅凭这两天的记录，还无法判断提示牌颜色是否影响问路人数。
- **简明解释**：周二使用白牌时问路的人更少，但两天的客流也不同。
- **自测问题**：除了提示牌颜色，两天之间还有哪项差异影响了对结果的解释？

## 许可证

本项目采用 [MIT 许可证](LICENSE)。
