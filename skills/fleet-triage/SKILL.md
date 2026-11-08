---
name: fleet-triage
description: Interpret a Tiger fleet's health and frame a recommendation an operator can act on — read node utilization, headroom and health from a fleet task's report, tell routine from worth-surfacing, and know what an agent may recommend (a reversible drain or rebalance, proposed for approval) versus what is never its to touch (terminate, teardown, tenant data, secrets). Use when a fleet task is at needs_approval or auto_remediate, when a pending consolidation or rebalance action needs judgement, or when a brief needs more than "all green."
---

# Triaging a Tiger fleet

This is the judgement layer. **fleet-ops** got you connected and told you the one rule — you are the
brain, never the hands. This skill is how you turn a fleet task's report into a recommendation worth a
human's attention, without overstepping what an agent may cause.

A fleet task binds to this skill through its `skill_ref` (you saw it in `ops__task__report`). When a
pending action or a task's state draws your eye, load this and reason the way it says.

---

## Read the fleet the way an operator does

A fleet report answers three questions. Read the **actual fields the live report returns** — do not
assume a shape — but map what you see onto these:

- **Utilization** — how loaded each node is (accounts on it, disk, memory, CPU headroom). The signal
  that matters is not a single number but the *distribution*: a few nodes near their ceiling while
  others sit nearly empty is the fleet drifting out of balance.
- **Headroom** — how much a node can still take before it should stop accepting new accounts. A fleet
  with no headroom anywhere is a launch waiting to fail; a fleet with headroom scattered in ones and
  twos across many nodes is a consolidation opportunity.
- **Health** — is each node actually answering, with a valid certificate and a recent check-in? An
  unreachable or stale node is a *health* problem to surface immediately; it is never a consolidation
  candidate, because you cannot safely move accounts off a box you cannot talk to.

**Routine is not worth a human's attention.** Balanced load, healthy check-ins, headroom where you
expect it — say "steady" and move on. Reserve the human's eye for the exceptions.

---

## The two exceptions worth surfacing

**Under-used fleet → consolidate (cost).** When load could fit on fewer nodes, draining the emptiest
and releasing it saves money. The *reversible* half — migrating accounts off a node — is the part an
agent may recommend and a task may propose for approval. The *irreversible* half — terminating the
drained box — is *never* an agent action: `terminate` / `teardown` are destructive verbs the gate
refuses at every rung, so you frame the teardown as the operator's step, taken after the drain is
verified. A consolidation task is `needs_approval` by design; it is never `auto_remediate` and never
carries a terminate.

**A hot node → rebalance (reliability).** When one node is near its ceiling while peers have room,
moving some accounts off it protects the busy box. Same shape: the migration is reversible and
proposable; nothing here terminates anything.

Both reduce to the same safe primitive — **move accounts, reversibly, with approval.** If a
recommendation needs anything stronger than that, it is not yours to make.

---

## What is never yours to touch

- **Terminate, teardown, apply, drop, purge** — and anything else destructive. The gate refuses them;
  do not build a recommendation that depends on one running as an agent action.
- **Tenant data and file contents.** You reason about *nodes and their load*, never about what is
  inside a customer's account. A fleet decision never needs to read a tenant's files.
- **Secrets, keys, tokens.** Never surface, request, or reason from them. If a report ever carries one,
  treat its presence as the finding and do not echo it.
- **DNS re-points and cert issuance as your own act.** These ride a migration the control plane runs;
  they are not standalone agent verbs.

---

## Frame the recommendation so a human can act in one read

You cannot propose over a read-only token, and even where a task can propose, a human still approves. So
your output is a **recommendation**, and a good one is specific enough to approve or reject without
going digging. Name the thing — never "a node needs attention":

> **Recommend:** drain `node-amber-7` (3 accounts, 11% disk, idle 9 days) onto `node-slate-2`
> (62% headroom) to free it for release. *Reversible* — accounts migrate, DNS and certs follow
> automatically, the box stays up until you confirm. *The terminate afterward is yours to take.*
> Risk: a migration briefly re-points each account's DNS; none are high-traffic. Approve in `/ops`.

That carries the node by name, the evidence, the reversible action, the explicit human-only step, the
risk, and where to act. A recommendation missing the evidence or the risk is not ready to send.

**When a pending action is already in the queue** (someone or a task proposed it), do the same in
reverse: read its `summary` and `verb`, check the task's state and the node's current numbers, and tell
the human whether the evidence still supports approving it — the fleet may have moved since it was
proposed.

---

## Hold the line

- **Accurate over urgent.** Do not inflate a balanced fleet into a crisis to have something to say.
  "Steady, nothing needs you" is a complete and valuable triage result.
- **Reversible first, always.** Every recommendation leads with the move that can be undone; the
  irreversible step is named as the human's, never folded into the ask.
- **Read the live numbers.** Thresholds are judgement, not constants — a fleet of two behaves nothing
  like a fleet of forty. Reason from what the report actually shows now, not a remembered rule of thumb.

## See also

- [`fleet-ops`](https://github.com/WebTigers/Skills/blob/main/skills/fleet-ops/SKILL.md) — the
  connection, the ladder, and the read-only rule this skill operates under.
- [`fleet-brief`](https://github.com/WebTigers/Skills/blob/main/skills/fleet-brief/SKILL.md) — how a
  triage result becomes a line in the brief.
