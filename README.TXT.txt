CS6.302 - Software System Development
Lab 2 :: SQL - Stored Procedures and Cursors
Marks: 20

Submission: <your_rollnumber>_lab2.ZIP
Files: q1.sql, q2.sql, q3.sql, q4.sql, q5.sql, README.TXT

--------------------------------------------------------
Steps to Execute the Scripts
--------------------------------------------------------

1. Open MySQL Workbench and connect to your local MySQL server.

2. Create a new database for this lab:
   CREATE DATABASE lab2;
   USE lab2;

3. Run the following commands to create tables and insert sample data:
   - Copy the CREATE TABLE and INSERT INTO statements from the assignment into Workbench.
   - Execute them once.

4. Execute each SQL file (q1.sql, q2.sql, q3.sql, q4.sql, q5.sql):
   - File q1.sql contains the query for Question 1.
   - File q2.sql contains the query for Question 2.
   - File q3.sql contains the query for Question 3.
   - File q4.sql contains the query for Question 4.
   - File q5.sql contains the query for Question 5.

   Example:
   SOURCE /path/to/q1.sql;

5. To test:
   - For Q1: SELECT SubscriberName FROM Subscribers;
   - For Q2: Replace SubscriberID with desired ID in the WHERE clause.
   - For Q3: Run the INSERT...SELECT query to add a subscriber if not exists.
   - For Q4: Run the JOIN query to generate watch time reports.
   - For Q5: Run the LEFT JOIN query to get watch history for all subscribers.

6. Verify outputs against the sample data provided in the problem statement.

--------------------------------------------------------
Git Repository
--------------------------------------------------------

<https://github.com/sandesh62874/-SQL---Stored-Procedures-and-Cursors/upload/main>
