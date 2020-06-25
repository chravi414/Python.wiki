# KMeans Clustering

In this ICP, we implemented the KMeans clustering on the dataset provided by scaling ,applying PCA on the data and compared the scores in each case.

## KMeans Model on Raw Data

1) We replaced the null values in the data with mean and then determined the number of clusters using the Elbow algorithm.

![1_1](https://github.com/chravi414/Python/blob/master/ICP6/Images/Screenshot%20(22).png)

![1_2](https://github.com/chravi414/Python/blob/master/ICP6/Images/Screenshot%20(23).png)

2) Then we implemented the KMeans clustering alogorithm with the value determined from above method.

3) Once the model is trained and predicted the clusters, we calculated the scores using the silhouette score method.

![1_3](https://github.com/chravi414/Python/blob/master/ICP6/Images/Screenshot%20(24).png)

## KMeans Model on Scaled Data

Now we implemented scaling on the data using StandardScaler method and then repeated the same procedure to calculate the score.

![1_4](https://github.com/chravi414/Python/blob/master/ICP6/Images/Screenshot%20(25).png)

## KMeans Model after Applying PCA on raw data

Now we implemented PCA on the data and repeated the same procedure to calculate the score.

![1_5](https://github.com/chravi414/Python/blob/master/ICP6/Images/Screenshot%20(26).png)

## KMeans Model after Applying PCA on Scaled data

Now we implemented PCA on the scaled data and repeated the same procedure to calculate the score.

![1_6](https://github.com/chravi414/Python/blob/master/ICP6/Images/Screenshot%20(26).png)

## Comparison of scores

After implementing the models and calculating the scores, we compared the four results and the observed that the score with PCA is more than the score with raw data.

![1_7](https://github.com/chravi414/Python/blob/master/ICP6/Images/Screenshot%20(27).png)

## Visualizing the Results

![1_8](https://github.com/chravi414/Python/blob/master/ICP6/Images/Screenshot%20(28).png)
 

