# Marketing channel attribution and budget reallocation

An analytics case study for an online car retailer. Six tables (clicks, ad channels, spend, vehicle locks, sales, vehicle margins) cover a year of paid marketing. The task: measure channel economics under first-touch attribution, test how multi-touch the customer journey is, and reallocate a 20% larger budget.

## What I found

- Finance partnerships had the best ROI (2.32). Third-party listings had the worst (0.27) and lost money.
- Customers touched about 3 different channels before locking a car (2.97 on average), so first-touch credit overstates the first one.
- For a budget growing 20%, from $289.5k to $347.4k: cut the four money-losing channels (both third-party listings and both Teen video campaigns) and fund finance partnerships and sedan-focused search.

## What it covers

- Cost per click, customer acquisition cost and ROI by channel category, partner and campaign
- A profit-per-sale model from the given rules (vehicle margin, APR versus the monthly average, body style, delivery distance, trade-in)
- How many distinct channels a customer touches before locking a car
- Share of sales with no paid click in the prior 90 days, and why
- A budget plan for the following year, built on proven unit economics

## How it was built

`workspace.ipynb` holds all the code, step by step:

1. Parse datetimes and repair the data: mixed date formats, a make typo that broke a join, 13 sales missing a user ID (recovered through the lock ID)
2. Split the channel naming into category, partner and campaign
3. First-touch attribution: each user's earliest click gets full credit for their sales
4. Profit per sale from the business rules, with asserts that every sale matches a vehicle
5. One section per question, plus a check that rerunning on strictly in-year data changes no ranking

`answers.ipynb` gives each answer with its numbers and interpretation.

## Run it

```
pip install pandas numpy jupyter
```

Put the six source tables in a `data/` folder next to the notebooks:

```
data/ad_channels.csv
data/clicks.csv
data/locks.csv
data/sales.csv
data/spend.csv
data/vehicles.csv
```

Then open `workspace.ipynb` and run all cells.

## Data

The data belongs to the company and is not included.

Tools: Python (pandas, NumPy), Jupyter.

## Licence

The code is under the MIT licence (see LICENSE). The licence covers the code only, not the data.
