## Delete Duplicate Emails
### Question 
Write a SQL query to delete all duplicate email entries in a table named Person, keeping only unique emails based on its smallest Id.
```
+----+------------------+
| Id | Email            |
+----+------------------+
| 1  | john@example.com |
| 2  | bob@example.com  |
| 3  | john@example.com |
+----+------------------+
```
Id is the primary key column for this table.
For example, after running your query, the above Person table should have the following rows:
```
+----+------------------+
| Id | Email            |
+----+------------------+
| 1  | john@example.com |
| 2  | bob@example.com  |
+----+------------------+
```
### Solution
#### Join
**Note**: It should alter the table itself.
To Compare two elements, join the table itself first.
```sql
delete p1 from Person p1 join Person p2 where p1.Email=p2.Email and p1.Id>p2.Id;
```
#### Group by
**Note**: solution 
```sql
delete from Person where Id not in (select Id from Person group by Email);
```
will report **You can't specify target table 'Person' for update in FROM clause.** 
```sql
delete from Person where Id not in (select * from (select min(Id) from Person p group by Email) t);
```

### [back](Database)