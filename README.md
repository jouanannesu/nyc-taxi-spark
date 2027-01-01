# NYC Yellow Taxi Analysis with Apache Spark

Exploring 3.6 million New York City taxi trips from September 2024 with PySpark.

## Questions

1. When and where are taxis busiest?
2. When and where do passengers tip the most?
3. Can we predict the tip amount?

## Key findings

- **Pickups are concentrated in a few places.** The top 10 of the city's taxi zones account for about 37% of trips. JFK Airport is the busiest (174,029 trips, about 5%), and eight of the other nine are in Manhattan.
- **The busiest zone shifts through the day.** East Village leads from midnight to 4 AM, the Upper East Side from 7 AM to 3 PM, and JFK for most of the evening.
- **The typical card tip is 20% of the pre-tip total, at nearly every hour.** Measured against the fare alone, tips seem to peak at 6 PM (26.8%), but that peak disappears once surcharges, taxes, and tolls are included. About half of card trips have a tip of around 20%, which suggests many passengers use a preset button.
- **Early morning passengers are the least likely to tip.** 14.9% of card trips at 5 AM had no recorded tip, compared with 4.1% at 9 PM.
- **A simple 20% rule is hard to beat.** It had a lower average error than linear regression ($1.24 vs. $1.47), though the regression made fewer large errors.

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

## Predicting the tip

I trained a linear regression on 80% of the credit card trips and tested it on the other 20%. Its inputs were the pre-tip total, trip distance, trip duration, and pickup hour. Trips with a tip larger than the pre-tip total were excluded.

I compared it with two simple guesses:

| Method | MAE | RMSE |
|---|---|---|
| Always guess the average tip | $2.69 | $4.11 |
| Always guess 20% of the pre-tip total | **$1.24** | $2.78 |
| Linear regression | $1.47 | **$2.51** |

MAE is the average miss. RMSE gives extra weight to large misses. Lower is better for both.

**The model didn't clearly beat the 20% rule.** The rule has a smaller average error, likely because about half of card passengers tip around 20%. The regression makes fewer large errors, so it's the better choice only if big misses matter most.

`total_amount` was left out of the inputs because it includes the tip, which would give away the answer.

## Limitations

- Cash tips aren't recorded, so tip analysis uses credit card trips only. Card passengers who tipped in cash appear as having no tip.
- Some removed trips may be real trips with a distance that wasn't recorded correctly.
- One month of data can't show seasonal patterns.
- The model doesn't use pickup zone or day of the week, which might improve it.

## How to run

1. Open `taxi_analysis.ipynb` in Google Colab.
2. Choose **Runtime > Run all**.

To run it elsewhere, install Java and then the packages:

```
pip install -r requirements.txt
```

## Tools

PySpark, pandas, matplotlib, Google Colab
