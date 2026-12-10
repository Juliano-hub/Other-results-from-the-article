# Repository Structure

This repository contains the results, statistical comparisons, and classification metrics obtained for the proposed model ANFIS-A2C2.

## 📁 Raw results of proposed model ANFIS-A2C2

Contains the execution time and the classification metrics obtained for the proposed model across all datasets and it's respective standard deviation.

- `Accuracy.csv` — Accuracy of the proposed model across all datasets.
- `Balanced_accuracy.csv` — Balanced accuracy of the proposed model across all datasets.
- `F1-score.csv` — F1-score of the proposed model across all datasets.
- `Precision.csv` — Precision of the proposed model across all datasets.
- `Recall.csv` — Recall of the proposed model across all datasets.

### 📁 ANFIS-A2C2 aggregators comparisons

Statistical comparison among the **161 aggregators configurations** evaluated internally to select the aggregator used in the final ANFIS-A2C2 architecture (see the [Aggregator Notation](#-aggregator-notation) section below for the symbol mapping).

The results obtained considers F1-score metric using statistical tests.

- `Absolute_Difference_Ranks.csv` — Pairwise absolute differences between the average ranks of the aggregators.
- `Average_Ranks.csv` — Average Friedman rank of each aggregator across all datasets.
- `Friedman.csv` — Results of the Friedman statistical test (statistic and $p$-value).
- `Nemenyi.csv` — Critical Difference ($CD$) value and parameters used for the Nemenyi post-hoc analysis.
- `Statistics.csv` — Descriptive statistics (mean, std, quartiles, min, max) for each aggregator.
- `Wilcoxon_Holm_Example9Aggregation_p0.50.csv` — Wilcoxon signed-rank test with Holm correction, using the top-ranked aggregator as the reference for each evaluation metric, $B^{9}_{0.50}$ with F1-score.
- `Wilcoxon_Holm_ProdAND.csv` — Wilcoxon signed-rank test with Holm correction, using ANFIS with the product t-norm aggregation ($T_{P}$) as the reference.

## 📖 Aggregator Notation

The table below maps the internal aggregator names used in the CSV
files/code to the mathematical notation used throughout the paper. For
parametric families (Hamacher, Frank, Schweizer-Sklar, Yager, Dombi,
Aczel-Alsina, Power Mean), the subscript $\lambda$ denotes the specific
parameter value used in that configuration (e.g., `FrankAND_p5.00`
corresponds to $T^{F}_{5.00}$).

| Code Name | Notation | Code Name | Notation |
|---|---|---|---|
| `ProdAND` | $T_{P}$ | `ProdOR` | $S_{P}$ |
| `LukasiewiczAND` | $T_{L}$ | `LukasiewiczOR` | $S_{L}$ |
| `MinAND` | $T_{\min}$ | `MaxOR` | $S_{\max}$ |
| `DrasticAND` | $T_{D}$ | `DrasticOR` | $S_{D}$ |
| `NilpotentMin` | $T_{nM}$ | `HamacherAND` | $T^{H}_{\lambda}$ |
| `HamacherOR` | $S^{H}_{\lambda}$ | `FrankAND` | $T^{F}_{\lambda}$ |
| `FrankOR` | $S^{F}_{\lambda}$ | `SchweizerSklarAND` | $T^{SS}_{\lambda}$ |
| `SchweizerSklarOR` | $S^{SS}_{\lambda}$ | `YagerAND` | $T^{Y}_{\lambda}$ |
| `YagerOR` | $S^{Y}_{\lambda}$ | `DombiAND` | $T^{D}_{\lambda}$ |
| `DombiOR` | $S^{D}_{\lambda}$ | `AczelAlsinaAND` | $T^{AA}_{\lambda}$ |
| `AczelAlsinaOR` | $S^{AA}_{\lambda}$ | `ArithmeticMean` | $AM$ | 
| `GeometricMean` | $GM$ | `HarmonicMean` | $HM$ |
| `MedianAggregation` | $MED$ | `PowerMean` | $M_{\lambda}$ |
| `Overlap` | $O$ | `Grouping` | $G$ |
| `Example9Aggregation` | $B^{9}$ |  `Example10Aggregation` | $B^{10}$ |
| `Example11Aggregation` | $B^{11}$ |