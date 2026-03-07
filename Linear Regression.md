Fits a linear model on the data such that it minimises the residual sum of squares. That is,

$$ \hat{y} = \beta_0 + \beta_1x_1 + \beta_2x_2 + \cdots + \beta_px_p$$

where $p$ is the number of predictors. 

```C++
LinearRegression<FittingPolicy, EvaluationMetric> model;
```

### Public Methods
```C++ 
void fit(Matrix& x, Vector& y);
```
Fits the model and estimates the coefficients using the given feature matrix and label vector. 

```C++
Vector predict(Matrix& x);
```
Predicts labels using a given feature matrix and the estimated coefficients


```C++
double evaluate(Vector& yPred, Vector& yTrue);
``` 
Returns an evaluation statistic, such as $R^2$ based on true and predicted values of the label vector.

```C++
double crossValidate(Matrix& x, Vector& y, int numOfFolds)
```
Performs $k$-fold cross-validation using the given feature matrix and label vector as training data, returning an average test statistic amongst all folds.


### Usage Example
```C++
#include <jmll/core/matrix.hpp>
#include <jmll/core/vector.hpp>
#include <jmll/models/linear_regression.hpp>

int main() {
    using namespace jmll::core;
    using namespace jmll::models;

    // Retrieve data
    Dataset bostonDataset = getBostonDataset();
    Matrix xTrain = bostonDataset.xTrain;
    Matrix xTest = bostonDataset.xTest;
    Vector yTrain = bostonDataset.yTrain;
    Vector yTest = bostonDataset.yTest;

    // Instantiate and fit model
    LinearRegression model;
    model.fit(xTrain, yTrain);

    // Get predictions on test data
    Vector yPred = model.predict(xTest);

    // Get R Squared Value based on predictions
    double score = model.evaluate(yPred, yTest);

    std::cout << "R Squared Value: " << score << endl;
}
```

Here we are retrieving the [Boston]() dataset which gives us a train-test split that we can use to fit the linear regression model to consequently make predictions and get an R squared value to evaluate how well our model fits the data.

### Fitting Policies
There are several available methods to estimate coefficients $\beta = (\beta_0 + \beta_1 + \cdots + \beta_p)$. 

**Ordinary Least Squares**

Estimates coeffcients by minimising the residual sum of squares. That is,

$$
\min_{\beta} \sum_{i = 1}^n (y_i - \hat{y_i})^2
$$

```C++
#include <jmll/models/linear_regression.hpp>
#include <jmll/models/tuning/fitting_policy.hpp>

int main() {
    using namespace jmll::models;
    using namespace jmll::models::tuning;

    // ... retrieve data

    // Instantiate Linear Regression class using ordinary least squares
    // fitting policy
    LinearRegression<OLS> model;
    model.fit(xTrain, yTrain);
    ...

    // Can also leave out <OLS> as OLS is the fitting policy by default
    LinearRegression model;
    model.fit(xTrain, yTrain);
}
```

**Ridge Regression**

Estimate coefficients by minimising

$$
\sum_{i = 1}^n (y_i - \hat{y_i})^2 + \lambda\sum_{j = 1}^p \beta_j^2
$$

where $\lambda \geq 0$ is a tuning parameter. As with least squares, ridge regression seeks coefficient estimates that fit the data well by making the RSS small, however applies a shrinkage penalty shrinking the estimates of $\beta_j$ towards zero.

```C++
LinearRegression<Ridge>(double lambda);
```

```C++
#include <jmll/models/linear_regression.hpp>
#include <jmll/models/tuning/fitting_policy.hpp>

int main() {
    using namespace jmll::models;
    using namespace jmll::models::tuning;

    // ... retrieve data

    // Instantiate Linear Regression using Ridge regression
    // Here we must pass our tuning parameter lambda as the first argument
    double lambda = 1.5;
    LinearRegression<Ridge> model(lambda);
}
```

### Evaluation Metrics
The linear regression can utilise several different evaluation metrics which can be useful for methods such as `.evaluate()` and `.crossValidate()`. For a list of all regression metrics with example usage, see the [Regression Metrics](https://github.com/johnpioc/ml-from-scratch-cpp/wiki/Regression-Metrics) page.