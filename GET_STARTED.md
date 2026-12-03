# SanityOps Inspector — Quick Start

A dependency-free, detect-only inspector for AI Agent logic artifacts (**System Prompt / Skill / Tool Schema**), built on SanityOps Framework v1.1.

## Option 1: Claude Code (recommended)

```
/plugin marketplace add sanityops-org/sanityops-inspector
/plugin install sanityops-inspector@sanityops
```

Then say: *“inspect my system prompt”*, *“check this skill”*, or *“inspect these tool schemas”*.

Verify and update later:

```
/plugin marketplace list              # confirm the marketplace is registered
/plugin marketplace update sanityops  # refresh to pick up new releases
```

## Option 2: Clone / download

```
git clone https://github.com/sanityops-org/sanityops-inspector.git
```

Install the skill folders under `plugins/sanityops-inspector/skills/` into your agent:

- `sanityops-inspect-only/` — inspection only (use when the artifact or IR is ready)
- `sanityops-extract-only/` — extraction only (find and segment artifacts in a document)
- `sanityops-inspector/` — one command for extract + inspect

## First run

1. **Banner first.** The run starts with a fixed three-line banner showing the product name, version, license and the target being inspected.
2. **Input confirmation.** For a directory, glob or several unlabeled files, the skill lists candidate artifacts and waits for your confirmation before extracting.
3. **Agent membership.** If artifacts may belong to different agents, it asks you to confirm one agent or declare collection mode. Cross-artifact and permission checks do not run until you answer.
4. **Report language.** The report follows your language; rule IDs (`QD-P-*`, `QD-PM-*`, `EX-*`, …) stay as identifiers.

## What you get

- One `report.md`: banner, metadata (tool version, inspection date, run ID), notice and limitations, summary by domain and severity, findings with location and original text, pending items, other findings, recommendations, and an attribution footer.
- Default file name is `report.md`; archived runs use `sanityops-report-<object>-<YYYYMMDD>[-n].md`.

## Boundaries

- Detect-only: it reads and reports; it never modifies your artifacts.
- Static only: not a runtime security or quality gate.
- Permission checks cover declared scope, not IAM/IdP configuration or runtime enforcement.
- Input limits: up to 50 artifacts per run; 2,000 tokens per Tool Schema, 30,000 per System Prompt, 100,000 per Skill, 200,000 per run.
- A summary input is checked for contradictions only; an incomplete artifact is checked only on the fields present.

## Privacy

- The skill is pure Markdown: no scripts, no dependencies, no network requests.
- Inspection runs in your local host model. Whether content leaves your environment depends on the model you use (for example, a cloud-hosted Claude model receives your content).

## Troubleshooting

| Symptom | What it means |
|---|---|
| “Not executed — rule assets unavailable” | `packages/` or `checklists/` were not installed with the skill; reinstall the skill folder. |
| Many items under “Pending confirmation” | The input was summarized, truncated or missing declarations the rules cannot verify; supply the original artifact. |
| No cross-artifact or permission findings | Agent membership was declared as collection mode, or the artifacts have no real relationship. |
| Report language differs from your prompt | State the language explicitly in the request; the report follows the user’s language. |

## Feedback

Questions and suggestions: [SanityOps Framework discussions](https://github.com/sanityops-org/sanityops-framework/discussions). Release notes: [sanityops-inspector releases](https://github.com/sanityops-org/sanityops-inspector/releases).
