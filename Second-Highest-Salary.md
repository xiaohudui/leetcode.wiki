## Second Highest Salary

### Question
Write a SQL query to get the second highest salary from the Employee table.
```
+----+--------+
| Id | Salary |
+----+--------+
| 1  | 100    |
| 2  | 200    |
| 3  | 300    |
+----+--------+
```
For example, given the above Employee table, the second highest salary is 200. If there is no second highest salary, then the query should return null.

### Solution
#### count,join
**Note : ** Empty set is different from NULL.
```sql
select max(Salary) as SecondHighestSalary from Employee e where (select count(distinct(Salary)) from Employee where Salary>=e.Salary)=2;
```

#### limit
Limit m,n means from (m+1) to m+n
```sql
SELECT (SELECT distinct(Salary) FROM Employee ORDER BY Salary DESC LIMIT 1,1);
```

### [back](Database)