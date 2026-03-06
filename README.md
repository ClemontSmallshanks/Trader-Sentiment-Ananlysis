# Trader Performance vs Market Sentiment Analysis

## Setup and Running the Notebook

### 1. Requirements

Install Python (3.9+ recommended).

Install the required Python libraries:

    pip install pandas numpy matplotlib seaborn jupyter


### 2. Project Files

Make sure the following files are available in the same folder:

    project-folder
    │
    ├── work.ipynb
    ├── fear_greed_index.csv
    └── historical_data.csv

The notebook analyzes the relationship between market sentiment
(Fear/Greed) and trader behavior and performance using these two
datasets.


### 3. Update Dataset Paths

Inside the notebook, the datasets are loaded using:

``` python
sentiment = pd.read_csv("path_to_fear_greed_index.csv")
trades = pd.read_csv("path_to_historical_data.csv")
```

If the CSV files are placed in the same folder as the notebook, update
the paths as:

``` python
sentiment = pd.read_csv("fear_greed_index.csv")
trades = pd.read_csv("historical_data.csv")
```


### 4. Running the Notebook

Start Jupyter Notebook:

    jupyter notebook

Open:

    analysis.ipynb

Run all cells sequentially to reproduce the full analysis.


### 5. Output

Running the notebook will generate:

-   Dataset inspection (rows, columns, missing values, duplicates)
-   Feature engineering metrics (PnL, win rate, trade size, trade
    frequency, long/short ratio)
-   Charts comparing trader behavior across sentiment regimes
-   Trader segmentation analysis
-   Strategy recommendations based on observed patterns

All results and charts appear directly inside the notebook.
