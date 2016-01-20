All information and images extracted from [Better prediction of functional effects for sequence variants.](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC4480835/pdf/1471-2164-16-S8-S1.pdf) by M. Hecht et al.

### Training / Test data

#### Variants
101,515 variants from PMD, SwissProt, OMIM, and HumVar either classified as _neutral_ or _effect_
* _PMD_: = Protein Mutant Database
  * PMD annotations 'no change' --> _neutral_
  * PMD annotations with any level of in- or decrease in function --> _effect_
  * 51,817 variants (13,638 _neutral_, 38,179 _effect_) in 4,061 proteins
* _EC_: Enzyme Commission number (EC number) retrieved from SwissProt that classifies an enzyme's function
  * Two variants have the same number and their sequence identity is high enough (> 40 %) --> _neutral_
  * 26,840 _neutral_ variants in 2,146 proteins
* _Disease_: OMIM & HumVar are disease databases
  * disease-associated variants --> _effect_
  * 22,858 _effect_ variants in 3,537 proteins

#### tenfold cross-validation
* 8 subsets for training, 1 for cross-training, 1 for testing
* the different subsets were chosen to be not significantly sequence similar
  * all-against-all alignments using PSI-BLAST
  * use all hits with E-values < 10E-3
  * creation of an undirected graph: proteins are vertices and they are linked by an edge if they appear as blast hit
  * clustering of the graph using single linkage clustering so that those proteins with a high sequence similarity are in one cluster
  * the resulting clusters are randomly grouped together so that ten subsets of roughly similar size remain


### Evaluation

#### Evaluation Data
Three subsets of the data are used for evaluation
* _ALL_ = _PMD_ + _EC_ + _Disease_ --> 101,515 variants in 9,744 proteins
* _PMD\_HUMAN_ = human mutations in _PMD_ --> 9,657 variants in 678 human sequences
* _PMD\_NON-HUMAN_ = non-human mutations in _PMD_ --> 42,160 variants in 3,383 sequences
* particular proteins
  * LacI repressor from E. coli --> 4,041 variants
  * HIV-1 protease --> 336 variants

#### Evaluation Measures
* Confusion matrix

<table>
  <tr>
    <td colspan = "2" rowspan = "2"></td>
    <th colspan = "2" align = "center">predicted</th>
 </tr>
  <tr>
    <th align = "center">effect</th>
    <th align = "center">neutral</th>
  </tr>
  <tr>
    <th rowspan = "2" align = "center">experimentally <br> tested</th>
    <th align = "center">effect</th>
    <td align = "center">TP</td>
    <td align = "center">FN</td>
  </tr>
  <tr>
    <th align = "center">neutral</th>
    <td align = "center">FP</td>
    <td align = "center">TN</td>
  </tr>
</table>

* accuracy and coverage, either for _effect_ and for _neutral_
* F-measure, either for _effect_ and for _neutral_
* two-state accuracy (Q2) for combined performance
* Matthews Correlation Coefficient (MCC) for combined performance
* Standard deviation and standard error are calculated using bootstrapping
  * n = 1000 bootstrap sets
  * for each set 50 % of all variants are chosen randomly without replacement
  * standard deviation: difference of each test set from the overall performance
  * standard error: standard deviation divided by the square root of the sample size
* reliability indeed (RI)
* Receiver Operating Characteristic (ROC) curve and area under curve (AUC)

#### Comparison with other Methods

* SNAP2 was compared with the original version SNAP, SIFT, and PolyPhen-2

<img src="https://github.com/Rostlab/SNAP2/blob/develop/doc/ROC.png?raw=true" width="400"/>

* in general worse performance for _neutral_ than for _effect_ variants on _PMD\_HUMAN_ due to the lower number of _neutral_ variants
* SNAP2 also outperforms combinations of the other methods on the _PMD\_HUMAN_ set
<img src="https://github.com/Rostlab/SNAP2/blob/develop/doc/MethodCombinations.png?raw=true" width="800"/>
* usage of only "difficult" variants reveals that SNAP2 outperformed the other methods
  * "difficult" --> methods disagree (22,625 variants)
  * "easy" --> every method right (67,912 variants)
  * "unsolvable" --> no method right (9,624 variants)
* In the set of difficult variants from _PMD\_HUMAN_ 305 variants were only correctly predicted by SNAP2. A closer look reveals that an improvement of SNAP2 is that several sources of information are used and not only alignments.