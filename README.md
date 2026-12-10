# Project 2 - Sequence-Analysis
Gene sequencing analysis to identify gene differentiation

## Purpose:

This project is three Colab notebooks that together analyse cancer patient data to determine if the BAX gene in LUSC responds to p53 loss. 

### Notebook 01 — Clean the cohort, describe the patients
File: Copy_of_01_cohort_table.ipynb

This worksheet reads, cleans and describes patient data to enable to generate an accurate Table 1 for the research paper  

### Notebook 02 — Does your gene respond to p53 loss?
File: Copy_of_02_p53_analysis.ipynb

This worksheet produces a chart of BAX expression in LUSC across normal tissue, TP35 wild type tumours and TP53 mutant tumours. It also runs an analysis on the data to determine the means, p-value and significance of the results. 

### Notebook 03 — Extension
File: Copy_of_extension.ipynb

#### Option C — Does it hold in a different tissue?
This notebook answers the question "Does the conclusion reached hold in a different tissue". 


## How to run the program:

1. File -> Open Notebook in Colab 
2. Runtime -> Run all
3. The setup cells download the required data

## Inputs and outputs:

**Inputs** - phenotype_raw_LUSC.csv and other .csv files (Notebook 3).
**Outputs** - dictionaries and charts providing range of information about the patent data e.g. - cohort descriptions, expression landscapes, groups comparisons and statistical comparisons.

## Code-design:

**Choice:** Kept filtering, counting and sorting within compare_across_cancers, and reused the supplied compare_groups function for the statistical comparisons. Pandas handled the table operations directly, and reusing compare_groups applied the same statistical comparison to each eligible cancer type.

**Choice:** Counted at least 20 tumours with measured BAX expression in each TP53 group before comparing a cancer type. A cancer type can have many tumours overall and still have very few in one group. Applying the cut-off to each group ensured both contributed at least 20 usable observations.

**Choice:** Sorted the cross-cancer results by unadjusted p-value, smallest first. This made it easier to see which comparisons crossed the nominal 0.05 threshold and inspect the expression differences and group sizes alongside them.

## Testing:

Additional testing in Worksheet 2:

**Returns every eligible cancer type:** Check that the returned cancer type codes the same as the expected codes

**LUSC matches Notebook 02:** Check that the n_mut, n_wt, difference and p_value outputs are as expected
across 2 groups with a variety of substitution mutations.

**Both tests passed.**

# Git hub repository
https://github.com/mc2045/Project_2/edit/main/README.md
