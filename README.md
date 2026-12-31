# NYC Yellow Taxi Analysis with Apache Spark

Exploring 3.6 million New York City taxi trips from September 2024 with PySpark.

**Status:** in progress

## Questions

1. When and where are taxis busiest?
2. When and where do passengers tip the most?
3. Can we predict the tip amount?

## Key findings so far

- **JFK Airport is the busiest pickup zone**, with 174,029 trips (about 5% of the total).
- **Pickups are concentrated:** the top 10 zones account for about 37% of trips.
- **Outside the airports, Manhattan dominates:** JFK and LaGuardia are the only top 10 zones outside Manhattan.
- **The typical card tip is 20% of the pre-tip total, at nearly every hour.** Measured against the fare alone, tips seem to peak at 6 PM (26.8%), but that peak disappears once surcharges and fees are included.
- **Passengers are least likely to tip in the early morning.** 14.9% of card trips at 5 AM had no recorded tip, compared with 4.1% at 9 PM.
- **About half of card trips have a tip of around 20%**, which suggests many passengers use a preset button.

## Data

- [TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page): Yellow Taxi, September 2024
- Taxi Zone Lookup table, from the same page

The data isn't stored in this repository. The notebook downloads it.

## Data cleaning

Cleaning removed 185,002 of 3,633,030 rows (5.1%).

| Rule | Reason |
|---|---|
| Distance from 0.1 to 100 miles | Removes zero-distance trips and impossible values (the maximum was 330,397 miles) |
| Fare from $3 to $500 | Removes negative fares and extreme outliers |
| Tip of $0 or more | Removes negative tips |
| Duration from 1 to 180 minutes | Removes instant trips and meters left running |

Before cleaning, 99.9% of trips were 30.75 miles or less and $152.80 or less, so the upper limits only remove extreme outliers. Mean distance fell from 5.74 to 3.56 miles, while the median barely changed (1.80 to 1.86).

## Limitations

- Cash tips aren't recorded, so tip analysis uses credit card trips only.
- Some removed trips may be real trips with a distance that wasn't recorded correctly.
- One month of data can't show seasonal patterns.

## How to run

1. Open `taxi_analysis.ipynb` in Google Colab.
2. Choose **Runtime > Run all**.

To run it elsewhere, install Java and then the packages:

```
pip install -r requirements.txt
```

## Tools

PySpark, pandas, matplotlib, Google Colab
