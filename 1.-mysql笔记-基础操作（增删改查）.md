## 1. 数据类型，约束
* 常用类型：int,bit,decimal(小数,decimal(5,2),五位数，两位占小数),varchar,char(varchar字符长度可变，char固定长度，长度不够自动补充空格),date,time,datetime,enum(枚举:范围内选择，性别，星期几，etc.),text(>4000字符使用).
* ps:不会存储图片视频，只会有链接。
* link: http://blog.csdn.net/anxpp/article/details/51284106
## 2. 数据库基础操作
* **ps：所有mysql指令后面必须跟分号，可以分行操作（最后跟分号封装）**
### (1)数据库登录退出 
* **数据库登录：mysql -ulmc -pluomucheng** 
* **数据库退出：exit;/quit;/ctrl+d**
### (2)数据库信息查看
* 显示时间，版本：select version();   select now();
* **显示所有数据库： show databases;**
### (3)数据库操作（database）
* **创建数据库: create database xxxx charset=utf8;**(charset为默认，可不写)
* 查看创建的数据库:（可查看外键索引等信息） show create database xxxx;
* 查看当前使用的数据库: select database();
* **使用数据库: use xxxx;**
* 删除数据库：drop database xxxx;
* **操作顺序：新建--->使用数据库**
### (4)数据表操作（table）
* 查看所有数据表：show tables;
* **创建表：create table xxxx (id int primary key not null auto_increment,name varchar(30));**
          （建立了有两个变量id 和name的表格，其中id为主键，不可为空，类型int，自动增长，name为varchar类型）
* **变量定义：auto_increment: 自动增长；not null：不为空；primary key：为主键；default：默认值；decimal（5,2）一共五位，其中小数2 
  位，整数5位；enum("male","female") default"male"：枚举类型，可选为男或女，默认值为男**
### (5)查
* **查看所有：select * from xxxx;**
* 查看表的创建语句：（主要用来查看表的变量定义）show create table xxxx;
* **条件查询：select name from xxxx where id=2(查看表xxxx中id为2的name项)**
* **变量制定别名：select name as "名字",id as "序号" from xxxx where id=2;（显示时的变量名变为名字和序号）**
* **变量的顺序：根据select后的出现顺序来排列**
* 查看表结构：desc xxxx;(查看表中的每个变量定义细节,like if primary? null or not null?) 
### (6)增
* **创建表：详见（4）-创建表**
* **增加变量数据：insert into students values(0,"老王");（向students表中增加新的一行数据，姓名老王，id为0）**
* **增加变量数据时，要根据表的结构增加，不可null的项必须填写否则报错**
* **增加部分变量：insert into students(name) values("小乔");(向students表中添加新的一行，且此行只有name变量赋值为小乔，其他变量按照default来或者为空)**
* **增加多个变量：insert into students(name) values("小乔"),("大乔"),("中乔")；（添加三行）**
### (7)改
* **改表：添加字段：alter table xxxx add xx x类型;**
* **改表：修改字段(改类型不改名字)：alter table xxxx modify xx newx类型;**
* **改表：修改字段（改名字也可改类型): alter table xxxx change xx newxx newx类型;**
* 改表：删除字段：alter table xxxx drop xx；
* **改数据：update xxxx set xx1=y1,xx2=y2 where 条件；**
### (8)删
* 删表：（慎用）drop table xxxx;
* 物理删除：delete from xxxx where 条件;
* **逻辑删除：加一个字段，表示这一项是否被删除，但是该项一直存在于表中**
