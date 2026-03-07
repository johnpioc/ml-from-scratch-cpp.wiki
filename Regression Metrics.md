Different metrics can be used for regression models for three main reasons:

- **Model Performance Evaluation**: calling `.evaluate()` on a regression model will return the given metric
- **Cross Validation**: calling `.crossValidate()` on a regression model will return the average of the given metric across `k` folds
- **Model Selection**: calling `.get()` for a given [Grid Searcher]() class will use the given metric to evaluate the best model to return

Regression metrics can be accessed by including the following `.hpp` file:
```C++
#include <jmll/models/tuning>
using namespace jmll::models::tuning;
```

The following examples will use the `LinearRegression` model fit using ordinary least squares to showcase how different metrics can be specified.

### $R^2$ Statistic
An $R^2$ statistic that is close to 1 indicates that a large proportion of the variability in the response is explain by the regression model, whilst a number near 0 indicates that the regression model does not explain much of the variability in the response. It is given by

$$
R^2 = \frac{TSS - RSS}{TSS}
$$

where

$$
TSS = \sum_{i = 1}^n (y_i - \bar{y})^2
$$

$$
RSS = \sum_{i = 1}^n (y_i - \hat{y}_i)^2
$$

```C++
LinearRegression<OLS, RSquared> model;
```

### Mallows $C_p$
Adds a penalty to the training RSS in order to adjust for the fact that the training error tends to underestimate the test error. It is given by

$$
C_P = \frac{1}{n}(RSS + 2d \hat{\sigma}^2)
$$

where $d$ is the number of predictors/

```C++
LinearRegression<OLS, MallowsCp> model;
```

### Akaike Information Criteria (AIC)
Balances goodness-of-fit against the complexity of the model. It includes a penalty term ($2d$) to discourage overfitting. It is given by

$$
AIC = n \log\left(\frac{RSS}{n}\right) + 2d
$$

```C+++
LinearRegression<OLS, AIC> model;
```

### Bayesian Information Criteria (BIC)
Applies a stronger penalty to AIC, favouring simpler and more parsimonious models especially with large datasets. It is given by

$$
BIC = \frac{1}{n}(RSS + \log(n)d\hat{\sigma}^2)
$$

```C++
LinearRegression<OLS, BIC> model;
```

### Adjusted $R^2$
A variation of $R^2$ that adds a penalty for adding useless predictors, only increasing if the new predictor significantly improves the model. It is given by

$$
\text{Adjusted } R^2 = \frac{RSS / (n - d - 1)}{TSS / (n - 1)}
$$

```C++
LinearRegression<OLS, AdjustedRSquared> model;
```

