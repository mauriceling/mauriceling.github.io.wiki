
```
>>> from scipy import stats
>>> X = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
>>> result = stats.skewtest(X)
>>> print("Z-score = %.3f" % result[0])
Z-score = 1.024
>>> print("p-value = %.3f" % result[1])
p-value = 0.306
```