# Kolkata Restaurant Analysis: Value for Money and Rating Drivers

An end-to-end analysis of Kolkata restaurants on Zomato using Python and Power BI.

## Questions
1. Where can you get the best value for money among Kolkata's restaurants?
2. What actually predicts a restaurant's rating?

## Data
Zomato Kolkata restaurants dataset (Kaggle): 7,388 restaurants with name, rating, votes,
cost for two, cuisines, address and timings. After cleaning, 5,192 restaurants with a
rating were analysed. [Add the Kaggle link here.]

## Method
1. **Cleaning (Python, pandas):** converted votes and cost from text to numbers, extracted
   locality from the address, flagged delivery-only kitchens, and excluded restaurants with
   no rating (about 2,200).
2. **Value score:** a vote-adjusted rating (pulled toward the overall average for restaurants
   with few votes), compared against the average of the restaurant's own price band. Rankings
   use restaurants with at least 50 votes (2,119 restaurants).
3. **Model:** a random forest predicting rating from cost, votes, locality and cuisine, with
   permutation importance to see which features matter.
4. **Dashboard (Power BI):** Power Query to split cuisines into rows, a data model with
   DAX measures (including a SUMX-based weighted rating), conditional formatting, and three pages.

## Findings
- **Best value:** the top-ranked restaurants by value score include Naturals Ice Cream,
  Girish Chandra Dey & Nakur Chandra Nandy and Chennai Square, spread across budget and
  mid-range price bands.
- **Popularity dominates:** in the model that includes votes, votes are by far the strongest
  predictor of rating (R² 0.26 against a baseline error of 0.306, versus 0.251 for the model).
- **Little else explains ratings:** once votes are removed, cost, locality and cuisine together
  explain under 10% of rating variation (R² 0.089).
- **Weighted vs plain rating:** weighting ratings by votes gives 3.88, versus a plain average of
  3.39, because popular restaurants tend to be rated higher.

## Limitations
- Cuisine labels in the source data are noisy, so the model can't use cuisine well.
- Howrah is included because Zomato groups it with Kolkata.
- About 2,200 unrated restaurants were excluded.
- The model shows associations, not causes.
- The data is a single snapshot of the platform.

## Dashboard
![Overview](Images/Overview.png.png)
![Value for Money](Images/Value%20For%20Money.png.png)
![What Drives Ratings](Images/What_drives_ratings.png.png)
## Files
- `Project(POWERBI).ipynb`: cleaning, value score and model
- `Data/`: cleaned data and model results
- `Dashboard/`: Power BI report (`.pbix`)

## Tools
Python (pandas, scikit-learn), Power BI, Google Colab
