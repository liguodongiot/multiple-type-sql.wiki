## String Properties

### 字符串属性
```sql
# 显示系统所有的字符集
SHOW CHARACTER SET;

#mysql默认的字符集是latin1，如果需要将来自多种语言的字符存放到同一个列中，
# 考虑使用Unicode字符集(utf8或ucs2)中的一种。
# Unicode数据用ucs2字符集来保存，所有字符均占两个字节，用utf8字符集存放，每个字符一个或三个字节不等。

LINGTH()和CHAR_LENGTH()判断字符串中是否包含多字节字符。


SET @s = CONVERT('abc' USING ucs2);
SELECT LENGTH(@s), CHAR_LENGTH(@s);  # 6  3

SET @s = CONVERT('abc' USING utf8);
SELECT LENGTH(@s), CHAR_LENGTH(@s);  # 3  3


# 校对规则
show collation;
show collation like 'gbk%';
# 在设置字符集的时候，可以设置当前字符集所采用的校对规则。
# 不过不设置校对规则，那么每一个字符集，都有一个默认的校对规则。

# 每个字符集都提供一个或多个校对规则。
# 通常的命名规则是：字符集_语言名_ci|cs|bin
# 常见的ci不区分大小写。cs区分大小写，bin字节比较。

# 建表时设置字符集
CREATE TABLE t (c CHAR(3) CHARACTER SET latin1);

# 排序时选择不用的校对规则结果不同
SELECT c FROM t ORDER BY c COLLATE latin1_swedish_ci; #大小写不敏感
SELECT c FROM t ORDER BY c COLLATE latin1_general_cs; #大小写敏感
SELECT c FROM t ORDER BY c COLLATE latin1_bin; #字节比较

#如果需要特定语言的排序规则进行比较和排序，则可以选择该语言专有的校对规则。
SELECT c FROM t ORDER BY c COLLATE utf8_general_ci; #默认
SELECT c FROM t ORDER BY c COLLATE utf8_spanish2_ci; #西班牙
```
### 字符串的数据类型
```sql

```
