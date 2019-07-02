                                       **Lab Assignment-1**

**Team Members:**

Rahul Dhamerla: 8

Ramya Boyapati: 6

**Youtube:** [Video link](https://youtu.be/1O5XOjblD-M)

**Introduction:** This lab assignment focus on to make one familiar with python and machine learning algorithms. AI is a sort of man-made consciousness (AI) that furnishes PCs with the capacity to learn without being expressly modified. AI centers around the advancement of Computer Programs that can change when presented to new information.

**Objective:** To implement below concepts:

1. Lists, Tuples, Sets and Dictionaries
2. String Operations.
3. Inheritance
4. Multiple Regression
5. Naive Bayes, SVM and KNN implementation
6. K-Means Clustering.

**Requirements:**

1. PyCharm IDE
2. Python 3.7

**Approaches/Methods:**
 
1. Dynamic input method was used but not the static one's.

2. Used numpy and pandas dataframe for data cleaning.

3. Performed RMSE and R2 calculation for evaluating classification algorithms.

**WorkFlow:**

**Task-1:** Create a dictionary with keys as names and values as list of (subjects, marks)in sorted order with the given data.

**Code:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/1.1.PNG)

**Output:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/1.2.PNG)

**Task-2:** Given a string, find the longest substrings without repeating characters along with the length as a tuple.

**Code:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/2.1.PNG)

**Output:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/2.2.PNG)

**Task-3:** Write a python program to create the following management systems. 

1. Airline Booking Reservation System (e.g. classes Flight, Person, Employee, Passenger etc.)

**Prerequisites:** 

a. Your code should show inheritance at least once. 

b. Your code should have one super call 

c. Use at least one private data member in your code. 

d. Create instances of all classes and show the relationship between them

**Code:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/3.1.PNG)
![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/3.2.PNG)
![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/3.3.PNG)

**Output:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/3.4.PNG)

**Task-4:** Create Multiple Regression by choosing a dataset of your choice (again beforeevaluating, clean the data set with the EDA learned in the class). Evaluate the model using RMSE and R2 and also report if you saw any improvement before and after the EDA.

**Observation:** After applying EDA on the correlated values, we observed that there is slight increase in the R-squared value and the resulted in the decrease of Root Mean Square Error value.

**Code:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/4.1.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/4.2.PNG)

**Output:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/4.3.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/4.4.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/4.5(with%20EDA).PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/4.6(EDA).PNG)

**Task-5:** Pick any dataset from the dataset sheet in the class sheet or online which includes both numeric and non-numeric features. 

a. Perform exploratory data analysis on the data set (like Handling null values, removing the features not correlated to the target class, encoding the categorical features, ...) 

b. Apply the three classification algorithms Naïve Baye’s, SVM and KNN on the chosen data set and report which classifier gives better result.

**Observation:** For the choosen dataset, SVM classifier gave a better accuracy rate.

**Code:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/5.1.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/5.2.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/5.3.PNG)

**Output:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/5.4.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/5.5.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/5.6.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/5.7.PNG)

**Task-6:** Choose any dataset of your choice. Apply K-means on the dataset and visualize the clusters using matplotlib or seaborn.

a. Report which K is the best using the elbow method.

b. Evaluate with silhouette score or other scores relevant for unsupervised approaches (before applying clustering clean the data set with the EDA learned in the class)

**Observation:** After applying the elbow method , we observed the number of clusters as 3 and applied K-means clustering accordingly and then plotted it using the "mpg" and "year" columns. 

**Code:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/6.1.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/6.2.PNG)

**Output:**

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/6.3.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/6.4.PNG)

![](https://raw.githubusercontent.com/rahuldhar123/Python-Programming/master/Lab-1/screenshots/6.5.PNG)

**Contributions:**

* Each team member contributed equally in the documentation and helped in search of datasets.

**Rahul Dhamerla,8:**

* Implemented logic for task 1 and task 3.
 
* Implemented K-means Clustering(task-6)

**Ramya Boyapati,6:**

* Implemented logic for task-2.

* Created Multiple Regression model(task-4) and implemented the trained classifier models like Naive baye's, SVM and KNN.

**Conclusion:**

We have understood and implemented the above mentioned concepts and created multiple regression and evaluated R2 and RMSE scores and classified trained models like Naive Baye's,SVM and KNN and applied kmeans clustering and plotted them. 