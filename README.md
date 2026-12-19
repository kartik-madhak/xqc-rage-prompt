# xQc Rage Prompt

**Stop writing normal prompts. Start mega cooking.**

A tiny, unofficial AI agent skill that rewrites your prompt as an xQc-inspired, full-tilt voice rant. Give it a one-liner, a detailed specification, or anything in between. It gives you the prompt back — louder.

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

Copy the resulting rant into whichever AI you actually want to do the work. The skill does not execute your original prompt, launch swarms or spend additional resources on your behalf. Default output contains profanity; request clean language if preferred.

## What's inside

- [SKILL.md](SKILL.md) — the complete prompt-rewriting skill.
- [Examples](examples.md) — short and detailed inputs, bug fixes, creative tasks and more.
- [Style notes](style-notes.md) — vocabulary, context and research links.

## Disclaimer

This is a small fan-made parody project, not affiliated with or endorsed by xQc. Example prompts are original fictional rewrites, not his actual statements. This is for fun, not a claim that angry prompts improve model performance.
