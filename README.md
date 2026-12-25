
# EMA.DNA
### EMA Structure Scanner

**Discover stocks with strong EMA alignment.**

EMA.DNA is a stock market scanner that identifies and ranks stocks based on their Exponential Moving Average (EMA) structure. It evaluates the relationship between price and multiple EMAs to identify stocks displaying consistent bullish technical structures.

**Live Application:** https://jit-d.github.io/ema.dna/

---

## Overview

EMA.DNA analyses stocks using four key Exponential Moving Averages to identify bullish price structures and measure their consistency through a Structure Score.

The scanner evaluates the alignment of the current stock price with EMA 20, EMA 50, EMA 100 and EMA 200, helping users identify stocks with stronger technical structures.

## Features

| Feature | Description |
|---|---|
| EMA Analysis | Tracks EMA 20, 50, 100 and 200 |
| Structure Score | Rates EMA structure from 0–100 |
| Stock Ranking | Ranks stocks based on structure strength |
| Price Analysis | Displays the latest available stock price |
| Daily Change | Shows daily percentage price movement |
| High / Low | Displays recent trading range |
| Market Overview | Provides summary statistics of scanned stocks |
| Stock Search | Find individual stocks using their symbols |
| Data Export | Provides analysis results in JSON and CSV formats |

## How It Works

EMA.DNA evaluates the relationship between a stock's current closing price and its four EMAs.

### Ideal Bullish Structure

The scanner looks for the following arrangement:

```text
Current Price
      |
    EMA 20
      |
    EMA 50
      |
    EMA 100
      |
    EMA 200
```

When the required bullish alignment is satisfied, the scanner evaluates the gaps between consecutive values to calculate the Structure Score.

A more consistent EMA structure receives a higher score.

### Structure Score

The Structure Score ranges from 0 to 100.

| Score | Interpretation |
|---|---|
| 80–100 | Strong structure |
| 60–79 | Moderate structure |
| 40–59 | Developing structure |
| 1–39 | Weak structure |
| 0 | Bullish alignment not satisfied |

A higher score indicates greater consistency in the bullish EMA structure. It does not represent the probability of a stock moving higher.

## How to Use

1. Visit [EMA.DNA](https://jit-d.github.io/ema.dna/).
2. Explore the available stock analysis.
3. Search for a particular stock using its symbol.
4. Review its current price and daily percentage change.
5. Examine EMA 20, EMA 50, EMA 100 and EMA 200.
6. Compare Structure Scores to identify stocks with stronger EMA alignment.

## EMA Indicators

| Indicator | Description |
|---|---|
| EMA 20 | Short-term price trend |
| EMA 50 | Intermediate price trend |
| EMA 100 | Medium-to-long-term price trend |
| EMA 200 | Long-term price trend |

## Market Overview

EMA.DNA also provides an overview of the scanned stocks, including:

- Total processed stocks.
- Average Structure Score.
- Bullish stock count.
- Bearish stock count.
- High-scoring stock count.

## Disclaimer

EMA.DNA is a technical analysis and research tool intended for educational and informational purposes.

Its scores are based on historical price data and EMA calculations. They are not guaranteed trading signals or investment recommendations.

Always conduct independent research before making investment decisions.
