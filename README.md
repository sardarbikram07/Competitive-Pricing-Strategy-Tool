# 💰 Competitive Pricing Strategy Tool

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_svg.svg)](https://share.streamlit.io/)
[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue)](https://www.python.org/)
[![XGBoost](https://img.shields.io/badge/Powered%20By-XGBoost-orange)](https://xgboost.readthedocs.io/)

An advanced AI-powered pricing engine designed for new sellers entering competitive markets. This tool leverages Machine Learning to analyze market dynamics and provide data-driven pricing recommendations that balance competitiveness with profitability.

## 🚀 Key Features

*   **🎯 Intelligent Pricing Engine**: Uses XGBoost models trained on market data to predict fair market prices for products across various categories.
*   **📦 Batch Analysis**: Upload bulk product data via CSV and receive individual pricing strategies for your entire inventory at once.
*   **📊 Market Intelligence**: Interactive visualizations of price distributions, percentiles (Q1/Q3), and estimated market density for specific categories.
*   **🛠️ Category-Specific Calibration**: Fine-tune recommendations with adaptive calibration factors, minimum profit margins, and viability thresholds tailored to each product category.
*   **💡 Strategic Insights**: Automatically categorizes products into "Aggressive Entry," "Value," "Competitive," or "Premium" tiers based on market position.
*   **⚠️ Viability Alerts**: Real-time warnings when manufacturing costs exceed market viability thresholds, helping you avoid unprofitable product launches.

## 🛠️ Technology Stack

- **Frontend**: [Streamlit](https://streamlit.io/)
- **Data Processing**: [Pandas](https://pandas.pydata.org/), [NumPy](https://numpy.org/)
- **Machine Learning**: [XGBoost](https://xgboost.readthedocs.io/), [Scikit-learn](https://scikit-learn.org/)
- **Visualization**: [Matplotlib](https://matplotlib.org/), [Seaborn](https://seaborn.pydata.org/)

## 📋 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/sardarbikram07/Competitive-Pricing-Strategy-Tool.git
cd Competitive-Pricing-Strategy-Tool
```

### 2. Create a Virtual Environment (Optional but Recommended)
```bash
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the Application
```bash
streamlit run streamlit_app.py
```

## 🏗️ Project Structure

- `streamlit_app.py`: The main dashboard and UI logic.
- `pricing_strategy.py`: Core logic for price prediction and recommendation algorithms.
- `model_development.py`: Scripts for training and validating the XGBoost models.
- `data_preparation.py`: Pipeline for cleaning and normalizing market datasets.
- `models/`: Directory containing serialized ML models and scalers.
- `pricing_strategies/`: Generated JSON reports for individual pricing recommendations.

## 📈 Usage Guide

1.  **Single Product**: Navigate to the "Single Product Pricing" tab, enter your product name, manufacturing cost, and category to get an instant recommendation.
2.  **Batch Upload**: Use the "Batch Pricing" tab to upload a CSV (template available in the app) for bulk analysis.
3.  **Market Analysis**: Explore the "Market Analysis" tab to see where your price point sits relative to the market distribution.
4.  **Settings**: Adjust "Category Settings" to customize the sensitivity of the pricing engine to your specific business needs.

---
Built with ❤️ for E-commerce Sellers.