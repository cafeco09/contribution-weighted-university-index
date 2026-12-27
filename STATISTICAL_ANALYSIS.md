# Statistical Analysis

**Contribution-Weighted University Index**  
Weights: Alumni 30% | Research 40% | Teaching 15% | Outcomes 15%  
Period: 2026–2036 (synthetic 2026–2030 + ML forecast 2031–2036)

---

## 1. Average Rank by University

| University | Average Rank |
|------------|--------------|
| Dunmore | 1.00 |
| Hartwell | 2.09 |
| Cedarvale | 3.36 |
| Glenmore | 4.18 |
| Fairhaven | 5.09 |
| Aldercrest | 5.45 |
| Elmhurst | 6.91 |
| Blackwood | 7.91 |

---

## 2. Rank Change (2026 → 2036)

Negative = improved.

| University | Change |
|------------|--------|
| Glenmore | −3 |
| Aldercrest | −1 |
| Blackwood | −1 |
| Dunmore | 0 |
| Hartwell | 0 |
| Elmhurst | +1 |
| Cedarvale | +2 |
| Fairhaven | +2 |

---

## 3. Correlations with Rank

| Metric | Pearson r | Interpretation |
|--------|-----------|----------------|
| Alumni | −0.929 | Strong — higher alumni → better rank |
| Outcomes | −0.612 | Moderate |
| Teaching | −0.481 | Moderate |
| Research | +0.358 | Weak / inverse under this weighting |

---

## 4. Rank Trend Slopes

Negative slope = improving rank. Asterisk = p < 0.05.

| University | Slope | p-value | Direction |
|------------|-------|---------|-----------|
| Glenmore | −0.318 | 0.000* | Improving |
| Aldercrest | −0.182 | 0.032* | Improving |
| Hartwell | −0.027 | 0.370 | Improving |
| Blackwood | −0.045 | 0.117 | Improving |
| Dunmore | 0.000 | 1.000 | Stable |
| Elmhurst | +0.109 | 0.024* | Worsening |
| Cedarvale | +0.200 | 0.002* | Worsening |
| Fairhaven | +0.264 | 0.000* | Worsening |

---

## 5. Pairwise Comparisons (Bonferroni-corrected)

Only Dunmore and Hartwell were significantly different from the other universities after correction for multiple comparisons (α = 0.0018).

Differences among the middle and lower universities were not statistically robust.

---

## 6. Post-Hoc Mean Index with 95% CI

| Rank | University | Mean Index | 95% CI |
|------|------------|------------|--------|
| 1 | Dunmore | 83.8 | [82.5–85.0] |
| 2 | Hartwell | 83.1 | [80.8–85.4] |
| 3 | Elmhurst | 78.9 | [78.2–79.5] |
| 4 | Blackwood | 77.9 | [77.0–78.8] |
| 5 | Cedarvale | 77.8 | [77.2–78.4] |
| 6 | Aldercrest | 77.5 | [75.5–79.4] |
| 7 | Glenmore | 77.4 | [74.0–80.8] |
| 8 | Fairhaven | 76.7 | [75.5–77.8] |

---

## Key Takeaways

- Alumni contribution is the strongest single predictor of rank under this index.
- Dunmore and Hartwell form a statistically distinct top tier.
- The middle group (Cedarvale, Glenmore, Fairhaven, Aldercrest, Elmhurst, Blackwood) has overlapping scores; differences among them are not reliable after correction.
- Glenmore and Aldercrest show the clearest improvement trajectories.
- Fairhaven shows the clearest decline.
- Absolute scores rise modestly in the forecast period, but relative rank depends on the rate of improvement in alumni and research metrics.
