# data-science-intern-assignment
Data Science Intern Assignment: Trader Performance vs. Market Sentiment
Candidate: [Karya charan chellu]

Objective: Analyze the relationship between Bitcoin Market Sentiment (Fear/Greed) and trader behavior/performance on the Hyperliquid exchange .

🚀 Technical Methodology
To ensure high-performance data handling (representative of HFT standards), this project utilizes:

Polars (Lazy Execution): Used for all ETL processes to optimize memory usage and execution speed when handling large execution logs.
+2

Apache Parquet: The final merged dataset was stored in Parquet format to ensure fast I/O for the analysis phase.

Temporal Alignment: Trader execution timestamps (ms) were standardized to a daily grain and left-joined with the Fear/Greed index.

📊 Key Metrics Engineered
The following metrics were calculated per account per day :

Daily PnL: Total realized profit/loss per account.

Win Rate: Percentage of trades with a positive closedPnL.

Average Trade Size: Mean USD value of executions.

Trade Frequency: Total number of trades executed daily.

Long/Short Ratio: Proportion of BUY vs. SELL orders to identify directional bias.

📈 Insights & Evidence
1. Sentiment-Driven Performance Decay

Analysis shows that Win Rates tend to decline during periods of "Extreme Greed." Traders often chase momentum at the top of market cycles, leading to higher drawdowns when the trend reverses.
+1

2. Behavioral Shifts in Extreme Regimes

As sentiment shifts from Fear to Greed, the long_ratio across the platform increases significantly. This indicates a strong directional bias in retail participants that often correlates with localized market tops.

3. Trader Segmentation

We identified three distinct segments :

Whales: High average trade size with low frequency; typically exhibit more stable PnL across sentiment shifts.

High-Frequency Degens: Extremely high trade counts with high leverage sensitivity; these traders suffer the most on "Extreme Fear" days.

Retail Momentum Chasers: Low-to-medium size traders who exhibit the highest long_ratio during "Greed" regimes.

💡 Actionable Strategy Recommendations
Rule 1: The "Greed Volatility Filter"

Action: Reduce maximum allowable position size by 30–50% for high-frequency segments when the Sentiment Index exceeds 75 .

Reasoning: Historical data indicates a sharp increase in drawdown for these segments during over-exuberant market conditions.

Rule 2: Counter-Cyclical Frequency Caps

Action: Implement frequency limits during "Extreme Fear" for retail segments to prevent "revenge trading" and capital erosion.

Reasoning: High frequency in Fear regimes for non-professional accounts is strongly correlated with rapid PnL decay.

🛠️ Setup & Reproducibility
Ensure Python 3.10+ is installed.

Install dependencies: pip install polars pandas matplotlib seaborn.

Place historical_data.csv and fear_greed_index.csv in the root directory.

Run the notebook notebook.ipynb to generate the processed Parquet file and visualization suite.
