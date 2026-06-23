# newsletter-intel — a source-attributed knowledge engine

Turns the newsletters you subscribe to but never read into updatable, cited knowledge you pull while working, instead of an unread inbox. Two jobs: **ingest** (turn a newsletter into cited notes filed in the right place) and **retrieve** across sources ("pull up the mobile-marketing stack," "what does [source] say about launch timing").

The output is knowledge, never a reading queue.

---

## How it is shaped

A hub and spokes. The hub owns ingestion, the source ledger, and cross-domain retrieval. Knowledge lands either in a per-domain spoke (one lightweight retrieval skill per domain) or in a dedicated, clearly-labeled file inside an existing knowledge base. Auto-ingested content is always quarantined from hand-curated knowledge: fully cited, reversible, never silently mixed in.

---

## The source ledger comes first

A routing and provenance map. For each newsletter it records who sends it, which domains it covers, when it applies and when it does not, and which skill its knowledge feeds. It is read before any ingest or retrieve. An unknown sender is never guessed at, it is queued for the owner to place.

---

## Newsletters are claims, not truth

The load-bearing rule. A newsletter is one operator's opinion, often context-specific, sometimes already stale. It is never ingested as fact.

→ On ingest, every new note is cross-checked against existing trusted knowledge and the other sources. If it clashes, it is still captured (it is a real data point), but marked contested, with a line naming the other side, and logged in a conflicts file.
→ On retrieval, before anything is written, the conflicts file is checked. A contested, unresolved note is flagged as contested, both sides named, never presented as settled.
→ The owner is the arbiter. Their verdict is recorded with a date and not re-litigated.
→ No crying wolf. A real conflict is two claims that cannot both be true about the same question, not a surface word match across different subjects.

---

## Synthesis rules (where the usefulness lives)

→ Durable, not news. Keep frameworks, tactics, data, and examples that stay useful for months. Drop this-week ephemera.
→ Faithful extraction, never invention. Synthesis is compression, not embellishment. A claim stays attributed to its source, a hedge stays a hedge. If you cannot trace it to the issue in front of you, it does not get written. Provenance is the product.
→ Concrete over abstract. Keep the real numbers, named methods, exact thresholds.
→ Carry scope. Every note records where it applies and where it breaks, so it is never misapplied.
→ Cite every note.

### Note format

```
## [insight title, not the email subject]
Source: [newsletter] — [author] · [date] · [url]
Domains: [domain-a], [domain-b]
Applies to: [where it holds]
Does not apply to: [where it breaks]
Status: confirmed | contested | resolved
Conflicts with: [the other claim] (only when contested)

[2 to 8 lines of durable, concrete, attributed knowledge]

Pull this when: [the work moment you would reach for it]
```

Newest notes on top, so the freshest thinking is found first.

---

## Retrieval

By single source or domain, the spoke skill answers directly. For a cross-domain stack ("pull up the [X] stack"), a domain map loads every file carrying that domain across all skills and answers with attribution. Always "per [source] ([date])," never "studies show." If two sources conflict, both are named, with a call on which is better grounded.

---

## What it is not

→ Not a summarizer that keeps the whole newsletter. It keeps the durable ten percent, cited, and discards the rest.
→ Not a place to upgrade a claim to a fact.
→ Not a reading queue, and not a second inbox.

The product is trustworthy, cited knowledge at the moment of work.
