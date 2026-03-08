Helper class that generates a train-test-split based on a given feature matrix and label vector. 

```C++
TrainTestSplit(Matrix& x, Vector& y, double testSplit);
```

### Example usage
```C++
#include <jmll/data_preprocessing/train_test_split.hpp>
#include <jmll/core/matrix.hpp>
#include <jmll/core/vector.hpp>

int main() {
    using namespace jmll::data_preprocessing;
    using namespace jmll::core;

    // ...retrieve data
    Matrix x;
    Vector y;

    // Retrieve a TrainTestSplit class with test split % of 0.2
    TrainTestSplit data(x, y, 0.2);

    // Train a linear regression model using train data
    LinearRegression model;
    model.fit(data.xTrain, data.yTrain);

    // Predict labels using test data
    Vector yPred = model.predict(data.xTest);

    // Get accuracy score using test data
    double rSquared = model.evaluate(yPred, data.yTest);
}
```

### Public Members
- `TrainTestSplit.xTrain`: training feature matrix
- `TrainTestSplit.yTrain`: training label vector
- `TrainTestSplit.xTest`: testing feature matrix
- `TrainTestSplit.yTest`: testing label vector