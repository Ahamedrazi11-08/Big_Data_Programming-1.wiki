# Introduction:
## Graph frames overview:
GraphFrames is a package for Apache Spark which provides DataFrame-based Graphs. It provides high-level APIs in Scala, Java, and Python. It aims to provide both the functionality of GraphX and extended functionality taking advantage of Spark DataFrames. This extended functionality includes motif finding, DataFrame-based serialization, and highly expressive graph queries.
## What are GraphFrames?
GraphX is to RDDs as GraphFrames are to DataFrames.

GraphFrames represent graphs: vertices (e.g., users) and edges (e.g., relationships between users). If you are familiar with GraphX, then GraphFrames will be easy to learn. The key difference is that GraphFrames are based upon Spark DataFrames, rather than RDDs.

GraphFrames also provide powerful tools for running queries and standard graph algorithms. With GraphFrames, you can easily search for patterns within graphs, find important vertices and more. Refer to the User Guide for a full list of queries and algorithms.

# Installation requirements:
Required dependency Graphx, GraphFrame
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/builoutput.PNG)
## Limitations:
Issues encountered with the version of the Scala being that graph frame has got compatibility issues
Graphframe requires the resolver group to resolve the required dependency.
## References:
https://docs.databricks.com/spark/latest/graph-analysis/graphframes/user-guide-scala.html
# Task: part-1:
## program:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/PROG1.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/PROG2.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/PROG3.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/PROG4.PNG)

# outputs:
## 1.Import the dataset as a CSV file and create a data frame directly on important create a graph out of the data frame created.
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/OUT1.PNG)
## 2.Concatenate chunks into list & convert to DataFrame
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/OUT2.PNG)
## 3.Remove duplicates:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/PROG3.PNG)
## 4.Name Columns:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/PROG4.PNG)
## 5 Output DataFrame:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/out5.PNG)
## 6.Create vertices:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/out6.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/out6.1.PNG)
## 7:Show some vertices
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/out7.PNG)
## 8.Show some edges;
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/out8.PNG)

## 9.Vertex in-Degree:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/out9.PNG)
## 10.Vertex out-Degree
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/out10.PNG)
## 11.Apply the motif findings:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/out11.PNG)
# Bonus:
## 1.Vertex degree
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/bonus1.PNG)
## 2.what are the most common destinations in the dataset from location to location.
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/bonus2.PNG)
## 3. what is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/bonus3.PNG)
## 4.Save graphs generated to a file.:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp-5/DOCUMENTATION/bonus4.PNG)






