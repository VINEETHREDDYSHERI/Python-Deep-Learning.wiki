Welcome to In-class Programming Assignment-2

**Description:** In these ICP2, I have learned about the loops, Tuples, Lists, Functions and also how to read and write to a file.

**Objective:** Getting familiar with python programming data structure and writing an efficient code by making use of functions.

Implementation:

1. Write a program, which reads height(feet.) of N students into a list and convert these heights to cm in a separate list.

![Question1 Screen Shot](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab2/screenshots/Question1.png)

Program will take input from the user asking the count of students. In the For loop, gonna ask user the height of each student in feet and append the height to studentHeightsInFeet list and will also append to studentHeightsInCM list after converting the student height to centimeter metric by multiplying 30.48 to the student height in feet. Gonna make use of the **float("{:.1f}").format(floatNumber)** to get the only 1 decimal floating value. Printed the students height in feet and centimeter.

2. Given a non-negative integer num, return the number of steps to reduce it to zero. If the current number is even, you have to divide it   by 2, otherwise, you have to subtract 1 from it.

![Question2 Screen Shot](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab2/screenshots/Question2.png)

In the program, To accept only Non-Negative Integer written a function which will return only positive number. In the function if the user has entered negative value will ask the user to enter the positive value again. If suppose the user has entered the floating value then int() will rise an exception and in the exception control gonna ask the user to enter the Valid Integer again. Gonna installize the variable **noOfSteps** to keep track of Number of steps for a number to reach zero. While loop keep on running until the temp variable becomes zero. Will increment **noOfSteps** each time loop execute. Using the // operator will find whether a number is even or not as the operator will give the remainder of **a** when divided by **b**. Will do the necessary actions as given in the question. After existing the loop will print the output.

3. Write a python program to find the word count in a file for each line and then print the output.Finally store the output back to the file.

![Question3 Screen Shot](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab2/screenshots/Question3.png)





