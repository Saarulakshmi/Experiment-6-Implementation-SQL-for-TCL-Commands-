# Experiment 6: Implementation SQL for TCL Commands

## Aim

To implement Transaction Control Language (TCL) commands such as COMMIT, ROLLBACK, SAVEPOINT, and ROLLBACK TO SAVEPOINT using SQL and verify transaction operations.

## Algorithm

1. Start the program.
2. Create a database named COLLEGE.
3. Select the COLLEGE database.
4. Create the STUDENT table with Student ID, Name, Department, and Marks.
5. Insert student records into the STUDENT table.
6. Use COMMIT to permanently save the inserted records.
7. Start a new transaction using START TRANSACTION.
8. Create a savepoint named sp1.
9. Insert a new student record.
10. Create another savepoint named sp2.
11. Update the marks of an existing student.
12. Display the records to verify the changes.
13. Use ROLLBACK TO SAVEPOINT sp2 to undo changes made after sp2.
14. Display the records and verify the rollback.
15. Use ROLLBACK TO SAVEPOINT sp1 to undo changes made after sp1.
16. Display the records and verify the rollback.
17. Use COMMIT to permanently save the remaining transaction changes.
18. Display the final contents of the STUDENT table.
19. Stop the program.

## Procedure

1. Open any SQL environment such as MySQL Workbench.
2. Create a new SQL query.
3. Type or paste the given TCL commands.
4. Execute the commands to create the COLLEGE database and select it.
5. Create the STUDENT table with the required fields.
6. Insert the initial student records into the table.
7. Execute the COMMIT command to permanently save the inserted records.
8. Start a new transaction using START TRANSACTION.
9. Create a savepoint using SAVEPOINT sp1.
10. Insert a new student record and create another savepoint using SAVEPOINT sp2.
11. Update the marks of an existing student and display the table contents.
12. Execute ROLLBACK TO SAVEPOINT sp2 and verify that the update is undone.
13. Execute ROLLBACK TO SAVEPOINT sp1 and verify that the insertion after sp1 is undone.
14. Execute COMMIT to save the remaining transaction.
15. Display the final contents of the STUDENT table using SELECT.
16. Observe and verify the effects of the TCL commands.

## Program

```sql
CREATE DATABASE COLLEGE;

USE COLLEGE;

CREATE TABLE STUDENT (
    Student_ID INT PRIMARY KEY,
    Name VARCHAR(50),
    Department VARCHAR(30),
    Marks INT
);

INSERT INTO STUDENT VALUES (101, 'Arun', 'CSE', 85);

INSERT INTO STUDENT VALUES (102, 'Bala', 'ECE', 78);

COMMIT;

START TRANSACTION;

SAVEPOINT sp1;

INSERT INTO STUDENT VALUES (103, 'Chris', 'EEE', 90);

SAVEPOINT sp2;

UPDATE STUDENT
SET Marks = 95
WHERE Student_ID = 101;

SELECT * FROM STUDENT;

ROLLBACK TO SAVEPOINT sp2;

SELECT * FROM STUDENT;

ROLLBACK TO SAVEPOINT sp1;

SELECT * FROM STUDENT;

COMMIT;

SELECT * FROM STUDENT;
```

## Output

### After Initial Commit

<img width="497" height="112" alt="image" src="https://github.com/user-attachments/assets/2b9b011a-c780-4a26-bebe-29898ab0e11b" />


### After Savepoint sp1

<img width="496" height="111" alt="image" src="https://github.com/user-attachments/assets/56603d2d-290e-4c67-8db4-e9ac5a5b6a9d" />


### After Savepoint sp2

<img width="495" height="138" alt="image" src="https://github.com/user-attachments/assets/47d61927-95e6-4880-b980-c74a038f50e7" />


### After Updation

<img width="496" height="133" alt="image" src="https://github.com/user-attachments/assets/66f864dc-6b28-4b14-92a5-5d70dcb5b954" />


### Rollback to sp2

<img width="493" height="140" alt="image" src="https://github.com/user-attachments/assets/2f11de5a-0379-4363-b280-7bd30fdc4929" />


### Rollback to sp1

<img width="497" height="136" alt="image" src="https://github.com/user-attachments/assets/af2ce8a3-c53a-4115-ad3e-098d06300338" />


### After Final Commit

<img width="492" height="122" alt="image" src="https://github.com/user-attachments/assets/8d4d3df9-89fe-4802-8dcc-2c1a0a6a0765" />


## Result

Thus, the TCL commands COMMIT, ROLLBACK, SAVEPOINT, and ROLLBACK TO SAVEPOINT were successfully implemented and the transaction operations were verified.
