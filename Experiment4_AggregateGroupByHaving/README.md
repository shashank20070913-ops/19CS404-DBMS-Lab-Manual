# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
<img width="1082" height="592" alt="image" src="https://github.com/user-attachments/assets/d9feffb8-e1a7-4cdb-a98d-bfa6d1af32df" />

-- Paste your SQL code below for Question 1

<img width="437" height="163" alt="image" src="https://github.com/user-attachments/assets/5ca39897-ce57-4743-aed5-a788722744e7" />


**Output:**
<img width="868" height="658" alt="image" src="https://github.com/user-attachments/assets/9f6fcc37-9efe-47a0-978a-275cd55c6af9" />




**Question 2**
---
-- Paste Question 2 here
<img width="1160" height="602" alt="image" src="https://github.com/user-attachments/assets/d377250c-b6cf-4f1e-8b5d-4727846c7376" />

Paste your SQL code below for Question 2
<img width="912" height="665" alt="image" src="https://github.com/user-attachments/assets/6b68e02e-0200-4251-b73a-816cb4b41727" />
**Output:**
<img width="437" height="142" alt="image" src="https://github.com/user-attachments/assets/d5583296-d060-4fa1-9372-e7954266eadf" />





**Question 3**
<img width="1115" height="633" alt="image" src="https://github.com/user-attachments/assets/55bd1b96-18cf-4a77-8361-1bba815a64d3" />



-- Paste your SQL code below for Question 3

<img width="931" height="728" alt="image" src="https://github.com/user-attachments/assets/da91c929-ff95-4425-9dac-825e333f0b66" />
**Output:**

<img width="463" height="150" alt="image" src="https://github.com/user-attachments/assets/115a931a-1bbf-4a49-89f7-e865f742f084" />

**Question 4**
---
-- Paste Question 4 here
<img width="867" height="467" alt="image" src="https://github.com/user-attachments/assets/d08acb2a-62cc-49ca-a582-60b6ca3d0c83" />


<img width="655" height="187" alt="image" src="https://github.com/user-attachments/assets/9b02d705-72ad-4b84-a2f0-9c41024d168c" />



**Output:**
<img width="900" height="502" alt="image" src="https://github.com/user-attachments/assets/44139f31-312f-4b93-a5aa-395ce9f6006b" />



**Question 5**
-- Paste Question 5 here

<img width="670" height="327" alt="image" src="https://github.com/user-attachments/assets/f555c909-540c-4ae1-8923-8a776417c4e5" />
<img width="512" height="166" alt="image" src="https://github.com/user-attachments/assets/6c8d98c5-5a42-4dc7-add4-b8cbf6ec5da1" />


**Output:**
<img width="457" height="307" alt="image" src="https://github.com/user-attachments/assets/7eeb0dc1-5cf2-415a-8889-c2fe02e6602a" />


**Question 6**
<img width="805" height="487" alt="image" src="https://github.com/user-attachments/assets/05575c38-1359-417a-9a81-cc76947e3dd1" />


<img width="500" height="107" alt="image" src="https://github.com/user-attachments/assets/2f1a8195-98a9-4044-8d49-4f996001ad7a" />


**Output:**
<img width="617" height="306" alt="image" src="https://github.com/user-attachments/assets/64cc7ae6-8250-4630-806d-3374e1ce04c8" />


**Question 7**
<img width="1193" height="478" alt="image" src="https://github.com/user-attachments/assets/9b92b61d-44e5-48ea-b08e-06c0d7a58219" />


<img width="426" height="100" alt="image" src="https://github.com/user-attachments/assets/c08ddc31-d8e2-4866-8f66-a120739a5525" />


**Output:**
<img width="727" height="317" alt="image" src="https://github.com/user-attachments/assets/d0b322f7-5c32-418a-afd7-94b691b6aa30" />


**Question 8**
---
-- Paste Question 8 here
<img width="1268" height="522" alt="image" src="https://github.com/user-attachments/assets/faf89434-9413-4bfe-a5d2-4daf4c4f08dd" />

```sql
-- Paste your SQL code below for Question 8
```

**Output:**

![Output8](output.png)

**Question 9**
---
-- Paste Question 9 here

```sql
-- Paste your SQL code below for Question 9
```
<img width="508" height="173" alt="image" src="https://github.com/user-attachments/assets/56712e69-2c48-4b8e-a46e-89779dd75392" />

**Output:**

<img width="652" height="290" alt="image" src="https://github.com/user-attachments/assets/c2088296-5e67-4de5-8383-38f4e23a9b98" />


**Question 10**
---
-- Paste Question 10 here

<img width="938" height="533" alt="image" src="https://github.com/user-attachments/assets/82240cd3-4bd9-4609-ab53-2daba2316102" />

<img width="436" height="150" alt="image" src="https://github.com/user-attachments/assets/6f24ca33-64d1-4ea1-a77b-f25b8c83e7e4" />

**Output:**

<img width="705" height="347" alt="image" src="https://github.com/user-attachments/assets/b37571b2-c4d6-4ee3-8520-e799f3416462" />



## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
