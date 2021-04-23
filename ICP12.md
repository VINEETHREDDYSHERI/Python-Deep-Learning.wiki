Welcome to In-class Programming Assignment-12

**Objective:** Training the Recurrent Neural Network(RNN) for classifying the Sentiment and Spam dataset. And also use of GridSearch for finding the best hyper-parameters that will improve performance of our model.  

**Implementation:**

**1.Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”).**

After loading the dataset, consider only **text** and **sentiment** columns for training the model. Perform pre-processing task on the **text** column for instance like converting all the characters to lower case and making using of Regular expression to remove unwanted data like @ / ' # . etc and also "rt" string. Converting the sentence to the vector format and use padding method to add extra zero's for maintaining the input vector of same size. Create the model using Word Embedding, LSTM RNN and Dense layer. After training the model for 10 epochs, the model was able to achieve 86% accuracy on training dataset and 65% accuracy on test dataset. Saved the model using using save() method of the model. Loaded the saved model using the load_model() that takes the model file name as the parameter which is part of the Keras.model package.

The model was able to predict given sentence sentiment as POSITIVE with 93.37% certainty.

![Question1-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab12/screenshots/Question1-1.png)

![Question1-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab12/screenshots/Question1-2.png)

![Question1-3](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab12/screenshots/Question1-3.png)

![Question1-4](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab12/screenshots/Question1-4.png)

![Question1-5](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab12/screenshots/Question1-5.png)

![Question1-6](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab12/screenshots/Question1-6.png)


**2.Apply GridSearchCV on the source code provided in the class.**

After loading the dataset, consider only **text** and **sentiment** columns for training the model. Perform pre-processing task on the **text** column for instance like converting all the characters to lower case and making using of Regular expression to remove unwanted data like @ / ' # . etc and also "rt" string. Converting the sentence to the vector format and use padding method to add extra zero's for maintaining the input vector of same size. Create the model using Word Embedding, LSTM RNN and Dense layer.

Trying the find out the best hyper-parameter like **Batch size** and **Epochs** form the list [16,32,64] and [1,2,3] respectively. After the fitting training dataset on GridSearch algorithm with model and parameters list. The algorithm given the best **Batch size is 64** and **epochs is 3** with accuracy of 68.05%.

![Question2-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab12/screenshots/Question2-1.png)

![Question2-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab12/screenshots/Question2-2.png)

![Question2-3](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab12/screenshots/Question2-3.png)

![Question2-4](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab12/screenshots/Question2-4.png)

![Question2-5](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab12/screenshots/Question2-5.png)


**3.Apply the code on spam dataset available in the source code (text classification on the spam.csv data set).**

After loading the SPAM dataset, consider only **v1** and **v2** columns for training the model. Perform pre-processing task on the **v2** column for instance like converting all the characters to lower case and making using of Regular expression to remove unwanted data like @ / ' # . etc. Converting the sentence to the vector format and use padding method to add extra zero's for maintaining the input vector of same size. Create the model using Word Embedding, LSTM RNN and Dense layer. After training the model for 5 epochs, the model was able to achieve 99.81% accuracy on training dataset and 98.1% accuracy on test dataset. Saved the model using using save() method of the model. Loaded the saved model using the load_model() that takes the model file name as the parameter which is part of the Keras.model package.

Trying the find out the best hyper-parameter like **Batch size** and **Epochs** form the list [32,64] and [2,3] respectively. After the fitting training dataset on GridSearch algorithm with model and parameters list. The algorithm given the best **Batch size is 32** and **epochs is 2** with accuracy of 97.99%.

![Question3-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab12/screenshots/Question3-1.png)

![Question3-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab12/screenshots/Question3-2.png)

![Question3-3](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab12/screenshots/Question3-3.png)

![Question3-4](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab12/screenshots/Question3-4.png)

![Question3-5](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab12/screenshots/Question3-5.png)

![Question3-6](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab12/screenshots/Question3-6.png)

![Question3-7](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab12/screenshots/Question3-7.png)


**Video link:** [Video Link](https://youtu.be/3Fg-3QQUuHE)

**Conclusion:** In these ICP12, I learned about the Recurrent Neural Network and how the weights update process takes place using the back propagation through time. Hyper-parameters like epochs and batchSize plays important in the accuracy of the algorithm. For these we can make use of GridSearch method to find the best hyper-parameters for our model.

The challenge I came across is while loading the spam.csv dataset which is causing error of incorrect ending format which is resolve by loading the spam dataset using **ISO-8859-1** encoding.