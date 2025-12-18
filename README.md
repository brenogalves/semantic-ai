# Stock Market Prediction

This project uses Deep Learning models (CNN, LSTM, Transformer) to predict stock prices.

## Project Structure

- `stock_market_prediction.ipynb`: The main Jupyter Notebook containing the training and evaluation logic.
- `Dockerfile`: Defines the Docker environment with Python 3.9 and necessary libraries.
- `docker-compose.yml`: Simplified orchestration to run the project.
- `requirements.txt`: List of Python dependencies.

## How to Run

1.  **Build and Start the Container:**
    ```bash
    docker compose up --build
    ```

2.  **Access JupyterLab:**
    Open your browser and navigate to:
    [http://localhost:8888](http://localhost:8888)

3.  **Run the Prediction:**
    Open `stock_market_prediction.ipynb` inside JupyterLab and run all cells.

## Dependencies

- torch
- numpy
- pandas
- yfinance
- scikit-learn
- tabulate
