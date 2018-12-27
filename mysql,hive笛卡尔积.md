1.今天读到一句话”所有连接方式都会先生成临时笛卡尔积表",如果是这样岂不是每次查询内存都要撑爆。
先从mysql的sql的执行顺序说起：
（这句话我也读到过,全是人云亦云。生成笛卡尔积没有错，on之后生成的也是笛卡尔积，只不过不是全最的笛卡尔积）
（1）from <left table>
  (2)  <join type> join <right table>
  (3)                    on <join condition>
  (4) where

on在join之前就执行，where是对Join产生每一行进行过滤。
所以无论是join产生的中间临时表还是结果表都不会产生笛卡尔积。

sql的笛卡尔积这样定义：
select a.*,b.*
from a,b

2.hive本身是不支持的笛卡尔积的。如果需要可以这样实现：
select T1.*, T2.* from

(select * from table1) T1

join

(select * from table2) T2

on 1=1;

