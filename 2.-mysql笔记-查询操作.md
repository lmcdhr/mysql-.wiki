### 1.排序
* 后接：order by xx asc/desc; (asc升序，为默认，desc降序)
### 2.聚合
* 总数：select count(*) from students;
* 最大值：select max(id) from students;
* 最小值：min();
* 求和：sum();
* 平均值：avg();
### 3.分组 group by
* 一般配合其他函数使用：group_concat(),having,with rollup,其他聚合函数；
* 例子：
  * 显示每种性别的人数：select gender,count(*) from students group by gender;
  * 显示每种性别中每个人的姓名：select gender, group_concat(name) from students group by gender;
  * having：作用=where，但是仅限于group by中使用；
  * with rollup:最后新增一行，记录之前所有记录总和：select gender,count(*) from students group by gender with rollup;最 
     后会有一行显示总人数加和；
### 4.获取部分行
* select * from students where gender=1 limit 0,3;（显示前三行）
### 5.连接查询(左，右，内)
* 一张students表的cls_id项对应classes表的id项；
* select * from students inner join classes on students.cls_id =classes.id;
* 简便写法：select * from students as s left join classes as c on s.cls_id =c.id;
* select s.name as students_name,c.name as classes_name from students as s inner join classes as c on s.cls_id = c.id;
* **ps：如果从两张表获得的项的名字一样，需要取不一样的名字来区别，否则会报错（比如s.name和c.name都叫name，需要分别取别名）** 
### 5.内连接
* 内部id互联：详见网上例子 google:areas.sql;
### 6.子查询
* 条件中项其实是另外一个sql语句形成的表；
* 例子1：查找班级年龄最大，身高最高的学生：select name from classes where (height,age)=(select max(height),max(age) from students;)
* 例子2： 查询班级中学生年龄>平均年龄的学生信息：select * from students where age>(select avg(age) from students);


        