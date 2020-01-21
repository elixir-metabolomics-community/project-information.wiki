# Introduction

# Data Descriptors

## [MTBLS597](https://www.ebi.ac.uk/metabolights/MTBLS597): Automated, Parallel Mass Spectrometry Imaging and Structural Identification of Lipids ([doi:10.1038/s41592-018-0010-6](https://doi.org/10.1038/s41592-018-0010-6))

### Aim Study

This study "reports a method that enables automated data-dependent acquisition of lipid tandem mass spectrometry data in parallel with a high-resolution mass spectrometry imaging experiment. The method does not increase the total image acquisition time and is combined with automatic structural assignment. This lipidome-per-pixel approach automatically identified and validated 104 unique molecular lipids and their spatial locations from rat cerebellar tissue" (text from MetaboLights).

### Mass spectrometry protocols

### Experimental design and data files

### Data processing and Metabolite Annotation/Identification

### Challenge

Typical example challenges with lipidomics data sets are the lipid classes. For example, MetaboLights shows for one of the assays `HexCer 18:1;2/24:0` as metabolite identity. This lipid class is not found in ChEBI. Others are, but still are a class of compounds, like CHEBI:72091.

### Output

* Work with LIPIDMAPS on more lipid classes in BridgeDb (via Wikidata) [Egon]
* Community interaction
   * ChEBI bug reports
      * https://github.com/ebi-chebi/ChEBI/issues/3737 [Egon] (bad data copied into MetaboLights)
* Metadata improved to support the MetaboLights data downloader tool [Steffen/Jo with Shane Ellis]
* WikiPathways lipid pathways (with LIPIDMAPS) with Rhea annotation on interactions [Denise]


