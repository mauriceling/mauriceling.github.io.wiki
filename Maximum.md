**Purpose:** To get the maximum value of a data set.

**Code:**
```
>>> from scipy import stats
>>> X = [9.07, 8.97, 6.41, 3.03, 1.19, 2.67, 2.81, 9.2]
>>> result = stats.describe(X)
>>> print("Maximum = %.2f" % result.minmax[1])
Maximum = 9.20
```
or
```
>>> X = [9.07, 8.97, 6.41, 3.03, 1.19, 2.67, 2.81, 9.2]
>>> print("Maximum = %.2f" % max(X))
Maximum = 9.20
```