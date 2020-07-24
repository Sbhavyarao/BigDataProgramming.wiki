## Configuration:

Required dependency Graphx, GraphFrame


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/0.PNG)



## Task:


1. Import the dataset
Import the dataset as a csv file and create data frames directly on import, then create graph out of the data frame created



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/1.PNG)



2. Concatenate chunks into list & convert to DataFrame

I performed concatenation of two columns named 'lat','lan' from the Stations dataframe.

### Input :


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/2.PNG)



### Output:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/2.1.PNG)



3. Remove duplicates

The 'distinct' command is used to check for any duplicate values in the dataframes.


### Input :


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/3.PNG)



### Output:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/3.1.PNG)




4. Name Columns, Output DataFrame, Create vertices Input



### Input :


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/4.PNG)



### Output:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/4.1.PNG)



5. Show some vertices



### Input :


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/5.PNG)



### Output:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/5.1.PNG)




6.  Show some edges


### Input :


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/6.PNG)



### Output:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/6.1.PNG)



7. Vertex in-Degree



### Input :


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/7.PNG)



### Output:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/7.1.PNG)



8. Vertex out-Degree



### Input :


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/8.PNG)



### Output:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/8.1.PNG)



9. Apply the motif findings

The motif findings is nothing but finding the sub-graphs which can be traversed in either ways. Here, the pattern which is considered is 'a to b' and 'b to a'.


### Input :


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/9.PNG)



### Output:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/9.1.PNG)



10. Apply Stateful Queries and Subgraphs with a condition



### Input :



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/14.PNG)



### Output:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/14.1.PNG)



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/14.2.PNG)



## Bonus:

1. Vertex degree

### Input :



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/10.PNG)



### Output:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/10.1.PNG)



2. What are the most common destinations in the dataset from location to location?


### Input :



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/11.PNG)



### Output:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/11.1.PNG)



3. What is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.


### Input :



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/12.PNG)



### Output:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/12.1.PNG)



4. Save graphs generated to a file


### Input :



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/13.PNG)



### Output:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_5/Images/13.1.PNG)























