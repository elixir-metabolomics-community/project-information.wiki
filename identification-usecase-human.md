# Introduction

# Data Descriptors

## [MTBLS749](https://www.ebi.ac.uk/metabolights/MTBLS749): Alterations in the tyrosine and phenylalanine pathways revealed by biochemical profiling in cerebrospinal fluid of Huntington’s disease subjects ([doi: 10.1038/s41598-019-40186-5](https://dx.doi.org/10.1038%2Fs41598-019-40186-5))

  

### Aim Study
Investigate changes in the CSF metabolome of mHTT carriers in comparison to controls, as well as differences between the metabolomes of premanifest and manifest HD subjects. To enable monitoring over time, repeated samples were collected for a subset of the premanifest and manifest HD subjects.

The metabolites underlying the differences were connected to biochemical pathways and to measures of disease severity and symptoms.

### Mass spectrometry protocols

Mass spectrometry data were acquired in profile mode (in positive and negative ionization mode) on a Thermo Q-Exactive Orbitrap mass spectrometer, using a mass range of 70-900 m/z during the first 5 min and 148-900 m/z in the following 15 min (to avoid low mass contaminants) in the positive ionization mode and 70-900 m/z throughout in negative ionization mode.  

The samples were injected twice for duplicates, in a constrained randomized order. A QC injection was done every 16th sample and blank injection every 8th.

To improve the identification of metabolites, tandem mass spectrometry analyses in positive and negative ionization mode were performed separately on pooled samples containing all samples within a study group (manifest HD, premanifest HD and control).

The spray voltage on the heated electrospray source was set to 4.0kv and capillary temperature of 350 °C. The resolution used was set to 70k, the automatic gain control (AGC) target and maximum ion injection time were set to 1e6 and 250 ms, respectively. MS/MS spectra were collected in positive and negative ionization mode where the five most abundant ions were collected using an AGC of 2e5, an isolation width of 1.2 mass over charge (m/z) and fragmented using a normalized collision energy of 30, measured at a resolution of 35k and maximum IT of 250 ms. The exclusion time was set to 20 s.

### Experimental design and data files
This study provides LC-MS and LC-MS/MS data collected in positive and negative ion mode. Table 1 summarises the types of samples and study groups present in the dataset.

*Table 1:*
```
| Group(s)                                    | Sample Name (example)         |
|---------------------------------------------|-------------------------------|
| blank                                       | Blank_1_POS                   |
| QC                                          | QC_1_POS                      |
| control, premanifestHD, manifestHD          | 13_Rep2_POS                   |
| MS2 (Top 10 - CID stepped collision energy) | Control_POS_70kTop10Step_Rep1 |
| MS2 (?)                                     | Control_POS_70kNorm_Rep1      |
```

### Data processing and Metabolite Annotation/Identification
The acquired raw data was preprocessed using the following pipeline within the KNIME platform : the peak-picked data was quantified by FeatureFinderMetabo and the resulting features were linked across the samples using featureLinkerUnlabelledQT, allowing 10 s retention time tolerance and 5 ppm mass deviation (performed irrespective of charge state across the samples). The non-default parameters used can be found below (or Table S1 of the paper).

All metabolic features with a 75% coverage across samples were matched against an in house library of characterized metabolites using a 15 ppm mass tolerance and a 20 s time window. Metabolites (identified metabolic features) of interest were manually curated on MS/MS level when available.

Table 2 and Table 4 in the paper list a number of metabolites were the identities were confirmed by m/z and elution time of the internal standards and by MS/MS fragmentation pattern (validation level 2). Identities confirmed by m/z and elution time of the internal standards (validation level 1).

[m_MTBLS749_LC-MS__reverse-phase_metabolite_profiling_v2_maf.tsv](ftp://ftp.ebi.ac.uk/pub/databases/metabolights/studies/public/MTBLS749/m_MTBLS749_LC-MS__reverse-phase_metabolite_profiling_v2_maf.tsv) includes a complete list of annotations.

### Challenge


## [MTBLS20](https://www.ebi.ac.uk/metabolights/MTBLS20): Annotation of the human adult urinary metabolome and metabolite identification using ultra high performance liquid chromatography coupled to a LTQ-Orbitrap mass spectrometer ([doi: 10.1021/ac300829f](https://doi.org/10.1021/ac300829f]))

### Aim Study
Investigate the human adult urinary metabolome for metabolite identification purposes.

Metabolite identification was achieved using two complementary approaches: (i) formal identification by matching chromatographic retention times, mass spectra, and also product ion spectra (if required) of metabolites to be characterized in biological data sets to those of reference compounds and (ii) putative identification from biological data thanks to MS/MS experiments for metabolites not available in their chemical library.

### Mass spectrometry protocols
Analyses were performed using an Accela liquid chromatographic system (Thermo Fisher Scientific, Les Ulis, France) coupled to an LTQ-Orbitrap Discovery (Thermo Fisher Scientific, Les Ulis, France) fitted with an electrospray source operated in the positive and negative ion modes.

The compounds were detected using a Thermo LTQ Velos Orbitrap mass spectrometer operating in positive and negative Electrospray ionization (ESI) mode at a resolution of 30,000 with a scan range from 85-900 m/z and 95-900 m/z respectively. MS/MS spectra were obtained in a data dependent manner through higher-energy collisional dissociation (HCD, normalized collision energy: 50.0) at a resolution of 7,500: The two most intense mass spectral peaks detected in each scan were fragmented to give MS2 spectra (100-900 m/z). Full scan data was acquired in FT (accurate mass) mode, MS/MS spectra were acquired in centroid mode.

### Experimental design and data files
Data sets were obtained from two studies. See table below for more detailed information.

 1. **“439020” study**, aimed at evaluating the impact of physiological factors such as gender, age, and body mass index on urine concentrations of metabolites from a cohort of 227 subjects. Individual (subset), pooled (referred to as “QC”) are available.
 2. **“439033” study**, designed to evaluate the impact of collection and short-term storage conditions on the metabolite content of human urine samples. Pooled samples and blanks are available.


*Table 2:*
```
| Study ID                      | Group(s)   | Sample Name (example)                         |
|-------------------------------|------------|-----------------------------------------------|
| 439020                        | Blank      | Blanc01_pos                                   |
|                               | individual | HU_pos_001                                    |
|                               | QC         | QC1_005_pos                                   |
|                               | MS/MS      | ***Currently not available (requested)***     |
|                               |            |                                               |
| 439033                        | blank      | Blanc_POS_1                                   |
|                               | individual | 439033-1_POS                                  |
|                               | MS/MS      | ***Currently not available (requested)***     |
|                               |            |                                               |
| Reference compounds / Library | FIA MS/MS  | N27_L-Phenylalanine_fia_pos                   |
```

### Data processing and Metabolite Annotation/Identification
Automatic peak detection and integration were performed using the XCMS software package. Data were processed using XCMS (version 1.14.1). The matchedFilter algorithm was used and default values were set for all parameters except for “fwhm”, “step”, “steps”, “mzdiff”, “mzwid”, and “minfrac” which were set, respectively, at 4, 0.01, 2, 0.01, 0.01 and 0.5 for both group functions.

Grouping of features was performed using CAMERA (Collection of Algorithms for MEtabolite pRofile Annotation) software (Bioconductor version 2.8), a free R package. Grouping and annotation were carried out with optimized settings: “sigma” = 6, “perfwhm” = 0.6, “cor_eic_th” = 0.6, “maxcharge” = 2, “maxiso” = 3 and “ppm” = 5.  
  
Annotations were carried out by matching the measured accurate masses ± 10 ppm with theoretical ones of public databases (KEGG, HMDB and Metlin).

### Challenge
