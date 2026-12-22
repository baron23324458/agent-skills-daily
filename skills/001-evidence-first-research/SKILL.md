---
name: evidence-first-research
description: Answer factual questions from verified sources instead of memory. Use when the user asks about current events, prices, schedules, statistics, product specs, or any claim that could be stale, contested, or consequential. Triggers include "is it true that", "what is the latest", "how much does X cost now", "check whether", and any request where being wrong would cost the user money, time, or credibility.
---

# Evidence-First Research

## Purpose

Agents fail research tasks in a predictable way: they answer from training
memory, dress the answer up with confident formatting, and never check whether
the fact is still true. This skill inverts that. Every load-bearing claim gets
a source, every source gets a freshness check, and uncertainty is reported as
uncertainty — never smoothed over.

## When to Use

- The answer depends on facts that change: prices, availability, schedules,
  versions, rankings, weather, scores, exchange rates.
- The user is about to act on the answer: buy, book, publish, invest, cite.
- The claim is contested or surprising.
- The user explicitly asks you to verify, check, or research something.

## When NOT to Use

- Pure opinion, taste, or creative work ("write a poem about the sea").
- Stable textbook knowledge with no decision riding on it.
- The user asked for a quick brainstorm and speed matters more than precision.
  In that case, say the answer is from memory and unverified.

## Workflow

### 1. Extract the load-bearing claims

Rewrite the question as a list of discrete claims that must be true for the
answer to be correct. Example — "Is the train to Bandung still running at
7 AM and how much is a ticket?" becomes:

- A train on that route departs at 07:00 on the relevant date.
- The ticket price for the requested class is X.
- Tickets are actually bookable, not merely listed.

If a claim's falseness would not change the answer, it is decoration — skip it.

### 2. Rank claims by consequence

Verify first the claims that are (a) most likely to have changed and
(b) most expensive to get wrong. A stale price outranks a stale founding year.

### 3. Go to the primary source

Prefer, in order:

1. The official source (the operator, vendor, agency, or publisher itself).
2. A reputable aggregator that shows its own update timestamp.
3. Reporting from outlets with named authors and correction policies.
4. Forums and social posts — useful as leads, never as proof.

A search-result snippet is a lead, not a source. Open the page.

### 4. Check freshness explicitly

For each source, record: *when was this published or last updated, and does
that cover the date the user cares about?* A page fetched today can still
contain last year's price. If no date is visible, treat the fact as
unverified until corroborated.

### 5. Cross-check anything surprising

If one source says something that contradicts the others — or contradicts
common sense — get a second independent source before believing either.
"Independent" means not copying the same press release.

### 6. Separate fact, inference, and gap

Structure the answer so the user can see the seams:

- **Verified:** claim + source + date checked.
- **Inferred:** what you concluded from verified facts, labelled as inference.
- **Unknown:** what you could not verify, and what would settle it.

### 7. State the check conditions

Volatile facts are only true under conditions. Name them: the date, location,
quantity, variant, or account the check applied to. "Rp150.000" is incomplete;
"Rp150.000 for economy class on 2026-12-25, checked 2026-12-22" is an answer.

## Guardrails

- **Never invent identifiers.** Order numbers, booking codes, SKUs, and URLs
  come from a source or they do not appear.
- **Never call data "live" or "current"** unless you retrieved it in this
  session and the source itself is current.
- **Absence of evidence is not evidence of absence.** An empty search result
  or a blocked page does not prove something is sold out, closed, or
  discontinued. Say what you actually checked.
- **Do not average away disagreement.** If sources conflict, show the
  conflict and which source you trust more, and why.
- **Quote sparingly.** Paraphrase; link to the source instead of reproducing it.

## Examples

**Bad:** "The ticket costs about Rp150.000 and the train leaves at 7 AM."
*(From memory, undated, unconditioned, "about" doing heavy lifting.)*

**Good:** "Checked today (2026-12-22) on the operator's booking page: the
07:00 departure runs on 2026-12-25 and economy tickets are Rp150.000 and
bookable. The 07:00 on 2026-12-26 is already sold out, so the date matters."

## Quality Checklist

- [ ] Every load-bearing claim has a named source.
- [ ] Each source's freshness was checked against the user's date.
- [ ] Surprising claims were cross-checked with an independent source.
- [ ] Facts, inferences, and unknowns are visibly separated.
- [ ] Conditions (date, place, variant, quantity) are stated.
- [ ] Nothing is labelled "current" that was not retrieved this session.
