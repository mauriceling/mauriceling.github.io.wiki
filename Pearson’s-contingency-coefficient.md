**Purpose:** Measures the degree of association between 2 categorical variables (defining the rows and columns).

**Code:**
```
>>> from scipy import stats
>>> table = [[77, 90, 404, 200],
             [16, 50, 122, 205],
             [20, 43, 150, 320]]
>>> result = stats.contingency.association(table, method="pearson")
>>> print("Pearson’s contingency coefficient = %.3f" % result)
>>> print("Pearson’s contingency coefficient = %.3f" % result)
Pearson’s contingency coefficient = 0.311
```