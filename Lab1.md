## Introduction: 

The objective of this Lab Assignment is to understand the concepts of Hadoop map-reduce and also implementing a map-reduce, Hive, and Solr based on a use case.


## Team members:

1. Bhavya Sri Sirasanagandla 
2. Sahitya Gadde 
3. Bharani Yellanki
4. Aneesh

## Task 1:

Implement MapReduce algorithm for finding Facebook common friends problem and run the MapReduce job on Apache Hadoop


### Steps and Workflow:


friends are stored as Person->[List of Friends], our friends list is then: "A -> B C D, B -> A C D E, C -> A B D E, D -> A B C E, E -> B C D"
Then in map phase find the mutual friends of two people, sort and Group them based on the mutual pair key and finally reduce them to get the mutual friends list.


### Mapper: 

Created mapper class as show in the below image where in each line will be considered as a argument to a mapper. For every friend in the given friends, the map function will generate key-value pair.The key will be a friend and the value will be the list of his/her friends. The key will be sorted so that the friends will be in order, which sends all pairs of friends to go as a input to same reducer.


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab1/c2.PNG)


### Reducer: 
Each line will be passed as an argument to a reducer. The reduce function will simply intersect the lists of values and output the same key with the result of the intersection. For example, reduce((A B) -> (A C D E) (B C D)) will output (A B) : (C D) and means that friends A and B have C and D as common friends.


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab1/c3.PNG)



Main class



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab1/c1.PNG)



## Commands Executed:




![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab1/1.PNG)


Input file in hue


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab1/2.PNG)


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab1/3.PNG)


### Output: 


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab1/4.PNG)



## Task 3:

### Hive

1. Create a Hive Table including Complex Data Types.
2. Use built-in functions in your queries.
3. Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.).


### Solr

1. Create a Solr Collection including our own Field Typesb.
2. Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.)

First we have created a table with the name heroes and loaded data into it from the csv file in the local storage.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.26.55%20PM.png)

1. Query to display the average weight of male superheroes.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.30.06%20PM.png)

2. To display the name of the superhero and the sum of their heights and group by name.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.27.28%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.27.48%20PM.png)

3. To display a substring of the name column and the corresponding gender of the superhero.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.29.04%20PM.png)

4. To display unique names of the superheroes.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.29.13%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.29.32%20PM.png)

5. Query to concatenate the hair color and the height of the superhero.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.30.22%20PM.png)

6. To display superhero id and the publisher where publisher name is of the pattern Dark Horse Comics.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.28.12%20PM.png)

7. To display the max weight.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.28.28%20PM.png)

8. To check if there is a superhero who is a male with id 12.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.28.37%20PM.png)

9. To display the count of females who have a hair color blond.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.28.53%20PM.png)

10. Query to display the publisher with hair color black.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.29.53%20PM.png)

### Solr

First we will create instance directory and collections with the name superhero.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.17.32%20PM.png)

Now we will add the required fields into schema.xml file.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.17.53%20PM.png)

Load data into the table.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.18.09%20PM.png)

1. To display the names of the superheroes with no hair.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.19.27%20PM.png)

2. To display the details of all the male superheroes who are humans.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.18.32%20PM.png)

3. To display the details of all the superheroes who are in the height range 0 – 100.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.18.56%20PM.png)

4. To display the details of all the male superheroes whose weight is within the range 50 to 150, or publisher is Marvel Comics but eye color is not brown.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.19.17%20PM.png)

5. To display the details published by Marvel Comics with good alignment.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.19.38%20PM.png)

6. To display all the details which has words rhyming with the word blue.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.19.57%20PM.png)

7. To display the description of the query

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%204.07.19%20PM.png)

8. To filter the details in ascending order.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.19.48%20PM.png)

9. To display the details of all the male super heroes whose weight is either within the range 50 to 150 or publisher is Marvel Comics.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.19.06%20PM.png)

10. To display all the female superheroes who are humans with an eye color blue.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.18.46%20PM.png)













