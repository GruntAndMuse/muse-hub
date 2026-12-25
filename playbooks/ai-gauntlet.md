# AI Gauntlet — multi-model review workflow

Practice notes for people designing assistant workflows, from one
working setup — adapt to your own.

**Status:** living playbook. Seeded 2026-10-10 from the med-tracker gauntlet.
**Rule:** public/FOSS code only in cloud AIs. Pre-public code waits for the
local LLM on the PC node.

## The method

1. Pick the target. Web apps: pass the source files. Python pipelines: pass
   scripts + architecture doc.
2. Same prompt to every runner, same files. No per-AI customization — the
   point is comparing raw capability.
3. Runners (free tiers): whatever free tiers you can reach. The
   original lineup, as a snapshot from late 2026 that will rot:
   Gemini (via AI Studio), DeepSeek, ChatGPT, DuckAI; Perplexity was
   unreachable from that setup at the time. Most runners need
   logins, held by the operator.
4. Collect verbatim responses. Synthesize: rank by severity, dedupe, note
   which runner found what (this feeds a running note of which
   runner is strong at what kind of review).
5. File real bugs in the project's tracker. Don't let reviews rot.

The two prompts below are example prompt text to paste into each
runner — fill in the bracketed fields for your own project.

## Prompt A — web app (single/multi-file, offline-first)

---
Review this offline-first [APP TYPE] ([FILES] — no server, no telemetry, all
data on-device). [USER CONTEXT: who uses it, where, key UX insight].

Give me:
1. BUGS: anything broken, edge cases, or logic errors you spot in the code
2. GUI: concrete improvements for [USER CONTEXT] — specific changes, not generic advice
3. FEATURES: 3-5 new features they'd actually want, ranked by value
4. OFFLINE: holes in the offline story — what breaks with no signal?
5. Keep it practical — this is a [WORKING TOOL], not a demo. Be blunt.
---

## Prompt B — Python CLI pipeline

---
Review this FOSS Python pipeline: [NAME] — [ONE-LINE PURPOSE]. [N] scripts
([SCRIPT LIST]) + ARCHITECTURE.md describing the design.

Context: [DOMAIN]. Core philosophy: [PHILOSOPHY]. Runs local, no telemetry,
no cloud. [LICENSE], public on GitHub.

Give me:
1. BUGS: logic errors, edge cases (degenerate inputs, unit mismatches, empty
   inputs), numerical issues — cite file and function
2. ROBUSTNESS: what breaks on real-world messy input data?
3. UX: it's CLI-first — concrete improvements for [USER, who doesn't live in
   a terminal]
4. FEATURES: 3-5 additions ranked by value for the [DOMAIN] workflow
5. Be blunt. This ships to [USERS] who will file issues.
---

## Standing review surface checklist (adopted 2026-10-24)

Every review brief carries this header; every lane returns an explicit
CLEAR or FLAG on each surface. A lane that skips a surface filed an
incomplete review — return it, don't grade it.

1. Payments and money movement
2. Data deletion and destructive operations
3. Auth, permissions and secrets handling
4. Injection vectors (SQL, command, template)
5. Unhandled edge cases and failure modes
6. Efficiency traps (N+1, unbounded loops or queries)
7. Business-logic correctness against the brief and spec
8. Privacy and data-exposure surfaces

Style is out of scope unless it hides a defect. The hunt is what breaks
in production, not what breaks a linter. Any FLAG on surfaces 1–4
escalates the item into the full security gauntlet (adversarial
multi-reviewer pass, failure-injection tests, regression test) before
the ship gate can clear.

## Gate the ship on the verdict (adopted 2026-10-24)

A finding is gate-critical only when it is unanimous across lanes, or
single-lane but verified against the code or on the bench, or a
bench-demonstrated security finding. An unverified single-lane claim
never blocks — a lone reviewer does not hold the gate. Weight the
paths honestly: independent lanes rarely overlap in what they find
(the first gauntlet below found zero bug overlap across four
runners), so unanimity is a high bar that is seldom met — in
practice the verified-single-lane path is the working gate, and
unanimity is the exception, not the standard.

A gate-critical finding blocks push, merge and ship/deploy on that
repo or build until fixed or explicitly overridden by the owner
(override logged on the item, with its reason). Work continues on
everything not gated. Warnings below gate-critical ride as open items
in the project's canonical record with an owner, surfaced in digests
until closed. After a fix, re-run only the lanes that flagged it; the
finding must re-verify CLEAR before the gate opens.

## Every brief carries acceptance criteria, and a judge scores against them (adopted 2026-12-19)

No delegated subtask dispatches without written acceptance criteria:
what the finished result must show, contain, or prove, stated so a
checker who did not do the work can score it. When the result lands, a
cheap independent judge — a smaller model or a separate lane that did
not do the work — scores it against the criteria item by item. The
result counts as done only on the judge's pass; a fail goes back with
the failed criteria named. A judge fail is appealable to the
dispatcher with the criteria quoted; if the judge and the worker
disagree on what the criteria mean, the dispatcher rules and the
ruling is recorded as a brief amendment. Unscored work is unfinished work: a result
nobody scored is reported as unscored, never folded into a conclusion
or a shipped verdict as if it had been checked. The worker never
scores its own work, and the dispatcher does not quietly relax the
criteria at scoring time — a criteria change is a brief amendment,
logged like one.

## Grade coverage, not shape alone (adopted 2026-12-19)

For any artifact that must reproduce, enumerate, or carry forward a
set of entries, derive the expected set independently from the source
material before grading. Score coverage separately from shape by
matching entry identity and count against the expected set, and
report both numbers side by side. An artifact whose entries are well
formed but whose coverage is incomplete fails — a shape check on the
entries present cannot see the entries that are missing. A near-empty
artifact that passes a shape check is evidence against the grader:
add the coverage check to that grader before re-running the lanes.

## Let the machinery derive the bookkeeping (adopted 2026-12-19)

List every field in a work packet before launch and mark each one as
emitter judgment, emitter-declared and kit-verified, or kit-derived.
Never make a model author a count, total, zone, coverage list, or
disposition shape that the kit can compute mechanically from the
source material. A refusal that turns only on emitter-authored
bookkeeping is a test-design failure first, not a model failure —
rebuild the composition so the kit derives that bookkeeping before
re-running lanes. Report the split in the grade: which fields the
emitter supplied, which the kit verified, which the kit derived.

## Cure the defect class ahead of the work (adopted 2026-12-19)

A named defect is unfinished until its cure is installed everywhere
the class can occur. Naming a wall and then hitting it again at the
next stage is the failure this rule exists to kill: sweep every stage
and sibling surface for the named class before the next item arrives
there, and apply the cure ahead of the work rather than at the wall.
A second hit of the same signature after the class was named is a
system defect and escalates instead of getting another hand-fix.
Along the same line: inventory the whole pipeline stage by stage and
mark each stage mechanical or model-bound; ledger every model use
with its step, its engine, and why a model is needed there at all;
mechanize every deterministic step first — naming, claiming,
counting, routing, format conversion — and shrink any model residue
to the smallest engine proven sufficient on the bench. Carry one
canonical checklist form from start to finish, every box known up
front; each stage checks its own boxes and records pass or fail with
the reason. Take every name and number from one mechanical allocator
that assigns the next in order, never from memory or a stale list,
and make the claim atomic so creating the artifact and registering
its identity are one motion a parallel lane cannot race.

## Isolate parallel lanes before dispatch (adopted 2026-12-23)

Parallel lanes that look independent in their prompts still collide
on the harness underneath them. Before dispatching lanes in parallel,
inventory the shared surfaces: scripted ports, browser and render
endpoints, test databases and clusters, temporary filesystem
capacity, registry files, and numbered namespaces. Name each lane's
slice of every shared surface in its brief.

- Pre-allocate a number block per lane before dispatch for every
  registry, test, and item namespace the lanes will write to. A lane
  registers only inside its own block and asks the parent desk to
  arbitrate an overflow — concurrent next-free guessing produces
  duplicate numbers and renumbering cascades even when each lane
  checks before it writes.
- Give concurrent suite lanes shifted in-block port ranges and a
  derived per-lane endpoint, never the same scripted port constants
  or one shared endpoint. Check for a leftover server from an earlier
  lane before the run, and treat a result that changes with the slot
  a lane drew as harness contamination until an isolated rerun says
  otherwise.
- Isolate each lane's database and temporary space, or give it a
  named schema and a temp budget inside the shared cluster. Check
  shared temporary capacity before a multi-lane run — one lane
  filling the shared temp space kills the cluster for every lane
  using it — and clean up the lane's own artifacts after it.
- Verify a lane's closure where the sweep reads it: in that item's
  own registry section, with the registry check green, never from
  the lane's report alone. A closure line landed in a sibling's
  section leaves the item reading open.
- Invalidate and rerun any result a foreign lane could have touched,
  and compare the isolated rerun against the control before grading
  the code. A shared-cluster death or a contaminated run is an
  infrastructure finding, not a code verdict.
- Serialize lanes that cannot be isolated on a shared surface, or
  name the shared surface and its risk in the brief and the report.
  Parallel dispatch is the default only where the surfaces are
  disjoint.

## Gauntlet history

- 2026-10-24: surface checklist + ship gate adopted (owner ruling,
  from vetting an external single-reviewer pipeline — tool rejected,
  two process steps implemented in stronger house form: their
  merge-block becomes a verified-findings gate, their prompt focus
  list becomes a completeness-enforced standing checklist).
- 2026-10-10: first run (Prompt A, a medication-tracker app) —
  4 runners, zero bug overlap. DeepSeek: 20 logic bugs w/
  ship-blockers. Gemini: 4 platform bugs. ChatGPT: human-factors
  review ("ship LESS not more"). DuckAI: honest general checklist
  (no file access). The lesson the rest of the playbook is built
  on: independent reviewers find disjoint things, so one reviewer
  is never a gauntlet.
