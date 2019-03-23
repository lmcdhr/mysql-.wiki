### review：
* 一些语句：
  * 查询所有价格大于平均价格的商品，并且按价格降序排序:
```MySQL
select id,name,price from goods 
where price > (select round(avg(price),2) as avg_price from goods) 
order by price desc;
```
  * 查询每种类型中最贵的电脑信息：
```MySQL
select * from goods
inner join 
    (
        select
        cate_name, 
        max(price) as max_price, 
        min(price) as min_price, 
        avg(price) as avg_price, 
        count(*) from goods group by cate_name
    ) as goods_new_info 
on goods.cate_name=goods_new_info.cate_name and goods.price=goods_new_info.max_price;
```
### 数据库设计建立：
* **三范式：https://blog.csdn.net/Dream_angel_Z/article/details/45175621 **
* 过程：建立需要的表（主表，附表）---> 同步表数据(将多个主键分散到附表并更新数据)---> 修改表结构（主要是项的名称，设置外键）；
* 设置外键：**尽量少使用外键，会降低运行效率，而且外键中的值必须符合外键的设定范围，否则报错（例如brand_id设置范围不大于10，但是添加了某项的id为12，会报错）；只有innodb引擎支持外键** alter table goods add foreign key (brand_id) references goods_brands(id);
* 取消外键：alter table goods drop foreign key 外键名称;
* 查看外键：show create table goods; 查看期中foreign key的信息

### python交互
* 需要ipyhon3；
* 思路：建立连接conn->获取cursor对象->执行程序或->关闭cursor->关闭服务conn；
* 详见程序：
```python
from pymysql import connect 

class JD(object):
    def __init__(self):
        self.conn=connect(host='localhost',port=3306,user='lmc',password='luomucheng',database='jing_dong',charset='utf8')
        self.cursor=self.conn.cursor()
        
    def __del__(self):
        self.cursor.close()
        self.conn.close()

    def show_all_items(self):
        self.cursor.execute("select * from goods;")
        for temp in self.cursor.fetchall():
            print(temp)

    def show_brands(self):
        self.cursor.execute("select * from goods_brands;")
        for temp in self.cursor.fetchall():
            print(temp)

    def show_cates(self):
        self.cursor.execute("select * from goods_cates;")
        for temp in self.cursor.fetchall():
            print(temp)


    def run(self):
        while True:
            print("-------JD Market-------")
            print("1:all goods")
            print("2:all brands")
            print("3:all cates")
            num=input("please input your op#: ")
            if num=="1":
                self.show_all_items()
            elif num=="2":
                self.show_brands()
            elif num=="3":
                self.show_cates()
            else:
                print("R U SB?")

def main():
    jd=JD()
    jd.run()

if __name__== "__main__":
    main()


```