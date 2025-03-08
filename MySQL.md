# SQL
### SQL, short for Structured Query Language, is a standard programming language used to manage and manipulate data stored in relational databases, allowing users to query, update, and reorganize data

_**What it does:**_
* Data Definition: Defines the structure and organization of stored data and relationships between data items. 
* Data Retrieval: Retrieves specific data items or ranges of items. 
* Data Manipulation: Adds new data, removes or modifies existing data. 
* Access Control: Restricts user access to data, protecting it from unauthorized access. 
* Data Sharing: Coordinates data sharing by concurrent users. 

***

# MySQL
### MySQL is an open-source relational database management system (RDBMS) that uses SQL to store and manage data. It's developed and supported by Oracle. 

* Records: Single entry of row called records
* Entity: A smallest unit that can content a meaningful set of data
* Entity Instace: single row record / data
* Vertical Entity: column data
* Horizontal Entity: row data
* Database Object: Entity also called Objects

# Types of Programming
* Procedural – Like making chai, step-by-step: boil water, add tea leaves, milk, sugar, and strain. (C, Pascal)
* Declarative – Like ordering biryani at a restaurant: You say what you want, but don’t worry about how it's made. (SQL, Prolog)
* Object-Oriented – Like a thali, where each item (dal, sabzi, roti) is separate but works together as a meal. (Java, Python)
* Functional – Like making dosas, where the batter (function) remains the same, and you get different dosas without changing it. (Haskell, Lisp, scala)
 

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here are SQL commands for each component with examples:</p>
<hr>
<h2><strong>1️⃣ Data Query Language (DQL) – Retrieving Data</strong></h2>
<p>🔹 <strong>Command:</strong> <code inline="">SELECT</code><br>
🔹 <strong>Purpose:</strong> Retrieve data from a table<br>
🔹 <strong>Example:</strong></p>
<pre><code class="language-sql">SELECT * FROM employees;
</code></pre>
<p>🔹 <strong>Explanation:</strong> Fetches all columns from the <code inline="">employees</code> table.</p>
<hr>
<h2><strong>2️⃣ Data Definition Language (DDL) – Defining Database Structure</strong></h2>
<h3>🔹 <code inline="">CREATE</code> – Create a table</h3>
<pre><code class="language-sql">CREATE TABLE students (
    id INT PRIMARY KEY, 
    name VARCHAR(50), 
    age INT
);
</code></pre>
<p>➡️ <strong>Creates a <code inline="">students</code> table with <code inline="">id</code>, <code inline="">name</code>, and <code inline="">age</code> columns.</strong></p>
<h3>🔹 <code inline="">ALTER</code> – Modify a table</h3>
<pre><code class="language-sql">ALTER TABLE students ADD COLUMN email VARCHAR(100);
</code></pre>
<p>➡️ <strong>Adds a new column <code inline="">email</code> to the <code inline="">students</code> table.</strong></p>
<h3>🔹 <code inline="">DROP</code> – Delete a table</h3>
<pre><code class="language-sql">DROP TABLE students;
</code></pre>
<p>➡️ <strong>Deletes the <code inline="">students</code> table completely.</strong></p>
<h3>🔹 <code inline="">TRUNCATE</code> – Delete all rows (faster than <code inline="">DELETE</code>)</h3>
<pre><code class="language-sql">TRUNCATE TABLE students;
</code></pre>
<p>➡️ <strong>Removes all records but keeps the table structure.</strong></p>
<hr>
<h2><strong>3️⃣ Data Manipulation Language (DML) – Modifying Data</strong></h2>
<h3>🔹 <code inline="">INSERT</code> – Add a new record</h3>
<pre><code class="language-sql">INSERT INTO students (id, name, age) VALUES (1, 'Rahul', 22);
</code></pre>
<p>➡️ <strong>Inserts a student with ID <code inline="">1</code>, name <code inline="">Rahul</code>, and age <code inline="">22</code>.</strong></p>
<h3>🔹 <code inline="">UPDATE</code> – Modify existing records</h3>
<pre><code class="language-sql">UPDATE students SET age = 23 WHERE id = 1;
</code></pre>
<p>➡️ <strong>Updates the age of the student with ID <code inline="">1</code> to <code inline="">23</code>.</strong></p>
<h3>🔹 <code inline="">DELETE</code> – Remove records</h3>
<pre><code class="language-sql">DELETE FROM students WHERE id = 1;
</code></pre>
<p>➡️ <strong>Deletes the student with ID <code inline="">1</code>.</strong></p>
<hr>
<h2><strong>4️⃣ Data Control Language (DCL) – Controlling Access</strong></h2>
<h3>🔹 <code inline="">GRANT</code> – Give user permissions</h3>
<pre><code class="language-sql">GRANT SELECT, INSERT ON students TO user1;
</code></pre>
<p>➡️ <strong>Grants <code inline="">SELECT</code> and <code inline="">INSERT</code> privileges on <code inline="">students</code> to <code inline="">user1</code>.</strong></p>
<h3>🔹 <code inline="">REVOKE</code> – Remove user permissions</h3>
<pre><code class="language-sql">REVOKE INSERT ON students FROM user1;
</code></pre>
<p>➡️ <strong>Removes <code inline="">INSERT</code> permission from <code inline="">user1</code> on <code inline="">students</code>.</strong></p>
<hr>
<h2><strong>5️⃣ Transaction Control Language (TCL) – Managing Transactions</strong></h2>
<h3>🔹 <code inline="">COMMIT</code> – Save changes permanently</h3>
<pre><code class="language-sql">COMMIT;
</code></pre>
<p>➡️ <strong>Saves all changes made in the transaction.</strong></p>
<h3>🔹 <code inline="">ROLLBACK</code> – Undo changes before commit</h3>
<pre><code class="language-sql">ROLLBACK;
</code></pre>
<p>➡️ <strong>Undoes all changes made since the last <code inline="">COMMIT</code>.</strong></p>
<h3>🔹 <code inline="">SAVEPOINT</code> – Create a rollback checkpoint</h3>
<pre><code class="language-sql">SAVEPOINT sp1;
</code></pre>
<p>➡️ <strong>Creates a savepoint <code inline="">sp1</code> that can be used to roll back to.</strong></p>
<h3>🔹 <code inline="">ROLLBACK TO SAVEPOINT</code> – Undo to a specific savepoint</h3>
<pre><code class="language-sql">ROLLBACK TO sp1;
</code></pre>
<p>➡️ <strong>Rolls back changes to savepoint <code inline="">sp1</code> without affecting earlier commits.</strong></p>
<hr>
<h3><strong>🔹 System-Level SQL Commands</strong></h3>

Command | Purpose | Example
-- | -- | --
SHOW DATABASES; | List all databases | SHOW DATABASES;
USE database_name; | Select a database | USE school;
DESC table_name; | Show table structure | DESC students;
SHOW TABLES; | List all tables in a database | SHOW TABLES;

