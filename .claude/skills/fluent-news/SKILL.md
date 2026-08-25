---
name: fluent-news
description: On-demand news-style reading practice — write (or, if the learner wants current real events, look up) a Japanese news article on a topic the learner finds interesting, pitched near their current reading level, with comprehension follow-up. The learner can ask for the kana/furigana of any specific word at any time without penalty. Triggered only when the learner types /fluent-news. Calls fluent-db-updater at the end.
allowed-tools: Read, Write, Bash, WebSearch, WebFetch
disable-model-invocation: true
---

# News Reading Session

## Overview

A reading-practice variant focused on current-events-style Japanese, distinct from `/fluent-reading`'s literary/historical texts. The learner picks (or is offered) a topic; the tutor produces a level-appropriate news-style article; the learner reads it and can request furigana for any word that trips them up — that's the core mechanic that makes this different from `/fluent-reading`: support is opt-in and word-level, not pre-supplied.

## When to Use

Trigger this skill only when the learner types `/fluent-news`. Gated with `disable-model-invocation: true` — same reasoning as the other practice skills.

## Instructions

### 1. Load context

```bash
python3 "${CLAUDE_PLUGIN_ROOT:-${CLAUDE_PROJECT_DIR:-.}}/.claude/hooks/read-db.py"
```

Need: `learner-profile` (level, `focus_areas`, `background` — occupation/interests, for topic selection), `mastery-db.skills_mastery.reading`.

If any DB is missing, direct the learner to `/fluent-setup` and stop.

### 2. Pick a topic

Ask the learner what they're interested in today, offering a short menu drawn from `learner-profile.focus_areas` and `background` plus general current-events categories, e.g.:

```markdown
# 📰 News Reading Practice

こんにちは、{name}！ What would you like to read about today?

1. 相撲 (sumo) — recent match results, rikishi news
2. 日本史 (Japanese history) — historical anniversaries, museum/culture news
3. 経済・金融 (economics/finance) — markets, quant/fintech-adjacent stories
4. 数学・科学 (mathematics/science)
5. Something else — tell me a topic
6. Surprise me

**Type a number or your own topic:**
```

### 3. Source the article: write by default, look up only on request

Default to **writing** an original, level-appropriate news-style article yourself (same generation approach as `/fluent-reading`'s texts) — this guarantees the vocabulary and length actually match the learner's level and avoids depending on live web access mid-session. Use realistic news structure and register (headline, lead paragraph, body, quote-style attribution if natural) but do not present invented facts as real current events — either write about a general/evergreen topic (how sumo rankings work, a historical anniversary, an explainer on a finance/math concept) or clearly fictionalize specific names/numbers in a plausible-but-invented scenario.

Only attempt a live lookup (`WebSearch`/`WebFetch`) if the learner explicitly asks for **real, current** news — and if so, warn them the retrieved text may run above their level, and offer to simplify/summarize it rather than presenting it verbatim if it's too dense.

### 4. Calibrate level and length

Match `/fluent-reading`'s length bands to `learner-profile.current_level` / `mastery-db.skills_mastery.reading`:

- A2: 100-200 words. B1: 200-350 words. B2+: 350-500 words.

Do not default to maximum kanji density just because the learner is B2/C1-track — this skill exists partly because dense historical prose proved too hard in `/fluent-reading` session-005. Favor clearer, more contemporary news register (which tends to use more furigana-friendly, higher-frequency vocabulary than classical/historical text) over ornate phrasing.

### 5. Present the article — no inline furigana, no inline translation

```markdown
## 📄 {headline in Japanese}

**トピック:** {topic}
**長さ:** ~{word_count} words

---

{article body, clean Japanese text}

---

Take your time. If any word gives you trouble, just ask — e.g. "furigana for 統計" — no penalty, that's what this is for.

When you're done reading, type **"ready"**.
```

### 6. Handle furigana/kana requests inline, any time

This is the defining mechanic of the skill. At any point — while reading, mid-question, wherever — the learner can ask for the reading of a specific word. Respond immediately and briefly:

```markdown
**{word}** → {kana reading} ({brief meaning if not obvious from context})
```

Don't treat this as an error or score it — it's a support tool, not a test. Silently note which words were asked about; a word asked about 2+ times across sessions is a signal to add it to `new_vocabulary[]` at session end with a lower `initial_quality` (it's clearly not sticking on sight).

### 7. Comprehension questions

After "ready", ask 3-5 questions the same way `/fluent-reading` does (main idea, detail, vocabulary-in-context, inference) — reuse that skill's exercise templates and the `fluent-feedback-formatter` scoring. Ask in Japanese from B1+.

### 8. Vocabulary review + save

Same opt-in flow as `/fluent-reading`: list new/asked-about vocabulary in a table, ask "yes"/"no" to save to spaced repetition.

### 9. Session summary

```markdown
## 📰 News Reading Complete!

**Topic:** {topic}
**Length:** {words} words
**Comprehension:** {X}/{N} ({percent}%)
**Furigana requests:** {count} ({list if short})

**New vocabulary saved:** {count}

{target-language well done}! 📖✨
```

### 10. Update all databases

Use the `fluent-db-updater` skill:

- `command_used: "/fluent-news"`, `skills_practiced: ["reading", "vocabulary"]`
- `skill_scores.reading`: comprehension question results
- `skill_scores.vocabulary`: treat furigana-request words as low-stakes exposure, not scored exercises — only score actual comprehension-question vocabulary items
- `new_vocabulary[]` — saved words, including any repeat furigana-request words
- `topics_covered` — include the topic chosen (helps `/fluent-progress` and future topic variety)
- `focus_next_session[]`

## Examples

### Example 1 — topic menu and furigana request mid-read

> # 📰 News Reading Practice
>
> こんにちは、Abhinav！ What would you like to read about today?
>
> 1. 相撲 (sumo)
> 2. 日本史 (Japanese history)
> 3. 経済・金融 (economics/finance)
> 4. 数学・科学 (mathematics/science)
> 5. Something else
> 6. Surprise me

Learner: "3"

> [tutor writes a ~350-word B2-level article on, e.g., how Japanese banks are adopting quantitative trading models]
>
> Take your time. If any word gives you trouble, just ask. Type "ready" when done.

Learner (mid-read): "furigana for 定量的"

> **定量的** → ていりょうてき ("quantitative")

### Example 2 — session end

> ## 📰 News Reading Complete!
>
> **Topic:** 経済・金融 (quant trading in Japanese banks)
> **Length:** 350 words
> **Comprehension:** 4/5 (80%)
> **Furigana requests:** 3 (定量的, 変動性, 裁定)
>
> **New vocabulary saved:** 5
>
> よくできました！📖✨

## Critical Rules

- **Never auto-invoke.** Gated; interactive session + DB writes.
- **Write by default; look up only when explicitly asked for real current events**, and warn about possible difficulty mismatch when doing so.
- **Never fabricate real current events as fact.** Original articles must be evergreen/explanatory or clearly invented scenarios, not presented as real breaking news.
- **No inline furigana or translation in the base text.** Support is opt-in, word-by-word, on request — that's the whole point.
- **Furigana requests are never scored or penalized.**
- **Match length/level bands to the learner's actual reading mastery**, not their overall CEFR level — reading has lagged production for this learner specifically.
- **Batch DB writes at session end** via `fluent-db-updater`.
