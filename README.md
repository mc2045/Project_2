# Project 2 - BAX expression and TP53 status in cancer

## Purpose

These three Colab notebooks describe the LUSC patient cohort, test whether BAX expression differs between TP53-mutant and wild-type LUSC tumours, and repeat the comparison across 12 cancer types.

### Notebook 01 - Clean the cohort, describe the patients
File: Copy_of_01_cohort_table.ipynb

This worksheet reads, cleans and describes patient data to enable to generate an accurate Table 1 for the research paper  

### Notebook 02 - Does your gene respond to p53 loss?
File: Copy_of_02_p53_analysis.ipynb

This notebook plots BAX expression in normal lung tissue, TP53 wild-type LUSC tumours and TP53-mutant LUSC tumours. It reports group medians, differences between medians, and p-values from two-sided Mann–Whitney U tests. 

### Notebook 03 - Extension
File: Copy_of_03_extension.ipynb

#### Option C - Does it hold in a different tissue?
This notebook answers the question "Does the conclusion reached hold in a different tissue". 


## How to run the program:

1. Open each notebook in Google Colab and check that your Sussex username is set in the setup cell.
2. For Notebooks 01 and 02, run the setup cell, then run the remaining cells in order. The setup downloads the required data.
3. For Notebook 03, run the setup cell, then run the Option C function and its two check cells in order. Skip Options A and B.

## Inputs and outputs:

**Inputs** - phenotype_raw_LUSC.csv and other .csv files (Notebook 3).
**Outputs** - dictionaries and charts providing range of information about the patent data e.g. - cohort descriptions, expression landscapes, groups comparisons and statistical comparisons.

## Code-design:

**Choice:** Kept filtering, counting and sorting within compare_across_cancers, and reused the supplied compare_groups function for the statistical comparisons. Pandas handled the table operations directly, and reusing compare_groups applied the same statistical comparison to each eligible cancer type.

**Choice:** Counted at least 20 tumours with measured BAX expression in each TP53 group before comparing a cancer type. A cancer type can have many tumours overall and still have very few in one group. Applying the cut-off to each group ensured both contributed at least 20 usable observations.

**Choice:** Sorted the cross-cancer results by unadjusted p-value, smallest first. This made it easier to see which comparisons crossed the nominal 0.05 threshold and inspect the expression differences and group sizes alongside them.

## Testing:

**Notebook 02 - Supplied checks.** All 26 checks passed across the expression landscape, group comparisons, plot and combined analysis.

Additional checks in Notebook 03 (Option C)

**Returns every eligible cancer type.** Checks that the returned cancer codes match the expected set based on the minimum of 20 tumours with measured BAX expression in each TP53 group.
**LUSC matches Notebook 02.** Checks that the TP53-mutant and wild-type group counts, median expression difference and p-value match the original LUSC comparison.

**Both checks passed with the practice cells skipped.**

# Git hub repository
https://github.com/mc2045/Project_2
