## 一、初始化操作

```python
# __init__.py 用于标识当前文件夹是一个包。
# 在import某个包时，__init__.py就会自动调用
import module_1, module_2
if __name__ == '__main__':
    print("作为主程序运行")
    module_2.info_two(22)
else:
    print("package 初始化")
```

## 二、输入输出

```python
str1 = input("enter a number:")
print("result + 5=",int(str1)+5)
# print函数语法
user_name = 'Charlie'
user_age = 8
print("读者名:",user_name,"年龄",user_age)

# 让 print() 函数输出到特定文件
f = open("demo.txt","w")
print("aaaa",file=f)
print("bbbb",file=f)
f.close()

#格式化输出
age = 8
print("c语言中文网已经%d岁了"%age)
name = "C语言中文网"

#格式化输出多个变量
age = 8
url = "http://c.biancheng.net/"
print("%s已经%d岁了，它的网址是%s。" %(name,age,url))

name = "Alice"
age = 30.555
print("Name: {}, Age: {:.1f}".format(name, age))

#指定小数点精度
pi = 3.1415926
print("圆周率%.2f" %pi)

#乘方运算
resu = 3**4
print("3的4次方=%d" %resu)
# 注意print函数输出默认换行，若不换行需加上参数end = " "
```

## 三、数据类型

```python
#数据类型
n = "I am a new guy"
print("字符串:",n)

# bytes字节串类型
b1 = bytes()
# 通过b前缀将字符串转换成 bytes
b2 = b'zi jie chuan'
print("b2",b2)
# 通过 encode() 方法将字符串转换成 bytes
b3 = "C语言中文网8岁了".encode('UTF-8')
print("b3",b3)
# 通过 decode() 方法将 bytes 转换成字符串
b4 = b3.decode('UTF-8')
print("b4",b4)
```

## 四、运算符

```python
a = b = 100
c = 50
print("a是否大于等于c",a >= c)
#逻辑运算符
# age = int(input("请输入年龄"))
# height = int(input("请输入身高"))
# female = input("请输入性别m/f")
# if age > 18 and height >180:
#     print("满足资格")
# elif female == 'm' or height == 190:
#     print("可以")

#三目运算符
max = a if a>c else c
print("max=%d" %max)
```

内置数学函数

```python
abs(x) #x的绝对值

pow(x, y) 幂

round(x[, d]) 四舍五入，d是保留的小数位数，默认值为0
round(-10.123, 2)结果为-10.12

max(x1, x2, … , xn)
最大值，返回x1, x2, …, xn中的最大值，n不限

min(x1, x2, … , xn)
最小值，返回x1, x2, …, xn中的最小值，n不限

```



## 五、序列

索引、切片、相加、相乘

```python
# 序列类型包括字符串、列表、元组、集合和字典
# 字符串，索引，切片
str = "c语言中文网"
print(str[0])
# 切片 sname[start : end : step],包括start,不包括end
str="C语言中文网"
# 取索引区间为[0,2]之间（不包括索引2处的字符）的字符串
print(str[:2])
# 隔 1 个字符取一个字符，区间是整个字符串
print(str[::2])
# 序列相加
str2 = "c.biancheng.net"
print("C语言"+"中文网:"+str2)
# 序列相乘,其内容为原来序列被重复 n 次的结果
print(str*3)
# 检查元素是否在in，不在not in序列中
print('c' in str2)
print('c' not in str2)
```

内置函数

```python
# 和序列相关的内置函数
lit1 = [4,13,19,0,12,111]
print(len(lit1))    #长度
print(max(lit1))    #最大值
print(sum(lit1))    #求和
print(sorted(lit1)) #排序
print(str(lit1))    #将序列转化为字符串
```

字符串方法

```python
str.find()
#在字符串中查找子串。如果找到，就返回子串的第一个字符的索引，否则返回-1
a = “hello world!”
a.find(“ll”)	#结果为2

str.join() 
#在字符串除最后一个元素外每个元素后增加一个str
",".join("12345")结果为“1,2,3,4,5”
"".join(['h','e','f'])	#将列表转化成字符串

str.split(sep)
#将序列转换为列表，列表元素按sep划分。
“1,2,3,4,5”.split(“,”)返回为
[“1”，“2”，“3”，“4”，“5”]

str.lower()或者str.upper() 
#全部字符小写或者大写
“AbCdefG”.lower()结果为“abcdefg”

str.replace()
#将指定子串替换为另一个字符串，并返回替换后的结果
“This is a test”.replace(“is”,”eez”)结果为
“Theez eez a test”

# center：通过在两边添加填充字符，让字符串居中
str.center(width, fillchar) (fillchar默认为空格)
```



## 六、列表

| 1    | [cmp(list1, list2)](https://www.runoob.com/python/att-list-cmp.html) 比较两个列表的元素 |
| ---- | ------------------------------------------------------------ |
| 2    | [len(list)](https://www.runoob.com/python/att-list-len.html) 列表元素个数 |
| 3    | [max(list)](https://www.runoob.com/python/att-list-max.html) 返回列表元素最大值 |
| 4    | [min(list)](https://www.runoob.com/python/att-list-min.html) 返回列表元素最小值 |
| 5    | [list(seq)](https://www.runoob.com/python/att-list-list.html) 将元组转换为列表 |

| 1    | [list.append(obj)](https://www.runoob.com/python/att-list-append.html) 在列表末尾添加新的对象 |
| ---- | ------------------------------------------------------------ |
| 2    | [list.count(obj)](https://www.runoob.com/python/att-list-count.html) 统计某个元素在列表中出现的次数 |
| 3    | [list.extend(seq)](https://www.runoob.com/python/att-list-extend.html) 在列表末尾一次性追加另一个序列中的多个值（用新列表扩展原来的列表） |
| 4    | [list.index(obj)](https://www.runoob.com/python/att-list-index.html) 从列表中找出某个值第一个匹配项的索引位置 |
| 5    | [list.insert(index, obj)](https://www.runoob.com/python/att-list-insert.html) 将对象插入列表 |
| 6    | list.pop([index=-1)](https://www.runoob.com/python/att-list-pop.html) 移除列表中的一个元素（默认最后一个元素），并且返回该元素的值 |
| 7    | [list.remove(obj)](https://www.runoob.com/python/att-list-remove.html) 移除列表中某个值的第一个匹配项 |
| 8    | [list.reverse()](https://www.runoob.com/python/att-list-reverse.html) 反向列表中元素 |
| 9    | [list.sort(cmp=None, key=None, reverse=False)](https://www.runoob.com/python/att-list-sort.html) 对原列表进行排序 |

```python
lit1 = [12,"python",3.4,111]
print(lit1[2:4])

# append()方法添加元素
lit1.append('c')

# 在列表中间某个位置插入元素，那么可以使用 insert() 方法
lit1.insert(1,'b')

#删除列表元素
del lit1[0]     #按索引删除
lit1.pop(1)
lit1.remove(3.4)    #按元素的值删除，索引靠前的哪一个

# 修改单个元素
lit1[0] = 13

# 修改一组元素
lit1[1:4] = [0,1,'a']

```

```python
# 查找元素的位置
lit2 = [3,4,12,1,0,111,22,3]
print(lit2.index(4))
print(lit2.count(3))    #统计元素的出现的次数
```

```python
# 创建元素个数为5的空列表
empty_list = [None] * 5
print(empty_list)
```

```python
# 将一个列表的数据复制到另一个列表中。
a = [1,2,3]
b = a[:]
print(b)
```



## 七、字典

#### 1、创建

```python
# python创建字典，通过键值访问元素
# dictname = {'key':'value1', 'key2':'value2', ..., 'keyn':valuen}
dictname1 = {'one':"math",'two':"chinese",'three':'English'}
# 访问字典元素
print(dictname1['one'])
# 添加新的键值对
dictname1['fourth'] = 'physis'
# 修改键值对
dictname1['fourth'] = 'techology'
```

#### 2、删除

```python
# 删除键值对
del dictname1['two']
# 判断字典中是否存在指定键值对
print('three' in dictname1)

# 删除字典内所有元素
dictname1.clear()

# 删除字典给定键 key 所对应的值，返回值为被删除的值。
pop_value = dic1.pop('name')
```

#### 3、访问

```python
# 返回字典所有的键
dictname1.keys()
# 返回字典所有的值
dictname1.values()
#使用get访问不存在的键时，返回None
dictname1.get("c", default=None)
```

```python
# 以列表返回可遍历的(键, 值) 元组数组
print(dic1.items())
# 遍历字典
for key, value in dic1.items():
    print(key, value)
```

#### 4、更新

dit.update()方法

如果键已存在，则更新其值；如果键不存在，则添加新的键值对。

```python
# 用另一个字典更新
dict1 = {"a": 1, "b": 2}
dict2 = {"b": 3, "c": 4}

dict1.update(dict2)
print(dict1)  # 输出: {'a': 1, 'b': 3, 'c': 4}
```

```python
# 用键值对的可迭代对象更新
my_dict = {"name": "Alice"}
my_dict.update([("age", 25), ("city", "New York")])
print(my_dict)  # 输出: {'name': 'Alice', 'age': 25, 'city': 'New York'}
```

```python
# 直接传入关键字参数
my_dict = {"x": 1}
my_dict.update(y=2, z=3)  # 关键字参数形式
print(my_dict)  # 输出: {'x': 1, 'y': 2, 'z': 3}
```



| 操作         | 浅复制（Shallow Copy）                      | 深复制（Deep Copy） |
| :----------- | :------------------------------------------ | :------------------ |
| **实现方式** | `list.copy()`、`dict.copy()`、`copy.copy()` | `copy.deepcopy()`   |

```python
import copy

# 元组的浅复制
tuple1 = (1, 2, [3, 4])
tuple2 = copy.copy(tuple1)  # 浅复制
tuple3 = copy.deepcopy(tuple1)  # 深复制
# 修改嵌套对象
tuple2[2][0] = 99  # 浅复制后修改嵌套对象
tuple3[2][0] = 100  # 深复制后修改嵌套对象

print(tuple1)  # 输出: (1, 2, [99, 4])，浅复制后嵌套对象被修改
print(tuple3)  # 输出: (1, 2, [100, 4])，深复制后嵌套对象独立
```



## 八、流程控制

#### 1、条件if

**Python中False、None、0、“”、（）、[]、{}作为if的条件表达式**

**时为假（False），其他值都为真（True）**

| x==y       | x等于y             |
| ---------- | ------------------ |
| x!=y       | x不等于y           |
| x>y        | x大于y             |
| x<y        | x小于y             |
| x>=y       | x大于等于y         |
| x<=y       | x小于等于y         |
| x is y     | x和y是同一个对象   |
| x is not y | x和y不是同一个对象 |
| x in y     | x是容器y的成员     |
| x not in y | x不是容器y的成员   |

![image-20241005170810916](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241005170810916.png)

三目运算符

**exp1** **if** **condition** **else** **exp2**

```
a = 3 if 3<2 else 3
print(a)
```

断言语句assert

**断言可以在条件不满足程序运行的情况下直接返回错误，而不必等待程序运行后出现崩溃的情况**

**条件为false时触发异常**

```
import sys
assert ('linux' in sys.platform), "该代码只能在linux下执行"

#返回
AssertionError: 该代码只能在linux下执行
```

#### 2、循环

```python
add = "http://c.biancheng.net/python/"
# 遍历字符串，列表，元组，字典
for item in add:
    print(item,end="")
    
# 数值循环
print("计算 1+2+...+100 的结果为：")
result = 0
# range(start, stop[, step])
for i in range(101):
    result += i
print(result)
```

```python
#迭代字典
#默认是遍历字典的键，但不确定顺序
dt = {"a":1, "c":3, "b":2}
for key in dt:
    print(key, "refer to", dt[key])
for key in dt.keys():
    print(key, "refer to", dt[key])
```



```python
# break函数与else语句块
add = "http://c.biancheng.net/python/,http://c.biancheng.net/shell/"
for i in add:
    if i == ',' :
        # 终止循环
        break
    print(i,end="")
else:
    print("执行 else 语句中的代码")
print("\n执行循环体外的代码")
```

使用**zip(  )** 函数循环多个变量

```python
# 使用zip函数循环多个变量
a = [1, 2, 3]
b = [4, 5, 6]

for i,j in zip(a, b):
    print("x=",i,"y=",j)
#当长度不同时，zip在最短的序列用完后停止
```

**enumerate()** 函数用于将一个可遍历的数据对象(如列表、元组或字符串)组合为一个索引序列，同时列出数据和数据下标

```python

seq = ['one', 'two', 'three']
for i, element in enumerate(seq):
...     print i, element
... 
0 one
1 two
2 three
```

#### 3、列表推导、字典推导

（1）列表推导

```python
list1 = [i for i in range(10)]
list2 = [i**2 for i in range(10)]
list3 = [i**2 for i in range(10) if i%3==0]
```

（2）字典推导

```python
import random
rdit = {i:random.randint(10,100) for i in range(5)}
print(rdit)
#输出
{0: 21, 1: 65, 2: 59, 3: 66, 4: 95}
```



## 九、函数

#### 1、函数定义

```python
def changeint (lit):
    lit.append(33)
    return
# mylit = [1,2,3]
# changeint(mylit)
# print(mylit)
# 关键字参数
def printinfo (name,age):
    print("name=",name,",age=",age)
    return
# printinfo(name="ljm",age=21)

# 不定长参数，加了星号（*）的变量名会存放所有未命名的变量参数
def moreargu (arg, *var):
    print("arg1=",arg)
    for i in var:
        print(i,end=",")
    return
# moreargu(10,11,12,100,0)
```

**关键字参数顺序可以打乱**，**位置参数必须放在关键字参数前面**，**缺省值必须放在位置参数后面**

```python
# 利用none来判断，是否有通过外部参数赋值，如果是none说明需要使用默认参数值30
def r(x, y=None):
    if y is None:
        y = 30
    return x+y
z=r(10,10)
print(z)#20
```

#### 2、python中的4层命名空间

![image-20241005153847646](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241005153847646.png)

**Builtin命名空间**

**内建命名空间在python解释器启动时创建，直到解释器退出时消失**

![image-20241005154215232](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241005154215232.png)

#### 3、赋值规则

**传不可变对象**

**不可变对象（数字、字符串、元组）不能直接改变对象里面的**

**内容，只能重新赋值，而且是在新的内存中创建新的对象后重**

**新赋值**

**传可变对象**

**可变对象（列表和字典）可以直接改变对象里面的内容**

#### 4、可变参数

（1）元组可变参数

**定义函数时在形参前面加\*，表示元组可变参数，以元组的形式打包收集多余的位置参数**

```python
def func(a,b,*c):
	print(a,b,c)
func(1,2,3)
func(1,2,3,4,5,6)
# 输出
1 2 (3,)
1 2 (3,4,5,6)
#调用有元组可变参数的函数时，在元组实参前加星号，可以解包参数
func(1,2,*tuple(range(5)))
#输出
1 2 (0,1,2,3,4)
```

(2)字典可变参数

**定义函数时在形参前面加\**，表示字典可变参数，以字典的形式打包收集多余的关键字参数**

```python
def func(a,b,**c):
	print(a,b,c)
func(1,2,x=3)
func(1,2,x=3,y=4,z=5)
#输出
1 2 {'x': 3}
1 2 {'x': 3, 'y': 4, 'z': 5}
#调用有字典可变参数的函数时，在字典实参前加星号，可以解包参数
func(1,2,**{"x":3, "y":4})
```

**接收可变的关键字参数，并根据关键字进行处理**。

```
def func(**kwargs):
    body = {}
    for key, value in kwargs.items():
        # 检查参数名是否是允许的，并且值是3元素的元组（可选）
        if key in {'pos', 'ori', 'vel'} and len(value) == 3:
            body[key] = value
        # 如果需要严格检查value的类型，可以添加 isinstance(value, tuple) 等条件
    return body  # 返回body，或者根据需求处理body
```

形参定义顺序：**位置参数->缺省参数->可变参数**

#### 5、匿名函数

函数名=**lambda** **参数1, 参数2, …** **:** **表达式**

```python
# 匿名函数
add = lambda arg1,arg2:arg1 + arg2
# print(add(10,20))
```

#### 6、内置高阶函数：map、filter、reduce

(1)**map: 根据提供的函数对指定的序列（字符串、列表、元组等）做映射**

**map(function, 序列1, …)** 

```python
def power2(x):
    return x**2
print(list(map(power2,range(10))))  # 半函数编程
print(list(map(lambda x: x**2, range(10))))   # 全函数编程
#输出
[0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
[0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
```

```python
#序列类型转换
#字符串转换为列表
print(list("123456"))
print(list(map(int, "123456")))
#输出
['1', '2', '3', '4', '5', '6']
[1, 2, 3, 4, 5, 6]

#元组转换成列表
print(list((1,2,3,4,5,6)))
print(list(map(float, (1,2,3,4,5,6))))
#输出
[1, 2, 3, 4, 5, 6]
[1.0, 2.0, 3.0, 4.0, 5.0, 6.0]

#提取字典的键
print(list(map(float,{"1":1,"2":2,"3":3})))
#输出
[1.0, 2.0, 3.0]
```

```python
#多个序列的映射
print(list(map(lambda x,y: x*y, [1,2,3,4],(5,6,7,8))))
#输出
[5, 12, 21, 32]
```

(2)**filter**

**filter用于过滤一个序列，序列的每个元素作为参数传递给函数进行判断，过滤掉不符合条件的元素**

**filter(function, 序列)**

**function返回Ture或False，返回False的结果被过滤**

**filter返回值为新的序列**

```python
# 过滤序列中的奇数
def is_even(x):
    return x%2==0
print(list(filter(is_even,range(10))))
print(list(filter(lambda x: x%2==0,range(10))))
```

#### 7、zip函数

**配对成元组**

```python
>>> a = [1,2,3]
>>> b = [4,5,6]
>>> c = [4,5,6,7,8]
>>> zipped = zip(a,b)     # 返回一个对象
>>> zipped
<zip object at 0x103abc288>
>>> list(zipped)  # list() 转换为列表
[(1, 4), (2, 5), (3, 6)]
>>> list(zip(a,c))              # 元素个数与最短的列表一致
[(1, 4), (2, 5), (3, 6)]
```

**解配对**

```python
>>> a1, a2 = zip(*list(zipped))          # 与 zip 相反，zip(*) 可理解为解压，返回二维矩阵式
>>> list(a1)
[1, 2, 3]
>>> list(a2)
[4, 5, 6]
```

**并行遍历**

```python
names = ["Alice", "Bob", "Charlie"]
ages = [25, 30, 35]

for name, age in zip(names, ages):
    print(f"{name} is {age} years old.")
```

#### 8、any()函数和all()函数

**`.any()` 方法**

**作用**：判断数组中是否**至少有一个**元素为 `True`（或非零、非空、非假值）。

```python
# NumPy 数组
arr = np.array([False, True, False])
print(arr.any())  # 输出：True（至少有一个 True）

# 列表（Python 内置）
lst = [0, 1, 0]
print(any(lst))   # 输出：True（1 为真）
```

```python
# 检查数组中是否有正数：
arr = np.array([-1, 0, 2])
print((arr > 0).any())  # 输出：True（2 > 0）
```

**.all() 方法**

**作用**：判断数组中是否**所有**元素均为 `True`（或非零、非空、非假值）

```python
# NumPy 数组
arr = np.array([True, True, False])
print(arr.all())  # 输出：False（不是所有元素为 True）

# 列表（Python 内置）
lst = [1, 2, 0]
print(all(lst))   # 输出：False（0 为假）
```

```python
检查数组是否全为正数：
arr = np.array([1, 2, 3])
print((arr > 0).all())  # 输出：True
```



## 十、模块调用

```python
# 1、模块的用法
# import function
import math
from function import printinfo
printinfo("lk",20)

# dir函数，返回一个模块定义的所有变量和函数
print(dir(math))

# 2、引用别的包的文件(lib包)
from lib.CBBA import CBBA
# 或者
from lib import HelperLibrary
# 或者导入全部
from lib.Task import *
```

**lib/site-packages目录存放了用户安装的第三方模块（库）**



## 十一、类

#### 1、类定义

```python
# 类的使用
class Employee:
    empcount = 0    # 公有变量
    __empsalry = 0  # 私有变量
    
    def __init__(self, name, salary):
        "构造函数"
        self.name = name
        self.salary = salary
        Employee.empcount +=1

    def displayCount(self):		#类函数
        print("Total Employee %d" % Employee.empcount)

    def displayEmployee(self):
        print("Name : ", self.name, ", Salary: ", self.salary)
    def __foo(self):          # 私有方法
        print('这是私有方法')
    def get_private(self):		# 访问私有变量
        return self.__empsalry	
        
    def __del__(self):
        "析构函数"
        print("销毁")


# 创建 Employee 类的第一个对象
emp1 = Employee("Zara", 2000)
emp1.displayEmployee()
emp2 = Employee("kk",1000)
del emp2
```

注意，私有变量和私有方法不能通过“对象名. ”的方式调用。

**私有变量**

**__privateVar**：两个下划线开头，声明该属性为私有，不能在类的外部被使用或直接访问。在类内部的方法中使用时 **self.__privateVar**。

**私有方法**

**__private_method**：两个下划线开头，声明该方法为私有方法，不能在类的外部调用。在类的内部调用 **self.__private_methods**

例如：

```python
class Employee:
    empcount = 0    # 公有变量
    __empsalry = 0  # 私有变量
    
    def __init__(self, name, salary):
        "构造函数"
        self.name = name
        self.salary = salary
        Employee.empcount +=1
    def __foo(self):          # 私有方法
        print('这是私有方法')
    def get_private(self):		# 访问私有变量
        return self.__empsalry	
```



#### 2、类方法

用@classmethod修饰，第一个参数为cls。调用方式为：

**类名.类方法名()**

**对象名.类方法名()**

类方法中不支持调用对象属性和方法

```python
class NewClass:
    Clsvar = 1
    @classmethod
    def clsmethod(cls):		#类方法
        print(cls.Clsvar)

a = NewClass()
a.clsmethod()
NewClass.clsmethod()
```

#### 3、内置方法

```python
__getattr__(self, name:str)  获取属性的值

__setattr__(self, name:str, val) 设置属性的值(val)

__delattr__(self, name) 删除name属性

__hasattr__(obj,name) : 检查是否存在一个属性

hasattr(emp1, 'age')    # 如果存在 'age' 属性返回 True。
getattr(emp1, 'age')    # 返回 'age' 属性的值
setattr(emp1, 'age', 8) # 添加属性 'age' 值为 8
delattr(emp1, 'age')    # 删除属性 'age'
```

```python
__str__
用途：定义对象的字符串表示形式，通常用于 print() 和 str()。

class MyClass:
    def __str__(self):
        return "MyClass 对象"

obj = MyClass()
print(obj)  # 输出: MyClass 对象
```



#### 4、特殊类属性

```
特殊类属性 描述
__name__ 类的名字（字符串）
__doc__ 类的文档字符串，即注释
__bases__ 类的所有父类构成的元组
__module__ 类定义所在的模块
__dict__ 属性构成的字典
__class__ 实例对应的类
```

```python
a = NewClass("zhang3")
print(NewClass.__name__)
print(NewClass.__doc__)
print(NewClass.__bases__)
print(NewClass.__module__)
print(a.__dict__)
print(a.__class__)

#输出
NewClass
人员信息
(<class 'object'>,)
__main__
{'name': 'zhang3'}
<class '__main__.NewClass'>
```

```python
obj = NewClass("zhang3")
# 类属性
NewClass.__dict__
# 实例属性
obj.__dict__

# 遍历类属性
for attr, value in NewClass.__dict__.items():
    if not attr.startswith("__"):
        print(attr, value)
```



#### 5、继承

通过继承创建新类，称为子类（派生类），原始的类称为父类（超类）。在子类中添加或修改变量和方法，实现代码重用。

```python
class people:
    def __init__(self,n,a):
        self.name = n
        self.age = a
    def speak(self):
        print("{}说: 我{}岁。".format(self.name,self.age))


class student(people): # student为子类，people为父类
    grade = ''
    def __init__(self,n,a,g):
        people.__init__(self,n,a)       # 调用父类的构函,添加新的属性g
        # 或者使用
        # super().__init__(n,a)
        self.grade = g
    # 覆写父类的方法
    def speak(self):
        print("{}说: 我{}岁了，我在读{}年级".format(self.name,self.age,self.grade))
    
    def func(self):
        # 调用弗雷
        super().func()

s = student('ken',10,3)
s.speak()
```

#### 6、多态

**相同的类成员在不同子类有不同的重载**

```python
class Animal:
    def talk(self):
        print("Animal is talking")
class People(Animal):
    def talk(self):
        print("say Hello")
class Pig(Animal):
    def talk(self):
        print("say hengheng")
def Func(obj):
    obj.talk()
    
'''3个类都有一个talk()方法
Func()函数为同一个操作，但调
用了不同的实例作为参数'''
people = People()
pig = Pig()
Func(people)
Func(pig)
'''输出
say Hello
say hengheng
'''
```



## 十二、随机数

#### 1. 使用 random 包生成随机数

```python
import random
# 生成 [1, 10] 内的均匀分布随机数
random.uniform(1, 10)

# 生成 [1, 10] 内的随机整数
random.randint(1, 10)

# 生成一个正态分布的随机数，均值为 5， 标准差为 1
random.gauss(5, 1)

# 生成一个指数分布的随机数，均值为 5
 random.expovariate(0.2)
Out[37]: 4.670169382329602
```



#### 2、使用 numpy 包生成随机数

```python
#numpy 包的 random 方法基本支持所有分布，并且能够一次生成多行多列的随机数.
#生成 [1, 10) 内的均匀分布随机数， 2 行 2 列
import numpy as np
np.random.uniform(1, 10, [2,2])

#生成 [1, 10) 内的随机整数， 2 行 2 列
np.random.randint(1, 10, [2,2])

#生成一个正态分布的随机数，均值为 5， 标准差为 1， 2 行 2 列
np.random.normal(5, 1, [2,2])

#生成一个泊松分布的随机数，均值为 5， 2 行 2 列
np.random.poisson(5, [2,2])

#生成一个指数分布的随机数，均值为 5， 2 行 2 列
np.random.exponential(5, [2,2])

# 从序列seq随机抽取k个元素
random.choices(seq,weights=None,k=1)函数
seq：集群。
weights：相对权重。
k：选取次数。
例子
#重复6次从列表a中提取3，最终得到[3, 3, 3, 3, 3, 3]
print(random.choices(a,weights=[0,0,1,0,0],k=6))
```

## 十三、Python技巧

### 1、将整数转为二进制

1、采用 python 自带了方法 bin 函数，比如 bin(12345) 回返回字符串 ‘0b11000000111001’, 这个时候在把0b去掉即可:

bin(12345).replace(‘0b’,’ ’)
‘11000000111001’

```
bin(p[i])[2:].rjust(6,'0')) # 将p[i]的每个元素转化成6位二进制，去掉0b
```

2、也可以采用字符串的 format 方法来获取二进制：

“{0:b}”.format(12345)
‘11000000111001’

### 2、记录运行时间

```python
t_start = time.time()
# 要记录时间的代码
t_end = time.time()
t_used = t_end - t_start
```

#### 获取当前日期和时间

```python
from datetime import datetime

now = datetime.now()

# 获取当前日期（年-月-日）
current_date = now.date()
print("当前日期:", current_date)  # 输出示例：2025-07-12

# 获取当前时间（时:分:秒.微秒）
current_time = now.time()
print("当前时间:", current_time)  # 输出示例：14:30:45.123456
```

**格式化获取当前日期和时间**

```python
now = datetime.now()

# 格式化为 "YYYY-MM-DD HH:MM:SS"
formatted_time = now.strftime("%Y-%m-%d %H:%M:%S")
print("格式化时间:", formatted_time)  # 输出示例：2025-07-12 14:30:45

# 格式化为 "12小时制 + AM/PM"
formatted_time_12hr = now.strftime("%Y-%m-%d %I:%M:%S %p")
print("12小时制时间:", formatted_time_12hr)  # 输出示例：2025-07-12 02:30:45 PM
```



### 3、帮助函数

```python
# 在python console中
dir(module)		# 查看模块中所有函数
help(function)	# 查看函数用法
```

### 4、跨py文件的全局变量

```python
# glo.py
# 定义全局变量
var1 = 0
```

```python
import glo
# 调用全局变量
glo.var1 = 10
```

### 5、logging模块

##### **基本配置**

```python
import logging

# 配置日志
logging.basicConfig(
    level=logging.INFO,  # 设置日志级别，表示只记录 INFO 级别及以上的日志。
    format="%(asctime)s - %(levelname)s - %(message)s"  # 设置日志格式
)

# 记录日志
logging.debug("This is a debug message")  # 不会输出，因为日志级别是 INFO
logging.info("This is an info message")
logging.warning("This is a warning message")
logging.error("This is an error message")
logging.critical("This is a critical message")
```

##### **将日志输出到文件**

可以将日志记录到文件中，而不是输出到控制台。

```python
import logging

# 配置日志
logging.basicConfig(
    filename="erro.log",  # 日志文件名
    level=logging.INFO,  # 日志级别
    format="%(asctime)s - %(levelname)s - %(message)s"  # 日志格式
)

# 记录日志
logging.info("This is an info message")
logging.warning("This is a warning message")
```

##### **使用多个日志记录器**

```python
import logging

# 创建日志记录器
logger1 = logging.getLogger("module1")
logger2 = logging.getLogger("module2")

# 配置日志记录器
logger1.setLevel(logging.INFO)
logger2.setLevel(logging.DEBUG)

```

```python
# 创建控制台处理器
handler = logging.StreamHandler()
handler.setFormatter(logging.Formatter("%(name)s - %(levelname)s - %(message)s"))

# 将处理器添加到日志记录器
logger1.addHandler(handler)
logger2.addHandler(handler)
```

```python
# 记录日志
logger1.info("This is an info message from module1")
logger2.debug("This is a debug message from module2")
```

#### loguru模块

- 比logging模块更加简洁

安装

```
pip install loguru
```



```python
from loguru import logger
import sys
logger.remove()  # 移除所有现有输出
logger.add(sink=sys.stderr, level="INFO")  # 重新添加，仅显示 INFO+
logger.debug("这是调试信息")
logger.info("这是日志信息")
logger.warning("这是警告信息")
logger.error("这是报错信息")
```

![image-20250715214157450](./python.assets/image-20250715214157450.png)

**写入日志到文件中**

```python
# 写入日志到文件中
logger.add(sink="logs/error.log", level="INFO")
logger.info("test1")
```

```
# logs/error.log
2025-07-16 22:05:59.050 | INFO     | __main__:<module>:7 - test1
```



### 6、异常处理

#### 抛出异常

**常见内置异常：**

- **`Exception`**（所有内置异常的基类，除系统退出相关）
  - `ValueError`：值无效（如 `int("abc")`）
  - `TypeError`：类型错误（如 `"a" + 1`）
  - `IndexError`：索引越界（如 `[1, 2][3]`）
  - `KeyError`：字典键不存在（如 `{}["missing"]`）
  - `AttributeError`：属性不存在（如 `"".nonexistent_method()`）
  - `FileNotFoundError`：文件未找到（如 `open("nonexistent.txt")`）
  - `ZeroDivisionError`：除数为零（如 `1 / 0`）
  - `RuntimeError`：一般运行时错误
  - `NotImplementedError`：未实现的方法
  - `AssertionError`：`assert` 语句失败
  - `ImportError`：导入模块失败
  - `OSError`：操作系统相关错误（如文件操作）

**系统级异常（通常不主动抛出）**：

- `SystemExit`：由 `sys.exit()` 引发
- `KeyboardInterrupt`：用户中断（Ctrl+C）
- `MemoryError`：内存不足

```python
a = -1
if a == -1:
    # raise ValueError("值无效")
    # raise TypeError("类型错误")
    # raise IndexError("索引越界")
    # raise KeyError("字典键不存在")
    # raise AttributeError("属性不存在")
    # raise FileNotFoundError("文件未找到")
    # raise ZeroDivisionError("除数为0")
    # raise RuntimeError("一般运行时错误")
    # raise NotImplementedError("未实现的方法")
    # raise AssertionError("assert 语句失败")
    # raise ImportError("导入模块失败")
    raise OSError("操作系统操作错误")

```



### 7、collections库

#### Counter:

- 计数器，统计可迭代对象中元素的出现次数。

```python
from collections import Counter

words = ["apple", "banana", "apple", "orange", "banana", "apple"]
word_counts = Counter(words)
print(word_counts)  # 输出：Counter({'apple': 3, 'banana': 2, 'orange': 1})
print(word_counts["apple"])	# 输出 3

# 常见操作
print(word_counts.most_common(2))  # 出现次数最多的2个元素：[('apple', 3), ('banana', 2)]
```

#### deque

- 双端队列，高效的头尾插入和删除（比 `list` 更快）。

```python
from collections import deque

d = deque([1,2,3])
d.appendleft(0)     # 左侧插入：deque([0, 1, 2, 3])
d.append(4)         # 右侧插入：deque([0, 1, 2, 3, 4])
d.pop()          # 右侧删除：返回3
d.rotate(1)      # 向右循环移动：deque([3, 0, 1, 2])
```

#### nametuple

- 命名元组，创建具有字段名的元组，增强可读性。

```python
from collections import namedtuple

# 定义一个名为Point的元组，字段为x和y
Point = namedtuple('Point', ['x', 'y'])
p = Point(x=10, y=20)
print(p.x, p.y)  # 输出：10 20
print(p[0])      # 仍支持索引访问：10
```

#### OderedDict

- 有序字典，保留键的插入顺序

```python
from collections import OrderedDict

od = OrderedDict()
od['a'] = 1
od['b'] = 2
print(list(od.keys()))  # 输出：['a', 'b']（保证顺序）
```



## 十五、文件操作

#### 1、os.path()

**返回文件和路径属性**

```py
#路径拼接
import os

path1 = "/path/to"
path2 = "file.txt"

full_path = os.path.join(path1, path2)
print(full_path)

```

```python
os.makedirs(r"test\01")
os.listdir(img_dir)			# 将文件夹下的所有文件名称列成一个列表

print(os.path.exists(r"test\01")) #判断文件或者目录是否存在
print(os.path.isfile(r"test\01")) #判断是否为文件
print(os.path.isdir(r"test\01")) 	#判断是否为目录
print(os.path.abspath(r"test\01")) 	#返回绝对路径
print(os.path.basename(r"test\01")) 	#返回文件或目录名
print(os.path.dirname(r"test\01")) 		#返回文件或目录所在的目录路径
print(os.path.split(r"test\01")) 		#拆分为dirname和basename
print(os.path.join("test", "01")) 		#将dirname和basename合成为路径

```

**添加新的模块的搜索路径**

```python
import sys
print(sys.path)

sys.path.append('/path/to/module')
# 添加多个搜索路径
sys.path.extend(['/path/to/module1', '/path/to/module2'])
print(sys.path)
```

**工作路径**

```python
import sys
import os
# 输出程序运行的工作目录
print(f"path: {os.getcwd()}")
# 将工作目录添加到module的搜索路径
sys.path.append(os.getcwd())

# 输出py文件的绝对路径
print(f"path: {__file__}")
# 输出py文件所在文件夹的路径
print(f"pwd: {os.path.dirname(__file__)}")
```



#### 2、Path库使用

```python
from pathlib import Path

# 创建 Path 对象
home_dir = Path.home()                     # 用户主目录
print(home_dir)

# 路径拼接（推荐使用 / 操作符）
path = Path('/home/user')		# path是一个Posixpath类型的对象
file_path = path / 'documents' / 'file.txt'
print(file_path)  # /home/user/documents/file.txt

# 获取路径各部分
path = Path('/home/user/documents/file.txt')
print(path.parent)  # /home/user/documents
print(path.name)    # file.txt
print(path.stem)    # file (不含后缀)
print(path.suffix)  # .txt
```



#### 2、创建和删除文件

**利用open()函数创建或打开文件**

**file = open(“文件名”，“参数”)**

**file为文件引用变量**

**"r"** - 读取 - 默认值。打开文件进行读取，如果文件不存在则报错

**"a"** - 追加 - 打开供追加的文件，如果不存在则创建该文件

**"w"** - 写入 - 打开文件进行写入，如果文件不存在则创建该文件

**"x"** - 创建 - 创建指定的文件，如果文件存在则返回错误

**"t"** - 文本 - 默认值。文本模式

**"b"** - 二进制 - 二进制模式（例如图像）

```python
# os.mknod("test.txt") # linux环境可用
file = open("test.txt", "w")
file.close() #关闭文件
os.remove("test.txt") #删除文件
```

#### 3、文件修改

**file.close()：关闭文件；**

**file.readline()：读一行；**

**file.write(“文本”)：将文本写入文件，默认不换行**

```python
# 创建文件a.txt
file_a = open("a.txt", "w")
# 在文件a.txt中写入文本
file_a.write("1 2 3")
file_a.write("\n")
file_a.write("0 10 0")
file_a.write("\n")
# 在文件a.txt中写入文本
print("0 0 10", file = file_a)	
print("坐标为：", file = file_a)
print("0 0 0", file = file_a)
print("0.5 0.5 0.5", file = file_a)
# 以上两种方式作用一致
# 关闭文件a.txt
file_a.close()
```

```python
# 写入数据的另一种方式
with open(keypoints_output_path, 'w') as kp_file:
	for kp in keypoints_data:
		kp_file.write(f"{kp[0]} {kp[1]} {kp[2]} {kp[3]} {kp[4]} {kp[5]} {kp[6]}\n")
```

**文件读取**

```python
# 读取整个文件，返回一个字符串
with open('example.txt', 'r') as f:
    content = f.read()
    print(content)

```

```python
# 读取指定的字节数
with open('example.txt', 'r') as f:
    content = f.read(10)  # 读取前10个字节
    print(content)

```

```python
# 读取一行
with open('example.txt', 'r') as f:
    line = f.readline()
    print(line)
```

```python
# 读取文件的所有行，并将每一行作为一个字符串存储在一个列表中返回
with open('example.txt', 'r') as f:
    lines = f.readlines()
    for line in lines:
        print(line.strip())  # 使用 strip() 去除行末的换行符
```

```python
with open('example.txt', 'r') as f:
    for line in f:
        print(line.strip())

```

#### 4、 numpy读写文本文件

(1) **保存数组到文本文件**

使用 `np.savetxt()` 将数组保存为文本文件。

```python
# 创建一个数组
data = np.array([[1, 2, 3], [4, 5, 6]])
# 保存到文本文件
np.savetxt('data.txt', data, fmt='%d', delimiter=',')
```

- **`fmt`**：指定数据格式（如 `%d` 表示整数，`%f` 表示浮点数）。
- **`delimiter`**：指定分隔符（如 `,` 表示 CSV 格式）。

```python
# 打开文件以追加模式 ('a')
with open('output.txt', 'a') as f:
    # 将数组写入文件
    np.savetxt(f, array1, fmt='%d')  # fmt='%d' 表示以整数格式写入
    np.savetxt(f, array2, fmt='%d')  # 追加第二个数组
```

(2) **加载文本文件**

使用 `np.loadtxt()` 加载文本文件。

```python
# 加载文本文件
loaded_data = np.loadtxt('data.txt', delimiter=',')
print(loaded_data)
# 输出:
# [[1. 2. 3.]
#  [4. 5. 6.]]
```





#### 5、目录操作

```python
import os
CurrentDir = os.getcwd() #获取当前工作目录
print(CurrentDir)

#目录操作
print(os.listdir(os.getcwd())) #返回指定目录下的所有文件和目录名
os.mkdir("test") #创建一个目录(指定目录名字符串)
os.rmdir("test") #删除一个空目录(指定目录名字符串)
os.makedirs(r"test\01") #创建一个多层递归目录(指定目录绝对或相对路径)
 
os.chdir(r"test") #改变当前工作目录到指定目录中
print(os.getcwd()) 
os.rename("01", "02") #重命名目录名或者文件名
os.chdir(CurrentDir)
list(os.walk(CurrentDir)) #遍历指定目录下的所有文件夹和文件
os.removedirs(r"test\02") #删除一个多层递归的空目录(指定目录绝对或相对路径)
```



## 十六、串口通讯

### 1、窗口面板

```python
# 加载wx模块
import wx

# 创建一个应用程序对象
app1 = wx.App(False)

# 创建一个顶层窗口对象
frame1 = wx.Frame(None, wx.ID_ANY, "Hello, World!")

# 显示窗口
frame1.Show(True)

# 运行程序
app1.MainLoop()
```

自定义窗口类

```python
# 加载wx模块
import wx

# 创建自定义窗口类
class myframe(wx.Frame):
    def __init__(self):
        wx.Frame.__init__(self, None, wx.ID_ANY, "Hello, World!")
        # 添加控件
        self.text1 = wx.StaticText(self, -1, "温度", size=(40, 20), pos=(20, 10)) # 静态文本框
        self.text2 = wx.TextCtrl(self, -1, "25", size=(60, 20), pos=(60, 10)) # 单行动态文本框
        self.button1 = wx.Button(self, -1, "确定", size=(100, 30), pos=(20, 40)) # 按钮
        # 添加事件
        self.Bind(wx.EVT_BUTTON, self.On_click, self.button1) #按钮控件关联函数
        
    def On_click(self, event):
        self.text2.SetValue(str(random.randint(25,100)))

        
# 创建一个应用程序对象
app2 = wx.App(False)

# 创建一个顶层窗口对象
frame2 = myframe()

# 显示窗口
frame2.Show(True)

# 运行程序
app2.MainLoop()
```



### 2、pySerial基本运用

```python
# 导入pyserial模块
import serial

# 创建serial对象
ser = serial.Serial("COM10", 115200)
```

```python
# 发送数据
ser.write(b"Hello world")	#以二进制形式发送

com_tx = 'a'
ser.write(com_tx.encode())  # 编码后发送
```

```python
# 接收数据
data = ser.read(5)	#读5个字节
data = ser.readline() #读一行数据，以/n结束，要是没有/n就一直读，阻塞。
print(data)
```

```python
#判断当前接收的数据
ser.inWaiting() 	
while True:
    count = ser.inWaiting()
    if count > 0:
   		data = serial.read(count)
```



```python
print ser 		#可查看当前串口的状态信息
ser.isOpen() 	#当前串口是否已经打开
```

```python
ser.flushInput() 	#清除输入缓冲区数据
ser.flushOutput() 	#中止当前输出并清除输出缓冲区数据
```

```python
#关闭串口连接
ser.close()
```

## 十七、多线程

### 1、创建线程

```python
def job1(num):
    while True:
		pass

new_job = threading.Thread(target=job1)		#创建线程
new_job.start()		# 启动线程
new_job.joint()		# 等待线程结束
```

### 2、线程锁

#### （1）互斥锁

互斥锁只能开一次然后释放一次，一次开启后必须接上一次关闭

```python
lock = threading.Lock()		#创建锁
lock.acquire() # 加锁
num += 1
lock.release() # 释放锁
```

#### （2）递归锁

```python
rlock = threading.RLock()
```

**方法**:

- `acquire(block=True)`: 获取锁，可被同一个线程多次获取。
- `release()`: 释放锁，必须与`acquire()`调用次数匹配。

### 3、信号量

```python
semaphore = threading.Semaphore(value)
```

**方法**:

- `acquire(block=True, timeout=None)`: 获取信号量，如果信号量等于0，则阻塞线程，知道信号量大于0时唤醒，将计数减1并恢复线程
- `release()`: 释放信号量，信号量计数加1，使阻塞的线程有机会唤醒。

### 4、事件

Event类会在全局定义一个Flag，**当 Flag=False 时，调用 wait() 方法会阻塞当前线程**；而当 Flag=True 时，调用 wait() 方法不再阻塞。

```
event = threading.Event()	#创建事件
```

| 方法	描述 |                                |
| ------------ | ------------------------------ |
| set()        | 将Flag设置为True               |
| wait()       | 阻塞当前线程                   |
| clear()      | 将Flag设置为False              |
| is_set()     | 返回bool值，判断Flag是否为True |

```python
event.set()     # 设定Flag = True
event.clear() # 设置Flag=False
event.wait() # 阻塞进程
```

### 5、多进程

实现真正意义上的同时运行。

**创建进程**

```python
import multiprocessing 
def job1(num):
    while True:
		pass

new_job = multiprocessing.Process(target=job1)		#创建进程
new_job.start()		# 启动进程
```

### 6、共享变量

##### Value 和 Array

```python
num = Value('d', 0.0)  # 'd'表示双精度浮点数
arr = Array('i', 10)  # 'i'表示有符号整数
p = Process(target=func, args=(num, arr))
```

```python
from multiprocessing import Process, Value, Array

def func(n, a):			# 进程函数
    n.value = 3.1415927
	a[:] = [1,2,3,4,5,6,7,8,9,10]

if __name__ == '__main__':
    num = Value('d', 0.0)  # 'd'表示双精度浮点数
    arr = Array('i', 10)  # 'i'表示有符号整数
    
    p = Process(target=func, args=(num, arr))
    p.start()
    p.join()
    
    print(num.value)  # 输出: 3.1415927
    print(arr[:])     # 输出: [1,2,3,4,5,6,7,8,9,10]
```

##### Manager

```python
with Manager() as manager:
    d = manager.dict()
    l = manager.list(range(10))
```



```python
from multiprocessing import Process, Manager

def func(d, l):
    d[1] = '1'
    d['2'] = 2
    l.reverse()

if __name__ == '__main__':
    with Manager() as manager:
        d = manager.dict()
        l = manager.list(range(10))
        
        p = Process(target=func, args=(d, l))
        p.start()
        p.join()
       
        print(d)  # 输出: {1: '1', '2': 2}
        print(l)  # 输出: [9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
```

##### Queue

```python
q = Queue()
q.get()
q.put()
```

```python
from multiprocessing import Process, Queue

def func(q):
    q.put([42, None, 'hello'])

if __name__ == '__main__':
    q = Queue()
    p = Process(target=func, args=(q,))
    p.start()
    print(q.get())  # 输出: [42, None, 'hello']
    p.join()
```



## 十八、argparse库

```python
# 创建一个parser对象
parser = argparse.ArgumentParser(description='这是一个示例程序')
# 名为input的参数类型为str，帮助信息为这是一个输入参数
parser.add_argument('input', type=str, help='这是一个输入参数')

# --output代表可选参数，默认值为output.txt
# require=True代表必须传入该参数
parser.add_argument('--output', type=str, default='output.txt', help='这是一个输出参数')
parser.add_argument('--output', type=str, required=True, help='这是一个输出参数')

# -v和--verbose是同一个参数的两种形式
# action='store_true'表示当指定这个参数时，将其值设置为True
# nargs='+': 这指定了用户可以为这个参数提供一个或多个值。
parser.add_argument('-v','--verbose', action='store_true', default=10, help='这是一个数字参数')
parser.add_argument('-a', type=int, help='这是一个布尔参数')

# 解析命令行参数
args = parser.parse_args()

# 处理输入文件（这里只是简单地打印出参数值）
print('输入文件：', args.input)
print('输出文件：', args.output)
print('数字参数：', args.a)
print("hello world")

# 如果指定了--verbose参数，显示详细输出
if args.verbose:
    print('详细输出已开启！')
else:
    print('详细输出已关闭。')
```

```python
# 在命令行运行
# 对于可选参数，要指出参数名
python args.py input.txt --output output.txt -v -a 10
```

```
# 输出
输入文件： input.txt
输出文件： output.txt
数字参数： 10
hello world
详细输出已开启！
```

## 十九、上下文管理器

#### 1、enter 、exit方法

```python
class TestContext:
    def __enter__(self):
        print('__enter__')
        return 1

    def __exit__(self, exc_type, exc_val, exc_tb):
        print('exc_type: %s' % exc_type)	# 异常类型
        print('exc_value: %s' % exc_val)	# 异常对象
        print('exc_tb: %s' % exc_tb)		# 异常堆栈信息

with TestContext() as t:
    print('t: %s' % t)

# Output:
# __enter__
# t: 1
# exc_type: None
# exc_value: None
# exc_tb: None
```

- `__enter__` 在进入 `with` 语句块时被调用，这个方法的返回值赋给了 `with` 后的 `t` 变量
- `__exit__` 在执行完 `with` 语句块之后被调用
- 当 `with` 语句出现错误时， `__exit__` 方法就会给出错误信息，用于进行异常处理。

#### 2、contextmanager装饰器

```python
from contextlib import contextmanager

@contextmanager
def test():
    print('before')
    yield 'hello'
    print('after')

with test() as t:
    print(t)
    
# Output:
# before
# hello
# after
```

执行过程：

1. 执行 `test()` 方法，先打印出 `before`
2. 执行 `yield 'hello'`，`test` 方法返回，`hello` 返回值会赋值给 `with` 语句块的 `t` 变量
3. 执行 `with` 语句块内的逻辑，打印出 `t` 的值 `hello`
4. 又回到 `test` 方法中，执行 `yield` 后面的逻辑，打印出 `after`







## 二十、装饰器

#### 1、含义

装饰器是给现有的模块增添新的小功能，可以对原函数进行功能扩展，而且还不需要修改原函数的内容，也不需要修改原函数的调用。

```python
def count_time(func):		# 装饰器函数
    def wrapper(*args, **kwargs):
        t1 = time.time()
        func(*args, **kwargs)		# 执行被装饰的函数
        print("执行时间为：", time.time() - t1)
    return wrapper
 
@count_time				# 装饰器
def baiyu(name):			# 被装饰的函数
    print("My name is {}".format(name))
    time.sleep(1)
 
if __name__ == '__main__':
    baiyu("ljm")  # 用语法糖之后，就可以直接调用该函数了
# 返回
# My name is ljm
# 执行时间为： 1.0149006843566895
```

#### 1、带参数的装饰器

```python
# 在装饰器函数外再包裹一个函数，用于接收参数
def count_time_args(msg=None):
    def count_time(func):
        def wrapper(*args, **kwargs):
            t1 = time.time()
            func(*args, **kwargs)
            print(f"[{msg}]执行时间为：", time.time() - t1)
        return wrapper
    return count_time
 
 
@count_time_args(msg="baiyu")
def fun_one():
    time.sleep(1)
# 输出
# My name is ljm
# [Hello]执行时间为： 1.0089972019195557
```

#### 2、类装饰器

类装饰器的实现是调用了类里面的__call__函数

- 通过__init__（）方法初始化类
- 通过__call__（）方法调用真正的装饰方法

```python
class Decorate_class:				# 类装饰器
    def __init__(self, func):		# 传入被装饰的函数
        self.func = func
        print("执行类的__init__方法")
    def __call__(self, *args, **kwargs):
        print('进入__call__函数')
        t1 = time.time()
        self.func(*args, **kwargs)			# 执行被装饰的函数
        print("执行时间为：", time.time() - t1)

@Decorate_class		# 类名
def myfunc(name):
    print("My name is {}".format(name))

if __name__ == "__main__":
    myfunc("ljm")
```

```python
# 输出
执行类的__init__方法
进入__call__函数
My name is ljm
执行时间为： 0.0
```

#### 3、带参数的类装饰器

当装饰器有参数的时候，__init__() 函数就不能传入**func**了，而**func**是在__call__函数调用的时候传入的。

```python
class Decorate_class:
    def __init__(self, arg1, arg2):		# 传入装饰器参数
        self.arg1 = arg1
        self.arg2 = arg2
        print("执行类的__init__方法")
    def __call__(self, func):		# 传入被装饰的函数
        print('进入__call__函数')
        def wrapper(*args, **kwargs):		# 装饰器
            print("装饰器参数,",self.arg1, self.arg2)
            t1 = time.time()
            func(*args, **kwargs)			# 执行被装饰的函数
            print("执行时间为：", time.time() - t1)
        return wrapper

@Decorate_class(arg1="a", arg2="b")
def myfunc(name):
    print("My name is {}".format(name))

if __name__ == "__main__":
    myfunc("ljm")
```

```python
# 输出
执行类的__init__方法
进入__call__函数
装饰器参数, a b
My name is ljm
执行时间为： 0.001003265380859375
```

#### 4、常用类装饰器

##### (1)**@dataclass**

用途：自动为类生成特殊方法（如 __init__、__repr__、__eq__ 等），简化数据类的定义。

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

p = Point(1, 2)		#需要初始化类对象
print(p)  # 输出: Point(x=1, y=2)
print(p.x)
print(p.y)

# 或者，不需要初始化类对象
@dataclass
class Event:
    x = 1
    y = 2
print(Event.x)	# 输出 1
```

##### (2)**@staticmethod**

用途：将方法定义为静态方法，不需要实例化类即可调用。

```python
class MathUtils:
    @staticmethod
    def add(a, b):		# 不用写self
        return a + b

print(MathUtils.add(1, 2))  # 输出: 3
```

##### (3) @property

用途：直接调用方法，来获取某个属性的值

```py
class Student:
	def __init__:
		self._node_names = 18410
	@property
	def node_names(self):
		return self._node_names
```



#### 5、装饰器用作日志记录

```python
import logging
def log_decorator(func):
    def wrapper(*args, **kwargs):
        print(f"调用函数: {func.__name__}, 参数: {args}, {kwargs}")
        logging.info('call method: %s %s %s', func.__name__, args, kwargs)
        result = func(*args, **kwargs)
        print(f"函数 {func.__name__} 返回: {result}")
        return result
    return wrapper

@log_decorator
def add(a, b):
    return a + b

add(2, 3)
# 输出:
# 调用函数: add, 参数: (2, 3), {}
# 函数 add 返回: 5
```



## 二十一、生成器yield

#### 1、定义

```python
# 生成器
def gen(n):
    for i in range(n):
        yield i

g = gen(5)      # 创建一个生成器
print(g)        # <generator object gen at 0x10bb46f50>
print(type(g))  # <type 'generator'>

# 迭代生成器中的数据
for i in g:
    print(i)
# Output:
# 0 1 2 3 4
```

- 当我们执行 `g = gen(5)` 时，`gen` 中的代码其实并没有执行，此时我们只是创建了一个「生成器对象」，它的类型是 `generator`。

- 然后，当我们执行 `for i in g`，每执行一次循环，就会执行到 `yield` 处，返回一次 `yield` 后面的值。

#### 2、方法

- `generator.__next__()`：执行 `for` 时调用此方法，每次执行到 `yield` 就会停止，然后返回 `yield` 后面的值，如果没有数据可迭代，抛出 `StopIterator` 异常，`for` 循环结束
- `generator.send(value)`：外部传入一个值到生成器内部，改变 `yield` 前面的值
- `generator.throw(ErrorType)`：外部向生成器抛出一个异常
- `generator.close()`：关闭生成器

**在迭代生成器时，每一次执行都可以保留上一次的状态**，而不是像普通方法那样，遇到 `return` 就返回结果

常见用法：大集合的生成

```python
def big_list():
    for i in range(10000000000):
        yield i

# 只有在迭代时 才依次生成元素 减少内存占用
for i in big_list():
    print(i)
```



## 二十二、类型注解

#### 1、变量注解

```python
语法：变量名: 类型 = 值

name: str = "Alice"
age: int = 25
height: float = 1.75
is_student: bool = True
```

#### 2、函数参数与返回值注解

```python
语法：def 函数名(参数: 类型) -> 返回值类型:

def greet(name: str) -> str:
    return f"Hello, {name}!"

print(greet("Alice"))  # 输出: Hello, Alice!
```

#### 3、 **复合类型注解**

列表、元组、集合、字典

```python
from typing import List, Tuple, Set, Dict

names: List[str] = ["Alice", "Bob", "Charlie"]
coordinates: Tuple[float, float] = (10.5, 20.3)
unique_numbers: Set[int] = {1, 2, 3}
student_grades: Dict[str, float] = {"Alice": 95.5, "Bob": 88.0}
```

#### 4、 **Optional类型**

- **场景**：表示一个值可以是某种类型，也可以是 `None`。
- **语法**：`Optional[类型]`

```python
from typing import Optional

def find_student(name: str) -> Optional[str]:
    if name in student_grades:
        return name
    return None
```

#### 5、 **Union类型**

- **场景**：表示一个值可以是多种类型之一。
- **语法**：`Union[类型1, 类型2, ...]`

```python
from typing import Union

def square(number: Union[int, float]) -> Union[int, float]:
    return number ** 2

print(square(2))    # 输出: 4
print(square(2.5))  # 输出: 6.25
```

#### 6、 **Any 类型**

- **场景**：表示任意类型，通常用于动态类型或不确定类型的情况。

```python
from typing import Any

def process_data(data: Any) -> Any:
    return data
```

### 9. **Literal 类型**

- **场景**：表示一个变量只能是特定的值。
- **语法**：`Literal[值1, 值2, ...]`

```python
from typing import Literal

def set_direction(direction: Literal["left", "right", "up", "down"]) -> None:
    print(f"Moving {direction}")

set_direction("left")  # 输出: Moving left
set_direction("invalid")  # 静态类型检查会报错
```





## 二十三、正则表达式

```python
import re
```



| 模式   | 描述                                                         |
| :----- | :----------------------------------------------------------- |
| ^      | 匹配字符串的开头                                             |
| $      | 匹配字符串的末尾。                                           |
| .      | 匹配任意字符，除了换行符，当re.DOTALL标记被指定时，则可以匹配包括换行符的任意字符。 |
| [...]  | 用来表示一组字符,单独列出：[amk] 匹配 'a'，'m'或'k'          |
| [^...] | 不在[]中的字符：[^abc] 匹配除了a,b,c之外的字符。             |
| re*    | 匹配0个或多个的表达式。                                      |
| re+    | 匹配1个或多个的表达式。                                      |
| re?    | 匹配0个或1个由前面的正则表达式定义的片段，非贪婪方式         |
| re{ n} | 精确匹配 n 个前面表达式。例如， **o{2}** 不能匹配 "Bob" 中的 "o"，但是能匹配 "food" 中的两个 o。 |
| a\| b  | 匹配a或b                                                     |
| (re)   | 对正则表达式分组并记住匹配的文本                             |



**正则表达式实例**

**字符类**

| [Pp]ython   | 匹配 "Python" 或 "python"         |
| ----------- | --------------------------------- |
| rub[ye]     | 匹配 "ruby" 或 "rube"             |
| [aeiou]     | 匹配中括号内的任意一个字母        |
| [0-9]       | 匹配任何数字。类似于 [0123456789] |
| [a-z]       | 匹配任何小写字母                  |
| [A-Z]       | 匹配任何大写字母                  |
| [a-zA-Z0-9] | 匹配任何字母及数字                |
| [^aeiou]    | 除了aeiou字母以外的所有字符       |
| [^0-9]      | 匹配除了数字外的字符              |

**特殊字符类**

| .    | 匹配除 "\n" 之外的任何单个字符                               |
| ---- | ------------------------------------------------------------ |
| \d   | 匹配一个数字字符。等价于 [0-9]。                             |
| \D   | 匹配一个非数字字符。等价于 `[^0-9]`。                        |
| \s   | 匹配任何空白字符，包括空格、制表符、换页符等等。等价于 [ \f\n\r\t\v]。 |
| \S   | 匹配任何非空白字符。等价于 `[^\f\n\r\t\v]`。                 |
| \w   | 匹配包括下划线的任何单词字符。等价于'[A-Za-z0-9_]'。         |
| \W   | 匹配任何非单词字符。等价于 `[^A-Za-z0-9_]`。                 |



## 二十四、Omegaconf库

安装

```
pip install omegaconf
```

### 1.yaml文件格式

**字典**

```yaml
key: value  # 冒号后必须加空格
name: Alice
age: 30
is_student: false
# 内联写法
dict_inline: {key1: value1, key2: value2}
```

**字符串**

```python
str1: Hello World
str2: "Hello: World"  # 包含冒号时需要引号
str3: '单引号也可以'
multiline_str: |
  这是多行字符串
  第二行会自动换行
```

**列表**

```yaml
fruits:
  - Apple
  - Banana
  - Orange
# 每个 - 代表1个列表元素
# 读取出cfg.fruits：['Apple', 'Banana', 'Orange']
# 内联写法
colors: [red, green, blue]
```

**列表+字典**

```yaml
users:
  - name: Alice
    age: 16
  - 12.3
  - name: Bod
    role: user
# 每个 - 代表1个列表元素
# cfg.users= [{'name': 'Alice', 'age': 16}, 12.3, {'name': 'Bod', 'role': 'user'}]
# cfg.users[0] = {'name': 'Alice', 'age': 16}
```

**变量引用**

```yaml
model_path: home
model: ${model_path}/resnet		# 字符串连接

# cfg.model = "home/rest"
```



### 2.创建及加载yaml配置文件

```yaml
# config.yaml
# 缩进表示层级，不能使用tab
model:
  name: resnet		# 字符串
  layers: 18
training:
  batch_size: 64
  lr: 0.001
```

```python
from omegaconf import OmegaConf
# 加载配置文件
cfg = OmegaConf.load("config.yaml")
# 将配置文件转换为 Python 字典
config_dict = OmegaConf.to_container(cfg, resolve=True)

print(cfg.model.name)
print(config_dict)
```

```py
输出:
resnet
{'model': {'name': 'resnet', 'layers': 18}, 'training': {'batch_size': 64, 'lr': 0.001}}
```



### 3.修改配置项

```python
cfg.training.batch_size = 128
```



### 4.解析命令行参数

##### **安装 Hydra**

```
pip install hydra-core
```

##### yaml配置文件

```yaml
# config.yaml
model:
  name: resnet
  layers: 18
training:
  batch_size: 64
  lr: 0.001
```

**编写主程序** `main.py`

```py
import hydra
from omegaconf import DictConfig
# 读取config.yaml文件，并作为参数输入到函数中
@hydra.main(config_path=".", config_name="config")
def train(cfg: DictConfig):
    print(f"Model: {cfg.model.name}, LR: {cfg.training.lr}")

if __name__ == "__main__":
    train()
```

##### **通过命令行覆盖参数**

```sh
python main.py training.lr=0.01 model.name="bert"
```

输出：

```
Model: bert, LR: 0.01
```

### 5.加载多个配置文件

#### 配置文件组

```
config					#配置文件目录
	|—— config.yaml		#主配置文件
	|—— model
		|—— ppo.yaml
	|—— robot
		|—— g1.yaml
		|—— h1.yaml
	|—— reward
		|—— motion.yaml
```

`config.yaml`

```yaml
defaults:
  - robot: g1	# 默认加载 robot/g1.yaml
  - model: ppo	# 默认加载 model/ppo.yaml
  - _self_      # 保留主配置文件自身的配置
  

# 主文件的额外配置（可选）
batch_size: 32
```

#### 解析配置文件

```python
import hydra
from omegaconf import DictConfig, OmegaConf

@hydra.main(version_base=None,config_path="config", config_name="config.yaml")
def main(cfg: DictConfig):
    print(f"Robot: {cfg.robot}")
    print(f"Model: {cfg.model}")
    # 当没有给reward配置时，返回None
    print(f"reward: {OmegaConf.select(cfg, 'reward', default=None)}")

if __name__ == "__main__":
    main()
```

#### 命令行覆盖

```python
# 将robot配置改为h1.yaml
python test.py robot=h1

# 输出
Robot: {'assets': {'body_nams': ['h1_leg', 'h1_arm']}}
Model: {'hidden_layers': [512, 256, 128]}
reward: None
```

```python
# 添加reward配置
python test.py +reward=motion

# 输出
Robot: {'assets': {'body_nams': ['left_arm', 'right_arm']}}
Model: {'hidden_layers': [512, 256, 128]}
reward: {'rewards': {'tracking': 10}}
```



## 指令集

#### conda指令

1. **创建环境**

   ```
   conda create --name myenv
   conda create --name myenv python=3.8
   conda create --name myenv --clone oldenv
   ```

2. **激活环境**

   ```
   conda activate 				# 进入base环境
   conda activate myenv		# 进入myenv环境
   ```

3. **退出环境**

   ```
   conda deactivate
   ```

4. **列出所有环境**

   ```
   conda env list
   ```

5. **删除环境**

   ```
   conda remove --name myenv --all
   ```

6. **导出环境**

   ```
   conda env export > environment.yml
   ```

7. **从文件创建环境**

   ```
   conda env create -f environment.yml
   ```

清理缓存

```
conda clean --all
```



#### pip指令

1、安装

```python
pip install package
# 指定镜像源
pip install package -i https://pypi.tuna.tsinghua.edu.cn/simple
```

```bash
# 永久换源
mkdir -p ~/.pip
cd ~/.pip
vim pip.conf

# pip.conf
[global]
index-url = https://pypi.tuna.tsinghua.edu.cn/simple
[install]
trusted-host = pypi.tuna.tsinghua.edu.cn
```

2、查看

```python
pip show package
```

```python
# 查看所有包
pip list
```

```
# 清除下载缓存
pip cache purge
```

3、使用`pipreqs`导出`requirement.txt`

```
pip install pipreqs
pipreqs ./
```



#### uv工具

```shell
# 使用 pip 安装
pip install uv

# 初始化一个项目
uv init test-uv

# 创建 Python 3.11 虚拟环境
uv venv --python 3.11 .venv

# 激活环境
source .venv/bin/activate  # Linux/macOS
# 或
.\.venv\Scripts\activate  # Windows
```



```shell
# 安装包
uv pip install package_name

# 安装特定版本
uv pip install package_name==1.2.3

# 列出可用python版本
uv python list

# 安装python
uv python install python3.8

# 从 requirements.txt 安装
uv pip install -r requirements.txt

# 卸载包
uv pip uninstall package_name

# 列出已安装包
uv pip list

# 显示包信息
uv pip show package_name

# 清除缓存
uv cache clean
```

#### 调试工具 

安装 ipdb

```
pip install ipdb
```

在代码中设置断点

```py
# 当程序执行到这一行时，会自动进入 IPDB 调试模式。
import ipdb; ipdb.set_trace()
# 条件断点
ipdb.set_trace(condition=some_condition)  # 只有条件为True时才中断
```

运行代码

```
python your_script.py
```

##### ipdb 常用命令

基本调试命令

| 命令       | 缩写 | 功能                         |
| :--------- | :--- | :--------------------------- |
| `help`     | `h`  | 查看帮助信息                 |
| `continue` | `c`  | 继续执行程序直到下一个断点   |
| `next`     | `n`  | 执行下一行代码（不进入函数） |
| `step`     | `s`  | 执行下一行代码（会进入函数） |
| `return`   | `r`  | 执行直到当前函数返回         |
| `quit`     | `q`  | 退出调试器                   |

查看代码和变量

| 命令       | 缩写 | 功能                         |
| :--------- | :--- | :--------------------------- |
| `list`     | `l`  | 显示当前代码位置周围的代码   |
| `longlist` | `ll` | 显示当前函数或模块的全部代码 |
| `print`    | `p`  | 打印变量值                   |
| `whatis`   |      | 显示变量类型                 |
| `where`    | `w`  | 显示调用栈                   |

断点管理

| 命令      | 缩写  | 功能                       |
| :-------- | :---- | :------------------------- |
| `break`   | `b`   | 设置断点                   |
| `clear`   | `cl`  | 清除断点                   |
| `disable` | `dis` | 禁用断点                   |
| `enable`  | `en`  | 启用断点                   |
| `tbreak`  |       | 设置临时断点（只触发一次） |

在调试器中可以直接执行Python代码：

```py
!x = 10  # 修改变量值
!import os; os.listdir()  # 执行任意Python代码
```

```
使用 !! 可以执行shell命令，如 !!ls
```

##### vscode 的 launch.json文件

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: 训练模型",
            "type": "debugpy",
            "request": "launch",
            "program": "${file}",
            "justMyCode": true,
            # 指定终端在哪个路径下运行调试
            "cwd": "${workspaceFolder}/test"
            # 命令行参数(写路径时注意python代码在哪个路径下运行)
            "args": [
                    "--epochs", "10", 
                    "--lr", "0.001",
            		"--output", "results/"
                    ],
             # 指定python解释器(若编译器已经指定，则不用写)
            "python": "/Users/yourname/miniconda3/envs/myenv/bin/python",
            "console": "integratedTerminal"
        }
    ]
}
```

如果有两个py文件需要调试：

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: 训练脚本 (train.py)",
            "type": "python",
            "request": "launch",
            # ${workspaceFolder} 代表项目根目录
			"justMyCode": true,
            "program": "${workspaceFolder}/train.py",
            "args": ["--epochs", "10", "--lr", "0.001"],
            "console": "integratedTerminal",
        },
        {
            "name": "Python: 测试脚本 (test.py)",
            "type": "debugpy",
            "request": "launch",
            "program": "${workspaceFolder}/test.py",
            "justMyCode": true,
            "args": ["--model", "checkpoint.pth", "--batch-size", "32"],
            "console": "integratedTerminal",
        }
    ]
}
```

