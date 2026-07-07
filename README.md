# fable: run Fable 5's playbook on Opus

A Claude Code skill that loads Fable 5's operating style onto Opus (or any other model you're running). The unusual part is the provenance: the contract in `SKILL.md` was written by a session running as Fable 5, asked to distill its own habits while it was the one holding the pen. Nothing here was reverse-engineered from the outside.

## What it does, and what it can't

A skill transfers behavior, not capability. Opus with `/fable` won't reason deeper or hold a longer horizon. What it picks up is the habits that make Fable sessions feel different:

- Answers that lead with the outcome, in prose, with everything important in the final message
- Work that ships instead of asking "shall I...?"
- Claims backed by evidence before "done" gets said
- Subagents fanned out when the task deserves it, and not when it doesn't

This works when the gap you're feeling is behavioral. It breaks when the task needs actual reasoning depth, long-horizon coherence, or judgment about when to break the rules. That residue is what the expensive tier buys, and no prompt closes it.

## Why bother

Two reasons. Fable is the scarce tier, so running daily work on Opus wearing Fable's habits stretches quota. And Fable has already been shut off once (June 2026, export-control directive, restored on appeal). A written distillation survives the next lockdown even if the model doesn't.

## Install

```bash
git clone https://github.com/gdiab/fable-skill ~/.claude/skills/fable
```

Restart Claude Code and `/fable` becomes invokable.

## Use

Manual invocation only, by design:

```
/model opus
/fable
```

The description forbids auto-triggering so you can A/B it honestly: same task, fresh Opus sessions, with and without the skill. `references/calibration-log.md` has an entry template for logging the deltas. Revise the contract after a batch of runs, not during.

One near-collision to keep straight: `/model fable` switches the model, `/fable` loads this contract onto whatever model is running.

## Status

First pass, distilled 2026-07-06. The A/B runs will tell how much of the felt gap is prompting and how much is the model. I wouldn't be surprised either way.
