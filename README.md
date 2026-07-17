# Bitcoin Sentiment vs Trader Performance Analysis

Analysis exploring the relationship between Bitcoin market sentiment (Fear & Greed Index) 
and trader performance using historical trading data from Hyperliquid.

## Objective
Explore how trader behavior and performance (PnL, win rate, position sizing, long/short bias) 
relate to market sentiment, and derive insights for smarter trading strategies.

## Datasets
1. **Bitcoin Fear & Greed Index** — daily sentiment classification (Extreme Fear to Extreme Greed)
2. **Historical Trader Data (Hyperliquid)** — trade-level data including account, coin, price, size, side, closed PnL, fees

## Key Findings
- **Extreme Greed** periods show the highest average PnL and win rate.
- **Extreme Fear** periods show the weakest average PnL despite high trading volume — suggesting overtrading/emotional decisions.
- Traders skew **long (~65%)** during Fear (contrarian dip-buying), becoming more balanced/short-biased (~45% long) during Greed.
- Raw sentiment score has **weak linear correlation (-0.08)** with daily aggregate PnL — sentiment alone isn't a standalone predictive signal.
- **Top-performing traders** are more selective and nearly 2x more profitable per trade during Greed than Fear, favoring quality over quantity.

## Files
- `bitcoin_sentiment_trader_analysis.ipynb` — full analysis notebook (data cleaning, merging, EDA, visualizations, insights)
