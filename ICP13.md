Welcome to In-class Programming Assignment-12

**Objective:** Training the AutoEncoder to reduce the dimensionality of the given image and other model to remove the noise in the image.

**Implementation:**

**1. Add one more hidden layer to autoencoder.**

**2. Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib.**

**4. plot loss and accuracy using the history object**



**3. Repeat the question 2 on the denoisening autoencoder**

**4. plot loss and accuracy using the history object**

**Video link:**

**Conclusion:** In these ICP13, I learned about the AutoEncoder and components it consists of like Encoder and Decoder. And also on how to build and train the AutoEncoder for dimensionality reduction and De-noisening the Image.

The challenge I came across is while training the model. The model is training very slow when using the Adadelta optimizer. The issue got resolved by increasing the learning to 1. The other alternative and best solution is using Adam optimizer which is giving better results than Adadelta optimizer with a learning rate of 0.01 and 5 epochs.
