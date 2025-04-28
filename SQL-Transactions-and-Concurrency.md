### Transactions
* Essential for database integrity and consistency in relational databases.
* A group of SQL statements is executed as a single unit, ensuring that all operations will succeed or none will.
* These operations can contain INSERT, UPDATE, or DELETE.
* The transaction's main goal is to ensure all operations succeed or roll back completely if an error occurs.   

Key Properties of SQL Transactions: ACID
* **Atomicity:** The outcome of a transaction should be either completely successful or completely unsuccessful.
* **Consistency:** Database should remain in a valid state before and after a transaction. (If any error occurs in between, the transaction should be rolled back completely.)
* **Isolation:** Ensuring that transactions cannot read each other or interfere with other transactions until they are committed.
* **Durability:** Once a transaction is completed, the updates and modifications to the database are stored even in the event of failure.

**SQL Transaction Control Commands**
1. Begin transaction - begins a transaction. All SQL Statements after this command will be a part of the transaction until commit or rollback is entered.   
 `START TRANSACTION`
2. Commit - commits the current transaction. used to commit the transaction if all statements executed successfully.   
3. Rollback - rolls back the current transaction. used to roll back the transaction when an error occurred.
4. savepoint - We can include intermediate points while executing a transaction. if any error occurs, instead of the whole transaction, we can rollback to specific savepoint.
5. Rollback to savepoint savepoint_name - rolls back the transaction to the specific savepoint   
 `ROLLBACK TO SAVEPOINT savepoint_name`

### Concurrency
* The ability for multiple users to access and change data in the same table or view at the same time without risking losing data integrity.
* We can handle concurrency in SQL by using a locking mechanism (but it is not recommended as it locks the whole table We can use the start transaction statement as it locks rows in which the transaction is happening.)
* Without concurrency, the database can allow dirty reads, lost updates, and inconsistent reads.   
    **Dirty Read:** A transaction can read another transaction's uncommitted changes.    
    **Lost Updates:** When two or more transaction updates the data simultaneously, one update may override the other, causing data loss.   
    **Inconsistent Reads:** transaction reads data multiple times, and the data might change between reads due to another transaction, causing data mismatch.

To achieve concurrency:    
1. Basic Transaction Handling - Use transactions, commit, and rollbacks.
2. Using Locking - Locking tables to prevent other transactions from modifying the data.
3. Implementing isolation levels   
   **READ UNCOMMITTED:** The lowest isolation level, where transactions can read uncommitted changes made by other transactions.   
   **READ COMMITTED:** Ensures that only committed changes are visible to other transactions.   
   **REPEATABLE READ:** MySQL's default isolation level, where repeated reads produce the same results within a transaction.   
   **SERIALIZABLE:** The strictest level, preventing other transactions from reading or writing the involved data until the transaction is complete.

Best Practices:
1. Use appropriate isolation levels.
2. Minimize lock duration.
3. Avoid Unnecessary locks.
4. Handle deadlocks - use try and catch to manage deadlocks. (deadlock - two or more transactions are blocked indefinitely because each is waiting for another to release a resource that it needs.)