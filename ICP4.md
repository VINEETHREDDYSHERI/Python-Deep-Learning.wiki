**Welcome to In-class Programming Assignment-4**

**Description:** Getting to know the Machine Learning classification algorithms, Feature Analysis/Extraction tasks and metrics for evaluating and how to solve the problem using predefined models available in Scikit-learn package.

**Objective:** Solving the problem by using the Naive Bayes and Support Vector Machine(SVM) algorithm. Finding which algorithm is better for the given dataset based on the metrics and also getting to know on how to find the correlation between the features and target.

**Implementation:**

1. find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class.Do you think we should keep this feature?

Yeah we should keep these feature.

![Question1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab4/screenshots/Question1.png)

Program will read the training dataset in the format of cvs(Comma Separated Value) by using the **read_csv** function which is a part of pandas library. Gonna find the correlation between the Sex and Survived Features by calculating the mean on the values grouped by sex feature.
The Survived value of Female is very high when compared to Male. From these we can conclude that the survival rate of Male is very low. Even the plot is showing the same in visual format. The Male between the age 18 to 40 will not survive.

2. Implement Naïve Bayes method using scikit-learn library. Use train_test_split to create training and testing part. Evaluate the model on test part using score and classification_report(y_true, y_pred).

![Question2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab4/screenshots/Question2.png)

Program will read the training dataset in the format of cvs(Comma Separated Value) by using the **read_csv** function which is a part of pandas library. Separate the dataset into feature and target. The function **train_test_split** will split the data into training and testing based on the test_size passed as the parameter in the function. Define the GaussianNB model and fit the data to the model. After the fitting the model, test the model on unseen data. Find the accuracy by making use of the **score** function of the model by passing the test dataset. To get the overall classification report make use of the **classification_report** function of the sklearn.metrics library by passing the predicted value of the model and the actual target values of the test dataset.

3. Implement linear SVM method using scikit library. Use train_test_split to create training and testing part. Evaluate the model on test part using score and classification_report(y_true, y_pred)

![Question3](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab4/screenshots/Question3.png)

Program will read the training dataset in the format of cvs(Comma Separated Value) by using the **read_csv** function which is a part of pandas library. Separate the dataset into feature and target. The function **train_test_split** will split the data into training and testing based on the test_size passed as the parameter in the function. Define the SVM linear Kernel model and fit the data to the model. After the fitting the model, test the model on unseen data. Find the accuracy by making use of the **score** function of the model by passing the test dataset. To get the overall classification report make use of the **classification_report** function of the sklearn.metrics library by passing the predicted value of the model and the actual target values of the test dataset.
The SVM linear algorithm is performing better when compared to Naive bayes algorithm.
One of the reason is due to the naive assumption of independence between the features Naive bayes algorithm. 
Other reason may be because of the small dataset, the algorithm is unable to train.
The Naive bayes is performing well when compared to other SVM kernels(i.e poly, rbf, sigmoid)


**Video link:** [ICP4 Video Link](https://youtu.be/P1U0_e5xrWg)

**Conclusion:**

In these ICP4, I learned about the machine learning classification algorithm, Feature Analysis/Extraction tasks and metrics for evaluating the model. Sklearn library make life of training the model very easy as there is no need to code from the scratch.

The challenge I faced is when plotting the graph the between the two features in question1.
 