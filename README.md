# Trader Behavior and Market Sentiment Analysis

## Project Overview
This project analyzes the relationship between trader behavior and Bitcoin market sentiment using historical trading data from Hyperliquid and Fear & Greed Index data. The analysis aims to uncover hidden patterns and signals that could influence smarter trading strategies.

## Objective
Explore how trading behavior (profitability, risk, volume, leverage) aligns or diverges from overall market sentiment (fear vs greed) to identify actionable patterns for improved trading strategies.

## Datasets
1. **Bitcoin Market Sentiment Dataset** 
   - Fear & Greed Index with timestamps and classifications
   - Date range: 2018-2024
   - Classifications: Fear, Extreme Fear, Greed, Extreme Greed

2. **Historical Trader Data from Hyperliquid**
   - Comprehensive trading records with account-level detail
   - Metrics: execution price, size, side, timestamps, PnL, leverage
   - Date range: December 2024

## Project Structure
```
ds_trader_sentiment_analysis/
├── notebook_1.ipynb          # Main analysis notebook (Google Colab)
├── notebook_2.ipynb          # Additional analysis if needed (Google Colab)
├── csv_files/                # All data files and processed outputs
│   ├── fear_greed_index.csv  # Sentiment data
│   └── historical_data.csv   # Trading data
├── outputs/                  # Visual outputs, graphs, and charts
│   ├── sentiment_eda.png     # Sentiment analysis visualizations
│   ├── trading_eda.png       # Trading behavior analysis
│   ├── correlation_analysis.png # Correlation visualizations
│   ├── time_patterns.png     # Temporal trading patterns
│   └── sentiment_trends.png  # Sentiment trend analysis
├── ds_report.md              # Detailed analysis report
├── ds_report.pdf             # Final summarized insights (to be generated)
└── README.md                 # This file
```

## Setup Instructions

### Google Colab Setup
1. Open `notebook_1.ipynb` in Google Colab
2. Upload the CSV files from `csv_files/` to your Colab environment
3. Run all cells sequentially
4. Download generated visualizations to the `outputs/` folder

### Local Setup (Optional)
```bash
# Install required packages
pip install pandas numpy matplotlib seaborn scipy

# Run Jupyter notebook locally
jupyter notebook notebook_1.ipynb
```

## Analysis Framework

### 1. Data Preprocessing
- Data cleaning and validation
- Time series alignment
- Feature engineering
- Quality assessment

### 2. Exploratory Data Analysis
- Sentiment distribution analysis
- Trading behavior patterns
- Volume and frequency analysis
- Temporal pattern identification

### 3. Correlation Analysis
- Sentiment-volume correlations
- Statistical significance testing
- Behavioral pattern mapping
- Risk-return relationships

### 4. Strategic Insights
- Trading signal identification
- Risk management recommendations
- Timing optimization strategies
- Market psychology insights

## Key Analysis Areas

### Market Sentiment Analysis
- Distribution of fear vs greed periods
- Sentiment intensity patterns
- Temporal sentiment cycles
- Extreme event identification

### Trading Behavior Analysis
- Volume patterns across sentiment states
- Account-level behavior analysis
- Profitability during different sentiment periods
- Risk-taking behavior variations
- Leverage usage patterns
- Temporal trading activity analysis

### Correlation Studies
- Sentiment-volume relationships
- Timing pattern correlations
- Profitability-sentiment alignment
- Risk behavior during market extremes

## Expected Outputs

### Visualizations
- Sentiment trend analysis charts
- Trading volume distribution plots
- Correlation heatmaps
- Time-based pattern analysis
- Profitability distribution graphs

### Insights
- Key behavioral patterns identified
- Statistical significance of relationships
- Trading strategy recommendations
- Risk management guidelines

### Reports
- Comprehensive analysis report (`ds_report.md`)
- Executive summary with actionable insights
- Statistical validation of findings
- Future research recommendations

## Key Findings Preview

The analysis reveals several important patterns:
- Market sentiment cycles and their predictive value
- Trading behavior variations across sentiment states
- Optimal timing strategies based on sentiment
- Risk management insights for different market conditions

## Usage Notes

### For Google Colab
- Ensure all CSV files are uploaded before running analysis
- Download all generated plots to maintain project structure
- Save any intermediate results as needed

### For Submission
- All code must be shared as Google Colab links with public access
- Maintain exact directory structure as specified
- Include all generated visualizations in outputs folder
- Convert final report to PDF format

## Technical Requirements
- Python 3.7+
- pandas, numpy, matplotlib, seaborn, scipy
- Jupyter notebook or Google Colab environment

## Contact
For questions regarding this analysis methodology or implementation, refer to the detailed documentation in the notebooks and report files.