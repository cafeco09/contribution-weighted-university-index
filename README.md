# Contribution-Weighted University Index

Hypothetical ranking index that weights **contribution** (alumni impact + research output) more heavily than teaching and student outcomes.

## Report

We looked at eight fictional universities over eleven years (2026–2036). The index gave the most weight to contribution — alumni impact and research output together — with smaller weights for teaching and student outcomes. Data for the first five years were synthetic; the later years were forecasted from that data.


<img width="1635" height="877" alt="image" src="https://github.com/user-attachments/assets/ec8d0036-8eb2-432d-b939-6a78d6b14ab2" />



Dunmore University and Hartwell University clearly ranked highest because they combined strong alumni contribution with solid research output. Their scores stayed high across the period and were significantly better than the other six universities, even after adjusting for multiple comparisons. Elmhurst ranked third on average mainly because of its strong research scores, which carried more weight under this index, even though its alumni contribution was weaker. The remaining universities formed a middle group with overlapping scores because their strengths and weaknesses largely cancelled out — some had better alumni numbers while others had better research, but none pulled clearly ahead once both contribution factors were considered together. Fairhaven ranked lowest because it declined in both alumni contribution and research relative to the others, and those drops were not offset by gains in teaching or outcomes.

Only the gap between the top two and everyone else held up under stricter testing. Differences within the middle and lower group largely disappeared once we corrected for the number of comparisons. Glenmore and Aldercrest improved the most over the period, while Fairhaven and Cedarvale lost ground relative to the others.

Both alumni contribution and research output were linked to better ranks. Teaching and outcomes mattered less. Overall scores rose slightly in the later years, but a university’s rank depended mainly on how fast it improved in alumni and research measures.

The results show that weighting contribution (alumni + research) more heavily separates a clear top tier while leaving most other universities statistically close together. Small score differences do not always support fine ranking distinctions once uncertainty is considered. The exercise also shows how sensitive rankings are to the weights chosen and why statistical checks are useful when interpreting the results.

## Hypothetical Comparison with Existing Rankings

This is a purely hypothetical exercise, not an evaluation of any real ranking system.

| Aspect | existing rankings | This hypothetical index |
|--------|---------------------------|-------------------------|
| Main focus | Reputation, selectivity, resources, research volume | Contribution (alumni field impact + research) |
| Alumni | Usually giving rate, or Nobel/Fields alumni in ARWU (~10%) | Explicit weight on alumni field contribution |
| Surveys | Often used | Not used |
| Statistical adjustment | Rarely applied | Pairwise tests + Bonferroni correction |
| Uncertainty | Not shown | Overlapping intervals treated as effectively tied |

The exercise simply tests what happens when contribution is weighted more heavily and statistical checks are applied. It is not a critique of current methodologies.

## Files

- `data/university_synthetic_plus_ml_forecast.csv` — Synthetic (2026–2030) + ML forecast (2031–2036) data
- `STATISTICAL_ANALYSIS.md` — Detailed statistical results
