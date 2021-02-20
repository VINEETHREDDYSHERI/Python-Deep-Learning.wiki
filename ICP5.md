Welcome to In-class Programming Assignment-5

Description: Getting to know the Machine Learning regression algorithms, Data Analysis by plots and Correlation and finally conversion of categorical data to numerical data.

Objective: Solving the problem by using the Linear Regression algorithm, Feature selection based on correlation and removing the outliers.

Implementation:

1.Delete all the outlier data for the GarageArea field (for the same data set in the use case: House Prices).

![Question1-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab5/screenshots/Question1-1.png)
![Question1-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab5/screenshots/Question1-2.png)

Program will read the given dataset by using the read_csv function which is a part of pandas library. In GarageArea Boxplot (refer below boxplot), we can see the outliers above the value 938.25. We can see anomalies between the GaurageArea and SalePrice scatter plot.
According to the InterQuartile range method, all the points outside the range (Q1-1.5*IQR, Q3+1.5*IQR)=(-27.75, 938.25) are the outliers where Q1 is 1st Quartile, Q3 3rd Quartile and IQR is InterQuartile range. In GarageArea feature, there are 21 outliers. 
According the Z-score method, all the points outside the z-score range (-3,3) are outliers. The z-score is obtained by below formula z = (x – μ) / σ where x is point, x and σ are the mean and standard variance of the all the points. In GarageArea feature, there are 7 outliers.

![GarageAreaBoxPlot](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab5/screenshots/plots/GarageAreaBoxPlot.png)
![ScatterplotWithOutliers](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab5/screenshots/plots/plotWithOutliers.png)


2. Create Multiple Regression for the “Restaurant Revenue Prediction” dataset. Evaluate the model using RMSE and R2 score.

![Question2-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab5/screenshots/Question2-1.png)
![Question2-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab5/screenshots/Question2-2.png)

Program will read the given dataset by using the read_csv function which is a part of pandas library. From the value and plot(refer to below histogram plots) We can see that revenue has the right skewness. To remove the right skewness, apply logarithm over the revenue. To convert the categorical data to numerical data we can make use of the LabelEncoder from the sklearn.preprocessing module. Splitting the data to test and training and fit the regression model. The R2 square and RMSE obtained is very worst. The scatter plots show how well the model is performing.

![RevenueRightSkewness](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab5/screenshots/plots/RevenueRightSkewness.png)
After applying the logarithm to the revenue.
![RevenueNoSkewness](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab5/screenshots/plots/RevenueNoSkewness.png)
![ActualVsPred-Q2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab5/screenshots/plots/ActualVsPred-Q2.png)

3. Find top 5 most correlated features to the target label(revenue) and then build a model on top of those 5 features. Evaluate the model using RMSE and R2 score and then compare the result with the RMSE and R2 you achieved in question 2.

![Question3-1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab5/screenshots/Question3-1.png)
![Question3-2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab5/screenshots/Question3-2.png)

Program will read the given dataset by using the read_csv function which is a part of pandas library. From the value and plot(refer to Question2 histogram plots) We can see that revenue has the right skewness. To remove the right skewness, apply logarithm over the revenue. To convert the categorical data to numerical data we can make use of the LabelEncoder from the sklearn.preprocessing module. Finding the top 5 features which has influence in predicting the revenue by making using of correlation. After dropping other features except the top 5 feature and revenue Split the data to test and training and fit the regression model. The R2 square and RMSE obtained is worst but better when compared to previous Question2 model. The scatter plots show how well the model is performing.

![ActualVsPred-Q3](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab5/screenshots/plots/ActualVsPred-Q3.png)

Video link: [ICP5 Video link](https://youtu.be/NBmn_VZR9JQ)

Conclusion:

In these ICP5, I learned about the machine learning Regression algorithm, Data Analysis/Extraction by making use of plots and Correlation.
Not to mention the process of converting the categorical data to numerical data and also how to remove the outliers in Question1 (getting to know the z score and InterQuartile range method).
The problem which I faced is getting to know why R2 score is negative in Question2 and also concepts regarding the removing the outliers.
