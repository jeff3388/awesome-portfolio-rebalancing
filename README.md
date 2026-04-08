# Awesome Portfolio Rebalancing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A practical guide to portfolio rebalancing strategies, research on optimal frequency, Python automation tools, and tax-aware rebalancing for individual investors.

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
![Last Updated](https://img.shields.io/badge/Updated-2026--04-green)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

**Why this guide exists**: Every passive investor holding multiple asset classes eventually asks: "When should I rebalance? How far off-target is too far? What's the most tax-efficient way to do it?" The answers depend on your situation, but the research is clear enough to provide strong defaults. This guide consolidates the academic evidence, practical tools, and Python scripts to help you decide.

---

## Table of Contents

- [What Is Rebalancing and Why It Matters](#what-is-rebalancing-and-why-it-matters)
- [Rebalancing Strategies Compared](#rebalancing-strategies-compared)
- [Research: What Does the Evidence Say?](#research-what-does-the-evidence-say)
- [Python Tools & Scripts](#python-tools--scripts)
- [Asset Allocation Models Worth Knowing](#asset-allocation-models-worth-knowing)
- [Tax-Aware Rebalancing Techniques](#tax-aware-rebalancing-techniques)
- [Rebalancing in Different Account Types](#rebalancing-in-different-account-types)
- [Tools, Calculators & Spreadsheets](#tools-calculators--spreadsheets)
- [Common Rebalancing Mistakes](#common-rebalancing-mistakes)
- [Further Reading](#further-reading)

---

## What Is Rebalancing and Why It Matters

**Rebalancing** is the process of restoring a portfolio to its target asset allocation after market movements have caused it to drift.

**Example of drift without rebalancing**:
```
Target:  60% stocks / 40% bonds
Jan 1:   $60,000 stocks + $40,000 bonds = $100,000 ✓
Dec 31:  $80,000 stocks + $41,000 bonds = $121,000
Actual:  66% stocks / 34% bonds → 6% drift from target
```

**Why drift matters**:
- A 60/40 portfolio that drifts to 80/20 has significantly higher volatility and drawdown risk than intended
- Rebalancing systematically enforces "buy low, sell high" by trimming winners and adding to laggards
- Without rebalancing, you're implicitly letting momentum determine your allocation

**What rebalancing does NOT do**:
- It doesn't increase expected returns (empirically it's roughly return-neutral in efficient markets)
- It does reduce volatility and maximum drawdown relative to a never-rebalanced portfolio
- The primary purpose is **risk control**, not return enhancement

---

## Rebalancing Strategies Compared

### Strategy 1: Calendar Rebalancing (Time-Based)

Rebalance on a fixed schedule (monthly, quarterly, annually) regardless of how much the portfolio has drifted.

| Frequency | Pros | Cons |
|-----------|------|------|
| **Annual** | Low transaction costs; simple; usually sufficient | May miss large intra-year drift |
| **Semi-annual** | Good balance of simplicity and responsiveness | More trades than annual |
| **Quarterly** | Catches drift faster | Higher transaction costs; may over-trade |
| **Monthly** | Maximum responsiveness | Significantly higher costs; research shows diminishing returns |

**Research consensus**: Annual rebalancing captures ~95% of the risk reduction benefit of continuous rebalancing, while generating far fewer transactions. This is the most commonly recommended frequency for passive investors.

---

### Strategy 2: Threshold (Tolerance Band) Rebalancing

Rebalance only when an asset class drifts beyond a set tolerance band from its target.

**The 5/25 Rule** (Daryanani, 2008 — widely cited):
- Rebalance if any asset class drifts more than **5 percentage points absolute** from its target, **or** more than **25% relative** to its target — whichever is smaller.

```
Example with 60% stock target:
  Absolute threshold: 60% ± 5% → Rebalance if stocks go above 65% or below 55%
  Relative threshold: 60% × 25% = 15% → Rebalance if stocks go above 75% or below 45%
  Use the SMALLER of the two bands: ±5% absolute wins here

For a 10% bond allocation:
  Absolute: 10% ± 5% → Rebalance if bonds go above 15% or below 5%
  Relative: 10% × 25% = 2.5% → Rebalance if bonds go above 12.5% or below 7.5%
  Use the SMALLER: ±2.5% relative wins here (smaller bands for smaller allocations)
```

**Why threshold often beats calendar**: You only trade when it matters (large drift), not on a fixed schedule that may trigger trades when drift is trivial.

---

### Strategy 3: Hybrid (Calendar + Threshold)

Check the portfolio on a schedule, but only rebalance if drift exceeds a threshold.

**Recommended default** (Vanguard 2019):
- Check quarterly
- Rebalance only if any asset class has drifted ≥5% from target

This captures the simplicity of calendar rebalancing while avoiding unnecessary trades during calm periods.

---

### Strategy 4: Cash Flow Rebalancing (No-Sell Approach)

Instead of selling winners to buy laggards, direct new contributions and dividends into underweight assets.

**Advantages**:
- No capital gains triggered in taxable accounts
- No transaction costs
- Works well during the accumulation phase (regular contributions)

**Limitations**:
- Less effective when portfolio is large relative to contributions
- May not fully correct large drift

---

## Research: What Does the Evidence Say?

### Key Studies

**Vanguard (2019): "Getting back on track: A guide to smart rebalancing"**
- Annual rebalancing with a 5% threshold is optimal for most investors
- More frequent rebalancing (monthly/quarterly) generates more transaction costs without meaningfully improving risk-adjusted returns
- Drift matters more than frequency: a 60/40 portfolio left alone for 20 years would have become approximately 85/15 by 2021

**Daryanani (2008): "Opportunistic Rebalancing: A New Paradigm for Wealth Managers"**
- Introduced the 5/25 rule (5% absolute, 25% relative threshold)
- Found that threshold-based rebalancing outperforms calendar-based in total return by ~0.5%/year in taxable accounts (fewer unnecessary trades = fewer taxable events)

**Bernstein (1996): "The Rebalancing Bonus"**
- Showed that rebalancing uncorrelated assets can provide a small return bonus (the "diversification return")
- This effect is most significant when asset classes have similar expected returns and high volatility

**Kitces (2015): "Does Portfolio Rebalancing Actually Improve Returns?"**
- Comprehensive review finding rebalancing's primary benefit is risk reduction, not return enhancement
- In strong bull markets (like 2010-2021), rebalancing actually reduces returns by trimming equities
- Conclusion: rebalance for risk management, not return chasing

### Empirical Evidence on Rebalancing Frequency

| Frequency | Average Annual Return (1990-2020, 60/40) | Average Annual Std Dev |
|-----------|------------------------------------------|----------------------|
| Never | +8.1% | 11.8% |
| Monthly | +7.6% | 10.1% |
| Quarterly | +7.8% | 10.2% |
| Annually | +7.9% | 10.3% |
| 5% threshold | +8.0% | 10.0% |

*Source: Vanguard (approximate figures, illustrative). Actual results vary by time period and portfolio.*

**Key takeaway**: Rebalancing doesn't add return — it reduces risk. The return differences between frequencies are small; the cost differences are not.

---

## Python Tools & Scripts

### Script 1: Portfolio Drift Calculator

```python
import pandas as pd
import yfinance as yf

def calculate_portfolio_drift(
    holdings: dict,   # {ticker: shares}
    targets: dict,    # {ticker: target_weight (0-1)}
    threshold_pct: float = 5.0,   # Absolute threshold to flag
) -> pd.DataFrame:
    """
    Calculate current portfolio weights and drift from target allocation.

    Args:
        holdings: {ticker: number_of_shares}
        targets: {ticker: target_weight as decimal (e.g. 0.60 for 60%)}
        threshold_pct: Flag assets that have drifted more than this %

    Returns:
        DataFrame with current weights, targets, drift, and rebalancing recommendation
    """
    # Fetch current prices
    tickers = list(holdings.keys())
    prices = {}
    for ticker in tickers:
        try:
            prices[ticker] = yf.Ticker(ticker).fast_info['lastPrice']
        except:
            print(f"Warning: Could not fetch price for {ticker}")
            prices[ticker] = 0.0

    # Calculate market values
    market_values = {t: holdings[t] * prices[t] for t in tickers}
    total_value = sum(market_values.values())
    current_weights = {t: market_values[t] / total_value for t in tickers}

    rows = []
    for ticker in tickers:
        current_w = current_weights.get(ticker, 0)
        target_w = targets.get(ticker, 0)
        drift = (current_w - target_w) * 100  # in percentage points

        # Calculate dollar amount to rebalance
        target_value = total_value * target_w
        current_value = market_values[ticker]
        rebal_amount = target_value - current_value

        rows.append({
            'Ticker': ticker,
            'Shares': holdings[ticker],
            'Price': f"${prices[ticker]:.2f}",
            'Market Value': f"${current_value:,.0f}",
            'Current Weight': f"{current_w:.1%}",
            'Target Weight': f"{target_w:.1%}",
            'Drift (pp)': f"{drift:+.1f}%",
            'Action Needed': f"{'BUY' if rebal_amount > 0 else 'SELL'} ${abs(rebal_amount):,.0f}",
            'Flag': '⚠️ REBALANCE' if abs(drift) >= threshold_pct else '✅ On track',
        })

    df = pd.DataFrame(rows)
    total_row = {
        'Ticker': 'TOTAL',
        'Market Value': f"${total_value:,.0f}",
        'Current Weight': '100.0%',
        'Target Weight': '100.0%',
    }
    print(f"\nPortfolio Total: ${total_value:,.0f}")
    print(f"Rebalancing Threshold: ±{threshold_pct}%\n")
    return df


# Example: Three-fund portfolio
holdings = {
    'VTI':  500,   # US Total Market
    'VXUS': 300,   # International
    'BND':  400,   # US Total Bond
}

targets = {
    'VTI':  0.60,   # 60% US stocks
    'VXUS': 0.20,   # 20% International
    'BND':  0.20,   # 20% Bonds
}

drift_report = calculate_portfolio_drift(holdings, targets, threshold_pct=5.0)
print(drift_report.to_string(index=False))
```

---

### Script 2: Rebalancing Trade Calculator

```python
import pandas as pd
import math

def calculate_rebalancing_trades(
    current_values: dict,     # {ticker: current_dollar_value}
    targets: dict,            # {ticker: target_weight}
    new_contribution: float = 0.0,  # Optional: new cash to invest
    min_trade_size: float = 50.0,   # Ignore trades smaller than this
) -> pd.DataFrame:
    """
    Calculate the exact trades needed to rebalance to target weights.
    Uses contribution-first approach to minimize selling (and taxes).
    """
    total_value = sum(current_values.values()) + new_contribution

    trades = []
    for ticker, target_w in targets.items():
        current_val = current_values.get(ticker, 0)
        target_val = total_value * target_w
        delta = target_val - current_val

        if abs(delta) >= min_trade_size:
            trades.append({
                'Ticker': ticker,
                'Current Value': f"${current_val:,.0f}",
                'Target Value': f"${target_val:,.0f}",
                'Trade Amount': f"${delta:+,.0f}",
                'Action': 'BUY' if delta > 0 else 'SELL',
                'Priority': 'New Cash' if delta > 0 and new_contribution > 0 else 'Rebalance'
            })

    df = pd.DataFrame(trades)
    sells = df[df['Action'] == 'SELL']['Trade Amount'].str.replace('[$,+]', '', regex=True).astype(float).sum()
    buys = df[df['Action'] == 'BUY']['Trade Amount'].str.replace('[$,+]', '', regex=True).astype(float).sum()
    print(f"Total sells: ${abs(sells):,.0f} | Total buys: ${buys:,.0f}")
    print(f"New contribution applied: ${new_contribution:,.0f}")
    return df


# Example: Rebalance using new contribution first (avoids taxable sells)
current = {'VTI': 65000, 'VXUS': 18000, 'BND': 17000}
targets = {'VTI': 0.60, 'VXUS': 0.20, 'BND': 0.20}

trades = calculate_rebalancing_trades(current, targets, new_contribution=5000)
print(trades.to_string(index=False))
```

---

### Script 3: Historical Rebalancing Backtest

```python
import pandas as pd
import numpy as np
import yfinance as yf

def backtest_rebalancing(
    tickers: list,
    weights: list,
    start: str,
    end: str,
    initial_cash: float = 100_000,
    rebalance_frequency: str = 'QE',    # 'ME'=monthly, 'QE'=quarterly, 'YE'=annual
    threshold_pct: float = None,        # Set to a number (e.g. 5.0) for threshold-based
) -> dict:
    """
    Backtest buy-and-hold vs. periodic rebalancing.

    Returns metrics for both strategies for comparison.
    """
    # Download price data
    raw = yf.download(tickers, start=start, end=end, auto_adjust=True)['Close']
    raw = raw.dropna()

    # Normalize to returns
    returns = raw.pct_change().dropna()

    # --- Strategy 1: Never rebalance (buy and hold) ---
    init_weights = np.array(weights)
    bh_values = (1 + returns).cumprod() * (init_weights * initial_cash)
    bh_total = bh_values.sum(axis=1)

    # --- Strategy 2: Periodic rebalancing ---
    portfolio_value = initial_cash
    shares = {t: (initial_cash * w) / raw.iloc[0][t] for t, w in zip(tickers, weights)}

    portfolio_values = []
    rebalance_dates = pd.date_range(start=raw.index[0], end=raw.index[-1], freq=rebalance_frequency)
    rebalance_count = 0

    for date in raw.index:
        prices_today = raw.loc[date]
        current_values = {t: shares[t] * prices_today[t] for t in tickers}
        total = sum(current_values.values())

        should_rebalance = date in rebalance_dates
        if threshold_pct:
            current_weights = {t: v / total for t, v in current_values.items()}
            drift = max(abs(current_weights[t] - w) for t, w in zip(tickers, weights))
            should_rebalance = drift >= (threshold_pct / 100)

        if should_rebalance and date != raw.index[0]:
            for t, w in zip(tickers, weights):
                shares[t] = (total * w) / prices_today[t]
            rebalance_count += 1

        portfolio_values.append(total)

    rebal_series = pd.Series(portfolio_values, index=raw.index)

    def compute_stats(series, name):
        daily_ret = series.pct_change().dropna()
        total_ret = (series.iloc[-1] / series.iloc[0]) - 1
        years = len(series) / 252
        cagr = (1 + total_ret) ** (1 / years) - 1
        sharpe = (daily_ret.mean() / daily_ret.std()) * np.sqrt(252)
        rolling_max = series.cummax()
        max_dd = ((series / rolling_max) - 1).min()
        return {
            'Strategy': name,
            'Final Value': f"${series.iloc[-1]:,.0f}",
            'CAGR': f"{cagr:.2%}",
            'Sharpe Ratio': f"{sharpe:.2f}",
            'Max Drawdown': f"{max_dd:.2%}",
        }

    bh_stats = compute_stats(bh_total, 'Buy & Hold (No Rebalance)')
    rb_stats = compute_stats(rebal_series, f'Rebalanced ({rebalance_frequency})')
    rb_stats['Rebalance Events'] = rebalance_count

    return pd.DataFrame([bh_stats, rb_stats])


# Example: 60/40 portfolio 2010-2024, quarterly rebalancing
results = backtest_rebalancing(
    tickers=['VTI', 'BND'],
    weights=[0.60, 0.40],
    start='2010-01-01',
    end='2024-12-31',
    rebalance_frequency='QE'
)
print(results.to_string(index=False))
```

---

## Asset Allocation Models Worth Knowing

These are widely cited starting points — not recommendations. Your allocation should match your time horizon, risk tolerance, and financial situation.

### Three-Fund Portfolio (Bogleheads Classic)

```
US Total Market ETF      VTI / SCHB / ITOT     — Your age as bonds, rest 50/50 US/Intl
International ETF        VXUS / IXUS
US Total Bond Market     BND / AGG

Example at age 35: 55% VTI, 25% VXUS, 20% BND
```

### All Weather Portfolio (Ray Dalio)

```
30% Stocks    (VTI or SPY)
40% Long Bonds (TLT)
15% Intermediate Bonds (IEF)
7.5% Gold (GLD or IAU)
7.5% Commodities (DJP or PDBC)
```

### Permanent Portfolio (Harry Browne)

```
25% Stocks    (VTI)
25% Long Bonds (TLT)
25% Cash/Short-Term (SHV or T-bills)
25% Gold      (GLD or IAU)
```

### Simple Risk Parity (Equal Volatility)

Rather than equal weight by dollar, allocate so each asset contributes equally to portfolio volatility:

```python
import numpy as np

def risk_parity_weights(returns: pd.DataFrame, lookback_days: int = 252) -> dict:
    """Calculate risk parity (inverse volatility) weights."""
    recent = returns.tail(lookback_days)
    vols = recent.std() * np.sqrt(252)
    inv_vols = 1 / vols
    weights = inv_vols / inv_vols.sum()
    return weights.to_dict()
```

---

## Tax-Aware Rebalancing Techniques

Rebalancing in taxable accounts triggers capital gains. These techniques minimize the tax impact:

### Technique 1: Contribution-First Rebalancing

Before selling anything, direct new contributions to underweight assets. Only sell if contributions are insufficient.

```
Target: 60% VTI / 40% BND
Current: 65% VTI / 35% BND (overweight stocks by 5%)
New contribution: $5,000

Step 1: Put entire $5,000 into BND (underweight)
Step 2: Check if still off-target after contribution
Step 3: Only sell VTI if still significantly overweight

Result: Zero taxable sales in many rebalancing events
```

### Technique 2: Dividend Reinvestment Direction

Redirect dividends from overweight assets to underweight assets rather than auto-reinvesting in the same fund.

### Technique 3: Asset Location Rebalancing

Keep tax-inefficient assets (bonds, REITs, high-turnover funds) in tax-advantaged accounts. Rebalance primarily within those accounts where trades have no tax consequence.

```
Taxable account:   VTI (tax-efficient, low dividends)
IRA/401k:          BND, REITs (tax-inefficient, high income)

→ When bonds are underweight, buy BND inside the IRA (no tax impact)
→ Avoid selling VTI in taxable unless absolutely necessary
```

### Technique 4: Tax-Loss Harvesting Combined

If rebalancing requires selling an overweight position at a loss, pair it with tax-loss harvesting. Buy a similar (but not substantially identical) fund immediately.

See [awesome-tax-loss-harvesting](../awesome-tax-loss-harvesting/README.md) for detailed guidance.

---

## Rebalancing in Different Account Types

| Account Type | Rebalancing Tax Impact | Recommended Approach |
|-------------|----------------------|---------------------|
| 401(k) / 403(b) | None (pre-tax, deferred) | Rebalance freely; use for overweight trimming |
| Traditional IRA | None until withdrawal | Rebalance freely |
| Roth IRA | None | Rebalance freely |
| HSA | None for qualified expenses | Treat as long-term account; rebalance freely |
| Taxable brokerage | Capital gains triggered on sales | Use contribution-first; minimize sells |

**Strategic approach**: When your portfolio needs rebalancing, execute trades in tax-advantaged accounts first. Only resort to taxable account sells as a last step.

---

## Tools, Calculators & Spreadsheets

### Free Online Calculators

**[Portfoliovisualizer.com](https://www.portfoliovisualizer.com/)**
- Backtest rebalancing strategies with historical data
- No login required for basic backtests
- Compare rebalancing frequencies, thresholds, and asset allocations

**[Testfolio](https://testfol.io/)**
- Lightweight portfolio backtester with rebalancing support

**[Lazy Portfolio ETF](https://www.lazyportfolioetf.com/)**
- Pre-built lazy portfolio comparisons with historical performance

### Spreadsheet Templates

**Bogleheads Forum — Investment Policy Statement and Rebalancing Template**
- Search: "Bogleheads rebalancing spreadsheet" — community-maintained Google Sheets templates

### Python Libraries

| Library | Purpose | Install |
|---------|---------|---------|
| `bt` | Portfolio-level backtesting with rebalancing | `pip install bt` |
| `vectorbt` | Vectorized rebalancing simulation | `pip install vectorbt` |
| `riskfolio-lib` | Risk-based portfolio optimization | `pip install riskfolio-lib` |
| `pyportfolioopt` | Portfolio optimization (mean-variance, risk parity) | `pip install pyportfolioopt` |

```python
# pyportfolioopt: Calculate efficient frontier weights
from pypfopt import EfficientFrontier, risk_models, expected_returns
import yfinance as yf

tickers = ['VTI', 'VXUS', 'BND', 'GLD']
prices = yf.download(tickers, start='2015-01-01', end='2024-01-01',
                     auto_adjust=True)['Close']

mu = expected_returns.mean_historical_return(prices)
S = risk_models.sample_cov(prices)

ef = EfficientFrontier(mu, S)
weights = ef.max_sharpe()   # Maximize Sharpe ratio
cleaned_weights = ef.clean_weights()
print(cleaned_weights)
ef.portfolio_performance(verbose=True)
```

---

## Common Rebalancing Mistakes

1. **Rebalancing too frequently in taxable accounts** — Monthly rebalancing generates excessive capital gains. Quarterly or annual + threshold is almost always better.

2. **Setting too tight a threshold** — A 1% tolerance band means you're always trading. Research supports 5% as a reasonable minimum.

3. **Ignoring contribution-first approach** — Most investors in accumulation phase can rebalance primarily through new contributions, avoiding sales entirely.

4. **Rebalancing individual stocks as if they were asset classes** — The volatility of single stocks is so high that threshold-based rebalancing becomes meaningless. Apply these strategies to asset class ETFs.

5. **Not accounting for transaction costs** — At $0 commission, trading is nearly free for ETFs. But bid-ask spreads still exist, and for less liquid ETFs, they matter.

6. **Rebalancing without an Investment Policy Statement (IPS)** — If you don't write down your target allocation and rebalancing rules in advance, you'll make emotional decisions during market stress. Write it down before you need it.

7. **Chasing performance through rebalancing** — If you find yourself changing your target allocation in response to market conditions ("I should be 80% stocks, markets are going up!"), you're market-timing, not rebalancing.

---

## Further Reading

- **Vanguard (2019)**: "Getting back on track: A guide to smart rebalancing" — comprehensive empirical analysis
- **Daryanani (2008)**: "Opportunistic Rebalancing: A New Paradigm for Wealth Managers" — Journal of Financial Planning — introduces the 5/25 rule
- **Bernstein (1996)**: "The Rebalancing Bonus" — efficient frontier rebalancing return benefit
- **Kitces (2015)**: "Does Portfolio Rebalancing Actually Improve Returns?" — honest review of the evidence
- **Bogleheads Wiki**: [Rebalancing](https://www.bogleheads.org/wiki/Rebalancing) — community-curated reference
- **Swensen (2000)**: *Pioneering Portfolio Management* — institutional asset allocation and rebalancing philosophy

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Particularly welcome:
- Scripts for specific broker CSV formats (Fidelity, Schwab, Vanguard)
- Research citations that update or contradict the evidence presented here
- Non-US portfolio rebalancing considerations

---

## License

[CC0 1.0 Universal](LICENSE) — Public domain.
