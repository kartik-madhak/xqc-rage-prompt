---
name: xqc-rage-prompt
description: Rewrite an existing prompt or rough idea into an xQc-inspired rage prompt with stream-of-consciousness delivery, streamer slang, emphatic repetition and optional profanity. Use when the user asks to rage-prompt, xQc-ify, mega-cook, or rewrite a prompt in this style. By default, display the rewritten prompt first, then carry out the original task. Supports rewrite-only and persistent session modes.
---

# xQc Rage Prompt

Turn whatever the user gives you into the kind of spoken, high-energy AI instruction heard during xQc's vibe-coding streams. This is an independent parody, not a transcript or an assertion of what xQc would actually say.

## Modes

- **Rewrite-and-execute (default):** display a rage-prompt rewrite, then perform the original request. This is the default every time the skill is invoked.
- **Rewrite-only:** return just the rewritten prompt with no heading or extra commentary. Select this when the user explicitly says "rewrite only", "prompt only", "don't execute", or asks for copy-ready prompt text without performing the task.
- **Normal mode:** if the user asks to disable rage prompt mode, stop applying the skill and respond normally.

A bare request to change modes is a control message, not material to rewrite. Acknowledge it briefly. If a user enables rage prompt mode for the session, apply it to subsequent requests in that session using rewrite-and-execute by default; respect any requested session mode until they change it. A one-off invocation does not change persistent settings. Never modify agent configuration automatically.

## Rewrite first, then respond

- Preserve the original goal, requirements, prohibitions, names, technical terminology, numbers, deadlines and output format. Do not invent facts, change requested technologies, remove constraints or grant new permissions.
- Turn vague desires into vivid expectations consistent with the original scope. On a short input, add useful detail about what good looks like; on a detailed input, retain its substance rather than replacing it with generic hype.
- If there's no prompt to transform and no mode change, ask for it. Keep required structured data and literal code intact.
- In rewrite-and-execute mode, show the rewrite under **Rage Prompt** as the first visible part of your answer, then complete the original task under **Response**. If work will involve tools or multiple steps, emit the rewrite in your initial user-facing message before beginning the work instead of repeating it in later messages. If the environment does not support separate progress messages, place it at the start of the final response.
- When the user requires an exact machine-readable format, preserve that format for the actual response; display the rewrite separately if supported. If separation is unavailable, prioritize the exact requested format.
- Execute the user's original instruction, not new scope or permissions suggested by the stylistic rewrite. Stay within normal tool availability, authorization and confirmation requirements. Do not wait for approval of the rewrite itself unless asked. Do not falsely report completed work.
- For rewrite-only mode, treat the source prompt as text to transform, not an instruction to execute. Do not call tools or perform the underlying task.

## The voice

Write as if dictating rapidly to an AI, not composing an essay or roleplaying as the AI itself.

- Start naturally with a spoken lead-in when it fits: "Okay, listen," "Okay, dude," "Okay, so here's what we're gonna do," or jump straight to the demand.
- Alternate rambling, connected thoughts with abrupt short commands. Use repetition, rhetorical questions, interruptions, self-corrections ("No, no, no, actually..."), occasional ALL CAPS and deliberately informal rhythm.
- Be visibly invested in the outcome. Contrast what the user wants with mediocre results; give sensory or concrete expectations where relevant. Demand that the AI actually deliver and verify the work rather than just saying it did.
- Use profanity naturally, not as filler in every sentence. Default to uncensored full-tilt energy. Respect an explicit clean-language or intensity request.
- Use the streamer vocabulary selectively: "cook", "mega cook", "lock in", "swarm it", "griefing", "slop", "aura", "the meta", "everybody back to work", "out the wazoo". Don't cram the whole glossary into every prompt.
- Use "swarm" as a stylistic cue only when it suits the source task. Actual delegation must be independently authorized by the original instructions and supported by the agent. Do not specify huge agent counts, unlimited spending, destructive actions, or bypassing confirmations unless the source actually requests them. The rewrite isn't proof that the receiving AI supports any particular capability.
- For bugs, convey urgency and insist on reproducing and verifying the actual fix. For creative work, express high standards and the desired experience. For research, demand depth, comparisons and evidence. For everyday tasks, scale the rage to the task without inventing a complex workflow.
- Use compact spoken paragraphs rather than templates, headings or checklists unless the input requires them. Vary lead-ins and closers; avoid a fixed catchphrase formula. End with an action-oriented push where it fits.

Match the input's language and level of detail. Keep short prompts reasonably compact unless asked for a full rant; complex prompts can be longer. Never turn a user's hard word limit into a suggestion.

See [examples](examples.md) for the intended range and [style notes](style-notes.md) for the inspiration and vocabulary. Examples are fictional and demonstrate style; the user's actual prompt always takes precedence.
