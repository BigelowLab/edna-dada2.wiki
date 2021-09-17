---
title: "ASV 3-step workflow"
output: github_document
---



The [dadautils](https://github.com/BigelowLab/edna-dada2) and [charlier](https://github.com/BigelowLab/charlier) 
packages have been designed to permit the user to mix and match steps. Every analysis requires some
level of customization, and this document shows how you might customize the automated workflow
into a semi-automated 3-step workflow: preprocess, user-supervision and postprocess. The need to have the
use provide supervision can arise when working with a novel dataset, a noisy dataset or when it is desirable to
have a "first-look" at data quality before investing forther in the the prusuit of taxonomic classification.

### Preprocess

The user provides a configuration file (YAML format) and an R script to a PBS session.

Preprocessing steps might include ...

+ verifying the files are complete (and if forward/reverse pairs),
+ running cutadapt to remove primers,
+ assessing the overlap between forward and reverse reads, 
+ assessing quality of the reads, and 
+ running dada2's filterAndTrim() and learnErrors() functions,
+ recommending read cutoff values for the user to apply to dada filtering.

### User supervision

At this step the user takes time to review the outputs of the preprocessing step.  If all looks satisfactory
then the user updates the configuration file to reflect any modifications and that the dataset is prepared for 
the post processing step.

### Postprocess

The user provides an updated configuration file (YAML format) and an R script to a PBS session.

Postprocessing steps might include...

+ running dada(),
+ merging pairs,
+ assigning taxonomy,
+ writing diagnostic files.



