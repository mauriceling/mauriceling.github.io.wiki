
```
>>> from scipy import stats
>>> X = [1, 2, 3, 4, 5]
>>> Y = [5, 6, 7, 8, 7]
>>> result = stats.pearsonr(X, Y)
>>> print("Pearson's correlation coefficient = %.3f" % result[0])
Pearson's correlation coefficient = 0.832
>>> print("p-value = %.3f" % result[1])
p-value = 0.081
```