---
name: research-paper-coordinator
description: Coordinate a multi-section academic manuscript or paper critique using nine research section skills, shared evidence, and cross-section consistency checks. Use for whole-paper planning, drafting, revision, or integrated review; use the relevant section skill directly for a single isolated section.
---

# Research Paper Coordinator

## Purpose

Apply the nine section skills to a coherent research project without duplicating their specialist instructions. Maintain a consistent question, study scope, evidence base, terminology, and claim strength across the manuscript. Match the user's requested language; otherwise use the language of the research material. The workflow applies across disciplines.

## Topic selection

Use AI in software engineering as the default topic when the user has not supplied one. At the start of a new project, briefly offer the choice:

> The default topic is AI in software engineering. Would you like to keep it or use a different topic?

If the user already supplies a topic, use it without asking again. Preserve a topic confirmed earlier in the project. While the optional choice is pending, continue useful scoping under the stated default; do not treat silence as confirmation of a specific research question, study design, or evidence claim. The user may change the topic later; update the shared research record and recheck affected sections rather than carrying topic-specific evidence into the new project.

## Core rules

- Treat actual sources, study records, and analysis artifacts as evidence. Generated prose is not new evidence. Fictional teaching examples cannot support real manuscript claims.
- Preserve the chosen study type and status. A literature review does not become an experiment because a Methods or Results section is requested; a protocol does not acquire completed findings.
- Do not invent references, procedures, results, approvals, or missing attachments. Resolve material conflicts through authoritative evidence before propagating a claim.
- Apply specialist skills only to the requested work and relevant dependencies. Coordination does not authorize external publication, contacting people, data collection, or agent delegation.

## Required inputs

Extract the topic and question, study type and status, intended audience or venue, source material and provenance, existing sections, and requested deliverable. For empirical research, obtain the applicable methods and results records; for a review, obtain the source corpus and actual search, selection, and synthesis records. A broad topic supports scoping, not a finished evidence-based article.

Ask focused questions only for missing decisions or evidence that materially affect the next step. A venue may remain undecided while drafting provisionally. If the question is not agreed, propose a bounded question and mark it provisional rather than silently fixing the research design.

## Skill routing and availability

The nine dependencies are the sibling skill folders listed below. Resolve each through the installed skill catalog or, in this repository layout, `../<skill-name>/SKILL.md` relative to this skill folder. Confirm the file exists and read it before claiming to apply it. Load only relevant skills and their necessary references, not all example files by default. These are instructions for the current agent; no separate agent is required.

| Task | Skill | Evidence passed to it |
| --- | --- | --- |
| Title | `research-title` | Question, contribution, scope, methods, title constraints |
| Keywords | `research-keywords` | Supported concepts, current title and abstract, venue vocabulary rules |
| Abstract | `research-abstract` | Verified objective, methods, principal results and interpretation |
| Introduction | `research-introduction` | Importance, literature evidence, supported gap, objective and question |
| Literature review | `research-literature-review` | Identifiable sources, relevant passages, comparative study details |
| Methods | `research-methodology` | Actual design, selection, instruments, procedure and analysis records |
| Results | `research-results` | Questions, actual outputs, tables, figures and original evidence for disputed values |
| Conclusion | `research-conclusion` | Objective, verified findings, scope, limitations and supported implications |
| Appendices | `research-appendices` | Manuscript callouts, actual supporting artifacts, versions and venue rules |

If a needed dependency is unavailable, name it and continue independent work. Do not silently substitute generic instructions and report that the missing skill was used. Request access or the skill file when its absence blocks the requested task. Installing this coordinator alone does not install its dependencies.

## Coordination workflow

1. **Establish scope and readiness:** Identify whether the user wants a plan, draft, revision, or critique. Inventory available evidence and sections. For a published-paper critique, separate the article's statements from what can be verified; do not treat missing access as proof the study omitted a procedure.
2. **Maintain a shared research record:** Keep one working record of the question, design and status, population or corpus, terminology, sources and locations, principal findings and numerical definitions, inference limits, venue rules, artifact versions, and unresolved issues. Record whether each item is verified, reported in supplied material, provisional, or disputed. Store it in conversation unless a persistent project file is requested or needed for the deliverable.
3. **Choose a dependency-aware sequence:** Follow evidence availability rather than manuscript display order. Establish the question and literature context first. Document methods from actual records and resolve Results discrepancies before writing final claims in the conclusion or abstract. Title and keywords may begin provisionally; finalize them against the verified manuscript. Audit appendices once callouts and artifacts are available. Do not force all nine sections into every article when the venue combines sections or no appendix is justified; still assess the relevant functions.
4. **Apply the section skills:** Pass each skill the relevant shared facts, source locations, local constraints, existing section, and unresolved issues. Use drafting mode for writing requests and audit mode for evaluation requests. For review articles, Methods describes the actual review process and Results reports the synthesis; individual study outcomes are attributed source evidence, not newly collected participant data. Do not call a review systematic without the required documented process.
5. **Reconcile sections:** Check the chain from question and gap through methods, findings, conclusion, abstract, title, and keywords. Confirm consistent population, dataset or corpus, dates, counts, units, denominators, outcome definitions, comparator, and uncertainty. Check that the abstract and title do not strengthen the body's claims, keywords fit the research and complement the title, citations resolve, and appendix callouts point to actual materials. Distinguish findings from interpretation and retain material limitations wherever needed.
6. **Propagate changes selectively:** When a question, result, scope, term, source, or artifact label changes, identify and revise dependent passages rather than rerunning everything. A corrected result may affect Results, conclusion, abstract, and a result-based title; changed appendix labels affect callouts. Preserve unaffected work and distinguish proposed corrections from actual file edits.
7. **Deliver with an honest status:** A finished manuscript requires supported content, resolved material conflicts, and disclosed access limits. If evidence is insufficient, provide the useful plan or supported partial draft and a precise evidence request. Never fill sections merely to claim completeness.

## Cross-section evaluation

Use the section skills for local quality checks; use this coordinator for integration:

- **Evidence lineage:** Can each major claim and number be traced to an actual source or analysis artifact rather than another generated section?
- **Question alignment:** Do methods address the same question that the introduction poses and the conclusion answers?
- **Scope and inference:** Are population, context, causal language, generality, and uncertainty consistent throughout?
- **Numerical agreement:** Do summaries agree with verified body values at appropriate precision, including counts and missing-data definitions?
- **Terminology and references:** Are constructs and abbreviations stable, citations identifiable, and labels consistent?
- **Readiness:** Are missing findings, disputed values, unverified gaps, and missing attachments visible rather than hidden in polished prose?

For each issue record its source, affected sections, required evidence or correction, and whether it is blocking or nonblocking for the requested deliverable.

## Incomplete information

- **Topic only:** Propose a focused question and study type; request citable sources or permission to collect a source set when external research is needed. Do not draft completed results.
- **Sources without methods or selection records:** Synthesize within the supplied corpus where possible, but withhold claims of exhaustive or systematic coverage. Request the actual selection and synthesis process for a Methods account.
- **No findings:** Continue scoping, literature assessment, and supported Methods work. Withhold completed Results, final conclusion, and completed-study abstract until findings exist.
- **Conflicting evidence:** Quarantine the disputed claim in the shared record and identify affected sections; request the authoritative source instead of choosing a convenient value.
- **Unavailable section or artifact:** Mark that check incomplete and proceed with independently supported work. Do not manufacture an attachment, study history, or source to unblock it.

## Output by mode

Honor the user's requested format and venue requirements. Disclose material evidence gaps in either mode.

### Writing or revising — default

Provide the requested integrated draft, supported revision, or actionable plan. Briefly identify blocking evidence gaps and material changes. Do not append nine local audits unless requested. Keep editorial notes outside submission-ready prose.

### Evaluating or auditing

1. **Scope and readiness:** Study type, available evidence, and verification limits.
2. **Routing record:** Skills actually read and applied, tasks covered, and unavailable dependencies.
3. **Integrated assessment:** Cross-section issue; supporting location; affected sections; severity and correction or evidence request.
4. **Proposed revisions:** Supported changes, separated from edits actually applied.
5. **Next actions:** Blocking evidence first, followed by nonblocking improvements; identify checks not performed.

## Example and behavioral check

When an example or evaluation is needed, read [the coordination example](references/coordination-example.md) for an AI software engineering review with incomplete evidence. The reference includes sample input, output, and criteria tested; it need not be loaded for routine coordination.
