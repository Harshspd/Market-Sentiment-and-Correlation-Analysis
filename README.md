colab link https://colab.research.google.com/drive/1nJw8B2lN6VV4wNMITKPqKinv9x0HBO4c?usp=sharing

**Project Overview**
This repository explores the statistical relationship between market sentiment and trader profitability. By integrating over 200,000 historical trade records with daily Fear & Greed Index data, this analysis isolates specific emotional market states to determine where the highest "alpha" lies. The goal is to move beyond anecdotal evidence and use data to drive risk management decisions.

**Key Objectives**

- **Data Integration:** Merging high-frequency trade logs with daily sentiment metrics to create a unified time-series dataset.
- **Performance Profiling:** Calculating Win Rate, PnL, and Volume across distinct sentiment zones (Extreme Fear, Fear, Neutral, Greed, Extreme Greed).
- **Strategic Insight:** Identifying which market moods offer the best risk-adjusted returns for automated or manual strategies.

**Core Findings**

- **Neutral Markets are Efficient:** Contrary to expectations of high volatility driving profit, the **Neutral** sentiment zone yielded the highest average daily PnL ($63.82), suggesting that stability favors consistent returns.
- **The Risk of "Extreme Fear":** Periods of Extreme Fear correlated with the lowest win rates (64%) and lowest total profitability, identifying these zones as high-risk environments for this specific trading strategy.
- **Volume as a Driver:** Analysis confirmed a positive correlation (0.33) between volume and profit, indicating that activity level is often a more reliable signal than sentiment value alone.

**Tech Stack**

- **Python** (Data Processing)
- **Pandas** (Time-series analysis and aggregation)
- **Matplotlib / Seaborn** (Data Visualization)
# market-sentiment-pnl-correlation
