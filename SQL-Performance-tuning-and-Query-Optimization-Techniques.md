### SQL Performance tuning
-> Performance tuning is enhancing SQL queries to speed up server performance.   
-> Properly tuned queries execute faster, reducing load time on the server. 
  
-> Factors that affect the execution in SQL Server are:
* **Table Size:** Large tables with millions of rows can slow down execution as it has to hit more rows.
* **Joins:** using complex join queries on multiple tables.
* **Aggregations:** Queries that have to aggregate a large number of rows can slow down performance.
* **Multiple users:** Simultaneous users executing queries.
* **Indexes:** Proper indexing can reduce execution time, but if it is misused leads to slow performance.

Ways to Find Slow SQL Queries in SQL Server   
1. **Create an Execution Plan:**  
     * **Include Explain or Explain Analyze keywords** in front of the query to know how it is executed and how much time it will take to execute the query   
 `explain select * from employees where employee_id=1;`   
![image](https://github.com/user-attachments/assets/10706001-c86c-424e-8c61-f4169238ecd7)   
`explain analyze select employees.employee_id, employees.project_id, projects.project_name from employees left join projects on employees.project_id = projects.project_id;`   
![image](https://github.com/user-attachments/assets/788651e0-8e9d-48e4-8762-0a0c5b2ce292)

2. **Monitor Resource Usage:**   
    * SQL Server's performance based CPU, Disk and memory. 
    * Windows Performance Monitor can evaluate these metrics.
3. **Use SQL DMVs to Find Slow Queries:**    
    * DVM's(Dynamic Management Views) helps identifying slow running queries, execution plans and resource consumption.

### Query Optimization Techniques
1. **select fields instead of select* ** - use select column_names instead of select * to improve the performance.
2. **Avoid select distinct:** - Even though distinct keyword removes duplicates it requires a lot of computing power to achieve this goal.
3. **use inner join instead of where for joins** - `SELECT GFG1.CustomerID, GFG1.Name, GFG1.LastSaleDate FROM GFG1, GFG2 WHERE GFG1.CustomerID = GFG2.CustomerID` instead use `SELECT GFG1.CustomerID, GFG1.Name, GFG1.LastSaleDate FROM GFG1 INNER JOIN GFG2 ON GFG1.CustomerID = GFG2.CustomerID`
4. **use where instead of having** - where filters the data before aggregation executing the query faster.
5. **Limit Wildcards to the End of a Search Term** - use like "No%" instead of "%No%" as it reduces the efficiency of indexes.
6. **Use LIMIT for Sampling Query Results** - using limit keyword helps in avoiding the querying of entire table.
7. **Run queries during off-peak hours.** - run heavy queries during the off-peak hours to avoid load on database.