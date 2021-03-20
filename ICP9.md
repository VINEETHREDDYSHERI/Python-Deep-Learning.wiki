Welcome to In-class Programming Assignment-9

**Objective:** Building the neural network to classify the handwritten numbers in MNIST dataset and accessing the history dataField for analyzing the training process.

**Implementation:**

**1.Plot the loss and accuracy for both training data and validation data using the history object in the source code.**

![Question1-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab9/screenshots/Question1-1.png)

![Question1-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab9/screenshots/Question1-2.png)

![Question1-3](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab9/screenshots/Question1-3.png)

Load the MNIST dataset using **mnist.load_data()** function. Flatten the data which is of shape (28*28) to 784 size. Convert the image data values to Float datatype and also apply the scaling by dividing the 255 to normalize the values from 0 to 1. Convert the categorical labels into one-hot encoding using **to_categorical()**. Train the model for 10 epochs with the training dataset, the model contains two hidden layers each with 512 nodes and Relu activation function. Output layer contains 10 nodes and a softmax activation function. Sofmax activation is useful when dealing with Multi category target. The model accuracy after tenth epoch on validation data is 98% and loss is 0.0963. The history dataField contains the information like accuracy and loss value of both training and validation dataset at each epoch. The below plots shows the analysis during the training phase at each epoch.

Plotting the graph of training and validation phase accuracy with No.of epochs
![Question1-AccuracyPlot](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab9/screenshots/Question1-AccuracyPlot.png)

Plotting the graph of training and validation phase Loss value with No.of epochs
![Question1-LossPlot](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab9/screenshots/Question1-LossPlot.png)

**2.Plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image.**

![Question2-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab9/screenshots/Question2-1.png)

![Question2-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab9/screenshots/Question2-2.png)

Load the MNIST dataset using **mnist.load_data()** function. Flatten the data which is of shape (28*28) to 784 size. Convert the image data values to Float datatype and also apply the scaling by dividing the 255 to normalize the values from 0 to 1. Convert the categorical labels into one-hot encoding using **to_categorical()**. Train the model for 10 epochs with the training dataset, the model contains two hidden layers each with 512 nodes and Relu activation function. Output layer contains 10 nodes and a softmax activation function. Sofmax activation is useful when dealing with Multi category label. The model accuracy after tenth epoch on validation data is 98.29% and loss is 0.0898. 

Showing the First image in the test dataset using **matplotlib**. Model prediction for the below shown Test image is 7 which accurately classified the image with a probability of 1.

![Question2-testImg](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab9/screenshots/Question2-testImg.png)

**3.We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens.**

![Question3-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab9/screenshots/Question3-1.png)

![Question3-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab9/screenshots/Question3-2.png)

Load the MNIST dataset using **mnist.load_data()** function. Flatten the data which is of shape (28*28) to 784 size. Convert the image data values to Float datatype and also apply the scaling by dividing the 255 to normalize the values from 0 to 1. Convert the categorical labels into one-hot encoding using **to_categorical()**. Train the model for 10 epochs with the training dataset, the model contains three hidden layers each with 512 nodes and Relu activation function for1st and 3rd hidden layer and tanh for second hidden layer. Output layer contains 10 nodes and a softmax activation function. Sofmax activation is useful when dealing with Multi category target. The model accuracy after tenth epoch on validation data is 98% and loss is 0.1068 which is very similar to previous model. The Model accuracy and loss function is different at each epoch when compared to previous model. Refer the below plots.

Plotting the graph of training and validation phase accuracy with No.of epochs
![Question3-AccuracyPlot](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab9/screenshots/Question3-AccuracyPlot.png)

Plotting the graph of training and validation phase Loss value with No.of epochs
![Question3-LossPlot](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab9/screenshots/Question3-LossPlot.png)


**4.Run the same code without scaling the images and check the performance.**

![Question4-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab9/screenshots/Question4-1.png)

![Question4-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab9/screenshots/Question4-2.png)

Load the MNIST dataset using **mnist.load_data()** function. Flatten the data which is of shape (28*28) to 784 size. Convert the image data values to Float datatype. Convert the categorical labels into one-hot encoding using **to_categorical()**. Train the model for 10 epochs with the training dataset, the model contains two hidden layers each with 512 nodes and Relu activation function. Output layer contains 10 nodes and a softmax activation function. Sofmax activation is useful when dealing with Multi category label. The model accuracy after tenth epoch on validation data is 96% and loss is 0.4321. The model accuracy and loss is 2%  and 0.3253 less than the previous model respectively.
The Model accuracy and loss function is different at each epoch when compared to the two previous model. Refer the below plots.

Plotting the graph of training and validation phase accuracy with No.of epochs
![Question4-AccuracyPlot](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab9/screenshots/Question4-AccuracyPlot.png)

Plotting the graph of training and validation phase Loss value with No.of epochs
![Question4-LossPlot](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab9/screenshots/Question4-LossPlot.png)


**Video link:** [ICPLAB9 VideoLink](https://youtu.be/-zwNSsn0u0w)

**Conclusion:**

In these ICP9, I learned about the hyper-parameters of neural network and how they effect the training process. Accessing the History dataField for analyzing the training process.
