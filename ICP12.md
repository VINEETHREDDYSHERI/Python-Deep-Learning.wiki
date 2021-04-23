Welcome to In-class Programming Assignment-12

**Objective:** Training the Recurrent Neural Network(RNN) for classifying the Sentiment and Spam dataset. And also use of GridSearch for finding the best hyper-parameters that will improve performance of our model.  

**Implementation:**

1.Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”).


2.Apply GridSearchCV on the source code provided in the class.


3.Apply the code on spam dataset available in the source code (text classification on the spam.csv data set).


**Video link:** 

**Conclusion:** In these ICP12, I learned about the Recurrent Neural Network and how the weights update process takes place using the back propagation through time. Hyper-parameters like epochs and batchSize plays important in the accuracy of the algorithm. For these we can make use of GridSearch method to find the best hyper-parameters for our model.

The challenge I came across is while using the UseCase code which contains the incorrectly defined Input size (3,32,32) instead of (32,32,3) in the model definition. The CIFAR10 dataset contains images which are of size (32,32,3).