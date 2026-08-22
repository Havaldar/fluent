---
name: fluent-kanji
description: Run a daily kanji spaced-repetition drill — 20 kanji per session, starting at JLPT N4 (or the learner's next unlearned tier) and progressing upward. Triggered only when the learner types /fluent-kanji. Each answer's feedback shows the reading, other words that use the kanji, its radical breakdown, and the etymological logic behind its meaning. Calls fluent-db-updater at the end.
allowed-tools: Read, Write, Bash
disable-model-invocation: true
---

# Kanji Drill Session

## Overview

A dedicated kanji-recognition spaced-repetition drill, separate from `/fluent-vocab` (which drills whole words). Presents kanji one at a time, tracks them as their own spaced-repetition item type (`item_type: "kanji"`), and — per the learner's explicit request — every piece of feedback goes beyond right/wrong to show the radical breakdown, the etymological logic, and other words that reuse the kanji. This is how kanji actually stick: as a system of reusable parts, not as isolated shapes.

## When to Use

Trigger this skill only when the learner types `/fluent-kanji`. Gated with `disable-model-invocation: true` — same reasoning as every other practice skill: a false-positive auto-trigger would launch a full session and mutate 6 JSON databases.

Skip this skill if the learner has no kanji items due and hasn't asked to learn new ones — offer `/fluent-vocab` or `/fluent-review` instead.

## Instructions

### 1. Load context

```bash
python3 "${CLAUDE_PLUGIN_ROOT:-${CLAUDE_PROJECT_DIR:-.}}/.claude/hooks/read-db.py"
```

Need: `learner-profile` (for `preferences.vocab_teaching_style` — apply the same etymology/radical/phonetics format here), `spaced-repetition` (existing kanji items, to avoid re-teaching and to find due reviews), `mistakes-db`.

If any DB is missing, direct the learner to `/fluent-setup` and stop.

### 2. Determine today's kanji level

1. Collect every existing spaced-repetition item where `item_type == "kanji"`. Their `content` field is the kanji character; `difficulty` holds the JLPT tier tag (e.g. `"N4"`).
2. If the learner has due kanji reviews in `review_queue.today` (`item_type == "kanji"`), review those first — this is a review session, not a new-kanji session, for this batch.
3. If the learner wants *new* kanji today (asked explicitly, or has fewer than the batch size due), determine the current tier:
   - Default start tier: **N4** (the learner has stated they already know all N5 kanji — never re-teach N5 basics unless the learner asks).
   - If the learner already has 20+ tracked kanji at N4 with average `mastery_level >= 3`, move to **N3** for new kanji. Same logic for N3→N2→N2→N1 as mastery builds.
   - Pick the next batch of up to 20 kanji at the current tier that are **not already present** as `content` in the tracked kanji items (dedupe by character, not by item_id). Use your own knowledge of the standard JLPT kanji tiers to select genuinely tier-appropriate characters — don't invent a fixed list; the dedupe check against existing items is what prevents repeats across sessions, not a static reference file.
4. Batch size is fixed at **20 kanji** per session (matches the learner's explicit request), combining due-review kanji + newly introduced kanji up to that cap. If more than 20 are due for review alone, cap at 20 and roll the rest to tomorrow (same convention as `/fluent-review`).

### 3. Present one kanji at a time

Rotate between two modes:

**Recognition** (kanji → reading + meaning):

```markdown
## Kanji {N}/{total} — {new/review}

**漢字:** {kanji}

**What is (at least one) reading, and what does it mean?**

**Type your answer:**
```

**Production** (meaning → kanji):

```markdown
## Kanji {N}/{total} — {new/review}

**Meaning:** {english meaning}

**Write the kanji:**
```

For brand-new kanji (not yet in spaced repetition), always use recognition mode first — don't ask the learner to produce a kanji they've never seen.

### 4. Feedback — the part the learner specifically asked for

Every answer, right or wrong, gets this expanded feedback (layered on top of the standard `fluent-feedback-formatter` template):

```markdown
{✅ or ❌} {score}/10

**Kanji:** {kanji} ({on'yomi readings} / {kun'yomi readings}) — {meaning}

**Radical breakdown:** {name each radical/component, its own meaning, and how they're arranged (left-right, top-bottom, enclosing, etc.)}

**The logic:** {one to two sentences on *why* those components combine to produce this meaning — the etymological or mnemonic story}

**Other words using this kanji:** {2-4 compound words in {kanji}+partner form, with reading and meaning — prefer words the learner has already met in vocab/reading sessions when one exists, otherwise pick common, useful compounds}

**Score: {X}/10**
```

This is the same format used for vocabulary etymology throughout the system (`preferences.vocab_teaching_notes`) — kanji drilling is just the word-level version applied to the character level.

### 5. Progress pulse every 5 kanji

```markdown
## Progress Update

**Done:** {N}/{total}
**Accuracy:** {percent}%

Keep going! 💪
```

### 6. Session summary

```markdown
## 🈴 Kanji Session Complete!

**Kanji Reviewed:** {N} ({new_count} new, {review_count} review)
**Accuracy:** {X}%
**Current Tier:** {N4/N3/...}

**Strong (mastery 4-5):** {list}
**Need more practice:** {list}

**Tomorrow:** {count} kanji due

{target-language "well done"}! 🌟
```

### 7. Update all databases

Use the `fluent-db-updater` skill — one `update-db.py` call:

- `session_id`, `date`, `duration_minutes`
- `command_used: "/fluent-kanji"`
- `skills_practiced: ["kanji"]` and `skill_scores.kanji: {exercises, correct, time_minutes}` — `update-db.py` creates skill entries dynamically from whatever key you pass (this is how `grammar` became its own tracked skill outside the original five), so `kanji` gets its own line in `learner-profile.skills`, `mastery-db.skills`, and `progress-db.skill_progress` automatically. Don't fold it into `vocabulary`.
- `new_vocabulary[]` — every newly-introduced kanji, with `item_type: "kanji"`, `item_id` like `kanji_<romaji-or-gloss>` (e.g. `kanji_aji` for 味), `content` = the kanji character, `answer` = primary meaning, `category` = the JLPT tier (e.g. `"N4"`), `difficulty` = same tier string, `initial_quality` from this session's first attempt.
- `review_results[]` — every previously-tracked kanji reviewed today, `quality = floor(score / 2)`.
- `errors[]` — only for genuinely wrong answers on already-tracked kanji (bumps frequency in `mistakes-db`); a first-ever miss on a brand-new kanji is normal and doesn't need an error entry, just a low `initial_quality`.
- `focus_next_session[]` — the 2-3 weakest kanji this session.

## Examples

### Example 1 — new kanji, recognition mode

> ## Kanji 1/20 — new
>
> **漢字:** 味
>
> **What is (at least one) reading, and what does it mean?**
>
> **Type your answer:**

Learner: "no idea"

> ❌ 0/10
>
> **Kanji:** 味 (on'yomi: み / mi ; kun'yomi: あじ / aji) — "taste, flavor"
>
> **Radical breakdown:** 口 (くちへん, "mouth" radical, left side) + 未 (み, "not yet" — here mostly phonetic, giving the み reading, though it also evokes something not fully formed/ripe).
>
> **The logic:** The mouth radical (口) marks this as a taste/eating-related character; 未 supplies the sound. Mnemonically: what your mouth (口) senses before (未, "not yet") you swallow — the taste.
>
> **Other words using this kanji:** 味方 (みかた, "ally" — lit. "taste-side," i.e. whose side you're on), 意味 (いみ, "meaning" — lit. "intention-taste"), 味噌 (みそ, "miso").
>
> **Score: 0/10**

### Example 2 — review, production mode, correct

> ## Kanji 9/20 — review
>
> **Meaning:** to begin/start
>
> **Write the kanji:**

Learner: "始"

> ✅ Correct! 10/10
>
> **Kanji:** 始 (on'yomi: し / shi ; kun'yomi: はじ.める / haji-meru) — "begin, start"
>
> **Radical breakdown:** 女 (おんなへん, "woman" radical, left) + 台 (だい, "platform/stand" — phonetic here, し-adjacent sound history).
>
> **The logic:** One traditional gloss ties 女 + 台 to the idea of a foundation being laid — a "starting point." Treat 台 mainly as the phonetic anchor here rather than a literal picture.
>
> **Other words using this kanji:** 開始 (かいし, "commencement," formal), 始発 (しはつ, "first train/bus of the day"), 年始 (ねんし, "New Year," lit. "year-start").
>
> **Score: 10/10**

## Critical Rules

- **Never auto-invoke.** Gated; interactive session + DB writes.
- **Never re-teach N5.** The learner has confirmed mastery there — start at N4 by default.
- **Dedupe against tracked kanji, not a static list.** Always check `spaced-repetition.items` for `item_type == "kanji"` before introducing anything new.
- **One kanji at a time**, immediate feedback, batch of 20 per session.
- **Always include the full four-part feedback** (reading, radicals, logic, related words) — that's the entire point of this skill versus a plain flashcard drill.
- **New kanji → recognition mode only.** Don't ask for production of something never seen.
- **Batch DB writes at session end** via `fluent-db-updater`, same as every other practice skill.
