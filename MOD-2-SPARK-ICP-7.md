# Machine Learning in Spark
## Machine Learning Library (MLlib)
MLlib is Spark’s scalable machine learning library consisting of common learning algorithms and utilities, including classification, regression, clustering, collaborative filtering, dimensionality reduction, as well as underlying optimization primitives

As organizations create more diverse and more user-focused data products and services, there is a growing need for machine learning, which can be used to develop personalizations, recommendations, and predictive insights. Traditionally, data scientists are able to solve these problems using familiar and popular tools such as R and Python. But as organizations amass greater volumes and greater varieties of data, data scientists are spending a majority of their time supporting their infrastructure instead of building the models to solve their data problems.

To help solve this problem, Spark provides a general machine learning library -- MLlib -- that is designed for simplicity, scalability, and easy integration with other tools. With the scalability, language compatibility, and speed of Spark, data scientists can solve and iterate through their data problems faster

## Installation Requirements: Pyspark is chosen with 2.1.0.
# REFERENCES:
https://spark.apache.org/docs/2.1.0/ml-guide.html

# TASK:1:Classification
## a.Naïve Bayes b.Decision Tree c.Random Forest

#  A): Naïve Bayes
In machine learning we are often interested in selecting the best hypothesis (h) given data (d).

In a classification problem, our hypothesis (h) may be the class to assign for a new data instance (d).

One of the easiest ways of selecting the most probable hypothesis given the data that we have that we can use as our prior knowledge about the problem. Bayes’ Theorem provides a way that we can calculate the probability of a hypothesis given our prior knowledge. Bayes’ Theorem is stated as: P(h|d) = (P(d|h) * P(h)) / P(d)
## CODE:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp7/documentation/code-%20naiyebais-1.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp7/documentation/code-%20naiyebais-2.PNG)
## Output:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp7/documentation/naiye-1.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp7/documentation/naiye-2.PNG)
# B: Decision Tree:
A decision tree is a decision support tool that uses a tree-like model of decisions and their possible consequences, including chance event outcomes, resource costs, and utility. It is one way to display an algorithm that only contains conditional control statements.

Decision trees are commonly used in operations research, specifically in decision analysis, to help identify a strategy most likely to reach a goal, but are also a popular tool in machine learning.
## CODE:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp7/documentation/code-decisiontree-1.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp7/documentation/code-decisiontree-2.PNG)
## OUTPUT:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp7/documentation/decision-1.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp7/documentation/decsion-2.PNG)
# C: Random Forest:
Random forests or random decision forests are an ensemble learning method for classification, regression and other tasks that operates by constructing a multitude of decision trees at training time and outputting the class that is the mode of the classes (classification) or mean prediction (regression) of the individual trees.[1][2] Random decision forests correct for decision trees' habit of overfitting to their training set
## CODE:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp7/documentation/code-randomforest-1.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp7/documentation/code-randomforest-2.PNG)
## OUTPUT:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp7/documentation/randomforest-1.PNG)
# 2.Clustering: k-MEANS:
k-means clustering is a method of vector quantification, originally from signal processing, that is popular for cluster analysis in data mining.
k-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster. This results in a partitioning of the data space into Voronoi cells.
k-Means minimizes within-cluster variances (squared Euclidean distances), but not regular Euclidean distances, which would be the more difficult Weber problem: the mean optimizes squared errors, whereas only the geometric median minimizes Euclidean distances.
## CODE:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp7/documentation/code-kmeans-1.PNG)
## OUTPUT:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp7/documentation/kmeans-1.PNG)
# 3.Regression:A: LINEAR B: LOGISTIC REGRESSION
# A: LINEAR REGRESSION:
In statistics, linear regression is a linear approach to modeling the relationship between a scalar response (or dependent variable) and one or more explanatory variables (or independent variables). The case of one explanatory variable is called simple linear regression
## CODE:![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp7/documentation/code-linearregression-1.PNG)
## OUTPUT:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp7/documentation/linearregression-1.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp7/documentation/linearregression-2.PNG)
# B: LOGISTIC REGRESSION:
Logistic regression is a statistical model that in its basic form uses a logistic function to model a binary dependent variable, although many more complex extensions exist. In regression analysis, logistic regression (or logit regression) is estimating the parameters of a logistic model (a form of binary regression)
## CODE:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp7/documentation/code-logisticregression-1.PNG)
## OUTPUT:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/spark-icp7/documentation/logistic-1.PNG)





