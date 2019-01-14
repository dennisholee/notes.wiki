# Data Preprocessing

![](https://github.com/dennisholee/notes/blob/master/How%20to%20Handle%20Missing%20Data.png)
Src: [https://towardsdatascience.com/how-to-handle-missing-data-8646b18db0d4](https://towardsdatascience.com/how-to-handle-missing-data-8646b18db0d4)

* mean: regular meaning of "average"
* median: middle value
* mode: most often

Src: [https://www.purplemath.com/modules/meanmode.htm](https://www.purplemath.com/modules/meanmode.htm)

# Features
## Representing categorical data
| Country |
|---------|
| France  |
| Germany |
| Italy   |

```
from sklearn.composer import ColumnTransformer
from sklearn.preprocessing import OneHotEncoder

...
ct = ColumnTransformer(
     transformers = [
         ("onehot", "OneHotEncoder(sparse=False)", [0])
       ], 
     remainder="passthrough")
...
```
| 0 | 1 | 2 |
|---|---|---|
| 1 | 0 | 0 |
| 0 | 1 | 0 |
| 0 | 0 | 1 |
## Representing text
## Representing image

# Linear Regression

## Multiple Linear Regression
[http://reliawiki.org/index.php/Multiple_Linear_Regression_Analysis#Example](http://reliawiki.org/index.php/Multiple_Linear_Regression_Analysis#Example)

## Miscellaneous
|Questions                              | Remarks |
|---------------------------------------|---------|
|LinearRegression vs LogisticRegression |         |