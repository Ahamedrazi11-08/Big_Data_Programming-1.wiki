# Advanced MapReduce Algorithm-MatrixMultiplication.
## INTRODUCTION:
After completion of basic word count algorithms we have moved on to advanced algorithms.
One such algorithm was to multiply matrices of any dimension.
Algorithm has been applied to emit (i,k) from mapper as keys and values contains matrix name index j and value of given matrix at specific index based on i,j and k.We're writing a MapReduce java program for implementing matrix multiplication for 2 by 2 matrix. We're using a text file as the input of M, N matrices and using hashmaps for creating the key-value pairs.
Java programs by the name MatrixMultiplex.java
## INPUT:
Input file is given in the below format where M,N are matrices and the input file is put in Hadoop file system using hadoop fs -put /home/cloudera/matrix ICP3 and displayed in HUE.
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP3/DOCUMENTATION/INTIALCOMMAND.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP3/DOCUMENTATION/INPUTFILE.PNG)
## MAPPER FUNCTION
we have split the input file into (key,value) key has (i,k) and value has (matrix name, j, value)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP3/DOCUMENTATION/MAPPROGRAMM.PNG)
## REDUCER FUNCTION
we get the input from mapper function and it is converted into output (key,value) pair representing the output of the multiplexed matrix
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP3/DOCUMENTATION/REDUCERRPROGRAM.PNG)

## FINAL EXECUTION
hadoop jar files are imported into this java package. After writing the MatrixMultiplex.java have the Mapper, Reducer and Main class. The package in then exported to a java jar file which is used for execution. "hadoop jar MatrixMultiplex.jar MatrixMultiplex input/matrix.txt MatrixOP1" command is used to run the mapreduce function
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP3/DOCUMENTATION/FINALCOMMAND.PNG)

## OUTPUT
The output matrix in then displayed in HUE
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP3/DOCUMENTATION/OUTTPUT.PNG)

