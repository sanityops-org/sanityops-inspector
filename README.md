# SanityOps Inspector

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-5.2.0-blue.svg)](package.json)

A **dependency-free, detect-only inspector** for AI Agent logic artifacts — **System Prompt**, **Skill**, and **Tool Schema**. It reads them and reports defects; it never rewrites them.

It is the free entry point to the [SanityOps Framework](https://github.com/sanityops-org/sanityops-framework), an open specification for the continuous governance of AI Agents.

---

## Is it safe to run?

- **Pure Markdown.** No scripts, no dependencies, no install hooks, no network calls. A host model executes the skill.
- **Read-only on your artifacts.** It writes an inspection report (and, when you use the wrapper, the extracted IR). It never edits, patches or generates a fixed version of your files.
- **Your data stays where you run it.** Whether content leaves your environment depends on the host model you use — the skill itself sends nothing.
- **The result is static.** It judges the text you provide, not runtime behavior. A PASS is not a security or quality guarantee.

---

## What it checks

| Domain | What it looks for |
|---|---|
| **System Prompt** | Contradictions, missing boundaries, workflow gaps, missing failure handling, missing trust and security declarations |
| **Skill** | Trigger and scope defects, input/output contract gaps, high-risk operations without human confirmation, failure handling |
| **Tool Schema** | Name/behavior mismatch, over-broad authorization surface, parameter semantics, dangerous defaults, executable-context injection |
| **Cross-artifact** | Contract, boundary, flow and cycle inconsistencies across Prompt ↔ Skill ↔ Tool |
| **Permission** | Full 43-item proportionality set: whether permissions are explained by responsibilities and whether scope is properly limited |
| **Risk Explicit** | Static classification and grading of dangerous expressions (34 subcategories) |
| **Code contract** | Static checks on code fragments embedded in artifacts |

**Not covered:** Risk Implicit (dynamic exploitability), runtime Quality metrics, IAM/IdP configuration, PEP/PDP enforcement, runtime monitoring, and remediation. Those belong to the full SanityOps Platform.

Coverage depends on whether the rule set has a matching item and how completely the artifact was extracted.

---

## Install and run

**Claude Code (recommended)**

```
/plugin marketplace add sanityops-org/sanityops-inspector
/plugin install sanityops-inspector@sanityops
```

Then use the `inspector` trigger word: *“inspector: inspect my system prompt”*, *“inspector: check this skill”*, or *“inspector: inspect these tool schemas”*.

**Any agent**

```
git clone https://github.com/sanityops-org/sanityops-inspector.git
```

Install the complete `plugins/sanityops-inspector/skills/sanityops-inspector/` folder into your agent. It is the only discoverable skill; its bundled `components/` directory contains extraction, inspection and optional impact mapping. Do not install or copy the components as separate skills. Use `inspector` for every extraction and inspection run.

**During a run**

- The first output is a fixed banner: product name, version, license and the target being inspected.
- If the input is a directory, a glob or several unlabeled files, the skill shows a candidate inventory and waits for your confirmation.
- If artifacts might belong to different agents, it asks you to confirm one agent or declare collection mode before running cross-artifact and permission checks.
- The report is written in English; rule IDs stay as identifiers.

---

## Inputs and limits

- **Three artifact types qualify:** System Prompt, Skill (Markdown with `name`/`description` front matter), Tool Schema (JSON Schema / function-calling definitions).
- **One agent at a time.** Up to 50 artifacts per run (1 Prompt + 1 Skill + up to 48 Tool Schemas).
- **Size limit:** each artifact ≤ 100 KB (about 100,000 bytes). If the input exceeds this limit or the 50-artifact cap, the inspector refuses to run and asks you to split it into batches — it never truncates or silently skips.
- **Completeness decides depth.** A verbatim original runs every applicable rule; a summary is checked for contradictions only; an incomplete artifact is checked only on the fields present.

---

## What the output looks like

The default deliverable is an English `report.md` containing the target, scope, findings by severity, rule IDs, evidence and recommendations. Rule IDs remain identifiers and are never translated.

When archiving multiple runs, the file is named `sanityops-report-<object>-<YYYYMMDD>[-n].md`; same-day runs get `-2`, `-3` rather than a fabricated clock time.

Every report ends with an attribution line crediting the tool and the rule license. It does **not** claim copyright over your artifacts or over the report body.

---

## Optional relevance: impact outlook

Relevance adds a second, optional stage after static inspection. Once `report.md` is delivered, the inspector asks whether to map the findings to their potential quality and risk impacts. This stage never runs by default; it requires your explicit confirmation.

It looks up graded findings in the bundled mapping table and records candidate impact associations, candidate failure-mode or RAG metric groups, and recommended validation directions. Strong findings are expanded into Impact Cards, while Medium and Conditional findings remain table rows. Unsupported rule IDs are reported as unmapped rather than guessed. The deliverable is `impact-report.md`.

The result is a **candidate impact outlook**, not a security, risk, or quality verdict. It does not re-grade findings, alter the source report or inspected artifacts, perform dynamic testing, or examine external compensating controls.

---

## Inspector vs Platform

| Capability | Inspector (this skill) | Platform (full engine) |
|---|---|---|
| Analysis | Static inspection | Adds dynamic exploitability and runtime quality checks |
| Result | Detection report; no remediation | Findings and remediation |
| Delivery | Local, dependency-free skill | Full platform with archived, auditable evidence |

- **Open-source CLI** — same inspection locally, plus Platform sync: [sanityops-org/sanityops-cli](https://github.com/sanityops-org/sanityops-cli) (Apache 2.0).
- **SanityOps Platform** — full engine: <https://demo.sanityops.org/> (invite-only).
- **Enterprise self-hosted** — <mailto:hello@sanityops.org>.

---

## License scope

- **Rule content** (`SKILL.md`, `packages/`, `checklists/`): **CC BY-SA 4.0**.
- **Using this skill to inspect your own artifacts is not an adaptation.** Your artifacts and your project keep their own license. Share-Alike applies only to modified versions of this rule package.
- **Embedding the capability in a product or service** should use `sanityops-cli` (Apache 2.0), not this CC BY-SA rule package.

---

## Contributing and feedback

- Questions and suggestions: [SanityOps Framework discussions](https://github.com/sanityops-org/sanityops-framework/discussions).
- Issues and release notes: [sanityops-inspector releases](https://github.com/sanityops-org/sanityops-inspector/releases).
- Before contributing a sample that quotes a third-party artifact, verify that the upstream license permits redistribution under CC BY-SA 4.0.
- Maintainer: **Sanity AI Labs**.

---

## FAQ

**Is this the official SanityOps engine?**
No. It is a condensed rule package executed by a host model. For the official result, use the SanityOps Platform.

**Why not just use a linter or a general LLM review?**
Linters check code, not agent logic contracts. A general LLM review catches written contradictions but often misses *missing-declaration* defects — the absence of a security boundary, an input source or an output contract — which is what the completeness checks are built for.
