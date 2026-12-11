# Tokyo Airbnb Market Dashboard

An interactive Plotly Dash dashboard of 11,067 Tokyo Airbnb listings, built on top of an EDA notebook that cleans the data. It answers the basic market questions a host or investor would ask first: what listings cost in each neighbourhood, which room types dominate, and how prices are spread. Filters for room type, neighbourhood and price update every chart and KPI.

## Data

- Source: [Tokyo Airbnb Open Data 2023](https://www.kaggle.com/datasets/lucamassaron/tokyo-airbnb-open-data-2023) on Kaggle, originally from [Inside Airbnb](http://insideairbnb.com).
- `listings.csv`: 11,177 listings, 75 columns, 46 neighbourhoods.
- After cleaning: 11,067 listings, price range ¥1,450–¥99,999/night.

The data files are not in the repo. Download them from Kaggle into `data/`.

## Approach

- **Cleaning** (`01_eda.ipynb`): parse the price text into numbers, drop zero prices and the top 1% (the maximum was ¥1,306,500/night), drop the empty `neighbourhood_group_cleansed` column, fill missing bedrooms/beds with 0 and missing ratings (1,252 listings) with the median. Writes `data/listings_clean.csv`.
- **Medians over means** for price, because the distribution is right-skewed (mean ¥21,800 vs median ¥14,429 before cleaning).
- **Dashboard** (`app.py`):
  - filters: room type, neighbourhood, price range (¥0–¥100,000/night);
  - KPI cards: listing count, median price, average rating, number of neighbourhoods;
  - charts: top 15 neighbourhoods by median price, room type split, price histogram;
  - map of up to 2,000 randomly sampled listings from the current filter, with hover details.

## Results

| Metric | Value |
|--------|-------|
| Listings after cleaning | 11,067 |
| Entire home/apt share | 72% |
| Median price | ¥14,293/night |
| Average rating | 4.67/5 |

- Entire homes/apartments are 72% of listings; private rooms are most of the rest.
- Shibuya has the highest median price, followed by Mitaka, Chiyoda and Minato.
- Most listings cost between ¥5,000 and ¥30,000/night, with a thin tail up to the ¥100K cap.
- Okutama, a rural town, ranks 9th by median price. Its median is close to the citywide median, and the number of listings there was not checked, so this may be a small-sample effect.

![EDA overview](visuals/eda_overview.png)

## Limitations and next steps

- One snapshot of the market. Prices may have changed with the post-COVID tourism recovery.
- Missing ratings are filled with the median, which narrows the spread and nudges the average rating towards the middle.
- Neighbourhood medians are not adjusted for room type or listing size, so part of the price gap between areas is mix.
- Next: seasonal patterns from the reviews data and availability trends from the calendar data.

## How to run

Python 3.12.

```bash
git clone https://github.com/yumilin92/tokyo-airbnb-dashboard.git
cd tokyo-airbnb-dashboard
pip install -r requirements.txt
pip install matplotlib seaborn jupyter   # only needed for the notebook
# put listings.csv, reviews.csv and neighbourhoods.csv from Kaggle into data/
jupyter notebook 01_eda.ipynb   # writes data/listings_clean.csv
python app.py
```

Then open http://127.0.0.1:8050.

## Repository structure

```
tokyo-airbnb-dashboard/
├── 01_eda.ipynb        # cleaning and EDA, writes data/listings_clean.csv
├── app.py              # Dash app
├── requirements.txt
├── data/               # not tracked: Kaggle CSVs and listings_clean.csv
└── visuals/            # eda_overview.png
```

## Author

Yulia Vovk, Tokyo. [Kaggle](https://kaggle.com/yuliavovk) | [GitHub](https://github.com/yumilin92)
