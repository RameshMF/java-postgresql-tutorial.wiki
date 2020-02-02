This tutorial has been prepared for the beginners to help them understand the basic to advanced concepts related to PostgreSQL Database.

# What is PostgreSQL?

PostgreSQL is a general-purpose and object-relational database management system, the most advanced open-source database system. PostgreSQL was designed to run on UNIX-like platforms. However, PostgreSQL was then also designed to be portable so that it could run on various platforms such as Mac OS X, Solaris, and Windows.

PostgreSQL is free and open-source software. Its source code is available under PostgreSQL license, a liberal open source license. You are free to use, modify and distribute PostgreSQL in any form.

PostgreSQL requires very minimum maintained efforts because of its stability.  Therefore, if you develop applications based on PostgreSQL, the total cost of ownership is low in comparison with other database management systems.

# Install PostgreSQL
Use below link to install PostgreSQL step by step:
https://www.postgresqltutorial.com/install-postgresql/

# Connect To a PostgreSQL Database Server
In this section, we will see how to connect to the PostgreSQL Database Server via an interactive terminal program called psql and via the pgAdmin application.

## Connect to PostgreSQL database server using psql
psql is an interactive terminal program provided by PostgreSQL. It allows you to interact with the PostgreSQL database server such as executing SQL statements and managing database objects.

In this through the tutorial, we will be using psql to interact with the PostgreSQL database server.

# PostgreSQL CREATE DATABASE
In this section, we will see how to create a new database in your PostgreSQL. PostgreSQL provides two ways of creating a new database −

* Using CREATE DATABASE, an SQL command.
* Using createdb a command-line executable.

## Using CREATE DATABASE
This command will create a database from the PostgreSQL shell prompt, but you should have the appropriate privilege to create a database. By default, the new database will be created by cloning the standard system database template1.

### Syntax
The basic syntax of CREATE DATABASE statement is as follows −
```sql
CREATE DATABASE dbname;
```
where dbname is the name of a database to create.

### Example
The following is a simple example, which will create mydb in your PostgreSQL schema
```sql
postgres=# CREATE DATABASE mydb;
postgres-# 
```
## Using createdb Command
### Syntax
The syntax for createdb is as shown below −
```sql
createdb [option...] [dbname [description]]
```
### Example
Go to the bin directory and execute the following command to create a database.
```sql
C:\Program Files\PostgreSQL\11\bin> createdb -h localhost -p 5432 -U postgres mydb
password ******
```
# PostgreSQL Show Databases
Let's see how to show databases in a PostgreSQL database server.

In MySQL, you can show all databases in the database server using the SHOW DATABASES statement. PostgreSQL does not provide this statement directly but offers you something similar. PostgreSQL provides you with two ways to show databases.

If you are using psql tool to connect to the PostgreSQL database server, you can issue the \l command to shows all databases in the current server as follows:

```
\l
```
Example:

```
mydb=# \l
                                         List of databases
   Name    |  Owner   | Encoding |      Collate       |       Ctype        |   Access privileges
-----------+----------+----------+--------------------+--------------------+-----------------------
 mydb      | postgres | UTF8     | English_India.1252 | English_India.1252 |
 postgres  | postgres | UTF8     | English_India.1252 | English_India.1252 |
 template0 | postgres | UTF8     | English_India.1252 | English_India.1252 | =c/postgres          +
           |          |          |                    |                    | postgres=CTc/postgres
 template1 | postgres | UTF8     | English_India.1252 | English_India.1252 | =c/postgres          +
           |          |          |                    |                    | postgres=CTc/postgres
(4 rows)
```

# PostgreSQL DROP DATABASE
In this section, we will learn how to delete the existing database by using the PostgreSQL DROP DATABASE statement.

There are two options to delete a database −

* Using DROP DATABASE, an SQL command.
* Using dropdb a command-line executable.
## Using DROP DATABASE
This command drops a database. It removes the catalog entries for the database and deletes the directory containing the data. It can only be executed by the database owner. This command cannot be executed while you or anyone else is connected to the target database (connect to postgres or any other database to issue this command).

### Syntax
The syntax for DROP DATABASE is given below −
```
DROP DATABASE [ IF EXISTS ] name
```
### Example
The following is a simple example, which will delete mydb from your PostgreSQL schema −
```sql
postgres=# DROP DATABASE mydb;
postgres-# 
```
## Using dropdb Command
PostgresSQL command-line executable dropdb is a command-line wrapper around the SQL command DROP DATABASE.
### Syntax
The syntax for dropdb is as shown below −
```
dropdb  [option...] dbname
```
### Example
The following example demonstrates deleting a database from OS command prompt −
```
dropdb -h localhost -p 5432 -U postgress mydb
Password for user postgress: ****
```
# PostgreSQL - CREATE Table
The PostgreSQL CREATE TABLE statement is used to create a new table in any of the given database.
### Syntax
Basic syntax of CREATE TABLE statement is as follows −
```sql
CREATE TABLE table_name(
   column1 datatype,
   column2 datatype,
   column3 datatype,
   .....
   columnN datatype,
   PRIMARY KEY( one or more columns )
);
```
### Example
```sql
CREATE TABLE users (
ID INT PRIMARY KEY NOT NULL, 
NAME TEXT NOT NULL,  
EMAIL VARCHAR(50),  
COUNTRY VARCHAR(50),  
PASSWORD VARCHAR(50));
```

# PostgreSQL - Show Tables
You can verify if your table has been created successfully using \d command, which will be used to list down all the tables in an attached database.
```
mydb-# \d
```
The above given PostgreSQL statement will produce the following result −
```sql
mydb=# \d
         List of relations
 Schema | Name  | Type  |  Owner
--------+-------+-------+----------
 public | users | table | postgres
(1 row)
```
# PostgreSQL - Describe Table
Use \d tablename to describe each table as shown below −
```
mtdb-# \d users
```
The above given PostgreSQL statement will produce the following result −
```sql
mydb=# \d users
                       Table "public.users"
  Column  |         Type          | Collation | Nullable | Default
----------+-----------------------+-----------+----------+---------
 id       | integer               |           | not null |
 name     | text                  |           | not null |
 email    | character varying(50) |           |          |
 country  | character varying(50) |           |          |
 password | character varying(50) |           |          |
Indexes:
    "users_pkey" PRIMARY KEY, btree (id)
```
# PostgreSQL - DROP Table
The PostgreSQL DROP TABLE statement is used to remove a table definition and all associated data, indexes, rules, triggers, and constraints for that table.
### Syntax
Basic syntax of DROP TABLE statement is as follows −
```sql
DROP TABLE table_name;
```
### Example
We had created the "users" table in the previous example. First, verify this table (use \d to list the table) −

mydb-# \d
This would produce the following result −

```sql
mydb=# \d
         List of relations
 Schema | Name  | Type  |  Owner
--------+-------+-------+----------
 public | users | table | postgres
(1 row)
```
This means the "users" table is present. So let us drop it as follows −
```
mydb=# drop table users
```
This would produce the following result −
```
mydb=# drop table users;
DROP TABLE
mydb=#
```
The message returned DROP TABLE indicates that drop command is executed successfully.

We can also delete multiple tables with a single statement. Example:
```sql
DROP TABLE table_name1, table_name2, table_name3;
```

# PostgreSQL - INSERT Query
The PostgreSQL INSERT INTO statement allows one to insert new rows into a table. One can insert a single row at a time or several rows as a result of a query.

### Syntax
The basic syntax of the INSERT INTO statement is as follows −
```
INSERT INTO TABLE_NAME (column1, column2, column3,...columnN)
VALUES (value1, value2, value3,...valueN);
```
Here, column1, column2,...columnN are the names of the columns in the table into which you want to insert data.

### Example
Let's create "users" table in "mydb" database:
```sql
CREATE TABLE users (
ID INT PRIMARY KEY NOT NULL, 
NAME TEXT NOT NULL,  
EMAIL VARCHAR(50),  
COUNTRY VARCHAR(50),  
PASSWORD VARCHAR(50));
```
Let's insert two records into above created "users" table:
```sql
INSERT INTO users  (id, name, email, country, password) VALUES  (2, 'Ramesh', 'ramesh@gmail.com', 'India', 'password123')
INSERT INTO users  (id, name, email, country, password) VALUES  (3, 'John', 'john@gmail.com', 'US', 'password123')
```
# PostgreSQL - SELECT Query
PostgreSQL SELECT statement is used to fetch the data from a database table, which returns data in the form of the result table. These result tables are called result-sets.

### Syntax
The basic syntax of the SELECT statement is as follows −
```sql
SELECT column1, column2, columnN FROM table_name;
```
Here, column1, column2...are the fields of a table, whose values you want to fetch. If you want to fetch all the fields available in the field then you can use the following syntax −
```sql
SELECT * FROM table_name;
```
### Example
Let's fetch records from few fields:
```sql
select id, name from users;
```
This would produce the following result −
```sql
mydb=# select id, name from users;
 id |  name
----+--------
  2 | Ramesh
  3 | John
(2 rows)
```
If you want to fetch all the fields of "users" table, then use the following query −
```sql
mydb=# select * from users;
 id |  name  |      email       | country |  password
----+--------+------------------+---------+-------------
  2 | Ramesh | ramesh@gmail.com | India   | password123
  3 | John   | john@gmail.com   | US      | password123
(2 rows)
```

# PostgreSQL - Rename Table
Let's discuss how to rename a table by using the PostgreSQL RENAME table clause of the  ALTER TABLE statement.



### Syntax
To rename an existing table, you use the ALTER TABLE statement as follows:
```

ALTER TABLE table_name
RENAME TO new_table_name;
```
### Example
We have created the "users" table in the previous example. Let's rename this table to "users_demo":
```sql
mydb=# ALTER TABLE users RENAME TO users_demo;
ALTER TABLE
mydb=#
```

# PostgreSQL ADD COLUMN
In this section, we will discuss how to use the PostgreSQL ADD COLUMN statement to add one or more columns to an existing database table.

### Syntax
To add a new column to an existing table, you use the ALTER TABLE ADD COLUMN statement as follows:

```sql
ALTER TABLE table_name
ADD COLUMN new_column_name data_type;
```
To add multiple columns to an existing table, you use multiple ADD COLUMN clauses in the ALTER TABLE statement as follows:

```sql
ALTER TABLE table_name
ADD COLUMN new_column_name_1 data_type constraint,
ADD COLUMN new_column_name_2 data_type constraint,
...
ADD COLUMN new_column_name_n data_type constraint;
```
### Example
The following CREATE TABLE statement creates a new table named customers with two columns: id and customer_name:
```sql
CREATE TABLE customers (
   id SERIAL PRIMARY KEY,
   customer_name VARCHAR NOT NULL
);
```
To add the phone column to the customers table, you use the following statement:
```sql
ALTER TABLE customers 
ADD COLUMN phone VARCHAR;
```
The following statement adds the fax and email columns to the customers table:

```
ALTER TABLE customers 
 ADD COLUMN fax VARCHAR,
 ADD COLUMN email VARCHAR;
```
The following command describes the customers table structure.
```sql
#mydb=# \d customers
                                     Table "public.customers"
    Column     |       Type        | Collation | Nullable |                Default
---------------+-------------------+-----------+----------+---------------------------------------
 id            | integer           |           | not null | nextval('customers_id_seq'::regclass)
 customer_name | character varying |           | not null |
 phone         | character varying |           |          |
 fax           | character varying |           |          |
 email         | character varying |           |          |
Indexes:
    "customers_pkey" PRIMARY KEY, btree (id)
```
# PostgreSQL DROP COLUMN
Let's use the PostgreSQL DROP COLUMN clause in the ALTER TABLE statement to remove one or more columns of a table.
###  Syntax
To drop a column of a table, you use the DROP COLUMN clause in the ALTER TABLE statement as follows:
```sql
ALTER TABLE table_name 
DROP COLUMN column_name;
```
When you remove a column from a table, PostgreSQL will automatically remove all of its indexes and constraints involving the column.


If you want to drop multiple columns of a table in a single command, you use the following statement:

```sql
ALTER TABLE table_name
DROP COLUMN column_name_1,
DROP COLUMN column_name_2,
...;
```
Notice that each DROP COLUMN clause is separated by a comma (,).
### Example
The following example show how to drop a single column from "customers" table:
```sql
mydb=# ALTER TABLE customers
mydb-# drop column fax;
ALTER TABLE
mydb=# \d customers
                                     Table "public.customers"
    Column     |       Type        | Collation | Nullable |                Default
---------------+-------------------+-----------+----------+---------------------------------------
 id            | integer           |           | not null | nextval('customers_id_seq'::regclass)
 customer_name | character varying |           | not null |
 phone         | character varying |           |          |
 email         | character varying |           |          |
Indexes:
    "customers_pkey" PRIMARY KEY, btree (id)
```
The following example shows how to drop a multiple columns from "customers" table:
```sql
mydb=# ALTER TABLE customers drop column phone, drop column email;
ALTER TABLE
mydb=#
```
Output:
```
mydb=# ALTER TABLE customers drop column phone, drop column email;
ALTER TABLE
mydb=# \d customers
                                     Table "public.customers"
    Column     |       Type        | Collation | Nullable |                Default
---------------+-------------------+-----------+----------+---------------------------------------
 id            | integer           |           | not null | nextval('customers_id_seq'::regclass)
 customer_name | character varying |           | not null |
Indexes:
    "customers_pkey" PRIMARY KEY, btree (id)

```

# PostgreSQL - UPDATE Query
The PostgreSQL UPDATE Query is used to modify the existing records in a table. You can use WHERE clause with UPDATE query to update the selected rows. Otherwise, all the rows would be updated.

### Syntax
The basic syntax of UPDATE query with WHERE clause is as follows −
```sql
UPDATE table_name
SET column1 = value1, column2 = value2...., columnN = valueN
WHERE [condition];
```
You can combine N number of conditions using AND or OR operators.

### Example
Consider the table "users", having records as follows −
```sql
mydb=# select * from users;
 id |  name  |      email       | country |  password
----+--------+------------------+---------+-------------
  2 | Ramesh | ramesh@gmail.com | India   | password123
  3 | John   | john@gmail.com   | US      | password123
(2 rows)
```
The following is an example, which would update name for a user, whose ID is 1 −

```sql
mydb=# update users set name = 'Rama' where id = 2;
UPDATE 1
mydb=#
```
Let's verify it:
```sql
mydb=# select * from users;
 id | name |      email       | country |  password
----+------+------------------+---------+-------------
  3 | John | john@gmail.com   | US      | password123
  2 | Rama | ramesh@gmail.com | India   | password123
(2 rows)
```
More examples:
```sql
mydb=# update users set country = 'India', password = 'secret';
UPDATE 2
mydb=# select * from users;
 id | name |      email       | country | password
----+------+------------------+---------+----------
  3 | John | john@gmail.com   | India   | secret
  2 | Rama | ramesh@gmail.com | India   | secret
(2 rows)
```

# PostgreSQL - DELETE Query
The PostgreSQL DELETE Query is used to delete the existing records from a table. You can use WHERE clause with DELETE query to delete the selected rows. Otherwise, all the records would be deleted.

### Syntax
The basic syntax of DELETE query with WHERE clause is as follows −
```sql
DELETE FROM table_name
WHERE [condition];
```
You can combine N number of conditions using AND or OR operators.

### Example
Consider the table users, having records as follows −
```sql
mydb=# select * from users;
 id | name |      email       | country | password
----+------+------------------+---------+----------
  3 | John | john@gmail.com   | India   | secret
  2 | Rama | ramesh@gmail.com | India   | secret
```

The following is an example, which would DELETE a user whose ID is 2 −

```sql
mydb=# delete from users where id = 2;
```
Now, "users" table will have the following records −

```sql
mydb=# select * from users;
 id | name |     email      | country | password
----+------+----------------+---------+----------
  3 | John | john@gmail.com | India   | secret
(1 row)
```
If you want to DELETE all the records from "users" table, you do not need to use WHERE clause with DELETE queries, which would be as follows −
```
mydb=# DELETE FROM users;
```