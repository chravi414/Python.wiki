# Python - ICP4 Wiki

In this ICP, we worked on implementing the classification algorithms like K Nearest Neighbours, Support Vector Machine and Gaussian Naive Bayes method using the Scikit Learning library.

## Titanic Dataset:
     
    Using the titanic dataset we analyzed the correlation between the features 'Sex' and 'Survival chance'.
![Titanic](https://github.com/chravi414/Python/blob/master/ICP4/Output/Screenshot%20(11).png)

## Glass Dataset:

### 1) Naive Bayes Method:

     We used the Gaussian NB method to predict the Type of Glass by following the steps:

      a) Importing the necessary libraries from sklearn and reading the files using the Pandas. We also format the data like Features and Class.

![Gaussian-import](https://github.com/chravi414/Python/blob/master/ICP4/Output/Screenshot%20(13).png)

      b) Then using the train_test_split method of sklearn, we divide the entire data into training and testing datasets.

      c) We train the Gaussian model with the training data and make use of testing data to predict the value.Once the predictions are done, we calculate the Accuracy score using the testing data and predicted data.

![Gaussian-model](https://github.com/chravi414/Python/blob/master/ICP4/Output/Screenshot%20(15).png)

### 2) Support Vector Machine Algorithm:
     
     For this we used the SVM method to predict the type of glass.
    
     We followed the same steps as the Gaussian method and made use of SVM model instead of Gaussian method to predict the type of glass.

![SVM](https://github.com/chravi414/Python/blob/master/ICP4/Output/Screenshot%20(14).png)


**Compared the two models and observed that the Linear SVM has better accuracy compared to Gaussian NB as the Naive Bayes treats all features as independent, whereas SVM looks at the interactions between them to a certain degree**





