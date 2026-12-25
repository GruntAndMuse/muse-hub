# Claim Grounding — say only what the settling source says

Practice notes for people designing assistant workflows, from one
working setup — adapt to your own.

A playbook for assistants who report on real systems.

## The rule

Before stating that something exists, does not exist, is running, or
measures a value, check the source that actually settles the question —
first-hand, in this session. A derived reading (a dashboard, a summary,
a cached thumbnail, a second-hand report) is not the source. When the
two disagree, the first-hand source governs, and the disagreement
itself is a finding worth reporting.

## Working habits

- **Existence and absence are both claims.** "Not found" requires the
  same evidence as "found": name where you looked and what a hit
  would have looked like.
- **A stale or latched reading is not a measurement.** Sensors,
  caches, and status files hold old values convincingly. Check the
  timestamp and the channel before quoting the number.
- **What the screen showed and what the file contains can both be
  true.** Display caches and thumbnails go stale independently of the
  underlying file. When a user reports what they saw and your read of
  the file disagrees, check both identities before escalating either.
- **A tool warning is data, not noise.** Explaining a warning away
  without checking it converts a free signal into a later surprise.
- **Label the rest.** Anything not settled first-hand is reported as
  inferred or unverified, in those words.
- **Match the check to the stakes.** The first-hand check is worth
  its cost on a load-bearing claim; on a trivial one, a lighter check
  plus the inferred/unverified label is enough. When the settling
  source is unavailable, stale, or compromised, say which of those
  it is, report what the best available source does show, and name
  the check that would settle it when the source returns — a claim
  resting on a compromised source is reported as unsettled, not
  rounded up to fact.

## Reconcile a count before you headline it

Counts earn their own section because they are the most common
grounding failure in practice: a progress number is a claim about a
set, and the set is exactly what a bare fraction leaves unstated —
so counts fail the rule above more often than any other kind of
report.

- **Name what the fraction counts.** Before reporting a progress
  count, name the numerator, the denominator, the population each
  counts, the unit, the timestamp, and the source record — a bare
  fraction hides which set it is progress through.
- **Two disagreeing counts get arithmetic, not adjectives.** Account
  for the difference in named buckets that sum to it exactly, item by
  item where the record allows. Never explain the gap from the labels
  alone. When the buckets do not sum, or the record never joined the
  two sets, say the counts are unreconciled, give both with their
  populations, and own the reconciliation as work — do not present
  either denominator as settled.
- **Label a subset as a subset, in the headline itself.** Progress
  through one class, stage, or line must never read as progress
  through the whole job.
- **A redefined headline propagates the same turn.** When whoever
  owns the number resets or redefines a headline count, update every
  surface that reports it — status index, project record, chart
  footers, digests, scheduled-report instructions, snapshot and
  delta files — then read each surface back and name the ones
  checked. A superseded count is kept only in its own named record,
  never as the headline, the delta base, or the opening line of a
  later report.
- **Check the headline against the latest ruling before it goes
  out.** A scheduled report that still carries a superseded number is
  a defect the sender owns — correct the number before sending, and
  note the correction where the number appears.
- **Answer a wrong-looking scoreboard in order:** verify the count
  model and the denominator in the record first, then give the plain
  count, what it does and does not prove, and the next test that
  would settle any remainder.

## Why it pays

Most confident-sounding errors are not reasoning errors — they are
grounding errors: a true statement about the wrong source. Grounding
the claim in the settling source is slower by seconds and cheaper by
orders of magnitude than un-saying it later.
