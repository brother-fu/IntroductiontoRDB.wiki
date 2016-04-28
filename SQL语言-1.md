**Regular Expression & Escape**
- 特殊符号， % , _
```SQL
s like 'x%%%x' escape 'x'
```
- 引号 ‘
```SQL
select title 
from movie
where title like '%''s%'
```

### Intersection, Difference, Union
- [x] 这是[集合]上的概念，所以参加操作的［table］集合元素相同［相同的attribute列数]
- [x] 对应着交集（intersect）,并集（union）,差集（except）
- [x] **table的列数没有增加**  :bowtie:, 与各种`join`最大的区别
```SQL
(select name, address
from MovieStar where gender = 'f') 
Intersect
(select name, address
from MovieStar
where netWorth > 1000)
```



### Insert, Delete, Update
- delete, 可能有同步操作的问题，where处不能含delete from相同的table, [具体解决方案](http://stackoverflow.com/questions/45494/mysql-error-1093-cant-specify-target-table-for-update-in-from-clause)
```SQL
delete from tableName
where cond
```
- insert， 位置要匹配上，value少的话，由default value代替
```SQL
insert into tableName()
values()
```
- update 改变原有的值
```SQL
update Movie
set name = 'pres'||name
where cert# In(select * from..)
```


## Join
**列数 ： 增加 （A + B）, 行数  (A + B) _与select最大的区别在这_**
- 1 Inner Join
- 2 Outer Join
   - Left Outer Join
   - Right Outer Join
   - Full Outer Join
- 3 Natural Join
```SQL
select * from TableA
Full Outer Join TableB
on tableA.name = table2.name
where ..
```

## Select 基本与进阶
- [x] 与`join` 最大区别， 行数 A * B
```SQL
select X
from Movie R1, People R2
where R1.val = R2.val
```
comes down to some basics
- 1. 选择的东西和where条件里面的变量没什么关系
- 2. String的表示由**`''`单引号**括起来

**SubQuery 以及 Correlated Query**
- [x] where后的扩展
- [x] Scoping Rule: 一个**subquery里面的attribute属于自己的from table**里面，如果没有逐层往外扩展！ 见下例
- [x] Correlated:  每次subquery的结果都要根据外部变量evaluate很多次
Correlated Subquery is a sub-query that** uses values from the outer query**. In this case the inner query has to be executed for **every row of outer query.**

```SQL
select title 
from movie as old
where year < ANY 
( select year 
   from movie
  where title = old.title
)
```