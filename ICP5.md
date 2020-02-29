# Introdcution
## SQOOP: Sqoop a tool to import and export from and to hdfs to and from mysql respectively,Sqoop is a command-line interface application for transferring data between relational databases and Hadoop.
# PART-1
## Start the MySQL service and enter MySQL shell.
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/starting%20mysql.PNG)

## listing  databases,creating  database and using database.
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/showdatabases.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/creating%20n%20using%20db.PNG)

## Creating table acad1(that has to be imported) in mysql and displaying data in it.
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/create_table_insert_view.PNG)

## Sqoop-import(Importing table acad1 to hdfs using sqoop)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/sqoop_import_to_hdfs.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/sqoop_import_hdfs.1.PNG)

## Listing tables and displayig output of table imported acad1 in hdfs.
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/hdfs_listing_displaying_table_data.PNG)
## creating table person and Importing table person to target Directory Queryresult.
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/create_person_table_for_target_dir.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/targetdir.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/sqoop_target_import_display.PNG)
## Importing all the tables in retail_db to hdfs

![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/import_all.1.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/import_all.2.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/import_all_in_hdfs.PNG)

## Sqoop export from hdfs to mysql table :
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/table_to_exported(hadoop%20to%20sql).PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/export(hadoop%20to%20sql).PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/exported_table_data.PNG)

# PART-2:
## creating  and displaying table data using hql in hive
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/HQL_queries.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/HQL.PNG)
## HIVE TO SQL 
### creating Table in hive that has  to be exported to sql:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/hive_to_sql(hive%20table).PNG)
### Empty target table  in sql
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/hive_to_sql_target_table_created.PNG)
### sqoop command to export from hive to sql:
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/hive_to_sql%20command.PNG)
### Table from hive exported  into sql table(fromhive):
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/from_hive_table_data.PNG)

# PART-3
## Creating tables and queries for 1)Statistics 2)WordCount 3)Identifying pattern
### stocks table created and loaded data
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/stocks_table_created.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/stcoks_data_loaded.PNG)
##  statistics:In hive there are some special queries that can be performed on data (analyze table compute statistics is one.This query gives different information like
Number of hdfs reads and writes. 2.Number of rows,total size and raw data size.

 ![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/statistics.PNG)
## wordcount from shakespeares file
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/table_shakespeare_for_wordcount.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/wordcounttable.2.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/wordcountoutput.PNG)
##  pattern matching(matches all characters after H and displays it)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP-5/Documentation/pattern%20m%20atching.PNG)
