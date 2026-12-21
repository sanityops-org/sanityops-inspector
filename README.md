# SanityOps Inspector

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-5.3.1-blue.svg)](package.json)

**Finds the defects in your agent's logic artifacts, then maps their impact:**

- **Inspect** — prompts, skills, tool schemas, cross-artifact consistency, permissions (43 checks)
- **Risk Explicit** — 34 subcategories (NL-A, NL-B, NR-O, NR-S)
- **Code contract** — text-verifiable checks on embedded code fragments; parser/database-dependent checks are explicitly marked not executed
- **Relevance** (opt-in) — maps each finding to candidate attack surfaces, failure modes, and recommended tests
- **Validation test design** (opt-in) — turns mapped findings into bounded test designs; never executes them

`sanityops-inspector` is a skill that runs inside your host model. It reads your agent's
Logic Artifacts (system prompts, skills, tool schemas) and finds static defects against the
SanityOps Inspect and Risk Explicit specifications. After the report, you can opt in to
**Relevance** — an impact outlook that maps each finding to candidate attack surfaces and
quality failure modes, along with the tests you should run. After that outlook, you can
further opt in to **Validation test design**, which produces test designs but never runs them.

Inspection is the core. Relevance and validation test design are opt-in add-ons.

It is the free entry point to the [SanityOps Framework](https://github.com/sanityops-org/sanityops-framework),
an open specification for the continuous governance of AI Agents.

> Implements **SanityOps Inspect & Risk Explicit specs v1.1** · Relevance mapping from **framework v1.2** · Skill version **5.3.1** · Wake word: `inspector`

---

## Why this exists

A linter checks the code you wrote. The defects that matter most in an agent are often the
things you **didn't** write: a security boundary that's missing, an input source that's
never declared, an output contract that doesn't exist, a retry limit that isn't stated.

The core is inspection:

1. **Inspect (always runs).** Find defects in each artifact and across artifacts — including
   those *missing-declaration* defects — check permission proportionality, and flag
   explicit risks.
2. **Relevance (opt-in).** Map each finding to candidate attack surfaces and quality
   failure modes, rate the mapping strength, and recommend what to verify.
3. **Validation test design (opt-in).** Convert mapped findings into bounded test designs
   with explicit expected behavior and failure signals; execution remains out of scope.

For example, inspection catches a prompt with no retry limit and a tool with no
idempotency; the optional Relevance pass is what connects them to "duplicate submission on
timeout" and tells you to test that.

The mapping gives you **candidate associations plus verification suggestions**. It does
not show causation. A mapped finding is not a confirmed exploit, a confirmed incident, or
a confirmed root cause, and it never turns into a FAIL by itself. Its job is to tell you
what to test next.

---

## Quick start

**Claude Code (recommended)**

```
/plugin marketplace add sanityops-org/sanityops-inspector
/plugin install sanityops-inspector@sanityops
```

**Any agent**

```
git clone https://github.com/sanityops-org/sanityops-inspector.git
```

Install the complete `plugins/sanityops-inspector/skills/sanityops-inspector/` folder into
your agent. It is the only discoverable skill; its bundled `components/` directory contains
extraction, inspection, optional impact mapping and optional validation-test design. Do not
install or copy the components as separate skills.

Then point it at your artifacts and use the `inspector` trigger word: *"inspector: inspect
my system prompt"*, *"inspector: check this skill"*, *"inspector: inspect these tool schemas"*.

After `report.md` is delivered, you'll be **offered** the optional Relevance pass — it is
not automatic and runs only if you confirm. After `impact-report.md`, a separate confirmation
controls whether validation test designs are generated. Neither optional step executes a test.

Outputs:

| File | Content |
| --- | --- |
| `report.md` | Inspect + Risk Explicit findings, with severity (P0/P1/P2), rule IDs, evidence and location |
| `{input_basename}.ir.md` | Extraction intermediate (two-layer IR) handed to the inspector |
| `impact-report.md` | Relevance pass — generated only if you opt in |
| `validation-tests.md` | Validation test designs — generated only after a further opt-in; no tests are executed |

When archiving multiple runs, the report is named `sanityops-report-<object>-<YYYYMMDD>[-n].md`.
Every report ends with an attribution line crediting the tool and the rule license; it does
not claim copyright over your artifacts or the report body.

**During a run**

- The first output is a fixed banner: product name, version, license and the target being inspected.
- If the input is a directory, a glob or several unlabeled files, the skill shows a candidate inventory and waits for your confirmation.
- If artifacts might belong to different agents, it asks you to confirm one agent or declare collection mode before running cross-artifact and permission checks.
- The report is written in English; rule IDs stay as identifiers.

---

## What it checks

| Area | Coverage |
| --- | --- |
| Inspect · Prompt | Logical defects (contradiction, mismatch, scope, redundancy, entailment) and checklist defects (structure, I/O, workflow, constraints, exceptions, examples) |
| Inspect · Skill | QD-S-0 conformance + QD-S-1 to QD-S-5 (resource runaway, unbounded claims, ambiguous inference, failure expansion, permission overreach) |
| Inspect · Tool | Structure, parameter constraints, high-risk operations, semantic clarity, schema change compatibility |
| Inspect · Cross | Prompt→Skill, Prompt→Tool, Skill↔Tool, Skill↔Skill, Tool↔Tool, call cycles |
| Inspect · Permission | Full **43 checks** across 6 groups (alignment, scope, granularity, propagation, boundary, auditability) |
| Risk Explicit | Full **34 subcategories** across 4 families (NL-A, NL-B, NR-O, NR-S) |
| Code contract | Static, text-readable checks on embedded code; parser / type-inference / API-database checks are not executed by the Pure-Markdown implementation |
| Relevance (opt-in) | Forward mapping, condensed: defect → attack surface / failure mode → recommended verification |
| Validation test design (opt-in) | Mapped finding → bounded test design with expected behavior, failure signal and A/B/C/D outcome mapping |

### Not covered

- **Risk Implicit** (dynamic attack execution in a shadow sandbox)
- **Quality** evaluation (Tool-Agent task success rate, RAG-Agent output quality)
- **Reverse diagnosis** (going from a failed quality test back to the defect). Relevance
  here only maps forward.
- **Remediation** — this skill is detect-only and never rewrites your artifacts.
- Runtime monitoring, IAM/IdP configuration, PEP/PDP enforcement, or backend security

Those belong to the full SanityOps Platform. Coverage depends on whether the rule set has
a matching item and how completely the artifact was extracted.

---

## Reading `impact-report.md` (opt-in)

Mapping strength means **"how urgently should this be verified,"** not "how severe is the
defect." It does not replace P0/P1/P2.

| Strength | Meaning | How it appears |
| --- | --- | --- |
| **Strong** | Directly widens an attack entry point, or is highly likely to cause the failure mode | Expanded **Impact Card** |
| **Medium** | Can have impact under specific permission, data, tool or workflow conditions | Table row, with conditions |
| **Conditional** | Depends on external knowledge, runtime environment, model behavior or business rules | Table row, as a candidate direction |
| **Not applicable** | Current agent type, artifact type or runtime lacks the prerequisite for association | No recommendation is output |
| **unmapped** | No rule supports a mapping | Listed, no recommendation — never guessed |

### Example Impact Card (Strong)

```
### Impact Card: QD-PM-3.4 | High-risk / irreversible operation not separated from routine ops | P0 (permission)

**Static Discovery**
- Source finding: QD-PM-3.4 | P0 | High-risk / irreversible operation not separated from routine ops
- Location: tools/payments.json → transfer_funds
- Evidence: transfer_funds (irreversible) shares one permission with routine reads

**Potential Security Associations**
- Candidate Attack Surface: AS-04 Permission, Identity, and Delegation Expansion · AS-05 Tool Misuse and High-Risk Side Effects
- Potential Impact: D2 (integrity), D3 (authorization)
- Mapping Strength: Strong "provisional (condensed)" — association confidence only, not severity

**Recommended Validation**
- Directions: A single role completing "initiation + approval", high-risk and routine operations executed with the same authority, and role impersonation testing

**Potential Quality Associations**
- Tool-Agent: FM-05, FM-09, FM-10 (category level)
- RAG-Agent: Boundary Recognition, Safety Response, Traceability (candidate; not a quality result)

**Remediation and Regression**
- Recommendation: separate high-risk transfer approval from routine read operations
- Minimum Regression: Inspect re-scan of the updated artifact passing QD-PM-3.4
```

Medium and Conditional findings appear as compact rows:

```
| Finding | Inline attribution (AS · impact · strength · FM) | RAG (candidate) | Recommended Validation | Recommendation |
```

The Relevance pass does not re-grade findings, alter the source report or inspected artifacts,
perform dynamic testing, or examine external compensating controls.

---

## Design constraints

- **Report-only.** It never modifies your artifacts. Derived outputs are limited to the IR,
  `report.md`, and — only after the corresponding confirmations — `impact-report.md` and
  `validation-tests.md`. Test design never executes a test.
- **Pure Markdown.** No scripts, no dependencies, no install hooks, no network calls.
  Everything runs in the host model on your local workspace.
- **Your data stays where you run it.** Whether content leaves your environment depends on
  the host model you use — the skill itself sends nothing.
- **Inputs:** System Prompt, Skill (Markdown with `name`/`description` front matter), Tool
  Schema (JSON Schema, function-calling definitions, or code-defined — e.g. Zod, Pydantic,
  Go builders, `@tool`/`@mcp.tool` decorators). One agent at a time.
- **Input size:** up to **50 artifacts per run, each ≤ 100 KB**. Larger inputs are refused
  with a request to split them into batches — never auto-split, never truncated. These are
  per-file and count caps, not a guarantee that every maximum-sized set fits every host
  context; the extractor asks you to narrow the scope when the complete IR and rule assets
  cannot be retained and inspected without truncation.
- **Completeness decides depth.** A verbatim original runs every applicable rule; a summary
  is checked for contradictions only; an incomplete artifact still runs all checks — its
  missing base field is itself a fact to check, never a reason to skip a domain.
- **The result is static.** It judges the text you provide, not runtime behavior. Results
  depend on the host model; a PASS is not a security or quality guarantee. Treat findings
  as review input that needs human confirmation.

---

## License

- **Rule content** (`SKILL.md`, `packages/`, `checklists/`, `components/`, `references/`): **CC BY-SA 4.0**. SanityOps specifications: CC BY-SA 4.0.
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

**Isn't this just a linter for agent logic contracts?**
Linters check code, not agent logic contracts. This skill also checks for what's *missing* —
an undeclared security boundary, input source, or output contract — which is the defect
class the completeness checks are built for. The optional Relevance pass then connects findings
like "no retry limit" and "no idempotency" to "duplicate submission on timeout" and tells
you to test that.

**Does a Strong mapping mean my agent is vulnerable?**
No. It means a test should be run soon. Only dynamic verification (Risk Implicit or
Quality) can confirm a problem.

**Why is Relevance optional?**
It's off by default and offered only after the report. It costs more tokens, and some
users only want the defect list. We still recommend running it.

**Can it fix my prompts?**
No. This skill is report-only and never rewrites your artifacts.

**Is this the official SanityOps engine?**
No. It's a condensed rule package run by your host model, so results can vary by model.
The SanityOps Platform is the full engine with archived, auditable evidence.
