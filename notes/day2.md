# Day 2

- Completed Kaggle Learn Pandas lesson 2 (Indexing, Selecting & Assigning) and its exercises.
- Practiced selecting data with loc and iloc.

## loc vs iloc

- loc selects by labels: index labels and column names.
- iloc selects by integer position: row and column numbers.

## Practice code

```python
# Exercises for the second section (Indexing, Selecting & Assigning)
import pandas as pd

reviews = pd.DataFrame({
    "Country": ["Italy", "France", "US", "Portugal", "Italy"],
    "Points": [87, 87, 90, 92, 91],
    "Price": [None, 15, 14, 30, 22],
})

print(reviews)

# Select one value by label and by position
print(reviews.loc[0, "Country"])
print(reviews.iloc[0, 0])

# First row
print(reviews.iloc[0])

# First column
print(reviews.iloc[:, 0])

# Use Country as the index
by_country = reviews.set_index("Country")
print(by_country)

# Conditional selection
print(reviews.loc[(reviews["Points"] >= 90) & (reviews["Price"] < 25), ["Country", "Price"]])

# loc includes the label 3; iloc excludes position 4
print(reviews.loc[:3, "Country"])
print(reviews.iloc[:4, 0])
```

## Conditional selection

Combining conditions was the most challenging part of today's exercises. For example, selecting customers who churned and whose monthly charges are greater than 80 means keeping only the rows where both conditions are true.

## Next

- Continue Kaggle Learn Pandas lesson 3 (Summary Functions and Maps). I started it but have not finished it yet.
