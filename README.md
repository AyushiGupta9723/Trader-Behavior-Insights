# 📊 Trader Performance vs Market Sentiment

This project explores the relationship between **trader performance** and **market sentiment** (Fear & Greed Index).  
The goal is to uncover hidden patterns and deliver insights that can drive **smarter trading strategies**.

---

## 🚀 Project Overview
- **Internship Project (Data Science)**  
- **Tools**: Python, Google Colab, Pandas, NumPy, Matplotlib, Seaborn, Plotly, Scikit-learn, Statsmodels  
- **Datasets**:  
  - `historical_data.csv` → Trader activity, execution details, PnL  
  - `fear_greed_index.csv` → Market sentiment scores (Fear & Greed Index)

### Key Objectives
1. Clean and preprocess trade and sentiment data  
2. Explore trader performance metrics over time  
3. Merge with sentiment index to find hidden patterns  
4. Perform statistical analysis & hypothesis testing  
5. Build clustersto see if groups behave differently under different market sentiments. 
6. Deliver actionable insights for trading strategies  

---

## 📂 Repository Structure
├── data/
│ ├── historical_data.csv
│ ├── fear_greed_index.csv
│ └── Trade.ipynb
├── 
├── README.md

---

## 🛠 Workflow
### 1. Data Cleaning
- Parsed mixed-format timestamps in historical trades  
- Converted UNIX timestamps in Fear & Greed dataset  
- Handled missing values, ensured numeric columns  

### 2. Exploratory Data Analysis (EDA)
- Distribution of daily PnL, win/loss ratios  
- Market sentiment trends over time  
- Correlations between sentiment and performance metrics  

### 3. Feature Engineering
- Daily aggregated metrics: net PnL, win rate, trade size  
- Lagged sentiment features (1d, 3d, 7d)  
- Long/short ratio, volatility measures  

### 4. Statistical Analysis
- Correlation tests (Pearson/Spearman)  
- Hypothesis testing: performance under extreme Fear vs Greed  
- Subgroup analysis (per coin, per trader)  

### 5. Insights
- Performance patterns under extreme market sentiment  
- Strategy ideas (e.g., contrarian trading in “extreme fear” regimes)  
- Trader behavior clusters and their sentiment sensitivity  

---

## 📈 Results (Highlights)
- Weak direct correlations, but **non-linear/lagged relationships** emerge  
- Traders show higher win rates during **extreme fear** conditions  


---

## 🔧 Installation
Clone the repo and install dependencies:

```bash
git clone https://github.com/<AyushiGupta9723>/trader-sentiment-analysis.git
cd trader-sentiment-analysis



