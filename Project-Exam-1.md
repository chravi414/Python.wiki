# Project-Exam 1
## INTRODUCTION

_Group work on Project based Exam-1 with the below team_

**Pranathi Nalluri-32**

**Ravindra Reddy Chennapareddy-9**

**Rahul Babu Bichinepally -5**

**Himaja Joginipally -20**

## Objectives

The objective of this project is to implement the different classification models on the given datasets and visualize the results.

# Approaches/Methods

Both supervised and unsupervised methods are involved in the approaches of the project.

# Workflow 

The work is split into individual tasks each and grouped them together in the final stage.Below is the explanation for each question:

## 1.Credit Card Fraud Detection

We have Explored the dataset given and applied SVC linear classification method to predict the valid transactions.

### Reading & Exploring the data

We imported the necessary libraries and explored the data by plotting the histogram plots of all the features and building a correlation matrix to check the highly correlated features.

![1](https://github.com/chravi414/Python/blob/master/Project/Images/1/Screenshot%20(73).png)

![1](https://github.com/chravi414/Python/blob/master/Project/Images/1/Screenshot%20(74).png)

![1](https://github.com/chravi414/Python/blob/master/Project/Images/1/Screenshot%20(75).png)

![1](https://github.com/chravi414/Python/blob/master/Project/Images/1/Screenshot%20(76).png)

![1](https://github.com/chravi414/Python/blob/master/Project/Images/1/Screenshot%20(77).png)

### Data Preparation:

We extracted the features and the target columns from the dataset and divided the data into testing and training sets.

![1](https://github.com/chravi414/Python/blob/master/Project/Images/1/Screenshot%20(120).png)

### Implementing the SVM model

Later we implemented the SVM model and predicted the result, calculated the accuracy score and got a score of 99.8%.

![1](https://github.com/chravi414/Python/blob/master/Project/Images/1/Screenshot%20(121).png)

We also built a classification report for the model.

### Visualization:

We plotted the visualization for the most relevant features of the data V2 & v25 of the dataset.

![1](https://github.com/chravi414/Python/blob/master/Project/Images/1/Screenshot%20(79).png)

### Handling Unbalanced Data:

As the fraud values in the dataset are very low when compared to the normal ones, this comes under the unbalanced dataset.To handle this, we can make use of Isolation Forest which is a technique used for implementing models for unbalanced dataset.

It isolates the outliers by randomly selecting a feature from dataset and then selects a random split value between the max and min values of that feature.

![1](https://github.com/chravi414/Python/blob/master/Project/Images/1/Screenshot%20(80).png)

![1](https://github.com/chravi414/Python/blob/master/Project/Images/1/Screenshot%20(81).png)

**We observed that the IsolationForest predicted 71 values as incorrect and has an accuracy of 99.75%.**

## 2.Customer Classifcation

We implemented the KMeans clustering model to group the customers based on their annual income and spending score.

### Data Preprocessing

We imported the required libraries and read the data, performed pre-processing of data like Scaling the data, dropping the unnecessary columns.

![1](https://github.com/chravi414/Python/blob/master/Project/Images/2/Screenshot%20(82).png)

![1](https://github.com/chravi414/Python/blob/master/Project/Images/2/Screenshot%20(83).png)

![1](https://github.com/chravi414/Python/blob/master/Project/Images/2/Screenshot%20(84).png)

### Elbow Method

We determined the value of K using the Elbow curve and decided the values as '5'.

![1](https://github.com/chravi414/Python/blob/master/Project/Images/2/Screenshot%20(85).png)

### Model Implementation

We implemented the model and trained using the scaled training data with 5 clusters.


### Model Evaluation:

We calculated the accuracy using the silhouette score method and got a score of 41.6%.

![1](https://github.com/chravi414/Python/blob/master/Project/Images/2/Screenshot%20(86).png)

### Visualization

We plotted the clusters of customers based on Annual Income & Spending Score.

![1](https://github.com/chravi414/Python/blob/master/Project/Images/2/Screenshot%20(87).png)

## 3. Weather Prediction

We implemented the Linear Regression model to predict the Temperature values using the remaining features like Humidity, Apparent Temperature, Precip Type which provided in the dataset.

### Reading & Exploring the Data:

We imported the required libraries and read the Dataset, performed few analysis of the data like checking for the null values and replacing them with most frequent values.

![1](https://github.com/chravi414/Python/blob/master/Project/Images/3/Screenshot%20(88).png)

Later we dropped the less relevant features like Summary, Daily Summary, Formatted Date and Loud cover from the dataset.


![1](https://github.com/chravi414/Python/blob/master/Project/Images/3/Screenshot%20(89).png)

![1](https://github.com/chravi414/Python/blob/master/Project/Images/3/Screenshot%20(90).png)

![1](https://github.com/chravi414/Python/blob/master/Project/Images/3/Screenshot%20(91).png)

![1](https://github.com/chravi414/Python/blob/master/Project/Images/3/Screenshot%20(92).png)

### Data Preparation:

We extracted the features,target from the dataset and divided the data into testing and training sets.

![1](https://github.com/chravi414/Python/blob/master/Project/Images/3/Screenshot%20(93).png)

### Model Implementation:
We implemented the Multiple Linear regression model and trained the model using the training data.Finally we predicted the data using the testing data.

![1](https://github.com/chravi414/Python/blob/master/Project/Images/3/Screenshot%20(94).png)

### Model Evaluation:
Finally we evaluated the model by calculating **the Mean Square Error and it has a value of 0.898. **

![1](https://github.com/chravi414/Python/blob/master/Project/Images/3/Screenshot%20(95).png)

### Visualization:
We Observed that Apparent Temperature, Humidity and Precip Type and plotted the visualizations for them.

![1](https://github.com/chravi414/Python/blob/master/Project/Images/3/Screenshot%20(96).png)

![1](https://github.com/chravi414/Python/blob/master/Project/Images/3/Screenshot%20(97).png)

![1](https://github.com/chravi414/Python/blob/master/Project/Images/3/Screenshot%20(98).png)

## 4.Spam Detection

By making use of the different NLTK text processing techniques like Lemmatization, StopWords removal, Punctuation removal, we implemented the Mutlinomizal NB model to predict whether the text is a spam or not.

### Reading Data and Preprocessing:

We imported the required NLTK libraries and defined separate methods for each processing technique and executed each one on the text.

![1](https://github.com/chravi414/Python/blob/master/Project/Images/4/Screenshot%20(111).png)

![1](https://github.com/chravi414/Python/blob/master/Project/Images/4/Screenshot%20(113).png)

### Implementing the Vectorization:

Once the pre-processing is completed, we implemented the TFIDF vectorization on the Text data(both test and train data).

![1](https://github.com/chravi414/Python/blob/master/Project/Images/4/Screenshot%20(114).png)

![1](https://github.com/chravi414/Python/blob/master/Project/Images/4/Screenshot%20(115).png)

### Model Implementation & Evaluation:

We implemented the Multinomial NB model on the vectorized data and trained the model.Finally we predicted the data and calculated the accuracy.**We got an accuracy of 86.7%.**

![1](https://github.com/chravi414/Python/blob/master/Project/Images/4/Screenshot%20(116).png)

![1](https://github.com/chravi414/Python/blob/master/Project/Images/4/Screenshot%20(117).png)

## 5. Adult Dataset classification

We used the Adult classification dataset which is combination of both numerical and categorical features.

### Dataset Description:

It consist of 14 Independent variables which include Age, Workclass, Final Weight, Education, Education Number of Years, Marital-status, Occupation, Relationship, Race, Sex, Capital-gain, Capital-loss, Hours-per-week, Native-country.The target variable is salary which has two values <=50K and >50K which indicates that the data is Binary classified.

### Reading the Data & Exploring:

We imported the necessary libraries and read the data, removed the empty values and performed the initial analysis of data like checking the value counts of the target column, Getting all the categorical columns for which we need to perform the Label Encoding.

![1](https://github.com/chravi414/Python/blob/master/Project/Images/5/Screenshot%20(118).png)

### Data Preparation:

We made use of Dummies method available in Pandas to encode the Categorical column values.To encode the Target column, we used LabelEconder.Later we splitted the data into testing and training sets.

![1](https://github.com/chravi414/Python/blob/master/Project/Images/5/Screenshot%20(107).png)

![1](https://github.com/chravi414/Python/blob/master/Project/Images/5/Screenshot%20(108).png)

### Model Implemnetations:

We implemented four models - GaussianNB, SVM (both linear & Non Linear Kernels) and KNN algorithm on this dataset and observed the accuracy score for each model.

![1](https://github.com/chravi414/Python/blob/master/Project/Images/5/Screenshot%20(109).png)

![1](https://github.com/chravi414/Python/blob/master/Project/Images/5/Screenshot%20(110).png)

![1](https://github.com/chravi414/Python/blob/master/Project/Images/5/Screenshot%20(107).png)

We observed the **accuracy is high in case of Gaussian NB model** when compared to all others.

**Among Linear Kernel SVM, Non Linear Kernel SVM, the accuracy is more for Non Linear Kernel SVM.**
