# Contributing to Awesome Portfolio Rebalancing

## What We Accept

**Most valuable**:
- New research citations that confirm, extend, or challenge existing evidence (with links to original papers or abstracts)
- Python script contributions — especially broker-specific CSV parsers (Fidelity, Schwab, Vanguard, Interactive Brokers)
- Non-US portfolio rebalancing considerations (UK ISA, Canadian RRSP/TFSA, Australian superannuation)
- Corrections to empirical data in the comparison tables (cite your source)
- New asset allocation models used by credible researchers or institutions

**Also welcome**:
- Improved code examples with better error handling or type hints
- New entries in the Tools section for actively maintained libraries

## What We Do Not Accept

- Specific investment recommendations ("you should be X% stocks")
- Marketing content for paid tools or advisors
- Allocation models without credible sources (academic paper, institutional research, or well-known practitioner)
- Research that is not peer-reviewed or from a recognized institution, presented as settled fact
- Code that requires paid API keys to run (unless clearly labeled)

## Research Citation Standard

When adding a research paper or study:
- Link to the original source (not a blog summarizing it)
- Include author(s), year, publication
- Summarize the key finding in one sentence
- Note any significant caveats or limitations

Format:
```
**Author(s) (Year)**: "Title" — *Journal/Source*
Summary: One sentence. Link: [URL]
```

## Code Contribution Standard

All Python scripts must:
- Run with Python 3.10+ and current versions of pandas, numpy, yfinance
- Include a docstring explaining inputs, outputs, and assumptions
- Not assume any broker-specific API (use generic CSV input or yfinance for prices)
- Be tested before submission

Preferred: Include a `requirements.txt` or version comment at the top of scripts that are sensitive to library versions.

## Backtesting Results

If you submit backtest comparisons:
- State the time period clearly
- State what data source was used
- Disclose if results include or exclude dividends/splits
- Note transaction costs assumptions
- Do not present past results as predictive of future performance

## Pull Request Process

1. Fork and create a branch with a descriptive name
2. For research additions, paste the key finding in the PR description
3. For code additions, paste example output in the PR description
4. Reference any issues your PR addresses

## Non-US Contributions

Portfolio rebalancing rules and tax implications vary significantly by country. Non-US contributions are welcome and should:
- Clearly label which country/jurisdiction they apply to
- Note the regulatory context (e.g., "UK ISA accounts have no capital gains tax on rebalancing")
- Be verified by someone with knowledge of that jurisdiction's rules
