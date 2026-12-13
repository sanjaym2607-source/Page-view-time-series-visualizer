# 📈 Page View Time Series Visualizer

![Python](https://img.shields.io/badge/Python-3.8%2B-blue) ![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458) ![seaborn](https://img.shields.io/badge/seaborn-visualization-4c72b0) ![License](https://img.shields.io/badge/License-MIT-green)

Visualizes the daily page views of the **freeCodeCamp forum** (May 2016 – Dec 2019) to reveal long-term **trends** and yearly **seasonality**.

Built as part of the [freeCodeCamp Data Analysis with Python](https://www.freecodecamp.org/learn/data-analysis-with-python/) certification.

## What it does

1. Loads `fcc-forum-pageviews.csv` with dates as the index.
2. **Cleans** the data by removing the top 2.5% and bottom 2.5% of page views (outliers).
3. Draws three charts and saves each one as an image:

| Chart | Function | Shows |
|---|---|---|
| Line plot | `draw_line_plot()` | Daily page views over time |
| Bar plot | `draw_bar_plot()` | Average daily views for each month, grouped by year |
| Box plots | `draw_box_plot()` | Year-wise spread (trend) and month-wise spread (seasonality) |

## Preview

### Line plot
![Line plot](line_plot.png)

### Bar plot
![Bar plot](bar_plot.png)

### Box plots
![Box plots](box_plot.png)

## Tech stack

- **Python**
- **pandas**: loading, cleaning and grouping time series data
- **Matplotlib**: figures and line/bar charts
- **seaborn**: box plots

## Project structure

```
Page-view-time-series-visualizer/
├── time_series_visualizer.py   # data cleaning + the three plot functions
├── main.py                     # draws the plots, then runs the tests
├── test_module.py              # unit tests
├── fcc-forum-pageviews.csv     # dataset
├── line_plot.png  bar_plot.png  box_plot.png   # generated charts
└── requirements.txt
```

## Getting started

```bash
git clone https://github.com/sanjaym2607-source/Page-view-time-series-visualizer.git
cd Page-view-time-series-visualizer

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
python main.py                  # draws the charts and runs the tests
```

## Running the tests

```bash
python -m unittest test_module
```

## Acknowledgements

Project brief, dataset and tests by [freeCodeCamp](https://www.freecodecamp.org/).

## License

The code I wrote for this project (my solution) is released under the [MIT License](LICENSE).

The project template, `main.py`, `test_module.py`, and the dataset (freeCodeCamp forum page views) come from freeCodeCamp or the original data sources. They are not covered by my license and remain the property of their respective owners.
