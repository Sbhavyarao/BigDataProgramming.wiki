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

## Task 2:


### Implement MapReduce algorithm to perform analysis on YouTube dataset. Using dataset perform some Analysis and draw out some insights like what are the top 10 rated videos on YouTube, who uploaded the most number of videos.

Firstly, an directory in hadoop was created using the -mkdir command, called 'input'. We put the input dataset in that folder using the -put command.

![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam/Documentation/put_youtube.PNG)
The dataset contains the following columns:

* Column 1: Video ID of 11 characters.
* Column 2: Uploader of the video.
* Column 3: Interval between the day of establishment of Youtube and the date of uploading of the video.
* Column 4: Category of the video.
* Column 5: Length of the video.
* Column 6: Number of views for the video.
* Column 7: Rating on the video.
* Column 8: Number of ratings given for the video.
* Column 9: Number of comments done on the videos.
* Column 10: Related video IDs with the uploaded video.

A java project was created, during which external JARs of Hadoop and client were added to the project.

### Top 5 categories with maximum number of videos uploaded:
A class called youtube1 was created to implement the above functionality.
Mapper class:
We take the tab separated data, and map each category to value of 1. The records without the required category field were filtered out.

![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam/Documentation/2_mapper.PNG)

Reducer class:
A dynamic array list was created and the function is to add on to the list for the specified category. The total number of videos in the same category were counted, and then category and count were added to the list in order with addToArrayList method. If the number of items in list were less than 5, new item was added else, the category with the least amount of videos was replaced with the new entry.

![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam/Documentation/2_redcuer.PNG)

### Output:
![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam/Documentation/hue_output1.PNG)
### Top 10 rated videos:

A class called youtube2 was created to implement the Map Reduce functionality.
In the youtube2 class, it had a mapper class, a reducer class and a main class.

Mapper Class:
In the mapper class, we map video ID which is our unique identifier to the value which is rating and passed on to the reducer. Any row without a rating was not passed to the reducer.

![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam/Documentation/1_reducer.PNG)

In the reducer class, we calculate the sum of the ratings. We get the rating from the value for each video and if the list has less than 10 videos in it, add it to the list, or add the video to the list if it has a higher value of rating than the video with the lowest value of rating while removing the latter rated and sort the videos.

![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam/Documentation/1_reducer.PNG)

The main class calls these both classes.

The project was then compiled into a JAR file and was executed using the hadoop jar command.

## Output:

![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam/Documentation/output2.PNG)

Visualizing the output using HUE:

![](https://github.com/bharaniy/BigDataProgramming/blob/master/Project-Exam/Documentation/top10videos_hue.PNG)


## Task 3:

### Hive

1. Create a Hive Table including Complex Data Types.
2. Use built-in functions in your queries.
3. Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.).


### Solr

1. Create a Solr Collection including our own Field Typesb.
2. Perform   10   intuitive   questions   in   Dataset   (e.g.:   pattern   recognition,   topic discussion, most important terms, etc.)

First we have created a table with the name heroes and loaded data into it from the csv file in the local storage.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%208.19.15%20PM.png)

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%208.18.57%20PM.png)

1. Query to display the average weight of male superheroes.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%207.43.38%20PM.png)

2. To display the name of the superhero and the sum of their heights and group by name.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%207.45.19%20PM.png)

3. To display a substring of the name column and the corresponding gender of the superhero.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%207.46.45%20PM.png)

4. To display unique names of the superheroes.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%207.47.50%20PM.png)

5. Query to concatenate the hair color and the height of the superhero.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%207.48.52%20PM.png)

6. To display the data which is not correct or valid.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%208.26.45%20PM.png)

7. To display publisher, name of the superhero and race from the dataset where the name of the publisher contains DC.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%207.53.57%20PM.png)

8. To display the count of gender in each race.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%207.56.21%20PM.png)

9. To display the count of females who have a hair color blond.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%208.35.44%20PM.png)

10. Query to display the publisher with hair color black.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%208.02.38%20PM.png)

### Solr

First we will create instance directory and collections with the name superhero.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%206.46.53%20PM.png)

Now we will add the required fields into schema.xml file.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%206.46.38%20PM.png)

Load data into the table.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%206.46.21%20PM.png)

1. To display the names of the superheroes with no hair.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.19.27%20PM.png)

2. To display the details of all the male superheroes who are humans.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.18.32%20PM.png)

3. To display the details of all the male superheroes who are in the height range 0 – 100 and who don't have black eyes.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.18.56%20PM.png)

4. To display the details of all the male superheroes whose weight is within the range 50 to 150, or publisher is Marvel Comics but eye color is not brown.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.19.17%20PM.png)

5. To display the details published by Marvel Comics with good alignment.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.19.38%20PM.png)

6. To display all the details which has words rhyming with the word blue.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.19.57%20PM.png)

7. To display the details of all the superheroes whose height and weight is the same.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%207.35.54%20PM.png)

8. To filter the details in ascending order.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.19.48%20PM.png)

9. To display the details of all the male super heroes whose weight is either within the range 50 to 150 or publisher is Marvel Comics.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.19.06%20PM.png)

10. To display all the female superheroes who are humans with an eye color blue.

![](https://github.com/sahithyagadde/Big-Data-Programming/blob/master/lab-1/Screen%20Shot%202020-07-01%20at%203.18.46%20PM.png)



### Team members wiki:

https://github.com/bharaniy/BigDataProgramming/wiki/Project-based-Exam-1

https://github.com/sahithyagadde/Big-Data-Programming/wiki/Lab-1
