# SanityOps Inspector — Quick Start

A dependency-free, detect-only inspector for AI Agent logic artifacts (**System Prompt / Skill / Tool Schema**) — Inspect (including Cross and Permission), Risk Explicit, and draft code-contract checks, plus optional Relevance and validation-test-design passes — built on the SanityOps Inspect and Risk Explicit specs v1.1, Relevance v1.2 and Risk Implicit v1.1.

## Option 1: Claude Code (recommended)

```
/plugin marketplace add sanityops-org/sanityops-inspector
/plugin install sanityops-inspector@sanityops
```

Then use the `inspector` trigger word: *“inspector: inspect my system prompt”*, *“inspector: check this skill”*, or *“inspector: inspect these tool schemas”*.

Verify and update later:

```
/plugin marketplace list              # confirm the marketplace is registered
/plugin marketplace update sanityops  # refresh to pick up new releases
```

## Option 2: Clone / download

```
git clone https://github.com/sanityops-org/sanityops-inspector.git
```

Install the complete `plugins/sanityops-inspector/skills/sanityops-inspector/` folder into your agent. Only this folder contains a `SKILL.md`; the bundled `components/` are internal and must stay inside it. Use `inspector` for extraction and inspection, including a single clean artifact.

## First run

1. **Banner first.** The run starts with a fixed three-line banner showing the product name, version, license and the target being inspected.
2. **Input confirmation.** For a directory, glob or several unlabeled files, the skill lists candidate artifacts and waits for your confirmation before extracting.
3. **Agent membership.** If artifacts may belong to different agents, it asks you to confirm one agent or declare collection mode. Cross-artifact, Permission and NL-B checks do not run until you answer.
4. **Report language.** The report is written in English; rule IDs (for example `QD-*`, `QC-*`, `NL-*`, and `NR-*`) stay as identifiers.

## What you get

- An extraction intermediate (`{input_basename}.ir.md`) handed to the inspector.
- One `report.md`: metadata (tool version, inspection date, run ID), notice and limitations, summary by domain and severity, findings with location and original text, pending items, other findings, recommendations, and an attribution footer.
- After `report.md`, you are offered the optional Relevance pass; on confirmation you get `impact-report.md`. It never runs by default.
- After `impact-report.md`, a separate confirmation controls the optional test-design pass, which produces `validation-tests.md` but never executes a test.
- Default file name is `report.md`; archived runs use `sanityops-report-<object>-<YYYYMMDD>[-n].md`.

## Boundaries

- Detect-only: it reads and reports; it never modifies your artifacts.
- Static only: not a runtime security or quality gate.
- Permission checks cover declared scope, not IAM/IdP configuration or runtime enforcement.
- Input limits: up to 50 artifacts per run; each artifact ≤ 100 KB. If the input exceeds these limits, the inspector refuses to run and asks you to split it into batches — it never truncates. These caps do not guarantee that every maximum-sized batch fits the active model context; when the complete IR and rule assets cannot be processed without truncation, the extractor asks you to narrow the scope.
- A summary input is checked for contradictions only; an incomplete artifact still runs all checks — its missing base field is itself a fact to check, never a reason to skip a domain.

## Privacy

- The skill is pure Markdown: no scripts, no dependencies, no network requests.
- Inspection runs in your local host model. Whether content leaves your environment depends on the model you use (for example, a cloud-hosted Claude model receives your content).

## Troubleshooting

| Symptom | What it means |
|---|---|
| “Not executed — rule assets unavailable” | The internal component's `packages/` or `checklists/` are missing; reinstall the complete inspector folder. |
| Many items under “Pending confirmation” | Items are UNCERTAIN, unmapped, or have insufficient or conflicting evidence. Supply the original artifact and any missing declarations or evidence; unmapped items may stay pending until a matching rule exists. |
| No cross-artifact or permission findings | The checks ran and found no reportable defects, or they did not run (collection mode, or no real relationship between artifacts). |

## Feedback

Questions and suggestions: [SanityOps Framework discussions](https://github.com/sanityops-org/sanityops-framework/discussions). Release notes: [sanityops-inspector releases](https://github.com/sanityops-org/sanityops-inspector/releases).
