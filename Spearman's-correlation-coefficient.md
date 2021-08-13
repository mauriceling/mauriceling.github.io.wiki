
```
>>> from scipy import stats
>>> X = [1, 2, 3, 4, 5]
>>> Y = [5, 6, 7, 8, 7]
>>> result = stats.spearmanr(X, Y)
>>> print("Spearman's correlation coefficient = %.3f" % result.correlation)
Spearman's correlation coefficient = 0.821
>>> print("p-value = %.3f" % result.pvalue)
p-value = 0.089
```