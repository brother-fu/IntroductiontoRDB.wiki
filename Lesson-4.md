## Normalised Design
[Normalisation Bible 数据库设计参考](http://www.bkent.net/Doc/simple5.htm)
  >主要思想是database的分散设计
- Every row has the same number of columns
- There is a unique Key in every row, every other column decribes something about the key.
- non-Key row that does not describe the key should be in different table.
- **Rows shouldn't describe relationship that does not exist.**
  e.g people technology, language应该分属两个不同table, non Key columns应该是有relation关系的
      language 与 people, technology怎么样毫不相干