
```
>>> from scipy import stats
>>> X1 = [9.07, 8.97, 6.41, 3.03, 1.19, 2.67, 2.81, 9.2]
>>> X2 = [3.82, 8.26, 5.99, 3.81, 1.07, 5.06, 5.66, 4.47]
>>> result = stats.ranksums(X1, X2)
>>> print("statistic = %.2f" % result[0])
statistic = 0.32
>>> print("p-value = %.2f" % result[1])
p-value = 0.75
```