# 1 Introduction
Dataset was obtained from UCI Machine Learning Repository ([https://archive.ics.uci.edu/ml/datasets/car+evaluation](https://archive.ics.uci.edu/ml/datasets/car+evaluation)). Car evaluation database was derived from a simple hierarchical decision model originally developed for a decision-making system. The model evaluates cars according to the six input attributes (buying, maint, doors, persons, lug_boot, safety). We want to study which factors will affect the decision making whether or not to accept a car. We will build a logistic regression model to predict the acceptability then evaluate the efficiency of the model. 

# 2 Attribute Information
![](https://github.com/louislau66/Used_Car_Evaluation_Python/blob/master/img/Picture1.png)

# 3 Explore dataset
* There’s no missing value.
* All columns have category values.
![](https://github.com/louislau66/Used_Car_Evaluation_Python/blob/master/img/Picture2.png)
![](https://github.com/louislau66/Used_Car_Evaluation_Python/blob/master/img/Picture3.png)

# 4 Acceptability distribution
![](https://github.com/louislau66/Used_Car_Evaluation_Python/blob/master/img/Picture4.png)

# 5 Correlation of dataset
* Highest negative correlation: Persons_2 & Safety_low
* Highest positive correlation: Safety_high
![](https://github.com/louislau66/Used_Car_Evaluation_Python/blob/master/img/Picture5.png)

# 6 Acceptability by seats
The rejection ratio of cars with 2 seats is 100%!
![](https://github.com/louislau66/Used_Car_Evaluation_Python/blob/master/img/Picture6.png)

# 7 Acceptability by safety
The rejection ratio of cars with major safety concern is 100%!
![](https://github.com/louislau66/Used_Car_Evaluation_Python/blob/master/img/Picture7.png)

# 8 Logistic Regression
![](https://github.com/louislau66/Used_Car_Evaluation_Python/blob/master/img/Picture8.png)

# 9 Decision Tree
![](https://github.com/louislau66/Used_Car_Evaluation_Python/blob/master/img/Picture9.png)





