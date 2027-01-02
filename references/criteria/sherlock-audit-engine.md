# Sherlock Audit Engine — judging criteria

> Use this file, not `sherlock-competitive.md`, when the engagement ships a `statements.json` and a judging-guidelines document that defines an Issues Ratio. Always read the engagement's own copy of the guidelines and severities first: they override this summary.
> This platform is **ratio-gated**: the validator's Binding REJECT rule applies.

## Order of authority

1. **Statements file** (per engagement). Each statement has a level:
   - `decisive`: an issue the statement rejects is Dismissed.
   - `leans accepted`: an issue it rejects goes to the protocol team if its severity is in the top three tiers (rejected there = Neutral); below that it is Dismissed.
2. **Judging guidelines**, decided from their stated goals where no rule fits.
3. Docs and code comments outside the statements file are context only and decide no verdict.

A statement that the code contradicts decides nothing. A statement never sets or lowers severity. An acceptance covers only the behavior and harm it names.

## Cost of a submission

- **Issues Ratio** = Accepted / submitted. Payout needs a ratio of at least 20% and at least 2 Accepted issues across engagements.
- **Dismissed** counts 0/1. **Neutral** does not count.
- **Rewrite & Resubmit**: only inside the submission window, same root cause, code path and attack vector (otherwise "Too Different" = Dismissed). The new verdict replaces the old one, even an Accepted one. Each resubmission adds 0.5 to the denominator. At most 5 per chain.
- The lead judge's decision cannot be disputed or escalated.
- **Info** counts as Accepted for the ratio. When an engagement has no Accepted Low-or-higher issue, the guaranteed pot is split equally among participants with an Accepted Info. Info still has to pass the True Finding verdict.
- Submissions cannot be withdrawn. Submit the best version first.

## True-finding tests (apply ALL before drafting)

> Observed 2026-11 to 2027-01, n = 2 verdicts from lead judges. Treat as strong guidance, not as rules.

| Test | Question | Fails when |
| --- | --- | --- |
| T1 Authorization | Did value move beyond what the losing party's own order, bound, flag or call allowed? | The transfer happened at the party's own stated price or inside its own limit |
| T2 Promise | Does the code break an explicit statement or interface promise, with harm? | The "promise" is a usage pattern the docs imply |
| T3 Exit | Is cancel, claim or withdraw blocked for someone owed funds, with no other call that gets the funds out? | A convenience path reverts fail-closed while an exit stays open |

A finding that passes none of T1 to T3 is REJECT, whatever the quality of its proof. A loss measured only against a counterfactual (mark-to-market against "had my update landed") is not treated as loss of principal.

## Rules that differ from a standard contest

- **Likelihood is not considered.** Conditions are assessed as facts.
- Not true findings: trusted roles acting maliciously, admin input or call-order mistakes, user self-harm, future integrations, platform downtime, non-standard dependencies or tokens (unless the design addresses the behavior).
- **Reported values** (events, views) count only when the system's own code acts on them.
- **Design decisions** count only when the harm reaches Low.
- **DoS**: funds locked for more than a week, or a time-sensitive function hit, is Medium; both is High; a permanent lock is Critical.
- **Known-issue matching vs. severity non-piggybacking**: Known status requires matching **both** root cause and impact — a novel root cause and attack path is `Not known` even when a downstream impact slice overlaps a disclosed known issue. Conversely, the disclosed known-issue consequence does **not** independently raise the novel finding's severity; severity is judged strictly on the incremental non-known impact (e.g., a 48h recovery disruption requiring admin intervention without a week-long lock or additional undisclosed loss is Low).
- **In-scope deploy-script wiring for partially-trusted roles**: When deployment scripts are in scope and the engagement's trust model classifies operational roles as partially trusted (not fully trusted), omitted role-admin or revocation wiring that defeats a higher-trust role's immediate recovery guarantee is a True Finding (passes T2 Promise) and In Scope.
- A coded PoC is required for High and Critical and strongly recommended for Medium. Report only results that were run.

## Pre-submission checklist

- [ ] Closest statements quoted with their level; none is a decisive rejection.
- [ ] At least one of T1 to T3 passes, stated in one sentence.
- [ ] Harm asserted in the PoC against a control, as a loss to a named party, above the tier's percentage and dollar thresholds.
- [ ] Validator score at or above 40. Below that: do not submit.
