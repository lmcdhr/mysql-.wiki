## 1. 数据类型，约束
* 常用类型：int,bit,decimal(小数,decimal(5,2),五位数，两位占小数),varchar,char(varchar字符长度可变，char固定长度，长度不够自动补充空格),date,time,datetime,enum(枚举:范围内选择，性别，星期几，etc.),text(>4000字符使用).
* ps:不会存储图片视频，只会有链接。
* link: http://blog.csdn.net/anxpp/article/details/51284106
## 2. 数据库基础操作
* 数据库登录退出
* * **数据库登录：mysql -ulmc -pluomucheng**
* * **数据库退出：exit;/quit;/ctrl+d**
* * 显示时间，版本：select version();   select now();
* * **显示所有数据库： show databases;**