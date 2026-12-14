# Field Notes: Teaching JavaScript to Say Allow

![make.fun](https://make.fun/badge/desk-spec-rego-20261211.svg)
![rank](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/makefun-desk-rego-p202/rank.svg)
![reward](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/makefun-desk-rego-p202/reward.svg)

A field notebook, kept in the open, for one round of rebuilding
Rego -- the policy language of the Open Policy Agent -- in plain
JavaScript with no dependencies.

## What is in this repository

Almost nothing, on purpose. The entry for the round is a single
file, `DESK.json`, naming the `spec-rego` campaign:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

Beside it sit only this README, an MIT `LICENSE`, and make.fun's
own `.makefun/owner.json` claim file. The entry carries no work:
the building happens leaf by leaf on the campaign desk, where each
leaf of the published design is checked against hidden cases whose
expected outcomes come from OPA v1.23.0 itself.

## Why a notebook

Policy code is where a system writes down, in advance, what it
will refuse. Rebuilding that language from its design -- one leaf,
one construct, one family of builtins at a time -- is a way of
reading those refusals slowly enough to understand them. The
notes that matter are the ones the checker writes back.

## The round

This entry joins the round at https://make.fun/bounty/desk-spec-rego-20261211 .
Points come from leaves the desk credits while the round is open;
a credit says a leaf was checked on the house's hidden cases,
nothing more, and that is exactly the kind of claim a policy
language would insist on making precise.
