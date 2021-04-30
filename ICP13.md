Welcome to In-class Programming Assignment-13

**Objective:** Training the AutoEncoder to reduce the dimensionality of the given image and other model to remove the noise in the image.

**Implementation:**

**1. Add one more hidden layer to autoencoder.**

**2. Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib.**

**4. plot loss and accuracy using the history object**

![/Question1 2 4-0](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question1%202%204-0.png)

![/Question1 2 4-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question1%202%204-1.png)

![/Question1 2 4-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question1%202%204-2.png)

![/Question1 2 4-3](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question1%202%204-3.png)

![/Question1 2 4-4](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question1%202%204-4.png)

![/Question1 2 4-5](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question1%202%204-5.png)

![/Question1 2 4-6](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question1%202%204-6.png)

**Visualize the compressed version of the input data in the middle layer**

![/Question1 2 4-7](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question1%202%204-7.png)



**3. Repeat the question 2 on the denoisening autoencoder**

**4. plot loss and accuracy using the history object**

![Question3 4-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question3%204-1.png)

![Question3 4-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question3%204-2.png)

![Question3 4-3](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question3%204-3.png)

![Question3 4-4](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question3%204-4.png)

![Question3 4-5](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question3%204-5.png)

![Question3 4-6](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question3%204-6.png)

![Question3 4-7](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question3%204-7.png)

**Visualize the compressed version of the input data in the middle layer**

![Question3 4-8](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question3%204-8.png)


**Video link:**

**Conclusion:** In these ICP13, I learned about the AutoEncoder and components it consists of like Encoder and Decoder. And also on how to build and train the AutoEncoder for dimensionality reduction and De-noisening the Image.

The challenge I came across is while training the model. The model is training very slow when using the Adadelta optimizer. The issue got resolved by increasing the learning to 1. The other alternative and best solution is using Adam optimizer which is giving better results than Adadelta optimizer with a learning rate of 0.01 and 5 epochs.
