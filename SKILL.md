---
name: dewaxguard
description: "Multi-language smart contract security auditor with 8 core hacking agents (+5 attacker-framing agents in thorough mode), Nemesis cross-feed, mainnet fork PoC verification, and platform-specific bug validation. Supports EVM/Solidity, Solana/Rust, Stellar/Soroban, Aptos/Move, Sui/Move, C/C++. Platforms: Code4rena, Sherlock, Cantina, Immunefi."
user-invocable: true
argument-hint: "[light|core|thorough] [path] [options]"
allowed-tools: Bash(*) Read(*) Write(*) Grep(*) Glob(*) Agent(*)
---

## Authorization and execution boundary

This skill supports the user's requested audit scope; loading or maintaining it
does not start an audit. Read `rules/execution-policy.md` before any target build,
coverage or PoC, and pass it to every worker, including driver subprocesses.
Learning-only sessions remain read-only. Ordinary suites, coverage and fuzz
campaigns are opt-in. Authorized targeted PoCs use the execution environment
permitted by the user's current request and runtime; record source/toolchain
pins and exact selected PoC paths without prescribing a launcher.

`PROJECT_ROOT` denotes the original protocol checkout. Resolve `SCRATCHPAD` to
the audit workspace outside it (the driver defaults to a sibling directory).
Read existing in-clone audit artifacts as historical inputs when needed; write
all new evidence and reports to the selected external workspace.

## MANDATORY Session-Start Preflight (NON-SKIPPABLE)

> Before ANY audit work begins (recon, breadth, depth, verification, report), the orchestrator MUST read the following files in order. This is a hard rule — skipping any step is a workflow violation per the post-audit improvement protocol.

### Reading order

**Step 1 — Project-local context** (skip if file does not exist; do NOT create):
1. Project agent instructions: for example `{PROJECT_ROOT}/AGENTS.md` in Codex or `{PROJECT_ROOT}/CLAUDE.md` in Claude Code; read whichever files exist, including both if present. These define repo-specific scope rules, build/test commands, and audit boundaries.
2. `{PROJECT_ROOT}/DEEP_DIVE_PLAN.md` — strategic plan for THIS audit (domain list, hypotheses, files-in-scope per domain, reward-pool framing). If present, this is the AUTHORITATIVE source for SCOPE_HINTs. Any SCOPE_HINT must derive from it (or explicitly note divergence with reasoning).
3. `{SCRATCHPAD}/learned/00_MANIFEST.md` — cumulative within-audit knowledge (F-/R-/D-/T-/L- entries). Pre-refutes hypotheses, shortcuts analysis. Read EVERY session, not just first; check the legacy in-clone location as historical input when applicable.
4. `{SCRATCHPAD}/CONTEST_FAQ.md` — contest rules, reward pools, scope clarifications (or existing legacy location)
5. `{PROJECT_ROOT}/context/KNOWN_ISSUES_INDEX_*.md` — third-party known-issue indices for dedup
5a. `{PROJECT_ROOT}/*V12*-output.md` / `{PROJECT_ROOT}/*zellic*.md` — V12-style AI-auditor structured findings (if present, run `scripts/grep_v12.sh --count` to confirm presence, then `scripts/grep_v12.sh --invalid-only` to ingest the platform-knowledge corpus per **M-25**). MANDATORY when these files exist — V12 entries are out-of-scope per most contest rules and the `### Invalid Reason` sections are the highest-leverage platform-semantics reading.

**Step 1.5 — Cross-tool audit method** (v1.33.0, always):
5b. If available, read the user's cross-tool audit method file (for example, `~/.claude/audit-method.md` in a Claude Code setup). The rules stated here are tool-independent and always apply: **A-1** a quiet pass is not coverage, **A-2** no uncited mechanism claim crosses a boundary, **A-3** a test that cannot fail proves nothing. Read any applicable method file explicitly in driver mode or subprocesses where it may not be loaded automatically.

**Step 2 — Cross-audit context** (skip if file does not exist; load from `~/.claude/skills/dewaxguard/` or equivalent):
6. `LEARNED_INDEX.md` — one-line summary per past audit; provides historical recall + RC distribution
7. `methodology/INDEX.md` — registry of M-NN templates with applicability metadata
8. `platform-quirks/{detected_language}.md` — language-specific lessons (cpp, solidity, rust, move, etc.)
9. `refuted/INDEX.md` — cross-audit refuted vulnerability classes. A hit kills a hypothesis ONLY if the entry's structural reason also holds in the current target (verify, then cite `RF-NN`)
9a. `failure-modes/INDEX.md` (v1.22.0) — class-level miss ledger. Read as a **gap map, not a hypothesis list**: it tells you which analysis CLASS the detected language has historically been thin on, so you weight that class — never "look for THIS specific bug". A row with count ≥3 in the detected language is a standing methodology weakness; lean depth budget toward it.

**Step 3 — Trigger-aware methodology selection** (v1.20.0; adversary gate v1.22.0):
10. Run `scripts/detect_language.sh --src {SRC}` FIRST — it resolves `LANGUAGE` and the exact `platform-quirks/{lang}.md` to pass to every agent (mechanical, not from memory). Use its `LANGUAGE=` output for every `{LANGUAGE}` placeholder below and its `QUIRKS=` output for the mandatory per-agent quirks file. An `L1_CANDIDATE=yes` signal means consider `--l1` mode.
11. Run `scripts/match_methodologies.sh --src {SRC} --lang {LANGUAGE} --out $SCRATCHPAD` — it reads every M-template's `trigger_*` frontmatter, greps the audit codebase, and emits `$SCRATCHPAD/applicable-methodologies.md`. Read it and load the FIRED templates first; treat its process-type table as the per-stage methodology checklist.
12. **Adversary gate (v1.22.0)**: if `applicable-methodologies.md` lists ≥3 FIRED code/artifact templates, spawn `agents/methodology-adversary.md` (1 sonnet agent) BEFORE breadth. It argues each FIRED template does NOT apply here (structural-precondition / provenance-mismatch / anchoring-cost tests) and returns KEEP/DEMOTE/KILL. Load ONLY the KEEP set into breadth/depth prompts — this prevents a high-prestige template (e.g. M-08) firing on a keyword match and anchoring agents toward an absent bug shape. Process-type templates are never demoted. Skip the gate if <3 templates fired.

### Why this is mandatory

Skipping preflight makes all downstream breadth/depth output suspect — refuted hypotheses get re-investigated, DEEP_DIVE_PLAN intentions diverge from SCOPE_HINTs, and past-audit failure modes repeat. The Phase A retrospective flags it as a recall regression vs prior audits. Log "preflight skipped" to MEMORY.md as a workflow violation.

### Self-check before declaring preflight complete

Before proceeding to audit work, verify:
- [ ] Cross-tool audit-method rules A-1/A-2/A-3 are in context (read the user method file when available)
- [ ] DEEP_DIVE_PLAN.md was read (or absence noted)
- [ ] MANIFEST.md was read (or absence noted — first session of new audit)
- [ ] LEARNED_INDEX.md was read (or absence noted)
- [ ] methodology/INDEX.md was read
- [ ] refuted/INDEX.md was read (cross-audit refuted classes)
- [ ] failure-modes/INDEX.md was read (class-level gap map for the detected language)
- [ ] `scripts/detect_language.sh` was run; LANGUAGE + QUIRKS resolved mechanically
- [ ] `scripts/match_methodologies.sh` was run and `applicable-methodologies.md` was read
- [ ] adversary gate applied (or noted <3 templates fired); only KEEP templates loaded into agent prompts
- [ ] platform-quirks/{language}.md (= detect_language QUIRKS output) was read for the detected language
- [ ] V12-style outputs were checked for via `scripts/grep_v12.sh --count` (if any exist, `--invalid-only` corpus was ingested per M-25)
- [ ] Any per-domain SCOPE_HINT to be written next will reference DEEP_DIVE_PLAN.md as primary source

If any check fails, RE-READ the missing file. Do not proceed.

---

# DewaxGuard — Ultimate Smart Contract Security Auditor

```
██████╗ ███████╗██╗    ██╗ █████╗ ██╗  ██╗ ██████╗ ██╗   ██╗ █████╗ ██████╗ ██████╗
██╔══██╗██╔════╝██║    ██║██╔══██╗╚██╗██╔╝██╔════╝ ██║   ██║██╔══██╗██╔══██╗██╔══██╗
██║  ██║█████╗  ██║ █╗ ██║███████║ ╚███╔╝ ██║  ███╗██║   ██║███████║██████╔╝██║  ██║
██║  ██║██╔══╝  ██║███╗██║██╔══██║ ██╔██╗ ██║   ██║██║   ██║██╔══██║██╔══██╗██║  ██║
██████╔╝███████╗╚███╔███╔╝██║  ██║██╔╝ ██╗╚██████╔╝╚██████╔╝██║  ██║██║  ██║██████╔╝
╚═════╝ ╚══════╝ ╚══╝╚══╝ ╚═╝  ╚═╝╚═╝  ╚═╝ ╚═════╝  ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝╚═════╝
```

**v1.34.3** — Multi-language smart contract security auditor combining three methodologies:
- **8 Specialized Hacking Agents** (breadth) **+ 5 attacker-framing agents in thorough mode** (asymmetry, boundary, flow-gap, numerical-gap, trust-gap — v1.19.0)
- **Nemesis Iterative Cross-Feed** (deep business logic + state inconsistency)
- **Language-Specific Low-Level + Runtime Analysis** (what other auditors miss)
- **Mainnet Fork PoC Verification** (mechanical proof on real contracts, integrity-gated — v1.33.0)
- **Platform-Specific Bug Validation** (pre-submission quality gate)
- **Negative-Space Spine** (v1.33.0) — test-gap map, findings-blind protocol model, blind re-run variance. The pipeline is good at producing findings and bad at knowing what it missed; these three phases build the complement and the report must publish it.

> **Usage**: Codex: `$dewaxguard [light|core|thorough] [path] [options]`; Claude Code: `/dewaxguard [light|core|thorough] [path] [options]`.
> **Driver mode (v1.13+, opt-in)**: `python3 <skill-root>/scripts/dewaxguard_driver.py --mode core --src ./contracts [--backend claude|codex] [--audit-id X] [--resume]` runs a deterministic Python driver with phase subprocesses and content+coverage gates. The backend defaults to Claude Code (`claude -p`); select `--backend codex` for `codex exec`. Codex uses its configured default model; Claude-specific model-tier flags do not choose Codex models.
> **L1 mode (v1.14+)**: append `--l1` to the driver invocation for Go/Rust node-client audits. Adds Phase 0.5 Bake (ast-grep/opengrep batch indexing); swaps `depth-state-trace` + `depth-external` for `depth-consensus-invariant` + `depth-network-surface`; applies the L1 severity matrix (`rules/l1-severity-matrix.md`) with evidence floors (`[DIFF-PASS]` / `[NON-DET-PASS]` → High minimum). Targets: Geth / Reth / Erigon / Lighthouse-Go variants / Prysm / Cosmos SDK chains / CometBFT / Bitcoin Core / rippled.
> **Self-Improvement**: Ask the active skill invocation to `improve`, `batch-import`, `benchmark`, or `consolidate` (Claude Code examples use `/dewaxguard improve`, etc.).
> **Languages**: Solidity, Rust/Solana, Rust/Soroban (Stellar), Move/Aptos, Move/Sui, C/C++ (native ledger nodes like rippled, Bitcoin Core), Go (L1 node clients)
> **Platforms**: Code4rena, Sherlock, Cantina, Immunefi, HackenProof

> **Repeated passes (v1.34.0, opt-in)**: `loop:N` adds findings-fed breadth passes;
> `memory:true` independently enables historical identity tracking outside the
> protocol clone. Read `references/scan-workflow.md` for the receipt helper and
> final appendix. Default audits keep their existing pipeline. These are skill
> orchestrator options, not new Python driver flags. Phase 2.5 and Phase 3.5 remain
> blind; conditioned agreement does not raise evidence or confidence.

---

## Modes

| Mode | Agents | Pipeline |
|------|--------|----------|
| **Light** | ~16 (all Sonnet) | Recon → TestGap → Model → Breadth(4) → Depth(4) → Chain → Verify → Report |
| **Core** | ~34-44 | Recon → TestGap → Model → Breadth(8) → **Re-run(3)** → Inventory → Depth(6) → Chain → Fork PoC → Validate → Report |
| **Thorough** | ~59-94 | Recon → TestGap → Model → Breadth(13) → **Re-run(3)** → Inventory → Semantic → Depth(6) → Nemesis → Chain → Fork PoC → Validate → Report |

> **v1.33.0 agent delta**: +1 findings-blind protocol model (all modes) and +3 blind re-run lenses (core/thorough). Light skips the re-run. The test-gap map is deterministic-first and costs no dedicated agent when the recon scripts can build it.

> **Model tiering (driver mode)**: the driver runs each phase's subprocess at a tier chosen by role — high-token workers (verify PoC/trace) and fan-out dispatchers run cheap (`sonnet`/`haiku`), the finding sub-agents keep their tier (`opus` in core/thorough), and the validator decision gate runs at the commander tier. Pass `--commander-model fable` to run that gate on Fable 5 (the ClaudeDevs "premium advisor at decision points" pattern). See `rules/model-tiering.md`. This does not change the per-agent finding models above.

---

## PIPELINE OVERVIEW

```
Phase 1:    Recon (4 agents — build, docs, patterns, surface)
Phase 1.2:  Test-Gap Map (where the TEAM did not look — rules/negative-space.md)
Phase 2:    Instantiation (orchestrator — template binding)
Phase 2.5:  Findings-Blind Protocol Model (1 agent, forbidden from seeing any finding)
Phase 3:    Breadth (8 specialized hacking agents; thorough adds 5 attacker-framing agents → 13)
Phase 3.5:  Blind Re-Run (3 lenses, no exclusion list — measures run-to-run stability)
Phase 4a:   Inventory + Dedup
Phase 4a.5: Semantic Invariants (Core/Thorough)
Phase 4b:   Depth (6 agents: token-flow, state-trace, edge-case, external, lowlevel, runtime)
Phase 4b.1: Nemesis Cross-Feed (Thorough only — iterative Feynman + State)
Phase 4c:   Chain Analysis (enabler enumeration + composition)
Phase 5a:   Code Trace (all findings)
Phase 5b:   Unit PoC (model/math tests)
Phase 5c:   Mainnet Fork PoC (Critical/High/Medium)
Phase 4b.5: RAG Validation Sweep (Solodit precedent lookup — see rules/rag-validation-sweep.md)
Phase 5d:   Bug Validator (platform-specific scoring, uses RAG score)
Phase 5d.1: Submission Hardening (fix deductions > 5pts, re-score until >= 85)
Phase 5d.2: Claim-Ledger Verification (M-32 — final candidates >= 70: per-claim source verification, verification-debt gate, before report)
Phase 5e:   Self-Calibration (automatic — agent FP rates, confidence accuracy)
Phase 6:    Report (submission-ready) + MANDATORY "What this audit did not cover" section
```

> **The negative-space spine (v1.33.0)**: Phases 1.2, 2.5 and 3.5 exist to answer a question the rest
> of the pipeline structurally cannot. Every stage after breadth is conditioned on the breadth finding
> list, so a region no breadth agent entered is invisible to inventory, depth, chain and verification
> alike — and the run reports silence there as if it were a clean result. These three phases build the
> complement (unexamined / unmodelled / unstable) into `{SCRATCHPAD}/negative-space.md`, which the
> Phase 6 report must publish. Full spec: `rules/negative-space.md`. Binds global rule A-1 in
> Cross-tool audit-method file: a quiet pass is not coverage.

---

## PHASE 1: RECONNAISSANCE

For EVM default discovery, skip generated/build and dependency trees while
including in-scope deployment, initialization and upgrade scripts. Discover
actual files, not build directories named `*.sol`. Explicitly named files override
discovery exclusions, subject to the user's engagement scope. Dependencies needed
to establish a claim are supporting context, not silently expanded audit scope.

Detect language automatically:

| Indicator | Language |
|-----------|----------|
| `*.sol` + `foundry.toml` or `hardhat.config.*` | `evm` |
| `*.rs` + `Anchor.toml` or `solana-program` | `solana` |
| `*.rs` + `soroban-sdk` in `Cargo.toml` (no `solana-program`/`anchor-lang`) | `stellar` |
| `*.move` + `aptos_framework` | `aptos` |
| `*.move` + `sui::object` | `sui` |
| `*.cpp`/`*.hpp`/`*.h`/`*.c` + `CMakeLists.txt`/`conanfile.py` (native ledger/consensus C++ codebases like rippled, Bitcoin Core) | `cpp` |

> **Stellar note**: When `LANGUAGE=stellar`, the orchestrator MUST pass `<skill-root>/platform-quirks/stellar.md` as context to every spawned agent (recon, breadth, depth, scanners, verifiers). Stellar has critical state archival semantics (persistent/instance storage archives with preserved values on TTL expiry rather than deleting) that have historically produced invalid findings when misunderstood. See `prompts/stellar/phase4b-lowlevel-templates.md` and `prompts/stellar/phase4b-runtime-templates.md` for the depth templates.

> **C/C++ (consensus-node) note**: When `LANGUAGE=cpp`, the orchestrator MUST pass `<skill-root>/platform-quirks/cpp.md` as context to every spawned agent. The quirks file documents 11 critical behaviors specific to XRPL/rippled-style consensus nodes (TER result class semantics, transactor phase ordering, amendment gating, SLE field access, consensus determinism, invariant coverage, Fiat-Shamir context binding, owner count accounting, cross-tx composition, assertions-are-noops, C++ UB traps) plus a baseline known-issue list (XRPL issues #6863, #6867, #6875, #6884, #6894, #6895, #6908) for deduplication. Every finding must be cross-checked against the known-issue list. See `prompts/cpp/phase4b-lowlevel-templates.md` and `prompts/cpp/phase4b-runtime-templates.md` for the depth templates.

### Phase 1.0 — Deterministic preprocessors (run BEFORE recon agents)

Before spawning recon agents, the orchestrator runs deterministic scripts that emit stable greppable artifacts. This replaces ad-hoc per-agent grep work, lowers token cost, and gives every downstream agent (breadth, depth, Nemesis, validator) the same source-of-truth artifacts.

```bash
# 0. Resolve language + the mandatory platform-quirks file mechanically (v1.22.0).
#    Use LANGUAGE for every {LANGUAGE} placeholder; pass QUIRKS to every agent.
eval "$(scripts/detect_language.sh --src ./contracts | sed 's/=/=/')"   # sets LANGUAGE / QUIRKS / L1_CANDIDATE

# 1. Build recon maps (per rules/docs-intent-map.md, rules/auth-critical-files.md)
scripts/build_recon_maps.sh \
    --lang  $LANGUAGE \
    --src   ./contracts \
    --out   $SCRATCHPAD \
    --docs  .

# 2. Squeeze sources (Rust today; Solidity/Move squeezers are follow-ons)
#    Allowlist comes from $SCRATCHPAD/auth-critical-files.txt.
python3 scripts/squeezers/squeezer_rust.py \
    --collapse-bodies --numbered \
    --keep-full "$(tr '\n' ',' < $SCRATCHPAD/auth-critical-files.txt)" \
    $(find ./contracts -name '*.rs' -not -path '*/target/*' -not -path '*/tests/*' -not -name '*test*.rs') \
    > $SCRATCHPAD/core-minified.rs
```

Artifacts emitted under `$SCRATCHPAD`:
- `guard-map.md`, `state-flags.md`, `integration-map.md`, `math-map.md`, `unsafe-map.md`, `logic-anomaly-map.md`, `blackhat-maps.md`, `divergence-map.md`, `invariant-extract.md`
- `docs-intent-map.md` — consumed by Phase 5d Gate 1a (HARD)
- `auth-critical-files.txt` — consumed by the squeezer and by every agent claiming missing-auth
- `delegate-executor-map.md` — emits `SAFE_MODULE_OR_DELEGATE_EXECUTOR` + `ARBITRARY_PATH_EXECUTION` flags per M-29 (Safe Module / SquidRouter-class). When either flag is true, `access-control-agent`, `periphery-agent`, and `multi-step-operation-safety` MUST reference M-29 and treat findings on those functions as Critical-ceiling. EVM-only.
- `core-minified.rs` — body-collapsed source bundle with `[full-bodies]` / `[collapsed]` tags per file

### Phase 1.1 — Recon agents (4 in parallel)

- **1A (RAG probe)**: Tests `mcp__unified-vuln-db__validate_hypothesis` availability with a trivial call. Sets `RAG_TOOLS_AVAILABLE = true/false` in `build_status.md`. Fire-and-forget — Phase 4b.5 reads the flag.
- **1B (Docs + External)**: Documentation review, fork ancestry, external program verification. Reads `docs-intent-map.md` (already emitted by Phase 1.0) and augments with judgment about which intent signals are load-bearing.
- **2 (Build + Static)**: Inspect build/static artifacts and grep vulnerability patterns. Target compilation follows `rules/execution-policy.md`; when unauthorized or unavailable, record the blocker. Cross-references `unsafe-map.md` (already emitted).
- **3 (Patterns + Surface)**: Attack surface mapping, pattern detection, template recommendations. Augments `auth-critical-files.txt` with per-protocol-type entries (e.g. lending → `pool-configurator/`, vault → `Vault.sol`).

Output: 16+ scratchpad artifacts (Phase 1.0 maps + Phase 1.1 agent outputs).

For accounting, lifecycle or external-dependency targets, read
`references/invariant-provenance.md`: augment the existing maps with cited delta
writes, storage guards, transitions and caller/callee assumptions. Optional Git
signals prioritize source reading; they never establish vulnerability or safety.

> **Tool-call budgets** (per `rules/agent-tool-budgets.md`): every breadth/depth/Nemesis agent operates under a hard Read/Grep cap. Cap defaults are halved in `light` mode, +50% on depth/validator agents in `thorough` mode. Agents end every output with a `budget:` receipt. Findings without `verified:` quotes downgrade to LEAD by default; see `rules/finding-output-format.md`.

---

## PHASE 1.2: TEST-GAP MAP (all modes)

> Full spec: `rules/negative-space.md` → Phase 1.2. Rationale: the gaps in a test suite are usually the gaps in the team's thinking. An entry point nobody wrote an adversarial test for is one the team believes is obviously correct.

Enumerate the repo's tests, map every in-scope entry point and every extracted invariant to its test class (`UNTESTED` / `HAPPY-ONLY` / `ADVERSARIAL` / `FUZZED`), and write `{SCRATCHPAD}/test-gap-map.md`.

**HARD consumption rule**: Phase 4b depth agents receive the `UNTESTED` + `HAPPY-ONLY` sets as a priority list. When depth budget is contested, an `UNTESTED` entry point outranks a finding-derived depth target of equal severity, and the weighting decision is logged. `FUZZED` is not a safety signal — record which invariants the harness actually asserts, since it proves nothing about the ones it does not.

---

## PHASE 2.5: FINDINGS-BLIND PROTOCOL MODEL (core/thorough; sonnet in light)

> Full spec: `rules/negative-space.md` → Phase 2.5.

One agent builds the model of what the protocol is *trying* to be, and is **forbidden** from reading any findings file, `analysis_*.md`, hypothesis list, prior-audit report, known-issue index, `refuted/INDEX.md`, or `patterns/`. That restriction is the point: the agent must describe the intended system, not hunt inside it. Every other agent in this pipeline reads code with a finding list already in context, which is why this pass has to exist separately.

Use the property-record contract from `references/invariant-provenance.md`:
separate local guards from global/cross-system/economic claims, cite derivations
and writers, and distinguish `SPEC-STATED`, `CODE-DERIVED` and `EXPLORATORY`.
Enforcement and validation remain separate from priority. Unread writers or
dependency semantics remain `UNKNOWN`. This agent receives no scan ledger.

It emits `{SCRATCHPAD}/protocol-model.md`: protocol intent in the docs' own words, an **invariant ledger** (each with the `file:line` enforcing it or `NOT ENFORCED IN CODE`), a **value-outflow map** organised by protocol mechanic with the actor gate reaching each site, and any model-vs-code divergence it spots (which enters the finding stream as a normal LEAD).

**Diff at Phase 4c**: invariants and outflow rows that no finding references are the unmodelled region and append to `negative-space.md`. A row that is both `NOT ENFORCED IN CODE` and permissionlessly reachable is promoted to a depth target regardless of remaining budget.

---

## PHASE 3: BREADTH — 8 CORE HACKING AGENTS (+5 ATTACKER-FRAMING IN THOROUGH)

Spawn the core 8 in parallel (light spawns the first 4). Each reads the full source + their agent instructions.

| Agent | Focus | File |
|-------|-------|------|
| 1 | Vector Scan — known attack patterns | `agents/hacking-agents/vector-scan-agent.md` |
| 2 | Math Precision — rounding, overflow, precision loss | `agents/hacking-agents/math-precision-agent.md` |
| 3 | Access Control — auth bypass, privilege escalation | `agents/hacking-agents/access-control-agent.md` |
| 4 | Economic Security — token flow, MEV, price manipulation | `agents/hacking-agents/economic-security-agent.md` |
| 5 | Execution Trace — reentrancy, state ordering, callbacks | `agents/hacking-agents/execution-trace-agent.md` |
| 6 | Invariant — state invariants, coupled variable consistency | `agents/hacking-agents/invariant-agent.md` |
| 7 | Periphery — integration bugs, external protocol assumptions | `agents/hacking-agents/periphery-agent.md` |
| 8 | First Principles — question everything, language-level bugs | `agents/hacking-agents/first-principles-agent.md` |

### Attacker-framing agents (THOROUGH MODE ONLY — added v1.19.0, ported from solidity-auditor v3)

Spawn these 5 ADDITIONALLY in `thorough` mode (skip in `light`/`core`). They hunt cross-lens "gap" bugs the single-specialty core 8 miss. Each cross-references the core agents named below and must NOT re-report a single-lens finding those agents already own.

| Agent | Focus | File |
|-------|-------|------|
| 9 | Asymmetry — paired-function / branch / writer-reader mismatches | `agents/hacking-agents/asymmetry-agent.md` |
| 10 | Boundary — disciplined corner-case enumeration at every external boundary | `agents/hacking-agents/boundary-agent.md` |
| 11 | Flow Gap — execution × periphery × first-principles seams | `agents/hacking-agents/flow-gap-agent.md` |
| 12 | Numerical Gap — precision × invariant × boundary seams | `agents/hacking-agents/numerical-gap-agent.md` |
| 13 | Trust Gap — access × economics × asymmetry seams | `agents/hacking-agents/trust-gap-agent.md` |

> **Roster note**: solidity-auditor v3 shipped 12 agents by RETIRING vector-scan. dewaxguard KEEPS vector-scan (its recon `blackhat-maps`, `parse_findings.py`, self-calibration, and M-18/M-21 depend on it), so the thorough roster is 8 + 5 = **13**.

Each agent uses `agents/hacking-agents/shared-rules.md` for output format, and may consult `references/senior-auditor-sop.md` for the Feynman / Socratic / Inversion mental tools (light-touch, not orchestrator-enforced).

---

## PHASE 3.5: BLIND RE-RUN (core/thorough)

With `loop:N`, compare the first breadth pass only against the blind rerun.
Findings-fed repeats and historical memory never enter this stability measure.

> Full spec: `rules/negative-space.md` → Phase 3.5.

These agents are not deterministic: the same lens over the same code yields two different sets. A single pass therefore samples the space, it does not sweep it. Re-run exactly three lenses on the identical scope — `invariant-agent`, `economic-security-agent`, `first-principles-agent` — with **no exclusion list and no pass-1 finding list in context**. `vector-scan-agent` is deliberately excluded: known attack patterns are the commoditizing half and the most stable across runs, so re-running it buys the least information per token.

This is NOT the exclusion-list rescan pattern. That pattern measures novelty and by construction cannot detect variance; this one measures stability.

Reuse `scripts/parse_findings.py` + `scripts/dedup.py` to compute `stability = |P1 ∩ P2| / |P1 ∪ P2|` on group_keys, per lens. Below 0.3 the lens is effectively random on this codebase and a third run is worth more than any depth agent. Findings unique to pass 2 enter the inventory normally, and their count is recorded — it is the direct measurement of what a single pass would have missed.

---

## PHASE 4a: INVENTORY + MECHANICAL DEDUP (v1.12+)

After all breadth agents return (8 core; 13 in thorough), the orchestrator runs the v1.12 mechanical pipeline. This replaces ad-hoc orchestrator-led dedup (which is unreliable under context saturation) with three deterministic Python scripts:

```bash
# 1. Parse every breadth agent's prose output into the v1.0 findings_table schema.
#    Both formats are supported: `FINDING | ... | group_key:` pipe blocks from
#    hacking-agents AND `## Finding [X-NN]:` markdown blocks (for re-runs).
python3 scripts/parse_findings.py \
    $SCRATCHPAD/analysis_*.md \
    --audit-id "$AUDIT_ID" --phase breadth \
    -o $SCRATCHPAD/findings_breadth.json

# 2. Mechanical dedup — three-stage clustering (exact group_key → same
#    contract+function → file+line proximity → cross-file bug_class tokens).
#    Ambiguous pairs (score 0.70-0.85) are surfaced for LLM tie-break; the
#    vast majority of clusters resolve mechanically.
python3 scripts/dedup.py \
    $SCRATCHPAD/findings_breadth.json \
    -o $SCRATCHPAD/findings_merged.json \
    --clusters-out $SCRATCHPAD/dedup_clusters.json \
    --ambiguous-out $SCRATCHPAD/dedup_ambiguous.json

# 3. Severity routing — apply the Impact×Likelihood matrix from
#    rules/report-template.md plus realism-filter downgrades. Findings
#    without explicit severity get one assigned from impact+likelihood axes.
python3 scripts/severity_router.py \
    $SCRATCHPAD/findings_merged.json \
    -o $SCRATCHPAD/findings_routed.json \
    --diff-out $SCRATCHPAD/severity_changes.json
```

**LLM tie-break for ambiguous clusters** (optional, only when `dedup_ambiguous.json` is non-empty):

Spawn a small `haiku` agent with the ambiguous pair list and ask it to mark each pair MERGE/SEPARATE. Update `findings_merged.json` accordingly. This is the only LLM step in Phase 4a — the rest is deterministic. Typical audit produces 0-5 ambiguous pairs.

**Why mechanical**: An LLM dedup agent on 30+ findings produces non-deterministic groupings — same input → different clusters each run. Python clustering is reproducible, auditable, and 100× cheaper. The orchestrator can still spawn an LLM agent to handle the genuinely ambiguous cases.

**Methodology**: see `methodology/M26-mechanical-inventory-dedup.md` for the full v1.12 workflow, including when to fall back to LLM dedup if scripts are unavailable.

**Outputs consumed downstream**:
- `findings_routed.json` → Phase 4b depth agents (one row per canonical finding becomes a depth input)
- `dedup_clusters.json` → audit trail for the report
- `severity_changes.json` → audit trail for severity adjustments

---

## PHASE 4b: DEPTH — 6 AGENTS

Standard 4 (from Plamen methodology):
- **depth-token-flow**: Vault accounting, donation attacks, fee-on-transfer, share inflation
- **depth-state-trace**: Cross-function state mutations, invariant enforcement
- **depth-edge-case**: Zero state, boundary values, overflow, first/last operations
- **depth-external**: CPI/external call side effects, oracle manipulation, callback safety

NEW 2 (language + runtime specific):
- **depth-lowlevel**: Type casts, unsafe code, serialization, memory safety → `prompts/{LANGUAGE}/phase4b-lowlevel-templates.md`
- **depth-runtime**: VM exploits, tx composition, resource exhaustion, account aliasing → `prompts/{LANGUAGE}/phase4b-runtime-templates.md`

> **Depth targets are not only findings (v1.33.0)**: every depth agent's input list carries `{SCRATCHPAD}/test-gap-map.md` alongside `findings_routed.json`. The `UNTESTED` and `HAPPY-ONLY` entry points are depth targets in their own right — they are where the team's own thinking has a hole, and no finding needs to exist there first. On contested budget, an `UNTESTED` entry point outranks a finding-derived target of equal severity. Log the weighting decision. See `rules/negative-space.md`.

---

## PHASE 4b.1: NEMESIS CROSS-FEED (Thorough only)

Iterative back-and-forth between Feynman Auditor and State Inconsistency Auditor:

```
Pass 1 (Feynman): Question every line, ordering, assumption → Suspects
Pass 2 (State):   Map coupled state pairs, find gaps → Gaps
Pass 3 (Feynman): Re-interrogate State's gaps → Root causes
Pass 4 (State):   Expand from Feynman's root causes → New gaps
... continue until convergence (max 6 passes)
```

Scope: Top 5K lines identified by recon (highest-risk functions only).
Input: Enriched by Phase 4b depth findings.
Output: Feeds into Phase 4c chain analysis.

See: `agents/nemesis/feynman.md` and `agents/nemesis/state-inconsistency.md`

---

## PHASE 5c: MAINNET FORK PoC (Critical/High/Medium)

> **PoC integrity gate (HARD, v1.33.0)**: writing a PoC is cheap now; reading it is the work. Every PoC in Phase 5b and 5c must carry the four receipts from `rules/fork-poc-execution.md` §7 — **mutation check** (revert the bug, the test MUST fail), **positive control** (a known-good operation succeeds through the same harness, mandatory before any negative result stands), **real-path audit** (no mock on the value flow being proven), **assertion audit** (a balance delta at a named address, not a revert or a success flag). Missing or failing any of the four drops the evidence tag to `[CODE-TRACE]`; `[FORK-PASS]` and `[POC-PASS]` both require all four. A test that cannot fail proves nothing.

> **Plain-English requirement**: every PoC file written in this phase MUST follow `rules/plain-english-style.md`. The orchestrator passes that file to every PoC-writer agent's input list. Variable names use roles (`attacker`, `victim`, `owner`), comments explain the attack story in plain English (use the cheatcode-comment dictionary), numbers are round unless the exact number is the bug.

> **Parallel-agent isolation**: when spawning more than one PoC-writing agent at a time, give each its own git worktree (`isolation: "worktree"`) or a unique test subdirectory. Agents sharing one test tree collide: in a 34-agent fan-out, ONE agent's non-compiling harness blocked `forge build` for the entire suite, so later agents had to quarantine-and-restore each other's files mid-run — burning tokens and risking corrupted results. If isolation is unavailable, require each agent to name files with an agent-unique prefix and to verify the suite still compiles before it returns.

For each finding with severity >= Medium:

### EVM (Foundry):
```bash
forge test --match-test testExploit --fork-url {RPC_URL} -vvv
```
- Use `vm.prank()` for caller impersonation
- Use `vm.store()` for state setup
- Use `vm.warp()` / `vm.roll()` for time/block advancement
- Call REAL deployed contract functions
- Assert exploit outcome

### Solana:
```bash
solana-test-validator --bpf-program {PROGRAM_ID} target/deploy/{PROGRAM}.so --url {RPC}
# OR
cargo test --test fork_poc -- --nocapture
```
- Use anchor test framework with forked validator
- Load real program from mainnet
- Create test accounts with `vm.deal` equivalent

### Move (Aptos/Sui):
- Local simulation with mainnet state snapshot
- Or testnet deployment for full E2E

### Evidence Tags:
| Tag | Weight | Meaning |
|-----|--------|---------|
| `[FORK-PASS]` | Strongest | Exploit confirmed on mainnet fork |
| `[POC-PASS]` | Strong | Unit test passes against model code |
| `[CODE-TRACE]` | Moderate | Manual trace with concrete values |
| `[FORK-FAIL]` | Negative | Fork test failed — likely false positive |

---

## PHASE 5d: BUG VALIDATOR (Pre-Submission Quality Gate)

Before including a finding in the final report, score it against the target platform's judging criteria.

### Supported Platforms:
| Platform | Criteria File |
|----------|---------------|
| Code4rena (Competitive) | `references/criteria/c4-competitive.md` |
| Code4rena (Bug Bounty) | `references/criteria/c4-bounty.md` |
| Sherlock (Competitive) | `references/criteria/sherlock-competitive.md` |
| Sherlock (Audit Engine) | `references/criteria/sherlock-audit-engine.md` |
| Sherlock (Bug Bounty) | `references/criteria/sherlock-bounty.md` |
| Cantina | `references/criteria/cantina.md` |
| Immunefi | `references/criteria/immunefi.md` |

### Validation Pipeline (per finding):
1. **Gate 1 — Refutation**: Find the guard that kills the attack
   - **Sub-gate 1a — Docs intent check** (HARD, per `rules/docs-intent-map.md`): grep `{SCRATCHPAD}/docs-intent-map.md` for the function/feature; REJECT if the docs mark the behavior as `by design`/`intentional`/`accepted trade-off`/`out of scope`/`known limitation`. Emit `docs_intent_check:` field.
   - **Sub-gate 1b — Auth check** (when finding alleges missing auth, per `rules/auth-critical-files.md`): confirm whether the source file was emitted `[full-bodies]` or `[collapsed]`; if collapsed, the body must be Read before the finding can stand. Emit `auth_check:` field.
   - **Sub-gate 1c — Source-NatSpec by-design kill** (HARD, per `references/judging.md` Gate 1): grep the contract's OWN source NatSpec/spec for the exact behavior. REJECT on an explicit `"Reverts if X"` (propagating it is specified, not a broken guarantee) or a parameter whose harmful effect IS its documented purpose. Emit `spec_kill:` field. This is the check that `docs-intent-map.md` (scratchpad-only) misses.
2. **Gate 2 — Reachability**: Prove the vulnerable state exists in production
   - **Sub-gate 2a — Enabler verification** (HARD, per `references/judging.md` Gate 2): verify EACH asserted enabler against code (file:line). REJECT if a load-bearing precondition is caller-supplied (victim controls it themselves) or does not exist as claimed. Emit `enabler_check:` field.
3. **Gate 3 — Trigger**: Prove an unprivileged actor can execute
4. **Gate 4 — Impact**: Prove material harm to identifiable victim
   - **Sub-gate 4b — Opted-in disclosed-risk check** (HARD, per `references/judging.md` Gate 4): REJECT if harm hits only a party who voluntarily entered a permissionless, immutable, on-chain-visible market/pool/vault (no involuntary victim) — a real loss does NOT survive this. Emit `optin_check:` field.
   - **Sub-gate 4a — Severity decision tree** (HARD, per `rules/severity-decision-tree.md`): apply the a/b/c questions IN ORDER. The first YES determines severity. Emit `severity_check:` field. Findings whose claimed severity exceeds the tree result get a 10-30 point deduction in the validator score.

### Gate 4.5 — Submission-Slot Routing (Code4rena specific):

After Gate 4, BEFORE writing the finding to its severity slot, apply the platform's submission format rules. For Code4rena specifically (per `references/criteria/c4-competitive.md` Submission Format Rules):

- If finding's trigger is privileged-role action AND defense relies on "normal lifecycle" framing → governance/centralization-class → route to **QA-Bundle as L-N entry** (NOT separate Medium file)
- If AI-4 is contested in validation → governance/centralization-class → same routing
- If finding's only victim is a trusted actor (operator/governor self-attack with no permissionless extraction) → QA-Bundle
- All Lows + Informationals → SINGLE consolidated `QA-Bundle.md`
- Only findings with permissionless trigger AND no admin dependency → separate Medium+ file

**Mandatory pre-submission consolidation gate**: enumerate every Medium/Low candidate and apply the routing matrix. Splitting Lows across multiple files violates Code4rena's one-bundle rule and risks losing QA points.

### Scoring:
- Start at 100, deduct for each issue
- **70+**: Include in report as FINDING
- **40-69**: Include as LEAD with improvement suggestions
- **<40**: Exclude (likely rejected)

### Output per finding:
```
Finding X-NN: [Title]
├─ Platform: [C4/Sherlock/etc]
├─ Claimed Severity: [Critical/High/Medium]
├─ Predicted Severity: [same/downgraded]
├─ Score: XX/100
├─ Evidence: [FORK-PASS/POC-PASS/CODE-TRACE]
├─ Verdict: ✅ LIKELY VALID / ⚠️ BORDERLINE / ❌ LIKELY REJECTED
└─ Improvements: [if borderline]
```

### Gate 5 — Claim-Ledger Verification (final candidates only, per `methodology/M32-claim-ledger-verification.md`)

For every finding scoring **>= 70** (FINDING-class), BEFORE it enters the Phase 6 report:

1. **Decompose** the finding into atomic claims — mechanism chain, enablers (reuse Gate 2 `enabler_check`), dedup/distinctness, severity basis.
2. **Verify each against source** with a `file:line` citation, via an adversarial two-sided read (refute + defend; the code decides). Never mark VERIFIED without a citation; never credit an uncited rebuttal (either direction).
3. **Classify** each: VERIFIED / REFUTED / JUDGMENT (not-a-code-fact — severity, runtime/economic, off-chain timing).
4. **Emit** `{SCRATCHPAD}/verify_ledger_{id}.md` (claim → line → verdict) + a one-line **verification-debt** verdict + the JUDGMENT-only residual.

**HARD gate**: a finding ships only when **verification debt == none** (no unverified/refuted load-bearing claim) AND the JUDGMENT residual is non-empty-honest (a finding with zero interpretive residual is a red flag — a JUDGMENT claim was likely mislabeled VERIFIED). A REFUTED load-bearing claim sends it back (correct the writeup or drop). Do NOT run on LEAD/excluded findings (cost). Extends Gate 2 from load-bearing enablers to the full claim set; does NOT resolve severity (that stays with `severity-decision-tree` + M-27).

---

## PHASE 4b.5: RAG VALIDATION SWEEP (Solodit Database)

After depth loop exits, validate every finding against historical precedent in the Solodit database.

**Full spec (tool priority + fallback chain)**: `rules/rag-validation-sweep.md` — priority `validate_hypothesis` → `search_solodit_live` → `get_similar_findings`/`get_common_vulnerabilities`/`analyze_code_pattern`, then `site:solodit.xyz` WebSearch if all MCP tools fail.

**Output**: `{SCRATCHPAD}/rag_validation.md` — consumed by Phase 5d (bug validator) and Phase 5d.1 (submission hardening).

---

## PHASE 5d.1: SUBMISSION HARDENING

For each finding scored **< 85** by the bug validator:

1. Read the validator's deduction breakdown
2. For each deduction > 5 points, apply the targeted fix:
   - **"AI-21/weird token risk"** → Run Inconsistency Check: grep codebase for correct pattern used elsewhere. Add `precedent:` evidence.
   - **"Trust debate risk"** → Add Trust Boundary section: role type (admin/infra/user), compromise impact, immune paths.
   - **"Loss not quantified"** → Add Platform Threshold math from `rules/report-template.md` quantification rules.
   - **"Likely dup"** → Ensure finding has differentiating evidence (fork PoC, unique analysis angle, inconsistency proof).
   - **"Missing PoC"** → Escalate to Phase 5c fork PoC queue.
3. Re-score after hardening. If still < 70 → downgrade to LEAD.

---

## PHASE 6: REPORT

Output: `AUDIT_REPORT.md` in the audit workspace. For this user's clean-clone
setup, keep reports, receipts and PoCs outside the original protocol checkout.
When `loop:N` or `memory:true` is requested, assemble persisted receipts with
`scripts/scan_records.py` and attach `pass-appendix.md` per
`references/scan-workflow.md`. It preserves all dispositions and text variants;
existing validation gates decide what becomes a final submission finding.

Format: Platform-specific (C4 submission format, Sherlock format, etc.)

> **Plain-English requirement (HARD)**: every report writer agent (tier writers, assembler, Pashov-style formatter) MUST receive `rules/plain-english-style.md` in its input list, alongside `rules/report-template.md` and `references/report-formatting.md`. The validator deducts 5 points per finding whose Description does not follow the four-sentence shape (what is wrong → why it matters → who triggers it → what the user sees) or whose surviving banned jargon is not defined on first use. The post-write self-check at the bottom of `rules/report-template.md` is mandatory before the report is saved.

For each finding:
- Clean sequential IDs (C-01, H-01, M-01, L-01)
- Plain-English Description in the four-sentence shape (what is wrong → why it matters → who triggers it → what the user sees)
- Impact stated in dollars, percent, or a clear user-action verb
- Quantification ledger (`victim` / `loss` / `attacker_cost` / `recoverable`) for every finding above Low — see `rules/severity-decision-tree.md` → Quantification gate
- PoC (fork test preferred), with comments per the cheatcode-comment dictionary and the four §7 integrity receipts
- Recommended fix as: one-sentence fix → code diff → one-sentence "what this prevents"
- Validation score

### MANDATORY section: "What this audit did not cover"

Sourced from `{SCRATCHPAD}/negative-space.md`. It states, in plain English: entry points and invariants with no team test and whether depth reached them; invariants and value-outflow sites from the protocol model that no finding touched; per-lens stability numbers from Phase 3.5 plus the count of findings only one pass found; and anything examined but left unresolved either way, with the reason.

**Prohibited phrasing in every report** (global rule A-1): "full coverage", "all paths analyzed", "the contract is clean", "no issues found in X", and the word *coverage* applied to a throughput count. A report with no negative-space section is incomplete, not clean. The correct phrasing for a quiet area is: *"this run surfaced nothing in X; at lens stability S that is weak/no evidence of absence."*

---

## POST-AUDIT: PHASE A RETROSPECTIVE GATE (MANDATORY — v1.20.0, Tier 2 #4)

> **An audit is NOT closed when the report ships.** It closes only after outcomes are compared against ground truth. Without this loop, no signal exists on whether any methodology actually helped — the system is open-loop and every other improvement is theater.

On report delivery (Phase 6 complete), the orchestrator MUST do exactly one of:

1. **Ground truth available** (contest results published, client triage returned, bounty verdicts in): run the skill's `improve` workflow — build the Finding Alignment Matrix, compute recall/precision, classify every miss through the RC-AGENT presumption gate, and append the metrics row to `MEMORY.md` + the audit line to `LEARNED_INDEX.md`.
2. **Ground truth NOT yet available**: append a row to `MEMORY.md` with `Recall% = DEFERRED (results expected ~{date})`. The deferred row is a standing obligation — when results land, re-open the skill's `improve` workflow and backfill the row. `TBD` rows older than 2 entries are a workflow violation; chase the results or mark the audit `no-ground-truth` explicitly.

Either path also requires the `LEARNED_INDEX.md` growth-protocol steps (promote methodologies, archive patterns, enrich platform-quirks, commit + push).

---

## OPTIONS

| Flag | Effect |
|------|--------|
| `light` | Sonnet-only, no Nemesis, no fork PoC |
| `core` | Opus+Sonnet, fork PoC for Medium+, no Nemesis |
| `thorough` | Full pipeline including Nemesis, fork PoC for all, bug validator |
| `nodocs` | Skip documentation analysis |
| `docs:{url}` | Provide documentation URL |
| `network:{name}` | Set chain for fork testing (ethereum, arbitrum, base, solana, etc.) |
| `platform:{name}` | Set judging platform (c4, sherlock, cantina, immunefi) |
| `scope:{file}` | Limit audit scope |
| `loop:N` | Opt-in 1-10 findings-fed breadth passes; persisted receipts, one validated union and final appendix (skill orchestrator only) |
| `memory:true` | Opt-in prior-scan identity history outside the clone; no automatic verdict or suppression (skill orchestrator only) |
| `proven-only:true` | Cap unproven findings at Low severity |

---

## FILE STRUCTURE

```
dewaxguard/
├── SKILL.md                          # This file (orchestrator)
├── VERSION / README.md / CHANGELOG.md
├── MEMORY.md                         # Metrics ledger (one row per audit/post-mortem)
├── LEARNED_INDEX.md                  # One-line summary per past audit + growth protocol
├── methodology/                      # Cross-language M-NN templates with trigger_* frontmatter (v1.20.0)
│   ├── INDEX.md                      #   registry M-03..M-30 (read every preflight)
│   └── M{03..30}-*.md                #   code/artifact/process-triggered methodologies
├── refuted/
│   └── INDEX.md                      # Cross-audit refuted classes RF-NN (v1.20.0, Tier 1 #3)
├── failure-modes/
│   └── INDEX.md                      # Class-level miss ledger FM-NN (v1.22.0, Tier 3.9) — gap map, not hypotheses
├── patterns/                         # Real-finding case studies, one dir per audit
│   ├── INDEX.md
│   └── xrpl-2026-04/
├── platform-quirks/                  # Language-specific lessons: cpp, stellar, rust, go
├── contest/
│   └── sherlock/                     # poc-requirements, dedup-workflow, submission-structure
├── improve/
│   ├── IMPROVE.md                    # Post-audit improvement (needs ground truth)
│   ├── SELF-CALIBRATE.md             # Auto-runs after each audit (no ground truth)
│   ├── BATCH-IMPORT.md / BENCHMARK.md / CONSOLIDATE.md
│   ├── SELF-IMPROVEMENT-PLAN-2026-04.md   # Tier 1-4 roadmap + status table
│   └── proposals/                    # Deferred proposals (3-strike rule)
├── benchmarks/                       # Known-vulnerable contracts for regression testing
│   ├── manifest.json
│   └── evm/ solana/ sui/
├── agents/
│   ├── hacking-agents/               # Phase 3: 8 core + 5 thorough-only + shared-rules.md
│   ├── nemesis/                      # Phase 4b.1: feynman.md + state-inconsistency.md
│   ├── l1/                           # L1 mode: depth-consensus-invariant + depth-network-surface
│   ├── methodology-adversary.md      # Preflight Step 3 gate (v1.22.0, Tier 3.7) — demotes mis-fired templates
│   ├── depth-token-flow.md           # Phase 4b: standard depth agents
│   ├── depth-state-trace.md / depth-edge-case.md / depth-external.md
│   └── depth-lowlevel.md / depth-runtime.md   # language + runtime specific
├── prompts/
│   ├── phases/                       # Driver-mode phase prompts (00_preflight .. 60_report)
│   └── {evm,solana,stellar,aptos,sui,cpp}/    # phase4b-lowlevel + phase4b-runtime templates
├── rules/                            # finding-output-format, chain-analysis-prompt, report-template,
│                                     # fork-poc-execution (+ §7 PoC integrity gate, v1.33.0),
│                                     # severity-matrix, l1-severity-matrix, docs-intent-map,
│                                     # severity-decision-tree (+ quantification gate, v1.33.0),
│                                     # negative-space (v1.33.0 — phases 1.2 / 2.5 / 3.5 + report section),
│                                     # auth-critical-files, agent-tool-budgets, realism-filter,
│                                     # agent-failure-recovery, plain-english-style,
│                                     # rag-validation-sweep, cross-class-preflight-firewall
├── scripts/
│   ├── build_recon_maps.sh           # Phase 1.0 recon maps incl. M-29/M-30 detector flags
│   ├── detect_language.sh            # Phase 1.0 Step 0: deterministic language + quirks resolution (v1.22.0)
│   ├── match_methodologies.sh        # Preflight Step 3: trigger-aware methodology selection (v1.20.0)
│   ├── parse_findings.py / dedup.py / severity_router.py   # Phase 4a mechanical pipeline (v1.12)
│   ├── grep_v12.sh                   # M-25 V12-style known-issue dedup helper
│   ├── blind_benchmark.sh            # Answer-blind benchmark prep (v1.21.0)
│   ├── score_benchmark.py            # Mechanical benchmark scorer (v1.21.0)
│   ├── run_benchmarks.sh             # End-to-end blind regression harness: prep + score + aggregate (v1.22.0)
│   ├── selfcheck.sh                  # Skill-integrity gate — 13 checks (v1.22.0)
│   ├── dewaxguard_driver.py          # Driver mode (v1.13+) with phase gates + crash resume
│   ├── bake_l1.sh                    # L1 mode Phase 0.5 bake (ast-grep/opengrep indexing)
│   ├── findings_table.schema.json
│   ├── gates/                        # content_check.py + coverage_check.py (driver-mode gates)
│   └── squeezers/squeezer_rust.py    # Rust body-collapse with auth-critical allowlist
└── references/
    ├── attack-vectors/attack-vectors.md
    ├── criteria/                     # c4-competitive, c4-bounty, sherlock-competitive,
    │                                 # sherlock-bounty, cantina, immunefi
    ├── report-formatting.md / judging.md
    └── senior-auditor-sop.md         # Feynman/Socratic/Inversion mental tools (light-touch)
```
