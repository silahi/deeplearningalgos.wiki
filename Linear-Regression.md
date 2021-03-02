# Welcome to the deeplearningalgos wiki!
## Introduction
This repository is intended to help you understand how  **Deep-learning** works by presenting you an implementation of them !
As a refresher , we will start by implementing some basic machine learning models like **Linear Regression, Logistic Regression and Soft-max Regression**.
We will implement the **model function, the cost function and the minimization function and gradient computation using _Stochastic Gradient Descent and Batch Gradient Descent_**

***

## 1. Linear Regression
In linear regression , the goal is to predict a target variable **y** called **Predictor** or **Dependent** variable from a vector of input values **Independent** variables <br/> 
* **The model function**

> ![The linear function](https://github.com/silahi/deeplearningalgos/blob/images/LinearRegressionImages/linear_function.PNG) 
where **x**  is e vector of features and **Theta** a vector of parameters

* **The Cost Function**

> ![The cost function](https://github.com/silahi/deeplearningalgos/blob/images/LinearRegressionImages/liner_cost_function.PNG)

* **Gradient (derivative) computing**

> ![Gradient computing](https://github.com/silahi/deeplearningalgos/blob/images/LinearRegressionImages/linear_cost_derivative.PNG)

* **Gradient Descent Rule**

> ![Gradient Descent](https://github.com/silahi/deeplearningalgos/blob/images/LinearRegressionImages/gradient_descent.PNG)
where **alpha** is the **learning rate**

* **For a single training example**

> ![Single training example](https://github.com/silahi/deeplearningalgos/blob/images/LinearRegressionImages/single_theta.PNG) 
***

## 2. Logistic Regression (binary logistic regression)
 
