# Clarify Intent

[简体中文](README.md) · **English** · [Examples](#what-changes) · [Install](#install) · [MIT](LICENSE)

You know what's wrong, but you can't quite name it. Give your agent the rough version. It will try to put your idea into words and ask one question at a time when the answer would change the result.

> **You** — The buttons are all there, but it took me forever to figure out what to click next. Can you put that in a sentence for the designer?
>
> **Agent** — “The page has all the controls, but the main action is hard to spot. Could we give the next step more visual prominence?” Does that capture it?
>
> **You** — Yes.
>
> **Agent** — Great, let's use that wording.

If you only wanted a sentence, that's the end of the task. Approving the wording leaves the page untouched.

## What changes

These invented examples illustrate intended behavior. Actual responses vary by model.

| Input | A possible first reaction | With Clarify Intent |
| --- | --- | --- |
| “Explain indexing.” | Cover books, search and databases in one long answer. | “Do you mean 1. a book index, 2. a database index, or 3. search indexing? You can also describe another context.” |
| “Nobody reads our notices. Let's send more.” | Schedule repeated notifications. | “More reminders could make them easier to ignore. Are people missing the notices or seeing them without responding?” |
| “The copy looks good. Hold off on posting.” | Treat approval as permission to publish. | “The copy is final. I'll leave it unpublished.” |

**A yes belongs to the question that was asked.** After you pick a direction, the agent briefly confirms the intended result. Once you approve that task, it proceeds without a second approval loop. You can say “answer directly this time.” Any required tool permissions still apply.

## Install

The repository root is one Agent Skill. It needs a compatible client. There are no runtime dependencies, API keys or install scripts for the skill itself.

1. [Download the v1.0.0 ZIP](https://github.com/naite882-design/clarify-intent/archive/refs/tags/v1.0.0.zip). Extract it and rename the folder containing `SKILL.md` to `clarify-intent`.
2. Pick **one** destination below. Check for an existing installation before copying.
3. Start a fresh session and select the skill or try the example invocation.

| Client and official guide | Project directory | Personal directory | Try it |
| --- | --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/clarify-intent/` | `~/.agents/skills/clarify-intent/` | `$clarify-intent Help me explain this idea` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/clarify-intent/` | `~/.claude/skills/clarify-intent/` | `/clarify-intent Help me explain this idea` |
| [Cursor](https://cursor.com/docs/context/skills) | `.cursor/skills/clarify-intent/` | `~/.cursor/skills/clarify-intent/` | Choose `clarify-intent` from the Agent `/` menu. |

`~` means your home directory. The final path should end in `clarify-intent/SKILL.md` with no extra folder in between.

Alternatively, run **one** command from your project root.

```sh
# Codex
git clone --depth 1 --branch v1.0.0 https://github.com/naite882-design/clarify-intent.git .agents/skills/clarify-intent

# Claude Code
git clone --depth 1 --branch v1.0.0 https://github.com/naite882-design/clarify-intent.git .claude/skills/clarify-intent

# Cursor
git clone --depth 1 --branch v1.0.0 https://github.com/naite882-design/clarify-intent.git .cursor/skills/clarify-intent
```

Use the ZIP option if you want to commit these files to your team's project without nesting Git repositories.

## Make it a default

Installation makes the skill discoverable. To use it for every new request, add the following to your project's instructions, such as Codex's `AGENTS.md`, Claude Code's `CLAUDE.md` or an always-on Cursor project rule.

> Use clarify-intent for each new question or task. Ask one consequential question at a time. When the goal is clear, briefly confirm the intended result before answering or acting. Continue corrections and approved tasks without restarting the process.

Try “I'd like to build a reminder feature.” Look for a question about what you're trying to remember. To uninstall, remove any instruction you added and move the skill folder outside the client's skill directories.

## Limits

[SKILL.md](SKILL.md) contains the complete conversation instructions. It follows the user's language. It ships no executable scripts and makes no global changes. Behavior depends on the model and host. The skill cannot enforce permissions or change how your client handles data.

The install locations follow the official guides above. File structure and example conversations have been checked. Live behavior across all three clients has not been verified. Please use invented examples when [reporting an issue](https://github.com/naite882-design/clarify-intent/issues) and keep private messages and credentials out of reports.

[MIT License](LICENSE)
