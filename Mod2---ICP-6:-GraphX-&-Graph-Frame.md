# GraphFrames Overview:
GraphFrames is a package for Apache Spark which provides DataFrame-based Graphs. It provides high-level APIs in Scala, Java, and Python. It aims to provide both the functionality of GraphX and extended functionality taking advantage of Spark DataFrames. This extended functionality includes motif finding, DataFrame-based serialization, and highly expressive graph queries.
# What are GraphFrames?
GraphX is to RDDs as GraphFrames are to DataFrames.

GraphFrames represent graphs: vertices (e.g., users) and edges (e.g., relationships between users). If you are familiar with GraphX, then GraphFrames will be easy to learn. The key difference is that GraphFrames are based upon Spark DataFrames, rather than RDDs.

GraphFrames also provide powerful tools for running queries and standard graph algorithms. With GraphFrames, you can easily search for patterns within graphs, find important vertices and more. Refer to the User Guide for a full list of queries and algorithms.
# Installation requirements:
Required dependency Graphx, GraphFrame
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/Spark%20-ic-6/Documentation/build.PNG)
# Referencres:
https://stackoverflow.com/questions/37146816/spark-scala-graphx-shortest-path-between-two-vertices
# Programs:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/Spark%20-ic-6/Documentation/PROG1.PNG) 
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/Spark%20-ic-6/Documentation/PROG2.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/Spark%20-ic-6/Documentation/PROG3.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/Spark%20-ic-6/Documentation/PROG4.PNG)
# Part-1:
1. Import the dataset as a CSV file and create a data frame directly on import than create a graph out of the data frame created.
## OUTPUT:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/Spark%20-ic-6/Documentation/1.1.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/Spark%20-ic-6/Documentation/1.2.PNG)
# 2.Triangle Count:
every vertex would be listed for neighbor vertices based on connected edges.
loop through each of the neighbor vertices and find its neighbor vertex.
find the intersection between vertex from step1 and vertex from step2, that should give connected triangles. outputs
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/Spark%20-ic-6/Documentation/2.PNG)

# 3.Find Shortest Paths w.r.t. Landmarks:
shortest path algorithms are usually greedy in nature. at the first step calculate the distance between a current node to the next node.
move the pointer with weight added to all neighbor nodes. keep doing the same until the result node arrives.
having the sum of values between all nodes, we should be able to find out the shortest of all paths until the last node is met.
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/Spark%20-ic-6/Documentation/3.PNG)

# 4.Apply Page Rank algorithm on the dataset.
Initialize each page’s rank to 1.0.
On each iteration, have page p send a contribution of rank(p)/numNeighbors(p) to its neighbors (the pages it has links to).
Set each page’s rank to 0.15 + 0.85 * contributionsReceived. *The last two steps repeat for several iterations, during which the algorithm will con‐ verge to the correct PageRank value for each page. In practice, it’s typical to run about 10 iterations.
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/Spark%20-ic-6/Documentation/4.1.PNG)

# 5.Save graphs generated to a file:

![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/Spark%20-ic-6/Documentation/5.PNG)

# Bonus:
## 1: Apply Label Propagation Algorithm
It is a semi-supervised algorithm that assigns labels to previously unlabeled data points. That is what we call as Label Propagation. Initially, a (generally small) subset of the data points has labels. Afterward, those labels propagate to further unlabeled points throughout the algorithm.
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/Spark%20-ic-6/Documentation/BONUS-1.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/Spark%20-ic-6/Documentation/BONUS1.1.PNG)

## 2: Apply the BFS algorithm
Breadth-first search is that, from the root node, visit all the neighbor nodes first, before moving to the next layer of nodes. this is a graph traversal technique. There is also another possibility of the search as a depth-first search.
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/Spark%20-ic-6/Documentation/BONUS2.PNG)
