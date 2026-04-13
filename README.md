# A/B Test Analysis: E-commerce Website

This project analyzes the results of an A/B test run by an e-commerce website to decide whether to launch a new landing page. It computes group-level conversion rates, explores interactions with country, and runs a simulation-based hypothesis test to determine whether the treatment page converts at a statistically higher rate than the control page.

## Project Structure

- **`analyze_ab_test_results_project.ipynb`**: Main Jupyter Notebook with data loading, descriptive statistics, probability analysis, and the A/B hypothesis test.
- **`ab_data.csv`**: Source dataset with `country`, `group` (control/treatment), and `converted` (0/1) columns for 69,889 users.
- **`Analyze A_B Test Results Presentation.pdf`**: Final presentation deck in PDF format, summarizing the setup, conversion rates, and experiment results.

## Key Analyses

1. **Descriptive Statistics**
   - Total rows, missing-value check, and column data types.
   - Overall conversion rate across all users.
   - Visitor counts and bar chart by country (US, UK, CA).

2. **Probability & Conditional Rates**
   - `P(converted)` — overall conversion probability.
   - `P(converted | group = control)` and `P(converted | group = treatment)`.
   - `P(converted | country)` for US, UK, and CA.
   - Country × group interaction table to check whether treatment lift is consistent across markets.

3. **A/B Hypothesis Test (Simulation-Based)**
   - Null hypothesis: `p_treatment <= p_control`
   - Alternative hypothesis: `p_treatment > p_control`
   - One-sided test at α = 0.05.
   - 500-iteration bootstrap of the null distribution of `p_treatment − p_control`, assuming both groups share the pooled conversion rate.
   - Computes the p-value as the proportion of simulated null differences ≥ the observed difference.
   - Includes histogram of the null distribution and interpretation of the test statistic and p-value.

4. **Conclusion**
   - Observed lift: **+5.01 percentage points** (treatment 15.53% vs. control 10.53%), ~48% relative improvement.
   - Simulation p-value ≈ 0 (0 of 500 null draws exceeded the observed difference).
   - Reject the null hypothesis → launch the treatment page.

## Libraries Used

- **pandas**: Data loading and tabular analysis.
- **numpy**: Random sampling for the null-distribution simulation.
- **matplotlib**: Bar chart and histogram plotting.

## Getting Started

1. Install dependencies:
   - `pip install pandas numpy matplotlib jupyter`
2. Open the notebook:
   - `jupyter notebook analyze_ab_test_results_project.ipynb`
3. Run all cells to reproduce the conversion rates, simulation, and hypothesis test results.

## Presentation

The final slide deck is at the project root:

- `Analyze A_B Test Results Presentation.pdf`

## License

This project is licensed under the MIT License. See `LICENSE` for details.
