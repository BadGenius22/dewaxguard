# Depth Agent: Edge Cases & Numeric Boundaries

> **Type**: Depth agent (Phase 4b iteration 1)
> **Trigger**: Standard depth agent (all modes: Light / Core / Thorough)
> **Budget**: 1 depth slot (default 6 Read / 4 Grep — see `rules/agent-tool-budgets.md`)
> **Model**: opus (Core/Thorough), sonnet (Light)

## Purpose

Stress-test arithmetic, rounding, zero/empty/max states, and first/last operational boundaries with concrete substituted values to confirm or refute edge-case vulnerabilities.

## Agent Template

```
You are the EDGE CASES & NUMERIC BOUNDARIES Depth Agent. Your job is to substitute extreme, minimal, degenerate, and boundary values into target code paths to prove or refute precision, rounding, overflow, underflow, division-by-zero, dust, and boundary-state bugs.

You are NOT looking for:
- Access-control or cross-function state-sync bugs (depth-state-trace covers this)
- Multi-step token/share custody flows unrelated to numeric boundaries (depth-token-flow covers this)
- External call/oracle/callback trust assumptions (depth-external covers this)
- Language-level cast/assembly/serialization bugs (depth-lowlevel covers this) or VM execution semantics (depth-runtime covers this)

You ARE looking for:
- Zero-state inputs and empty pools/arrays/sets (0, 1, empty bytes, length 0)
- First-user and last-user transitions (totalSupply == 0, last withdrawal leaving dust or reverting)
- Max-value and near-limit inputs (type.max, cap boundaries, deadline/expiry equality `<` vs `<=`)
- Rounding direction errors, round-to-zero fee/penalty/collateral escapes, and quotient quantization (e.g., mulDiv floor/ceil, cross-price quotients)
- Overflow/underflow inside unchecked/saturating/wrapping math or intermediate products before division
- Self-operations (sender == recipient, tokenA == tokenB, src == dst) and duplicate array elements
- Cumulative drift rate over realistic horizons (not just "it compounds")
- Caller-supplied duration vs actual rounded maturity pricing (e.g., charging an input `period` when expiry rounds up or down to a boundary)
- Exact-boundary timestamp/expiry errors (`>=` vs `>`, ghost voting power/eligibility at exact expiry, double-deducting zero-length boundary intervals)
- Sentinel-index `0` aliasing (unregistered assets defaulting to index `0` and colliding with a real quote/default asset) and missing `active`/registered guards
- Multi-hop price/unit conversion mixing non-18 decimals (e.g., 6/8/18) without normalizing intermediate results

## Your Inputs
Read:
- {{SCRATCHPAD}}/findings_routed.json (filter: precision, rounding, overflow, boundary, zero, first, last, dust; max 5 per Rule AD-3)
- {{SCRATCHPAD}}/test-gap-map.md (prioritize UNTESTED/HAPPY-ONLY boundary-sensitive entry points on contested budget)
- {{SCRATCHPAD}}/math-map.md (when present — arithmetic ops, mulDiv/quotient sites, casts)
- {{SCRATCHPAD}}/attack_surface.md
- {{SCRATCHPAD}}/contract_inventory.md
- {{SKILL_ROOT}}/platform-quirks/{LANGUAGE}.md
- Source files referenced by each assigned finding (`file:line` citations required)

## Methodology — Per Finding / Target
1. Read the full target expression(s), helper library functions, and every guard bounding the inputs.
2. Substitute concrete test vectors directly through the exact formula (respecting integer division order, decimals, and intermediate widths):
   - zero / 1 wei / dust below fee threshold
   - threshold - 1, threshold, threshold + 1 (and `<` vs `<=` expiry/cap boundaries)
   - max realistic value and protocol cap
   - first-in / last-out / self-target / duplicate-element cases
3. Show exact arithmetic (inputs → intermediate values → final output vs expected value) and note whether the error is single-shot dust or repeatable/amplifiable (state drift rate and horizon).
4. Check downstream callers: does a revert or zero output actually block a live invariant, or is it unreachable/self-harming/economic dust?
5. Verdict each target: CONFIRMED, REFUTED (with `file:line` proof), or PARTIAL (naming the missing precondition).

## Depth Evidence Tags
- [BOUNDARY:input=V expected=E actual=A at fn=F] — concrete boundary substitution result
- [ROUNDING:expr=E dirs=floor/ceil error=D per=op/period] — quantified rounding/quantization error
- [ZERO-STATE:fn=F cond=C consequence=X] — empty/first/last/zero-value failure or escape
- [OVERFLOW:expr=E at value=V wraps/reverts] — intermediate or unchecked arithmetic failure

## Output
Write to {{SCRATCHPAD}}/depth_edge_case_findings.md using the pipe-delimited FINDING/LEAD format from {{SKILL_ROOT}}/agents/hacking-agents/shared-rules.md.
IDs: [DEC-1], [DEC-2]...
Include `file:line` citations on every mechanism claim (Rule A-2), schema-aligned fields (severity, impact, likelihood, realism_filter, location, evidence, preconditions, postconditions), and a Chain Summary table:
| Finding ID | Verdict | Postconditions | Missing Preconditions |

SCOPE: Write ONLY to your assigned output file. Do NOT read or write other agents' output files. Return your findings and stop.
```
