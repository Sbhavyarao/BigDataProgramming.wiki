## Task 4:


Graph processing is an important aspect of analysis that applies to a lot of use cases. Fundamentally graph theory and processing are about defining relationships between different nodes and edges. Nodes or vertices are the units while edges define the relationships between nodes. This works great for social network analysis and running algorithms like PageRank to better understand and weigh relationships.

Some business use cases include looking at central people in social networks (identifying who is most popular in a group of friends), ranking the importance of papers in bibliographic networks (which papers are most referenced), and of course ranking web pages.

DATASET LINK : https://www.kaggle.com/stkbailey/nashville-meetup


creating a spark dataframes by importing 'group-edges.csv' and 'meta-groups.csv' dataset.



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/1.PNG)



Creating edges and vertices from the datagram. Creating graphs of edges and vertices.



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/2.PNG)



### Page rank algorithm:


a) PageRank is a link analysis algorithm and it assigns a numerical weighting to each element of a hyperlinked set of documents, such as the World Wide Web, with the purpose of "measuring" its relative importance within the set. The algorithm may be applied to any collection of entities with reciprocal quotations and references. The numerical weight that it assigns to any given element E is referred to as the PageRank of E and denoted by {\displaystyle PR(E).} PR(E). A PageRank results from a mathematical algorithm based on the webgraph, created by all World Wide Web pages as nodes and hyperlinks as edges.

Here we are performing page rank on 'id', which retrieves the ids and their ranks(probability among all the ids). For each iteration the Probability is updated



![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/3.PNG)





![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/4.PNG)






![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/5.PNG)





![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/6.PNG)




![](https://github.com/Sbhavyarao/BigDataProgramming/blob/master/Lab2/Images/7.PNG)



b) It is one of the powerful techniques in Spark which gives the ranking of each vertices in the graph by determining which vertexes have the most edges.It is a wonderful technique which can be applied on any type of graph within few steps of code.
