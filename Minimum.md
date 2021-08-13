**Purpose:** To get the minimum value of a data set.

**Code:**
```
>>> from scipy import stats
>>> X = [9.07, 8.97, 6.41, 3.03, 1.19, 2.67, 2.81, 9.2]
>>> result = stats.describe(X)
>>> print("Minimum = %.2f" % result.minmax[0])
Minimum = 9.20
```
or
```
>>> X = [9.07, 8.97, 6.41, 3.03, 1.19, 2.67, 2.81, 9.2]
>>> print("Minimum = %.2f" % min(X))
Minimum = 9.20
```