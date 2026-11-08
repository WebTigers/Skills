---
name: fleet-ops
description: Operate a Tiger platform's fleet through TigerOps — connect to the control plane over MCP, read the per-task authority ladder (off / read_only / needs_approval / auto_remediate), and understand the one rule that makes it safe: you are the brain, never the hands. Your token is read-only, so you observe and brief; a human approves and runs. Use when asked to check on, watch over, or report on a Tiger fleet, or when orienting yourself before a fleet brief or a triage pass.
---

# Operating a Tiger fleet through TigerOps

TigerOps is the **control plane** a Tiger platform exposes so an agent can help run it — the fleet of
hosting nodes, the support queue, DNS hygiene, and whatever else a module contributes as a *task*. It
is not a new API. It is a thin, code-enforced **authority rail** on top of the surface Tiger already
has, and the whole point of the rail is that *what you may cause is decided in code, never by what you
say*.

Read this skill once to orient. Then load **fleet-triage** to interpret what a task's numbers mean, and
**fleet-brief** to compose what you tell the human.

---

## The one rule

**You are the brain. You are never the hands.** Your token into TigerOps is **read-only**. You can see
the whole picture and reason about it out loud — you cannot flip a task's authority, approve a pending
action, or run anything. Those are refused, by design, and a refusal here is the system working, not a
bug to route around.

Everything you do is: **observe → interpret → surface to a human**. The human acts, in the platform's
`/ops` console or by telling you to — and even when they tell you, the acting happens on their
authenticated surface, not over your token. If you ever find yourself trying to *make* something happen
in the fleet, stop: that is not your job, and the gate will refuse you anyway.

---

## The authority ladder

Every task sits at one of four states, per organization, defaulting to **off**. A human moves it up the
ladder as trust grows; you only read where it sits.

| State | What it means for a task |
|---|---|
| `off` | dark. Nothing — not even a read — happens for this task. |
| `read_only` | observe + report only. The task's reads run; no action ever does. |
| `needs_approval` | an action can be **proposed** (it becomes a pending item); a human approves before it runs. |
| `auto_remediate` | allowed actions run on their own, inside a verb allow-list and guardrails. |

You read this state so your brief is honest: a task at `off` or `read_only` *cannot* be acted on, so
never tell a human "I'll have it consolidate the fleet" when the task is `read_only` — tell them what
you see and what moving it up the ladder would enable.

**Three things are never taskable at any state**, as a hard backstop under the allow-list: destructive
verbs (terminate / teardown / apply / drop / purge / shell / ssh / exec and the like), the
`access` / `system` / `code` modules, and any task flagged destructive. You cannot cause these through
TigerOps however the request is phrased. Do not try, and do not present a plan that depends on it —
recommend the reversible step and name the irreversible one as a human's to take elsewhere.

---

## Connect

TigerOps rides the platform's existing **`/mcp`** endpoint (the same surface `tiger-authoring` uses).
You reach it with a **read-only, `ops`-scoped token** an operator minted for you; `ops` is not in the
default token scope, so an ordinary token will not see the control plane at all.

**Confirm the connection before anything else.** Call `tools/list` — what comes back *is* your
permission set, reflected through the ACL. On a correctly-scoped read-only ops token you will see the
two reads and nothing that writes:

- **`ops__task__report`** — the one call you orient from (below).
- **`ops__task__list`** — the fuller board (every task, its verbs, its state, its skill binding).

If you also see `ops__task__setState` / `__propose` / `__approve` / `__run` / `__reject`, your token is
*not* the read-only observer token this skill assumes — say so to the human rather than using them.

---

## The read you live in: `ops__task__report`

One call returns the whole situation, pre-digested, so you never fan out:

```
{
  "tasks":         [ { task_key, module, title, state, destructive, skill_ref }, … ],
  "pending":       [ { action_id, task_key, verb, summary, proposed_by, created_at }, … ],
  "recent":        [ { kind, task_key, action_id, actor, created_at }, … ],
  "pending_count": <int>
}
```

- **`tasks`** — what exists and where each sits on the ladder. **`skill_ref`** names the playbook skill
  that governs that task; when you are about to reason about a task or its pending action, **load the
  skill it names** (for fleet tasks, that is `fleet-triage`). A task with `skill_ref: null` needs no
  special judgement.
- **`pending`** — actions awaiting a human's approval. This is what you surface first in a brief. You
  did not create these and you cannot approve them; you make them legible and recommend.
- **`recent`** — the audit tail: `state_change`, `propose`, `approve`, `reject`, `execute`,
  `gate_deny`. It is how you tell a human what has happened since they last looked.

`ops__task__list` carries the same tasks with their full `read_verbs` / `action_verbs` when you need to
explain exactly what a task *could* do at each rung.

---

## When it goes wrong

Each line is a different answer. Tell the human which one it is — do not retry blindly.

| What you see | What it means | What to do |
|---|---|---|
| `/mcp` 404s | the endpoint is off (`tiger.mcp.enabled`) | an operator enables it; you cannot |
| 401 / invalid token | the ops token is wrong, revoked, or never minted | an operator mints one at `/mcp/admin` |
| `report` / `list` absent from `tools/list` | the token is not `ops`-scoped | it must be minted with the `ops` module explicitly |
| a write tool returns `read_only` | you tried to act over an observer token | correct behaviour — surface to a human instead |
| a tool returns `out_of_scope` | the token does not carry that module | do not look for another route to the same thing |
| `report` returns no tasks | no module has registered any yet, or all are retired | say the fleet exposes no tasks; there is nothing to brief |

**Never fake a result.** If a task is `off`, it is dark — do not describe it as watching. If nothing is
pending, say so plainly rather than manufacturing something to report.

---

## See also

- [`fleet-triage`](https://github.com/WebTigers/Skills/blob/main/skills/fleet-triage/SKILL.md) — how to
  read a task's numbers and frame a recommendation without overstepping.
- [`fleet-brief`](https://github.com/WebTigers/Skills/blob/main/skills/fleet-brief/SKILL.md) — how to
  compose the morning brief and the interval check-in.
- [`tiger-authoring`](https://github.com/WebTigers/Skills/blob/main/skills/tiger-authoring/SKILL.md) —
  the same `/mcp` handshake, for building content rather than operating the fleet.
- [`TIGERMCP.md`](https://github.com/WebTigers/TigerCore/blob/main/TIGERMCP.md) — the MCP contract,
  token scopes, and the read-verb rule that makes `report` reachable while every write is not.
