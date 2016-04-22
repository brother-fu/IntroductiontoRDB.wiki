## SQL injection
- [x] Cause
insert 语句本来应该座位变量插入的，被当成了sql 语句执行
```SQL
'); delete from posts; --
```
- [x] Solution, 千万不要用string replacement, 而是用传入参数 
```python
cur.execute("insert into posts(content) values(%s)", (content,))
```

## Script injection Attack
- [x] Cause
浏览器用自己的方式解释语句
```javascript
<script>
setTimeout(function() {
    var tt = document.getElementById('content');
    tt.value = "<h2 style='color: #FF6699; font-family: Comic Sans MS'>Spam, spam, spam, spam,<br>Wonderful spam, glorious spam!</h2>";
    tt.form.submit();
}, 2500);
</script>
```
- [x] Solution
Python bleach
[bleach doc](http://bleach.readthedocs.org/en/latest/clean.html#stripping-markup)