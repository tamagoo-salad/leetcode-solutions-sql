## 181. Employees Earning More Than Their Managers
---
#####  Level: Easy

**Table:** `Employees`

| Column Name | Type    |
| ----------- | ------- |
| id          | int     |
| name        | varchar |
| salary      | int     |
| managerId   | int     |

id is the primary key (column with unique values) for this table.
Each row of this table indicates the ID of an employee, their name, salary, and the ID of their manager.

Write a solution to find the employees who earn more than their managers.
Return the result table in **any order**. The result format is in the following example:

Return the result table ordered by `score` in descending order.

**Input:**

| id  | name  | salary | managerId |
| --- | ----- | ------ | --------- |
| 1   | Joe   | 70000  | 3         |
| 2   | Henry | 80000  | 4         |
| 3   | Sam   | 60000  | Null      |
| 4   | Max   | 90000  | Null      |


**Output:**

| Employee |
| -------- |
| Joe      |


#### SOLUTION

``` MySQL
SELECT e.name AS Employee
FROM Employee e
JOIN Employee m ON e.managerId = m.id
WHERE e.salary > m.salary;
```
