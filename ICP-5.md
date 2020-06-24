# Python ICP 5 - Regression Algorithms

In this ICP, we worked on the implementing the Multiple linear regression model for the given dataset where we need to predict the quality value based on the different features.And also worked on deleting the outlier data from the given dataset using the quantile method.

## Outlier Removal

**The outlier is an observation point that is distant from other observations.**

1) Imported the required libraries like pandas, numpy and matplotlib.

2) Read the dataset (csv) file into DataFrame using the Pandas read_csv method.

![1_1](https://github.com/chravi414/Python/blob/master/ICP5/Output/Screenshot%20(17).png)

3) Once the data is imported, we selected the features GarageArea in which we need to remove the the outliers.We can use the scatter plot to observe the outliers.

4) To remove the outliers, we used the quantile method available in Pandas to which we pass the lower and upper boundaries and it returns the values from the column for those boundaries.
We use this as the cut off and will eliminate the outliers if the value is less than the lower cut off and more than the higher cut off.

![1_2](https://github.com/chravi414/Python/blob/master/ICP5/Output/Screenshot%20(18).png)

## Multiple Linear Regression

Regression is a method used to predict the future value based on the past data. For the Multiple linear regression, there will be many independent features which effect the Dependent variable or target.

For the given dataset, to develop the Multiple linear regression model we used the LinearRegression class available in scikit-learn library.

Once the required libraries and dataset are imported, we check for the null values in the dataset and also the top 3 correlated features which effect the target more.

![2_1](https://github.com/chravi414/Python/blob/master/ICP5/Output/Screenshot%20(19).png)

Later we split the entire data into two sets Training and testing sets, using the training set we train the model and once the model is trained, we make use of testing data to predict the data.

![2_2](https://github.com/chravi414/Python/blob/master/ICP5/Output/Screenshot%20(20).png)

We can compare the predicted data with actual values and can calculate the RMSE(root mean square error) and R2 score.

![2_3](https://github.com/chravi414/Python/blob/master/ICP5/Output/Screenshot%20(21).png)
