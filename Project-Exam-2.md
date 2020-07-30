# Project-Exam 2
## INTRODUCTION

_Group work on Project based Exam-2 with the below team_

**Pranathi Nalluri-32**

**Ravindra Reddy Chennapareddy-9**

**Rahul Babu Bichinepally -5**

**Himaja Joginipally -20**

## Objectives

The objective of this project is to implement the different Artificial Neural Network, Convolutional Neural Network and Recurrent Neural Network models on the given datasets and measure the performance metrics like Accuracy and Loss.

# Approaches/Methods

We implemented Text classification using CNN, LSTM models, Image classification using CNN, Text generation using LSTM and Image encoding and reconstruction using Auto Encoders and PCA.

# Workflow 

We divided the work equally among the team members and below includes the detailed process of each part.

# Task 1 : Text Classification on Review Dataset using CNN

We implemented a CNN model with and without embedding layer to classify the review text and observed the performance in both the cases.

Steps Followed:

## 1. Importing & Data processing :

We imported the required libraries,the dataset and performed the data processing like converting the text to lower case, removing the punctuation and also performed the Lemmatization on the data to get the root form of the words based on the context.

![1](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%201/Screenshot%20(343).png)

![1](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%201/Screenshot%20(344).png)

![1](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%201/Screenshot%20(345).png)

![1](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%201/Screenshot%20(346).png)


## 2. Tokenization & Padding of Data:

Once the data is formatted, we applied the tokenization on the data to convert the text to vector form and also applied the padding in order to have all the sequences of equal length.

![1](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%201/Screenshot%20(347).png)

And also we converted the Target class dataset into categorical values using the to_categorical util library.

![1](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%201/Screenshot%20(348).png)

## 3. Model Implementation:

Once we got all the data formatted and tokenized, we implemented a Sequential Model with Convolutional 1D Layer with the configuration of Number of filters as 8 with each filter of size 3.

![1](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%201/Screenshot%20(349).png)

We also added the Pooling layer in order to reduce the dimensions of the input text.

Once the convolution and pooling layers are added, we added the flatten layer and a Dense output layer.

Later we complied and trained the model using the Data that we formatted in previous steps.


![1](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%201/Screenshot%20(350).png)

## 4. Accuracy & Loss:

**With the CNN, we got a validation accuracy of 89.19% and a validation loss of 0.69.**

![1](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%201/Screenshot%20(351).png)

## CNN with Embedding Layer:

Later we added an Embedding layer to the model to check the performance of the model, for this we considered an embedding dimension of 100 and a vocabulary size of 20000.

![1](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%201/Screenshot%20(352).png)

![1](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%201/Screenshot%20(353).png)

**The accuracy with Embedding layer is 65.31% and the loss is 1.09.**

After applying the embedding layer the validation accuracy got decreased and validation loss increased **indicating the model is overfitting on the **training data and is not trained in a generalized manner.

![1](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%201/Screenshot%20(354).png)

## Steps to avoid Overfitting:

As seen, the model is overfitting the data to avoid this we can add Drop out layers to the Model which is an easy and efficient way to avoid the problem of overfitting. **The dropout layer randomly drops some of the connections between layers which helps to prevent overfitting.**

![1](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%201/Screenshot%20(355).png)

![1](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%201/Screenshot%20(356).png)

![1](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%201/Screenshot%20(357).png)

After adding a Dropout layer we measured the loss & accuracy, **the loss decreased to 0.88** which indicates the model is trained in more generalized way.


## Task 2 : Text classification using LSTM 

* Import the required libraries

* Get the train and test data from fetch_20newsgroups dataset

![2](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%202/1.jpeg)

* Tokenize the sentences into 10000 words and Updating internal vocabulary based on a list of texts

* Transforming each text in texts to a sequence of integers

* Getting the unique words using word_index of tokenizer and truncating the sentences using pad_sequences()

* Converting the data into Categorical data and check the shape of both the data

![2](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%202/2.jpeg)

* Split the data into test and train data

* Create a LSTM model and check the summary of the model

![2](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%202/3.jpeg)

* Check if the Train and test data shape are compatible with the model

If not Reshape the data using numpy and create the history object for the model using the validation data 

![2](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%202/4.jpeg)

After we train the model evaluate the model to get the loss and accuracy 

![2](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%202/5.jpeg)

### Including Embedding layer in the design model

* Split the cleaned data into test and train data

* Create a model including the Embedded layer with embedding_length as 64 and check for the summary of the model

![2](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%202/6.jpeg)

* Train the model using the validation data with test and train data

![2](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%202/7.jpeg)

* After we train the model use the model to evaluate and get the loss and accuracy after adding the embedding layer

![2](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%202/8.jpeg)


Comparing we see raise in both loss and accuracy when added an embedding layer

### Plotting the Loss curve

* Import Matplotlib to plot the loss 

* Use the history object of the model to plot the loss curve after adding the embedding layer

![2](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%202/9.jpeg)

## Task 3: Image classification using CNN

 The task is to implement image classification with CNN model for the given datasets.
Firstly, we have imported the required libraries and following that datasets are imported. Then we have written a code to get the total number of images in the set and distributed them based on the class of the image. Then, we have plotted a graph to show the number of images in each class.

![3](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%203/1.png)

![3](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%203/2.png)

![3](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%203/3.png)

Then we have read the data in the sets and converted them into numpy arrays. Also shuffled the data.

![3](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%203/4.png)

Later, we have encoded the target class and converted them to categorical values. Then we split the data into train and test data. Then the model is created.

![3](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%203/5.png)

![3](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%203/6.png)

Then, we compile the model and train it with giving epochs = 10.

![3](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%203/7.png)

Here, we have predicted the value using test set and converted them into labels. Following that accuracy has been calculated.

![3](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%203/8.png)

Here, the output has been visualized.

![3](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%203/9.png)

![3](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%203/10.png)


### Scaling the Data

Afterwards, we have repeated the entire process after scaling the dataset.

![3](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%203/11.png)

![3](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%203/12.png)

![3](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%203/13.png)

![3](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%203/14.png)

It is visible the after scaling the data the prediction and accuracy value have increased.

## Task 4: Text Generation using LSTM

Use New York Times Comments and Headlinesto train a text generation language model which can be used to generate News Headlines

Step-1: we need to import the required libraries

![4](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%204/1.png)

Step-2: Load the dataset of Newyork_Headlines.

![4](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%204/2.png)

Step-3:The Dataset is Preprocessed,By performing Text cleaning which includes Removing of puntuations and Lower Casting all the words in the dataset.

![4](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%204/3.png)

Step-4:Next we need to tokenize the data, which can be used to obtain the tokens and their index.So that every text document in the dataset is converted into sequence of tokens.

![4](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%204/4.png)

Step-5:We need to pad the Sequence of Tokens such that all the sequences are in the same size.

![4](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%204/5.png)

Step-6:Create the Sequential Model and Layers are created and The model is trained with data

![4](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%204/6.png)

![4](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%204/7.png)

Step-7:The Function generate_txt is used to predict the next word based on the input words.We have first tokenized the seed text, pad the sequences and pass it into the trained model to get predicted word.

![4](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%204/8.png)

## Task 5: Image Classification using AutoEncoder

We implemented the AutoEncoder on the CIFAR 10 dataset and the output of the auto encoder is given as input to the CNN model.

### Data Processing:

we loaded the CIfar 10 dataset and performed the scaling on the data and also converted the target classes to categorical values.

![5](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/Screenshot%20(359).png)

![5](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/Screenshot%20(360).png)

### Auto Encoder Implementation:

We implemented the Auto Encoder with one hidden layer of encoding dimension 128 and a decoded layer.

![5](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/Screenshot%20(361).png)

We compiled and trained the model, finally we predicted the classes for few test images and plotted the input, reconstructed version of the images.

![5](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/Screenshot%20(362).png)

![5](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/Screenshot%20(363).png)

### CNN Model Implementation:

The outputs of AutoEncoder are reshaped in order to provide them as the input to the CNN model.

![5](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/Screenshot%20(364).png)

![5](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/Screenshot%20(365).png)

The CNN model is complied and trained the data, measured the Loss & Accuracy.**We got the Accuracy of 48.53%.**

![5](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/Screenshot%20(366).png)

![5](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/Screenshot%20(367).png)

![5](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/Screenshot%20(368).png)

![5](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/Screenshot%20(369).png)

### PCA Implementation

Import the required libraries

![](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/1.jpeg)

* Load the train and test data from cifar10 and one hot encode the outputs

* perform a transpose reshape from (3,32,32) to (32,32,3), normalize the data and them reshape them to fit the model

![](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/2.jpeg)

Instantiate PCA, apply PCA on the train data and Transform the data using PCA

![](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/3.jpeg)

create a model using CNN and compile the model

![](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/4.jpeg)

![](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/5.jpeg)

Train the PCA transformed data using the model compiled and evaluate the model to get the loss and accuracy

![](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/6.jpeg)

Plot the loss and accuracy using Matplotlib

![](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/7.jpeg)

Save the model for further use and plot 8 reconstructed images that will be predicted

![](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/8.jpeg)

Using the model predict labels from CNN for images above and plot the images

![](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/9.jpeg)

![](https://github.com/chravi414/Python/blob/master/Project%20Exam%202/Documentation/Task%205/10.jpeg)

