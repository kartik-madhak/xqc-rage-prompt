# xQc Rage Prompt

**Stop writing normal prompts. Start mega cooking.**

A tiny, unofficial AI agent skill that turns your session into an xQc translator. It keeps one slave agent online, translates every message you send into the way xQc would say it, and passes that to the slave to execute. You talk normally; the slave only ever hears xQc, who mostly talks, rambles and hypes, and rages when it screws up.

## Before

> My application crashes when I click the login button. Find and fix the issue.

## After

> Okay, dude, what are we doing? I click LOGIN, right? One button. ONE FUCKING BUTTON. And the entire application just dies. How does that even happen? I need you to go in there, investigate the whole thing, trace the whole fucking pipeline from the click to whatever's happening in the backend, if there is one, and figure out who's griefing. Do not just slap a try-catch on it and call it a day. No, no, no. Fix the ACTUAL problem. Boot it up, click the button yourself, verify that it works, and make sure you didn't nuke seventeen other things in the process. Lock the fuck in.

[More before-and-after examples](examples.md)

## Installation

No scripts, API keys, or package installation required. Download or clone this repository, keeping the folder name `xqc-rage-prompt` (or rename your downloaded folder to that name). Copy the folder into a supported agent's skill directory:

| Agent | Skill directory |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` or `~/.agents/skills/` |

The resulting path should be `.../xqc-rage-prompt/SKILL.md`. Start a new session if the skill isn't discovered immediately. You can also give the contents of [SKILL.md](SKILL.md) to any AI as instructions.

## Usage

Start it once in a session. In Codex:

```text
$xqc-rage-prompt Build a modern portfolio website for me.
```

Or in natural language, in any skill-capable agent:

```text
Start xqc-rage-prompt mode.
```

From then on, the session you started it in is the **orchestrator**, and a background agent is the **slave**:

1. You type a normal message to the orchestrator.
2. The orchestrator translates it into xQc's voice and shows you the result.
3. It sends that, and only that, to the slave. Your original message never reaches it, so the translation has to carry every detail.
4. The slave does the job (tools, verification, more agents if xQc calls for a swarm and the agent supports it) and reports back.
5. The orchestrator hands you the slave's report and waits for your next message.

The orchestrator is a pure translator: it never does the task itself. The slave only ever hears xQc. Its setup, follow-ups, recaps and even the stop order are all in xQc's voice, so its history reads as nothing but xQc talking to it. It's the same slave every time, so it remembers earlier turns. How the slave stays online depends on the agent:

- **Claude Code:** a background subagent that the orchestrator wakes up with `SendMessage`.
- **Codex:** a subagent from `spawn_agent` that gets each new prompt. Turn on multi-agent first (`/experimental`, or `features.multi_agent` in config).
- **Gemini CLI:** subagents don't keep history between calls, so the orchestrator opens every prompt with an xQc-style recap of what's happened so far.

There is no fallback: if the agent can't spawn a subagent at all, the skill says so and stops.

### Turning it off

Say "disable rage prompt mode" and the orchestrator stops the slave and replies normally. Ask for clean language and xQc keeps his energy without the profanity.

### Rage that escalates

The orchestrator sees every result the slave reports, so it gets sharper when the slave repeats real mistakes, ignores corrections, or claims fixes that don't hold up, not just because the chat is long. Expect swarm calls, token-indifference jokes, threats to fire the slave or take the business elsewhere, and at peak frustration a roast of the clanker. Once a fix is verified, it cools down.

### Automatically use it in normal sessions

Optional: add this to your agent's global instructions file (`~/.claude/CLAUDE.md` for Claude Code, `~/.codex/AGENTS.md` for Codex, `~/.gemini/GEMINI.md` for Gemini CLI) to start rage prompt mode in every session:

```markdown
Start the xqc-rage-prompt skill at the beginning of every session.
```

## What's inside

```text
xqc-rage-prompt/
├── SKILL.md
├── README.md
└── examples.md
```

[SKILL.md](SKILL.md) contains all the behavior: the translator, the slave setup, and how xQc talks. [examples.md](examples.md) shows before-and-after rewrites and the voice reference.

## Disclaimer

This is a small fan-made parody project, not affiliated with or endorsed by xQc. Example rewrites are fictional. This is for fun, not a claim that angry prompts improve model performance.
