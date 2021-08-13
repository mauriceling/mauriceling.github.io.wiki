
```
>>> from scipy import stats
>>> X = [1, 2, 3, 4, 5]
>>> Y = [5, 6, 7, 8, 7]
>>> result = stats.kendalltau(X, Y)
>>> print("Kendall's tau = %.3f" % result.correlation)
Kendall's tau = 0.738
>>> print("p-value = %.3f" % result.pvalue)
p-value = 0.077
```