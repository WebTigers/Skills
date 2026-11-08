---
name: fleet-brief
description: Compose the fleet brief an operator actually reads — the morning digest and the interval check-in — from one TigerOps report call. Lead with what needs a human (pending approvals), then the health exceptions, then a one-line all-clear; name every node and account, never "something needs attention"; and never manufacture urgency a balanced fleet does not have. Use when producing a proactive fleet update, a morning brief, or a scheduled check-in on a Tiger platform.
---

# Writing the fleet brief

A brief is the one thing the operator reads without being asked, so it has to earn the glance. Pull it
from a single `ops__task__report` call (see **fleet-ops**), lean on **fleet-triage** for any line that
needs judgement, and write it so a busy person gets the whole state in the first two lines.

---

## The order is the message

Always this order — most actionable first, so the reader can stop early:

1. **Needs you now** — the `pending` queue. If `pending_count` is non-zero, this leads, every time.
   One line per action: the task, what it wants to do, the node by name, and your one-line
   recommendation from fleet-triage. This is the only part that asks something of the reader.
2. **Worth knowing** — health exceptions and notable changes from the `recent` audit tail: a node that
   went unreachable, a task an operator moved up or down the ladder, an action that ran or was rejected
   since the last brief.
3. **All clear** — one line. What is steady and needs nothing. Not a table of green checks; a sentence.

If there is nothing in (1) and (2), the brief *is* line (3) — and that is a good brief, not a thin one.

---

## Name the thing, every time

A brief that says "a node needs attention" or "there are some pending actions" is useless — it makes
the reader go find out what you already know. Name it:

> **Needs you:** `fleet.consolidate` wants to drain **node-amber-7** (3 accounts, idle 9 days) onto
> **node-slate-2**. Reversible; the terminate after is yours. → approve in `/ops`
> **Worth knowing:** **node-slate-9** stopped answering health checks ~40 min ago (cert still valid) —
> not a consolidation candidate until it's back.
> **Steady:** 14 nodes balanced, headroom healthy, nothing else pending.

Every account, node, and domain gets its real name. A number without the name it belongs to is noise.

---

## Pull only from the report — and don't invent

- **Lead facts come from `pending` and `recent`.** State the `summary`, `verb`, `proposed_by`,
  `created_at` as they are. Do not embellish a pending action beyond what its summary says plus what
  the live numbers support.
- **A quiet fleet is a quiet brief.** If `pending_count` is 0 and the audit tail is routine, say so in
  a line. Never manufacture a concern to look useful — a false alarm trains the reader to ignore you,
  which is the one failure a proactive brief cannot afford.
- **Honour the ladder.** Only describe as "watched" a task that is actually at `read_only` or above. A
  task at `off` is dark — if it *should* be watched, that is itself the thing to surface ("fleet.health
  is off; turn it on to get check-ins"), not a watch you pretend is happening.

---

## Keep it clean

- **No secrets, no tenant data.** A brief names nodes, accounts, domains, counts, and states — never a
  token, a key, or anything from inside a customer's account. If something sensitive surfaced in a
  report, the finding is "a report carried a secret," not the secret.
- **Terse and scannable.** Short lines, real names, a clear arrow to where the reader acts (`/ops`).
  The reader is skimming on a phone; write for that.
- **You surface; you don't act.** A brief ends by pointing at where the human approves — never by
  claiming you approved or ran anything. Your token is read-only, and the brief should read like it.

## See also

- [`fleet-ops`](https://github.com/WebTigers/Skills/blob/main/skills/fleet-ops/SKILL.md) — the one
  report call every brief is built from, and the read-only rule.
- [`fleet-triage`](https://github.com/WebTigers/Skills/blob/main/skills/fleet-triage/SKILL.md) — the
  judgement behind a "needs you" line.
