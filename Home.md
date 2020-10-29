**Welcome to the datasc wiki!**

# Regression analysis
In statistical modeling, regression analysis is a set of statistical processes for estimating the relationships between a dependent variable and one or more independent variables. 
Yi=f(Xi, b) + ei
* > Yi	=	dependent variable
* > f()	=	function
* > Xi	=	independent variable
* > b	=	unknown parameters
* > ei	=	error terms

## **Linear Regression with Python**
Basic Steps of Machine learning in linear regression
> 1. Training
> 2. Predict

Okay, we will use 4 libraries such as numpy and pandas to work with data set, sklearn to implement machine learning functions, and matplotlib to visualize our plots for viewing:

> *  `import numpy as np`
> *  `import matplotlib.pyplot as plt`
> *  `import pandas as pd`
> *  `# Importing the dataset`
> *  `dataset = pd.read_csv('salary_data.csv')`
> *  `X = dataset.iloc[:, :-1].values #get a copy of dataset exclude last column`
> *  `y = dataset.iloc[:, 1].values #get array of dataset in column 1st`

Code explanation:
dataset: the table contains all values in our csv file
X: the first column which contains Years Experience array
y: the last column which contains Salary array
Next, we have to split our dataset (total 30 observations) into 2 sets: training set which used for training and test set which used for testing:

>*  `# Splitting the dataset into the Training set and Test set`
>*  `from sklearn.model_selection import train_test_split `
>*  `X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=1/3, random_state=0)`

_Code explanation:_
test_size=1/3: we will split our dataset (30 observations) into 2 parts (training set, test set) and the ratio of test set compare to dataset is 1/3 (10 observations will be put into the test set. You can put it 1/2 to get 50% or 0.5, they are the same. We should not let the test set too big; if it’s too big, we will lack of data to train. Normally, we should pick around 5% to 30%.
train_size: if we use the test_size already, the rest of data will automatically be assigned to train_size.
random_state: this is the seed for the random number generator. We can put an instance of the RandomState class as well. If we leave it blank or 0, the RandomState instance used by np.random will be used instead.

_We already have the train set and test set, now we have to build the Regression Model:_
> * # Fitting Simple Linear Regression to the Training set
> * from sklearn.linear_model import LinearRegression
> * regressor = LinearRegression()
> * regressor.fit(X_train, y_train)

Code explanation:
regressor = LinearRegression(): our training model which will implement the Linear Regression.
regressor.fit: in this line, we pass the X_train which contains value of Year Experience and y_train which contains values of particular Salary to form up the model. This is the training process.

Let’s visualize our training model and testing model:

> * # Visualizing the Training set results
> * viz_train = plt
> * viz_train.scatter(X_train, y_train, color='red')
> * viz_train.plot(X_train, regressor.predict(X_train), color='blue')
> * viz_train.title('Salary VS Experience (Training set)')
> * viz_train.xlabel('Year of Experience')
> * viz_train.ylabel('Salary')
> * viz_train.show()

> * # Visualizing the Test set results
> * viz_test = plt
> * viz_test.scatter(X_test, y_test, color='red')
> * viz_test.plot(X_train, regressor.predict(X_train), color='blue')
> * viz_test.title('Salary VS Experience (Test set)')
> * viz_test.xlabel('Year of Experience')
> * viz_test.ylabel('Salary')
> * viz_test.show()


> * # Predicting the result of 5 Years Experience
> * y_pred = regressor.predict(5)

> * # Predicting the Test set results
> * y_pred = regressor.predict(X_test)

## Testing the performance of predictions:
from sklearn import metrics
> * Mean absolute error
`metrics.mean_absolute_error(y_test, predictions)`

> * Mean squared error
`metrics.mean_squared_error(y_test, predictions)`

> * Root mean squared error
`np.sqrt(metrics.mean_squared_error(y_test, predictions))`
