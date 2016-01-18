### Training / Test data

* 101,515 variants from PMD, SwissProt, OMIM, and HumVar either classified as 'neutral' or 'effect'
  * PMD = Protein Mutant Database
    * PMD annotations 'no change' --> neutral
    * PMD annotations with any level of in- or decrease in function --> effect
    * 51,817 variants (13,638 neutral, 38,179 effect) in 4,061 proteins
  * Enzyme Commission number (EC number) retrieved from SwissProt that classifies an enzyme's function
    * Two variants have the same number --> neutral
    * 26,840 neutral variants in 2,146 proteins
  * OMIM & HumVar are disease databases
    * disease-associated variants --> effect
    * 22,858 effect variants in 3,537 proteins
* tenfold cross-validation
  * 8 subsets for training, 1 for cross-training, 1 for testing
  * the different subsets were chosen to be not significantly sequence similar
    * all-against-all alignments using PSI-BLAST
    * use all hits with E-values < 10E-3
    * creation of an undirected graph: proteins are vertices and they are linked by an edge if they appear as blast hit
    * clustering of the graph using single linkage clustering so that those proteins with a high sequence similarity are in one cluster
    * the resulting clusters are randomly grouped together so that ten subsets of roughly similar size remain

