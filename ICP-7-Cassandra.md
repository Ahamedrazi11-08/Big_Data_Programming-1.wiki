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
## creating table and displaying empty table:
// creating table 
drop table if exists employeesnormal;

CREATE TABLE employeesnormal (employee_id int,department text,last_name text,years_with_company int,hire_date date,
job_title text,salary int,manager_id int,PRIMARY KEY(employee_id));
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/normal%20table%20created.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/desc%20and%20display%20empty%20employeesnormal%20table.PNG)
## populating table with employees data
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/normaltable%20data%20entered.PNG)

## 1.List the empID,ename,jobtitle,and hiredate of employee from the employee table.
select employee_id,last_name,job_title,hire_date from employeesnormal ALLOW FILTERING;
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/normalquery-1.PNG)
## 2.List the name,salary of the employees who are clerks.
select last_name,salary from employeesnormalwhere job_title = 'CLERK' ALLOW FILTERING;
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/normalquery-2.PNG)
## 3.List the name,job,salary of every employee joined on ‘february18,2000’,
select last_name,job_title,salary from employeesnormalwhere hire_date = '2000-02-18' ALLOW FILTERING;
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/NORMALQUERY-3.PNG)
## 4.List name and annual salary of all the employees.
select last_name, salary from employeesnormal ALLOW FILTERING;
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/NORAMLQUERY-4.PNG)
## 5.Display employees’ names, salary and manager values of those employees whose salary is 45000 from EMP table using SELECT statement.
select last_name,salary,manager_id from employeesnormal where salary = 45000 ALLOW FILTERING;
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/NORMALQUERY-5.PNG)

# BONUS:
## CREATING EMPLOYEES TABLE And DISPLAY EMPTY TABLE :
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/table%20created.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/empty%20table%20display.PNG)
## copying employees.csv data into employee table using copy command.
COPY employees(employee_id,department,last_name,years_with_company,hire_date,
job_title,salary,manager_id) from 'C:\Users\ahame\Desktop\icp7\employee_entries.csv' with HEADER=TRUE AND DELIMITER='|';
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/copycsv%20into%20table%20(importing).PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/employeetable%20data%20after%20importing%20from%20csv.PNG)
## EXECUTING CQL FOR ALL QUERIES "ALLQUERIES.TXT" Containing  ALL THE FIVE QUERIES using command:
SOURCE 'C:\Users\ahame\Desktop\icp7\ALLQUERIES.TXT';
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/EXECUTING%20ALL%20QUERIES%20USING%20CQL.PNG)
## 1-List the empID,ename,jobtitle,and hiredate of employee from the employee table.
select employee_id,last_name,job_title,hire_date from employeesnormal ALLOW FILTERING;
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/QUERY-1.PNG)
## 2.List the name,salary of the employees who are clerks.
select last_name,salary from employeesnormalwhere job_title = 'CLERK' ALLOW FILTERING;
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/QUERY-2.PNG)
## 3-List the name,job,salary of every employee joined on ‘february18,2000’,
select last_name,job_title,salary from employeesnormalwhere hire_date = '2000-02-18' ALLOW FILTERING;
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/QUERY-3.PNG)
## 4-List name and annual salary of all the employees.
select last_name, salary from employeesnormal ALLOW FILTERING;
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/QUERY-4.PNG)
## 5-Display employees’ names, salary and manager values of those employees whose salary is 45000 from EMP table using SELECT statement.
select last_name,salary,manager_id from employeesnormal where salary = 45000 ALLOW FILTERING;
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/QUERY-5.PNG)

## last name Starting with j,s,g and count.
SELECT last_name,count(*) from emoloyees where last_name like 'j%' allow filtering;
SELECT last_name,count(*) from emoloyees where last_name like 'G%' allow filtering;
SELECT last_name,count(*) from emoloyees where last_name like 's%' allow filtering;
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/starts%20with%20g.PNG)
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/starts%20with%20jj.PNG)	
![](https://github.com/Ahamedrazi11-08/Big_Data_Programming-1/blob/master/ICP7/DOCUMENTATION/starts%20with%20s.PNG)  

 	


	
	
	
	
	
	
	
	
	


