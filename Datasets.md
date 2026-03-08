Utility functions that return a [TrainTestSplit]() class based on popular datasets. Can be accesed by including the following:

```C++
#include <jmll/data_preprocessing/datasets.hpp>
```

### Boston Housing Dataset
The Boston Housing Dataset is derived from information collected by the U.S. Census Service concering housing in the area of Boston, MA. The following describes the dataset columns:

- `CRIM`: per capita crime rate by town
- `ZN`: proportion of residential land zoned for lots over 25,000 sq.ft.
- `INDUS`: proprotion of non-retail business acres per town
- `CHAS`: Charles River dummy variable (1 if tract bounds river; 0 otherwise)
- `NOX`: nitric oxides concentration (parts per 10 million)
- `RM`: average number of rooms per dwelling
- `AGE`: proportion of owner-occupied units prior to 1940
- `DIS`: weighted distances to five Boston employment centres
- `RAD`: index of accesibility to radial highways
- `TAX`: full-value property tax rate per $10,000
- `PTRATIO`: pupil-teacher ratio by town
- `B`: 1000(Bk - 0.63)^2 where Bk is the proportion of blacks by town
- `LSTAT`: % lower status of the population
- `MEDV`: median value of owner-occupied homes in $1000's

```C++
TrainTestSplit getBostonData(double testSplit);
```