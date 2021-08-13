
```
>>> from scipy import stats
>>> X = [1, 2, 3, 4, 5]
>>> Y = [5, 6, 7, 8, 7]
>>> result = stats.somersd(X, Y)
>>> print("D = %.3f" % result.statistic)
D = 0.700
>>> print("p-value = %.3f" % result.pvalue)
p-value = 0.007
```

```
>>> from scipy import stats
>>> table = [[3, 6, 10], 
             [4, 10, 8], 
             [7, 4, 3]]
>>> result = stats.somersd(table)
>>> print("D = %.3f" % result.statistic)
D = -0.277
>>> print("p-value = %.3f" % result.pvalue)
p-value = 0.022
```

Reference:
1. Robert H. Somers, “A New Asymmetric Measure of Association for Ordinal Variables”, American Sociological Review, Vol. 27, No. 6, pp. 799–811, 1962.