# 📈 Stock Price Prediction using LSTM

**Project by NIVED P**  
**Dataset**: Tata Consultancy Services (TCS) Stock (2020–2024)

Stock price prediction is one of the most fascinating and challenging problems in the financial world. Accurate forecasts can help investors, traders, and businesses make informed decisions, reduce risks, and potentially maximize profits. However, stock prices are influenced by countless factors such as market trends, global events, and investor sentiment, making accurate forecasting a significant challenge.

In this project, I tackle this challenge by applying a deep learning approach using **Long Short-Term Memory (LSTM)** networks. LSTM models are particularly well-suited for time series forecasting because they are designed to capture long-range dependencies and temporal patterns in sequential data. By training the model on **Tata Consultancy Services (TCS)** closing stock prices from **2020 to 2024**, the network learns patterns in market trends and fluctuations, allowing it to predict future stock prices.

This project walks through every step of the process — from collecting and cleaning data using `yfinance`, scaling the data for better model performance, creating sequences for training, designing and training the LSTM model, and finally evaluating its performance using Mean Squared Error (MSE) and forecasting future trends.

Through this hands-on work, I deepened my understanding of time series data, neural network design, and model evaluation techniques. Whether you're a beginner exploring machine learning or a finance enthusiast wanting to apply AI models, this project offers practical insights and demonstrates how advanced algorithms can be leveraged to forecast real-world financial scenarios.

---

## 📂 Dataset

- **Source**: Yahoo Finance using `yfinance`  
- **Period**: January 2020 – December 2024  
- **Feature used**: Daily closing price (`Close`)  
- The dataset was cleaned by removing missing values before being used for training and testing.

---

## 🚀 Objectives

- Predict the next day’s closing price using the past 60 days  
- Evaluate the model’s performance using Mean Squared Error (MSE)  
- Forecast the next 30 days based on recent data  
- Visualize the results for better understanding

---

## 🛠 Tools & Libraries

- Python 3.x  
- `yfinance` – for stock data collection  
- `pandas`, `numpy` – for data manipulation  
- `matplotlib` – for visualization  
- `scikit-learn` – for scaling and error evaluation  
- `tensorflow` / `keras` – for building the LSTM model

---

## 📈 Model Architecture

- **Input shape**: 60 time steps, 1 feature (closing price)  
- **LSTM layers**:  
  - First layer with 50 units and `return_sequences=True`  
  - Second layer with 50 units and `return_sequences=False`  
- **Dropout layers**: Added with rate 0.2 after each LSTM layer to prevent overfitting  
- **Output layer**: Dense layer with 1 neuron to predict the next day's price  
- **Optimizer**: Adam  
- **Loss function**: Mean Squared Error (MSE)

---

## 📊 Training & Evaluation

The model was trained for **10 epochs** with a batch size of **32**.

**Final evaluation on the test set**:

-Mean Squared Error: 18593.54

The model's prediction closely follows the actual test data trend with minor fluctuations.

---

## 📊 Results

### ✅ Actual vs Predicted Plot

The model’s predictions aligned well with the test data, showing that it successfully learned patterns from historical stock prices.

### ✅ 30-Day Forecast

The model forecasted future prices for the next 30 days, projecting plausible trends based on the most recent historical data.

---

## 📸 Example Outputs

Below are sample screenshots from the project that illustrate the actual vs predicted stock prices and the forecast for the next 30 days. Once you add the images to your repository, replace the paths accordingly.

![Actual vs Predicted Plot](images/actual_vs_predicted.png)

*Figure 1: Comparison between actual stock prices and the predictions made by the LSTM model.*

![30-Day Forecast](images/forecast_30_days.png)

*Figure 2: Forecasted stock prices for the next 30 days based on historical trends.*

---

## 🔑 Key Takeaways

- ✔ The LSTM model effectively captured temporal dependencies in stock price data  
- ✔ The low MSE shows good performance on unseen test data  
- ✔ The model generated a visually plausible 30-day forecast  
- ✔ Normalization and dropout layers helped the model learn better and generalize  
- ✔ This project strengthened skills in deep learning, time series forecasting, and data visualization

---

## 📂 How to Run

1. Clone or download this repository  
2. Install the required libraries by running:

    ```bash
    pip install yfinance matplotlib pandas scikit-learn tensorflow
    ```

3. Open `lstm_stock_prediction.ipynb` in Jupyter Notebook or Google Colab  
4. Run each cell from top to bottom  
5. Review the output plots and evaluation metrics

---

## 🚀 Possible Improvements

- ✔ Compare the LSTM model with traditional models like ARIMA or other statistical methods  
- ✔ Include additional features like trading volume, moving averages, or sentiment analysis  
- ✔ Deploy the model as a web application using Streamlit or Flask  
- ✔ Extend this to multi-stock forecasting or portfolio optimization

---

## 📄 License

This project is open for educational and personal use. Please give credit if you use or adapt the code.

---

## ✍ Author

**NIVED P**  
*Aspiring Data Scientist | Machine Learning Enthusiast*

---

