# numpy库

## 1、创建数组

```python
import numpy as np
a = np.array([1,2,3])

b=np.array([[1,2,3],[4,5,6]])   # 创建多维数组

# print("新数组",b.reshape(3,2)) 	#改变形状

# 创建结构化数据
teacher=np.dtype([('name','S20'),('age','i1'),('salary','f4')])

# 创建结构体变量，并初始化
t1=np.array([('ycs',32,6377)],dtype=teacher)


# 利用python序列创建多维数组
l=[[1,2],[8,9]]
d=np.asarray(l)
# print(l[0][1])

# 创建区间数组
x=np.arange(1,10,1) # 初始值，终值，步长
xk=np.linspace(1,10,5) # 初始值，终值，数量

# 创建空数组
x = np.empty([3,2], dtype = int) 
# 创建与某个数组同形状的空数组
x= np.empty_like(arr)
# 创建0数组
numpy.zeros(shape, dtype = float, order = 'C')

# 创建1数组
numpy.ones(shape, dtype = None, order = 'C')

# 创建一个数组，其中每个元素都是一个数组
array_720_1 = np.zeros((720, 1), dtype=np.ndarray)
# 对每个元素进行幅值
for i in range(len(array_720_1)):
	array_720_1[i,0] = arr;

```

## 2、属性

| ndarray.ndim  | 秩，即轴的数量或维度的数量                  |
| ------------- | ------------------------------------------- |
| ndarray.shape | 数组的维度，对于矩阵，n 行 m 列             |
| ndarray.size  | 数组元素的总个数，相当于 .shape 中 n*m 的值 |
| ndarray.dtype | ndarray 对象的元素类型                      |
| ndarray.real  | ndarray元素的实部                           |
| ndarray.imag  | ndarray 元素的虚部                          |

```python
a = np.array([[1,2,3],[4,5,6]])`   

print (a.shape)
print (a.shape[0])		# 行数
print (a.shape[1])		# 列数
```

```python
b = a.reshape(3,2)   

print (b)
```

## 3、切片和索引

```python
a = np.arange(10)   

b = a[2:7:2]   # 从索引 2 开始到索引 7 停止，间隔为 2

b = a[5]

a=np.array([[1,2,3],[4,5,6]])
sur_arr = a[0:2,0:2]	# 取子数组
b = a[0] [0]
```

#### 省略号索引

`...` 表示 **“所有剩余维度”**，用于简化多维数组的切片操作。

```python
import numpy as np

arr = np.random.rand(2, 3, 4)  # 3维数组

# 选择所有维度的第一个元素
print(arr[..., 0].shape)  # 输出 (2, 3)
```

```
arr[..., 0] 等同于 arr[:, :, 0]
```

#### 布尔索引

```python
print  ('大于 5 的元素是：') 

print (x[x >  5])
```

## 4、遍历数组

```python
#对每个数组元素访问
a = np.array([[1,1,1],[2,2,2]])
for x in np.nditer(a,op_flags=['readwrite']):    
​	print (x, end=", " )

#或者按行和列遍历
for i in a:
	for j in i:
		print(a[i][j])

```

## 5、数组操作

#### ①转置

```
print(a.T)
```

#### ②向数组添加元素

```python
print ('向数组添加元素：') 

print (np.append(a, [7,8,9]))


print ('沿轴 0 添加元素：') 	# 按行拼接
print (np.append(a, [[7,8,9]],axis = 0)) 

print ('沿轴 1 添加元素：') 	# 按列拼接
print (np.append(a, [[5,5,5],[7,8,9]],axis = 1))
```

#### 拼接数组

```python

a=np.array([[1,2,3],[4,5,6]])
b=np.array([[11,21,31],[7,8,9]])
# 可拼接多个数组
np.concatenate((a,b),axis=0)	
'''
array([[ 1,  2,  3],
       [ 4,  5,  6],
       [11, 21, 31],
       [ 7,  8,  9]])
'''
np.concatenate((a,b),axis=1)  #axis=1表示对应行的数组进行拼接
'''
array([[ 1,  2,  3, 11, 21, 31],
       [ 4,  5,  6,  7,  8,  9]])
'''
```

```python
np.vstack()
功能：垂直拼接数组（沿行方向）。
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])
result = np.vstack((a, b))
print(result)
输出：
[[1 2 3]
 [4 5 6]]

np.hstack()
功能：水平拼接数组（沿列方向）。
```



#### ③插入元素

```python
numpy.insert(arr, obj, values, axis)

print ('未传递 Axis 参数。 在删除之前输入数组会被展开。')
print (np.insert(a,3,[11,12]))

print ('传递了 Axis 参数。 会广播值数组来配输入数组。')
 
print ('沿轴 0 广播：')
print (np.insert(a,1,[11],axis = 0))
 
print ('沿轴 1 广播：')
print (np.insert(a,1,11,axis = 1))
```

#### ④删去元素

```python
print ('未传递 Axis 参数。 在插入之前输入数组会被展开。') 
print (np.delete(a,5)) 


print ('删除第二列：') 
print (np.delete(a,1,axis = 1)) 

```

#### ⑤**转换数据类型**

```python
# 创建一个整数类型的数组
arr_int = np.array([1, 2, 3, 4, 5])

# 将整数数组转换为浮点数类型
arr_float = arr_int.astype(float)
```

#### ⑥修改数组的元素值

```python
# 使用迭代器遍历并修改数组中的每个值
for x in np.nditer(arr, op_flags=['readwrite']):
    x[...] = x * 2
```

```python
# 创建一个与原数组相同形状的空数组
modified_arr = np.empty_like(arr)

# 使用索引遍历原数组并修改值，同时存入目标数组中
for i in range(arr.shape[0]):
    for j in range(arr.shape[1]):
        modified_arr[i, j] = arr[i, j] * 2  # 在这里进行修改操作，这里示例是将原值乘以2
```

#### ⑦增加/减少数组维度

```
t1b= np.expand_dims(arr,axis=0)
# 在axis=0增加一个维度
```

```
arr1 = arr.flatten()
# 展平为一维数组
```



## 6、Numpy数学函数

[NumPy 数学函数 | 菜鸟教程 (runoob.com)](https://www.runoob.com/numpy/numpy-mathematical-functions.html)

#### numpy.around() 

函数返回指定数字的四舍五入值。

```
numpy.around(a,decimals)
```

参数说明：

- a: 数组
- decimals: 舍入的小数位数。 默认值为0。 如果为负，整数将四舍五入到小数点左侧的位置

#### numpy.floor()

numpy.floor() 返回小于或者等于指定表达式的最大整数，即向下取整。

#### numpy.ceil()

numpy.ceil() 返回大于或者等于指定表达式的最小整数，即向上取整。

## 7、Numpy算数函数

```python
import numpy as np 

a = np.arange(9, dtype = np.float_).reshape(3,3)  
b = np.array([10,10,10])  
#两个数组相加
print (np.add(a,b))
#两个数组相减
print (np.subtract(a,b))
#两个数组相成
print (np.multiply(a,b))	# 对应元素相乘
# 矩阵相乘
C_dot = np.dot(A, B)
#两个数组相除
print (np.divide(a,b))
```

```python
numpy.reciprocal()

#返回数组逐元素的倒数。如 1/4 倒数为 4/1。
```

```python
numpy.power() 

#将第一个输入数组中的元素作为底数，计算它与第二个输入数组中相应元素的幂，例
np.power(a,2)
```

```python
numpy.mod() 

#计算输入数组中相应元素的相除后的余数
```

## 8.numpy统计函数

**numpy.amin()** 用于计算数组中的元素沿指定轴的最小值。

**numpy.amax()** 用于计算数组中的元素沿指定轴的最大值。

若不指定轴，则返回整个数组的最大或最小值

```python
a = np.array([[3,7,5],[8,4,3],[2,4,9]]) 

np.amin(a,axis = 1)  #沿一轴（横轴）的最小值，

np.amin(a,axis = 0)	 #沿0轴（纵轴）的最小值，
```

**numpy.median()** 函数用于计算数组 a 中元素的中位数（中值）

```python
print ('沿轴 0 调用 median() 函数：') 

print (np.median(a, axis =  0))
```

**numpy.mean()** 函数返回数组中元素的算术平均值

```python
print ('沿轴 0 调用 mean() 函数：')

print (np.mean(a, axis =  0))
```

numpy.average() 函数根据在另一个数组中给出的各自的权重计算数组中元素的加权平均值。

```python
a = np.array([1,2,3,4]) 

wts = np.array([4,3,2,1])

print (np.average(a,weights = wts))
```

标准差

```python
print (np.std([1,2,3,4]))
```

## 9、numpy排序，条件查找函数



#### ①np.sort()

numpy.sort() 函数返回输入数组的排序副本。函数格式如下：

- a: 要排序的数组

- axis: 沿着它排序数组的轴，如果没有数组会被展开，沿着最后的轴排序， axis=0 按列排序，axis=1 按行排序

- kind: 默认为'quicksort'（快速排序）

- order: 如果数组包含字段，则是要排序的字段

- ```python
  a = np.array([[3,7],[9,1]])  
  print ('按列排序：')
  print (np.sort(a, axis =  0))
  ```

  

#### ②统计元素数量

```python
# 找到arr数组中等于a的元素个数
np.count_nonzero(arr==a)
```

#### ③np.where()

numpy.where() 函数返回输入数组中满足给定条件的元素的索引。

```python
x = np.arange(9.).reshape(3,  3)  
print ('我们的数组是：')
print (x)
print ( '大于 3 的元素的索引：')
y = np.where(x >  3) 
# 返回一个元组，左边是第一维的下标，右边是第二维的下标
(array([1, 1, 2, 2, 2]), array([1, 2, 0, 1, 2]))
# 找到所有这些值
for i in range(y[0]):
    print(x[y[0][i],y[1][i]])
```

#### ④np.nonzero()

numpy.nonzero() 函数返回输入数组中非零元素的索引。

```python
a = np.array([[30,40,0],[0,20,10],[50,0,60]])  
print (np.nonzero (a))
```

#### ⑤np.argmax() 和 np.argmin()

numpy.argmax() 和 numpy.argmin()函数分别沿给定轴返回最大和最小元素的索引。

#### ⑥np.unravel_index() 

用于将**扁平索引**（即一维索引）转换为**多维索引**（即多维数组中的坐标

```
np.unravel_index(indices, shape)
```

- **`indices`**：扁平索引（可以是一个标量或数组）。
- **`shape`**：多维数组的形状（如 `(3, 4)` 表示 3 行 4 列的数组）。

```python
import numpy as np

# 创建一个 2x3 的数组
arr = np.array([[1, 2, 3], [4, 5, 6]])

# 找到最大值的扁平索引
flat_index = np.argmax(arr)		# 5

# 将扁平索引转换为多维坐标
coord = np.unravel_index(flat_index, arr.shape)
print(coord)  # 输出: (1, 2)
```



## 10、使用 numpy 包生成随机数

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
```



# Pandas库

## 1、Series

series 类似于一个一维的数组，具有数据和索引。可以容纳不同数据类型的元素，包括整数、浮点数、字符串、Python 对象等。

<img src="./numpy库.assets/image-20250715215325421.png" alt="image-20250715215325421" style="zoom:33%;" />

- 可以为其指定索引（Index）、名称（Name）以及值（Values）

### 1.创建Series

```python
pd.Series(data=None, index=None, dtype=None, name=None, copy=False, fastpath=False)
```

```python
import pandas as pd
# 创建一个Series对象，指定名称为'A'，值分别为1, 2, 3, 4
# 默认索引为0, 1, 2, 3
series = pd.Series([1, 2, 3, 4], name='A')
```

```python
# 显示Series对象
print(series)
# 输出
0    1
1    2
2    3
3    4
Name: A, dtype: int64
print(series[0])	# 按索引访问，输出 1
```

<img src="./numpy库.assets/image-20250715215802688.png" alt="image-20250715215802688" style="zoom: 50%;" />

**指定索引值**

```python
a = ["Google", "Runoob", "Wiki"]
myvar = pd.Series(a, index = ["x", "y", "z"])
print(myvar['x'])	# 输出 "Google"
```

**使用字典来创建 series**

```python
sites = {1: "Google", 2: "Runoob", 3: "Wiki"}
myvar = pd.Series(sites)
# 字典的 key 作为series的索引。
```



## 2、DataFrame

`DataFrame` 是一个二维表格，具有行和列。可以将其视为多个 `Series` 对象组成的字典。

<img src="./numpy库.assets/image-20250715221730761.png" alt="image-20250715221730761" style="zoom:50%;" />

### 1.创建 DataFrame

```python
pd.DataFrame(data=None, index=None, columns=None, dtype=None, copy=False)
```

- `data`：DataFrame 的数据部分，可以是字典、二维数组、Series、DataFrame .
- `index`：DataFrame 的行索引。
- `columns`：DataFrame 的列索引。
- `dtype`：指定 DataFrame 的数据类型。
- `copy`：是否复制数据。默认为 False，表示不复制数据。

#### **使用列表创建**

```python
data = [['google', 10], ['Runoob', 12], ['wiki', 13]]
# 创建dataframe
df = pd.DataFrame(data, columns=['Site', 'Age'])
# 指定数据类型
df['Site'] = df['Site'].astype(str)
df['Age'] = df['Age'].astype(float)
print(df)
```

#### **使用字典创建**

```python
data = {'Site': ['google', 'Runoob', 'wiki'], 'Age': [10, 12, 13]}
# 创建dataframe
df = pd.DataFrame(data)
print(df)
# 字典的 key 作为dataframe的列名
```

![image-20250715222645357](./numpy库.assets/image-20250715222645357.png)

#### **使用ndarray创建**

```python
data = np.array([
    ['Google', 10],
    ['Runoob', 12],
    ['Wiki', 13]
])
# 创建dataframe
df = pd.DataFrame(data, columns=['Site', 'Age'])
# 如果传递了 index，则索引的长度应等于数组的长度。如果没有传递索引，则默认情况下，索引将是range(n)
```



### 2.访问DataFrame

#### **访问某一行** : `df.loc[]`

```py
data = {
    'Name': ['Alice', 'Bob', 'Charlie', 'David'],
    'Age': [25, 30, 35, 40],
    'City': ['New York', 'Los Angeles', 'Chicago', 'Houston']
}
df = pd.DataFrame(data)
```

```python
# 按索引选择行
df[1:3]			# 选择第二到第三行
df.iloc[1:3]    # 选择第二到第三行（按位置）
# 按标签选择行
df.loc[1:2]      # 选择第二到第三行（按标签）
# 通过行标签访问
df.loc[0, 'Name']
```

#### **访问某一列**：`df[colomn_name]`

```python
# 访问某一列
df['Name']
# 通过属性访问
df.calories
# 选择指定列
df[['Name', 'Age']]

# 访问某一个元素, df[colomn_name][index]
df['Name'][0]
# 访问某一个元素，df.at[index, colomn_name]
df.at[2, 'Name']
```

#### 布尔索引

```python
# 选择出 Age > 30 的行
print(df[df['Age'] > 30])
```



### 3.修改Dataframe

#### **修改**

```python
# 修改列数据
df['Age'] = [10, 12, 14, 20]
# 添加新列
df['NewColumn'] = [100, 200, 300, 400]
# 添加新行
df.loc[4] = ['William', 25, 'London', 250]
```

#### **删除**

```python
# 删除列
df_droped = df.drop('City', axis=1)
# 删除索引为1的行
df_droped = df.drop(1, axis=0)
```

#### 合并两个df

**纵向合并**

```python
data = {
    'Name': ['Alice', 'Bob', 'Charlie'],
    'Age': [25, 30, 35],
    'City': ['New York', 'Los Angeles', 'Chicago']
}
data2 = {
    'Name': ['abc', 'gbb', 'okr'],
    'Age': [11, 34, 51],
    'City': ['New York', 'Los Angeles', 'Chicago']
}
df = pd.DataFrame(data)
df2 = pd.DataFrame(data2)
```

```python
# 纵向合并
df_concat = pd.concat([df, df2], ignore_index=True)
```

<img src="./numpy库.assets/image-20250717220018139.png" alt="image-20250717220018139"  />

**横向合并**

```python
data = {
    'Name': ['Alice', 'Bob', 'Charlie'],
    'Age': [25, 30, 35],
    'City': ['New York', 'Los Angeles', 'Chicago']
}
data2 = {
    'Name': ['Alice', 'Bob', 'Charlie'],
    'num': [11, 34, 51],
    'home': ['pa', 'pb', 'pc']
}
df = pd.DataFrame(data)
df2 = pd.DataFrame(data2)
```

```python
# 横向合并
# 两个df需要有一列是相同的
df_merge = pd.merge(df, df2, on='Name')
```

<img src="./numpy库.assets/image-20250717220700586.png" alt="image-20250717220700586"  />



### 4.常用方法

https://www.runoob.com/pandas/pandas-dataframe.html

```python
# DataFrame 的属性和方法
print(df.shape)     # 形状
print(df.columns)   # 列名
print(df.index)     # 索引
print(df.head())    # 前几行数据，默认是前 5 行
print(df.tail())    # 后几行数据，默认是后 5 行
print(df.info())    # 数据信息
print(df.describe())# 描述统计信息
print(df.mean())    # 求平均值(仅限数值列)
print(df.sum())     # 求和(仅限数值列)
```



```python
data = {
    'Name': ['Alice', 'Bob', 'Charlie', 'David'],
    'Age': [25, 30, 35, 40],
    'City': ['New York', 'Los Angeles', 'Chicago', 'Houston']
}
df = pd.DataFrame(data)
```

#### **查看dataframe的描述信息**

```python
# 查看dataframe的描述信息
df.describe()
```

<img src="./numpy库.assets/image-20250716211540309.png" alt="image-20250716211540309" style="zoom:67%;" />

#### **按标签排序**

```py
# 按年龄降序排列
df_sorted = df.sort_values(by='Age', ascending=False)
print(df_sorted)
```

<img src="./numpy库.assets/image-20250716211517249.png" alt="image-20250716211517249" style="zoom: 80%;" />

#### **计算分组统计**

```python
# 计算分组统计（按城市分组，计算每组平均年龄）
df.groupby('City')['Age'].mean()
```

<img src="./numpy库.assets/image-20250716211611181.png" alt="image-20250716211611181" style="zoom:80%;" />

#### **填充缺失值**

```python
# 填充缺失值
df['Age'] = df['Age'].fillna(30)
```



### 5.Pandas CSV文件操作

#### **导出为csv**

```py
import pandas as pd

# 假设 df 是一个已有的 DataFrame
df.to_csv('output.csv', index=False, header=True, columns=['A', 'B'])
```

| **参数**         | **说明**                                                     | **默认值** |
| :--------------- | :----------------------------------------------------------- | :--------- |
| `path_or_buffer` | CSV 文件的路径或文件对象（支持文件路径、文件对象）           | 必需参数   |
| `sep`            | 定义字段分隔符，默认是逗号（`,`），可以改为其他字符，如制表符（`\t`） | `','`      |
| `index`          | 是否写入行索引，默认 `True` 表示写入索引                     | `True`     |
| `columns`        | 指定写入的列，可以是列的名称列表                             | `None`     |
| `header`         | 是否写入列名，默认 `True` 表示写入列名，设置为 `False` 表示不写列名 | `True`     |
| `mode`           | 写入文件的模式，默认是 `w`（写模式），可以设置为 `a`（追加模式） | `'w'`      |

```python
nme = ["Google", "Runoob", "Taobao", "Wiki"]
st = ["www.google.com", "www.runoob.com", "www.taobao.com", "www.wikipedia.org"]
ag = [90, 40, 80, 98]
dict = {'name': nme, 'site': st, 'age': ag}
df = pd.DataFrame(dict)
# 写入到csv文件中
df.to_csv('site.csv')	# 写入行索引，写入列名
```

```python
# 追加写入
df2 = pd.DataFrame({'name':['ccc'], 'site': ['www.ccc.com'], 'age': [20]})
df2.to_csv('site.csv', mode='a', columns=['name', 'site', 'age'], header=False, index=False)
```

`site.csv`

<img src="./numpy库.assets/image-20250718210200848.png" alt="image-20250718210200848" style="zoom:80%;" />

#### 读取csv文件

```python
df = pd.read_csv('nba.csv')
# 输出全部数据
print(df.to_string())
# 输出前5行和后5行
print(df)
```

| **参数**             | **说明**                                                     | **默认值** |
| :------------------- | :----------------------------------------------------------- | :--------- |
| `filepath_or_buffer` | CSV 文件的路径或文件对象（支持 URL、文件路径、文件对象等）   | 必需参数   |
| `sep`                | 定义字段分隔符，默认是逗号（`,`），可以改为其他字符，如制表符（`\t`） | `','`      |
| `header`             | 指定行号作为列标题，默认为 0（表示第一行），或者设置为 `None` 没有标题 | `0`        |
| `names`              | 自定义列名，传入列名列表                                     | `None`     |
| `index_col`          | 用作行索引的列的列号或列名                                   | `None`     |
| `usecols`            | 读取指定的列，可以是列的名称或列的索引                       | `None`     |
| `dtype`              | 强制将列转换为指定的数据类型                                 | `None`     |
| `skiprows`           | 跳过文件开头的指定行数，或者传入一个行号的列表               | `None`     |
| `nrows`              | 读取前 N 行数据                                              | `None`     |
| `na_values`          | 指定哪些值应视为缺失值（NaN）                                | `None`     |
| `skipfooter`         | 跳过文件结尾的指定行数                                       | `0`        |



```py
# 读取指定的列
df = pd.read_csv('nba.csv', usecols=['Name','Team'])
```

```py
# 读取前N行数据
df = pd.read_csv('nba.csv', nrows=6)
```

```python
# 跳过前N行数据
df = pd.read_csv('nba.csv', skiprows=10)
# 跳过指定的行
df = pd.read_csv('nba.csv', skiprows=[1,2,5,10])
```

```python
# 跳过文件结尾的指定行数
df = pd.read_csv('nba.csv', skipfooter=10)
```

