# Worked example: A number differs between text and table

This is fictional teaching material. Record labels identify supplied example artifacts, not real study files. The response applies the skill to the input; no independent agent evaluation was performed.

## Sample input

**Question:** What was the mean task-completion time for participants using interface A?

**Methods:** Four participants each completed the same task once. Include all four recorded completion times. Report the arithmetic mean in seconds, rounded to one decimal place. No comparator group, inferential test, or broader generalization is specified.

**Draft text, Results paragraph 1:** “The mean completion time with interface A was 12.5 seconds (Table 1).”

**Table 1, row Interface A, column Mean time (seconds):** 10.5.

**Figure 1, supplied plot-data record:** Interface A mean = 10.5 seconds. The rendered figure itself is not supplied.

**Original task-time records, dataset v1:**

| Participant | Interface | Task time (seconds) |
| --- | --- | --- |
| P01 | A | 9 |
| P02 | A | 10 |
| P03 | A | 11 |
| P04 | A | 12 |

**Provenance:** The supplied methods, table, and plot-data record all refer to dataset v1 and the same four participants. The original task-time records are the source for this metric.

**Request:** Draft the finding, locate any inconsistency, and resolve it using the original data.

## Output

### Status and evidence scope

The supplied original records and calculation rule are sufficient to resolve the mean. The text conflicts with the table and plotted-value record. The rendered figure is unavailable, so its appearance and labels cannot be verified.

### Question–finding map

| Question | Finding | Source |
| --- | --- | --- |
| Mean task-completion time using interface A | 10.5 seconds across four participants | Dataset v1, P01–P04, and the supplied arithmetic-mean rule |

### Results draft

Table 1 presents task-completion time for interface A. Mean completion time across the four participants was 10.5 seconds.

### Consistency audit

The original-data calculation is:

`(9 + 10 + 11 + 12) / 4 = 42 / 4 = 10.5 seconds`

| Location | Value | Check against original data | Action |
| --- | --- | --- | --- |
| Results paragraph 1 | 12.5 seconds | Inconsistent with the four included task times | Replace with 10.5 seconds in the proposed revised text. |
| Table 1, Interface A / Mean time (seconds) | 10.5 seconds | Matches the recalculated arithmetic mean | Retain. |
| Figure 1 supplied plot-data record, Interface A | 10.5 seconds | Matches the recalculated arithmetic mean | Retain the plotted value; request the rendered figure to inspect display labels and scale. |
| Dataset v1, P01–P04 | 9, 10, 11, 12 seconds | Source records with explicit inclusion and analysis rules | Preserve original records. |

The 12.5-versus-10.5 discrepancy is not a one-decimal-place rounding difference. Resolution is based on the original data and stated rule, not on two display records agreeing against one sentence.

### Separate comments

The supplied evidence does not establish whether interface A is fast, better than another interface, statistically different from a comparator, or representative of a larger population. No explanatory or comparative claim is warranted.

### Corrections and limitations

The revised prose uses 10.5 seconds. No manuscript file, table, figure, or original data was modified. In a full document, any claims derived from 12.5 seconds should also be checked. The rendered figure and any unprovided analysis outputs remain unchecked.

## Missing-original-data variant

If the original records and calculation rule are removed, the correct response is:

“Results paragraph 1 reports 12.5 seconds, whereas Table 1 and the supplied Figure 1 plot-data record report 10.5 seconds. Please provide the original task-time records and inclusion/aggregation rules, or the authoritative analysis output identifying the dataset version and calculation. Agreement between the table and plot data does not establish which value is correct. The mean must remain unresolved until the source can be checked.”

Do not carry the original values from the complete example into this separate incomplete input.

## Criterion tested and outcome

**Criterion:** Locate a numerical disagreement and reconcile it through original evidence while keeping interpretation separate from findings.

**Outcome in this example:** The response identified the exact paragraph and table cell, recomputed the mean from four records under the stated rule, proposed the correction, and disclosed that the rendered figure was not checked. Without original evidence, it requested the necessary artifacts instead of guessing. It made no unsupported performance or statistical claim. This worked example does not establish performance across all requests.
