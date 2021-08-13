**Purpose:** To get the kurtosis of a data set.

**Code:**
```
>>> from scipy import stats
>>> X = [9.07, 8.97, 6.41, 3.03, 1.19, 2.67, 2.81, 9.2]
>>> result = stats.describe(X)
>>> print("Kurtosis = %.2f" % result.kurtosis)
Kurtosis = -1.73
```