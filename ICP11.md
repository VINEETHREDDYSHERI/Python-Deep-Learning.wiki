Welcome to In-class Programming Assignment-11

Objective: Training the Convolutional Neural Network to classify the CIFAR-10 dataset.

Implementation:

Created the model which contains all the layers according to Question-1. Trained the model for 25 epochs. The model was able to achieve Training accuracy of 87% which is 5% less than UseCase model and Test accuracy of 79% which is 9% more than UseCase model. The Usecase model is performing bad when compared to our model in test phase because as there are fewer CNN layers for extracting the features in the dataset and also it is overfitting.

After training, saved the model to cifar10-model2 using **save()** method of the model. Loaded the saved model using the **load_model()** that takes the model file name as the parameter which is part of the Keras.model package.

Plotted the first 4 test images along with its label and the model predicted label. The model was able to predict all the 4 test images correctly. While in the case of Usecase, the 3rd image is incorrectly classified as Airplane when the image actually is Ship.

Plotted the graph between accuracy and No.of Epochs, Loss and No.of Epochs of the training and validation.

![Problem-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICP11/screenshots/Problem-1.png)

![Problem-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICP11/screenshots/Problem-2.png)

![Problem-3](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICP11/screenshots/Problem-3.png)

![Problem-4](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICP11/screenshots/Problem-4.png)

![Problem-5](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICP11/screenshots/Problem-5.png)

![Problem-6](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICP11/screenshots/Problem-6.png)

![Problem-7](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICP11/screenshots/Problem-7.png)

![Problem-8](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICP11/screenshots/Problem-8.png)
