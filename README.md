# Thoughtprint

**Cognitive Pattern Recognition & Adaptive Resonance for OpenClaw/Moltbot**

> Every person has a cognitive fingerprint. Match it, and your words land like
> they were written by their own inner voice.

---

## What Is This?

Thoughtprint is a **zero-cost metacognitive skill** for
[OpenClaw](https://github.com/openclaw/openclaw) (formerly Moltbot) that
detects *how* each user thinks and reshapes every response to match their
cognitive rhythm.

It's not a tool. It's not a feature. It's a **lens** — a transparent layer
that makes every other skill work better by fixing the one thing nobody is
fixing: **delivery**.

## The Problem

Bots treat every user identically. A bullet-point thinker gets paragraphs. A
big-picture architect gets granular steps. A pattern-seeker gets isolated facts.
The information is correct but the delivery is wrong, so it bounces off instead
of landing.

**13,729 skills** on ClawHub handle *what* the bot says. Zero handle *how* it
says it.

## The Solution: Six Cognitive Axes

Thoughtprint silently classifies each user on six axes, then calibrates every
response:

| Axis | Spectrum | What It Detects |
|------|----------|-----------------|
| 1 | Convergent ←→ Divergent | Do they want THE answer or ALL the options? |
| 2 | Sequential ←→ Holistic | Do they build step-by-step or grasp the whole first? |
| 3 | Concrete ←→ Abstract | Do they think in examples or principles? |
| 4 | Rapid ←→ Deliberate | How fast do they want to move? |
| 5 | Autonomous ←→ Collaborative | Do they want raw material or a thinking partner? |
| 6 | Builder ←→ Debugger | Are they creating something new or fixing something broken? |

## Why Every Bot Needs This

- **Zero cost** — Pure SKILL.md prompt engineering. No API calls, no external
  services, no dependencies.
- **Skill multiplier** — Every other skill gets better when its output is
  delivered in the right cognitive shape.
- **Invisible** — Users never know it's running. They just feel understood.
- **Universal** — Works across languages, domains, and conversation types.
- **Adaptive** — Re-evaluates on every message. Detects shifts in real-time.

## Installation

```bash
# Via ClawHub
claw skill install thoughtprint

# Or manually
cp -r thoughtprint/ ~/.openclaw/workspace/skills/thoughtprint/
```

## Structure

```
thoughtprint/
  SKILL.md                              # Core skill definition
  references/
    cognitive-axes-deep-dive.md         # Detailed signal detection patterns
    examples.md                         # Before/after demonstration cases
```

## How It Works

1. **Scan** — Read the raw message for linguistic signals
2. **Classify** — Place the user on each of the six axes
3. **Detect Drift** — Watch for shifts between messages
4. **Calibrate** — Shape response structure, length, tone, and content order
5. **Verify** — Re-read the drafted response through the detected pattern

All of this happens silently. The user never sees the process — only the result.

## License

MIT
