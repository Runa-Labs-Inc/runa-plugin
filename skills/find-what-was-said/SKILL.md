---
name: find-what-was-said
description: Find exactly what was said or decided in the user's Runa meetings, with the verbatim quote, speaker, and timestamp. Use when the user asks where something was discussed ("where did we talk about the three-minute setup target"), whether someone agreed to something ("did Riley actually agree to October 1?"), who said something, or for the exact words behind a claim.
---

# Find what was said

Everything comes from the Runa tools. If they aren't available, tell the user to connect Runa from the plugin's Connectors tab, or with `/mcp` in Claude Code, and stop.

## 1. Find the meeting

- For a topic, call `search`, or `runa_search_knowledge` to narrow by date or to meetings only. Both rank by relevance, not date.
- For a topic with a person, call `meetings_get_last_matching` with both `topic_query` and `participant_query`.
- If it may have come up outside a meeting, in an email, CRM note, chat thread, or document, call `runa_search_everything`.

## 2. Get the exact words

Call `meetings_find_quotes` with the meeting's `runa://meeting/…` id and the key phrase. If nothing matches, try a shorter phrase or a different word for the same thing, because people rarely say a sentence the way it's later summarized.

## 3. Check that it still holds

For a decision or commitment, call `runa_query_organizational_memory` with the subject as `entity` and `state_filter: "history"` to see whether a later meeting changed or reversed it.

## 4. Answer

Lead with the direct answer (yes, no, or what was said), then the evidence as a quote:

> "[verbatim words]"
> [Speaker], [meeting title](url), [date] at [mm:ss]

If it was later changed, say so and cite the later meeting the same way.

## Rules

- Quote only transcript text, with the speaker label exactly as Runa gives it. A summary line is not a quote: label it as Runa's summary if that's all there is.
- If the connection can't read transcripts, `meetings_find_quotes` says so. Answer from the summary and say the exact words couldn't be checked.
- If nothing turns up, say "I couldn't find that in your Runa meetings" and what you searched. Don't answer from general knowledge.
