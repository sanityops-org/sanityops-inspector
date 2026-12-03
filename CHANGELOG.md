# Changelog

All notable changes to SanityOps Inspector are documented here. Releases follow the product version, which is shared by the plugin, the package and the three bundled skills.

## 5.0.0 — 2026-12-03

### Changed

- **Execution model:** single-agent, sequential inspection replaces the parallel S/M sub-agent design. One context loads the IR and assets, runs Phase S (semantic discovery), Phase M (per-rule verdicts), merges once, and writes one report. No sub-agents, no intermediate candidate files.
- **Rule assets:** rules are organized as `packages/{domain}.package.md` (discovery guidance) plus `checklists/{domain}-checklist.s.md` / `-checklist.m.md` (route S and route M verdict sources). The legacy `references/` set is retired.
- **Report contract:** every run starts with a fixed product banner; every report carries tool/version, inspection date, run ID, scope limits, and an attribution footer. Reports are bilingual, following the user's language.
- **File naming:** default `report.md`; archived runs use `sanityops-report-<object>-<YYYYMMDD>[-n].md` instead of a fabricated clock time.
- **Version alignment:** plugin manifest, package manifest and all three skills are aligned at 5.0.0.
- **Language:** the skill implementation is English; the rule content is English; report templates are maintained in Chinese and English.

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
