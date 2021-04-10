Welcome to In-class Programming Assignment-10

**Objective:** Solving the NLP using the different techniques like using Bag of words and Most powerful technique called Embedding layers.

**Implementation:**

1) In the code provided, there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run.

In the code, **input_dim** is not defined which is causing the error, So defined the variable and assigned a value 2000. And also replaced binary activation function with Softmax activation function as we are dealing with 3 categorical data labels. After the training the model for 5 epochs the model is giving 92% accuracy on training dataset and 50.91% accuracy on the validation dataset.

![Question1-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab10/screenshots/Question1-1.png)

![Question1-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab10/screenshots/Question1-2.png)


2) Add embedding layer to the model, did you experience any improvement?

Added the Embedding layer with output dimension of 32. The model as achieved 61% accuracy on the training dataset and 51.31% accuracy on the validation dataset. There is not much improvement in the model after adding the embedding layer. It is due the model is trained only for 5 epochs. Plotted the graph between accuracy and No.of Epochs, Loss and No.of Epochs of the training and validation.

![Question2-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab10/screenshots/Question2-1.png)

![Question2-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab10/screenshots/Question2-2.png)

![Question2-3](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab10/screenshots/Question2-3.png)

![Question2-4](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab10/screenshots/Question2-4.png)

![Question2-5](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab10/screenshots/Question2-5.png)

![Question2-plots](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab10/screenshots/Question2-plots.png)


3) Apply the codeon 20_newsgroup data set we worked in the previous.

The model as achieved 49% accuracy on the training dataset and 67.6% accuracy on the validation dataset since the model is trained only for 5 epochs. Plotted the graph between accuracy and No.of Epochs, Loss and No.of Epochs of the training and validation. The validation accuracy and training accuracy is increasing as training the model. The 32 dimension vector embedding layer is used.

![Question3-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab10/screenshots/Question3-1.png)

![Question3-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab10/screenshots/Question3-2.png)

![Question3-3](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab10/screenshots/Question3-3.png)

![Question3-4](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab10/screenshots/Question3-4.png)


**Video link:** [Video Link](https://youtu.be/eCVe40mXSKM)

**Conclusion:**

In these ICP10, I learned about use of the embedding layer in NLP. The embedding layer will create similar representations for similar contexts. 

The challenge which I faced in these ICP is training the algorithm. The problem is got resolved by the Google Colab application which provides free GPU.