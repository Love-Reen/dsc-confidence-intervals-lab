# Confidence Intervals: Estimating Average Voter Age from Samples

![95% confidence intervals from 25 samples](images/confidence_intervals.png)

A simulation that shows what a 95% confidence interval really means. A population of 250,000 "voters" with a bimodal age distribution is simulated, and repeated random samples are used to estimate its mean age.

## What the notebook shows

1. **Central limit theorem in action.** The population ages are bimodal, but the means of 100 samples (n = 500 each) form a roughly normal distribution centred on the true mean (43.0).
2. **Building an interval.** A `conf_interval()` function computes the z-critical value (1.96), the margin of error (z·σ/√n) and the 95% interval. For one sample of 500 the interval is (42.2, 44.5), which contains the true mean of 42.99.
3. **Coverage.**
   - Across 25 samples of 1,000, **24 of 25** intervals contain the true mean (chart above).
   - Across **2,000 simulations**, coverage is **94.7%**, matching the 95% the method promises.
4. **Interpretation.** It is wrong to say "there's a 95% chance the true mean is in *this* interval". The correct statement is that 95% of intervals built this way capture the true mean.

## Run it

```bash
pip install numpy pandas scipy matplotlib seaborn
jupyter notebook index.ipynb
```

**Tools:** Python, NumPy, SciPy, pandas, Matplotlib

*Originally a Flatiron School / Moringa School data science lab, completed and extended with a coverage simulation.*
