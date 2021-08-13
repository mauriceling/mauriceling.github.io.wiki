
```
>>> from scipy import stats
>>> X = [1, 0, 1, 0, 1]
>>> Y = [5, 6, 7, 8, 7]
>>> result = stats.pointbiserialr(X, Y)
>>> print("Point biserial correlation coefficient = %.3f" % result.correlation)
Point biserial correlation coefficient = -0.320
>>> print("p-value = %.3f" % result.pvalue)
p-value = 0.599
```