# Multi-Asset Portfolio Stress Testing & Macro Risk Analysis

A quantitative finance research project examining the resilience of multi-asset portfolios across historical macroeconomic stress regimes. The study compares static and dynamic asset allocation strategies through rolling volatility, cross-asset correlations, maximum drawdown, Historical Value at Risk (VaR), and Expected Shortfall (ES).

---
## Key Findings

- Over a common evaluation window (Dec 2020 – Apr 2026), expanding the asset universe raised annualized returns from 9.18% to 13.79%, while maximum drawdown worsened from -22.63% to -29.03%.
- Dynamic inverse-volatility allocation (weights lagged by one trading day) reduced maximum drawdown by 3.10 percentage points and 95% Expected Shortfall from -2.04% to -1.78% relative to the extended fixed portfolio, with a similar annualized return (13.39% vs. 13.79%) and lower volatility (12.94% vs. 14.59%).
- The 2022 monetary tightening cycle weakened stock-bond diversification: the baseline portfolio returned -16.76% with a maximum drawdown of -21.86%.
- Historical Expected Shortfall provided complementary insights into the severity of tail losses beyond VaR.

---

## Research Motivation

During my participation in the WorldQuant BRAIN International Quant Championship (IQC) 2026, Stage 02, I developed quantitative alpha signals using corporate fundamental data and statistical transformations.

This experience motivated me to explore a complementary question: how do investment strategies behave under changing macroeconomic conditions, particularly when historical diversification relationships weaken?

To investigate this question, I independently developed a Python-based multi-asset portfolio stress-testing framework. The project evaluates portfolio performance during historical liquidity shocks and inflationary regimes, combining conventional performance metrics with rolling risk diagnostics, Historical Value at Risk (VaR), and Expected Shortfall (ES).

The objective is to connect quantitative investment research with portfolio risk management and examine the trade-offs between return enhancement, diversification, and downside risk.

---

## Research Objectives
- Construct and evaluate diversified multi-asset portfolios using historical market data.
- Quantify portfolio downside risk across contrasting macroeconomic stress regimes, including the COVID-19 liquidity shock and the 2022 monetary tightening cycle.
- Examine how time-varying cross-asset correlations affect the diversification benefits of static asset allocation.
- Evaluate whether dynamic inverse-volatility allocation can mitigate portfolio drawdowns and historical tail losses.
  
---

## Portfolio Architecture
To mitigate look-ahead bias, portfolio weights are lagged by one trading day before being applied to realized returns.
The framework compares three portfolio allocation strategies:
1. **Baseline Portfolio (3 Assets):** Tactical asset mix focused on core diversification.
   - Equities (Growth): SPY (S&P 500 ETF) — 40%
   - Alternatives (Inflation Hedge): GLD (SPDR Gold Shares) — 30%
   - Fixed Income (Defensive): TLT (iShares 20+ Year Treasury Bond ETF) — 30%
2. **Extended Fixed Portfolio (5 Assets):** Expanded universe to capture idiosyncratic growth and industrial commodities.
   - SPY (30%) / PLTR (10%) / GLD (20%) / SLV (10%) / TLT (30%)
3. **Dynamic Inverse-Volatility Portfolio (5 Assets):** Portfolio weights are adjusted using the inverse of each asset’s trailing 60-day realized volatility, such that lower-volatility assets receive larger allocations and higher-volatility assets receive smaller allocations ($\omega_{i,t} \propto 1/\sigma_{i,t-1}$).

Fixed-weight portfolios are rebalanced to their target weights daily (constant-mix assumption).

---

## Methodology & Core Metrics

1. **Annualized Geometric Return (CAGR):** Measures compounded portfolio growth on an annualized basis, assuming 252 trading days per year.

2. **Annualized Volatility:** Measures the standard deviation of daily portfolio returns, annualized using the square-root-of-time rule.

3. **Maximum Drawdown (MDD):** Measures the largest peak-to-trough decline in cumulative portfolio value over the observation period.

4. **95% Historical Value at Risk (VaR):** Estimates the fifth percentile of the empirical daily return distribution.

5. **95% Historical Expected Shortfall (ES):** Estimates the average daily return in the lower 5% tail of the empirical return distribution.

6. **Rolling Correlation:** Evaluates time-varying relationships between asset returns using a 60-trading-day rolling window.

7. **Rolling Volatility:** Measures changes in realized risk using a 60-trading-day rolling window.

VaR, ES, and maximum drawdown are reported using a negative-return convention. More negative values indicate greater downside risk.

The historical 95% ES used in this project is intended for comparative portfolio analysis and should not be interpreted as a full Basel regulatory capital measure.

---

## Comprehensive Empirical Results

### 1. Macro Regime Breakdown Summary (Baseline Portfolio)
The table below highlights how the core 3-asset portfolio reacted across distinct historical stress environments. For short stress windows, the period return is reported instead of an annualized return.

| Metric | Total Period (2020.01 - 2026.04) | COVID-19 Shock (2020.02 - 2020.04) | Inflation Shock (2022.01 - 2022.12) |
| :--- | :---: | :---: | :---: |
| **Period Return** | 93.30% | 4.00% | -16.76% |
| **Annualized Return** | 11.02% | - | - |
| **Annualized Volatility** | 11.63% | 24.43% | 14.10% |
| **Maximum Drawdown (MDD)** | -22.63% | -14.41% | -21.86% |
| **95% Daily VaR** | -1.12% | -2.75% | -1.35% |
| **95% Daily Expected Shortfall (ES)** | -1.68% | -3.77% | -1.78% |

*Standalone Asset Vulnerability (Full-Period MDD reference):* SPY: **-33.72%** | GLD: **-22.00%** | TLT: **-48.35%**

### 2. Comparative Portfolio Performance
All three strategies are evaluated over the same window (**2020-12-29 to 2026-04-30**, 1,340 trading days). The window starts after PLTR's listing (September 2020), the 60-day volatility estimation period and the one-day weight lag.

| Portfolio Architecture | Annualized Return | Annualized Volatility | Return / Volatility | Maximum Drawdown (MDD) | 95% Daily VaR | 95% Daily ES |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Baseline (3 Assets)** | 9.18% | 11.00% | 0.83 | -22.63% | -1.08% | -1.52% |
| **Extended Fixed (5 Assets)** | 13.79% | 14.59% | 0.95 | -29.03% | -1.43% | -2.04% |
| **Dynamic Inverse-Volatility (5 Assets)** | **13.39%** | **12.94%** | **1.03** | **-25.93%** | **-1.27%** | **-1.78%** |

---

## Empirical Findings and Risk Diagnostics

### 1. The Asset Universe Expansion Trade-off
Adding concentrated exposure to the high-volatility growth stock **PLTR** and the industrial precious-metal ETF **SLV** increased the portfolio’s annualized return by **4.61 percentage points** relative to the baseline over the common evaluation window (from 9.18% to 13.79%). However, this higher return was accompanied by materially greater downside risk: Maximum Drawdown deteriorated from **-22.63% to -29.03%**, while 95% Expected Shortfall became more negative, moving from -1.52% to -2.04%, indicating greater tail-loss severity. The result illustrates the return–risk trade-off created by adding concentrated satellite exposures to an otherwise diversified portfolio.

### 2. Dynamic Tail-Risk Mitigation via Inverse-Volatility Allocation
Transitioning from a static asset mix to a dynamic inverse-volatility allocation reduced the influence of assets experiencing elevated realized volatility. Relative to the Extended Fixed Portfolio, the strategy improved Maximum Drawdown by **3.10 percentage points**, from **-29.03% to -25.93%**, and improved 95% Expected Shortfall from **-2.04% to -1.78%**, indicating a reduction in tail-loss severity. Annualized volatility fell from 14.59% to 12.94% while the annualized return remained similar (13.39% vs. 13.79%), giving the highest return-to-volatility ratio of the three strategies (1.03). These results indicate partial tail-risk mitigation over the observed sample, although the strategy did not eliminate drawdown risk and should not be interpreted as evidence of universal outperformance.

### 3. Portfolio Diversification during the COVID-19 Shock
During the COVID-19 liquidity shock, SPY experienced a drawdown of more than 33%. Within the selected stress window, the inclusion of long-duration Treasuries and gold limited the baseline portfolio’s drawdown to **-14.41%**, and the portfolio ended the window with a period return of **+4.00%**, despite annualized volatility rising to **24.43%**. The result is consistent with the diversification benefit observed when equity returns diverged from defensive asset returns during parts of the crisis period.

### 4. Changing Stock–Bond Correlations in 2022
The asset allocation framework faced its most critical vulnerability during the 2022 monetary tightening cycle. The **60-day rolling correlation** analysis showed that the relationship between SPY and TLT was time-varying. During parts of the sample, the correlation was materially negative, reaching approximately **-0.4 to -0.6**, whereas it moved toward positive territory and reached approximately **+0.3** during the 2022 tightening regime. As equities and long-duration bonds declined concurrently during the tightening cycle, the diversification benefit of the baseline allocation weakened. The portfolio recorded a **2022 period return of -16.76%** and a **Maximum Drawdown of -21.86%**, illustrating the vulnerability of static stock-bond diversification when inflation and interest-rate shocks affect both asset classes simultaneously.

### 5. Time-Varying Risk and Volatility Dynamics
The **60-day rolling volatility** analysis illustrates that realized portfolio risk varied substantially over time rather than remaining constant throughout the sample. The historical returns show distinct risk patterns: short-lived, explosive spikes during sudden liquidity events (2020) versus persistent, elevated risk plateaus during fundamental macroeconomic regime shifts (2022). This illustrates why Expected Shortfall can provide additional information beyond VaR by capturing the average severity of losses once the VaR threshold has been exceeded. The result is conceptually consistent with the broader regulatory shift from VaR toward Expected Shortfall in the Basel market-risk framework, although this project uses a simplified 95% historical implementation rather than the full regulatory specification.

---

## Technologies and Data

- **Programming Language:** Python
- **Research Environment:** Jupyter Notebook
- **Market Data:** Yahoo Finance (accessed via `yfinance`)
- **Data Analysis:** `pandas`, `numpy`
- **Visualization:** `matplotlib`

## Repository Structure

- `Project_01_Stress_Testing.ipynb` — Portfolio construction, historical backtesting, rolling risk diagnostics, and tail-risk estimation.
- `images/` — Visualizations and empirical results.
- `README.md` — Research objectives, methodology, findings, and limitations.

---
## Visualizations

### 1. Individual Asset Performance and Drawdowns

![SPY Stock Price](./images/no1.SPY_stock_price.png)
![Cumulative Returns Comparison](./images/no2.cumulative_returns_comparison.png)
![Drawdown Comparison](./images/no3.drawdown_comparison.png)

### 2. Stock–Bond Correlation Dynamics

![Rolling Correlation](./images/no5.correlation_breakdown.png)

### 3. Portfolio Risk Dynamics

![Rolling Portfolio Volatility](./images/no6.portfolio_risk_dynamics.png)

### 4. Static vs Dynamic Inverse-Volatility Allocation

![Static vs Dynamic Inverse-Volatility Allocation](./images/no8.static_vs_dynamic_inverse_vol.png)

---
## Limitations

- The historical sample covers a limited number of macroeconomic regimes and may not represent the full range of market conditions.
- Asset selection and portfolio weights may be subject to ex-post selection bias.
- Differences in asset listing dates and data availability may affect portfolio comparability.
- Historical VaR and Expected Shortfall are sensitive to sample size and may be unstable over short stress windows.
- The dynamic allocation strategy uses inverse volatility rather than full covariance-based risk-parity optimization.
- Results may be sensitive to the volatility lookback window, asset universe, and rebalancing frequency.
- The backtest assumes frictionless execution and does not explicitly incorporate transaction costs, taxes, or market impact.
- Historical performance does not guarantee comparable results under future market conditions.
- Revision note: an earlier version applied same-day portfolio weights and compared strategies over different sample periods. This version lags weights by one trading day and evaluates all strategies over a common window.

---

## Reproducibility

### Installation

```bash
pip install pandas numpy matplotlib yfinance jupyter
```

### Running the Analysis

1. Open `Project_01_Stress_Testing.ipynb` in Jupyter Notebook.
2. Install the required Python libraries.
3. Run the notebook cells sequentially.
4. Review the portfolio performance metrics and risk visualizations.

Results may vary depending on the data retrieval date and historical price adjustments. Figures are saved to `images/`, and the final cell prints the result tables in Markdown.

