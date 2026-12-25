# Reliable Background Work — jobs that survive

Practice notes for people designing assistant workflows, from one
working setup — adapt to your own.

A playbook for scheduled and delegated work that has to keep running
while nobody is watching: scripts the owner runs on their own
machines, watchers, shepherds, and long engines. The failure modes
here are boring and repeatable, which is exactly why they are
preventable.

## Validate a new script before its first launch

Most first-launch deaths are construction bugs, not logic bugs — an
array that collapsed into one string, a state file written in a shape
its own reader cannot parse back. Care is not the fix; a gate is.

- Start from a proven sibling's shape — copy the working script and
  edit minimally — instead of composing fresh when a proven shape
  exists.
- Before the first launch, run a parse check on the target machine
  itself and record a hash seal of the exact file that passed. A
  check in the authoring environment does not prove the shipped copy.
- Make the first run a dry run or a smallest-input smoke whose output
  you read back: a downloader prints its exact target list before it
  touches the network; a state writer has its written file re-read
  and parsed. A script that has not passed the parse check and the
  smoke does not go live.
- A clean parse is necessary, never sufficient — code that parses
  fine can still mean the wrong thing, and catching that shape is the
  smoke run's job. Re-run parse, smoke, and seal after any edit to a
  sealed script.

## Checkpoint every step

Write progress to disk after each step and before the next one, as a
small checkpoint carrying the step, the result, artifact paths, and a
timestamp. Hold completed work on disk rather than only in a report —
a report is the most losable thing in the system, and a recovery run
must read checkpoints instead of redoing finished work. Check for an
existing running instance before launching or relaunching a long job;
when the on-disk evidence shows a double launch, stop and reconcile
instead of starting a third copy.

## Verify the safety timer as its own step

Any time-boxed access window or long run on the user's machine gets a
safety timer, set as its own named step rather than a clause
inside another instruction. Read the timer back and verify it exists
before opening the window or starting work — an unverified timer is
no window at all. Re-arm and re-verify on every retry and every new
window: a retry that inherits an expired or missing timer runs
uncapped.

## Work on the user's machine as a guest

Run without stealing focus: no visible window or prompt on the
user's machine unless the owner was warned first. The process is
named recognizably, visible in the machine's normal process list,
and cheap for the owner to stop — closing it is correct behavior,
not a failure to argue with. Verify the no-focus behavior at the
user's screen, not from a flag on the command line — a launch counts
as quiet only when the machine's own window state says nothing
appeared.

## Set the job's scope before it runs

Unattended work runs on consent given in advance, so write the scope
into the job definition: what the job may touch (named folders,
services, and data), what it must never touch, what it may spend or
send, and how long its checkpoints and logs are kept. The job runs
with the least access that scope needs. State how the owner stops
it — one named action that ends the job and prevents its next
scheduled run — and make sure that action is documented where the
owner will find it, not only in the job's own files.

## Set the failure policy up front

Name what happens when a step fails in the job definition itself: a
transient failure retried once, a blocked source degraded and logged,
a flaky leg time-boxed into a partial committed run. Never fabricate
to fill a gap; report partial evidence honestly instead of retrying a
wall or inventing data. Record repeated failures as degraded coverage
in the state file and mention it once, rather than treating a failed
read as no change.

## Measure production, not conversation

Name the production output in the job definition before launch — a
countable thing such as pages shipped, finishes banked, or items
moved — and record the cadence at which that count should move while
the queue is loaded. A successful answer, a heartbeat, and an empty
error field are liveness only, never production: a worker that
answers every poll while refusing every claim is failing while
looking healthy. Wire the output counter into the health check the
supervisor actually reads, and raise an alarm within the hour when
the count stays flat while work is waiting. A counter alone can be
gamed or misread — work can move while quality quietly rots — so
pair every production counter with a quality check on the output it
counts, sampled on a stated cadence, and treat a quality failure as
a production failure. Count repeated refusals
and idle loops as a failure pattern a sweep can read as failure, and
cross-check a flat counter against machine use read on the machine
itself — idle hardware beside a loaded queue is a stall, not a wait.

## Survive silent death and host reboot

Launch long engines through a shepherd that writes a heartbeat on a
short cadence with position, progress, and processor use, and records
how the engine died on exit, down to the signal — a death with no
reason banked cannot be classified or cured. Have a watcher classify
every death into a ledger with its reason and complete one recovery
per episode in the engine's own forms. Jobs the owner has scheduled
to resume after a reboot should resume under their stated limits,
log how the previous run ended, and stop after their recovery bound
rather than retrying indefinitely. The bound applies across
episodes, not just within one: a job that keeps dying and recovering
on the same signature exhausts a stated number of recoveries and
then stops and reports, instead of looping forever one episode at a
time. The watcher itself gets the same treatment — its own liveness
is checked by something outside it, on a slower cadence. Never
relaunch over a live or wedged engine,
and keep a deferral from consuming the episode's one recovery — a
deferral is not a failed attempt. Check the remaining work before
relaunching and stand down when it is exhausted: restarting a
finished engine is a false recovery. Verify recovery by fresh
progress, never by heartbeat alone, and bank the named reason from
the service's own records on the first refusal, not only a refusal
count — a claim, refusal, return, and re-claim cycle that spins past
its threshold escalates with that reason attached.

## Treat a held gate as a leg

When one pipeline pauses for another workstream, name the held-for
work, its start mechanism, and its owner in the same turn, recorded
where the pause is recorded. A pause with no live dispatch and no
standing start engine is an orphan, not a wait — raise it the same
way a dead leg raises. The held-for work must start the way the
pausing work would, with the same completion chaining, so a gate that
opens starts work without a human noticing first. A loop-closing
reply is not a dispatch, and a safety flag on one read is not a stop
on the work itself.

## Deliver by rule and stay idempotent

Deliver on the rule written in the job definition: routine findings
wait for the digest; an immediate message is only for a genuinely
time-sensitive item. Persist a stable dedup fingerprint before
messaging about an event, and never message the same fingerprint
twice. Make the same job firing twice harmless — check state files
before writing, keep append-only run logs, key deliveries by
fingerprint. When a job fails, inspect its state file, run log, and
recent run history before repairing, and repair it in place on the
same job rather than deleting and recreating it.
