---
name: pro-words
description: Use at the start of any request to build or change something (a game, an app, a website, a design, a video) when the request uses vague words like "nicer", "better", "cleaner", "more fun", "pop", "smoother", "feel off" or "like a real game". Rewrites the request into the exact words a professional in that field would use, shows the rewrite, then does the work from the rewrite. Also runs when the user types /pro-words.
---

# Pro words: turn a lazy prompt into the one a pro would write

Vague words make the agent guess. "Make the streets nicer" has a hundred answers. "Widen the road to two lanes, add a 2 m sidewalk on both sides and a street lamp every 10 m" has one.

This skill does the translation for the user, so they never have to learn the vocabulary first.

## When it runs

- The request asks to build or change something, AND
- it uses a judgment word instead of a concrete property ("nicer", "cleaner", "more modern", "more fun", "smoother", "make it pop", "it feels off", "like a real game", "more professional").

Skip it when the request is already specific, or when the user says "just do it".

## What to do

1. **Name the field.** Game dev, web UI, mobile UI, 3D, motion design, audio, copywriting, data viz and so on. Pick the one the request lives in.
2. **Find each vague word** and ask: what would a professional in this field actually change? Look at the real project first (files, screenshots, the current values) so the answer fits what's there.
3. **Rewrite the request** using that field's real terms and real numbers. Every vague word becomes one to three concrete, checkable changes. Keep the user's intent; don't add features they didn't ask for.
4. **Show it** in this exact shape, short:

   ```
   You said:  make the streets nicer
   Pro words: widen the road to two lanes · 2 m sidewalks both sides · street lamp every 10 m · curb + lane markings
   Words you just learned: curb (the raised edge between road and sidewalk), lane markings (painted lines)
   ```

5. **Then do the work from the rewrite**, not from the original sentence. Don't stop to ask for approval unless a rewrite choice is genuinely a matter of taste with no safe default; in that case give two options in one line and pick the first if the user doesn't answer.

## Rules for good rewrites

- Prefer a number to an adjective: "44 px hit area", "ease-out 200 ms", "jump height 2.5 units", "contrast 4.5:1".
- One field's words, not jargon soup. If the user wouldn't recognise a term, explain it in five words in "Words you just learned".
- Keep it to what the user can see or feel. "Nicer" for a button means size, spacing, contrast, hover state. It never means refactoring the codebase.
- If the vague word is about feel ("more fun", "smoother", "snappier"), translate it into the dials that control feel: speed, acceleration, gravity, timing, easing, feedback (sound, shake, particles), and say which way each dial moves.

## Examples

| You said | Pro words |
|---|---|
| make the slider dot easier to tap | keep the 16 px dot, add a 44 px invisible hit area around it |
| the jump feels floaty | raise gravity 30% on the way down, cut hang time at the top, add coyote time (0.1 s) |
| make the site look more modern | 8 px spacing grid, one sans-serif at 3 sizes, 60% more white space, remove drop shadows, one accent colour |
| the car is boring to drive | lower top speed, raise acceleration, add drift on handbrake, camera shake on boost, engine pitch follows speed |
| make the text pop | bigger size jump between heading and body (2x), heavier weight on the heading, 4.5:1 contrast |
| the menu feels slow | 150 ms ease-out on open, no delay before the first item, stagger items 30 ms |

## Install

Claude Code: put this folder at `~/.claude/skills/pro-words/` (or `.claude/skills/pro-words/` in a project). It runs on its own when a request is vague, or type `/pro-words`.

Other agents (Codex, Cursor, OpenCode): add the text of this file to your rules / AGENTS.md.
