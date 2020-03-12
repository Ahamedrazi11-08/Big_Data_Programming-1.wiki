# INTRODUCTION:
### Apache Cassandra is a free and open-source, distributed, wide column store, NoSQL database management system designed to handle large amounts of data across many commodity servers, providing high availability with no single point of failure

## Installation Procedure
1. Download Python 2.7.X (https://www.python.org/downloads/release/python-2717/)
2. Install Python and during installation select Entire python paths
3. Download Cassandra Version 3.11.6 or latest (http://cassandra.apache.org/download/)
4. Extract it in you localsystem, i.e., C Drive
5. Add envrionemnt variable CASSANDRA_HOME with value "C:\apache-cassandra-3.11.6"
6. Navigate to "C:\apache-cassandra-3.11.6\bin" folder
7. Open command terminal window as administratior, navigate to "C:\apache-cassandra-3.11.6\bin" and Type "cassandra.bat -f" for starting cassandra server on localhost
8. Wait for server to initialize completely for atleast 3 - 5 minutes
9. open new terminal windows navigate to "C:\apache-cassandra-3.11.6\bin" and type "cqlsh"

## Namespace creation and using :
CREATE KEYSPACE AHAMEDRAZI WITH REPLICATION={'class':'SimpleStrategy','replication_factor':1};
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/keyspacecreated%20and%20used.PNG)

