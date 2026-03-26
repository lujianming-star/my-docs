创建脚本文件，在**命令行窗口输入该文件名**即可运行该脚本

**注释以%开头**

小技巧

**TAB**键补全命令，

**ESC**键删除命令行，

**ctrl+c**强行终止程序运行

**clc**可清除命令行窗口，

**clear**可清除变量

`help 函数名`		查找函数解释

`doc 函数名`			打开参考文档

语句不加分号; 时会自动显示数值。

matlab创建变量时无需事先声明，直接赋值即可，数值的形式都是矩阵和向量

## 一、数值数据类型

```matlab
% 求x的类型
xtype = class(x)
```

| [`double`](https://ww2.mathworks.cn/help/matlab/ref/double.html) | 双精度数组          |
| ------------------------------------------------------------ | ------------------- |
| [`single`](https://ww2.mathworks.cn/help/matlab/ref/single.html) | 单精度数组          |
| [`int8`](https://ww2.mathworks.cn/help/matlab/ref/int8.html) | 8 位有符号整数数组  |
| [`int16`](https://ww2.mathworks.cn/help/matlab/ref/int16.html) | 16 位有符号整数数组 |
| [`int32`](https://ww2.mathworks.cn/help/matlab/ref/int32.html) | 32 位有符号整数数组 |
| [`int64`](https://ww2.mathworks.cn/help/matlab/ref/int64.html) | 64 位有符号整数数组 |
| [`uint8`](https://ww2.mathworks.cn/help/matlab/ref/uint8.html) | 8 位无符号整数数组  |
| [`uint16`](https://ww2.mathworks.cn/help/matlab/ref/uint16.html) | 16 位无符号整数数组 |
| [`uint32`](https://ww2.mathworks.cn/help/matlab/ref/uint32.html) | 32 位无符号整数数组 |
| [`uint64`](https://ww2.mathworks.cn/help/matlab/ref/uint64.html) | 64 位无符号整数数组 |

④format命令变输出格式：format 格式符

```
% 查找A中是否含有NaN
TF = anynan(A)	%返回1或0
TF = isynan(A)	% 返回1或0的数组
```



#### 元胞数组

一个元胞里可以包含任何的数据类型

```matlab
c = {42,rand(5),"abcd"}
c = { }		%创建1个空的元胞数组
C = cell(n) 	% 返回由空矩阵构成的 n×n 元胞数组。
C = cell(2,3) 	% 返回一个 2×3 元胞数组。
C = cell(size(A))	%返回1个与A一样大小的元胞数组
```

```matlab
% 访问元胞数组
C{2}	%得到的是rand(5)矩阵
% 按索引来扩展元胞
C{2,:} = {'2017-08-17',[58 69 79]};
```

#### 表格

##### 1、创建表格

(1) 按给定变量创建

```matlab
T = table(var1,...,varN) 
% 根据输入变量 var1,...,varN 创建表。变量的大小和数据类型可以不同，但所有变量的行数必须相同。
table([1:4]',ones(4,3,2),eye(4,2))	%4行，3个变量(列)
ans =
  4×3 table
    Var1        Var2         Var3 
    ____    ____________    ______

     1      1×3×2 double    1    0
     2      1×3×2 double    0    1
     3      1×3×2 double    0    0
     4      1×3×2 double    0    0
```

（2）按预分配表的大小创建

```matlab
 T = table('Size',sz,'VariableTypes',varTypes)
 % 50行，3个变量，数据类型分别是string,double,datetime
 T = table('Size',[50 3],'VariableTypes',{'string','double','datetime'})
```

(3) 按键-值方式创建

```matlab
var1 = [1:4]';
var2 = [1:4]';
% 两个变量，变量名分别是Latitude, Longitude
T = table(var1,var2,'VariableNames',["Latitude","Longitude"]) 
```

```matlab
% 指定列名称，行名称
Age = [1:4]';
Height = [1:4]';
Weight = [1:4]';
LastName = ["line1", "line2", "line3", "line4"];
T = table(Age,Height,Weight,'RowNames',LastName)
% 或者行名在前
T = table(LastName,Age,Height,Weight)
```

```matlab
% 或者
T = table(var1, var2, var3,...
          'VariableNames',{'Gender','Age','Vote'},...
          'RowNames',{'NY';'CA';'MA'})
```

##### 2、访问

(1) 访问某个变量

```matlab
T.Var1
%例：	T.Weight
% 或 T(:,i)

% 获取所有变量名
T.Properties.VariableNames
% 访问第一个变量名
T.Properties.VariableNames(1)
```

（2）访问某行

```matlab
% 按行名称访问
T('line1',:)
%或 T(i,:)
T(["Age","Weight"],:)
head(T,5)	%获取前5行

% 获取所有行名称
T.Row
% 获取1到5行名称
T.Row(1:5)
% 为表格添加行属性
T.Properties.RowNames = string(LastName);
```

```matlab
% 访问某个元素
T('line1','Weight');
% 或 T(1,2);
```

```matlab
% 修改某个值
T.Age(1) = 53;
```

```matlab
% 添加一个新变量
T.BMI = (T.Weight*0.453592)./(T.Height*0.0254).^2
```



## **二、矩阵**

####  1、矩阵创建

矩阵第一维是列，第二维是行

```matlab
a = [1 2 3 4]	%行向量
A=[a,b;c,d]   %矩阵,两行两列
A = []		%空矩阵

a = e1:e2:e3   % 行向量,e1为初始值，e2为步长，e3为终止值
c = linspace(a,b,n)  %n为元素总数,生成>=a,<=b的n个元素的行向量

c = [3+4i, 4+3j; -i, 10j]	%复数矩阵
```



**特殊矩阵**

```matlab
z = zeros(5,1)		%产生5x1的零矩阵
z = ones(3,2)	%产生3x2的幺矩阵
z = eye(3,2)	%产生3x2的单位矩阵

z = rand()			% 产生（0，1）开区间均匀分布的随机矩阵，
z = randn()		% 产生均值为0，方差为1的标准正态分布随机矩阵,
r = a + (b-a).*rand(N,1) 	% 生成区间 (a,b) 内的 N 个随机数
r = randi([10 50],1,5)		%生成在 10 和 50 之间均匀分布的 5 个随机整数。

% 括号内有三种情况：
n  :n阶矩阵，
m,n :mxn阶矩阵，
size(A): 与A同型的矩阵
```

#### 2、矩阵索引

注意：**矩阵下标从1开始**

```matlab
A(3,2)	% 代表矩阵A第三行，第二列的元素。

A(i,:)  	% 表示第i行的全部元素
A(:,i)  	% 表示第i列的全部元素

A(3:6,1:2)		%表示第3到6行且在第1到2列的所有元素，

A(1:3,[1 4])	%表示第一到第三行，第一和第四列的所有，中括号内有无逗号都可以，

A(end,:)		% 表示引用A最后一行的元素

A([2,3],:)=[]  	% 表示删除第2和第三行的元素

B = reshape(A,m,n)  % 改变矩阵的形状, 将A矩阵排列成m行，n列的矩阵

B = A(:) 		% 将每一列的元素堆叠成一个列向量
B = A(:)'		% 将每一列的元素堆叠成一个行向量
```

```matlab
A = [1,2,3;4,5,6];	% size(A)=2x3
A(3,:)=[6,7,8];		% 按索引添加一行元素
```

```matlab
head(A,k)		% 获取矩阵/表A的前k行
tail(A,k) 		%显示 A 的最后 k 行
```

```matlab
% 将线性索引转化为下标
% 找到A中第14个元素的下标
A = rand(3,4,2);
[row,col,page] = ind2sub(size(A),14)
row = 2
col = 1
page = 2
% 将下标转换为线性索引
ind = sub2ind(sz,row,col) 
```

**逻辑索引**

```matlab
% 示例矩阵 A
A = [0.1 0.4 0.2;
     0.6 0.8 0.3;
     0.5 0.2 0.7];

% 创建逻辑索引，找出小于0.3的元素
idx = A < 0.3;
idx =
  3×3 logical 数组
   1   0   1
   0   0   0
   0   1   0

% 将满足条件的元素设置为0
A(idx) = 0;
```

####  3、矩阵运算

```matlab
a + 10		% 矩阵的每个元素+10
sin(a)		% 矩阵的每个元素计算sin
C = A*B		% 两个矩阵相乘
C = A.*B	% 两个矩阵的元素各自相乘
C = A.*3, C = A*3	% 每个元素乘3
C = A./3, C = A/3	% 每个元素除以3
C = A.^2	% 每个元素乘2次方
```

**矩阵求值**

```matlab
rank(A)		%求矩阵的秩 
trace(A)	%矩阵求迹
det(A)		%求矩阵的行列式的值
length()	%可统计一个向量中元素的个数，对于矩阵，则计算最大维度
ndims(A)	%获取A的维数，对于4x3矩阵，维数是2
numel(A)	%计算A的元素个数
```

```matlab
% 求矩阵的维度
sz = size(A)
szdim = size(A,dim)		%获取第dim维的大小
A = rand(2,3);	
[numRows,numCols] = size(A)		%获取行数和列数
```

| `isscalar` | 判断输入是否为标量   |
| ---------- | -------------------- |
| `isvector` | 判断输入是否为向量   |
| `ismatrix` | 判断输入是否为矩阵   |
| `isrow`    | 判断输入是否为行向量 |
| `iscolumn` | 判断输入是否为列向量 |
| `isempty`  | 确定数组是否为空     |

返回1或0

**判断矩阵是否按顺序排列 issorted**

```matlab
TF = issorted(A)
TF = issorted(A,dim)
%若A为向量，则判断是否为升序排列，若A为矩阵，则判断A的每一列是否按升序排列

A = magic(5)	%A为5x5矩阵
issorted(A,2,'descend')		%判断A的每一行是否按降序排列
B = sort(A,2,'descend')		%将A的每一行都按降序排列，得到B
```

```matlab
TF = issortedrows(A,column)
% 判断A的第3列是否按升序排列
TF = issortedrows(A,3)
% 判断表格A的'Age'列是否按降序排列
TF = issortedrows(tblA,'Age','descend')
% 同时判断两列
TF = issortedrows(tblA,{'Age','Weight'},{'ascend','descend'})
```



####  4、矩阵变换

##### 构造矩阵

```matlab
A'			%矩阵转置

diag(A)		% 提取对角线元素，形成列向量
diag(A,k)		% 提取第k条对角线的元素，形成列向量
D = diag(v) 	% 返回包含主对角线上向量 v 的元素的对角矩阵。

triu(A)		%构造上三角矩阵
tril(A)		%下三角矩阵

inv(A)  		%矩阵求逆 
```

##### 初等变换

```matlab
A(:,[1 2]) = A(:,[2 1]);	% 交换A的1，2两列
A(1,:) = 3*A(1,:);			% A的第1行乘3
A(2,:) = A(2,:) + A(1,:);	% A的第1行加到第2行
```

##### **矩阵连接**

```matlab
>> A = [a,a]		%横向连接
A =

     1     1     1     1     1     1
     2     2     2     2     2     2
     3     3     3     3     3     3

>> B = [a;a]		%纵向连接
B =

     1     1     1
     2     2     2
     3     3     3
     1     1     1
     2     2     2
     3     3     3
C = cat(dim,A1,A2,…,An)  %沿维度 dim 串联 A1、A2、…、An。
%dim=0，横向连接，dim=1，纵向连接
% 创建一个 3x2x2 的三维矩阵,即两个3x2的矩阵
A = cat(3, [1, 2; 3,4 ; 5,6], [7,8;9,10;11,12]);
```

##### **重复数组元素副本**

```matlab
u = repelem(v,n)
B = repelem(A,r1,...,rN)
% v是一个标量或向量,n是v中每个元素的重复次数
%如果 n 是一个标量，则 v 的每个元素都重复 n 次。u 的长度为 length(v)*n。
%如果 n 为向量，则它必须与 v 具有相同的长度。n 的每个元素指定重复 v 对应元素的次数。
v = [1 2 3 4];
u = repelem(v,3)	%将v重复3次
u =
    1     1     1     2     2     2     3     3     3     4     4     4
```

```matlab
% 重复数组副本
B = repmat(A,n)		%将矩阵A重复n次
>> A = [1,2,3];		% size(A) = 1x3
>> B = repmat(A,2)	% size(B) = size(A)*n = 2x6
% 相当于 B = repmat(A,2,2)，将矩阵A重复到2x2的块当中
B =
     1     2     3     1     2     3
     1     2     3     1     2     3
```

```matlab
>> a = [1,2,3,4];
>> b=[];
>> for i=1:4		%将a纵向复制4次，赋给b
	b = [b;a];
   end
```

##### **调整大小**

```matlab
% 置换数组维度
% 创建一个 3×4×2 数组，交换第一个维度和第三个维度，从而得到 2×4×3 数组。
A = rand(3,4,2)
B = permute(A,[3 2 1])
A = [1,2,3;4,5,6];
% 置换A的行和列，相当于转置
B = permute(A,[2,1]);	
```

```matlab
% 移动数组维度
B = shiftdim(A) 	% 返回数组，其元素与 A 相同，但删除了长度为 1 的头部维度。
[B,m] = shiftdim(A) 	% 还返回删除的长度为 1 的维度的数量。
A = rand(1,1,3);
[B,nshifts] = shiftdim(A);	% B变为1x3维度
```

```matlab
% 删除长度为1的维度
B = squeeze(A)
% A 是 3×1×2 数组，则 squeeze(A) 返回 3×2 矩阵
```

```matlab
% 调整大小
B = reshape(A,sz)
A = 1:10;
B = reshape(A,[5,2])	%将A调整成5x2，按竖向顺序排列
B = 5×2
     1     6
     2     7
     3     8
     4     9
     5    10
A = magic(4)
B = reshape(A,[],2)		% 使用[]自动计算该维度
```

##### 排序

```matlab
B = sort(A)
% 若A是向量，则按升序排列
% 若A是矩阵，则矩阵的每一列按升序排
B = sort(A,dim)
% 根据dim维排列
B = sort(A,2)	% 对每一行升序排列，
A(1,:) = sort(A(1,:))	% 将A的第一行按升序排
% 按降序排，加上参数'descend'
% 对字符串矩阵，也可以使用soft排序
```

```matlab
% 将两个有对应关系的向量进行排序
X = [3 6 4 2 1 5];
Y = ["yellow" "purple" "green" "orange" "red" "blue"];
[Xsorted,I] = sort(X)	% Xsorted是排序后的向量，I是索引向量
Ysorted = Y(I)			% 使用索引向量对Y进行排序
Ys = 
  1×6 string 数组
    "red"    "orange"    "yellow"    "green"    "blue"    "purple"
Xs =
     1     2     3     4     5     6
```

```matlab
% A排成一列，再排序
B = sort(A(:))
```

```matlab
% 对复数进行排序
A = [1+2i 3+1i 1i 0 -1i];
% 按实部大小排序，不加参数时，默认按幅值大小
B = sort(A,'ComparisonMethod','real')
```

```matlab
% 根据A的第一列的元素，对所在的行进行排序
B = sortrows(A)
% 基于第2列中的值对 A 的行排序
B = sortrows(A,2)

% 按 Height 以升序对表行排序，然后按 Weight 以降序排序。
tblB = sortrows(tblA,{'Height','Weight'},{'ascend','descend'})
```

##### 反转顺序

```matlab
% 如果 A 为向量，flip(A) 将沿向量的长度方向反转元素顺序
B = flip(A)
%如果 A 为矩阵，flip(A,1) 将反转每一列中的元素，flip(A,2) 将反转每一行中的元素
B = flip(A,dim)
A = diag([100 200 300])
A = 3×3
   100     0     0
     0   200     0
     0     0   300
B = flip(A)		% 对每一列翻转
B = 3×3
     0     0   300
     0   200     0
   100     0     0
```

##### 循环移位

```matlab
% 循环将 A 中的元素平移 K 个位置。
Y = circshift(A,K) 
% 循环将 A 中的值沿维度 dim 平移 K 个位置。输入 K 和 dim 必须为标量。
Y = circshift(A,K,dim) 
```



#### 5、创建网格

**行向量 linspace**

```matlab
c = linspace(a,b,n)  %n为元素总数,生成>=a,<=b的n个元素的行向量
```

```matlab
y = logspace(a,b)
% 创建一个由区间 [10^1,10^5] 内的 50 个对数间距点组成的向量。
y = logspace(1,5);
% 创建一个由区间 [10^1,10^5] 内的 7 个对数间距点组成的向量。
y1 = logspace(1,5,7)
```



**网格矩阵 meshgrid**

通常运用于绘制二元函数图像

```matlab
[X,Y]=meshgrid(x,y)
% x,y为向量（事先要赋值），X,Y为存储网格点坐标的矩阵
% 表示的网格有 length(y) 个行和 length(x) 个列。
[X,Y] = meshgrid(x) 
% 与 [X,Y] = meshgrid(x,x) 相同，并返回网格大小为 length(x)×length(x) 的方形网格坐标
```

```matlab
%例如
x = 1:3;
y = 1:5;
[X,Y] = meshgrid(x,y)
```

```matlab
X = 5×3					%每一行是 x 的一个副本；	
     1     2     3
     1     2     3
     1     2     3
     1     2     3
     1     2     3
Y = 5×3					%每一列是 y 的一个副本
     1     1     1
     2     2     2
     3     3     3
     4     4     4
     5     5     5
```

```matlab
% 在二维网格上计算表达式 x^2 + y^2
X.^2 + Y.^2
ans = 5×3
     2     5    10
     5     8    13
    10    13    18
    17    20    25
    26    29    34
```

**绘制曲面图**

```matlab
x = -2:0.25:2;	%x坐标取值范围
y = x;
[X,Y] = meshgrid(x);
%在二维网格上计算并绘制函数f(x,y) = x*exp(-x^2 + -y^2) 
F = X.*exp(-X.^2-Y.^2);
surf(X,Y,F)
```

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241113112625980.png" alt="image-20241113112625980" style="zoom:50%;" />

```matlab
mesh(x,y,z,c)
% x,y是网格坐标矩阵，z是网格点上的高度，c用于指定在不同高度上的颜色  带等高线meshc()  带底座meshz()
```

```matlab
%创建2维网格的另一种方式
[X,Y] = ndgrid(1:2:19,2:2:12)
% 创建n维网格
[X1,X2,...,Xn] = ndgrid(x1,x2,...,xn)
```



## **三、数学函数**

[初等数学 - MATLAB & Simulink - MathWorks 中国](https://ww2.mathworks.cn/help/matlab/elementary-math.html?s_tid=CRUX_lftnav)

输入参数是矩阵时，输出参数也是矩阵

```matlab
exp() 	% 函数求自然指数

sind() 	%三角函数，以角度为单位的写法（加上d）：

abs()：	% 求绝对值，复数的模，字符串的ascll码

log(x) 		% 以自然数为底数的对数函数ln x

% 取整函数：fix,floor,ceil,round
round()		%四舍五入取整。
ceil()		%大于等于取整。
fix()		%舍小数取整

%取余函数：rem或mod(被除数,除数)，
mod(5,3)
ans = 
	2

%判断素数的函数:	
isprime()	%若为素数，结果为1，否则为0

find()	%函数，列举出相应元素的序号，查找括号内指定条件的元素

sqrt()		%求平方根
real(x)		% 求实部
imag(x)		% 求虚部
abs(x)		% 求幅度
angle(x)*(180/pi)	% 求相位

% 预定义变量：ans,i,j,pi,NaN
```

#####  求和

```matlab
S = sum(A)
%若A为向量，则求所有元素的和
%若A为矩阵，则返回一个行向量，代表每列元素的和
S = sum(A,"all") 	%求A中所有元素的和
S = sum(A,2)	% 返回一个列向量，按行求和
S = sum(A,"omitnan")	% 忽略NaN值求和

A = ones(4,3,2);
S1 = sum(A,[1 2])	%对3维数组的每一页进行求和
```

**乘积**

```matlab
% 矩阵A每一列元素的乘积
B = prod(A)
% 矩阵A每一行元素的乘积
B = prod(A,dim)
```



## **四、运算符和基本运算**

1、算术运算

```
double(x) 	% 将字符串转化为矩阵
```

2、关系运算

```matlab
==等于，~=不等于

% 判断矩阵的对应元素是否相等
A == B
% 返回一个逻辑矩阵，值为1代表对应元素相等
```

```matlab
% 判断两个矩阵是否相等，若有NaN，视作不等
tf = isequal(A,B)
% 若有NaN，视作相等
tf = isequaln(A,B)
```

3、逻辑运算 

```
&&与  ||或  ~非 
```

4、三位数求每一位

```
个位：rem(x,10)  十位rem(fix(x/10),10)  百位fix(x/100)
```





## **五、字符串型数据**

#### 1、字符串定义

```matlab
a = 'HUST';		%字符char型
a(1:3)       %结果为HUS，每个字符代表行向量中的元素
a = "Hello,world";	%字符串string型
```

```matlab
%要将数组添加到字符串的末尾
f = 71;
c = (f-32)/1.8;
tempText = "Temperature is " + c + "C"
tempText = 
"Temperature is 21.6667C"
```

#### 2、字符串函数

```matlab
%求字符串的长度
A = ["a","bb","ccc"; "dddd","eeeeee","fffffff"]
A = 
  2×3 string array
    "a"       "bb"        "ccc"    
    "dddd"    "eeeeee"    "fffffff"
strlength(A)
ans =

     1     2     3
     4     6     7
```

**字符串比较函数**

```matlab
%字符串比较函数
strcmp(字符串1，字符串2)		%判断是否相等
strncmp(字符串1，字符串2，n)	%比较字符串前n个字符是否相等

strcmpi（字符串1，字符串2）		%在忽略大小写的前提下比较字符是否相等
strncmpi(字符串1，字符串2，n)		%在忽略大小写的前提下比较字符串前n个字符是否相等，相等返回1，不等返回0
```

**查找字符串**

```matlab
%查找字符串 findstr,返回短字符串在长字符串中的开始位置，
s1 = 'adsaf'
findstr(s1,'ab')
ans =
     1
```

```matlab
%strrep(字符1，字符2，字符3)将字符1中所有子字符串s2替换为字符串s3
strrep(a,'l','p')
```

**两个字符串连接**

```matlab
seq2 = ['abc','ATTAGAAACC']		%两个字符串连接
seq2 =
    'abcATTAGAAACC'
```

```matlab
num2str( )	%将一个数转化为字符串，
int2str( )		%将一个整数转化为字符串，
pause（延迟秒数）%程序的暂停
lower()	%函数可将大写字母转为小写字母，
upper（）%函数可将小写转大写
```

## 六、脚本与函数

#### 1、新建脚本

`edit myscript`

**运行脚本**

```
>> myscript
```

#### 2、函数定义

```matlab
funcition [out1,out2] = Myfun(int1,int2) 
	函数体;
end 
%建立函数文件，当输出形参有多个时，应用[]括起来，形成输出矩阵。
%函数定义要在编辑器中完成，函数文件名最好与函数名一致
```

```matlab
% 有输入参数但没有返回值
function myfun1(inputArg1)
    disp(inputArg1);
end

% 有返回值但没有输入参数
function out = myfun1()
    out = [1 2 3];
    disp(out);
end

% 既没有返回值也没有输入
function myfun1()
    disp("void");
end
```



```matlab
% 在函数体内使用global定义或调用全局变量
global x	
```



#### 3、函数调用  

```matlab
[输出实参]=函数名（输入实参表）
%如果存在多个输出参量，请将其括在方括号中：
[a,b] = bounds(A,B)
```

**另一种定义形式：**

```
函数句柄变量 = @（输入参数） 函数表达式。
例，f = @(x) x*x+2*x+1

函数句柄变量 = @函数名。
```

#### 4、输入输出函数

```matlab
x = input('提示信息')  		% 数据输入

txt = input('提示信息',"s");  %若有参数s，则输入的数据被当作字符串。

disp("hello world")  	%数据输出
```

```matlab
fprintf()   %函数格式化输出数据`
fprintf(format,data)
```



#### 5、文件、变量保存

```matlab
whos		%查看工作的内容
whos a		%查看变量a
save myfile.mat		%将工作区变量保存在mat文件
save("output.mat", 'var1');		% 保存指定变量
load myfile.mat		%将mat文件的数据加载到工作区
```

 

##  七、流程控制

##### 条件语句

```matlab
num = randi(100)
if num < 34
   sz = 'low'
elseif num < 67
   sz = 'medium'
else
   sz = 'high'
end    
```

#####  switch语句

```matlab
switch choice
    case 1
        disp('Vote for no. 1')
    case 2
        disp('Vote for no. 2')
    otherwise
        disp('Abstain')
end
```

如果case中有多个结果，则要用大括号，若表示单元矩阵（即一个范围），则要使用num2cell(a：b)函数

##### 循环

```matlab
for n = 1：1：10		%或者 for n = 1:10  默认步进为1
	 循环体语句；
end
```

将行向量逐个赋值给变量（矩阵），结束后变量的值为最后的。

```matlab
n = 10;
f = n;
while n > 1
    n = n-1;
    f = f*n;
end
```

```matlab
break
continue
```



## 八、绘图

#### 1、二维曲线

```matlab
x = linspace(0,2*pi);
y = sin(x);
plot(x,y)`  

% 建立二维函数曲线，plot(x)以x的下标作为横坐标，x的值作为纵坐标，当x是复数时，分别以实部虚部为横纵坐标绘制曲线
```

```matlab
stem(n,y)
% 绘制离散点曲线
```

```matlab
complex(x,y) 
% 函数可直接建立复数向量，当x,y是同型矩阵，则以它们的列数为曲线条数绘制曲线
```

```matlab
plot（x1,y1,x2,y2……）`
% 多组曲线绘制, 这里的x1,y1是同型矩阵
```

#### 2、绘图选项

含选项的函数（**线型，颜色，数据点标记**）

`plot(x,  y, ‘r--’, x,  y,  ‘bo’)` 

**线型**：‘-’实线  ‘：’虚线  ‘-.’点画线  ‘--’双画线

**颜色**：‘r’红色，‘g’绿色，‘b’蓝色，‘k’黑色

**数据点标记**：‘*’  ‘o’  ‘s’方块  ‘p’五角星  ‘^’上三角

**线宽：**  'linewidth',1.5

`grid on`   画网格   

`box off`  坐标不加边框

`hold on`  在原图基础上继续作图，(不使用hold on，会自动清空原来的图再画)

`figure(1)  figure(2)`  创建图像窗口

```matlab
x = linspace(0,2*pi);
y = sin(x);
figure
plot(x,y)

hold on

y2 = cos(x);
plot(x,y2,":")
legend("sin","cos")

hold off
```

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241111193319367.png" alt="image-20241111193319367" style="zoom:67%;" />

#### 3、图形标注

```matlab
title('图形标题')

title('标题','属性名','属性值')  

% 属性名有Color ,Fonsize字号  

xlabel('x轴说明')  ylabel('y轴说明')` 

text(x,y,'图形说明')  %在某个点（x,y）处标注 。

legend('图例1' '图例2'，pos) 

%为不同曲线进行标注，后边两个参数可定下图例的位置 pos的值为0自动寻找最佳位置，为1右上角，为2左上角，为3左下角，为4右下角，为-1在图像右边
```

```matlab
% 设置x轴和y轴的范围
xlim([0 10]); % 设置x轴范围为0到10
ylim([-1 1]); % 设置y轴范围为-1到1

% 设置x轴和y轴的刻度
xticks(0:2:10); % 设置x轴刻度为0, 2, 4, 6, 8, 10
yticks(-1:0.5:1); % 设置y轴刻度为-1, -0.5, 0, 0.5, 1
```



```matlab
subplot（m,n,p）
% 对多个图形进行排列，m×n表格 p表示对应图形的位置
```

```
% 保存图形为 PNG 格式
saveas(gcf, 'myplot.png');  % gcf 表示当前图形窗口
```



#### 4、其他图形

**散点图**

```matlab
scatter(x,y,选项,‘filled’)  
% x,y是横纵坐标值，有’filled‘代表数据点是实心的
```

**极坐标图**

```matlab
polar(极角，极径) 

% 极径就是方程表达式 极角是一个弧度角范围数组
```

**柱状图**

```matlab
bar(x,y,style)  
%style分为‘grouped’簇状分组 ‘stacked’堆积分组

%注意：x的长度要与y的行数相同，bar()绘制竖状，barh()绘制横状
```

**直方图**

```matlab
hist（y,x）  
% y是数据，x如果是标量，则划分为x个区间，x如果是向量，则向量中的元素是区间的中心点 hist(y)  等分划分
```

**扇形图**

```matlab
pie(x,explode)

% x为统计数据，根据x向量中某个数的占比绘制扇形，explode是与x同等大小的向量，格式为【0，1，0，0】作用是将某块（逆时针第二块）扇形分离，省略时图形为一个整体，
```

compass()罗盘图  

feather()羽毛图  

quiver(x,y,u,v)箭头图，(x,y)指定矢量起点，（u,v）指定矢量终点

#### 5、3维曲线

```matlab
plot3(x,y,z)   

% x,y,z为三个长度相等的向量

% 含多组输入参数plot3(x1,y1,z1,……xn,yn,zn)

axis([a,b,c,d,e,f])  % a,b为x轴范围，c,d为y轴，e,f为z轴

fplot3(funx,funy,funz,tlims)	%可绘制参数方程，tlims是参数范围
```

**三维曲面图** 

```matlab
surf(x,y,z)		% 三维曲面图 
[X,Y] = meshgrid(1:0.5:10,1:20);
Z = sin(X) + cos(Y);
surf(X,Y,Z)
```

*x* 坐标，指定为大小与 `Z` 相同的矩阵或长度为 `n` 的向量

*y* 坐标，指定为大小与 `Z` 相同的矩阵或长度为 `m` 的向量

其中 `[m,n] = size(Z)`

果未指定 `X` 和 `Y` 的值，`surf` 将使用向量 `(1:n)` 和 `(1:m)`

```matlab
sphere()	% 绘制三维球面
[x,y,z] = sphere(n)		% n是平滑程度
```

```matlab
cylinder()			绘制三维柱面  
[x,y,z]=cylinder(r,n)
%r是各个等间隔高度的半径，n是间隔点，r可以是向量，也可以是标量
```



 

## 九、数据分析

```matlab
diff(x,y)		%可对函数进行求导

max()，%若参数为矩阵，max(A)求的是每一列的最大元素，

max(max(A))	%求的是矩阵的最大元素，min（）函数类似

mean()    %平均值

median()  %求中值

sum()   %求和

prod()  %求积  

cumsum()   %累加

cumprod()  %累积

std()   % 标准差

corrcoef(x,y)   %相关系数  x,y为两个向量  
corrcoef(A)    %A为矩阵，将计算A中列与列的相关系数
```

 

## 十、多项式计算

#### 1、多项式的表示

```
多项式系数向量 [an,an-1……a1,a0] 

次数从高到低，缺失的幂项用0表示
```



#### 2、四则运算

(两个多项式长度应相同，除法则不用)：

```
乘法conv(p1,p2)  p1,p2是两个多项式系数向量。

除法[Q,r]=deconv(p1,p2) Q是商向量，r是余数向量，

即 p1=conv(Q,p2)+r
```



#### 3、多项式求导

```
polyder(p)  	求p的导函数，

polyder(p,q) 	求p,q乘积的导函数

[p,q]=polyder(P,Q) 求P/Q的导函数，导函数的分子存入p，分母存入q

polyval(p,x)  代数多项式求值p 为系数向量，x为自变量（可以是标量，向量，矩阵）

polyvalm(p,x)   矩阵多项式求值，x为自变量（方阵）

roots(p)  多项式求根，若已知根，可用p=poly(x) 反过来求系数向量。
```

通常结合求导polyder和求根roots来求极值点，再结合polyval求极值

数据插值(函数逼近，线性回归方程)

```
y1=interp1(x,y,x1,‘method’)
```

 x,y是已知向量,x1表示要插值的点，y1是插值结果，method是插值的计算方法

①linear线性插值②nearest最近点插值③pchip埃尔米特插值④spline样条插值

二位插值

z=interp2(x,y,z,x1,y1,method)  曲线为三维

数据分析与多项式计算

曲线拟合

[p,s,mu]=polyfit（x,y,m）建立多项式函数来拟合，

p是系数向量，s是误差数据，mu是标准差和平均值，m是多项式的次数，s,mu两个参数不必须



## 十一、方程组求解

线性方程组

高斯消元法→列主元消去法

左除：Ax=b  x=A\b

矩阵分解法（运算速度快）LU分解：将n阶方阵转换为上三角乘下三角

[L,U]=lu(A)

x=U\(L\b)

非线性方程求解

1、迭代法fzero()求单变量方程x=fzero(filename,x0)  filename是函数表达式,x0是初始值

非线性方程组x=fsolve(filename,x0,选项)，f=@(x) 表达式可以是x向量中的元素

x0也是对应元素x(1),x(2)等的初值向量

函数极值

最小值[xmin,fmin]=fminbnd(filename,x1,x2,选项) 其中x1,x2是区间边界

[xmin,fmin]=fminbnd(filename,x0,选项) x0是初值

有约束条件求最值

[xmin,fmin]=fmincon(filename,x0,线性不等式约束，线性等式约束，x下界，上界，定义非线性约束的函数)  若某个约束不存在，则用空矩阵[]表示（除了上下界，每个约束需要两个矩阵），约束可以用线性不等式组或方程组（矩阵）的形式定义,求最小值时默认所有不等式约束都是小于号（注意变号）



## 十二、微积分

#### 1、数值常微分方程  

统一命名格式`odennxx()`   nn代表阶数，xx用于标注

`[t,y]=solver(filename,taspan,y0,选项)`  

filename是定义f(t,y)的函数名，该函数必须返回一个列向量，

tspan形式为[t0,tf]表示求解区间，y0是初始状态向量，

如果是2阶，则要降阶，形成两个一阶方程，可以用矩阵相乘的办法表示

在一个语句前后分别使用tic;和toc；可记录语句执行时间

#### 2、符号对象

eval()   将符号对象转化为数值

```matlab
a=sym(A)	
% A可以是一个数，变量，矩阵，如果是变量要加单引号

syms 符号变量名1，2……  	
% 定义多个符号变量
syms x

f = x^2 + 2*x + 1;  % 定义符号表达式
f_sub = subs(f, x, 5);  % 将x赋值为5
```

```matlab
coeeffs(f,x)
% 将符号表达式f中x的系数提取
```

```matlab
% 符号函数极限
limit(f,x,a)	% f为函数（不是函数句柄）,x为自变量，在a点的极限
```



```matlab
% 导数
diff(f,x,n)
% n表示阶数，也可以用于求偏导数
```

```matlab
% 符号积分  
int(f,x)	% f为被积函数，x为积分变量  

% 定积分要指定范围 
int(f,x,a,b)
```



#### 3、级数

级数求和 

`symsum(s,v,n,m)`   s是级数通项，v是求和变量，n和m是求和变量的初末值，即取值范围

泰勒级数  将函数展开成幂级数  

`taylor(f,v,a,name,value)` 

f为函数，v为变量,a是展开点,name可以是展开阶数’Order’ value代表截断阶数

符号表达式展开函数

`expand(要展开的式子）`

方程求解  

 `solve(s,v)`    s是方程，v是变量

`solve(s1……sn,v1……vn）`

常微分方程  D表示导数  Dy表示y’,D2y表示y‘’

`dsolve(‘e’,’c’,v)`  e是方程表达式，c是初值，例y(0)=b，v是自变量

解常微分方程组    `[]=dsolve(e1,,en,c1,,,,cn,v)`



## 十三、数据导入

#### excel数据

**数据导入**

1、**工具栏处 导入数据**

2、**读取表格数据** 

```matlab
T = readtable('filename');
T = readtable('filename.csv');
```

函数为该文件中的每列在T中创建一个变量，并**从文件中的第一行中读取变量名称**。

```matlab
% 同时读取表中第1列的行名称
T = readtable("patients.xls",ReadRowNames=true);
```

```matlab
% 对于中文的列名称，要加上参数VariableNamingRule
T = readtable("test1.xlsx",VariableNamingRule='preserve')
```

```matlab
% 读取指定范围
T = readtable("patients.xls",Range="C2:E6");
```

```matlab
% 将含有缺失值的数据行忽略
T = readtable("headersAndMissing.txt",MissingRule="omitrow")
```

1. **写入表格数据** 

   writetable

①创建一个表格

T=table([‘M’;’f’], [45,51;31,33]) 

②写入  

writetable(T, ’filename’) 

####  txt数据

**数据导入**

方法1：在工具栏处导入数据

方法2：

```matlab
data = load('filename.txt');
% 只适用于纯数字的txt
% 读出的data是一个矩阵
```

方法3：

```matlab
T = readtable('filename.txt');
% 读出的T是一个table
```

