# Agent Prompt Steroid

![Agent Prompt Steroid](assets/hero.svg)

**Treat prompts like production code: score them, version them, diff them.**

> Proof: transparent scoring across five dimensions, vague-word detection with replacements, snapshots and A/B word diff.
> **Try it: open `index.html`, paste a prompt, apply one fix, compare versions.**

## Problem

Prompts are production code for agents, but they are usually edited in a chat box, never scored, never versioned, and "improved" by gut feeling. A vague word or a missing output format quietly degrades every run.

## Result

A local-first prompt studio: instant structural scoring (clarity, specificity, structure, examples, efficiency), vagueness detection, concrete suggestions, one-click optimization that adds only the missing sections, saved versions with word-level diffs and score deltas, templates, and {{variable}} filling for reusable prompts.

## Try it (30 seconds)

1. Open `index.html` — a deliberately weak sample prompt is scored for you.
2. Click **Optimize prompt** and compare the before/after score.
3. Click **Use optimized as current**, then **Save current as version**.
4. Edit, save another version, and compare the two with the diff view.

No install, no account, no build step: open `index.html` in any modern browser. It works offline, stores data only in your browser's localStorage, and makes zero network calls.

## Features

- Transparent heuristic scoring across 5 dimensions + overall, with token estimate
- Detection of role / task / context / constraints / format / examples / steps / tone / length
- Vague-word detection with concrete replacement advice
- Optimizer: adds missing sections only, tightens filler, optional example + self-check
- Version snapshots in localStorage, restore, delete, A/B compare with word diff
- 4 starter templates, {{variable}} extraction and filling, JSON import/export
- Mobile + keyboard accessible, offline, zero network calls

## Import / export

Use the Export button to download your work as JSON and Import to restore it on any machine. Nothing is uploaded anywhere.

## Tests

```bash
node tests/test.js
```

The tests extract the real engine embedded in `index.html` and verify it directly — no duplicated logic.

## Honest limits

Scores are heuristics about prompt structure, not a measurement of model output quality. A higher score usually helps, but the only real proof is running both versions on your actual inputs. Token counts are estimates (~4 characters per token) and vary by model tokenizer.
