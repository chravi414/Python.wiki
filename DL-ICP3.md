# Deep Learning Lesson3 : Word Embedding

In this ICP we worked on applying word embedding layer to the Sequential Keras model to analyze the text.

## Use Case : Sentiment Analysis on the IMDB dataset

## Task 1: Mistakes in the Source Code

There are three mistakes in the given source code.

1. The input dimension value is missing and since we have 2000 number words, the input_dim is given as 2000.

2. The output neurons should be 3 as there are three values in the target column of dataset.

3. The activation function should be Softmax as it works better for the Multi class classification compared to Sigmoid.

![1](https://github.com/chravi414/Python/blob/master/DL-ICP3/Images/Screenshot%20(170).png)

![1](https://github.com/chravi414/Python/blob/master/DL-ICP3/Images/Screenshot%20(171).png)

## Task 2: Applying the Embedding Layer

We applied the one embedding layer and observed the Loss and Accuracy values. **The Loss value decreased from 1.05 to 0.95 and Accuracy value dropped from 0.50 to 0.49.**

![1](https://github.com/chravi414/Python/blob/master/DL-ICP3/Images/Screenshot%20(173).png)

![1](https://github.com/chravi414/Python/blob/master/DL-ICP3/Images/Screenshot%20(174).png)

## Task 3: Use Case : 20_newsgroup data set

We applied the same process for the News group dataset and calculated the Accuracy and Loss values.

![1](https://github.com/chravi414/Python/blob/master/DL-ICP3/Images/Screenshot%20(177).png)

![1](https://github.com/chravi414/Python/blob/master/DL-ICP3/Images/Screenshot%20(178).png)

![1](https://github.com/chravi414/Python/blob/master/DL-ICP3/Images/Screenshot%20(179).png)

## Bonus:

## Task 1: Loss and Accuracy Curve

We plotted the loss and accuracy curve for all the models.

![1](https://github.com/chravi414/Python/blob/master/DL-ICP3/Images/Screenshot%20(172).png)

![1](https://github.com/chravi414/Python/blob/master/DL-ICP3/Images/Screenshot%20(175).png)

![1](https://github.com/chravi414/Python/blob/master/DL-ICP3/Images/Screenshot%20(181).png)

## Task 2: Predicting the Sample data

We provided a sample test data to model and predicted the value using the predict class method, compared with the actual value.

![1](https://github.com/chravi414/Python/blob/master/DL-ICP3/Images/Screenshot%20(176).png)

![1](https://github.com/chravi414/Python/blob/master/DL-ICP3/Images/Screenshot%20(180).png)


