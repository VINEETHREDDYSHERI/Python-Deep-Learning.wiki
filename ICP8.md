Welcome to In-class Programming Assignment-8

**Description:** Getting to know about the Deep Learning domain and its importance. How to build and train the neural network using Keras package.

**Objective:** Building the neural network for classifying output for the Diabetes and Breast cancer using the Keras library. 

**Implementation:**

**1. Use the use case in the class:**
   **a.Add moreDense layers to the existing code and check how the accuracy changes.**

![Question1-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab8/screenshots/Question1-1.png)

![Question1-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab8/screenshots/Question1-2.png)

Keras library is built on top of tensorflow and very easy to use. Split the data into training and testing after reading the data from CSV into the pandas dataFrame. Build the Neural network by making use of pre-existing modules in Keras. To create the model create the instance of the **Sequential()** which allow linear stock of layers. Add the layers to the model using **add()** function. The function **Dense()** will create dense layers(i.e all the nodes in previous and current layers are connected with a weight Wij) where first argument is No.of Nodes in the layer, the argument **input_dim** defines No.of nodes in input layer and **activation** defines the Type of activation applied in each node of that layer. Defined three hidden layers with No.of nodes as 20, 40 and 20 respectively and used **Relu** activation function which will return 0 for negative numbers and same number for positive number. In the Output layer, using only one node and **Sigmoid** activation function since the prediction is either 0, 1. Using **binary_crossentropy** as the loss function since the activation function is continuous. The **summary() ** function will provide the model architecture and also No.of parameters used. The accuracy of model on test data is near to 71% which is 2% more than the Usecase model. As the no.of hidden layers increase the model become more non-linear.



**2. Change the data source to Breast Cancer dataset * available in the source code folder and make required changes. Report accuracy of the model.**

![Question2-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab8/screenshots/Question2-1.png)

![Question2-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab8/screenshots/Question2-2.png)

Remove the **Unnamed: 32** which contains  Null values and also drop **id** column which doesn't play any role in the prediction and also the target label(**diagnosis**). Convert the target label to the Numerical data using the LabelEncoder. Then Split the data into training and testing after reading the data from CSV into the pandas dataFrame. To create the model create the instance of the **Sequential()** which allow linear stock of layers. Add the layers to the model using **add()** function. The function **Dense()** will create dense layers(i.e all the nodes in previous and current layers are connected with a weight Wij). Defined two hidden layers with No.of nodes as 20 and 32respectively and used **Relu** activation function which will return 0 for negative numbers and same number for positive number. In the Output layer, using only one node and **Sigmoid** activation function since the outcome is either 0, 1 (i.e M or B). Using **binary_crossentropy** as the loss function since the activation function is continuous. The **summary() ** function will provide the model architecture and also No.of parameters used. The accuracy of model on test data is near to 82% and loss is 0.41.


**3. Normalize the data before feeding the data to the model and check how the normalization change your accuracy (code given below).**

![Question3-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab8/screenshots/Question3-1.png)

![Question3-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab8/screenshots/Question3-2.png)

Remove the **Unnamed: 32** which contains  Null values and also drop **id** column which doesn't play any role in the prediction and also the target label(**diagnosis**). Convert the target label to the Numerical data using the LabelEncoder. Normalize the data using the **StandardScaler** which is part of sklearn.preprocessing package. Then Split the data into training and testing after reading the data from CSV into the pandas dataFrame. To create the model create the instance of the **Sequential()** which allow linear stock of layers. Add the layers to the model using **add()** function. The function **Dense()** will create dense layers(i.e all the nodes in previous and current layers are connected with a weight Wij). Defined two hidden layers with No.of nodes as 20 and 32respectively and used **Relu** activation function which will return 0 for negative numbers and same number for positive number.  In the Output layer, using only one node and **Sigmoid** activation function since the output is either 0, 1 (i.e M or B). Using **binary_crossentropy** as the loss function since the activation function is continuous. The **summary() ** function will provide the model architecture and also No.of parameters used. The accuracy of model on test data is near to 96% which is 14% more than model without normalization. Normalization is very crucial and important step in AI domain.


**Video link:** [ICP8 Video Link](https://youtu.be/P9x3f0nG0xk)

**Conclusion:**

In these ICP8, I learned about the Deep Learning domain and its applications which are very weirdly used in the NLP, speech and computer Vision. How to build and train a Neural network using Keras library.
