# Crash Predictor — Under Count Strategy with Martingale Betting

This is a Streamlit-based crash game prediction tracker using the **Under Count Strategy**.  
It predicts "Above" when the number of multipliers under 2.0 in the last 20 rounds meets a chosen threshold.  
It also tracks balances for three betting strategies:

- **Flat Bet** — fixed amount bet each time "Above" is predicted.  
- **Fixed Bet** — fixed amount only when "Above" is predicted.  
- **Martingale** — doubles bet size after a loss, resets to base amount after a win.

## Features
- Manual entry of multiplier results or upload from CSV.
- Adjustable threshold for triggering "Above" predictions.
- Histor
