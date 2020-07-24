## Installation requirements:

Required dependency Graphx, GraphFrame


## Part –1:

1. Import the dataset as a csv file and create data frames directly on import than create a graph out of the data frame created.


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_6/Images/1.PNG)



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_6/Images/2.PNG)


### Output:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_6/Images/2.1.PNG)



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_6/Images/2.2.PNG)



2. Triangle Count


every vertices would be listed for neighbor vertices based on connected edges. loop through each of the neighbor vertices and find its neighbor vertex. find the intersection between vertex from step1 and vertex from step2, that should give connected triangles


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_6/Images/3.PNG)



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_6/Images/3.1.PNG)






3. Find Shortest Paths w.r.t. Landmarks

shortest path algoritms are usually greedy in nature. at the first step calculate the distance between current node to next node. move the pointer with weight added to all neighbor nodes. keep doing the same until the result node is arrived. having sum of values between all nodes, we should be able to find out shortest of all paths until the last node is met.


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_6/Images/4.PNG)



### Output:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_6/Images/4.1.PNG)


4. Apply Page Rank algorithm on the dataset.

Algorithm: Initialize each page’s rank to 1.0. On each iteration, have page p send a contribution of rank(p)/numNeighbors(p) to its neighbors (the pages it has links to). Set each page’s rank to 0.15 + 0.85 * contributionsReceived. *The last two steps repeat for several iterations, during which the algorithm will con‐ verge to the correct PageRank value for each page. In practice, it’s typical to run about 10 iterations.



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_6/Images/5.PNG)



### Output:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_6/Images/5.1.PNG)


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_6/Images/5.2.PNG)



5. Save graphs generated to a file.



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_6/Images/6.PNG)



### Output:


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_6/Images/6.1.PNG)



## Bonus:


1. Apply Label Propagation Algorithm:

It is a semi-supervised algorithm that assigns labels to previously unlabeled data points. That is what we call as Label Propagation. Initially, a (generally small) subset of the data points has labels. Afterwards, those labels propagate to further unlabeled points throughout the algorithm.


![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_6/Images/7.PNG)



### Output:




![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_6/Images/7.1.PNG)



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_6/Images/7.2.PNG)





2. Apply BFS algorithm:

algorithm: Breadth first search is that, from the root node, visit all the neighbor nodes first, before moving to the next layer of nodes. this is graph traversal technique. There is also another possibility of the search as depth first search.

Input:

![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_6/Images/8.PNG)



### Output:



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Module2/ICP_6/Images/8.1.PNG)




