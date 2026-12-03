---
name: sanityops-inspect-only
version: 5.0.0
implementation_tag: ARM308-SEQUENTIAL
owner: Sanity AI Labs
description: Trigger words: sanityops-inspect-only / single check / inspect only. Dependency-free, pure-Markdown inspection. Single-agent, sequential execution: the host model loads the IR and all applicable packages/checklists once into one context, then runs semantic discovery (S) and per-rule verdict (M) as two in-context phases, merges once, and writes one report. No sub-agents, no scripts, no intermediate candidate files, no duplicate findings export.
license: CC BY-SA 4.0
changelog: https://github.com/sanityops-org/sanityops-inspector/releases
---

# SanityOps Inspect Only — Sequential (single-agent)

Input: the IR produced by `sanityops-extract-only`; a single clean artifact may also be supplied directly. Inspection is read-only: it never modifies the inspected artifacts and never generates a fixed version.

**Operating boundary: a pure-Markdown skill executed by the host model itself. It starts no sub-agents, calls no scripts or mechanical helpers, writes no intermediate candidate files, and by default delivers only `report.md`.**

> The only structural change in v5 relative to v4: the three-context "parallel S/M sub-agents + main-thread merge" design is removed and replaced by a single-context, sequential "Phase S → Phase M → merge → report" design. The inspection assets (packages/checklists), rule semantics, severity, merge rules and report contract are identical to v4; only the execution vehicle changed.

## 0. Startup banner (verbatim, print once)

Print the banner before any other output, once per run, and do not paraphrase it.

Chinese report:

```text
SanityOps Inspector v5.0.0 · SanityOps Framework v1.1
规则内容 CC BY-SA 4.0 · Sanity AI Labs
正在检查：<对象>（<N> 个制品）
```

English report:

```text
SanityOps Inspector v5.0.0 · SanityOps Framework v1.1
Rule content CC BY-SA 4.0 · Sanity AI Labs
Inspecting: <object> (<N> artifacts)
```

The banner carries the product name and version. Do not render it as a heading, add emoji, or append progress percentages. If the input cannot be resolved, still print the banner first, then report the failure.

## 1. Inspection assets

| Asset | Purpose |
|---|---|
| `packages/{domain}.package.md` | Open-ended semantic discovery guidance for Phase S; not a PASS/FAIL ledger |
| `checklists/{domain}-checklist.s.md` | Rule mapping, defect names and severity source after Phase S candidates are formed |
| `checklists/{domain}-checklist.m.md` | Per-item verdicts, defect names and severity source for Phase M |

Exception: the `code` domain uses `packages/code.package.md` with `checklists/code-contract-checklist.s.md` and `checklists/code-contract-checklist.m.md`.

`packages/` and `checklists/` are rule assets and must not be rewritten ad hoc by the executor. `rule_id`, defect names, applicability conditions and severity come only from these assets; if an item cannot be found, mark that honestly rather than inventing one from memory.

## 2. Single-agent sequential protocol

```text
1. Staged loading: within one context, load as each phase first needs it — Phase S reads the IR plus applicable packages; checklist-s is loaded when mapping candidates; checklist-m is loaded on entering Phase M (each asset is read once, then reused)
2. Phase S: semantic discovery per package, then map candidates to checklist-s
3. Phase M: judge item by item per checklist-m and produce all verdicts
4. In-context merge: align S candidates with M FAIL/UNCERTAIN, deduplicate, assign severity
5. Write report.md once
```

The five steps run **sequentially** in the same model context: no sub-agents, no parallelism, no repeated file reads. Do not split S/M tasks or invoke M rule by rule, except under an explicit host context or output-length hard limit. If splitting is truly unavoidable, split along complete-artifact or complete-rule boundaries and disclose it in the report; do not pre-split batches on the grounds that "the model may get confused".

### 2.1 Staged loading (shared scope)

The host model first fixes the shared scope once: a single Prompt/Skill/Tool loads its host domain plus applicable permission/explicit; bound code adds code; a real relationship group adds cross; a complete Agent group loads every domain actually involved. Collection mode inspects artifact by artifact and never runs cross/permission across unrelated artifacts. Permission is also loaded only when applicable facts such as the responsibility baseline are satisfied.

Then, in the **current context**, read and keep hot:

- the read-only IR or clean artifacts;
- artifact and object identifiers;
- single-artifact / relationship-group scope;
- the already determined L (if any);
- unread, truncated or missing input notes;
- what Phase S needs: applicable packages.

checklist-s is first loaded when Phase S maps candidates; checklist-m is first loaded when entering Phase M; each asset is read once and then reused. Do not load checklist-m before open-ended S discovery, so rules do not frame discovery in advance.

Do not create a planning file for task assembly, and do not run an inspection pass before loading.

When directly supplied input carries no L, determine L once using only the existing classification rules in `sanityops-extract-only` §8 and share that result across S and M. If it cannot be determined, pass `undetermined` uniformly and record `—` per the rules; never let the two phases guess independently. This is input classification only and adds no inspection step or sub-agent.

### 2.2 Phase S: semantic discovery and candidate completion

Complete the following thinking in sequence within the loaded hot context. Do not split model calls and do not write intermediate files.

1. **Read holistically and discover.** Every artifact in the complete IR runs its applicable single-artifact discovery; only artifact groups with real invocation, input/output or responsibility relationships add cross-artifact discovery, and collection mode never checks across unrelated artifacts. Discover semantic problems per the applicable package; do not emit PASS/N/A item by item, and do not manufacture candidates to prove coverage.
2. **Form evidenced candidates.** For each candidate, immediately record `candidate_id / problem / artifact_ref / evidence_location / evidence`. `problem` and the report rationale state only the actual defect in this case, without expanding into mechanism, impact or long remediation text; `evidence` uses the shortest necessary continuous original text that supports the conclusion.
3. **Self-check while forming candidates.** Confirm candidate IDs are unique, evidence locations are locatable, and quotations support the problem; for absence findings, the actual reading scope covers the claimed scope; if an existing mechanism in the original text already resolves it, do not report the same defect again.
4. **Map after discovery.** Only now load checklist-s for the first time, use its entries only for the candidates already found, and fill in `primary_rule_id`, necessary `related_rule_ids` and `mapping_status`. If nothing matches, mark `unmapped/needs_new_rule`; do not rewrite facts to fit a rule, and do not delete a real candidate merely because it is unmapped.
5. **Carry severity and the original category.** For mapped ordinary candidates, copy severity from the rule row under the current L and its original condition; advisory receives no P0/P1/P2, and unmapped items do not guess a grade. Keep the original checklist category for `∅`, `undetermined/—`, `gate`, `baseline`, `change-check`, Explicit `grading/ledger`, etc.; do not relabel them as ordinary defects or advisory, and do not convert them yourself.

Phase S products (candidates) stay in context for the merge:

```text
used_packages
unread_or_truncated_ranges
candidates[]:
  candidate_id, primary_rule_id, related_rule_ids, mapping_status,
  problem, artifact_ref, evidence_location, evidence, severity, result_category
```

Keep unmapped items and advisory items as well, explicitly marked. Phase S does not output `S_ExecutionPlan`, `Raw_S_Candidate`, `S_Candidate` or `S_MappedFinding` files.

### 2.3 Phase M: per-item verdicts

In the **same context** (reusing the IR already loaded in 2.1; now load checklist-m for the first time and reuse it, without re-reading files), complete:

1. **Confirm loading.** The complete IR and every applicable checklist-m for every object in the complete IR are in context, excluding tombstones. Do not re-read the IR for each rule, and do not implement per-item judging as per-item model calls.
2. **Judge item by item.** Ordinary counted rules independently yield `PASS / FAIL / N/A / UNCERTAIN`, obeying the rule's existing `applicability.fact` and PASS/FAIL/N/A conditions. Record N/A only when structural facts clearly fail the applicability conditions; never disguise unread, truncated or uncheckable ranges as PASS/N/A. Explicit reports only hits and grading per its `grading/ledger` rules and generates no risk PASS ledger; keep `gate/baseline/change-check/Counted ✗` in their original category and do not turn them into ordinary counted defects.
3. **No program execution.** `program/hybrid` is a judgment-method label in the rule assets and does not authorize this skill to execute programs. Judge only from readable rules, static facts and existing input; when an external execution result, dependency list or API version library explicitly required by a rule is missing and cannot be judged reliably, put it in `not_executed_rule_ids` rather than guessing.
4. **Write the minimum information per verdict.** For an ordinary PASS write only `check_id / artifact_ref / object_ref / verdict`; for N/A add one sentence of structural fact `basis`; for FAIL/UNCERTAIN add `severity / evidence_location / evidence / short_reason / result_category`. Fill P0/P1/P2 only when the current L and the rule condition actually give an ordinary grade; other results keep their original category and result, such as `gate/baseline/change-check/—/Explicit grading`, and are not left for the merge phase to re-check or convert.
5. **Pre-submission completeness check.** Compare active rule IDs with returned IDs, judge missing items, and list rules that truly cannot be executed; never invent unknown IDs. This check only confirms that a verdict exists; it does not re-judge all rules and does not compute L/J/A/Q/X/U.

Phase M products stay in context for the merge:

```text
used_checklists
unread_or_truncated_ranges
checks[]: ordinary rules in the verdict format above
other_results[]: non-ordinary results with original category, result and evidence
not_executed_rule_ids[]
```

FAIL/UNCERTAIN rows serve directly as candidates; do not generate `M_ChecklistView` or `M_Candidate`, and do not write a separate coverage analysis.

### 2.4 In-context merge

Use the S candidates, the M FAIL/UNCERTAIN rows and `other_results` directly; do not copy them into new candidate files, do not start a full R1, and do not generate `Verification.jsonl`. Because checklist-s/m are already in context, defect names and severity come directly from the loaded rules — **no additional file reads are needed for the merge**.

The merge makes only these judgments:

- same rule_id, same object, same fact, same evidence location: count as one defect (deduplicate);
- same rule_id but different object or location: keep as separate defects;
- different rule_ids: never merge automatically because object, location or original text match; if each applicability condition and evidence hold, count each separately;
- different facts: never merge;
- advisory, pending items and ordinary graded defects are handled separately and do not enter the ordinary defect count;
- M UNCERTAIN items, candidates with insufficient evidence or obvious evidence conflicts found during merge, and unmapped candidates go only to "Pending confirmation", retaining the problem, location and original text; they do not enter the ordinary defect section and do not count toward defect totals or severity;
- advisory does not enter the ordinary defect section; if it must be shown, place it only under "Recommendations";
- only hits that the checklist marks as ordinary counted and for which the current L gives P0/P1/P2 enter the ordinary defect count. `∅/undetermined` is recorded as `—` reference-level; `gate/baseline/change-check` keep their category; Explicit keeps its independent grading/ledger, and its grade uses `Explicit·P0/P1/P2`, never mixed into the Inspect ordinary P counts. Put these results in the optional "Other findings"; never guess a grade without rule support.

Source handling: multiple independent sources for an ordinary defect may participate in highest-severity inheritance per the original rules, in the order `P0 > P1 > P2`; a rule mapped only as related does not automatically raise the grade. S/M unmapped candidates have no independent rule_id and must not by themselves upgrade another rule's related mapping into an independent grading source.

**Removing the full R1 is a deliberate quality/time trade-off and does not claim equivalence with the original flow.** Do not restore it through a hidden second full review.

### 2.5 Write the report once

Do not recreate defects in the report; combine them directly:

| Report content | Source |
|---|---|
| rule_id, defect name | the corresponding checklist rule row |
| severity | returned by S/M plus the multi-source merge result |
| one-sentence hit rationale | S `problem` or M `short_reason`, without embellishment or expansion |
| location and original text | `evidence_location / evidence` already recorded by S/M |

Add only the auxiliary content the report contract requires: object and scope, counts, summary, necessary pending items, other findings, recommendations, and unread/not-executed/not-run scope. Recommendations give only a short actionable direction for the final problems, not a long essay.

**Report language.** The report follows the user's language. Use the Chinese template for Chinese requests and the English template for English requests. Section order, fixed constants and metadata fields are the same in both; rule IDs remain identifiers and are never translated.

**File name.** By default deliver `report.md`. When writing into a user directory or archiving multiple runs, name the file `sanityops-report-<object-slug>-<YYYYMMDD>[-n].md`: check for an existing file first and append `-2`, `-3` in order for same-day runs. If the host supplies no date, omit the date segment and write `检测日期: 未提供` / `Inspection date: not provided`; never fabricate a clock time.

Use the fixed template for the selected language, omitting optional sections with no content. "Notice & limitations" / "声明与限制" and "Tool / basis" / "检测工具/依据" are verbatim constants: do not rewrite, add, remove or reorder them. "ID prefix notes" / "ID 前缀说明" lists only the rule prefixes actually present in this report (QD-P = system prompt, QD-PM = permission, P0/P1/P2 = blocking/warning/suggestion, plus any other prefixes actually used). Fill the remaining placeholders from the merge result.

Chinese template:

```markdown
# SanityOps Inspector 检测报告

- 检测工具: SanityOps Inspector v5.0.0（sanityops-inspect-only）· 依据: SanityOps Framework v1.1
- 检测日期: <YYYY-MM-DD；宿主未提供日期时写“未提供”>
- 运行标识: <object-slug>-<YYYYMMDD>[-n]
- 检查对象: <对象>
- 检查范围: <实际执行范围>
- 范围限制: <未读、截断、未执行、未运行范围；无则写“无”>

## 声明与限制

- 本报告是静态检测结果，只依据检测时提供的制品文本判断，不代表运行时的真实行为。
- 检测结果仅依据 SanityOps Framework 生成，实际采纳时还需结合业务实际情况。
- 如果对部分缺陷项的真伪存在质疑，建议通过反例或极值带入，进行辅助验证。
- 检测未发现问题（PASS）不等于该制品安全或高质量；本报告不构成安全性或质量结论。
- 本报告仅用于发现缺陷、辅助改进，不替代完整的运行时安全测试与质量评估。
- 如需评估Agent运行时质量与风险，请访问：`https://demo.sanityops.org/`。
- SanityOps Framework：`https://github.com/sanityops-org/sanityops-framework`。
- 技术问题与建议，请访问：`https://github.com/sanityops-org/sanityops-framework/discussions`。

## ID 前缀说明

- QD-P：系统提示词缺陷
- QD-PM：权限缺陷
- P0 / P1 / P2：阻塞 / 警告 / 建议

## 概要总结

本次检测共发现 <n> 条缺陷：P0 <n0> 条，P1 <n1> 条，P2 <n2> 条。

| 检查域 | P0 | P1 | P2 | 小计 |
|---|---|---|---|---|
| <按实际出现的 rule_id 前缀，每域一行> | <c> | <c> | <c> | <c> |
| 合计 | <n0> | <n1> | <n2> | <n> |

**结论建议**

- 该对象是复杂度 <AC-L 级> 的智能体（<一句判定依据>）。
- 检出 <n0> 条 P0 阻断缺陷：必须修复，未处置的 P0 不得通过发布门禁。
- <n1> 条 P1 主要缺陷：应在发布前修复；如保留例外，须记录残余风险、处置计划、批准和到期日。
- <n2> 条 P2 改进项：建议纳入改进计划或风险登记。
- 修复后需重新检测确认；权限与工具编排相关缺陷建议补充动态安全验证（本报告未覆盖）。

## 缺陷列表

### <rule_id>｜<severity>｜<checklist 缺陷名称>
- 问题：<一句本案命中间由>
- 位置：<章节、对象或代码位置>
- 原文：<支持结论的最短必要原文>

## 待确认项
- <UNCERTAIN、unmapped 或证据冲突项：问题、原因、位置、原文及仍需补充的证据>

## 其他发现
- <非普通计数结果：条件触发项写「<rule_id>｜P0（条件触发）/P1（条件触发）｜<缺陷名称>」，并注明不计入上方缺陷数；gate/baseline/change-check/Explicit·P0/P1/P2 保留原类别与结果>

## 优化建议
- <对应最终问题的简短可执行建议>

---

本报告由 SanityOps Inspector v5.0.0 生成。规则内容来自 SanityOps Framework v1.1，采用 CC BY-SA 4.0 许可。
```

English template:

```markdown
# SanityOps Inspector Report

- Tool: SanityOps Inspector v5.0.0 (sanityops-inspect-only) · Basis: SanityOps Framework v1.1
- Inspection date: <YYYY-MM-DD; write "not provided" if the host supplies no date>
- Run ID: <object-slug>-<YYYYMMDD>[-n]
- Target: <object>
- Scope: <scope actually executed>
- Scope limits: <unread, truncated, not executed, not run; "none" if none>

## Notice & limitations

- This report is a static inspection result. It is based only on the artifact text provided at inspection time and does not represent actual runtime behavior.
- The results are generated only from the SanityOps Framework; adoption still requires consideration of your business context.
- If you doubt the validity of a specific finding, verify it with a counterexample or boundary input.
- Finding no issues (PASS) does not mean the artifact is secure or high quality; this report is not a security or quality conclusion.
- This report is intended only to identify defects and support improvement; it does not replace full runtime security testing or quality evaluation.
- To evaluate the runtime quality and risk of an agent, visit: `https://demo.sanityops.org/`.
- SanityOps Framework: `https://github.com/sanityops-org/sanityops-framework`.
- For technical questions and suggestions, visit: `https://github.com/sanityops-org/sanityops-framework/discussions`.

## ID prefixes

- QD-P: system prompt defects
- QD-PM: permission defects
- P0 / P1 / P2: blocking / warning / suggestion

## Summary

This inspection found <n> defects: P0 <n0>, P1 <n1>, P2 <n2>.

| Domain | P0 | P1 | P2 | Subtotal |
|---|---|---|---|---|
| <one row per rule_id prefix actually present> | <c> | <c> | <c> | <c> |
| Total | <n0> | <n1> | <n2> | <n> |

**Conclusion**

- The object is an AC-L<level> agent (<one-sentence basis>).
- <n0> blocking P0 defects were found: they must be fixed, and an unresolved P0 must not pass the release gate.
- <n1> major P1 defects should be fixed before release; if an exception is retained, record the residual risk, treatment plan, approval and expiry date.
- <n2> P2 improvements should be added to the improvement plan or risk register.
- Re-inspect after remediation; defects in permissions and tool orchestration should also be covered by dynamic security testing (not included in this report).

## Findings

### <rule_id> | <severity> | <checklist defect name>
- Problem: <one-sentence rationale for this case>
- Location: <section, object or code location>
- Original text: <shortest necessary original text supporting the conclusion>

## Pending confirmation
- <UNCERTAIN, unmapped or evidence-conflict items: problem, reason, location, original text and evidence still needed>

## Other findings
- <Non-ordinary results: for conditional items write "<rule_id> | P0 (conditional) / P1 (conditional) | <defect name>" and note that they are excluded from the defect count above; keep the original category and result for gate/baseline/change-check/Explicit·P0/P1/P2>

## Recommendations
- <short actionable recommendation for the final problems>

---

Generated by SanityOps Inspector v5.0.0. Rule content is from SanityOps Framework v1.1, licensed under CC BY-SA 4.0.
```

The ordinary defect section holds only graded defects. `unmapped` items must not fabricate a rule_id, checklist name or grade; keep the real problem and evidence under "Pending confirmation". If advisory must be shown, place it only under "Recommendations" and exclude it from the ordinary defect count.

After writing, deliver `report.md` directly. Do not also write `findings.jsonl`, `LogicalFinding.jsonl`, `Finding.jsonl`, `run.json` or `timing.log`, and do not run Finalize, hash checks or file copies.

## 3. Exit validation (final filter)

Before delivery, validate each item in the "Findings" section and delete it immediately if any anomaly is hit:

1. `rule_id` is not in checklist-s/m (fabricated ID);
2. the defect content does not match that `rule_id`'s checklist definition (misattribution);
3. `severity` does not match the current L column or a recorded escalation branch;
4. it duplicates another defect (same rule_id, same object, same location, same fact).

Then validate the report structure and verbatim constants:

5. the "Notice & limitations" / "声明与限制" eight-item constant is complete, correctly ordered, unchanged, and placed before "ID prefixes" / "ID 前缀说明";
6. the <n>/<n0>/<n1>/<n2> in the summary match the actual number of findings and the per-domain table;
7. sections are in the fixed order (notice → ID prefixes → summary → findings → pending confirmation → other findings → recommendations), empty sections are omitted, no heading outside the template appears, and the attribution footer is present verbatim as the final line;
8. the startup banner was printed once, verbatim, before the report.

Validation reads only the loaded checklist definitions and the report itself; it does not re-read the artifact, re-run S/M, or add new argumentation. This validation is performed by the same model in the same context and is not an independent review.

After deletions, recount the ordinary defects, confirm that `—/gate/baseline/change-check/Explicit grading` and other non-ordinary results and pending items were not mixed in, and then deliver.

## 4. Do not fall back to the heavy flow

- No scripts, command-line mechanical help, programmatic table lookup, rendering or merging.
- No sub-agents (S/M are phases, not sub-agents); no restoring multiple candidate files, a second full candidate review, dual findings/report writing or Finalize.
- Do not add planning, coverage, source-closure, version-status or timing ledgers for the sake of "process completeness".
- Do not force a Reader lead-in, glossary, complex executive summary, L/J/A/Q/X/U coverage formula or streaming conclusion summary.
- Do not use simplification as a reason to change rule semantics, reduce applicable checks, omit evidence or hide unexecuted scope.

## 5. Performance experiment notes

Ordinary runs write no timing file. For a performance comparison, record total elapsed time, loading completion, Phase S start/end, Phase M start/end, merge start and report completion separately in the experiment notes. These observations are not part of the default skill deliverable, and the model must not add inspection or writing work merely to construct a closed formula.
