                                             # How We Can Obtain Sequence In Mysql?
Ans-
- MySQL does not have a built-in sequence feature but provides an alternative in the form of the AUTO_INCREMENT column, which serves a similar purpose.

- In MySQL, the AUTO_INCREMENT attribute is used to automatically generate unique integer values (sequences) for a column. 

- By default, this sequence begins with an initial value of 1 and increments by 1 for each new row that is added.

Syntax-
CREATE TABLE table_name (
   column1 datatype AUTO_INCREMENT,
   column2 datatype,
   column3 datatype,
   ...
   columnN datatype
);

- The simplest way for creating a sequence in MySQL is by defining the column as AUTO_INCREMENT during table creation, which should be a primary key column. 

- We can create only one AUTO_INCREMENT column in each table, and the data type of this column is an integer.

Steps-
> CREATE SEQUENCE seq_2
> start with 100
>increment by -1
>minvalue 1
>maxvalue 100
>cycle ;
>INSERT into student VALUES (seq_1.nextval);