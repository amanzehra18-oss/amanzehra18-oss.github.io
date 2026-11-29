Aman Zehra [Work](#work)[Figures](#figures)[Publication](#paper)[Skills](#skills)[Path](#path)[Credentials](#credentials)[Contact](#contact)

Portrait of Aman Zehra in a graduation cap Bioinformatics · Microbiome · Machine learning

# Aman Zehra

I analyse gut microbiome sequencing data and build models that read disease signals from it.

MSc Biotechnology, Jamia Hamdard. Based in New Delhi, India. Open to bioinformatics roles.

[Read the preprint](https://doi.org/10.64898/2026.10.16.759573) [GitHub](https://github.com/amanzehra18-oss) [LinkedIn](https://www.linkedin.com/in/amanzehra) [Google Scholar](https://scholar.google.com/citations?user=5inafzMAAAAJ)

Results at a glance

0.959ROC-AUC of a three-genus IBD signature (22 stool samples)

0.873ROC-AUC, one model for 10 autoimmune diseases plus healthy controls

1,955samples and 423 genera in the autoimmune classifier

1stauthor, bioRxiv preprint on IBD gut microbiota (2026)

Illustrative taxonomic bar plot · simulated for this page, not study dataLeft: 11 IBD-like · Right: 11 healthy-like

About

## A wet-lab start, now working in code

I trained in biotechnology: PCR, ELISA and plant tissue culture under GLP. During 2026 I moved into bioinformatics through a 30-day tools course at Biotecnika Info Labs, then a six-month research project on the gut microbiome in inflammatory bowel disease (IBD).

Since then I have run 16S rRNA pipelines from raw reads to biomarkers, predicted microbial pathways with PICRUSt2, and built gradient-boosting models on microbiome profiles.

I write the analysis so someone else can rerun it. Both of my projects have public code, and I state the limits of the data next to the results.

Current goal: a bioinformatics engineering role where I can build and maintain analysis pipelines.

Selected work

## What the gut microbiome says about disease

Biotecnika Info Labs · Feb – Aug 2026

### Gut microbiota and predicted pathways in IBD

0.959

ROC-AUC, three-genus signature

A 16S rRNA study of 11 IBD and 11 healthy stool samples from public sequencing data. It links taxa to predicted pathways and ranks candidate biomarkers.

- Alpha diversity was lower in IBD (Shannon p = 0.003).
- DESeq2 found 44 differentially abundant genera among 186 tested (FDR \< 0.05).
- PICRUSt2 plus Spearman correlation gave 84 significant microbe–pathway associations, mapped in Cytoscape.
- Differential abundance combined with ML feature importance prioritised five genera.

- FastQC
- Kraken2
- Bracken
- DADA2
- DESeq2
- PICRUSt2
- Cytoscape
- R

Exploratory result. Small sample, cohort differences between IBD and control data, and external validation limited to Bifidobacterium. The preprint says this too.

[Code on GitHub](https://github.com/amanzehra18-oss/ibd-16s-microbiome) · [Preprint](https://doi.org/10.64898/2026.10.16.759573)

MCAI, Jamia Hamdard · Jun – Jul 2026

### One model for ten autoimmune diseases

0.873

ROC-AUC, soft-voting ensemble

A single 11-class classifier (10 autoimmune diseases and healthy controls) trained on genus-level gut microbiome profiles, supervised by Dr. Hira Javed and co-authored with Mohammad Younus.

- 1,955 samples and 423 genera.
- XGBoost, LightGBM, CatBoost and a soft-voting ensemble, tuned with Optuna.
- Soft voting gave the best ROC-AUC; XGBoost gave the best accuracy (62.86%).
- Feature importance ranked Clostridium as the top contributing genus.

- Python
- XGBoost
- LightGBM
- CatBoost
- Optuna
- scikit-learn

[Code on GitHub](https://github.com/amanzehra18-oss/MCAI_INTERN)

Jamia Hamdard · Jan – Aug 2025

### Plant tissue culture dissertation

Morphogenic potential of axenic explants of *Santalum album* L. (sandalwood), supervised by Prof. M.Z. Abdin. Hypocotyl explants responded best, reaching up to 21.4 shoot buds per explant on 5.0 µM BAP (100% response). Cotyledonary node explants came next, and cotyledonary leaf explants formed callus only. Sterile culture work under GLP.

The IBD pipeline, start to finish

1. **Quality control**FastQC
2. **Taxonomic profiling**Kraken2 · Bracken
3. **ASVs**DADA2
4. **Diversity and differential abundance**Shannon · PERMANOVA · DESeq2
5. **Pathway prediction**PICRUSt2
6. **Microbe–pathway network**Spearman · Cytoscape
7. **Biomarker ranking**ML feature importance · ROC-AUC

Figures

## Figures from the bioRxiv preprint

Publication

## First-author preprint and review

### Integrated 16S rRNA Bioinformatics Analysis of Gut Microbiota, Predicted Pathways, and Candidate Biomarkers in Inflammatory Bowel Disease

**Zehra A**, Natarajan E. *bioRxiv*, 2026.

Preprint · under review at Advanced Gut & Microbiome Research

[doi.org/10.64898/2026.10.16.759573](https://doi.org/10.64898/2026.10.16.759573)

### Transgenic Biofortification for Nutrient-Dense Crops: Advances Toward Sustainable Agronomy

**Zehra A**, Saifi M, Abdin MZ. Review article, 56 references.

Manuscript in preparation

Covers gene transfer, metabolic engineering, RNA interference and CRISPR/Cas editing for crop biofortification, with a comparison of regulatory frameworks and a focus on India.

Skills

## Tools I use

### Bioinformatics

- 16S rRNA analysis
- FastQC, Trimmomatic, KneadData
- Kraken2, Bracken, DADA2
- DESeq2, phyloseq, PICRUSt2
- Cytoscape, Galaxy

### Machine learning

- scikit-learn
- XGBoost, LightGBM, CatBoost
- Optuna tuning
- ROC-AUC, F1 evaluation

### Programming

- Python (pandas, NumPy)
- R
- Nextflow (basics)
- Git and GitHub

### Lab and research

- Plant tissue culture
- PCR, ELISA
- Scientific writing

Path

## Experience and education

1. Jun – Jul 2026

   **AI Intern, MCAI, Jamia Hamdard**

   Autoimmune disease classifier from gut microbiome profiles.
2. Feb – Aug 2026

   **Bioinformatics Research Intern, Biotecnika Info Labs**

   Six-month IBD gut microbiome project under Dr. Elamathi Natarajan.
3. Dec 2025 – Jan 2026

   **Bioinformatics Winter Research Intern (training)**

   30-day Global Tools & Techniques hands-on programme, Biotecnika Info Labs.
4. Jan 2023 – Dec 2025

   **MSc Biotechnology, Jamia Hamdard**

   First Division. Dissertation on Santalum album tissue culture and a first-author review on transgenic biofortification, both with Prof. M.Z. Abdin.

Credentials

## Certificates and training

- Nextflow Run, Nextflow Training Week 2026-Q3Seqera · Oct 2026
- Introduction to Python for BiologistsProteintech · Aug 2026
- Introduction to using R for data analysisProteintech · Aug 2026
- Retrieving Genomic Data from Ensembl (seminar)Instats · Aug 2026
- Bioinformatics Winter Research Internship, 6 monthsBiotecnika Info Labs · Aug 2026
- Bioinformatics Winter Research Internship, 30-day trainingBiotecnika Info Labs · Jan 2026
- Contributing MemberAmerican Society for Microbiology · 2026
- CRISPR Genome Editing workshopGlostem · Jul 2024
- National Conference on Sustainable Biotech SolutionsFeb 2025

Contact

## Let's talk about pipelines and microbiomes

amanzehra.18@gmail.com

[LinkedIn](https://www.linkedin.com/in/amanzehra) [GitHub](https://github.com/amanzehra18-oss) [Google Scholar](https://scholar.google.com/citations?user=5inafzMAAAAJ)

© 2026 Aman Zehra · New Delhi, India