## Objective:

Perform below queries on the employee data set.

1. List the empID,ename,jobtitle,and hiredate of employee from the employee table.
2. List the name,salary of the employees who are clerks.
3. List the name,job,salary of every employee joined on ‘february18,2000’
4. List name and annual salary of all the employees.
5. Display employees’ names, salary and manager values of those employees whose salary is 45000 from EMP table using SELECT statement.


## Installations and Set up:


1. Before installing Cassandra, we should make sure that we have JDK, python(2.7 version) installed.


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/ICP7/Images/1.PNG)


2. Download then place the Cassandra in the C folder and install the same


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/ICP7/Images/2.PNG)



Set the path:



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/ICP7/Images/3.PNG)


3. Open Command prompt as a admin and navigate to specific path of Cassandra and run the bath file to start the server.


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/ICP7/Images/4.PNG)


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/ICP7/Images/5.PNG)


4. Open another Command prompt as a admin and run command "cqlsh" to open cqlsh command


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/ICP7/Images/6.PNG)


5. Now created keyspace, use keyspace and create table name "emp1" and load the given data.



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/ICP7/Images/7.PNG)



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/ICP7/Images/8.PNG)


7. Performed different queries on the loaded data



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/ICP7/Images/9.PNG)



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/ICP7/Images/10.PNG)



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/ICP7/Images/11.PNG)



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/ICP7/Images/12.PNG)



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/ICP7/Images/13.PNG)




## Reference:
Installed java, python, Cassandra. Followed this link https://medium.com/informatics/how-to-install-apache-cassandra-on-windows-10-210045e50f57




