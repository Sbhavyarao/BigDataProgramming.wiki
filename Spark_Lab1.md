## Objective: 

1. Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions.
2. Secondary sorting is used to sort the values in the reducer phase. Take any input of your interest and perform secondary sorting on it.

## Configurations/ steps followed:

1. Should make sure spark , winutils and intelliJ is installed into system. and set the environmental variables.


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/1.PNG)


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/2.PNG)


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/3.PNG)


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/4.PNG)


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/5.PNG)


2. Also should make sure scala is marked while installing intelij, if you missed it they we can install it by navigating to File-> Settings->Plugins-> , now install scala. and then also set up SDK. Create Scala project.


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/7.PNG)


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/8.PNG)


3. mention the dependencies and scala version in build.sbt file.



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/9.PNG)


## Task1: 

word count code.


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/10.PNG)


### input:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/11.0.PNG)


### Output: 


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/11.PNG)



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/12.PNG)


### Transfermations:


Filter:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/13.PNG)


Output:

![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/14.PNG)


Sorting:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/15.PNG)


Output:

![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/16.PNG)


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/17.PNG)


### Actions:


Count:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/18.PNG)


take:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/19.PNG)


## Task2:

Secondary sort:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/20.PNG)


### input:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/21.PNG)


### Output:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/Lab1/Images/22.PNG)



## Reference:

https://www.quora.com/What-is-secondary-sort-in-Hadoop-and-how-does-it-work
https://stdatalabs.com/2017/02/mapreduce-vs-spark-secondary-sor/









