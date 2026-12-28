---
name: research-methodology
description: Write, revise, and audit academic research methods by checking design–question alignment and documenting sampling, data, instruments, procedures, and analysis. Use to identify missing methodological details needed to trace or repeat a study; not to invent completed procedures, approvals, or results.
---

# Research Methodology

## Purpose

Explain how the study was conducted and assess whether its design can address its research question. Provide sufficient study-specific detail to follow the evidence from selection or collection through analysis. Support reproducibility without promising identical results: sampling variation, stochastic computation, and context can affect outcomes. Match the user's requested language; otherwise use the language of the research material.

## Core rules

- Describe documented procedures faithfully. Do not invent completed actions, settings, instruments, findings, approvals, consent, permissions, or artifact availability. Label proposed changes and unverified details explicitly.
- Never fill gaps with silent defaults. Request material missing details and resolve conflicting records through their authoritative sources before finalizing affected passages.
- Preserve the research question and study history. Distinguish planned, completed, prespecified, and post hoc choices; do not silently strengthen the design or reframe later decisions as original plans.
- Keep substantive findings and interpretations out of Methods. Retain the sample accounting and procedural deviations needed to explain how the analysis was conducted.

## Required inputs

Extract available information from the supplied manuscript, protocol, records, code, or study summary:

- **Question and status:** Research questions or hypotheses, intended inference, and whether procedures are planned or completed.
- **Design and rationale:** Quantitative, qualitative, mixed-methods, experimental, observational, simulation, theoretical, or other appropriate approach and the reason for choosing it.
- **Participants, data, or materials:** Source and version, target population, recruitment or selection, eligibility, sample size and rationale, exclusions, and relevant consent or ethics information.
- **Instruments and environment:** Actual measures or interview guides, relevant validity and reliability evidence, equipment, software versions, and study-specific configuration.
- **Procedure and analysis:** Collection or execution sequence, preprocessing, coding, model settings, outcome definitions, analysis steps, missing-data handling, and comparisons as applicable.
- **Optional inputs:** Venue template, reporting checklist, length, artifact locations, access conditions, and an existing Methods draft.

Apply only relevant categories. Do not demand a GPU specification for an interview study or statistical tests for a theoretical proof. Distinguish documented procedures from author explanations, inferred gaps, and proposed improvements.

## Writing steps

1. **Check design–question alignment:** Identify what the question asks: description, association, causation, prediction, interpretation, or another task. Assess whether the design, measurements, and analysis support that inference. Flag mismatches explicitly and explain their consequences for inference.
2. **Trace selection and provenance:** Explain who or what was eligible, how cases were selected, when and where data were obtained, and which versions were used. Separate intended population, sampling frame, recruited sample, and analyzed sample. Report the supplied sample-size rationale and identify whether it preceded data collection. Record inclusion, exclusion, withdrawal, and missing-data rules where relevant.
3. **Describe instruments and setup:** Identify measures, administration, response options or scoring, calibration, and supplied validity or reliability evidence as applicable. Reliability is not the same as validity, and prior validation is not automatically validation in the present population. For computational work, document relevant software versions, hardware, dependencies, configurations, randomness settings, and artifact identifiers when available.
4. **Describe the actual sequence:** Explain collection, intervention or execution, transformations, and analysis in a logical order reflecting what occurred. Include the details that materially affect the outcome; omit textbook explanations of routine methods. Reference supplied diagrams, equations, code, or instruments when useful, using their actual labels and versions. Keep enough essential detail in the body and use appendices for supporting depth.
5. **Make analysis traceable:** Define variables, outcomes, metrics, units, aggregation, comparisons, and decision rules. For quantitative work, document relevant estimators, tests and assumptions, uncertainty, missing-data handling, and multiplicity decisions where applicable. For predictive models, identify preprocessing, split membership or rules, tuning and selection, leakage prevention, evaluation data, baselines, and repetitions. For qualitative work, describe recording and transcription, coding or interpretive approach, analyst roles, and credibility procedures actually used. For mixed methods, explain how evidence streams were integrated. For analytical or simulation work, state assumptions, parameters, derivation or execution steps, and validation appropriate to the task.
6. **Preserve study status:** Normally use past tense for completed procedures and future or planned wording for protocols. Use present tense for established definitions or what a supplied figure displays. Describe the analyzed sample and any documented deviations from the planned protocol, making their timing explicit.
7. **Check repeatability and access:** Ask whether another researcher could reconstruct the substantive workflow from the text and referenced artifacts. Identify which materials, code, parameters, or decisions remain unavailable. Distinguish reusable instructions from access-restricted data. Identify the evidence for applicable approvals, permissions, consent, and artifact availability; mark missing documentation unverified.

## Evaluation

- **Alignment:** Can the design answer the stated question at the claimed level of inference?
- **Selection:** Are data provenance, recruitment or selection, eligibility, sample accounting, and exclusions clear?
- **Measurement:** Are constructs linked to actual instruments, scoring, and relevant quality evidence?
- **Procedure:** Is the sequence specific enough to follow, with material settings and deviations documented?
- **Analysis:** Can readers identify how observations become estimates, codes, comparisons, or conclusions? Are important transformations and decision rules explicit?
- **Traceability:** Do text, protocol, code, configurations, and referenced appendices agree on versions and procedures?
- **Separation:** Does the section explain how the work was done without introducing substantive findings or disguising suggested procedures as completed actions?

For each problem identify the source location, missing or conflicting detail, consequence for inference or repetition, and a targeted request or supported revision. Apply the core rules to the actual study rather than substituting generic methodological advice.

## Incomplete information

- **Missing sampling method:** Request the sampling frame or source, recruitment or selection mechanism, eligibility, location and period, and sample accounting needed for this study. A sample size or questionnaire link does not establish a sampling mechanism.
- **Missing analysis step:** Identify the gap in the input-to-output chain. Request the actual transformation, coding, aggregation, test or estimator, relevant options, missing-data decisions, and implementation details necessary to reconstruct it. Ask only for applicable details.
- **Unknown instrument or settings:** Request the actual administered or executed version and relevant scoring, configuration, or provenance.
- **Missing ethics or access information:** Mark it unverified and request the applicable documentation or statement.
- **Missing rationale:** Ask why the method was selected or provide a clearly labeled proposed rationale for author confirmation.
- **Conflicting records:** Show the conflicting locations and request the authoritative protocol, record, or analysis version before finalizing the affected passage.
- **Insufficient evidence:** Provide a labeled partial draft if useful, with missing details listed outside submission-ready prose. If proposing a new protocol, keep it explicitly separate from the account of completed research.

## Output by mode

Honor the user's requested format and applicable venue requirements. Disclose material evidence gaps in either mode.

### Writing or revising — default

Provide a supported Methods draft or revision. Add only brief notes explaining material corrections, missing details, or verification limits. If a necessary procedure is unknown, request it and label any partial draft provisional. Do not append the full diagnostic breakdown unless requested.

### Evaluating or auditing

1. **Status and scope:** Available evidence, study status, and material gaps.
2. **Design–question assessment:** Intended inference, design support, and any mismatch.
3. **Methods draft or proposed revision:** Supported text, or a partial draft with targeted requests.
4. **Traceability audit:** Component; source location; documented procedure; gap or contradiction; consequence; requested detail or correction.
5. **Repeatability and limitations:** What can be reconstructed, inaccessible artifacts, unresolved choices, and checks not performed.

## Example and behavioral check

When an example or evaluation is needed, read [the worked example](references/missing-method-details-example.md) for missing sampling and analysis details. The reference includes sample input, output, and the criterion tested; it need not be loaded for routine drafting.
