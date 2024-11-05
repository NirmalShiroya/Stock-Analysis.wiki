### **Overview**

The S&P 500 Insights: Interactive Stock Analysis Dashboard is designed to provide investors and analysts with in-depth insights into the trends of S&P 500 stocks. Built using Python, Dash, and Plotly, this dashboard pulls real-time data from Yahoo Finance to display stock trends, technical indicators, and performance metrics, allowing users to make informed investment decisions.

### **Table of Contents**

1.Features

2.Project Structure

3.Usage

4.Technical Analysis Details

5.Projectlink & Screenshots

6.Acknowledgments

### **1.Features**

**1. Stock Selection** :- Select from a wide array of S&P 500 stocks via a dropdown menu.

**2. Customizable Time Intervals** :- Set data intervals to daily, weekly, or monthly to suit your analysis needs.

**3. Date Range Picker** :- Choose a specific date range to analyze stock trends over a custom time frame.

**4. Key Performance Indicators (KPIs)**

* Track essential metrics including:
* Current price
* Previous close
* Percentage change
* 20-day volume moving average
* Buy/Sell recommendations

**5. Technical Analysis Tools**

* Price Trend with Moving Averages: Visualize stock price trends with 20, 50, 100, and 200-day moving averages.

* Volume Analysis: Observe daily trading volume alongside its moving average to assess buying/selling pressure.

* Relative Strength Index (RSI): Identifies overbought or oversold conditions in the market.

* MACD and Signal Line: Provides potential buy/sell signals based on MACD divergence.

### **2.Project Structure**

Here's an overview of the project's directory:-

* app.py: Main application file containing the Dash app layout, callback functions, and real-time data retrieval.
* requirements.txt: Lists the necessary Python libraries to install for running the app.
* Procfile (optional): Specifies start command for deployment on platforms like Render.

### **3.Usage**

**Stock Selection** :- Choose any stock from the S&P 500 list in the dropdown menu to start analyzing.

**Select Interval** :- Choose a time interval (daily, weekly, or monthly) to adjust the granularity of the data.

**Date Range** :- Select a specific date range to analyze the stock's performance over that period.

**Analyze KPIs and Technical Indicators** :-

KPIs: Track real-time metrics like current price, previous close, volume average, and buy/sell calls.

Moving Averages: View short- and long-term price trends using 20, 50, 100, and 200-day averages.

Volume Analysis: Compare daily and average trading volumes.

RSI and MACD: Use RSI for overbought/oversold signals and MACD divergence for buy/sell recommendations.

### **4.Technical Analysis Details**

**Moving Averages** :-Moving averages smooth out price data, making it easier to identify trends. This project includes:

20-day Moving Average: Short-term trend indicator.

50-day, 100-day, and 200-day Moving Averages: Used for medium to long-term trend analysis.

**Volume Trends** :- Volume moving averages provide insights into trading activity and market momentum.

**Relative Strength Index (RSI)** :- RSI is a momentum oscillator that identifies overbought or oversold market conditions:

RSI > 70: Overbought (potential sell signal)

RSI < 30: Oversold (potential buy signal)

**MACD and Signal Line** :- MACD (Moving Average Convergence Divergence) helps to signal trend reversals:

MACD Divergence: When MACD crosses the signal line, it suggests potential buy or sell points.


### **5.Projectlink & Screenshots**

https://stock-analysis-p72s.onrender.com/


![Python_Dashboard_Web](https://github.com/user-attachments/assets/d57ae61c-5db9-4214-9e12-a6e54e1ed4ba)

### **6.Acknowledgments**

* Data: Sourced from Yahoo Finance via the yfinance library.

* Technologies: Built using Dash, Plotly, and Python.

* Special Thanks: To the open-source community for providing essential tools and libraries.