# Worked example: Missing sampling and analysis details

This is fictional teaching material. Source labels identify supplied excerpts, not real publications. The responses apply the skill to two incomplete inputs; no independent agent evaluation was performed.

## Case 1 — Sampling method missing

### Sample input

**Request:** Audit the Methods and provide a supported revision.

**Research question:** Is perceived relevance of gamification recommendations associated with self-reported engagement among students in an undergraduate online course at University A?

**Methods excerpt:** Thirty students completed the course questionnaire once. The questionnaire contained separate relevance and engagement scales. Supplied scoring instructions specify calculating each scale as the arithmetic mean of its items. All participants had complete responses. The analysis script calculated Pearson correlation between the two scale means. Recruitment, eligibility, and sampling procedures are not described.

**Available artifacts:** The excerpt and a script description only. No questionnaire, recruitment record, data file, or script file is supplied.

### Output

**Status and scope:** A provisional account is possible, but the sampling method is missing. The administered instrument and script cannot be independently checked from their descriptions alone.

**Design–question assessment:** A single-time-point correlational analysis can examine the stated association. It cannot establish that the recommendations caused engagement or justify population representativeness by itself.

**Targeted request:** How were the 30 students selected and recruited? Please provide the eligible course population or sampling frame, inclusion and exclusion rules, recruitment channel, location and collection period, and whether participation was voluntary, all eligible students were invited, or a documented selection procedure was used. Where recorded, provide the numbers invited, responding, excluded, and analyzed with reasons. The number 30 does not identify a sampling method.

**Provisional Methods revision:** Thirty students in an undergraduate online course at University A completed the questionnaire at a single time point. Separate relevance and engagement scores were calculated as the arithmetic means of their respective items according to the supplied scoring instructions. All participants had complete responses. Pearson correlation was used to examine the association between the two scores.

**Traceability audit:**

| Component | Source | Gap or assessment | Consequence and next step |
| --- | --- | --- | --- |
| Question and design | Research question; Methods excerpt | Association question and one-time-point measurement are aligned | Retain association wording; do not introduce causality. |
| Sampling | Methods excerpt: “Thirty students” | Selection, eligibility, and recruitment unknown | Request the actual procedure; leave population inference unverified. |
| Scores and analysis | Supplied scoring description and script description | Mean-based scoring and Pearson correlation are described | Retain as reported; request actual artifacts for implementation verification. |
| Instrument quality | No instrument or quality evidence supplied | Validity and reliability cannot be assessed | Request the instrument version and relevant evidence rather than claiming validation. |

**Repeatability and limitations:** The draft does not identify how to recreate recruitment. Collection timing and instrument details also require clarification. No sampling label, ethics approval, or reliability coefficient has been invented. No study results are reported in the Methods revision.

## Case 2 — Analysis step missing

### Sample input change

Use the same question and questionnaire description. Supply this recruitment record: “All 60 eligible students in the course were invited through the course platform; 30 volunteered and all were analyzed.” Retain the single-time-point design and complete responses. Remove the scoring and analysis-script descriptions. Replace them with: “Questionnaire responses were analyzed to examine the relationship.”

### Output

**Status:** Recruitment is described as a voluntary response to an invitation to all eligible course students, not random sampling. The analysis chain remains incomplete.

**Targeted request:** Please provide how individual responses were transformed into relevance and engagement scores, including item membership, any reverse coding, aggregation, and the scoring source or instrument version. State which association estimator or test was actually used, its relevant assumptions and checks, treatment of any excluded or missing values, and the software or script version and relevant options. Supply the analysis code or output if available. Although complete responses are reported, scoring and analysis cannot be inferred from that fact.

**Supported partial wording:** All 60 eligible course students were invited through the course platform. Thirty volunteered, completed the questionnaire at one time point, and were included in the analysis. All participants had complete responses.

**Limitation:** Scoring and association analysis remain unspecified, so the Methods section cannot yet support repetition of the analysis. No Pearson correlation, scoring rule, significance threshold, or software default is assumed. The scoring and analysis from Case 1 must not be carried into this independent incomplete input.

## Criteria tested and outcomes

- **Missing sampling:** Case 1 identifies the exact gap and asks for selection, eligibility, recruitment, and sample accounting instead of inventing random or convenience sampling.
- **Missing analysis:** Case 2 asks for the actual scoring-to-analysis chain and implementation details instead of inferring a familiar test.
- **Inference and fidelity:** Both responses preserve association wording and distinguish a supported partial Methods account from a verified, complete procedure.

These worked cases demonstrate intended behavior, not reliability across all studies or guaranteed reproduction of identical results.
