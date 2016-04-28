## Table 级的各种操作
**Create**
-  先表明变量类型，[default value] 然后直接加Constraint: 
   - 1 **Primary Key**

      > **Primary Key = Not Null + Unique**
   - 2 **Foreign Key**
   - 3 **not null**
   - 4 **unique**
   - 5 **Check**    ensure the value in the column meets certain constrains
```SQL
CREATE TABLE Persons
(
  P_Id int NOT NULL,
  LastName varchar(255) NOT NULL,
  FirstName varchar(255),
  Address varchar(255),
  City varchar(255),
  CHECK (P_Id>0)
)
```
```SQL
CREATE TABLE Orders
(
  O_Id int default 1 NOT NULL,
  OrderNo int NOT NULL,
  P_Id int,
  PRIMARY KEY (O_Id),
  FOREIGN KEY (P_Id) REFERENCES Persons(P_Id)
)
```