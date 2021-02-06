Welcome to In-class Programming Assignment-3

**Description:** It involves writing a program by making using of class and inheritance concept. And includes the web-scraping concept to get the content from the html pages. Also getting to know how to use numpy built-in functions and how important the Numpy is in the ML world.

**Objective:** Getting familiar with inheritance concept, writing a program to retrieve the html page content and also solving the problem using numpy inbuilt functions.

**Implementation:**

Q1. Create a class Employee and then do the following
* Create a data member to count the number of Employees
* Create a constructor to initialize name, family, salary, department
* Create a function to average salary
* Create a Fulltime Employee class and it should inherit the properties of Employee class
* Create the instances of Fulltime Employee class and Employee class and call their member functions.

![Question1Part1](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab3/screenshots/Question1Part1.png)

![Question1Part2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab3/screenshots/Question1Part2.png)

Defined the Employee Class and FulltimeEmployee Class(which inherits the Employee class). Everytime an instance of Employee is created the __init__() method will be called which will increments the count of the **totalEmployee** and also Initializes the instance level attributes. The function **super()** will be used to call the init method of superclass i.e **Employee** class. Variable with two leading underscore indicates private level variable(which can be accessed within the class only) so **setSalary() and getSalary()** function can be used to set the value and get the value outside the class. The function **calculateAvgSalary()** will return the average salary of all the employees by making use of the class level attributes totalEmployee and totalSalary.

Q2. Web scraping
Write a simple program that parse a Wiki page mentioned below and follow the instructions:
https://en.wikipedia.org/wiki/Deep_learning
* Print out the title of the page
* Find all the links in the page (‘a’ tag)
* Iterate over each tag(above) then return the link using attribute "href" using get
* Save all the links in the file

![Question2](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab3/screenshots/Question2.png)

The content of the site can be obtained by making use of the **requests.get()** function. BeautifulSoup will be used to parse the html data. The Title of the page can be accessed by **bsObj.title.string**. The function **bsObj.find_all("a")** will be used to get all the **a tag** related data. In for loop, will iterate through the **linksData** and write the href links to the file.


Q3. Numpy 
Using NumPy create random vector of size 20 having only float in the range 1-20. Then reshape the array to 4 by 5.
Then replace the max in each row by 0(axis=1)

![Question3](https://github.com/VINEETHREDDYSHERI/Python-Deep-Learning/blob/main/ICPLab3/screenshots/Question3.png)

The function **np.random.uniform()** will creating the random 20 floating variables from 1 to 20. The first two arguments defines the range and the third argument define the numbers of elements that need to be generated. **reshape()** function will change the dimensionality of np array according to the tuple datatype argument that is passed in the function. The axis=0 indicates column and the axis=1 indicate the row. The function **np.max(reshapedData, axis=1)** will find the maximum value in each row. **np.where()** is a conditional function which will compare the two np array according to the condition passed in the first argument and if the condition is satisfied then replace will with second argument else with the third argument.

**Video link:** [ICP3 Video](https://youtu.be/egpann1t_sk)

**Conclusion:**

In these ICP3, I learned about the power of Numpy package for performing the arithmetic operation and how different the numpy array are from the python list. Also learned about the Web-scraping concept and how to write the code. 

The problem that I faced is how to replace the max value of reach row with zero and it got stored out with the help **np.where()** function.