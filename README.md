# Clarify Intent · 把想法说清楚

**中文** · [English](README.en.md) · [使用示例](#看看区别) · [安装](#安装) · [MIT](LICENSE)

写着写着忘了开头，或者已经知道哪里不对，就是找不到合适的词？把零散的话交给 AI。它会试着说出你的意思，遇到会影响结果的分歧，一次只问一个问题。

> **你**　这个页面吧，按钮都在，但我看了半天才知道下一步该点哪儿。给我一句能告诉设计师的话。
>
> **AI**　“页面上的操作入口都在，但主次不够清楚。能不能突出下一步的主要操作？”这样说准确吗？
>
> **你**　对。
>
> **AI**　好，就用这句。

如果你只想整理表达，对话到这里就可以结束。AI 不会因为你认可了这句话，就自行修改页面。

## 看看区别

以下是虚构的对话示例，展示使用这个 Skill 前后可能出现的差别。实际措辞取决于模型。

| 你的输入 | 容易出现的反应 | 启用后希望看到的反应 |
| --- | --- | --- |
| “帮我讲讲索引。” | 把搜索、数据库、书籍索引全讲一遍 | “你想了解 ① 书后的索引 ② 数据库索引 ③ 搜索引擎索引？也可以另说。” |
| “大家都不看通知，我想每天多发几次。” | 直接安排每天推送 | “发得更频繁可能更容易被忽略。你最想解决的是没看到，还是看到后没人回应？” |
| “文案可以，先别发。” | 把定稿理解为允许发布 | “文案定稿，暂不发布。” |

**确认跟着上一问走。** 选了方向，AI 会简短说清要做什么。你确认了具体任务，它就继续做，不再重复确认。你也可以说“这次直接答”。涉及外发、付费等动作时，仍需满足相应的授权要求。

## 安装

仓库根目录就是一个 Agent Skill。无需安装额外依赖、配置密钥或运行安装脚本。需要一个支持 Skills 的 AI 客户端。

1. [下载首版 ZIP](https://github.com/naite882-design/clarify-intent/archive/refs/tags/v1.0.0.zip)，解压后将包含 `SKILL.md` 的文件夹改名为 `clarify-intent`。
2. 从下面选一行，放到项目目录或个人目录中的一个位置。如果已有同名目录，先检查内容，避免覆盖或重复安装。
3. 打开新会话，在技能菜单中找到它，或用下表中的方式试一次。

| 客户端与官方说明 | 项目内目录 | 个人目录 | 调用示例 |
| --- | --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/clarify-intent/` | `~/.agents/skills/clarify-intent/` | `$clarify-intent 帮我理清这个想法` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/clarify-intent/` | `~/.claude/skills/clarify-intent/` | `/clarify-intent 帮我理清这个想法` |
| [Cursor](https://cursor.com/docs/context/skills) | `.cursor/skills/clarify-intent/` | `~/.cursor/skills/clarify-intent/` | 在 Agent 的 `/` 菜单中选 `clarify-intent` |

`~` 表示用户主目录。确认路径末尾是 `clarify-intent/SKILL.md`，中间没有多套一层目录。

也可以在项目根目录用 Git 安装。只执行需要的一条。

```sh
# Codex
git clone --depth 1 --branch v1.0.0 https://github.com/naite882-design/clarify-intent.git .agents/skills/clarify-intent

# Claude Code
git clone --depth 1 --branch v1.0.0 https://github.com/naite882-design/clarify-intent.git .claude/skills/clarify-intent

# Cursor
git clone --depth 1 --branch v1.0.0 https://github.com/naite882-design/clarify-intent.git .cursor/skills/clarify-intent
```

如果要将 Skill 跟随团队项目一起提交，建议用上面的 ZIP 方式，避免嵌套 Git 仓库。

## 想把它设成默认习惯？

安装只让客户端发现 Skill。想让每个新问题都先确认，可以把下面这段放进客户端的项目指令，例如 Codex 的 `AGENTS.md`、Claude Code 的 `CLAUDE.md` 或 Cursor 的常驻项目规则。

> 遇到新问题或新任务时，先使用 clarify-intent。一次只问一个关键问题。意图清楚就给出一句确认稿，认可后再回答或执行。补充、纠正和已确认的续做直接承接。

试着说“我想做个提醒功能”。观察它会不会先问你想解决哪种遗漏。若要停用，移除自己添加的默认指令，并将安装的文件夹移出技能目录。

## 使用边界

[SKILL.md](SKILL.md) 是完整的对话指令，默认跟随你的语言。它不含可执行脚本，也不替你修改全局设置。模型、客户端和工具权限会影响实际表现。它不能充当强制权限控制，也不会改变客户端的数据处理方式。

安装路径按上方官方文档整理。已检查文件结构和模拟对话，未逐一实测三个客户端。欢迎用虚构示例提交 [Issue](https://github.com/naite882-design/clarify-intent/issues)，请勿贴出私人对话或密钥。

[MIT License](LICENSE)
