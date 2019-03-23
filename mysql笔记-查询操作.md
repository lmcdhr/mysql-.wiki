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
* 例子：* * 显示每种性别的人数：select gender,count(*) from students group by gender;
       * * 显示每种性别中每个人的姓名：select gender, group_concat(name) from students group by gender;
       * * having：作用=where，但是仅限于group by中使用；
       * * with rollup:最后新增一行，记录之前所有记录总和：select gender,count(*) from students group by gender with rollup;最 
           后会有一行显示总人数加和；

        