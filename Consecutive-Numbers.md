## Consecutive Numbers
### Question
Write a SQL query to find all numbers that appear at least three times consecutively.
```
+----+-----+
| Id | Num |
+----+-----+
| 1  |  1  |
| 2  |  1  |
| 3  |  1  |
| 4  |  2  |
| 5  |  1  |
| 6  |  2  |
| 7  |  2  |
+----+-----+
```
For example, given the above Logs table, 1 is the only number that appears consecutively for at least three times.

### Solution
#### Time Exceeded Solution
Inner select view the variable of the outer select. 
```sql
select distinct(Num) from Logs outside where (select count(*) from Logs inside  where inside.Num=outside.Num and inside.Id>=outside.Id and inside.Id < (outside.Id+3))>=3;  
```

#### AC Solution
Use mysql variable add an rank to mark it is the 'rank' distinct number. 
```sql
select distinct(Num) from (select Num,@curRank := @curRank + if(Num=@prevNum,0,1) as rank,@prevNum:=Num from Logs,(select @curRank:=0) r, (select @prevNum:=null) p) t group by rank having count(*)>=3;
```
### [back](Database)