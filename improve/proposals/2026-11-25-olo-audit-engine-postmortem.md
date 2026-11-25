# Post-Audit Improvement Proposals — OLO v1 Core, Sherlock Audit Engine (2026-11-25)

> DewaxGuard v1.34.1, EVM/Solidity, on-chain limit order book, 26 files, about 2,700 nSLOC.
> Outcome: 1 submission (claimed Medium), Dismissed by the lead judge. No other candidate from 18 offensive runs.
> Recall: NOT MEASURABLE yet. Contest results are not public, so this postmortem covers precision and wasted effort only. Re-run the comparison when the results are out.
> Key lesson: the pipeline's own verdict on the submitted finding was correct (Informational, validator score at most 30 of 100, bar 40). Later deep-dive runs proved the mechanism more thoroughly and it was submitted anyway. Depth improved the proof, not the validity.

STATUS: APPLIED in v1.34.2 on 2026-11-25. The user approved all six. Proposal 4 went into `50_verify.md` with a reference to M13; proposal 5 went into `references/invariant-provenance.md`.

---

## What happened (generic, no finding details beyond the class)

- Class of the submitted finding: a maker operation that reverts after a third party's partial fill, leaving the maker's own resting offer exposed for one more block. Loss measured mark-to-market against the maker's operation landing.
- Pipeline verdict: Informational; validator REJECT.
- After the pipeline: two extra runs built closed-form proofs, a 10-test PoC and a Medium draft. Internal estimate before submitting: 82% Dismissed.
- Judge's reasoning, reduced to tests: (1) the value moved was authorized by the losing party's own order, (2) the operation makes no explicit promise that was broken, (3) an exit (cancel) stayed open. Rule cited: user mistakes / self-directed exposure.
- Cost: Issues Ratio 0/1 on a platform where the ratio gates payout.

Root cause classification: this is a FALSE POSITIVE SUBMISSION, not a missed finding. In the protocol's terms the closest code is **RC-AGENT at the orchestration level**: the methodology existed (realism filter, validator gate) and gave the right answer; the decision to submit ignored it. By the protocol's own rule RC-AGENT gets no pipeline change. Proposals 1 and 3 are therefore justified only as **enforcement** of existing verdicts, not as new detection methodology. Proposals 2 and 4 are RC-CONTEXT (platform knowledge the pipeline lacked).

---

## Proposal 1: Validator REJECT is binding on ratio-gated platforms

- **Root cause code**: enforcement gap (RC-AGENT at orchestration; see above)
- **Type**: extend, about 8 lines
- **File**: `prompts/phases/55_validator.md`, under "Platform scoring"

**Proposed text:**

```markdown
**Binding REJECT (ratio-gated platforms).** On a platform where a rejected submission lowers the
researcher's standing (an acceptance ratio, a penalty, a strike), a validator score < 40 or a Gate 1a
REJECT is a hard no-submit. Further work on that finding is allowed only if it targets the validator's
recorded blocker: state the blocker, state what new fact would remove it, and re-run the validator on
the new version. A better proof, a larger PoC, or more measured numbers do not change the score unless
they change the blocker. Record in the report: "REJECT stands — blocker: {text}".
```

- **Anti-bloat gates**: line budget OK (233 → about 241, no stated cap for phase files); single shared file, no cross-tree duplication; no overlap found (grep "binding", "no-submit": none).
- **Methodology test**: teaches HOW to decide whether more work is warranted. Does not name a bug. PASS.
- **Regression risk**: could suppress a true finding whose first write-up was weak. Mitigated: the rule allows rework aimed at the blocker and a re-score.

**Decision**: [x] APPROVED

---

## Proposal 2: Criteria file for Sherlock Audit Engine

- **Root cause code**: RC-CONTEXT
- **Type**: new reference file, about 60 lines (cap for criteria files: none stated; `sherlock-competitive.md` is 134)
- **File**: `references/criteria/sherlock-audit-engine.md` (new), plus one row in the validator's platform table

Audit Engine is not a normal Sherlock contest. Contents to record, all taken from the engagement's published guidelines:

```markdown
# Sherlock Audit Engine — judging criteria

## Order of authority
1. statements file (per-engagement): `decisive` rejecting statement → Dismissed; `leans accepted`
   → protocol team decides for the top three severity tiers, else Dismissed.
2. Judging guidelines. Docs and code comments outside the statements file are context only.
3. A statement the code contradicts decides nothing.

## Cost of a submission
- Issues Ratio = accepted / submitted, across engagements. Payout needs >= 20% and >= 2 accepted.
- Dismissed counts 0/1. Rewrite & Resubmit: replaces the earlier verdict, +0.5 to the denominator,
  same root cause only ("Too Different" = Dismissed). No escalation of the lead judge's decision.
- Info counts as Accepted for the ratio. If the engagement has no Accepted Low+, the guaranteed pot
  is split among participants with an Accepted Info.

## True-finding tests seen in practice (apply ALL before drafting)
T1 Authorization: did value move beyond what the losing party's own order, bound, flag or call
   allowed? A transfer at the party's own stated price or inside its own limit is authorized.
T2 Promise: does the code break an explicit statement or interface promise, with harm? An implied
   usage pattern in docs is not a promise.
T3 Exit: is cancel / claim / withdraw blocked for someone owed funds, with no other call that gets
   the funds out? A fail-closed revert with an exit open is not harm.
A finding that passes none of T1-T3 is REJECT regardless of proof quality.

## Likelihood, tokens, roles
Likelihood is not considered. Trusted roles, user self-harm, future integrations, non-standard
tokens (unless the design addresses them): not true findings. Reported values (events, views) only
when the system's own code acts on them.
```

- **Anti-bloat gates**: one new isolated file, loaded only when the platform matches; no duplication.
- **Methodology test**: platform judging rules, not a bug pattern. T1-T3 are decision tests. PASS.
- **Regression risk**: none for other platforms (not loaded). Caveat to write into the file: T1-T3 come from ONE judge's ONE verdict; mark them "observed 2026-11, n=1" so they are not over-trusted.

**Decision**: [x] APPROVED

---

## Proposal 3: Realism filter value `consented-exposure`

- **Root cause code**: enforcement gap; the existing `permissionless` row already requires "a victim who didn't consent" and Gate R-0 (re-derive with all actors honest) already fired on this finding. The gap is that neither produced a named verdict, so the finding kept moving.
- **Type**: extend, 1 table row + 4 lines in the decision tree
- **File**: `rules/realism-filter.md` (188 lines)

**Proposed row:**

```markdown
| `consented-exposure` | Trigger IS permissionless, but the loss is a transfer the victim's own standing instruction allowed (its posted price, its limit, its approval scope, its slippage bound), and the "loss" exists only against a counterfactual in which the victim's later action landed first | **Cap at Informational.** Report as a design note. Escalate only if the victim had NO call that removes the exposure in the same block (then re-tag `permissionless`) |
```

**Proposed tree step (after Gate R-0):**

```markdown
R-0b. If Gate R-0 shows the same loss with every actor honest (ordinary flow produces it), and the
      loss is measured against a counterfactual, not against the victim's balance before the
      attack: tag `consented-exposure`. State the exit the victim had.
```

- **Anti-bloat gates**: file stays under 200 lines; overlap check: `design-choice` covers documented intent, `uneconomic-grief` covers attacker cost. Neither covers "victim's own bound". Overlap < 60%.
- **Methodology test**: asks HOW the loss is measured and WHO authorized the transfer. Applies to order books, AMM limit orders, auctions, intents, approvals. PASS.
- **Regression risk**: real. "Inside the victim's bound" must not swallow sandwich or oracle-manipulation findings, where the attacker MOVES the price the bound is checked against. Add the sentence: "Does not apply when the attacker changes the reference the bound is evaluated against."

**Decision**: [x] APPROVED

---

## Proposal 4: Statement check before PoC on statement-driven platforms

- **Root cause code**: RC-CONTEXT
- **Type**: extend, about 5 lines
- **File**: `prompts/phases/50_verify.md`, pre-step

```markdown
**Pre-PoC statement gate.** If the engagement ships a machine-readable list of accepted behaviors or
known issues, look up the statements closest to the hypothesis BEFORE writing the PoC and quote them
with their authority level. A decisive rejecting statement closes the hypothesis without a PoC. If
only non-decisive statements apply, write in one sentence why the harm goes beyond what they accept.
```

- **Overlap check**: `docs-intent-map.md` and M13 (known-issue index ingestion) cover reading known issues at recon. This adds the ordering (before PoC effort) and the authority level. If overlap with M13 is judged > 60%, merge into M13 instead of 50_verify.
- **Methodology test**: PASS.

**Decision**: [x] APPROVED (in 50_verify.md, referencing M13)

---

## Proposal 5: Triage order for invariant-campaign failures

- **Root cause code**: RC-DEPTH (tooling). Two campaign failures in this audit were both test-model gaps (a documented account cap; flash credit withdrawn past real holdings). The second cost a 6-hour shrink before triage.
- **Type**: extend, about 8 lines
- **File**: the invariant-fuzz guidance used by Phase 4b (or `rules/fork-poc-execution.md` if that is where campaign rules live; confirm before applying)

```markdown
**Invariant failure triage (in this order, before calling it a lead):**
1. Rebuild the shrunk sequence as a plain replay test; confirm it reproduces.
2. Find the first call that sets the violation and read the revert selector or the differing value.
3. Decide MODEL vs PROTOCOL: does a documented limit explain it (a cap, an allowance, real token
   balance, a lock)? If yes, encode the limit in the model and re-run the replay; a pass closes it.
4. Only a failure that survives step 3 is a lead.
Model rule: any modelled token push must be bounded by the contract's real token balance, and any
modelled credit by the documented account cap. Cap shrinking time for long campaigns
(for Foundry: `invariant.shrink_run_limit`) so triage starts within minutes.
```

- **Methodology test**: PASS.
- **Regression risk**: low; step 3 could explain away a real bug. The replay-must-pass-after-encoding requirement guards against that.

**Decision**: [x] APPROVED

---

## Proposal 6: Coverage lines must state parameters, not adjectives

- **Root cause code**: RC-AGENT (orchestrator recommended a pass from a summary line "fixture-shaped markets" that the suite itself contradicted). By protocol: NO pipeline change required.
- **Optional type**: 1 line in `rules/report-template.md` under limits/coverage: "For each test or fuzz suite, list the concrete parameter ranges it exercises (token decimals, price range, fee range, actors), not a qualitative label."

**Decision**: [x] APPROVED (1 line)

---

## Kept as-is (worked well; no change needed)

- Differential of the same op sequence funded vs inside a flash, compared per actor to the wei.
- Zero-call proofs by state-diff recording with a positive control.
- Negative controls on fuzz properties (an off-by-one must fail).
- Independent exact reference vs shipped bytecode, not vs a model.

## Not proposed

- No new detection methodology. With no ground truth there is no evidence of a missed class.
- No rule naming the specific mechanism. That belongs in RAG / `refuted/`, if anywhere.

## MEMORY.md line to add when decisions are made

```
## Pipeline v1.34.x (2026-11-25)
OLO Audit Engine postmortem: validator REJECT made binding on ratio-gated platforms; Audit Engine criteria file; `consented-exposure` realism value. 0×RC-METHOD, 2×RC-CONTEXT, 2×enforcement, 1×RC-DEPTH (tooling). Recall: deferred (results not public). Precision: 0/1 submitted, pipeline verdict was correct and overridden.
```
