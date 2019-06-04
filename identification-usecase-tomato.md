# Introduction

Metabolomics has been used in plant research from the inception of the term onwards.
In the scope of this implementation study, we will focus on public LC-MS and LC-MS/MS data 
from Tomato deposited in the ELIXIR deposition database MetaboLights. 

# Data Descriptors

https://www.ebi.ac.uk/metabolights/MTBLS37

## [MTBLS38](https://www.ebi.ac.uk/metabolights/MTBLS38): Metabolite Standards for the development and validation of MassCascade

A collection of biologically-relevant plant metabolite standards. The standards are fully semantically annotated with peak information, ChEBI identifiers, and chemical ontology. The standards were acquired the same high-resolution LC-MS/MS Orbitrap instrument as MTBLS37.

### Mass spectrometry protocol

The compounds were detected using a Thermo LTQ Velos Orbitrap mass spectrometer operating in positive and negative Electrospray ionization (ESI) mode at a resolution of 30,000 with a scan range from 85-900 m/z and 95-900 m/z respectively. MS/MS spectra were obtained in a data dependent manner through higher-energy collisional dissociation (HCD, normalized collision energy: 50.0) at a resolution of 7,500: The two most intense mass spectral peaks detected in each scan were fragmented to give MS2 spectra (100-900 m/z). Full scan data was acquired in FT (accurate mass) mode, MS/MS spectra were acquired in centroid mode. 

### Data files

This study provides LC-MS and LC-MS/MS data in one mzML file per authentic standard and ionisation mode in [ftp://ftp.ebi.ac.uk/.../MTBLS38](ftp://ftp.ebi.ac.uk/pub/databases/metabolights/studies/public/MTBLS38). 
Each `*.mzML` raw data file comes with an mzTab-1.0 file `*.mzTab`, providing the retention time and MS/MS peak lists. The `m_metabolite standards_metabolite profiling_mass spectrometry_v2_maf.tsv` contains all information on the 42 standards in pos-mode, while `m_metabolite standards for the development and validation of masscascade_metabolite profiling_mass spectrometry_v2_maf` the 28 standards in neg mode. 

### Special Challenge

Among the data sets in this use case, this study is actually the simplest to process. 
The retention time of the authentic standards is known, there should be little-to-no co-isolation. 

## [MTBLS297](https://www.ebi.ac.uk/metabolights/MTBLS297): Multiomics of tomato glandular trichomes reveals distinct features of central carbon metabolism supporting high productivity of specialized metabolites

Glandular trichomes are metabolic cell factories with the capacity to produce large quantities of secondary metabolites. We performed comparative metabolomics, transcriptomics and proteomics of glandular trichomes and leaves from a cultivated (Solanum lycopersicum LA4024) and a wild (Solanum habrochaites LA1777) tomato accession.
Two different protocols were followed to extract and analyse hydrophilic intermediates by ion pairing LC-(-)ESI-MS, and the semi-polar intermediates in the organic phase by RP-(+)ESI-MS and LC-(-)ESI-MS.

### Mass spectrometry protocol
Non-targeted ion detection in LC-MS was achieved on a TripleTOF 5600 mass spectrometer (Sciex, Toronto, Canada). TOF-MS1-mass features were assayed between 65-1250 Da simultaneously with an array of non-targeted QToF-MS2 scan experiments in SWATH mode, where the transmission range for precursor ions in the Q1-quadrupol is set for 20 ms to mass windows of 33 Dalton and is incremented from m/z = 65-1250, and CID-fragmentation is acquired from each SWATH window. 

### Data files
This study provides 12 mzML files in [ftp://ftp.ebi.ac.uk/.../MTBLS297](ftp://ftp.ebi.ac.uk/pub/databases/metabolights/studies/public/MTBLS297). The 116+98 metabolite annotations are given in the Metabolite Assignment Files (MAF) `m_tomatotrichome_hydrophilic_v2_maf.tsv` and `m_tomatotrichome_semi-polar_v2_maf.tsv`.

### Special Challenge
The challenge in these data is in the SWATH acquisition: this data-independent acquisition (DIA) mode is characterised by the rather large isolation window (33 Da) and the rather long cycle times around 1/s.



