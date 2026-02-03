[2:00 pm, 03/02/2026] Nani Razz: # Trader Behavior & Market Sentiment Analysis

## Objective
Bitcoin Fear & Greed sentiment మరియు Hyperliquid historical trades ఆధారంగా
trader performance ఎలా మారుతుందో విశ్లేషించడం.

## What I did
- Trades timestamp ని daily Date కి normalize చేశాను
- Sentiment data తో left join చేశాను
- Daily metrics: win rate, total PnL, avg leverage, volume compute చేశాను
- Whale vs Retail segmentation చేశాను
- Correlation + visualizations చేశాను
- Contrarian traders identify చేశాను

## How to Run
```bash
python -m venv venv
venv\Scripts\activate
pip install pandas numpy matplotlib seaborn scipy jupyter
jupyter notebook
[2:02 pm, 03/02/2026] Nani Razz: # Trader Behavior & Market Sentiment Analysis

## Objective
To analyze how Bitcoin Fear & Greed sentiment influences trader behavior and performance
using Hyperliquid historical trading data.

## What I Did
- Normalized trade timestamps to daily dates
- Performed a left join between trader data and daily sentiment data
- Engineered daily trader metrics such as win rate, total PnL, average leverage, and trading volume
- Segmented traders into Whale vs Retail cohorts based on traded volume
- Conducted correlation analysis and created visualizations
- Identified contrarian traders who outperform during Fear phases

## How to Run

```bash
# Create a virtual environment
python -m venv venv

# Activate the virtual environment (Windows)
venv\Scripts\activate

# Install required libraries
pip install pandas numpy matplotlib seaborn scipy jupyter

# Launch Jupyter Notebook
jupyter notebook