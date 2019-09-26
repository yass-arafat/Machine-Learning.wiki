Welcome to the Logistic Regression wiki!

## What is Logistic Regression?
- Linear regression predictions are continuous values (i.e., rainfall in cm), logistic regression predictions are discrete values (i.e., whether a student passed/failed) after applying a **transformation function**.
- Logistic regression is best suited for **binary classification**: data sets where y = 0 or 1, where 1 denotes the default class. For example, in predicting whether an event will occur or not, there are only two possibilities: that it occurs (which we denote as 1) or that it does not (0). So if we were predicting whether a patient was sick, we would label sick patients using the value of 1 in our data set
- Logistic regression is named after the transformation function it uses, which is called the **logistic function** h(x)= 1/ 1 / (1 + e^-value). This forms an S-shaped curve.
- In logistic regression, the **output takes the form of probabilities** of the default class (unlike linear regression, where the output is directly produced). As it is a probability, the output lies in the range of 0-1. So, for example, if we’re trying to predict whether patients are sick, we already know that sick patients are denoted as 1, so if our algorithm assigns the score of 0.98 to a patient, it thinks that patient is quite likely to be sick.

![Logistic Regression to determine if a tumor is malignant or benign. Classified as malignant if the probability h(x)>= 0.5.](https://www.dataquest.io/wp-content/uploads/2019/01/Logistic-Function.png)

[Fig: Logistic Regression to determine if a tumor is malignant or benign. Classified as malignant if the probability h(x)>= 0.5.](https://athemathmo.github.io/2016/03/07/rusty-machine.html)