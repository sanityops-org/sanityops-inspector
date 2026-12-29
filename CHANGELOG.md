# Changelog

All notable changes to SanityOps Inspector are documented here. The plugin, package, wrapper and inspect-only component follow the product version; the other bundled components carry their own versions.

## Unreleased

### Fixed

- **Extraction entry contract.** The extraction component is explicitly wrapper-loaded and must run before inspection; its former "do not use when inspection is requested" wording is removed.
- **Context viability.** The extractor now treats the 50-artifact / 100 KB limits as input caps rather than a guarantee that every maximum-sized set fits the host context. It refuses silent truncation and asks for a narrower scope when the full IR and rule assets cannot be processed.
- **Extraction fidelity.** Completeness and correctness are kept separate; a suspected transcription/assembly mismatch is recorded at the affected source span rather than silently treated as verified verbatim content.
- **Operation-risk classification.** OR-L cues now include common create/update/modify/submit/publish operations, while classification remains based on effect and reversibility rather than keyword matching alone.
- **Pure-Markdown execution boundary.** `program` / `hybrid` are clarified as source method labels, not permission to execute or simulate deterministic pre-screens. Unsupported parsing, decoding, normalization, OCR, database or runtime work is recorded as not executed.
- **Cross activation and coverage.** Cross groups are loaded only when their own relationship gate is satisfied. Coverage excludes inactive groups, unmapped candidates and Explicit risk classifications; per-field instance keys and rule-mapped U/X states are made explicit.
- **S/M overlap.** Where the same rule is present in both partitions, S supplies discovery evidence and M owns the single verdict, preventing duplicate assessment/counting.
- **Permission admission.** Gate-0 now reuses completed Prompt/Skill/Tool/Cross P0 verdicts and existing IR facts before loading Permission assets. A failed gate records `Permission Not Executed` without QD-PM findings, N/A rows, scoring, or degraded conclusions.
- **Recurring Meal Planner drift.** Existing semantic guards now cover required-parameter sources, prose output contracts, task-scope closure, bidirectional metadata, literal query-tool naming, pattern/format precedence, runtime-error evidence, unique trigger routing, and same-fact primary/INHERITED deduplication. The minimal ledger adds evidence locations for high-drift PASS verdicts without another review pass.
- **Downstream handoff.** Relevance now reads object and location separately and preserves the source Problem field; test design consumes the resulting object and defect-fact fields consistently.
- Public README, Quick Start and extraction design rationale now reflect these boundaries.

### Unchanged

- No framework rule IDs, defect definitions, checklist applicability conditions or P0/P1/P2 severity values are intentionally changed.
- No scripts, parsers, decoders, dependencies, extra model passes, repeated full reviews or new runtime steps are introduced.

## 5.3.1 — 2026-12-20

### Added

- **Cross-artifact reconciliation gate.** `ledger-gate.md` makes invocation edges explicit, separates load control from per-item applicability, defines minimal ledger counting units, and restricts missing/undeclared conclusions to `absent_after_full_object_read` evidence.
- **Recurring stability guards and mandatory coverage.** `stability-ledger.md` fixes the explicit-evidence standard, composed-prompt object scope, missing-declaration acceptance guards, finding anchoring/counting, and literal severity lookup. Every loaded rule and applicable object must now appear in the report's `Coverage ledger` as `P/F/O/N/U/X`, with counts reconciled to Findings, Other findings and Pending.
- **Optional validation-test design.** `sanityops-testgen-only` v1.0.0 consumes a confirmed `impact-report.md` and produces `validation-tests.md` using a bundled template map. It runs only after a separate user confirmation, designs tests only, and never executes them.

### Changed

- **Contradiction discovery strengthened.** The Prompt, Skill and Cross semantic-discovery packages now cross-check bodies, examples, flow-chart branches, state-table rows, tool-call examples and other declarative surfaces for contradictory claims as actively as missing declarations.
- **Wrapper flow extended.** The wrapper loads the two inspection gate documents and offers the optional test-design step only after the optional Relevance step has been confirmed and completed.
- **Version metadata updated.** The plugin, package, wrapper and inspect-only component are 5.3.1; extract-only remains 5.2.0, relevance-only remains 1.0.2, and testgen-only is 1.0.0. Framework rule IDs, rule definitions and checklist severity are unchanged.

## 5.2.0 — 2026-12-13

### Changed

- **Single discoverable entry point.** Only `skills/sanityops-inspector/SKILL.md` remains a skill manifest. Extraction, inspection and relevance moved under `skills/sanityops-inspector/components/` and their manifests renamed to `COMPONENT.md`; hosts can no longer discover or invoke them as standalone skills. The wrapper reads these component documents directly and always runs extraction before inspection.
- **Installation simplified and dependencies updated.** Install the complete inspector folder, including `components/`. `sanityops-doublecheck` now reads the internal component paths instead of invoking standalone child skills. Product version is 5.2.0 across the wrapper, extraction/inspection components, package and plugin manifest; the relevance component is 1.0.2.
- **Relevance offer made mandatory.** Step 3 now requires the wrapper to ask about the optional relevance step as a turn boundary — in the same reply that delivers `report.md` — and to ask once more if the user gives no answer, rather than silently ending the run. The offer is skipped only when no interactive channel is available. Reverses the non-blocking behavior introduced in 5.1.1.

## 5.1.2 — 2026-12-13

### Fixed

- **Entry point hardened: `inspector` can no longer route to the sub-skill.** `sanityops-inspector` §2 now states unconditionally that the `inspector` trigger word always enters the wrapper and the wrapper always runs extract → inspect, including for a single clean E1 artifact (extract then emits a trivial IR). The previous "clean artifact may skip the wrapper" exception is removed, and with it the self-judgement branch that let the executor bypass extraction. `sanityops-inspect-only` now declares that it is standalone only when the user explicitly names `inspect-only`; under `inspector` it runs as a wrapper component and consumes only the wrapper's IR. Resolves the repeat bypass reported on the taxi-travel-assistant case.

## 5.1.1 — 2026-12-12

### Changed

- **Wrapper direct-input exception made determinable:** `sanityops-inspector` §2 now names the direct-input case `clean artifact` (not `clean file`) and anchors "clean" to extract-only E1 — nothing to segment, no code shell to strip, no schema to assemble. A direct path that cannot state these bases falls back to the wrapper.
- **Step 1 clarified:** running `sanityops-extract-only` means materializing the IR and handing it to step 2; reading its rules as a reference manual is not running it.
- **Step 3 made non-blocking:** after delivering `report.md` the wrapper prints a plain-text optional relevance offer and ends the run; if no interactive channel is available, the offer is skipped and the completed inspection is unaffected.
- **Trigger words made exclusive:** each skill now declares exactly one trigger word — `inspector` (wrapper), `extract-only`, `inspect-only`, `relevance-only`. The overlapping aliases (`full check`, `extract and inspect`, `single check`, `inspect only`, `relevance`, `impact outlook`, `impact mapping`) are removed, so a request naming `inspector` can no longer be routed to the single-skill inspector. README and Quick Start examples now cite the `inspector` trigger word explicitly.

## 5.1.0 — 2026-12-12

### Added

- **`sanityops-relevance-only` skill (v1.0.1):** an optional, downstream, read-only impact-mapping layer. It consumes a `report.md` from `sanityops-inspect-only` and outputs candidate Impact Cards in `impact-report.md`, mapping each defect to attack surfaces, impact dimensions, mapping strength, candidate failure modes and RAG metrics via a self-contained `references/relevance-map.md`. It never re-judges a defect, never changes a severity, and never runs by default.
- **Wrapper third step:** `sanityops-inspector` now offers an optional, user-confirmed impact-mapping step after delivering `report.md`. The flow stops at `report.md` unless the user explicitly confirms.

### Changed

- **Version alignment:** the plugin manifest and the three core skills (`sanityops-extract-only`, `sanityops-inspect-only`, `sanityops-inspector`) are aligned at 5.1.0. `sanityops-relevance-only` carries its own independent version (1.0.1).

## 5.0.0 — 2026-12-03

### Changed

- **Execution model:** single-agent, sequential inspection replaces the parallel S/M sub-agent design. One context loads the IR and assets, runs Phase S (semantic discovery), Phase M (per-rule verdicts), merges once, and writes one report. No sub-agents, no intermediate candidate files.
- **Rule assets:** rules are organized as `packages/{domain}.package.md` (discovery guidance) plus `checklists/{domain}-checklist.s.md` / `-checklist.m.md` (route S and route M verdict sources). The legacy `references/` set is retired.
- **Report contract:** every run starts with a fixed product banner; every report carries tool/version, inspection date, run ID, scope limits, and an attribution footer. Reports are written in English.
- **File naming:** default `report.md`; archived runs use `sanityops-report-<object>-<YYYYMMDD>[-n].md` instead of a fabricated clock time.
- **Version alignment:** plugin manifest, package manifest and all three skills are aligned at 5.0.0.
- **Language:** the skill implementation, the rule content and the report template are all English.

### Removed

- The experimental `prototype/` mechanical harness is no longer shipped inside the skill directory, keeping the published package pure Markdown.

### Unchanged

- Rule semantics, severity, applicability conditions, merge rules and the detect-only posture are unchanged from v4.0.0.

## 2.0.1 — 2026-11-21

### Changed

- Fold PASS/N/A verdicts by default; emit the complete verdict ledger only on request.

## 2.0.0 — 2026-11-20

### Changed

- Renamed the product to **SanityOps Inspector**.
- Split the tool into `sanityops-extract-only` and `sanityops-inspect-only`, with `sanityops-inspector` as the orchestration wrapper.
- Introduced the seven-stage inspection flow and the condensed rule sets.

Earlier releases: see [GitHub releases](https://github.com/sanityops-org/sanityops-inspector/releases).
