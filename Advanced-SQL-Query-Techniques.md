1. Common Table Expressions(CTE's)
    * CTEs are temporary named results used for big queries.      
2. Window Functions
    * Windows functions perform calculations across the rows.
    * performs complex data analysis and transforms in a single SQL statement.
    * some functions are rank(), dense_rank(), row_number().   
3. Recursive Queries
    * allows you to traverse hierarchical data and nested queries.
    * runs a query repeatedly until the condition is met.   
4. Pivoting and Unpivoting
    * techniques for transforming rows into columns and vice versa.   
5. Analytic Functions
    * performs complex calculations within a single SQL query
    * LAG(): Retrieves the value from the previous row.
    * LEAD(): Retrieves the value from the next row.
    * FIRST_VALUE(): Retrieves the first value in the window.
    * LAST_VALUE(): Retrieves the last value in the window.
6. Subqueries - A query inside a query
    * scalar or single subquery - returns only one row and column.
    * multiple row subquery - returns multiple rows but one column.
    * Correlated subquery - condition between an outer and inner query.
    * nested subquery - query inside a subquery.
7. Partitioning and Windowing
    * logically divides the result set into partitions and applies a calculation for each partition.
    * often used with window functions.
8. Indexing
    * Indexing is used to improve the query performance as it creates a separate data structure to find the column values easily.
    * Types of indexes: unique index, primary index, composite index, full text index, spatial index.
9. Query Optimization
    * Used to improve the query performance by minimizing execution time and resource consumption.
    * explain or explain analyze keywords are used to know the execution time and how the query executes in MySQL.
10. User-Defined Functions(UDF's)
    * Also known as custom functions. 
    * helps to write our logic and can be written in many languages like SQL, Python, Java, JavaScript, etc.
11. Temporal Tables and Data Auditing
    * enables you to track changes over time, providing historical data changes over time.
    * used for banking, hr systems, and pricing tables.
12. Database Mirroring and Replication
    * using mysqldump - mysqldump -u [username] -p [database_name] > [backup_file.sql]
    * using MySQL Workbench - open MySQL Workbench > Server > Data Export > Select Schema > Select Path > Start Export



