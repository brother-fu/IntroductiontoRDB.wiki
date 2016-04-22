### SQL injection
insert 语句本来应该座位变量插入的，被当成了sql 语句执行
```SQL
'); delete from posts; --
```