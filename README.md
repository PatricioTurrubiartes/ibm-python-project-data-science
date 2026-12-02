# IBM Python Project for Data Science

This project compares the stock price and the quarterly revenue of Tesla and GameStop to see whether the two move together.

## Problem
Do a company's stock price and its revenue follow the same trend? How different is the relationship for Tesla and for GameStop?

## Data
- **Stock prices:** downloaded with the `yfinance` library (`Ticker` function).
- **Revenue:** scraped from the HTML pages provided in the course.
  - Tesla: revenue tables scraped from the course's HTML pages
  - GameStop: revenue tables scraped from the course's HTML pages

## Approach
1. Collected stock data with `yfinance` and scraped revenue tables with `requests`.
2. Cleaned and organized the data with `pandas`.
3. Built one chart per company with `matplotlib` to compare price and revenue.

## Key findings
- **Tesla:** revenue and stock price both grew strongly between 2020 and 2022, so they appear to be related. }
- **GameStop:** revenue was volatile, and its trend was very different from the stock price.

## Results
![Tesla: stock price and revenue](images/tesla_dashboard.png)
![GameStop: stock price and revenue](images/gamestop_dashboard.png)

## How to run
1. Clone the repo: `git clone https://github.com/PatricioTurrubiartes/ibm-python-project-data-science.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Open `notebooks/python-project-data-science.ipynb` in Jupyter and run all cells.

## Next steps
- Extend the data to the present and see how both companies changed over time.
- Calculate the correlation between revenue and price instead of judging it only visually.

*Completed as part of the IBM Data Science Professional Certificate (Course 5).*
---
**Author:** Patricio Turrubiartes | [LinkedIn](https://www.linkedin.com/in/patricio-gonzalez-turrubiartes)
