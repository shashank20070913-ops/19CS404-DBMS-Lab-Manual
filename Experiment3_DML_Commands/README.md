# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
--
-- Paste Question 1 here
<img width="1197" height="551" alt="image" src="https://github.com/user-attachments/assets/f1072c57-ce01-4880-8037-5cb6f58d132f" />

<img width="485" height="126" alt="image" src="https://github.com/user-attachments/assets/73126723-fedd-4c6a-8b90-5f61ad5f2408" />

**Output:**

<img width="1225" height="597" alt="image" src="https://github.com/user-attachments/assets/93d58e3f-1194-459d-85c6-39028375d74b" />


**Question 2**
<img width="1082" height="361" alt="image" src="https://github.com/user-attachments/assets/f23329ca-7c60-432e-ba49-ae8db5ff8a21" />
<img width="425" height="237" alt="image" src="https://github.com/user-attachments/assets/34e6543b-787a-47f2-847b-687086047c7c" />



**Output:**

<img width="1226" height="402" alt="image" src="https://github.com/user-attachments/assets/160933f2-ca51-4a63-ae2c-79f1258a9aea" />


**Question 3**
---
-- Paste Question 3 here

<img width="1070" height="336" alt="image" src="https://github.com/user-attachments/assets/e093f26b-301b-4078-9939-c91c5d39e37b" />
<img width="442" height="200" alt="image" src="https://github.com/user-attachments/assets/fd9132c4-3973-4240-965a-4f65188f1d2d" />


**Output:**

<img width="1273" height="413" alt="image" src="https://github.com/user-attachments/assets/6a7a6e91-81a9-48a7-9077-d12d5ba7fd90" />


**Question 4**
---
-- Paste Question 4 here
<img width="1282" height="632" alt="image" src="https://github.com/user-attachments/assets/f777b12b-0f94-421e-a7e6-3151933ea124" />
<img width="601" height="292" alt="image" src="https://github.com/user-attachments/assets/ff01092a-6b11-44dd-915e-87c52547ae10" />


**Output:**
<img width="1247" height="467" alt="image" src="https://github.com/user-attachments/assets/68020023-88e3-4b4a-998b-1b47d123f0c2" />


**Question 5**
<img width="1057" height="556" alt="image" src="https://github.com/user-attachments/assets/8b908e4e-2cec-4a56-ad57-56968eb987c4" />
<img width="506" height="127" alt="image" src="https://github.com/user-attachments/assets/cb8ab142-ef4d-4e6b-9211-7eba66669409" />


**Output:**
<img width="1322" height="407" alt="image" src="https://github.com/user-attachments/assets/7e286a26-f317-4492-94b0-2ef9453be0bf" />


**Question 6**
<img width="1225" height="676" alt="image" src="https://github.com/user-attachments/assets/a2e7f803-2806-4634-9c83-2f10215e8798" />
<img width="360" height="121" alt="image" src="https://github.com/user-attachments/assets/23756295-20dc-48be-b865-65fc695b2218" />



<img width="1262" height="545" alt="image" src="https://github.com/user-attachments/assets/dbc9a7ee-3c49-4542-b850-063ce6158b49" />


**Question 7**
---
-- Paste Question 7 here

<img width="1310" height="702" alt="image" src="https://github.com/user-attachments/assets/3471e36a-7f5a-47ea-96cf-c9fb3b39c0de" />
<img width="412" height="112" alt="image" src="https://github.com/user-attachments/assets/d6a34c1a-6a93-4be0-8536-7b876ee7afd8" />


**Output:**

<img width="1216" height="562" alt="image" src="https://github.com/user-attachments/assets/9a23c995-4057-4c72-badd-8259ad71aa5c" />


**Question 8**
---
-- Paste Question 8 here

<img width="1227" height="600" alt="image" src="https://github.com/user-attachments/assets/9f0efae7-edc8-46da-996f-25e9038479fa" />

<img width="502" height="247" alt="image" src="https://github.com/user-attachments/assets/a143adf2-4496-44f4-a131-9a4d55657f1c" />

**Output:**
<img width="1200" height="525" alt="image" src="https://github.com/user-attachments/assets/1e347f7a-9c38-421b-816d-4b72c28078d0" />


**Question 9**
---
-- Paste Question 9 here

<img width="1250" height="627" alt="image" src="https://github.com/user-attachments/assets/c66049f9-50a7-4a0a-b48c-79e5eccd8f15" />

<img width="620" height="187" alt="image" src="https://github.com/user-attachments/assets/c66cfc7e-23d4-482b-9730-0059603f479a" />

**Output:**
<img width="1242" height="452" alt="image" src="https://github.com/user-attachments/assets/dd82d06c-5c78-428e-906e-e94a549269fc" />


**Question 10**
---
-- Paste Question 10 here
<img width="1240" height="166" alt="image" src="https://github.com/user-attachments/assets/3bfe9c2e-0f4a-4128-8f2d-a726ba86891f" />
<img width="465" height="132" alt="image" src="https://github.com/user-attachments/assets/8f0045a6-0769-4c11-aec0-eb3dc04d75cc" />


`
**Output:**

<img width="1213" height="435" alt="image" src="https://github.com/user-attachments/assets/1033e78e-e481-44c7-8d15-f662a0f364a0" />

## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
