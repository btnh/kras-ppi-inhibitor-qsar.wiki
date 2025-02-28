# Python QSAR Pipeline for Screening of novel KRAS Protein-Protein Interaction Inhibitors (PPIIs)

## General Information
This project was inspired by the pubication RSC Med. Chem., 2024, 15,
1392 (DOI: 10.1039/D4MD00063C) by Duo _et al_., which can be found here:
https://pubs.rsc.org/en/content/articlelanding/2024/md/d4md00063c.
I used the code associated with the publication as a starting point for this project. The code can be found here:
https://github.com/cristinaduo/ML-for-SOS1
The code has been adapted significantly for this project. In especially, nested cross-validation was implemented as well as a feature selection pipeline.

Two anaconda environments were used:

## Description
### Data Preparation
This project was created during my PhD studies in the Scherkenbeck group at the BUW.
A library of ~600 KRAS PPIIs with associated activities was accumulated over the past decade in the Scherkenbeck group.
My colleage Sascha Koller and I decided to extract quantitative structure activity relationships (QSARs) from the library.
We washed the molecular structures of the library in KNIME and manually curated the assay data. We decided to use IC_{50} values of a nucleotide exchange assay as target values for the employed regression algorithms. The assay protocol can be found in this publication by Benary _et al_.: RSC Adv.,2025, 15, 883 (DOI: 10.1039/D4RA08503E).
The in-house library was extended using SAR information of known, non-covalent KRAS PPIIs from the ChEMBL34 database. The structures were washed and the assay data cleaned analogous to our in-house library. TSNE plots of our in-house library and the in-house+ChEMBL-extension libraries are shown below:

The plots highlight that the ChEMBL extension added a significant number of highly active KRAS PPIIs to the combined library. By combining the training dataset was extended from 603 to 917 structures.
### Feature selection




