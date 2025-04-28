* An index in SQL retrieves the data faster for joins and complex queries.
* It works by creating the data structure that provides a pointer to tables for retrieval.
* acts as a table of contents for a database.
* Types of indexes are unique and non-unique indexes.
* A unique index does not allow duplicates in the indexed columns, and a non-unique index speeds up retrieval without considering duplicates.   

**Creating an Index:**
* Single column indexes
> syntax: `create index index_name on table_name(column_name)`   
> example: `create index first_name_index on employees(first_name)`
* Multi-column indexes
> syntax: `create index index_name on table_name(column_1, column_2, ..)`   
> example: `create index name_index on employees(first_name, last_name)`
* Unique indexes
> syntax: `create unique index index_name on table_name(column_name)`   
> example: `create unique index employee_id_unique_idx on employees(employee_id)`

**Types of Indexes:**
1. Primary Index: created automatically when we define a primary key in the table. hence making sure the values of the column are unique and not null.
2. Unique Index: makes sure the column values are unique while inserting or updating. use when you want the values of the column should be unique, but do not want it as the primary key.
3. Full text Index: used for columns with a large quantity of text, but performs searching.   
`create fulltext index idx_fulltext_column_name on table_name (text_column_name);`   
`select * from table_name where match(column_name) against(input_string);`
4. Composite Index: create on one or more columns(multi-column indexes), for eg, on first_name and last_name
5. Spatial Index: created on geographic data(mapping, location-based services, geographic info systems)   
`create spatial index idx_spatial_column_name on table_name (spatial_column_name);`

**Show Existing Indexes:**   
`show index from table_name;`

**Removing an Index:**   
`drop index index_name;`
* Remove an index if you are not using it, as they can impact performance if misused.

**Altering and Index:**   
`alter index index_name on table_name rebuild;`

**Renaming an Index**   
`exec sp_rename ‘old_index_name’, ‘new_index_name’, ‘INDEX’;`

* For large tables, when the data is not null and does not change frequently, we can use indexes
* For small tables, when the data changes frequently, we cannot use indexes as it is not beneficial.