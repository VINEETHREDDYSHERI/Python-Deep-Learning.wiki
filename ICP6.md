Welcome to In-class Programming Assignment-6

Description: Getting to know the Machine Learning clustering algorithms, Data normalization and Principal component analysis.

Objective: Solving the problem by using the KMeans clustering algorithm, standardizing the data and converting the high dimensionality to low dimensionality by using PCA. 

Implementation:

1) Apply K means clustering in thedata set provided
•Remove any null values by the mean.
•Use the elbow method to find a good number of clusters with the KMeans algorithm.
•Calculate the silhouette score for the above clustering

![Question1-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab6/screenshots/Question1-1.png)

![Question1-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab6/screenshots/Question1-2.png)

![Question1-3](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab6/screenshots/Question1-3.png)

Program will read the given dataset by using the read_csv function which is a part of pandas library. Replacing the null values present in the each column with the mean value. In the KMeans clustering algorithm, we need to mention the No.of cluster value. These is the drawback of these algorithm. But there is a work around for finding these optimal and best cluster value by making use of the Elbow method. We gonna train the model with No.of Clusters ranging from 1 to 10 and find their interia. From the scatter plot between the No.of cluster ranging from 1 to 10 and Sum of squares within the cluster, we can find the 3 as the best NO.of cluster value (refer to below scatterplot). With 3 as the No.of cluster value, will train the Kmeans model with given dataset. Will predict each sample/row cluster value by using **predict()** function. The Silhouette score will indicates how well the model is performing.

![Question1_Plot](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab6/screenshots/Question1_Plot.png)



2) Try feature scalingand then apply KMeans on the scaled features. Did thatimprove the Silhouette score? If Yes, can you justify why.

![Question2-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab6/screenshots/Question2-1.png)

![Question2-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab6/screenshots/Question2-2.png)

![Question2-3](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab6/screenshots/Question2-3.png)

Program will read the given dataset by using the read_csv function which is a part of pandas library. Replacing the null values present in the each column with the mean value. In the KMeans clustering algorithm, we need to mention the No.of cluster value. To get more accurate results gonna standardize the data by making use of **StandardScaler** which is part of **sklearn.preprocessing** package. These is the drawback of these algorithm. But there is a work around for finding these optimal and best cluster value by making use of the Elbow method. We gonna train the model with No.of Clusters ranging from 1 to 10 and find their interia. From the scatter plot between the No.of cluster ranging from 1 to 10 and Sum of squares within the cluster, we can find the 4 as the best NO.of cluster value (refer to below scatterplot). With 4 as the No.of cluster value, will train the Kmeans model with given dataset. Will predict each sample/row cluster value by using **predict()** function. The Silhouette score will indicates how well the model is performing. The score is 0.197 which indicates the model is performing good but not good as the previous model.

![Question2_plot](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab6/screenshots/Question2-plot.png)



3) Apply PCA on the same dataset.Apply kMeans algorithm on the PCA result and report your observation if the silhouette score improved or not?

![Question3-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab6/screenshots/Question3-1.png)

![Question3-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab6/screenshots/Question3-2.png)

![Question3-3](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab6/screenshots/Question3-3.png)

Program will read the given dataset by using the read_csv function which is a part of pandas library. Replacing the null values present in the each column with the mean value. In the KMeans clustering algorithm, we need to mention the No.of cluster value. To get more accurate results gonna standardize the data by making use of **StandardScaler** which is part of **sklearn.preprocessing** package. Also gonna apply Principal component analysis(PCA) which convert the given dataset from high dimensionality to low dimensionality which helps in preventing the overfitting. These is the drawback of these algorithm. But there is a work around for finding these optimal and best cluster value by making use of the Elbow method. We gonna train the model with No.of Clusters ranging from 1 to 10 and find their interia. From the scatter plot between the No.of cluster ranging from 1 to 10 and Sum of squares within the cluster, we can find the 4 as the best NO.of cluster value (refer to below scatterplot). With 4 as the No.of cluster value, will train the Kmeans model with given dataset. Will predict each sample/row cluster value by using **predict()** function. The Silhouette score will indicates how well the model is performing. The score is 0.40 which indicates the model is performing good but not as good as First model

![Question3_plot](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab6/screenshots/Question3-plot.png)

Video link: [ICP6 Video Link](https://youtu.be/zH-HXNeDx3E)

Conclusion:

In these ICP6, I learned about the machine learning Clustering algorithm, Data normalization and Principal component analysis which coverts the given high dimensionality dataset to low dimensionality by using PCA.

The challenge I come across is getting to know how to plot the given clustering problem that contains more than 2 features. 