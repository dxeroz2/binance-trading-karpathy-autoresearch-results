# Binance Trading Results - Generated via Karpathy AutoResearch Method

This repository contains the results of an automated research process applied to 4 years of Binance trading data.

## Methodology: Karpathy AutoResearch
The experiments were conducted using the **AutoResearch** method, inspired by the concept of iterative, agent-driven scientific discovery. 

### The Research Loop:
1. **Hypothesis Generation**: The system proposes a specific trading strategy modification (e.g., "Add ATR-based volatility filtering to RSI crossovers").
2. **Implementation & Backtesting**: The system automatically modifies the strategy code and executes a backtest against 4 years of historical data.
3. **Evaluation**: Results are logged, capturing key metrics like win rates, PnL, and composite validation scores.
4. **Iterative Refinement**: The system analyzes the results (including crashes or performance degradation) to refine the approach for the next "commit" or iteration.

## Dataset
- **Source**: Binance (Spot/Futures)
- **Duration**: 4 Years of Historical Data
- **Assets**: Primary focus on BTC, ETH, SOL, and XRP.

## Results File (`results.tsv`)
The `results.tsv` file is a comprehensive log of the research journey. Each row represents a distinct experiment:
- **`commit`**: The unique identifier/version of the strategy.
- **`val_score`**: A composite metric evaluating the strategy's robustness.
- **`val_win_rate`**: Percentage of profitable trades.
- **`val_pnl_pct`**: Total Return on Investment during the validation period.
- **`status`**: `keep` (performance improvement) or `discard` (regression).
- **`description`**: Brief summary of the specific change or hypothesis tested.

---
*Disclaimer: These results are for research and educational purposes only. Past performance is not indicative of future results. Trading cryptocurrencies involves significant risk.*
