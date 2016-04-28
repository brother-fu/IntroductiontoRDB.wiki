## Select 探秘
- [x] 可以是对其余select 变量一个取值都对应着一个的值的变量？
```SQL
Select Score, (select count(distinct Y.Score) from Scores Y where Y.Score >= X.Score) Rank
from Scores X
order by Score DESC
```

## From 以及 Where的扩展

**From,  此时必须要有alias变量来表示暂时create的table, 下例中的P**
```sql
select Id from 
(select X.Id from Person X, Person Y where X.Id > Y.Id && X.Email = Y.Email) P
```


**Where 后用`select count(X)` 做条件的很常用 :yum:**
```SQL
select Y.Name, X.Name, X.Salary
from Employee X, Department Y
where X.departmentId = Y.Id and 
(select count(distinct Salary) from Employee where DepartmentId = X.DepartmentId and Salary > X.Salary) < 3
```


## CASE 语句
```SQL
(CASE WHEN A.Salary<T.Salary THEN 1 ELSE 0 END) 
```