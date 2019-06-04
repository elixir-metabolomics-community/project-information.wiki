# Introduction

Metabolomics has been used in plant research from the inception of the term onwards.
In the scope of this implementation study, we will focus on public LC-MS and LC-MS/MS data 
from Tomato deposited in the ELIXIR deposition database MetaboLights. 

# Data Descriptors

## [MTBLS38](https://www.ebi.ac.uk/metabolights/MTBLS38): Metabolite Standards for the development and validation of MassCascade

A collection of biologically-relevant plant metabolite standards. The standards are fully semantically annotated with peak information, ChEBI identifiers, and chemical ontology. The standards were acquired the same high-resolution LC-MS/MS Orbitrap instrument as MTBLS37.

### Mass spectrometry protocol

The compounds were detected using a Thermo LTQ Velos Orbitrap mass spectrometer operating in positive and negative Electrospray ionization (ESI) mode at a resolution of 30,000 with a scan range from 85-900 m/z and 95-900 m/z respectively. MS/MS spectra were obtained in a data dependent manner through higher-energy collisional dissociation (HCD, normalized collision energy: 50.0) at a resolution of 7,500: The two most intense mass spectral peaks detected in each scan were fragmented to give MS2 spectra (100-900 m/z). Full scan data was acquired in FT (accurate mass) mode, MS/MS spectra were acquired in centroid mode. 

### Data files

This study provides LC-MS and LC-MS/MS data in one mzML file per authentic standard and ionisation mode in [ftp://ftp.ebi.ac.uk/.../MTBLS38](ftp://ftp.ebi.ac.uk/pub/databases/metabolights/studies/public/MTBLS38). 
Each `*.mzML` raw data file comes with an mzTab-1.0 file `*.mzTab`, providing the retention time and MS/MS peak lists. The `m_metabolite standards_metabolite profiling_mass spectrometry_v2_maf.tsv` contains all information on the 42 standards in pos-mode, while `m_metabolite standards for the development and validation of masscascade_metabolite profiling_mass spectrometry_v2_maf` the 28 standards in neg mode. 

In addition to the data on MetaboLights, there are 59 records on [MassBank](https://massbank.eu/MassBank/Result.jsp?type=rcdidx&idxtype=site&srchkey=MetaboLights), so there should be near-exact matches when comparing 
MS/MS spectra from the raw files to a MassBank query.

### Special Challenge

Among the data sets in this use case, this study is actually the simplest to process. 
The retention time of the authentic standards is known, there should be little-to-no co-isolation. 

## [MTBLS36](https://www.ebi.ac.uk/metabolights/MTBLS36): Metabolic differences in ripening of Solanum lycopersicum 'Ailsa Craig' and three monogenic mutants

Application of mass spectrometry enables the detection of metabolic differences between groups of related organisms. Differences in the metabolic fingerprints of wild-type Solanum lycopersicum and three monogenic mutants, ripening inhibitor (rin), non-ripening (nor) and Colourless non-ripening (Cnr), of tomato are captured with regard to ripening behaviour. A high-resolution tandem mass spectrometry system coupled to liquid chromatography produced a time series of the ripening behaviour at discrete intervals with a focus on changes post-anthesis. Internal standards and quality controls were used to ensure system stability. 

### Mass spectrometry protocol
Identical to MTBLS38 above. Annotation of LC-MS/MS metabolite peaks was performed by searching two mass spectral libraries; Thermo MassFrontier ver 5 mass spectral MS-MS library and an in-house prepared mass spectral library (reference compounds available at MTBLS38). 

### Data files
This study contains a rather large number of 223 mzML files in negative mode, with 93 compounds annotated in `m_esb tomato_metabolite profiling_mass spectrometry-1_v2_maf.tsv` and 219 mzML files in positive mode with 18 compounds annotated in `m_esb tomato_metabolite profiling_mass spectrometry_v2_maf.tsv`.
In particular, there are 89 `*TomQC.mzML` files of the pooled in-house standard tomato reference was prepared from the shop bought Angelle variety. 

### Special Challenge

This study represents the *actual* use case we are targeting: There are `*.mzML` files, where metabolite profiling followed by some biostatistics reveals "interesting" features. The MS/MS spectra acquired in data-dependent acquisition (DDA) mode can provide structural information if checked against spectral libraries or /in-silico/ tools. 

## [MTBLS297](https://www.ebi.ac.uk/metabolights/MTBLS297): Multiomics of tomato glandular trichomes reveals distinct features of central carbon metabolism supporting high productivity of specialized metabolites

Glandular trichomes are metabolic cell factories with the capacity to produce large quantities of secondary metabolites. We performed comparative metabolomics, transcriptomics and proteomics of glandular trichomes and leaves from a cultivated (Solanum lycopersicum LA4024) and a wild (Solanum habrochaites LA1777) tomato accession.
Two different protocols were followed to extract and analyse hydrophilic intermediates by ion pairing LC-(-)ESI-MS, and the semi-polar intermediates in the organic phase by RP-(+)ESI-MS and LC-(-)ESI-MS.

### Mass spectrometry protocol
Non-targeted ion detection in LC-MS was achieved on a TripleTOF 5600 mass spectrometer (Sciex, Toronto, Canada). TOF-MS1-mass features were assayed between 65-1250 Da simultaneously with an array of non-targeted QToF-MS2 scan experiments in SWATH mode, where the transmission range for precursor ions in the Q1-quadrupol is set for 20 ms to mass windows of 33 Dalton and is incremented from m/z = 65-1250, and CID-fragmentation is acquired from each SWATH window. 

### Data files
This study provides 12 mzML files in [ftp://ftp.ebi.ac.uk/.../MTBLS297](ftp://ftp.ebi.ac.uk/pub/databases/metabolights/studies/public/MTBLS297). The 116+98 metabolite annotations are given in the Metabolite Assignment Files (MAF) `m_tomatotrichome_hydrophilic_v2_maf.tsv` and `m_tomatotrichome_semi-polar_v2_maf.tsv`.

### Special Challenge
The challenge in these data is in the SWATH acquisition: this data-independent acquisition (DIA) mode is characterised by the rather large isolation window (33 Da) and the rather long cycle times around 1/s.



