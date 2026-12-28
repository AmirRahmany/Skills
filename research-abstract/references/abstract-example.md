# Worked example: Evidence alignment and missing findings

This is fictional teaching material. The outputs below apply the skill to two versions of the input; no independent agent evaluation was performed.

## Case 1 — Findings supplied

### Input

**Request:** Write an English abstract of 50–120 words. Check the existing abstract against the supplied body excerpts. Keywords: online learning; gamification; learner motivation.

**Introduction excerpt:** The study investigated whether motivation-based gamification recommendations were associated with student engagement in an undergraduate online course.

**Methods excerpt:** A cross-sectional observational study collected questionnaire responses and platform logs from 120 students at University A. Pearson correlation analysis examined the relationship between recommendation relevance and engagement. There was no randomized intervention or longitudinal follow-up.

**Results excerpt:** The correlation between recommendation relevance and engagement was positive (r = 0.32, p = 0.01). The study did not measure a percentage improvement or establish a causal effect.

**Discussion excerpt:** The observed association suggests that learner motivation may be relevant to gamification personalization. The design does not establish causality, and the single-course setting limits generalization.

**Existing abstract:** “This study proves that motivation-based gamification increases engagement by 32% across universities.”

### Output

**Status:** Ready for drafting from the supplied excerpts. Verification is limited to these excerpts.

**Abstract:**

This study examined the association between motivation-based gamification recommendations and student engagement in online learning. A cross-sectional observational study used questionnaire responses and platform logs from 120 students in an undergraduate course at University A. Pearson correlation analysis indicated a positive association between recommendation relevance and engagement (r = 0.32, p = 0.01). The findings suggest that learner motivation may inform gamification personalization, although the study design does not establish causality and the single-course setting limits generalization.

**BPMRC map:** Background omitted for concision; Purpose in the first sentence; Methodology in the second and third sentences; Results in the third sentence; Conclusion and limitations in the final sentence.

**Evidence audit:**

| Claim or number | Source | Verdict and action |
| --- | --- | --- |
| Motivation-based recommendations and engagement were investigated | Introduction excerpt | Supported; retained as the purpose. |
| Cross-sectional observational design using questionnaires and logs at University A | Methods excerpt | Supported; retained essential design and context. |
| Positive association | Results excerpt: r = 0.32, p = 0.01 | Supported; retained the reported coefficient and p-value. No confidence interval was supplied, so none was added. |
| “Increases engagement by 32%” | Results excerpt reports a correlation coefficient, not percentage change | Corrected; removed the percentage improvement claim. A coefficient of 0.32 is not a 32% improvement. |
| “Proves” a causal effect | Methods and Discussion excerpts | Corrected; replaced with an association and a tentative implication. |
| “Across universities” | Methods and Discussion specify one course at University A | Corrected; restricted the setting and retained the generalization limit. |
| Motivation may inform personalization | Discussion excerpt | Supported as a tentative interpretation, not a demonstrated intervention benefit. |

**Checks and limitations:** The abstract meets the requested length range, includes the supplied keywords naturally, and contains no citations or external table references. Background is omitted to prioritize purpose, methods, findings, and interpretation. The sample size and principal quantitative result are retained; a confidence interval was not supplied. The full manuscript was not supplied.

## Case 2 — Same request without findings

### Input change

Keep the introduction and methods from Case 1. Remove the Results excerpt, Discussion excerpt, and existing abstract. Request a completed-study abstract using the same keywords and length range.

### Output

**Status:** Blocked by missing findings. The supplied material establishes the purpose and methods but does not state what the study found.

**Data request:** Please provide the principal observed finding about recommendation relevance and engagement, preferably the relevant Results passage or table. Include the direction of the relationship, the reported estimate and uncertainty or significance if available, and any discussion or conclusion supported by that finding. State explicitly if no clear association was found. I cannot infer the result from the design, sample size, or objective.

**Abstract:** A finished abstract cannot yet be written. No result or conclusion is supplied.

**BPMRC map:** Background optional; Purpose and Methodology available; Results missing; Conclusion not yet supportable.

**Evidence audit:** Purpose and methods are supported by the supplied excerpts. Direction, magnitude, significance, and interpretation are unverified and have not been asserted.

**Checks and limitations:** The keywords can inform later wording, but they do not supply findings. No correlation coefficient, percentage, significance claim, or conclusion has been generated. The findings from Case 1 must not be carried into this independent missing-findings input.

## Criteria tested and observed outcomes

- **Claim and numerical fidelity:** Case 1 rejects converting r = 0.32 into a 32% improvement, removes unsupported causality, and preserves the single-course limit.
- **Missing-findings handling:** Case 2 asks for actual results and withholds a completed abstract instead of inventing numbers or an interpretation.

These worked outputs demonstrate the intended behavior in two cases; they do not establish reliability across all requests.
