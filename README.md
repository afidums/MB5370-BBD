# The Metagenome of Black Band Disease

- Black Band Disease is a microbial mat that kills underlying coral tissue (Hung et al., 2026). We looked to see what genes were prominent in the bacterial community of the disease. We found that the gene for photosynthesis was prominent as the results showed that there are 4 gene families related to photosynthesis and all 4 were found in metabat.10. These results are supported by Hung et al., 2026 where increased solar radiation fuels the cyanobacteria's photosynthesis. None of the bins are likely to be contributing to the sulfate reduction as minpath for the gene is all 0. Further background, results and discussion can be found in the Index.Rmd file. 

Assembly, binning and functional analysis of a nanopore metagenome from black band disease (BBD) on the coral *Acropora hyacinthus*, done for [Workshop 4](https://mb5370.bioinformatics.guide/workshop4.html) of the MB5370 Marine Genomics module.

## Analysis

<!--
Each link opens the knitted version of one RMarkdown file. Knit each .Rmd,
then add both the .md file and its _files folder (if there is one) to git.
-->

1. [Assembly](01_assembly.md)
2. [Binning](02_binning.md)
3. [Bin quality](03_bin_quality.md)
4. [Taxonomy](04_taxonomy.md)
5. [Gene annotation](05_gene_annotation.md)
6. [Metabolic pathways](06_metabolic_pathways.md)

## Repository layout

Each step has a numbered RMarkdown file at the top of the repository and a folder where its commands are run.

| Step | Notes | Folder | Tool |
| --- | --- | --- | --- |
| Assembly | `01_assembly.Rmd` | `flye/` | Flye |
| Binning | `02_binning.Rmd` | `metabat/` | MetaBAT 2 |
| Bin quality | `03_bin_quality.Rmd` | `checkm/` | CheckM |
| Taxonomy | `04_taxonomy.Rmd` | `gtdbtk/` | GTDB-Tk |
| Gene annotation | `05_gene_annotation.Rmd` | `prokka/` | Prokka |
| Metabolic pathways | `06_metabolic_pathways.Rmd` | `minpath/` | MinPath |

`index.Rmd` joins all six steps into one web page. Knit it to make `index.html`.

<!--
Notes on working in this repository (you can delete this once you've read it):

- Every folder the analysis needs is already here, so you won't need mkdir.
  If a command complains that a folder doesn't exist, run pwd to check where
  you are.
- Run commands in the Terminal, then copy them into a bash chunk in the
  matching .Rmd. Knitting shows bash chunks but doesn't run them again, so
  long jobs and sbatch submissions won't be repeated.
- R chunks run from the top of the repository, so give paths like
  checkm/checkm_results_bbd.txt.
- Git ignores everything inside the analysis folders except shell scripts
  and small summary tables (.txt and .tsv files) saved directly in the
  folder. Reads, assemblies and bins are far too big for git. Never use
  git add -f to get around this.
-->

## Citations 
Hung, J. Y., I. Cooke, Y. Sato, D. J. Miller, and D. G. Bourne. 2026. “ Microbial Metabolism and Disease Virulence Changes Across Day and Night in Coral Black Band Disease Lesions.” Environmental Microbiology 28, no. 2: e70219. https://doi.org/10.1111/1462-2920.70219.
