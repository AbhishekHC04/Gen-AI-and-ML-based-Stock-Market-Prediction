# 📈 StockVision AI – Market Intelligence Dashboard

**An AI-powered stock market intelligence platform combining financial news sentiment analysis, machine learning-based price analysis, and market research tools.**

StockVision AI is an interactive Streamlit dashboard designed to help users explore stock market information through sentiment analysis, historical price trends, institutional holdings, analyst ratings, and IPO-related insights.

---

## 🚀 Key Features

### 💹 Financial News Sentiment Analysis
- Uses Hugging Face's `ProsusAI/FinBERT` model.
- Analyzes financial news retrieved from Yahoo Finance RSS feeds.
- Classifies news sentiment as Positive, Negative, or Neutral.
- Displays article-level sentiment scores and summaries.

### 📊 Stock Trend Analysis and Prediction
- Retrieves historical stock market data using Yahoo Finance.
- Visualizes historical closing prices.
- Calculates 100-day and 200-day moving averages.
- Uses a pre-trained TensorFlow/Keras model to compare predicted and actual prices.

### 🐦 Twitter Sentiment Analysis
- Analyzes sentiment from stock-related Twitter content through the project's sentiment module.

### 🏦 Institutional and Major Investor Information
- Displays institutional holdings and information about major investors.

### 📑 Analyst Ratings and Price Targets
- Presents analyst recommendations, ratings, and price target information.

### 🏛️ IPO Market Intelligence
- Includes an IPO dashboard and grey market premium data retrieval module.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Dashboard | Streamlit |
| NLP / Sentiment Analysis | Hugging Face Transformers, FinBERT |
| Machine Learning | Scikit-learn |
| Deep Learning | TensorFlow / Keras |
| Financial Data | Yahoo Finance, yfinance, RSS feeds |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib |
| RSS Processing | Feedparser |

---

## 📂 Project Structure

```text
Gen-AI-and-ML-based-Stock-Market-Prediction/
│
├── .streamlit/
├── app.py
├── dashboard_home.py
├── ai_assistant.py
├── ai_insights.py
├── twitter_sentiment_analysis.py
├── stock_sentiment_analysis.py
├── stock_trend_prediction.py
├── investors_info.py
├── analyst_ratings.py
├── ipo_dashboard.py
├── scrape_gmp.py
├── verify_setup.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/AbhishekHC04/Gen-AI-and-ML-based-Stock-Market-Prediction.git
```

### 2. Navigate to the project directory

```bash
cd Gen-AI-and-ML-based-Stock-Market-Prediction
```

### 3. Create and activate a virtual environment (recommended)

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS:**

```bash
python -m venv venv
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
streamlit run app.py
```

Open the local URL displayed by Streamlit in your browser, typically:

```text
http://localhost:8501
```

---

## 🧠 How the System Works

1. **Data Collection:** Retrieves stock market information and financial news from external data sources.
2. **Sentiment Analysis:**


## 🖥️ Conceptual UI Preview

### Market Intelligence Dashboard
![Dashboard](./assets/stockvision-dashboard.png)

### Sentiment Analysis
![Sentiment Analysis](./assets/sentiment-analysis.png)

### Stock Trend Prediction
![Stock Trend Prediction](./assets/stock-trend-prediction.png)
