
# CHRP Endothelial Surfaceome Atlas

## Overview

This repository supports the manuscript:

**A tissue-resolved endothelial surface proteome atlas
informs organ-selective vascular targeting**

Yanru Deng, Huiqiao Li, Jieyi Meng, Andrew Lemoff,
Hong Zhou, Xinchun Pi, and Yi Zhu.

Preprint:
https://doi.org/10.64898/2026.08.21.746320

This study establishes a genetically encoded in vivo
proximity-labeling strategy for systematic mapping
of endothelial surface proteomes across six mouse
tissues and integrates proteomic, single-cell
transcriptomic, and spatial transcriptomic analyses
to characterize vascular heterogeneity and identify
tissue-selective membrane protein candidates.

## Analysis Workflow

1. Proteomic preprocessing and true protein (TP) filtering
2. Comparison of CHRP and NHS-Biotin vascular surface proteomes
3. Tissue-resolved endothelial surface proteomic analysis
4. Endothelial subtype-associated proteomic scoring
5. Cross-modality comparison of proteomics and scRNA-seq
6. Metabolic surfaceome and functional enrichment analyses
7. Identification and prioritization of tissue-selective
   endothelial membrane protein candidates
8. Independent single-cell transcriptomic characterization
   and endothelial subtype mapping
9. ChEMBL compound-target annotation
10. Mouse-human cross-species tissue selectivity analysis
11. Human brain Xenium spatial transcriptomic analysis
12. Adipocyte surfaceome analysis

## Repository Structure

- `scripts/R/`: R analysis and visualization scripts
- `scripts/Python/`: Python scripts and Jupyter notebooks
- `data/`: Supporting input tables and reference annotations

## Data Availability

### Proteomics

Raw mass spectrometry data are available through
the ProteomeXchange Consortium via MassIVE:

- MassIVE: MSV000102970
- ProteomeXchange: PXD082977

Processed proteomic data are provided in Supplementary
Table S1 of the manuscript.

### Mouse Single-Cell Transcriptomic References

| Tissue or reference | Accession |
| --- | --- |
| Murine Endothelial Cell Atlas | E-MTAB-8077 |
| Brain | GSE246717 |
| Kidney | GSE107585 |
| Lung | GSE133747 |
| Small intestine | GSE227726 |
| Skeletal muscle | GSE143435 |
| Epididymal white adipose tissue | GSM5359340, GSM5359345, GSM5359346 |

### Human Transcriptomic References

- Human Vascular Cell Atlas
  - https://www.vascularcellatlas.org/
  - ENA: ERP165258
  - DOI: 10.1038/s41591-024-03376-x

- Human brain Xenium spatial transcriptomics
  - GEO: GSE335898
  - DOI: 10.1016/j.cell.2026.07.007

### Additional Databases

- UniProt: https://www.uniprot.org/
- Mouse Genome Informatics: https://www.informatics.jax.org/
- ChEMBL (release 30): https://www.ebi.ac.uk/chembl/
- Gene Ontology: https://geneontology.org/

## Software and Reproducibility

Computational analyses were performed using R
and Python.

Major software packages include Seurat, limma,
clusterProfiler, ggplot2, Scanpy, pandas, NumPy,
and SciPy.

Detailed analytical procedures, software packages,
data sources, and analysis thresholds are described
in the Supplementary Methods and Key Source.

Users should configure input and output paths
according to their local computing environment.

## Citation

If you use this resource, please cite:

Deng Y, Li H, Meng J, Lemoff A, Zhou H, Pi X, Zhu Y.
A tissue-resolved endothelial surface proteome atlas
informs organ-selective vascular targeting.
bioRxiv (2026).

https://doi.org/10.64898/2026.08.21.746320

## Contact

Yi Zhu, Ph.D.

USDA/ARS Children's Nutrition Research Center
Baylor College of Medicine

Email: yi.zhu@bcm.edu
