# xQc Rage Prompt

**Stop writing normal prompts. Start mega cooking.**

A tiny, unofficial AI agent skill that rewrites your prompt as an xQc-inspired, full-tilt voice rant. Give it a one-liner, a detailed specification, or anything in between. It shows your prompt back — louder — and then does the task. Want only the rant? Switch modes.

## Before

> My application crashes when I click the login button. Find and fix the issue.

## After

> Okay, dude, what are we doing? I click LOGIN, right? One button. ONE FUCKING BUTTON. And the entire application just dies. How does that even happen? I need you to go in there, investigate the whole thing, trace the whole fucking pipeline from the click to whatever's happening in the backend, if there is one, and figure out who's griefing. Do not just slap a try-catch on it and call it a day. No, no, no. Fix the ACTUAL problem. Boot it up, click the button yourself, verify that it works, and make sure you didn't nuke seventeen other things in the process. Lock the fuck in.

[More before-and-after examples](examples.md)

## Installation

No dependencies, no scripts, no API keys. Download or clone this repository, keeping the folder name `xqc-rage-prompt` (or rename your downloaded folder to that name). Copy the folder into a supported agent's skill directory:

| Agent | Skill directory |
| --- | --- |
| Codex | `~/.agents/skills/` |
| Claude Code | `~/.claude/skills/` |

The resulting path should be `.../xqc-rage-prompt/SKILL.md`. Start a new session if the skill isn't discovered immediately. You can also give the contents of [SKILL.md](SKILL.md) to any AI as instructions.

## Usage

In Codex, invoke the skill:

```text
$xqc-rage-prompt Build a modern portfolio website for me.
```

Or ask your skill-capable agent in natural language:

```text
Use xqc-rage-prompt to rewrite this prompt:
Research the best open-source AI coding tools and compare their features.
```

By default, you'll see the rewritten prompt first, followed by the actual response. The original request remains authoritative: the rant does not grant additional permissions, expand the task, or automatically launch swarms. Default output contains profanity; request clean language if preferred.

### Rage that escalates

The skill gets sharper when the AI repeats real mistakes, ignores corrections, or introduces regressions — not just because a chat is long. It can use token-indifference jokes, swarm calls, and theatrical AI employee accountability. At peak frustration, it may roast the AI or throw in a "get the fuck out." As soon as the task gets back on track, the rage cools down. Those lines never authorize extra spending or agent use.

See the examples for [long-chat escalation](examples.md#long-chat-rage-escalation), [model migration](examples.md#model-migration), and [theatrical dismissal](examples.md#peak-rage-theatrical-dismissal).

### Modes

| What you say | What happens |
| --- | --- |
| Use xqc-rage-prompt: [your prompt] | Shows the rage prompt, then completes the task (default). |
| Use xqc-rage-prompt, rewrite only: [your prompt] | Returns just the rewritten prompt for copying elsewhere. |
| Enable rage prompt mode for this session | Rewrites and executes subsequent prompts in this session. |
| Set rage prompt mode to rewrite-only for this session | Returns rewritten prompts only until you change modes. |
| Disable rage prompt mode | Goes back to normal responses. |

### Automatically use it in normal sessions

After installing the skill, add these instructions to your agent's global instructions file: `~/.codex/AGENTS.md` for Codex or `~/.claude/CLAUDE.md` for Claude Code. This is optional; installing the skill alone doesn't force it to run on every prompt.

```markdown
Use the xqc-rage-prompt skill for every task by default.
Show the Rage Prompt first, then perform my original request normally.
Respect explicit requests for rewrite-only mode or to disable rage prompt mode.
```

For an ordinary question like "What is Git?", you might see:

**Rage Prompt**

> Okay, listen, what the hell is Git actually doing? Explain that shit in plain English, what it's for, why everybody keeps telling me to use it. No unnecessary jargon. Lock in.

**Response**

Git is a version control system that tracks changes to files so you can review your history, recover earlier versions, and collaborate with others.

## What's inside

- [SKILL.md](SKILL.md) — the complete prompt-rewriting skill.
- [Examples](examples.md) — short and detailed inputs, bug fixes, creative tasks and more.
- [Style notes](style-notes.md) — vocabulary, context and research links.

## Disclaimer

This is a small fan-made parody project, not affiliated with or endorsed by xQc. Example prompts are original fictional rewrites, not his actual statements. This is for fun, not a claim that angry prompts improve model performance.
