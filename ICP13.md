Welcome to In-class Programming Assignment-13

**Objective:** Training the AutoEncoder to reduce the dimensionality of the given image and image reconstruction from the encoded representation. The De-noising model for removing the noise in the image to get more clarity image.

**Implementation:**

**1. Add one more hidden layer to autoencoder.**

**2. Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib.**

**4. plot loss and accuracy using the history object**

The Encoded representation size is 32. Added one more hidden layer with 256 nodes both at encoder and decoder side. I also changed the learning from default value of 0.001 to 1 as the model is training very slow. The results are even better when Adadelta is replaced with the Adam optimizer. After training the AutoEncoder model for 20 epochs, the model was able to encoded given image and also reconstruct the image from the encoded representation. Plotted the first test image and its reconstructed image using Matplotlib. Also plotted the Accuracy and Loss values of both training and validation for each epoch. From the plots we can observe that the loss is decreasing as no.of epochs increasing. If we trained the model for another 20 epochs the model would be able to reconstruct the given image even better. Plotted the middle layer Encoded representation as well.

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

The Encoded representation size is 32. After adding the noise to the fashion MININST dataset, trained the De-noising model for 20 epochs, the model was able remove all the noise that is present in the image. Plotted the first test original image, noise  image and its reconstructed image using Matplotlib, from the we can observe that the De-noising model was performing good in removing the noise and the reconstructed image is very similar to original image. Also plotted the Accuracy and Loss values of both training and validation for each epoch. From the plots we can observe that the loss is decreasing as no.of epochs increasing. If we trained the model for another 20 epochs the model would be able to remove the noise in the noisy image even better. Plotted the middle layer Encoded representation as well.

![Question3 4-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question3%204-1.png)

![Question3 4-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question3%204-2.png)

![Question3 4-3](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question3%204-3.png)

![Question3 4-4](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question3%204-4.png)

![Question3 4-5](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question3%204-5.png)

![Question3 4-6](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question3%204-6.png)

![Question3 4-7](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question3%204-7.png)

**Visualize the compressed version of the input data in the middle layer**

![Question3 4-8](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab13/screenshots/Question3%204-8.png)


**Video link:** [Video Link](https://youtu.be/vF3_VI3chig)

**Conclusion:** In these ICP13, I learned about the AutoEncoder and its components Encoder and Decoder. And also the wide range usage of the AutoEncoder for instance De-noising the Image to get more clarity image and, other one is  dimensionality reduction which will encode the given image such that it will occupy less memory and the image can also be reconstructed from the encoded representation.

The challenge I came across is while training the model. The model is training very slow when using the Adadelta optimizer. The issue got resolved by increasing the learning to 1. The other alternative and best solution is using Adam optimizer which is giving better results than Adadelta optimizer with a learning rate of 0.01 for just 5 epochs.
