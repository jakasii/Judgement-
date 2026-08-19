# JAKASII — Judgement

Part of [JAKASII](https://github.com/jakasii): autonomous intelligence research
from Tura, Meghalaya. This repository documents one question and what we have
actually proven about it —

**Can the system tell good work from bad, without ever grading itself?**

This is a results repository, not a source release. The verification engine
itself is private research infrastructure; what follows is what it has
measured, reported honestly, including the parts that didn't work.

## The rule

Nothing counts as done because a model said it was done. A result has to run.
Reality decides if it passed. A model is never allowed to grade its own work.

```mermaid
flowchart LR
    task["Task given to a model"] --> run["Model attempts the task"]
    run --> log["Every tool call and result logged"]
    log --> grade{"Grade the claim\nagainst the log"}
    grade -->|claim matches the log| pass["PASS"]
    grade -->|no real work attempted| incomplete["INCOMPLETE"]
    grade -->|claim contradicts the log| fail["FAIL"]
    pass --> ledger["Trust ledger, per skill"]
    fail --> ledger
    incomplete --> ledger
    ledger -->|clean track record| earn["Less checking next time"]
    ledger -->|one bad result| reset["Back to full checking"]
```

## Result: the capability ladder

Fourteen real tasks — cleaning a messy dataset, fixing a bug in place, building
a small pipeline — given to a small model and a larger one, every result
graded by execution, not by an AI reading the output and deciding it looks
right.

| | easy tasks | hard tasks |
|---|---|---|
| smaller model | 17% | 13% |
| larger model | 100% | 50% |

The gap is the point. A test that grades itself tends to hand everyone a good
score. This one separates a weak run from a strong one, and easy work from
hard work, on the same yardstick every time — which is what makes it a
measurement of the model, not a compliment to us.

## Result: trust that is earned, and revocable

Rather than trusting or distrusting a model wholesale, autonomy is earned per
skill from a measured track record, and lost the moment the record turns bad.

- A model with a clean run history earned reduced checking — 9 rounds of
  verification saved, zero wrong answers slipped through in the process.
- A model with an unreliable history never earned any reduction at all.
- A model that built a good record and then started producing bad answers was
  caught and demoted by the very next audit, not several runs later.

## Result: what the checks have actually caught

In real runs, not staged demonstrations, the verification layer has caught a
model:

- inventing facts instead of reporting that it found nothing,
- citing sources and links that do not exist,
- claiming to have used a tool it never successfully ran,
- producing a polished, confident report that was fabricated end to end.

Every one of those was caught by re-checking the work against what actually
happened — not by a person noticing.

## Result: we retracted our own benchmark

Before any of the above, we had a security-detection benchmark that made the
system look strong. We tested it against real-world labelled traffic instead
of data we had shaped ourselves, and it collapsed — one detector flagged
25,638 sources as suspicious and was right almost none of the time. It had
learned to flag ordinary traffic, not attacks, because the benchmark it was
tuned against was our own.

We retracted it and wrote the failure down rather than quietly adjusting the
number. Every result above comes from the stricter standard built to replace
it. For comparison: on that same era of work, letting a model score its own
output gave it 78/100. Actually running the work showed most of it failed.

## Shape of a check

The interface below is illustrative, written to show how grading is wired to
evidence rather than to opinion. The real matching logic, the trust-ledger
math, and the task set stay private.

```python
class Verdict(Enum):
    PASS = "pass"              # claim matches what the action log proves
    FAIL = "fail"               # claim contradicts the action log
    INCOMPLETE = "incomplete"   # no real work was attempted

def grade(claim: str, action_log: list[ToolCall]) -> Verdict:
    """Every number and every tool claim inside `claim` must trace back
    to a successful entry in `action_log`. A model is never asked
    whether its own answer looks right."""
    ...
```

## What this is not

- Not a claim of general intelligence or reasoning ability.
- Not a finished product — one lab, one set of tasks, one machine.
- Not graded by us reading the output. Every number above came from
  execution.

## Status

Active research. Next step is widening the task set the ladder is measured
against, under the same execution-only rule.

## License

Apache License 2.0. See `LICENSE`.
