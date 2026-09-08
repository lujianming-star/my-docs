

## 一、Pytorch基础

### 1、Pytorch版本

```python
import torch

# 当前安装的 PyTorch 库的版本
print(torch.__version__)
# 检查 CUDA 是否可用，即你的系统有 NVIDIA 的 GPU
print(torch.cuda.is_available())
# 检查 PyTorch 使用的 CUDA 版本
print(torch.version.cuda)
# 检查已经安装的cuda版本
nvcc -V
```

### 2、梯度与反向传播

**反向传播**：通过计算**损失函数(loss)关于网络参数(w)的梯度**。

**前向传播**：由输入，经过网络，计算输出和损失

```python
# 创建一个需要梯度的张量
x = torch.tensor([1.0], requires_grad=True)
# 进行一些运算
out = tensor1 * 2
```

```py
# 反向传播，计算梯度
out.backward()	# x是变量，out是函数，out.backward()就是对x求梯度
x.grad  # 输出梯度
```

```python
# 清除原来的梯度
x.grad.zero_()  
y = x.sum()		# 计算另一个函数
y.backward()
x.grad			# 求梯度
```

**停止梯度计算**

```python
# 使用 torch.no_grad() 禁用梯度计算
with torch.no_grad():
    y = x * 2
```

### 3、训练过程

1. **前向传播（Forward Propagation）**： 输入数据通过网络层传递，每层应用权重和激活函数，直到产生输出。
2. **计算损失（Calculate Loss）**： 根据网络的输出和真实标签，计算损失函数的值。
3. **反向传播（Backpropagation）**： 计算损失函数关于每个参数的梯度。
4. **参数更新（Parameter Update）**： 使用优化器根据梯度，更新网络的权重w和偏置b。
5. **迭代（Iteration）**： 重复上述过程，直到模型在训练数据上的性能达到满意的水平。



## 二、数据操作

### 1.张量的创建

```python
import torch
print(dir(torch.distributions)) # 查看pytorch中的所有函数名或属性名

# 创建一个具有指定形状的张量，所有元素值为 1
t = torch.ones([4])

# 创建一个张量，其中所有元素都设置为0, 形状为[2,3,4]
torch.zeros([2, 3, 4])

# 创建1个单位阵
torch.eye(3)

# 每个元素都从均值为0、标准差为1的正态分布。
torch.randn([2, 4])  

# 每个元素服从区间[0,1)的均匀分布
torch.rand(size=[3,3])
# 每个元素服从区间[a,b)的均匀分布
torch.rand(size=(4,))*(b-a) + a

# 创建随机整数张量
torch.randint(low=0, high=10, size=(5,))

# 使用列表创建张量
torch.tensor([[1, 2, 3], [4, 3, 2], [7, 4, 3]])  
#  主要用于创建浮点类型（torch.float32）的张量
torch.FloatTensor([[1,2,3],[1,2,3]])
```

```python
# 返回一个 1 维张量，包含在区间 start 和 end 上均匀间隔的 step 个点
torch.linspace(start=1, end=10, steps=5)

#返回一个 1 维张量，包含从 start 到 end，以 step 为步长的一组值(不包括end)
torch.arange(start=1, end=100, step=2)
```

```python
# 创建具有固定填充值的张量
torch.full(size, fill_value, *, dtype=None, device=None, requires_grad=False)

# 创建一个 1x4 的张量，填充值为 5
torch.full((1,4), 5)
# tensor([[5, 5, 5, 5]])
```



##### **索引选择**

**切片格式**

**`start:stop:step`**

- **`start`**：起始索引（包含）。
- **`stop`**：结束索引（不包含）。
- **`step`**：步长（默认为1，可省略）。
- 

```python
t = torch.tensor([
    [1, 2, 3, 4],    # 第0行
    [5, 6, 7, 8],    # 第1行
    [9, 10, 11, 12], # 第2行
    [13, 14, 15, 16] # 第3行
])
t[:, 1]		# 选择第1列
# tensor([ 2,  6, 10, 14])

t[1::2, ::2]
# 行选择: start=1, stop未指定，step=2
# 列选择，start未指定，stop未指定，step=2
# tensor([[ 5,  7],
#        [13, 15]])
```

```python
# 注意切片返回的tensor与原张量共享内存
# 使用clone()创建独立副本
subset = t[1::2, ::2].clone()  
```

```python
# None索引：插入新维度
t = torch.randn(3, 4, 5)  # 形状: (3, 4, 5)
result = t[0, None, :2]    # 在第1维增加大小为1的维度

# None：在第二个位置插入新维度，形状变为 (3, 1, 4, 5)。
# t[0]：选择第一个维度的第0个元素，形状变为 (1, 4, 5)。
# :2：在最后一个维度选择前2个元素，最终形状为 (1, 4, 2)。

x[None, :],	# x.unsqueeze(0)	在第0维增加大小为1的维度
x[:, None],	# x.unsqueeze(1)	在第1维增加大小为1的维度
x[..., None],	# x.unsqueeze(-1)	在最后一维增加维度
```



**torch.index_select：沿着指定维度对输入进行切片**

```python
torch.index_select(input, dim, index)
# input (Tensor) – 输入张量  
# dim (int) – 索引的轴  
# index (LongTensor) – 包含索引下标的一维张量

x = torch.tensor([[1,2,3],[4,5,6],[7,8,9]])
indices = torch.LongTensor([0,2])
# 索引第0行，第2行，相当于x[[0,2],:]
torch.index_select(x, dim=0, index=indices)
# tensor([[1, 2, 3],
#        [7, 8, 9]])
```



**torch.masked_select**：**根据布尔掩码（mask）从输入张量中选择元素**

```python
torch.masked_select(input, mask)
# input：输入张量（任意形状）。
# mask：与 input 形状相同的布尔张量（True 表示选中对应位置的元素）。
# 返回：一个 1D 张量，包含所有被 mask 选中的元素
```

```python
# 选择mask中值为True对应的元素
x = torch.tensor([[1, 2, 3], [4, 5, 6]])
mask = torch.tensor([[True, False, True], [False, True, False]])
torch.masked_select(x, mask)
# tensor([1, 3, 5])

# 与条件运算结合
mask = x > 3
torch.masked_select(x, mask)	# 或者 x[mask]
# tensor([4, 5, 6])
```



**torch.where()：根据布尔条件从两个张量中选择元素。**

```python
torch.where(condition, x, y) → Tensor
# condition：布尔条件张量（与 x、y 形状可广播）。
# x：条件为 True 时选择的元素（张量或标量）。
# y：条件为 False 时选择的元素（张量或标量）。
```

```python
# 1.按条件选择元素
condition = torch.tensor([[True, False], [False, True]])
x = torch.tensor([[1, 2], [3, 4]])  # True时选x
y = torch.tensor([[10, 20], [30, 40]])  # False时选y

torch.where(condition, x, y)
# tensor([[ 1, 20],
#        [30,  4]])
```

```python
# 2.布尔索引
x = torch.tensor([[4,5,-6],[-1,5,0]])
# 返回满足条件的元素的索引
torch.where(x < 0)
# (tensor([0, 1]), tensor([2, 0]))
```

```python
# 3.替换(不)满足条件的值
data = torch.randn(3, 3)
# 仅对正数保留原值，负数置0
torch.where(data > 0, data, 0)
# tensor([[0.0000, 2.0867, 0.8277],
#        [0.0000, 0.0000, 0.3687],
#        [0.0545, 0.0000, 0.0000]])
```



##### **张量属性**

```python
x = torch.arange(12)
x.shape				  	# 张量的形状
x.dtype					# 张量的数据类型
x.numel()  				# 返回张量中元素的总个数
x.is_cuda				# 检测张量是否在GPU上
x.item()				# 获取单元素张量的值
x.requires_grad  		# 是否启用梯度
x.device				# 查看张量所在的设备 (CPU/GPU)
```

##### **数据类型 dtype**

```
torch.int8
torch.int32
torch.float32
torch.float64
torch.bool
```

```python
# 数据类型转换
.double()
.float()
.half()
.int()
.long()
.short()
```



### 2.张量的运算

##### 拼接 torch.cat

```python
print('2.张量的运算')
x = torch.tensor([1.0, 2, 4, 8])
y = torch.tensor([2, 2, 2, 2])

torch.cat((X, Y), dim=0)  # 两个张量按行拼起来
torch.cat((X, Y), dim=1)  # 两个张量按列拼起来

print('X == Y', X == Y)  # 通过 逻辑运算符 构建二元张量
print('X < Y', X < Y)
```

##### 堆叠张量 torch.stack

```python
x = torch.tensor([[1, 2], [3, 4]])
y = torch.tensor([[5, 6], [7, 8]])

# 沿dim=0堆叠
torch.stack([x, y])		# 输入必须是相同的shape
# tensor([[[1, 2],
#         [3, 4]],
#        [[5, 6],
#         [7, 8]]])
# 输出比输入多1维，[2,2] -> [2,2,2]

# 若只输入一个tensor，则类似与.unsqueeze(0)
torch.stack([x])
# tensor([[[1, 2], [3, 4]]])	shape=[1,2,2]
```

##### 分割张量 torch.split

```python
x = torch.arange(10)
# 将 x 分割成每块大小为 3
torch.split(x, 3)
# (tensor([0, 1, 2]), tensor([3, 4, 5]), tensor([6, 7, 8]), tensor([9]))

# 将 x 分割成大小为 [4, 2, 4] 的三部分
torch.split(x, [4, 2, 4])
# (tensor([0, 1, 2, 3]), tensor([4, 5]), tensor([6, 7, 8, 9]))

x = torch.tensor([[1, 2, 3], [4, 5, 6], [7, 8, 9]])		# shape=[3,3]
# 沿 dim=0（行）分割成大小为 1 的块, 第0维的大小为1
torch.split(x, 1, dim=0)
# (tensor([[1, 2, 3]]), tensor([[4, 5, 6]]), tensor([[7, 8, 9]]))

# 沿 dim=1（列）分割成大小为 1 的块，第1维的大小为1
torch.split(x, 1, dim=1)
# (tensor([[1], [4], [7]]), tensor([[2], [5], [8]]), tensor([[3], [6], [9]]))
```

```python
# 将高维拆分为低维的元组

x = torch.randn(2,3)
# tensor([[-0.9360,  0.4896,  0.1022],
#			[-1.1846,  1.5100,  0.2087]])
# 按行拆分成元组
torch.unbind(x, dim=0)
# (tensor([-0.9360,  0.4896,  0.1022]), tensor([-1.1846,  1.5100,  0.2087]))
```



##### 形状操作

```python
y = x.reshape(3, 4)  	# 改变一个张量的形状
y = x.view(3,4)			# 改变张量的形状（浅复制）
y = x.transpose(0,1)			# 转置, 或b.T
y = x.flatten()  		# 将张量展平成一维, 例如(2,2)变成(4,)
```

```python
z = x.unsqueeze(dim)	# 在指定维度添加一个维度。
z = x.squeeze(dim)		# 去掉指定维度为 1 的维度。
```



**repeat：沿着指定的维度重复 tensor**

- *sizes -沿着每一维重复的次数

```python
repeat(*sizes)
# repeat(行的倍数， 列的倍数)
x = torch.tensor([1,2,3])
x.repeat(4,2)
tensor([[1, 2, 3, 1, 2, 3],
        [1, 2, 3, 1, 2, 3],
        [1, 2, 3, 1, 2, 3],
        [1, 2, 3, 1, 2, 3]])	# shape=(3,)*(4,2)=(1,3)*(4,2)=(4,6)
```

**expand：沿指定维度扩展张量的大小**

- `*sizes`：目标形状（可以比原张量多维度，但必须兼容）
- 返回的张量与原始张量共享内存
- **仅能扩展大小为 1 的维度**

```python
expand(*sizes)
x = torch.tensor([[1,2,3]])		# x.shape=[1,3]	第0维的大小为1
# 对第0维，从大小为1扩展到4.
x.expand(4,3)	# 或者 x.expand(4,-1)
# tensor([[1, 2, 3],
#        [1, 2, 3],
#        [1, 2, 3],
#        [1, 2, 3]])	# shape=[4,3]


x = torch.tensor([1,2,3])	# x.shape=[3]
# 扩展向量为4*3矩阵
x.expand(4,3)
# tensor([[1, 2, 3],
#        [1, 2, 3],
#        [1, 2, 3],
#        [1, 2, 3]])	# shape=[4,3]
```

**permute：将 tensor 的维度换位。**

```python
x = torch.randn(2, 3, 5)
y = x.permute(2,0,1)
# y.shape = [5,2,3]
```



##### 广播机制

可广播的一对张量需满足以下规则：

- 每个张量至少有一个维度
- 迭代维度尺寸时，从**尾部**的维度开始，满足以下条件之一：
  - **维度尺寸相等**
  - **其中一个张量维度为1**
  - **其中一个张量不存在这个维度**

满足广播条件时，**如果x和y的维数不等，在维数较少的张量上添加尺寸为 1 的维度。**

```python
# 示例1：m 和 n 可广播：
m = torch.ones(5, 3, 4, 1)
n = torch.ones(   3, 1, 1)
# 倒数第一个维度：两者的尺寸均为1
# 倒数第二个维度：n尺寸为1
# 倒数第三个维度：两者尺寸相同
# 倒数第四个维度：n该维度不存在

# n 会被广播为 [1,3,1,1]
(m + n).shape	# [5,3,4,1] 
```

```python
# 示例2：不可广播，因为倒数第三个维度：2 != 3
p = torch.ones(5, 2, 4, 1)
q = torch.ones(   3, 1, 1)
```

```python
# 示例3：可广播
f = torch.ones(      1)		# 被广播为 [1,1,1]
g = torch.ones(3, 1, 7)
(f + g).size()  # torch.Size([3, 1, 7])
```



### 3.转换为其他 Python对象

```python
Y = torch.tensor([[2.0, 1, 4, 3], [1, 2, 3, 4], [4, 3, 2, 1]])
A = Y.numpy()   # 转化为numpy
# 如果张量 Y 位于GPU中，则要先转到cpu
A = Y.cpu().numpy()

# 将numpy数组转换为tensor
B = torch.from_numpy(A)	
B = torch.tensor(A)    

# 若Y需要梯度计算，转化为numpy前，需要从计算图中分离
Y = torch.randn((2,2), requires_grad=True)
A = Y.detach().numpy()

# 上面的转换中，numpy与tensor共享内存，若不共享，要使用.clone()
B = A.clone()  		# 通过分配新内存，复制A的一个副本
```



### 4.随机抽样

#### 抽样

```python
torch.multinomial(input, num_samples, replacement=False, *, generator=None, out=None)
```

- **input**  输入的概率分布（Tensor），**每一行代表一个概率分布**，且必须非负。
- **num_samples**  要从每个分布中抽取的样本数量。
- **replacement**  是否允许重复抽样（`True` 表示允许，`False` 表示不允许）。
- 返回一个形状为 (input.shape[0], num_samples) 的抽样结果的索引



```python
probs = torch.tensor([0.1, 0.2, 0.7])
torch.multinomial(probs, num_samples=5, replacement=True)
# 可能的输出（随机）：tensor([2, 2, 1, 2, 2])
```

```python
probs = torch.tensor([
    [0.1, 0.2, 0.7],  # 第一个分布
    [0.5, 0.3, 0.2],   # 第二个分布
])
torch.multinomial(probs, num_samples=3, replacement=True)
# 可能的输出：
# tensor([[2, 2, 2],  # 第一个分布抽样结果
#         [0, 1, 0]]) # 第二个分布抽样结果
```



#### 正态分布

返回一个张量，包含从给定参数 means,std 的正态分布中抽取随机数.

```python
torch.normal(mean, std)
```

```python
# 均值mean是1个张量，标准差std是1个张量
# 张量的元素个数要一致
# 输出的tensor的shape与mean的shape一致
a = torch.arange(1,11).float()
b = torch.arange(0, 1, 0.1)
torch.normal(mean=a, std=b)
# tensor([ 1.0000,  1.9514,  3.1575,  4.2534,  4.6672,  6.9654,  7.3336,  8.0701,
#         8.9585, 10.6288])
```

```python
# 抽取的样本共享一个均值
torch.normal(mean=0.5, std=torch.arange(1, 6).float())
# tensor([-2.2099,  1.6548,  1.4054, -3.5036,  3.8973])
```



### 5.数学计算

#### torch.add

```py
torch.add(input, value, out=None)
```

**对输入张量 input 逐元素加上标量值 value**

```python
a = torch.randn(6)
# tensor([ 0.6313, -0.0535, -0.0349,  1.6055, -1.5168, -1.3844])
torch.add(a, 10)
# tensor([10.6313,  9.9465,  9.9651, 11.6055,  8.4832,  8.6156])
```

**other 张量的每个元素乘以一个标量值 value,并加到 iput 张量上**

**即,out=input+(other∗value)**

```python
torch.add(input, value=1, other, out=None)
a = torch.randn(4)
b = torch.randn(2, 2)
torch.add(a, 10, b.flatten())
```



#### torch.div

**张量除法**

```python
# 将input的每个元素除以value
torch.div(input, value, out=None)
```

```python
a = torch.tensor([[5, 3, 3],
        		[4, 9, 9]])

# 将 input_tensor的每个元素除以3
torch.div(a, 3)
# tensor([[1.6667, 1.0000, 1.0000],
#        [1.3333, 3.0000, 3.0000]])
```

```python
# 两张量 input 和 other 逐元素相除
torch.div(input, other, out=None)  
```

```python
a = torch.randint(1, 10, size=(5,))
b = torch.randint(1, 10, size=(5,))
torch.div(a,b)
# tensor([0.7143, 0.6667, 1.0000, 0.2222, 2.0000])
```



#### torch.fmod

**计算除法的余数**

```python
torch.fmod(input, divisor, out=None) → Tensor
# 相同用法：torch.remainder(input, divisor, out=None) → Tensor
```

```python
a = torch.tensor([4, 7, 2, 3, 8])
 
# 计算张量 a 的每个元素除以3的余数，相当于 a % 3
torch.fmod(a, 3)
# tensor([1, 1, 2, 0, 2])
```

```python
a = torch.randint(1, 10, size=(5,))
b = torch.randint(1, 10, size=(5,))
# 两个tensor计算逐元素的余数
torch.fmod(a, b)
# tensor([4, 1, 0, 0, 0])
```



#### 求和

```py
A.sum()
A.sum(dim=0)  # 沿0轴求和，所有行相加
A.sum(dim=1)  # 沿1轴求和，所有列相加
A.sum(dim=1, keepdims=True)  # 计算总和保持轴数不变,dim=1处的大小为1
```

```python
a = torch.tensor([[0., 1., 2.],
                  [3., 4., 5.]])	# shape=[2,3]
torch.sum(a, dim=0, keepdims=True)		# 所有行相加
# tensor([3., 5., 7.])			# shape=[1,3]
```



#### 求最值

```py
torch.max(x)			# 求最大值
torch.min(x)			# 求最小值
```

```python
x = torch.tensor([[0., 1., 2., 4],
        [3., 4., 9., 8]])

# 求所有维的最值
torch.max(x)	# tensor(9.)

# 求指定维的最值
max_value, index = torch.max(a, dim=1)
# max_value = tensor([4., 9.])	,指定维的最值
# index = tensor([3, 2])	,指定维的索引
```

```python
# 求两个tensor间的最值
a = torch.tensor([[1, 2, 3],
                  [4, 5, 6]])
b = torch.tensor([[1.3, 2.2, 3.5],
                  [2, 1, 7]])
torch.max(a,b)		# 两个tensor对应索引的最大值
# tensor([[1.3000, 2.2000, 3.5000],
#        [4.0000, 5.0000, 7.0000]])
```

**求最值的索引**

```python
index = torch.argmax(x, dim)	# 返回最大值的索引
u_index = torch.unravel_index(index, x.shape)		# 将扁平索引转化为维度索引
```

```python
x = torch.tensor([[1,2,3],[7,1,1]])
index = torch.argmax(x)
# tensor(3)
u_index = torch.unravel_index(index, shape=x.shape)
# (tensor(1), tensor(0))
# 索引到最大值：x[u_index]
```

**torch.nonzero()**：找到tensor中非零元素的索引

```python
a = torch.Tensor([[0.6, 0.0, 0.0, 0.0],[0.0, 0.4, 0.0, 0.0],[0.0, 0.0, 1.2, 0.0],[0.0, 0.0, 0.0,-0.4]])
index = torch.nonzero(a)
tensor([[0, 0],
        [1, 1],
        [2, 2],
        [3, 3]])
```

**torch.clamp()**：将tensor的值限制在一个区间[min, max]

```python
a = torch.randn(4)
# tensor([-0.9250, -0.2649,  0.4752, -1.6739])
torch.clamp(a, min=-0.5, max=0.5)
# tensor([-0.5000, -0.2649,  0.4752, -0.5000])
```

**torch.round()**：四舍五入。

```python
a = torch.tensor([3.14, 2.11, -1.145])
# 四舍五入到整数
torch.round(a)
# tensor([ 3.,  2., -1.])

# 保留1位小数
torch.round(a,decimals=1)
# tensor([ 3.1000,  2.1000, -1.1000])
```

```python
# 设置打印精度
torch.set_printoptions(precision=4)		# 小数点后4位
```



#### 乘积

```python
x = torch.arange(4, dtype=torch.float32)
y = torch.ones(4, dtype=torch.float32)
# 向量-向量相乘（点积）(逐元素相乘求和)
torch.dot(x, y)
# tensor(6.)
```

```python
# 两个 tensor按元素乘
torch.mul(x, y)		# 相当于 x * y
# tensor([0., 1., 2., 3.])
```

```python
# 矩阵-向量相乘(向量积)
torch.mv(A, x)
```

```python
# 矩阵-矩阵相乘(向量积)
torch.mm(A, B)		# A为 m*n 矩阵，B为 n*p 矩阵，乘积为 m*p 矩阵
```

```python
# 批量矩阵乘法
X = torch.ones((2, 1, 4))
Y = torch.ones((2, 4, 6))
torch.bmm(X, Y).shape	# X,Y每个batch中的矩阵各自相乘
# torch.Size([2, 1, 6])
```

**求tensor所有元素的积**

**torch.prod**

```python
a = torch.tensor([1,2,3,4])
torch.prod(a)
# tensor(24)
```



#### 范数

```python
u = torch.tensor([3.0, -4.0])
torch.norm(u)  		# 向量的𝐿2范数(平方开根）
torch.abs(u).sum()  # 向量的𝐿1范数（元素绝对值之和）
```



#### 均值/标准差/方差

```python
a = torch.tensor([[1,2,3],[4,5,6]],dtype=torch.float32)
# 求均值
torch.mean(x, dim=1)			
# tensor([2., 5.])
# 求标准差
torch.std(a, dim=1, unbiased=False)
# tensor([0.8165, 0.8165])

# 求方差
torch.var(a, dim=1, unbiased=False)
# tensor([0.6667, 0.6667])
```



#### 排序

**torch.sort()**

```python
a = torch.tensor([[1,9,3],
				[2,1,4]])
# 在 dim=1 维，按升序排列
# 没指定dim时， 默认按最后一维排列
values, indices = torch.sort(a, dim=1, descending=False)
# values = tensor([[1, 3, 9],
#        		[1, 2, 4]])
```

**torch.argsort()**

**获取排序后的张量的原索引**

```python
torch.argsort(input, dim=-1, descending=False)
```

```python
x = torch.tensor([3, 1, 4, 2])
index = torch.argsort(x, descending=False)
# tensor([1, 3, 0, 2])

# 使用x[index]可以得到排序后的结果:[1,2,3,4]
```

**torch.topk()**

**返回输入tensor中前 k 个最大值。**

```python
torch.topk(input, k, dim=None, largest=True, sorted=True)
```

- input (Tensor) – 输入张量  

- k (int) – “top-k”中的 k  

- dim – 排序的维  

- largest– 布尔值,控制返回最大或最小值  

- sorted– 布尔值,控制返回值是否排序

```python
a = torch.tensor([[1, 9, 3, 2],
                  [2, 1, 1, 4]])

# 返回第1维中的前2个最大值
values, indices = torch.topk(a, k=2, dim=1)
# values = tensor([[9, 3],
#        		[4, 2]])
```

### 6.矩阵计算

#### 对角矩阵

```py
torch.diag(input, diagonal=0)
```

- 如果输入是一个向量(1D 张量),则返回一个以 input 为对角线元素的 2D 方阵  

- 如果输入是一个矩阵(2D 张量),则返回一个包含 input 对角线元素的 1D 张量  参数 diagonal 指定对角线:  

- diagonal = 0, 主对角线  

- diagonal > 0, 主对角线之上  
- diagonal < 0, 主对角线之下

```python
a = torch.tensor([1,2,3])
# 返回对角阵
torch.diag(a)
#tensor([[1, 0, 0],
#        [0, 2, 0],
#        [0, 0, 3]])

a = torch.tensor([[1,2,3],[4,5,6],[7,8,9]])
# 返回主对角线元素
torch.diag(a, diagonal=0)
# tensor([1, 5, 9])
```

#### 矩阵求迹

```python
a = torch.tensor([[1,2,3],[4,5,6],[7,8,9]])
torch.trace(a)
# tensor(15)
```

#### 矩阵求逆

```python
a = torch.tensor([[1,2,3],[7,5,6],[7,8,9]],dtype=torch.float32)
torch.inverse(a)
# tensor([[-0.1667,  0.3333, -0.1667],
#        [-1.1667, -0.6667,  0.8333],
#        [ 1.1667,  0.3333, -0.5000]])
```





## 五、线性回归

#### （1）线性模型

<img src="./pytorch学习.assets/QQ20250512-165415.png" alt="QQ20250512-165415" style="zoom:50%;" />

线性模型可以看做单层神经网络

**w：权值参数;	b：偏差值;	y：预测值**

**解决线性回归问题的关键就在于求出权值参数、偏差值。**

不同类的x称为**特征(features)**，已知值y称为**标签(labels)**





## 六、pillow库

```py
pip install pillow
```

```py
from PIL import Image
# 打开图像
image = Image.open("example.jpg")
# 显示图像
image.show()
```

```py
# 获取图像信息
print(image.format)  # 图像格式（如 JPEG, PNG）
print(image.size)    # 图像尺寸（宽度, 高度）
print(image.mode)    # 图像模式（如 RGB, L）
```

```python
# 保存图像
image.save("output.png")  # 保存为 PNG 格式
```

```python
# 转换为灰度图像
gray_image = image.convert("L")
gray_image.show()
```

```python
# 调整大小为 200x200
resized_image = image.resize((200, 200))
resized_image.show()
```

```python
# 裁剪图像 (left, upper, right, lower)
cropped_image = image.crop((100, 100, 300, 300))
cropped_image.show()
```

```python
# 旋转 45 度
rotated_image = image.rotate(45)
rotated_image.show()
```





## 七、可视化工具

#### Tensorboard

TensorBoard是一个**可视化工具**，它可以用来展示网络图、张量的指标变化、张量的分布情况等。特别是在训练网络的时候，我们可以设置不同的参数（比如：权重W、偏置B、卷积层数、全连接层数等），使用TensorBoader可以很直观的帮我们进行**参数的选择**。

**安装**

```
pip install tensorboard
```

**记录一组图表**

```python
from torch.utils.tensorboard import SummaryWriter
writer = SummaryWriter("./logs")	# 在logs下创建事件
# 以具体时间为文件夹名，创建事件
writer = SummaryWriter(os.path.join("./logs", datetime.now().strftime("%Y%m%d_%H-%M")+"_log"))

# 记录数据：每个epoch的train_loss, val_loss, val_acc
writer.add_scalar(tag="Loss/Train Loss", scalar_value=train_loss, global_step=epoch)
writer.add_scalar(tag="Loss/Val Loss", scalar_value=val_loss, global_step=epoch)
writer.add_scalar(tag="Loss/Val Acc", scalar_value=val_acc, global_step=epoch)

writer.close()	
```

执行程序后会创建logs文件夹，在终端命令行输入

```python
tensorboard --logdir=logs
# 打开tensorboard页面
```

#### wandb

**登录, 初始化项目名**

```python
import wand
wandb.login()
# project:项目名, name：标记第几次训练
wandb.init(project='tossingbot', name=str(time.time()).split('.')[0])
```

**定义 metric**

```python
accuracy_data = {
    'step': 0,
    'acc_grasp': 0.0,
    'acc_throw': 0.0,
    'explore_prob': agent.explore_prob(step)
}
for key in accuracy_data.keys():
    wandb.define_metric(key, step_metric='step')
```

**记录日志**

```python
wandb.log(accuracy_data)		# 参数是一个字典
```

**设置超参数**

```python
config = wandb.config  
config.batch_size = 4  
config.test_batch_size = 10  
config.epochs = 50  
config.lr = 0.1  
```

**保存模型**

```python
wandb.save("mymodel.h5")
```



#### tqdm

显示进度条

```python
# 要加载的序列
items = list(range(50))
loop = tqdm(items, desc="Downloading")
for i in loop:
    time.sleep(0.1)     # 代码段
```

```py
# 手动更新进度
items = list(range(50))
loop = tqdm(items, desc="Downloading")
for i in items:
    time.sleep(0.1)		# 代码段
    loop.update(1)      # 每次更新1%
```

<img src="./pytorch学习.assets/image-20250828113822927.png" alt="image-20250828113822927" style="zoom: 80%;" />

```python
from tqdm import tqdm
for epoch in range(num_epochs):
    # 给train_loader创建进度条
	loop = tqdm(train_loader, total = len(train_loader))
    for data,targets in loop:
     	...
        # 添加进度条描述
    	loop.set_description(f'Epoch [{epoch}/{num_epochs}]')
    	loop.set_postfix(loss = loss.item(),acc = running_train_acc)
```

结果

<img src="https://i-blog.csdnimg.cn/blog_migrate/cdfa3122cfdee2912547efc01022f349.png" alt="在这里插入图片描述" style="zoom:67%;" />





## 八、Transform

### 1、图像预处理

##### ToTensor

```python
from torchvision import transforms
from PIL import Image
img = Image.open(img_path)     # PIL image
```

```python
# 将图片转换为tensor
tool = transforms.ToTensor()    # 创建对象
tensor_img = tool(img)      # 将图片转换为tensor
print(tensor_img.shape)
# 输出 torch.Size([4, 200, 200])
```

##### Normalize

```python
# 图像归一化
transforms.Normalize(mean, std)		# 均值，标准差
```

```python
tool = transforms.Normalize([0.5,0.5,0.5],[0.1,0.1,0.1])	
# 图片有三个通道，需要三个值
img_norm = tool(img_tensor)	# 归一化后的图片
```

##### Resize

```python
# 调整图像大小
tool = transforms.Resize((512,512))     
img_resize = tool(img2)		#输入PIL图片
```

##### Compose

```python
transforms.Compose([transform1, transform2])
```

**数据预处理基本操作**

```python
transform = transforms.Compose([
    transforms.Resize((32, 32)),  # 调整形状为 32x32
    transforms.ToTensor(),  # 将转换为张量，归一化到 [0, 1] 范围。
    transforms.Normalize((0.5,), (0.5,))  # 将数据归一化到[-1, 1]范围内
])
image_tranform = transform(img1)	#输入PIL图片
```

### 2、图像增强

- 可以有效减小过拟合现象。
- 只用在训练集上。

##### RandomHorizontalFlip

```py
# 随机水平翻转
tool = transforms.RandomHorizontalFlip()
image_flip = tool(image)
```

##### RandomRotation

```python
# 随机旋转30°
tool = transforms.RandomRotation(30)
image_rotate = tool(image)
```

##### CenterCrop

```py
# 中心切割为 128x128
tool = transforms.CenterCrop((128,128))
image_crop = tool(image)
```

##### RandomCrop

```py
# 随机切割为 128x128
tool = transforms.RandomCrop((80,80))
image_crop = tool(image)
```

##### **RandomResizedCrop**

```python
# 先随机裁剪，再调整为 128x128
tool = transforms.RandomResizedCrop((128,128))
image_crop = tool(image)
```

##### Pad

```python
# 对图像上下左右4边进行填充
tool = transforms.Pad(padding=20, fill=0)
# padding：要填充多少像素
# fill：用什么值填充
image_pad = tool(image)
```

##### ColorJitter

```python
# 调整图像的亮度、对比度、饱和度和色调。
# 参数的值代表随机变化的幅度
transform = transforms.ColorJitter(brightness=0.5, contrast=0.5, saturation=0.5, hue=0.5)
image_adj = tool(image)
```

举例：

```py
train_augs = torchvision.transforms.Compose([
    torchvision.transforms.RandomResizedCrop(224),
    torchvision.transforms.RandomHorizontalFlip(),
    torchvision.transforms.ToTensor(),
    torchvision.transforms.Normalize(
    [0.485, 0.456, 0.406], [0.229, 0.224, 0.225])])
```



### 3、微调

- 使用复杂的源数据集上训练好的模型参数，迁移到自己的数据集中。

- 自己的目标模型设计，与源模型一致（输出层除外）。

<img src="./pytorch学习.assets/QQ20250512-165541.png" style="zoom: 67%;" />

##### 权重初始化：

- 将**预训练模型的**特征提取部分的**模型参数**，应用到自己的模型上，训练自己的数据集。

```python
# 预训练模型:包括一系列特征层，和最后的fc层
pretrained_net = torchvision.models.resnet18(pretrained=True)
pretrained_net.fc
>> Linear(in_features=512, out_features=1000, bias=True)
# 输出1000个类别
```

**微调模型**

```python
finetune_net = torchvision.models.resnet18(pretrained=True)
# 改变输出层，类别数为5
finetune_net.fc = nn.Linear(finetune_net.fc.in_features, 5)
# 输出层的参数进行随机初始化
nn.init.xavier_uniform_(finetune_net.fc.weight);
```

##### 训练：

- 使用更强的正则化
- 使用更少的数据迭代
- 使用更小的学习率

```python
# 特征层的lr设置很小，输出层的学习率设置为10倍lr.
if param_group:
    params_1x = [param for name, param in net.named_parameters()
         if name not in ["fc.weight", "fc.bias"]]
    trainer = torch.optim.SGD([{'params': params_1x},
                               {'params': net.fc.parameters(),
                                'lr': learning_rate * 10}],
                            lr=learning_rate, weight_decay=0.001)
else:
    trainer = torch.optim.SGD(net.parameters(), lr=learning_rate,
                              weight_decay=0.001)
```

可以固定底部一些层的参数，不参与更新。

```python
for name, param in finetune_net.named_parameters():
    if name not in ["fc.weight", "fc.bias"]:
    	param.requires_grad = False
```



## 九、torchvision

### 1、下载并查看数据集

可在pytorch官网上查找数据集

[Datasets — Torchvision 0.17 documentation (pytorch.org)](https://pytorch.org/vision/stable/datasets.html)

例如CIFAR10数据集

**torchvision.datasets.CIFAR10()**

- root：数据集存放的文件夹


- train：=True，训练集，=False，测试集


- transform：变换工具


- download：是否从网上下载


```python
import torchvision
dataset_transform = torchvision.transforms.Compose([
    torchvision.transforms.ToTensor()
])      # 设置transform工具，Totensor
```

```python
# 训练集
train_set = torchvision.datasets.CIFAR10(root="./dataset",train=True,transform=dataset_transform,download=True)
# 测试集
test_set = torchvision.datasets.CIFAR10(root="./dataset",train=False,transform=dataset_transform,download=True)
```

从训练集中划分一部分作为验证集

```python
from torch.utils.data import random_split
train_ratio = 0.8
train_size = int(train_ratio * len(train_set))		# 划分后的训练集大小
valid_size = len(train_set) - train_size	# 划分后的验证集大小
# 新的训练集，验证集
train_set, valid_set = random_split(train_set, [train_size, valid_size])
```



```python
test_set[0]      		# 查看数据集的第一个
test_set.classes     	# 查看数据集的所有类别
```

```python
# 在tensorboard中观测
from torch.utils.tensorboard import SummaryWriter
writer = SummaryWriter("logs")
for i in range(10):
    img,target = test_set[i]
    writer.add_image("test_set",img,i)  # 标题，图片，步数
writer.close()
```



### 2、自定义数据集

##### **基本框架**

- 继承 Dataset类
- def __init__(self, ...):
- def __len__(self):
- def __getitem__(self, idx):

```python
from torch.utils.data import Dataset
from torchvision.transforms import transforms
class Mydataset(Dataset):
    def __init__(self, data, labels):
        """
        初始化数据集，data 和 labels 是两个数组
        data: 输入特征
        labels: 目标标签
        """
        self.data = data
        self.labels = labels

    def __len__(self):
        """返回数据集的大小"""
        return len(self.data)

    def __getitem__(self, idx):
        """返回指定索引的数据"""
        x = torch.tensor(self.data[idx], dtype=torch.float32)
        y = torch.tensor(self.labels[idx], dtype=torch.float32)
        return x, y
```

```py
data = np.ones([1000, 50, 50])      # (samples_num, features_num)
labels = np.zeros([1000])            # (samples_num, )
dataset = Mydataset(data, labels)		# 构建数据集
dataset[0]   		       		# 返回1个元组，表示第0号样本
len(dataset)         			# 数据集大小
```

##### 图像数据集

```python
class ImageDataset(Dataset):
    def __init__(self, img_dir, transform=None):
        """
        img_dir: 包含图像的目录路径
        transform: 应用于图像的变换
        """
        self.img_dir = img_dir
        self.transform = transform
        self.img_names = os.listdir(img_dir)  # 假设目录中只有图像文件

    def __len__(self):
        return len(self.img_names)

    def __getitem__(self, idx):
        img_path = os.path.join(self.img_dir, self.img_names[idx])  #路径
        image = Image.open(img_path).convert('RGB')  	#读取图片
        if self.transform:
            image = self.transform(image)
        # 假设文件名格式为"class_index.jpg"，如"cat_001.jpg"
        label = self.img_names[idx].split('_')[0]		# 标签
        return image, label
```

```python
tool = transforms.Compose([
    transforms.Resize((12,12)),
    transforms.ToTensor(),
    transforms.Normalize((0.5,), (0.5,))
])		# 定义transform
img_dir = "pictures/"
dataset = ImageDataset(img_dir, tool)
```



### 3、数据集划分

使用 sklearn 中的 train_test_split 函数。

以鸢尾花数据集为例。

```
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
```

```python
dataset = load_iris()
X = dataset.data	# np数组，shape=(150,4)
Y = dataset.target	# np数组，shape=(150,)
```

```python
# 将数据集划分为训练集和测试集，测试集的比例为0.1
X_train, X_test, Y_train, Y_test = train_test_split(X, Y, test_size=0.1, random_state=1)
# X_train.shape=(135, 4), X_test.shape=(15, 4)


# 将“训练集”再划分为训练集和验证集，验证集的比例为0.1
X_train, X_val, Y_train, Y_val = train_test_split(X_train, Y_train, test_size=0.1, random_state=1)
# X_train.shape=(121, 4), X_test.shape=(14, 4)
```



### 4、dataloader

```python
DataLoader(dataset,batch_size=64,shuffle=True,num_workers=0,drop_last=False)
```

- dataset：数据集


- batch_size：抽取的样本数


- shuffle：是否打乱顺序


- num_workers：选择几个进程运行


- drop_last：是否舍去剩下的几个




```python
import torchvision
from torch.utils.data import DataLoader
# 准备的测试数据集
test_data = torchvision.datasets.CIFAR10("./dataset",train=False,transform=torchvision.transforms.ToTensor())
# 制作dataloader
test_loader = DataLoader(test_data,batch_size=64,shuffle=False,num_workers=0,drop_last=False)

for epoch in range(100):	
    step = 0
    for data in test_loader:	# 迭代
        imgs, targets = data
        step = step + 1
```

```python
imgs, targets = data
# print(imgs.shape)		
# torch.Size([4, 3, 32, 32])   [batch_size, C, H, W]
# print(targets)
# tensor([2, 5, 6, 8])	4张图片的target
```



## 十、神经网络

### 1、nn.Module

```python
from torch import nn
import torch

class my_module(nn.Module):		# 继承父类，编写自己的神经网络模型
    def __init__(self):			# 初始化
        super(my_module,self).__init__()

    def forward(self,input):	# 内部计算
        output = input + 1
        return output

obj1 = my_module()		# 创建对象
x = torch.tensor(1.0)
output = obj1(x)		# 输入到神经网络
```

### 2、**nn.Conv2d()**

**卷积层**

要学习的参数就是卷积窗口的值 W，和偏差 b。

<img src="./pytorch学习.assets/QQ20250512-165628.png" style="zoom:67%;" />

- in_channels：输入的通道数


- out_channel：输出的通道数


- padding：四周的扩充层数


- stride：卷积窗口移动步幅


- kernel_size：卷积核大小，int 型或tuple型

输出的尺寸为：(方框内的值向下取整)

![](./pytorch学习.assets/QQ20250512-170134.png)

简化情况：

①**输入高和宽相同，无空洞**。

<img src="./pytorch学习.assets/QQ20250512-170742.png" style="zoom:67%;" />

②**无padding填充，步幅默认为1时**。

![](./pytorch学习.assets/QQ20250512-170852.png)

==**常见：`kernel_size=3，stride=2，padding=1`  高宽减半**==

```python
class my_module(nn.Module):
    def __init__(self):
        super(my_module,self).__init__()
        self.conv1 = Conv2d(in_channels=3,out_channels=6,kernel_size=3)		# 定义卷积函数

    def forward(self,x):
        x = self.conv1(x)	# 计算卷积
        return x
```

### 3、池化层

缓解卷积层对于位置的敏感性，放置在卷积层后。

##### nn.MaxPool2d()

选择区域内的最大值。保留数据维度，减小数据量

<img src="./pytorch学习.assets/QQ20250512-170952.png" style="zoom:67%;" />

- kernel_size：池化核
- padding：四周的扩充层数


- stride：窗口移动步幅（默认与kernel_size相等)


- 输出通道数 = 输入通道数


```python
class my_module(nn.Module):
    def __init__(self):
        super(my_module,self).__init__()
        self.maxpool = MaxPool2d(kernel_size=2)	 #定义池化函数

    def forward(self, input):
        output = self.maxpool(input)
        return output
```

##### nn.AvgPool2d()

**平均池化**

计算区域内的平均值

```python
nn.AvgPool2d(kernel_size, stride=1, padding=0)
```

##### nn.AdaptiveAvgPool2d()

**自适应平均池化**

```python
nn.AdaptiveAvgPool2d((H, W)),       # 将输出尺寸指定为H*W
```



### 4、非线性激活

##### **nn.ReLU()**

- 增加network的非线性能力

计算过程：
$$
f(x)=max(0,x)
$$
<img src="./pytorch学习.assets/QQ20250512-171114.png" style="zoom: 50%;" />

##### **nn.Sigmoid()**

- **将输入映射到[0, 1]之间**，常用于2分类问题

<img src="./pytorch学习.assets/QQ20250512-171640.png" style="zoom: 67%;" />

##### nn.Tanh()

- **将输入映射到[-1, 1]之间**

<img src="./pytorch学习.assets/QQ20250512-171649.png" style="zoom:67%;" />

```python
class my_module(nn.Module):
    def __init__(self):
        super(my_module,self).__init__()
        # self.relu = ReLU()
        self.sigmoid = Sigmoid()
        # self.tanh = Tanh()
```

##### nn.Softmax()

- **映射到 [0, 1] 之间，代表各个类别的概率，总和为1**，常作为分类问题的输出层

![](./pytorch学习.assets/QQ20250512-171451.png)

```py
m = nn.Softmax(dim=1)		# dim: softmax计算的特征维度
input = torch.randn(2, 3)
output = m(input)
# output.shape = [2,3]
```



### 5、线性层nn.Linear()

（1）nn.Linear()

- in_features：输入层特征数


- out_features：输出层特征数（隐藏层神经元数）


计算：
$$
y = x{A^T} + b
$$
```python
class my_module(nn.Module):
    def __init__(self):
        super(my_module,self).__init__()
        self.linear = Linear(in_features=196608,out_features=10)
```

### 6、多层感知机MLP

<img src="./pytorch学习.assets/QQ20250512-171714.png" style="zoom:67%;" />

- $h$ 为隐藏层
- $σ$ 为激活层
- o 为输出层
- 每个隐藏层 h 后面都要加一个激活层
- 一般，隐藏层的神经元数逐层减小。

```python
self.layer = nn.Sequential(
	nn.Flatten(),		# 输入到Linear前先展平，shape变为(batch_size,-1)
    nn.Linear(784, 256),
    nn.ReLU(),
    nn.Linear(256, 64),
    nn.ReLU(),
    nn.Linear(64,10)
    )
```

### 7、Embedding层

**根据你给出的数字索引，从一个预先定义好的大矩阵中，把对应的几行数据“抽”出来。** 这些“行”就是这些数字（单词）的特征表示。

`nn.Embedding` 就像一本字典，这本字典里有 N 页，每一页都对应一个编号，页码上写着一串稠密的数字（向量）。

- 当你输入 `0`，它翻到第 0 页，把那一串向量给你。
- 当你输入 `1`，它翻到第 1 页，把那一串向量给你。

从数学角度看，`nn.Embedding` 的本质是一个权重矩阵 *W*，形状为 `[num_embeddings, embedding_dim]`：

- **num_embeddings**: 词表大小（你有多少个单词）。
- **embedding_dim**: 每个单词想用多长的向量表示（比如 128 维、512 维）。

优点：

- **降维**：把成千上万维的 One-hot 变成低维稠密的向量（如 512 维）。
- **语义表示（可学习性）**：`nn.Embedding` 的参数是**可训练**的。在模型训练过程中，意思相近的词，它们的向量会在高维空间中靠得更近（例如“猫”和“狗”的向量距离会逐渐缩小）。

代码：

```python
import torch
import torch.nn as nn

# 1. 定义：假设有 5 个词，每个词想变成 3 维向量
embedding = nn.Embedding(5, 3)

# 2. 查看内部的随机初始化的矩阵
print("Embedding 矩阵:", embedding.weight.data)
# embedding.weight.data.shape = [5, 3]

# 3. 输入：我们要查找索引为 1 和 3 的词
input_indices = torch.LongTensor([1, 3])
output = embedding(input_indices)

print("索引 1 和 3 对应的向量:", output)
# output.shape = [2, 3]
```

```
Embedding 矩阵: tensor([[ 0.0906, -0.7645, -1.1362],
        [ 1.0883,  0.7662,  1.1443],
        [-2.1353, -0.6573,  0.3881],
        [ 0.3182, -0.0834,  0.8277],
        [ 1.2281,  1.7615,  1.9603]])
索引 1 和 3 对应的向量: tensor([[ 1.0883,  0.7662,  1.1443],
        [ 0.3182, -0.0834,  0.8277]], grad_fn=<EmbeddingBackward0>)
```



### 8、正则化层

正则项只在训练中使用，在推理过程中不能使用

##### nn.Dropout(p)

- 用于减小过拟合现象。

- 随机丢弃一些隐藏层的神经元。

- 超参数 p 代表丢弃概率。

```python
self.layer = nn.Sequential(
    nn.Linear(784, 256),
    nn.Dropout(p=0.5),
    nn.ReLU())
```

##### weight decay

L2正则化

<img src="./pytorch学习.assets/QQ20250512-171814.png" style="zoom:67%;" />

- 对权重参数 w 进行限制。
- $λ$ 越大，优化后的 $w*$ 越小。

代码实现：

```python
# weight_decay的范围一般在1e-4到1e-3
optim = torch.optim.SGD(m1.parameters(),weight_decay=0.001,lr=0.001)
```

### 9、归一化层 Normalization

- **固定batch中的均值和方差，用于使反向传播的梯度更稳定，加速收敛**
- 不要与Dropout层一起使用

- $ x_i$ 是输入，$x_{i+1}$ 是输出
- $μ_B，σ_B$  分别是均值和方差
- $ γ，β $ 是归一化层学习的参数

<img src="./pytorch学习.assets/QQ20250512-172013.png" style="zoom:67%;" />

- BatchNorm 通常放置在 **线性层（Linear）或卷积层（Conv2d）之后**，**激活函数（ReLU等）之前**

```
BatchNorm1d：用于线性层（nn.Linear）后的 2D 张量 [batch_size, features]。

BatchNorm2d：用于卷积层（nn.Conv2d）后的 4D 张量 [batch_size, channels, height, width]。
```

```python
self.features = nn.Sequential(
    # 卷积块1
    nn.Conv2d(3, 64, kernel_size=3, padding=1),
    nn.BatchNorm2d(64),		# 上一层的输出channels为64
    nn.ReLU(),
    nn.MaxPool2d(2),
    )
self.classifier = nn.Sequential(
    nn.Linear(128 * 8 * 8, 256),
    nn.BatchNorm1d(256),	# 上一层的输出channels为256
    nn.ReLU(),
    nn.Linear(256, 10),
)
```

**Batch Normalization (BN)：**

归一化维度：对所有样本**在同一特征维上计算均值和方差**，然后对该特征维的所有样本值做归一化。

**Layer Normalization (LN)：**

```py
nn.LayerNorm()
```

归一化维度：**对一个样本的所有特征一起计算均值和方差**，将该单样本内部的特征进行标准化。**不会跨样本求统计量**，每个样本独立计算自己的均值和方差。

### 10、层的合并

#### Sequential

将上述几种层合在一起

```python
class my_module(nn.Module):
    def __init__(self):
        super(my_module,self).__init__()
        self.model1 = Sequential(
            Conv2d(3, 32, 5, padding=2, stride=1),
            MaxPool2d(2),
            Conv2d(32, 32, 5, padding=2, stride=1),
            MaxPool2d(2),
            Conv2d(32, 64, 5, padding=2, stride=1),
            MaxPool2d(2),
            Flatten(),	# 将输入的tensor展平，shape变成(batch_size, -1)
            Linear(1024, 64),
            Linear(64, 10)
        )

    def forward(self, x):
        x = self.model1(x)	# 经过建立的model计算
        return x
```

#### ModuleList

`ModuleList` 接收一个子模块（或层，需属于`nn.Module`类）的列表作为输入，然后也可以类似`List`那样进行append和extend操作

```python
net = nn.ModuleList([nn.Linear(784, 256), nn.ReLU()])
net.append(nn.Linear(256, 10)) # # 类似List的append操作
print(net[-1])  # 类似List的索引访问
print(net)
```

```python
Linear(in_features=256, out_features=10, bias=True)
ModuleList(
  (0): Linear(in_features=784, out_features=256, bias=True)
  (1): ReLU()
  (2): Linear(in_features=256, out_features=10, bias=True)
)
```

使用循环完成 forward函数的定义：

```python
class model(nn.Module):
  def __init__(self, ...):
    super().__init__()
    self.modulelist = ...
    ...
  def forward(self, x):
    for layer in self.modulelist:
      x = layer(x)
    return x
```

#### ModuleDict

接收一个子模块的字典作为输入。

```python
net = nn.ModuleDict({
    'linear': nn.Linear(784, 256),
    'act': nn.ReLU(),
})
net['output'] = nn.Linear(256, 10) # 添加
print(net['linear']) # 访问
```



### **测试网络模型的正确性**

```python
m1 = my_module()
print(m1)
input = torch.ones((64, 3, 32, 32))     # 测试神经网络的正确性
output = m1(input)
print(output.shape)
```

### **writer.add_graph()**将网络可视化

para1：网络对象

para2：任意的input

```python
writer = SummaryWriter("logs")
writer.add_graph(m1, input)
writer.close()
print("可视化完成！请运行命令：tensorboard --logdir=runs/model_vis")
```

### 查看每一层的输出shape

```python
model = my_module()
for layer in model.model1:         # 查看每一层输出的shape
    x = layer(x)
    print(f"{layer.__class__.__name__},   {x.shape}")
```



## 十一、训练过程

### 1、损失函数

损失函数：用于计算实际输出和目标之间的差距

##### L1Loss()

计算输入与目标的差的绝对值之和

```python
# L1Loss()
loss = nn.L1Loss()
result = loss(output, labels)	# output和labels必须有相同的shape
```

##### MSELoss()

计算输出与标签的平方差之和

<img src="./pytorch学习.assets/QQ20250512-172525.png" style="zoom:80%;" />

默认`reduction=‘mean’`，即求L2范数的均值。

![](./pytorch学习.assets/QQ20250512-172532.png)

```python
# MSELoss()
loss_mse = nn.MSELoss()
loss = loss_mse(output, labels)		# loss.shape=(1,)
```

##### CrossEntropyLoss()

适用于分类问题

```python
# 交叉熵
loss_cross = nn.CrossEntropyLoss()
loss = loss_cross(output, labels)     
```

**(1) 输入未归一化的分数（Logits）**

假设模型输出的原始分数（logits）为向量 $x=[x1,x2,...,xC]$，其中 C 是类别数（如词汇表大小）。

**(2) 计算Softmax概率**

将logits通过Softmax转换为概率分布：
$$
{p_i} = \frac{{\exp ({x_i})}}{{\sum\nolimits_{j = 1}^C {\exp ({x_j})} }}
$$
得到  **$ p=[p_0, p_1, ... p_{C-1}] $**

**(2) 计算负对数似然**

对于真实类别 y（整数索引），损失值为：
$$
loss =  - \log ({p_y})
$$
例如真实标签 y = 1， 则计算 $ -log(p_1)$

**(3) 计算交叉熵损失**

对于批量数据（假设batch_size = N）
$$
CrossEntropyLoss = \frac{1}{N}\sum\limits_{k = 1}^N { - \log (p_{yk}^{(k)})}
$$
其中 $ {p_{yk}^{(k)}}$是第 k 个样本的真实类别 y 的概率。

```
#例如，有2个样本，3个类别 (N=2, C=3)
经过softmax得到的概率，和标签
[0.3, 0.5, 0.2]   y=1
[0.1, 0.5, 0.4]   y=0
[0.2, 0.2, 0.6]   y=2
CrossEntropyLoss = 1/3 * (-log(0.5)-log(0.1)-log(0.6))
```

```python
def crossEntropy(output, target):
    prop = F.softmax(output, dim=1)
    cross_loss = 0.
    for i in range(target.shape[0]):
        loss = -torch.log(prop[i, target[i].item()])
        cross_loss += loss
    return cross_loss / target.shape[0]
```

**输入：**

**output：输出各个类别的置信度logits**

形状为 `(N, C)` 或 `(N, C, d1, d2, ...)`，其中：

- *N*：batch_size。
- *C*：类别数。
- `d1, d2, ...`：可选的额外维度（如序列长度、图像尺寸等）。

**target：该样本真实是哪一类**

- 形状为 `(N)` 或 `(N, d1, d2, ...)`，每个值是类别索引（`0 ≤ target[i] ≤ C-1`）, 或者是类别概率。

```python
loss = nn.CrossEntropyLoss()
m1 = my_module()
for data in dataloader:
    imgs, targets = data
    outputs = m1(imgs)			# outputs:(N,C,H,W)
    result_loss = loss(outputs,targets)		# targets:(N,)
```

##### BCELoss() 

 **二元交叉熵损失**

```python
criterion = nn.BCELoss()  # 二元交叉熵损失
```

### 2、优化器

```python
optim = torch.optim.SGD(m1.parameters(), momentum=0.9, weight_decay=0.001, lr=0.01)
# 参数：神经网络对象的parameters， 动量系数，正则化系数，学习率
# momentum，用于加速收敛并减少训练过程中的振荡
```

### 3、现有网络模型的使用

**调用现成的网络**

```python
import torchvision.models as models
resnet18 = models.resnet18()
# resnet18 = models.resnet18(pretrained=False)  等价于与上面的表达式
alexnet = models.alexnet()
vgg16 = models.vgg16()
squeezenet = models.squeezenet1_0()
densenet = models.densenet161()
inception = models.inception_v3()
googlenet = models.googlenet()
shufflenet = models.shufflenet_v2_x1_0()
mobilenet_v2 = models.mobilenet_v2()
mobilenet_v3_large = models.mobilenet_v3_large()
mobilenet_v3_small = models.mobilenet_v3_small()
resnext50_32x4d = models.resnext50_32x4d()
wide_resnet50_2 = models.wide_resnet50_2()
mnasnet = models.mnasnet1_0()
```

[VGG — Torchvision 0.17 documentation (pytorch.org)](https://pytorch.org/vision/stable/models/vgg.html)

```python
# 加载网络模型
vgg16 = torchvision.models.vgg16(pretrained=False)	
vgg16_true = torchvision.models.vgg16(pretrained=True)
print(vgg16_true)
```

pretrained=True：模型参数在某个数据集上训练好了，否则为初始参数

```python
# 在原有的网络中增加一个线性层
vgg16_true.classifier.add_module(name='add_linear',module=nn.Linear(1000,10))
print(vgg16_true)
# 对原网络模型的第6层进行修改
vgg16.classifier[6] = nn.Linear(4096,10)
print(vgg16)
```

### 4、网络模型的保存与加载

torch.save()

para1：模型

para2：模型保存路径

```py
vgg16 = torchvision.models.vgg16(pretrained=False)
# 保存方式1
# 保存模型结构+模型参数
torch.save(vgg16, "vgg16_method1.ptd")
# 加载模型，方式1
model = torch.load("vgg16_method1.ptd")
```

```python
# 保存方式2
# 保存模型参数，以字典的方式
torch.save(vgg16.state_dict(),"vgg16_method2.pth")
# 加载方式2
vgg16 = torchvision.models.vgg16(pretrained=False)
vgg16.load_state_dict(torch.load("vgg16_method2.pth"))
```



### 5、断点保存与恢复训练

**保存：**

```python
# 保存模型权重，优化器参数，训练的epoch数、训练的loss，优化器的参数，动态调整学习策略
torch.save({
        'model_state_dict': model.state_dict(),
        'optimizer': optimizer.state_dict(),
        'epoch': epoch,
    	'loss': loss,
        'lr_scheduler': lr_scheduler.state_dict(),		# 可选
        'args': args,									# 可选
    }, checkpoint_path)
```

```python
    def save_check_point(self, model, optimizer, epoch, loss, checkpoint_dir):
        """设置断点保存"""
        # 确保目录存在
        os.makedirs(checkpoint_dir, exist_ok=True)
        # 保存路径
        checkpoint_path = os.path.join(checkpoint_dir, f"checkpoint_epoch_{epoch}.pt")
        torch.save({
            'model_state_dict': model.state_dict(),
            'optimizer_state_dict': optimizer.state_dict(),
            'epoch': epoch,
            'loss': loss,
        }, checkpoint_path)
        print(f"Checkpoint saved to {checkpoint_path}")
```

**读取：**

```python
checkpoint = torch.load(checkpoint_path)
model.load_state_dict(checkpoint['model'])		# 模型权重
optimizer.load_state_dict(checkpoint['optimizer'])		# 优化器参数
epoch = checkpoint['epoch']		# epoch数
loss = checkpoint['loss']		# loss损失
lr_scheduler.load_state_dict(checkpoint['lr_scheduler'])	# 动态调整学习策略
args = checkpoint['args']		# 命令行参数
```

```python
    def load_check_point(self, model, optimizer, checkpoint_path):
        """加载检查点"""
        if os.path.isfile(checkpoint_path):
            check_point = torch.load(checkpoint_path)
            model.load_state_dict(check_point['model_state_dict'])
            optimizer.load_state_dict(check_point['optimizer_state_dict'])
            epoch = check_point['epoch']
            loss = check_point['loss']
            print(f"Checkpoint loaded from {checkpoint_path}, epoch: {epoch}, loss: {loss:.4f}")
            return epoch, loss
        else:
            print(f"No checkpoint found at {checkpoint_path}")
            return None, None
```

**恢复训练：**

```python
def train(self):
    self.model.train()  # 设置模型为训练模式
    start_epoch = 0
    if self.resume == True:
        start_epoch, _ = self.load_check_point(self.model, self.optimizer, self.checkpoint_path)
    for epoch in range(start_epoch, self.num_epochs):
        ...
```



### 6、权重初始化

```python
import torch.nn as nn
```

**Xavier/Glorot 初始化**（适合tanh/sigmoid）

```python
nn.init.xavier_uniform_(layer.weight)     # 均匀分布
nn.init.xavier_normal_(layer.weight)      # 正态分布
```

**Kaiming/He 初始化**（适合ReLU族）

```python
nn.init.kaiming_uniform_(layer.weight, mode='fan_in', nonlinearity='relu')
nn.init.kaiming_normal_(layer.weight, mode='fan_out', nonlinearity='leaky_relu', a=0.1)
```

**正交初始化**，常数初始化

```python
# 正交初始化（适合RNN）
nn.init.orthogonal_(layer.weight)
# 常数初始化
nn.init.constant_(layer.bias, 0.1)       # 偏置初始化为0.1
```



```python
def init_weights(m):
    # 线性层
    if isinstance(m, nn.Linear):		
        nn.init.xavier_normal_(m.weight)	# xavier正态分布
        nn.init.constant_(m.bias, 0)		# 常数初始化
    # 卷积层    
    elif isinstance(m, nn.Conv2d):		
        nn.init.kaiming_normal_(m.weight, mode='fan_out', nonlinearity='relu')	# kaming初始化
        if m.bias is not None:
            nn.init.constant_(m.bias, 0)			# 常数初始化
    # LSTM
    elif isinstance(m, nn.LSTM):					
        for name, param in m.named_parameters():
            if 'weight_ih' in name:
                nn.init.xavier_uniform_(param.data)		# xavier均匀分布
            elif 'weight_hh' in name:
                nn.init.orthogonal_(param.data)			# 正交初始化
            elif 'bias' in name:
                param.data.fill_(0)

model = YourNetwork()
model.apply(init_weights)  # 递归应用初始化函数
```



### 7、监测梯度变化

```python
def log_gradients(model, step):
    gradients = {}
    for name, param in model.named_parameters():
        if param.grad is not None:
            # 计算各种梯度统计量
            gradients.update({
                f"gradients/{name}_max": param.grad.max().item(),		# 最大值
                f"gradients/{name}_min": param.grad.min().item(),		# 最小值
                f"gradients/{name}_norm": torch.norm(param.grad).item()		# norm范数
            })
    wandb.log(gradients, step=step)
```

```python
# 在训练循环中调用
for epoch in range(epochs):
    for batch_idx, (data, target) in enumerate(train_loader):
        # ...前向传播和损失计算...
        loss.backward()
        log_gradients(model, global_step)
        optimizer.step()
```

**观测依据：**

1. **梯度消失**：
   - 所有层梯度接近0
   - 解决方案：检查激活函数，调整初始化
2. **梯度爆炸**：
   - 梯度值突然增大
   - 解决方案：梯度裁剪(`torch.nn.utils.clip_grad_norm_`)
3. **层间梯度不平衡**：
   - 某些层梯度大，某些层梯度小
   - 解决方案：调整网络结构或学习率



### 8、设置随机数种子

**设置随机种子（Seed）以保证实验的可重复性**，确保在 PyTorch 和相关库（如 NumPy、Python 内置随机模块）中生成的随机结果在不同运行时保持一致。

```python
def set_seed(seed):
    torch.manual_seed(seed)		# 设置 PyTorch 的 CPU 随机种子
    torch.cuda.manual_seed_all(seed)	# 设置 PyTorch 的 所有 GPU 的随机种子
    random.seed(seed)	# 设置 Python 内置 random 模块的随机种子
    np.random.seed(seed)	# 设置 NumPy 的随机种子
    torch.backends.cudnn.benchmark = False	# 关闭 CuDNN 的自动优化器
    torch.backends.cudnn.deterministic = True	# 启用 CuDNN 的确定性模式

set_seed(seed = 42)
```



### 9、动态调整学习率

#### **1. 基础学习率调度器**

##### **(1) `StepLR`**

**功能**：每隔固定步数（epoch）将学习率乘以 `gamma`。
**公式**：

![image-20250711222318836](./pytorch学习.assets/image-20250711222318836.png)

```python
from torch.optim import SGD
from torch.optim.lr_scheduler import StepLR

optimizer = SGD(model.parameters(), lr=0.1)
scheduler = StepLR(optimizer, step_size=30, gamma=0.1)  # 每30个epoch学习率×0.1
```

##### **(2) `MultiStepLR`**

**功能**：在指定 epoch 位置（如 `[50, 100]`）调整学习率。
**适用场景**：非均匀调整学习率（如分段训练）。

```python
scheduler = MultiStepLR(optimizer, milestones=[50, 100], gamma=0.1)
```

##### **(3) `ExponentialLR`**

**功能**：每个 epoch 学习率按指数衰减。
**公式**：

![image-20250711222303035](./pytorch学习.assets/image-20250711222303035.png)

```python
scheduler = ExponentialLR(optimizer, gamma=0.95)  # 每epoch衰减5%
```



#### 2.自适应学习率调度器

##### (1)**`ReduceLROnPlateau`**

**功能**：当监控的指标（如验证损失）停止改善时，自动降低学习率。
**关键参数**：

- `mode`：`min`（监控指标越小越好，如损失）或 `max`（越大越好，如准确率）。
- `factor`：学习率衰减系数（如 `0.1`）。
- `patience`：等待多少个 epoch 无改善后触发调整。
- 新学习率 = 当前学习率 * factor

```python
scheduler = ReduceLROnPlateau(optimizer, mode='min', factor=0.1, patience=10)

for epoch in range(100):
    train_loss = train(...)
    val_loss = validate(...)
    scheduler.step(val_loss)  # 根据验证损失调整学习率
```

##### **(2) `CosineAnnealingLR`**

**功能**：按余弦函数周期调整学习率，适合跳出局部最优。
**公式**：

![image-20250727164254728](./pytorch学习.assets/image-20250727164254728.png)

**参数**：

- `T_max`：半周期长度（epoch 数）。
- `eta_min`：学习率下降的最小值。

**参数设置：**

| `T_max`   | 总 epoch 的 1/2~1 | 单周期训练：`T_max`=总 epoch；多周期：`T_max`=总 epoch/周期数。 |
| --------- | ----------------- | ------------------------------------------------------------ |
| `eta_min` | `1e-5` ~ `1e-3`   | 根据任务敏感性调整：分类任务可略高（如 `1e-4`），生成任务可更低（如 `1e-6`）。 |

```python
scheduler = CosineAnnealingLR(optimizer, T_max=50, eta_min=1e-5)  # 每50个epoch完成一个周期

for epoch in range(100):
    train(...)
    scheduler.step()  # 更新学习率
```



#### 使用示例：

**在每个 epoch 之后更新学习率。**

```python
optimizer = torch.optim.Adam(model.parameters(), lr=0.001)
scheduler = CosineAnnealingLR(optimizer, T_max=100)

for epoch in range(100):
    for images, labels in train_loader:
        train(...)
        val_loss = validate(...)
    	...
    # 更新学习率
    scheduler.step()
    # 打印当前学习率
    print(f"Epoch {epoch}, LR: {optimizer.param_groups[0]['lr']}")
```



### 8、完整的训练套路(CNN)

#### （1）准备数据集

```python
# 1. 数据预处理
transform = transforms.Compose([
    transforms.ToTensor(),  # 转为张量
    transforms.Normalize((0.5,), (0.5,))  # 归一化到 [-1, 1]
])
```

```py
train_data = torchvision.datasets.CIFAR10("./data",train=True,
                                          transform=transform=transform, 
                                          download=True)
test_data = torchvision.datasets.CIFAR10("./data",train=False,
                                          transform=transform, 
                                          download=True)
```

```python
# 数据集的长度
train_data_size = len(train_data)
print("训练集长度:{}".format(train_data_size))
test_data_size = len(test_data)
print("测试集长度:{}".format(test_data_size))
```

#### （2）加载Dataloader

```python
train_dataloader = DataLoader(train_data,batch_size=64, shuffle=True)
test_dataloader = DataLoader(test_data,batch_size=64, shuffle=False)
```

#### （3）搭建神经网络

```python
class my_model(nn.Module):
    def __init__(self):
        super(my_model,self).__init__()
        self.cnn_layer = nn.Sequential(
            nn.Conv2d(1, 32, kernel_size=3, stride=1, padding=1),  # 卷积
            nn.ReLU(),		# 激活
            nn.MaxPool2d(kernel_size=2),	# 最大池化
            nn.Conv2d(32, 64, kernel_size=3, stride=1, padding=1),  # 卷积
            nn.ReLU(),		# 激活
            nn.MaxPool2d(kernel_size=2),	# 最大池化
            nn.Flatten()	# 展平
        )
        self.fc = nn.Sequential(
            nn.Linear(3136, 128),    	# 全连接
            nn.ReLU(),
            nn.Linear(128, 10)           # 10 个类别
        )

    def forward(self,x):
        x = self.cnn_layer(x)
        x = self.fc(x)
        return x
```

```python
# 测试模型正确性
if __name__ == '__main__':
    m1 = my_model()
    input = torch.ones(64,1,32,32)
    output = m1(input)
    print(output.shape)
```

```python
# 创建网络模型
model = my_model()
```

#### （4）损失函数

```python
criterion = nn.CrossEntropyLoss()
```

#### （5）创建优化器

```python
learn_rate = 0.001
optimizer = torch.optim.SGD(m1.parameters(),lr=learn_rate)
```

#### （6）设置训练网络的参数

```python
# 训练轮数
num_epochs = 10
```

#### （7）训练

```python
for epoch in range(num_epochs):
    # ========训练阶段=======
    model.train()
    total_loss = 0
    for images, labels in train_loader:
        outputs = model(images)  # 前向传播
        loss = criterion(outputs, labels)  # 计算损失

        optimizer.zero_grad()  # 清空梯度
        loss.backward()  # 反向传播
        optimizer.step()  # 更新参数
        total_loss += loss.item()
    # ========验证阶段=======
    model.eval()   
    val_loss = 0
    correct = 0
    total = 0
    with torch.no_grad():
        for images, labels in valid_loader:
            outputs = model(images)  # 前向传播
            loss = criterion(outputs, labels)  # 计算损失
            val_loss += loss
            _, predicted = torch.max(outputs, 1)    # 获取预测类别
            total += labels.size(0)
            correct += (predicted == labels).sum().item()	

    train_loss = train_loss / len(train_loader)
    val_loss = val_loss / len(valid_loader)
    val_acc = 100 * correct / total					# 计算正确率
    print(f"Epoch [{epoch+1}/{self.num_epochs}], "
        f"Train Loss: {train_loss:.4f}, "
        f"Val Loss: {val_loss:.4f}, "
        f"Val Acc: {val_acc:.2f}%")
    
torch.save(model.state_dict(),"m1_{}.pth".format(epoch))	# 保存模型
```

```python
# 模型测试
model.eval()  # 设置模型为评估模式
correct = 0
total = 0
with torch.no_grad():  # 关闭梯度计算
    for images, labels in test_loader:
        outputs = model(images)
        _, predicted = torch.max(outputs, 1)	# 所有输出中的最大概率
        total += labels.size(0)
        correct += (predicted == labels).sum().item()
accuracy = 100 * correct / total
print(f"Test Accuracy: {accuracy:.2f}%")
```



#### （8）使用gpu训练

```python
# 定义训练的设备
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
print(device)
```

```python
# 神经网络模型
net = torchvision.models.resnet18(resnet.BasicBlock)
net = net.to(device) 
```

```python
# 损失函数
loss_fn = nn.MSELoss()
loss_fn = loss_fn.to(device)
```

```python
# 训练数据
imgs = imgs.to(device)
targets = targets.to(device)
```

```python
# 测试数据
imgs = imgs.to(device)
targets = targets.to(device)
```

打开jupyter

在终端执行

```
jupyter notebook
```



## 十二、目标检测

### 1、基本概念：

#### 边缘框bounding box

定义

```
(left_up_x, left_up_y, right_down_x, right_down_y)
(center_x, center_y, width, height)
```

<img src="./pytorch学习.assets/image-20250719150247314.png" alt="image-20250719150247314" style="zoom:67%;" />

目标检测数据集：COCO数据集

<img src="./pytorch学习.assets/image-20250719150527980.png" alt="image-20250719150527980" style="zoom:50%;" />

```
标注txt文件示例：
"image_dog.png" 14 140.5 129.1 256.5 270.9
```

**边界框格式转换**

```python
def box_corner_to_center(boxes):
    """从（左上，右下）转换到（中间，宽度，高度）"""
    x1, y1, x2, y2 = boxes[:, 0], boxes[:, 1], boxes[:, 2], boxes[:, 3]
    cx = (x1 + x2) / 2
    cy = (y1 + y2) / 2
    w = x2 - x1
    h = y2 - y1
    boxes = torch.stack((cx, cy, w, h), axis=-1)
    return boxes

def box_center_to_corner(boxes):
    """从（中间，宽度，高度）转换到（左上，右下）"""
    cx, cy, w, h = boxes[:, 0], boxes[:, 1], boxes[:, 2], boxes[:, 3]
    x1 = cx - 0.5 * w
    y1 = cy - 0.5 * h
    x2 = cx + 0.5 * w
    y2 = cy + 0.5 * h
    boxes = torch.stack((x1, y1, x2, y2), axis=-1)
    return boxes
```

```python
# (左上x,左上y,右下x,右下y)
dog_bbox, cat_bbox = [60.0, 45.0, 378.0, 516.0], [400.0, 112.0, 655.0, 493.0]
boxes = torch.tensor([dog_bbox, cat_bbox])
# 从(左上x,左上y,右下x,右下y)，转为（中间，宽度，高度）
print(box_corner_to_center(boxes))
```

**边界框绘制**

```python
import matplotlib.pyplot as plt
import matplotlib.patches as patches
def bbox_to_rect(image, bbox, color):
    # 绘制边界框, bbox=(左上x,左上y,右下x,右下y)
    _, ax = plt.subplots()
    ax.imshow(image)
    rect = patches.Rectangle(
        (bbox[0], bbox[1]), bbox[2]-bbox[0], bbox[3]-bbox[1],     # (x,y)为左上角，width和height为宽高
        linewidth=2, edgecolor=color, facecolor='none'    # 边框红色，无填充
    )
    ax.add_patch(rect)

image = plt.imread("data/image.png")
bbox_to_rect(image, dog_bbox, 'b')
plt.show()
```

### 2、数据集

COCO数据集下载地址：https://cocodataset.org/#download

#### 加载COCO数据集

```
# 安装coco处理工具
pip install pycocotools 
```

```python
from torchvision.datasets import CocoDetection
import torchvision.transforms as transforms
# 数据集路径
data_dir = "dataset/coco"
ann_file = f"{data_dir}/annotations_trainval2017/annotations/instances_val2017.json"  # 标注文件
img_dir = f"{data_dir}/val2017"                             # 图像文件夹
coco_dataset = CocoDetection(
    root=img_dir,
    annFile=ann_file,
    transform=transforms.ToTensor()
)

# 获取第i个样本（返回图像和标注列表）
img, targets = coco_dataset[0]
print(f"图像数目: {len(coco_dataset)}")
print("图像形状:", img.shape)  # [C, H, W]
print("标注数量:", len(targets))    # 边界框数
print("示例标注:", targets[0])  # 每个标注是一个字典
```

#### **标注字典实例**

```python
{
    "id": int,             # 标注ID
    "image_id": int,       # 图像ID
    "category_id": int,    # 类别ID（对应categories中的id）
    "bbox": [x, y, w, h],  # 边界框（左上角x, y, 宽,  高）
    "area": float,         # 区域面积
    "segmentation": list,  # 分割多边形坐标
    "iscrowd": 0 or 1      # 是否拥挤区域
}
```

#### 可视化标注

```python
def plot_coco_sample(dataset, idx):
    """可视化coco数据集标注"""
    img, targets = dataset[idx]
    img = img.permute(1,2,0).numpy()
    fig, ax = plt.subplots(1)
    ax.imshow(img)
    for i in range(len(targets)):
        x1, y1, w, h = targets[i]['bbox']
        label_id = targets[i]['category_id']
        rect = patches.Rectangle(
            (x1, y1), w, h,     # (x,y)为左上角，width和height为宽高
            linewidth=2, edgecolor='r', facecolor='none'    # 边框红色，无填充
        )
        ax.add_patch(rect)
        ax.text(x1, y1, f"Class {label_id}", color='white', backgroundcolor='red')
    plt.axis('off')
    plt.show()
```

```python
plot_coco_sample(dataset, 0)
```

<img src="./pytorch学习.assets/image-20250720154753741.png" alt="image-20250720154753741" style="zoom: 67%;" />

### 3、锚框

**锚框是一系列的真值边缘框的可能选项。**

<img src="./pytorch学习.assets/image-20250720160522488.png" alt="image-20250720160522488" style="zoom:50%;" />

#### IoU交并比

计算两个框之间的相似度。

- 0表示无重叠，1表示重合。

<img src="./pytorch学习.assets/image-20250720160902028.png" alt="image-20250720160902028" style="zoom:50%;" />

<img src="./pytorch学习.assets/image-20250720160925373.png" alt="image-20250720160925373" style="zoom:50%;" />



#### 赋予锚框标号

- 生成大量的锚框
- **每个锚框是一个训练样本**
- 将每个锚框，要么标注成背景，要么关联上一个真实的边缘框。
- 为了训练目标检测模型，我们需要每个锚框的***类别***（class）和***偏移量***（offset）标签
- **类别**：与锚框相关的对象的类别。
- **偏移量**：真实边界框相对于锚框的偏移量。
- 根据预测的偏移量调整它们的位置以获得预测的边界框





#### 非极大值抑制NMS

**NMS用于合并相似的预测：**

- 选中锚框中属于非背景的，**最大的预测值(置信度)**
- 若有其他的锚框，与最大值锚框的**IoU交并比大于threshold的，则进行去除。**
- 重复以上过程，使得最终**每个锚框仅预测一个边缘框**。

<img src="./pytorch学习.assets/image-20250720162736309.png" alt="image-20250720162736309" style="zoom:67%;" />





## 十二、循环神经网络

### 1、序列模型

**时间维度上的数据**。

- 从时间 t 观察到 $x_t$ ，那么得到 T 个不独立的随机变量。

$ (x_1, ..., x_T) ～ p(X) $ 

<img src="./pytorch学习.assets/QQ20250512-172722.png" style="zoom:67%;" />

对条件概率进行建模

<img src="./pytorch学习.assets/QQ20250512-172728.png" style="zoom:80%;" />

**自回归模型：基于过去发生的 $ x_1，... x_{t-1} $ ，去预测未来的数据。**

建模方式：

（1）马尔可夫假设

假设当前数据只跟过去 $ τ $  个 数据相关。

<img src="./pytorch学习.assets/QQ20250512-172834.png" style="zoom:80%;" />

（2）**潜变量**

引入**潜变量 $h_t$** 来表示过去的信息 **$ h_t = f(x_1, ... , x_{t-1}) $**

这样有 **$ x_t = p(x_t | h_t) $** 。

<img src="./pytorch学习.assets/QQ20250512-172857.png" style="zoom:67%;" />

### 2、文本预处理

#### (1) 文本清洗与分词

**文本清洗**：小写化，移除标点符号，将数字替换为`<NUM>`

```python
def clean_text(text):
    text = text.lower()  # 小写化
    text = re.sub(r'[^\w\s]', '', text)  # 移除非字符，非空格，即移除标点符号
    text = re.sub(r'\d+', '<NUM>', text)  # 替换数字
    return text
```

**分词**：将文本行(字符串)，按单词划分开，形成一个列表，每个元素为1个单词

```python
from torchtext.data.utils import get_tokenizer
def tokenize(self, text):
    tokenizer = get_tokenizer('basic_english')
    return tokenizer(text)
```

```python
# 示例数据
corpus = [
    "I love NLP!",
    "PyTorch is awesome."
]
cleaned_corpus = [clean_text(text) for text in corpus]
tokenized_corpus = [tokenize(text) for text in cleaned_corpus]

print(f"清洗结果: {cleaned_corpus}")
print(f"分词结果: {tokenized_corpus}")
>>清洗结果: ['i love nlp', 'pytorch is awesome']
>>分词结果: [['i', 'love', 'nlp'], ['pytorch', 'is', 'awesome']]
```

#### (2) 词表Vocabulary

**根据每个唯一词元的出现频率，为其分配一个数字索引。构成一个字典Vocabulary。**

很少出现的词元可以移除。

```python
def Vocab(corpus):
    vocab = Counter(tokens)
    vocab = sorted(vocab.items(), key=lambda x: x[1], reverse=True)
    vocab = {word: i + 2 for i, (word, _) in enumerate(vocab)}  # 一个字典，元素是('token': id)
    vocab['<pad>'] = 0
    vocab['<unk>'] = 1
   data_idx = [vocab.get(token, vocab['<unk>']) for token in tokens]      # tokens对应的索引
    idx_to_token = {vocab[token]: token for token in vocab.keys()}
    return vocab, idx_to_token, data_idx
```

```python
vocab, idx_to_token, data_idx = Vocab(tokenized_corpus)
```

```python
print(f"构建的vocabulary: {vocab}, idx_to_token:{idx_to_token}")
>>构建的vocabulary: {'<pad>': 0, '<unk>': 1, 'the': 2, 'to': 3, 'and': 4, 'of': 5, 'in': 6, 'robotic': 7, 'a': 8, 'arm': 9, 'with': 10}

>>idx_to_token: {2: 'the', 3: ',', 4: 'to', 5: 'and', 6: 'of', 7: 'in', 8: 'robotic', 9: 'a', 10: 'arm'}

# <unk>代表未知词元
# vocab中的词元按出现频次进行排序，出现频次高的id小
```

#### (3) 处理整合

```python
# 3.处理整合
def text_preprocess(self, max_tokens=-1):
    # 1.文本清理
    cleaned_corpus = [self.clean_text(text) for text in self.corpus]
    
    # 2.分词
    tokenized_corpus = [self.tokenize(text) for text in cleaned_corpus]
    
    # 将2维列表变成1维
    if len(tokenized_corpus) == 0 or isinstance(tokenized_corpus[0], list):
        tokenized_corpus = [token for line in tokenized_corpus for token in line]
    # 限定最大tokens数    
    tokenized_corpus = tokenized_corpus[:max_tokens]
    # print(f"清洗结果: {cleaned_corpus}")
    # print(f"分词结果: {tokenized_corpus}")
    
    # 二元语法
    bi_token = [pair for pair in zip(tokenized_corpus[:-1], tokenized_corpus[1:])]
    # 三元语法
    tri_token = [triple for triple in zip(tokenized_corpus[:-2], tokenized_corpus[1:-1], tokenized_corpus[2:])]
    
    # 构建vocab
    vocab,idx_to_token, data_idx = self.create_vocab(tokenized_corpus)
    return tokenized_corpus, vocab, idx_to_token, data_idx
```



### 3、语言模型

**给定文本序列 $ x_1, ...，x_T $，语言模型的目标是估计联合概率 $p(x_1，...，x_T) $ ，即这一文本序列出现的概率。**

应用：

<img src="./pytorch学习.assets/QQ20250512-173000.png" style="zoom: 67%;" />

#### （1）N元语法

当序列很长时，常使用 n 元语法来计算联合概率。

- **一元语法**：(各个词之间独立)

<img src="./pytorch学习.assets/QQ20250512-173026.png" style="zoom:67%;" />

- **二元语法**：($x_{i+1}$ 只和 $x_i$ 有关)

<img src="./pytorch学习.assets/QQ20250512-173032.png" style="zoom:67%;" />

- **三元语法**：($x_{i+1}$ 只和 $x_i$，$x_{i-1}$  有关)

<img src="./pytorch学习.assets/QQ20250512-173038.png" style="zoom:80%;" />

**使用 n 元语法计算出现频次**：

```python
# 二元语法
bi_token = [pair for pair in zip(tokenized_corpus[:-1], tokenized_corpus[1:])]
# 三元语法
tri_token = [triple for triple in zip(tokenized_corpus[:-2], tokenized_corpus[1:-1], tokenized_corpus[2:])]
# 构建vocab
vocab = Vocab(tri_token)
# 输出频次最高的前3个
print(f"(token, freq): {vocab[:3]}")
```

```
>> [(('robots', 'have', 'become'), 1), (('have', 'become', 'indispensable'), 1), (('become', 'indispensable', 'core'), 1)]
```



#### （2）生成小批量数据

**算法1：随机采样策略**

**在长为 N 的序列中，随机抽取长为 T 的数据，作为特征 X，即特征的下标为[k, k+T]**

![](./pytorch学习.assets/QQ20250512-173334.png)

**标签 Y 则是移位了一个词元的X，下标为[k+1, k+T+1].**

#### （3）创建数据集

```python
class LMDataset(Dataset):
    def __init__(self, corpus, seq_length):
        self.corpus = corpus			# 读取的语料
        self.seq_length = seq_length	# 序列长度
        _, self.vocab, self.idx_to_token, self.data = self.text_preprocess()
        self.vocab_size = len(self.vocab)

    def __len__(self):
        return len(self.data) - self.seq_length

    def __getitem__(self, idx):
        x = self.data[idx : idx + self.seq_length]
        y = self.data[idx+1 : idx + self.seq_length + 1]
        return torch.tensor(x), torch.tensor(y)
```

得到的`self.data`是`vocab`中的索引，长度为`self.seq_length`

例如：

```py
# 示例数据
with open("data.txt", 'r') as f:
    corpus = f.readlines()
dataset = LMDataset(corpus, 5)
dataloader = DataLoader(dataset, batch_size=32, drop_last=True, shuffle=True)

dataset[0]:
(tensor([46, 47, 48, 49, 50]), tensor([47, 48, 49, 50, 51]))
```

**NLP的4个典型应用**

（1）文本分类

（2）文本生成

（3）语音识别

（4）机器翻译



### 4、RNN

（1）结构

<img src="./pytorch学习.assets/QQ20250512-173412.png" style="zoom:67%;" />

- 更新隐藏状态：<img src="./pytorch学习.assets/QQ20250512-173422.png" style="zoom:67%;" />
- 输出：<img src="./pytorch学习.assets/QQ20250512-173428.png" style="zoom:67%;" />

- RNN 的输出 $o_t$ 取决于当前的输入 $x_t$ 和前一时间的隐变量 $h_{t-1}$



（2）困惑度

衡量一个语言模型的好坏：

<img src="./pytorch学习.assets/QQ20250512-173440.png" style="zoom:80%;" />

困惑度 **perplexity= exp(π)**

- p：语言模型的概率
- $x_t$ ：真实词

- perplexity = 1，预测非常准确；perplexity=∞，预测非常差。



#### (1) 代码实现

**初始化隐藏状态**

```python
# 初始化隐藏状态 H
def init_rnn_state(batch_size, num_hiddens, device):
    return torch.zeros((batch_size, num_hiddens), device=device)
```

**定义模型**

```python
# 在一个时间步内计算隐藏状态H和输出Y
def rnn(inputs, state, params):
    # inputs的形状：(时间步数量，批量大小，词表大小)
    W_xh, W_hh, b_h, W_hq, b_q = params
    H, = state
    outputs = []
    # X的形状：(batch_size, vocab_size)
    for X in inputs:
        H = torch.tanh(torch.mm(X, W_xh) + torch.mm(H, W_hh) + b_h)
        Y = torch.mm(H, W_hq) + b_q
        outputs.append(Y)
    return torch.cat(outputs, dim=0), (H,)
```

#### (2) 文本生成任务

功能：输入前面几个字符，自动生成后面的文本。

**输入**

```python
输入X：
# x: (batch_size, seq_len)
```

**嵌入层**

```python
嵌入层：
self.embedding = nn.Embedding(input_size, embedding_dim)
# input_size 就是 vocab_size
# embedding_dim 就是特征维度
# 计算 x = self.embedding(x)  
# 输出(batch_size, seq_len, embedding_size)
```

**rnn层**

```python
rnn层:
self.rnn = nn.RNN(embedding_dim, hidden_size, num_layers, batch_first=True)
# num_layers: 隐藏层数
# 计算 out, hidden = self.rnn(x, hidden)  
# 输出out: (batch_size, seq_len, hidden_size)
# 适配全连接层的输入
out = out.reshape(out.size(0)*out.size(1), out.size(2))
```

**全连接层**

```python
# 全连接层
self.fc = nn.Linear(hidden_size, output_size)
# output_size 就是 vocab_size
# 计算 out = self.fc(out)  
# 输出 out: (batch_size*seq_len, output_size)
```

##### **网络结构**

```python
class SimpleRNN(nn.Module):
    def __init__(self, input_size, embedding_dim, num_layers, hidden_size, output_size):
        super(SimpleRNN, self).__init__()
        self.input_size = input_size            # vocab_size
        self.hidden_size = hidden_size
        self.num_layers = num_layers
        # 嵌入层
        self.embedding = nn.Embedding(input_size, embedding_dim)
        # RNN层
        self.rnn = nn.RNN(embedding_dim, hidden_size, num_layers, batch_first=True)
        # 全连接层
        self.fc = nn.Linear(hidden_size, output_size)

    def forward(self, x, hidden):
        x = self.embedding(x)        
        out, hidden = self.rnn(x, hidden)  
        out = out.reshape(out.size(0)*out.size(1), out.size(2))  
        out = self.fc(out)
        return out, hidden

    def init_rnn_state(self, batch_size, device):
        return torch.zeros((self.num_layers, batch_size, self.hidden_size),
                           dtype=torch.float32,device=device)
```

##### 训练

```python
def train(self, train_loader, batch_size):
    self.model.train()
    for epoch in range(self.num_epochs):
        total_loss = 0
        # 初始化隐变量
        hidden = self.model.init_rnn_state(batch_size,self.device)
        for inputs, labels in train_loader:
            inputs, labels = inputs.to(self.device), labels.to(self.device)
            hidden = hidden.detach()                    # 断开与之前计算图的连接
            # 前向传播计算
            outputs, hidden = self.model(inputs, hidden)
            loss = self.criterion(outputs, labels.view(-1))

            self.optimizer.zero_grad()
            loss.backward()
            self.optimizer.step()
            total_loss += loss.item()
        print(f"Epoch [{epoch+1}/{self.num_epochs}], Loss: {total_loss / len(train_loader):.4f}")
```

##### 测试

```python
def test(self, test_dataloader, batch_size, pth):
    self.model.eval()
    self.model.load_state_dict(torch.load(pth))
    total_loss = 0
    total_tokens = 0
    with torch.no_grad():
        hidden = self.model.init_rnn_state(batch_size,self.device)
        for inputs, targets in test_dataloader:
            inputs, targets = inputs.to(device), targets.to(device)
            # 前向传播，获取预测logits
            logits, hidden = model(inputs, hidden)
            hidden = hidden.detach()                    # 断开梯度连接
            loss = self.criterion(logits, targets.view(-1))
            # 累加损失和词数
            total_loss += loss.item() * targets.numel()  # 每个batch的loss × 词数
            total_tokens += targets.numel()  # 总词数

    avg_loss = total_loss / total_tokens        # 计算平均交叉熵损失
    perplexity = torch.exp(torch.tensor(avg_loss)).item()       # 计算困惑度
    print(f"Perplexity: {perplexity:.2f}")
```

##### 文本生成测试

```py
def generate_text(self, dataset, pth, start_text, length=1000):
    self.model.eval()
    self.model.load_state_dict(torch.load(pth))
    # 将起始字符串转换为索引   # (1, len(start_text))
    input_eval = [dataset.vocab.get(s) for s in start_text]   
    if len(input_eval) ==0:
        raise "Generate error. start_string doesnot exist."
    input_eval = torch.tensor(input_eval).unsqueeze(0).to(device)
    text_generated = []
    hidden = self.model.init_rnn_state(1,self.device)
    with torch.no_grad():
        for i in range(length):
            # 获取预测	# output:(len(start_text),output_size)
            output, hidden = self.model(input_eval, hidden)
            
            # 获取最后一个字符的logits	# (output_size,)
            logits = output[-1]
            probs = torch.softmax(logits, dim=-1)
            
            # 从概率分布中采样
            next_char_idx = torch.multinomial(probs, num_samples=1).item()
            
            # 添加到生成文本中
            text_generated.append(dataset.idx_to_token[next_char_idx])
            
            # 准备下一个输入
            input_eval = torch.tensor([[next_char_idx]]).to(device)
    return ' '.join(start_text) + " " + ' '.join(text_generated)

# 开头为'the'，生成100长度的文本
generate_text = p.generate_text(dataset, 'rnn.pth',['the'], 100)
print(f"generate_text: {generate_text}")
```



### 5、门控循环单元GRU

- 能关注的机制：重置门 **Rt**  
- 能遗忘的机制：更新门 **Zt**

<img src="./pytorch学习.assets/QQ20250512-173531.png" style="zoom:67%;" />

**候选隐状态：**

<img src="./pytorch学习.assets/QQ20250512-173537.png" style="zoom:67%;" />



**隐状态：**

<img src="./pytorch学习.assets/QQ20250512-173546.png" style="zoom:80%;" />

- 当 **Rt** 的元素全为 **0** 时，网络将之前时刻的记忆 $ H_{t-1}$ 完全遗忘，只看现在的输入 $X_t$ 。
- 当 **Zt** 的元素全为 **1** 时，隐状态 $H_t$ 完全复制之前时刻的 $H_{t-1}$，不作更新。



**门控循环单元：**

<img src="./pytorch学习.assets/QQ20250512-173609.png" style="zoom:67%;" />

<img src="./pytorch学习.assets/QQ20250512-173617.png" style="zoom:80%;" />

#### 代码实现

与RNN类似。

```python
self.input_size = input_size            # vocab_size
# 嵌入层
self.embedding = nn.Embedding(input_size, embedding_dim)
# GRU层
self.gru_layer = nn.GRU(embedding_dim, hidden_size, num_layers, batch_first=True)
# 全连接层
self.fc = nn.Linear(hidden_size, output_size)
```



### 6、LSTM 长短期记忆网络

- 忘记门：遗忘之前的记忆单元  $F_t$
- 输入门：决定是否忽略输入数据.   $I_t$
- 输出门：决定是否使用隐状态.   $O_t$ 

<img src="./pytorch学习.assets/QQ20250512-174910.png" style="zoom:67%;" />

**候选记忆单元：**

<img src="./pytorch学习.assets/QQ20250512-174933.png" style="zoom:67%;" />

**记忆单元：**

<img src="./pytorch学习.assets/QQ20250512-174938.png" style="zoom: 67%;" />

- 当 **Ft** 的元素全为 **0** 时，将之前的记忆单元全部遗忘。
- 当 **It** 的元素全为 **0** 时，将输入数据完全忽略。

**隐状态：**

<img src="./pytorch学习.assets/QQ20250512-174944.png" style="zoom: 67%;" />

- 当 **Ot** 的元素全为 **0** 时，没有隐状态输出。

<img src="./pytorch学习.assets/QQ20250512-175026.png" style="zoom:67%;" />

<img src="./pytorch学习.assets/QQ20250512-175010.png" style="zoom:67%;" />

#### (1) 代码实现

```python
def lstm(inputs, state, params):
    [W_xi, W_hi, b_i, W_xf, W_hf, b_f, W_xo, W_ho, b_o, W_xc, W_hc, b_c,
     W_hq, b_q] = params
    (H, C) = state
    outputs = []
    for X in inputs:
        I = torch.sigmoid((X @ W_xi) + (H @ W_hi) + b_i)
        F = torch.sigmoid((X @ W_xf) + (H @ W_hf) + b_f)
        O = torch.sigmoid((X @ W_xo) + (H @ W_ho) + b_o)
        C_tilda = torch.tanh((X @ W_xc) + (H @ W_hc) + b_c)
        C = F * C + I * C_tilda
        H = O * torch.tanh(C)
        Y = (H @ W_hq) + b_q
        outputs.append(Y)
    return torch.cat(outputs, dim=0), (H, C)
```

##### **初始化隐藏状态**

```python
def init_lstm_state(self, batch_size, device):
    h0 = torch.zeros((self.num_layers, batch_size, self.hidden_size),
                     device=device)
    c0 = torch.zeros((self.num_layers, batch_size, self.hidden_size), 		 
                     device=device)
    return (h0,c0)
```

##### **网络结构**

```python
# 嵌入层
self.embedding = nn.Embedding(input_size, embedding_dim)
# RNN层
self.lstm = nn.LSTM(embedding_dim, hidden_size, num_layers, batch_first=True)
# 全连接层
self.fc = nn.Linear(hidden_size, output_size)
```

##### **训练**

```py
def train(self, train_loader, batch_size):
    self.model.train()
    for epoch in range(self.num_epochs):
        total_loss = 0
        hidden = self.model.init_lstm_state(batch_size, self.device)
        for inputs, labels in train_loader:
            inputs, labels = inputs.to(self.device), labels.to(self.device)
            hidden = (hidden[0].detach(), hidden[1].detach())                 
            outputs, hidden = self.model(inputs, hidden)
            loss = self.criterion(outputs, labels.view(-1))

            self.optimizer.zero_grad()
            loss.backward()
            self.optimizer.step()
            total_loss += loss.item()
        print(f"Epoch [{epoch+1}/{self.num_epochs}], Loss: {total_loss / len(train_loader):.4f}")
```

### （2）预测简单序列

**预测一段正弦波曲线。**

##### 要点：

```python
# 用过去seq_length个点预测下一个点
for i in range(len(data) - seq_length):     
    self.X.append(data[i : i+seq_length])
    self.Y.append(data[i+seq_length])
```

```python
# 只取最后一个时间步的输出 
out, hidden = self.lstm(x.unsqueeze(-1), hidden)    
final_out = out[:, -1, :]              
out = self.fc(final_out)    
```

```python
# 单变量预测，lstm input_size=1
model = LSTM(input_size=1, num_layers=1, hidden_size=64, output_size=1).to(device)
```



##### 数据集

```python
X = np.linspace(0, 2*np.pi, 2000)
data = 2*np.sin(X) + 0.1*np.random.normal(0, 1, size=X.shape)	# 原始数据
train_size = int(len(X)*0.6)
test_size = int(len(X)*0.2)
# 划分训练集，验证集和测试集
train_data, valid_data, test_data = data[:train_size], data[train_size:-test_size], data[-test_size:]
plt.plot(data)
plt.show()

train_dataset = LMDataset(train_data, seq_length=20)
valid_dataset = LMDataset(valid_data, seq_length=20)
test_dataset = LMDataset(test_data, seq_length=20)

train_dataloader = DataLoader(train_dataset, batch_size=32, shuffle=True, drop_last=True)
valid_dataloader = DataLoader(valid_dataset, batch_size=32, shuffle=False, drop_last=True)
```



```python
class LMDataset(Dataset):
    def __init__(self, data, seq_length):
        self.X = []
        self.Y = []
        self.data = data
        self.seq_length = seq_length
        for i in range(len(data) - seq_length):     # 用过去seq_length个点预测下一个点
            self.X.append(data[i : i+seq_length])
            self.Y.append(data[i+seq_length])
        self.X = np.stack(self.X)
        self.Y = np.stack(self.Y)
    def __len__(self):
        return len(self.data) - self.seq_length

    def __getitem__(self, idx):
        x = torch.tensor(self.X[idx], dtype=torch.float32)
        y = torch.tensor(self.Y[idx], dtype=torch.float32)
        return x, y
```

##### 网络结构

```python
class LSTM(nn.Module):
    def __init__(self, input_size, num_layers, hidden_size, output_size):
        super(LSTM, self).__init__()
        self.input_size = input_size            
        self.hidden_size = hidden_size
        self.num_layers = num_layers
        # RNN层
        self.lstm = nn.LSTM(input_size, hidden_size, num_layers, batch_first=True)
        # 全连接层
        self.fc = nn.Linear(hidden_size, output_size)

    def forward(self, x, hidden):
        # x: (batch_size, seq_len)
        # hidden[0] : (num_layers, batch_size, hidden_size)
        # out: (batch_size, seq_len, hidden_size)
        out, hidden = self.lstm(x.unsqueeze(-1), hidden)    
        final_out = out[:, -1, :]             # 只取最后一个时间步的输出  
        out = self.fc(final_out)                  
        return out, hidden

    def init_lstm_state(self, batch_size, device):
        h0 = torch.zeros((self.num_layers, batch_size, self.hidden_size),device=device)
        c0 = torch.zeros((self.num_layers, batch_size, self.hidden_size), device=device)
        return (h0,c0)
    
# 单变量预测，lstm input_size=1
model = LSTM(input_size=1, num_layers=1, hidden_size=64, output_size=1).to(device)
loss_fun = nn.MSELoss().to(device)
optimizer = torch.optim.Adam(model.parameters(), lr=0.001, weight_decay=1e-4)
```

##### 训练

```python
def train(num_epochs):
	for epoch in range(num_epochs):
        model.train()
        train_loss = 0
        hidden = model.init_lstm_state(batch_size=32, device=device)
        for x, y in train_dataloader:
            x, y = x.to(device), y.to(device)
            hidden = (hidden[0].detach(), hidden[1].detach())
            pred_y, hidden = model(x, hidden)
            loss = loss_fun(y, pred_y.squeeze(-1))
            train_loss += loss.item()

            optimizer.zero_grad()
            loss.backward()
            optimizer.step()
        train_loss /= len(train_dataloader)

        model.eval()
        valid_loss = 0
        with torch.no_grad():
            for x, y in valid_dataloader:    
                x, y = x.to(device), y.to(device)
                hidden = (hidden[0].detach(), hidden[1].detach())
                pred_y, hidden = model(x, hidden)
                loss = loss_fun(y, pred_y.squeeze(-1))
                valid_loss += loss.item()
        valid_loss /= len(valid_dataloader)

        print(f"[Epoch]: {epoch}/{num_epochs}, train_loss={train_loss:.3f}, valid_loss={valid_loss:.3f}")
```

##### 测试与可视化

```python
def test(checkpoint):
    model.load_state_dict(torch.load(checkpoint))
    model.eval()
    with torch.no_grad():
        hidden = model.init_lstm_state(batch_size=test_dataset.X.shape[0], device=device)
        X_test = torch.tensor(test_dataset.X, dtype=torch.float32, device=device)
        y_test_pred, _ = model(X_test, hidden)
    y_test_pred = y_test_pred.cpu().numpy()
    y_test_true = test_dataset.Y

    plt.plot(y_test_true, label="True values")
    plt.plot(y_test_pred, label="Predicted values")
    plt.show()
```



### 7、双向循环神经网络

经常用于文本的特征提取，填空，翻译等，而不是预测未来。

<img src="./pytorch学习.assets/QQ20250512-175052.png" style="zoom:67%;" />

- 一个前向RNN隐层
- 一个反向RNN隐层
- 合并两个隐状态得到输出

<img src="./pytorch学习.assets/QQ20250512-175059.png" style="zoom:67%;" />

```python
# 嵌入层
self.embedding = nn.Embedding(input_size, embedding_dim)
# RNN层
self.rnn = nn.RNN(embedding_dim, hidden_size, num_layers, batch_first=True, bidirectional=True)
# 全连接层
self.fc = nn.Linear(hidden_size, output_size)
```

### 8、机器翻译数据集

数据集 cmn.txt 格式Tatoeba，举例：

原文与译文之间用 `\t` 划分。

```
Got it?	你懂了吗？	CC-BY 2.0 (France) Attribution: tatoeba.org #455353 (CM) & #7768205 (jiangche)
He ran.	他跑了。	CC-BY 2.0 (France) Attribution: tatoeba.org #672229 (CK) & #5092389 (mirrorvan)
Be calm.	冷静点。	CC-BY 2.0 (France) Attribution: tatoeba.org #1916317 (CK) & #5092667 (mirrorvan)
```

##### 提取有效句子对

```python
def extract_pairs(txt_file):
    """ 提取有效句子对,以制表符\t分离"""
    clean_pairs = []
    with open(txt_file, 'r', encoding='utf-8') as f:
        lines = f.readlines()
        for line in lines:
            parts = line.strip().split('\t')
            if len(parts) >= 2:
                en = parts[0].strip()
                zh = parts[1].strip()
                clean_pairs.append((en, zh))
    return clean_pairs
```

##### 特殊符号处理

```py
def normalize_text(clean_pairs):
    """特殊符号处理"""
    normalized_pairs = []
    for en, zh in clean_pairs:
        en_text = re.sub(r'[‘’]', "'", en)  # 统一英文引号
        zh_text = re.sub(r'\s+', '', zh)    # 移除中文间空格
        normalized_pairs.append((en_text, zh_text))
    return normalized_pairs
```

##### 文本清理

```python
def clean_unvalid(normalized_pairs, max_ratio=2, min_len=1):
    """删除长度差异过大或过短的句子,
    删除包含URL、邮箱的句子，删除非UTF-8字符"""
    filtered_pairs = []
    for en, zh in normalized_pairs:
        len_en = len(en.split())
        len_zh = len(zh)
        ratio = len_en / (len_zh + 1e-6)  # 避免除零
        if min_len <= len_en <= 50 and min_len <= len_zh <= 50 and 1/max_ratio <= ratio <= max_ratio:
            filtered_pairs.append((en, zh))
    final_pairs = []
    for en, zh in filtered_pairs:
        bool_url =  bool(re.search(r'http[s]?://|[\w\.-]+@|\ufffd', en))
        bool_utf = bool(re.search(r'http[s]?://|[\w\.-]+@|\ufffd', zh))
        if not bool_url or bool_utf:
            final_pairs.append((en,zh))
    return final_pairs
```

##### 保存为en，zh文件

```python
def split_and_save(final_pairs):
    """保存为en, zh文件"""
    from sklearn.model_selection import train_test_split
    train_pairs, test_pairs = train_test_split(final_pairs, test_size=0.1, random_state=42)
    train_pairs, val_pairs = train_test_split(train_pairs, test_size=0.1, random_state=42)
    data_files = [('train.en', 'train.zh', train_pairs),
                  ('val.en', 'val.zh', val_pairs),
                  ('test.en', 'test.zh', test_pairs)]
    for en_path, zh_path, pairs in data_files:
        with open(en_path, 'w', encoding='utf-8') as f_en, \
             open(zh_path, 'w', encoding='utf-8') as f_zh:
            for en, zh in pairs:
                f_en.write(en + '\n')
                f_zh.write(zh + '\n')
```

##### 字词划分

```py
def SentencePiece():
    import sentencepiece as spm
    # # 训练英文子词模型
    # spm.SentencePieceTrainer.train(
    #     input='train.en',
    #     model_prefix='spm_en',
    #     vocab_size=8000,
    #     model_type='bpe'
    # )
    #
    # # 训练中文子词模型
    # spm.SentencePieceTrainer.train(
    #     input='train.zh',
    #     model_prefix='spm_zh',
    #     vocab_size=8000,
    #     model_type='bpe'
    # )
    # 应用字词划分
    sp_en = spm.SentencePieceProcessor(model_file='spm_en.model')
    sp_zh = spm.SentencePieceProcessor(model_file='spm_zh.model')
    return sp_en, sp_zh
```

##### 创建 Dataset

```python
class TranslationDataset(Dataset):
    def __init__(self, src_path, tgt_path, src_sp, tgt_sp):
        with open(src_path, encoding="utf-8") as f_src, \
            open(tgt_path, encoding='utf-8') as f_tgt:
            self.src_lines = f_src.readlines()      # 源文本
            self.tgt_lines = f_tgt.readlines()      # 目标文本
        self.src_sp = src_sp
        self.tgt_sp = tgt_sp

    def __len__(self):
        return len(self.src_lines)

    def __getitem__(self, idx):
        src_ids = self.src_sp.encode(self.src_lines[idx], out_type=int)
        tgt_ids = self.tgt_sp.encode(self.tgt_lines[idx], out_type=int)
        return torch.tensor(src_ids), torch.tensor(tgt_ids)

sp_en, sp_zh = SentencePiece()
dataset = TranslationDataset('train.en', 'train.zh', sp_en, sp_zh)
```

##### 创建Dataloder

```python
# 使得每个样本的句子长度相同
def collate_fn(batch):
    """动态填充"""
    src_batch = pad_sequence([x[0] for x in batch], padding_value=0).permute(1,0)
    tgt_batch = pad_sequence([x[1] for x in batch], padding_value=0).permute(1,0)
    return src_batch, tgt_batch

dataloader = DataLoader(dataset, batch_size=32, collate_fn=collate_fn)
```



### 9、编码器-解码器结构

**编码器**：将输入表示成中间表达形式。

**解码器**：将中间表示解码成输出。

<img src="./pytorch学习.assets/QQ20250512-175201.png" style="zoom:50%;" />

编码器-解码器结构：

<img src="./pytorch学习.assets/QQ20250512-175208.png" style="zoom:67%;" />

编码-解码的理解：

- **输入：** 一张复杂的乐谱（原始数据）。
- **编码器：** 一个资深音乐家。他看完乐谱后，脑子里产生了一种“悲伤、宏大”的旋律感（**编码后的 Token/特征**）。
- **解码器：** 这个音乐家拿起萨克斯，根据脑子里的这种感觉（特征），吹出了悲伤的曲子（**另一种含义的数据**）。

**编码器代码**

```py
class Encoder(nn.Module):
    def __init__(self, **kwargs):
        super(Encoder, self).__init__(**kwargs)

    def forward(self, X, *args):
        raise NotImplementedError
```

**解码器代码**

```py
class Decoder(nn.Module):
    def __init__(self, **kwargs):
        super(Decoder, self).__init__(**kwargs)

    def init_state(self, enc_output, *args):
        raise NotImplementedError

    def forward(self, X, state):
        # decoder的输入包括自己的输入X，和encoder的输出state
        raise NotImplementedError
```

**Encoder-Decoder结构**

```py
class EncoderDecoder(nn.Module):
    def __init__(self, encoder, decoder, **kwargs):
        super(EncoderDecoder, self).__init__(**kwargs)
        self.encoder = encoder
        self.decoder = decoder

    def forward(self, enc_X, dec_X, *args):
        enc_output = self.encoder(enc_X, *args)
        dec_state = self.decoder.init_state(enc_output, *args)
        return self.decoder(dec_X, dec_state)
```



### 10、Seq2Seq

从一个句子生成另一个句子，用于机器翻译中。

- 编码器：RNN，读取输入句子，生成原文的 hidden state。

- 解码器：RNN，不断预测译文的下一个 token。

- 编码器最后时间步的 hidden 用作解码器的初始 state.

使用BLEU来衡量生成序列的好坏。

#### **BLEU计算**

<img src="./pytorch学习.assets/QQ20250512-175337.png" style="zoom:67%;" />

2-gram，在例子中有AB, BB, BC, CD 4个，与标签匹配的有3个，故 $p_2 = 3/4 $.

**BLEU定义**

<img src="./pytorch学习.assets/QQ20250512-175247.png" style="zoom:50%;" />

- BLEU越大越好，最好情况 BLEU = 1
- 惩罚过短的预测
- 长匹配有高权重

**模型结构**

<img src="./pytorch学习.assets/QQ20250512-175406.png" style="zoom:67%;" />

#### 代码

##### **编码器**

```python
class Seq2SeqEncoder(nn.Module):
    def __init__(self, vocab_size, embed_size, num_hiddens, num_layers,
                 dropout=0., **kwargs):
        super().__init__(**kwargs)
        self.embedding = nn.Embedding(vocab_size, embed_size)
        self.rnn = nn.RNN(embed_size, num_hiddens, num_layers, batch_first=True,dropout=dropout)

    def forward(self, X, *args):
        # 输入，X.shape = (batch_size, seq_len)
        X = self.embedding(X)
        # embed后，X.shape = (batch_size, seq_len, embed_size)
        output, state = self.rnn(X)
        # output.shape=(batch_size, seq_len, num_hiddens)
        # state.shape=(num_layers, batch_size, num_hiddens)
        return output, state            
```

```python
X = torch.ones((4,7), dtype=torch.long)
output, state = encoder(X)
# output.shape = (batch_size, seq_len, num_hiddens)
```

##### **解码器**

- 编码器**最后时间步的 state** 用作解码器的初始 state.
- **对 state 进行 repeat** 得到上下文变量 **context**.
- 解码器RNN的输入大小为 `embed_size+num_hiddens`

```py
class Seq2SeqDecoder(nn.Module):
    def __init__(self,vocab_size, embed_size, num_hiddens, num_layers,
                 dropout=0., **kwargs):
        super().__init__(**kwargs)
        self.embedding = nn.Embedding(vocab_size, embed_size)
        self.rnn = nn.RNN(embed_size+num_hiddens, num_hiddens, num_layers, batch_first=True,dropout=dropout)
        self.fc = nn.Linear(num_hiddens, vocab_size)

    def init_state(self, enc_outputs, *args):
        # 得到encoder输出的state (num_layers, batch_size, num_hiddens)
        return enc_outputs[1]       

    def forward(self, X, state):
        X = self.embedding(X)
        # X.shape = (batch_size, seq_len, embed_size)
        # context.shape:(batch_size, seq_len, num_hiddens)
        context = state[-1].repeat(X.shape[1], 1, 1).permute(1,0,2)
        X_and_context = torch.cat((X, context), dim=2)
        output, state = self.rnn(X_and_context, state)
        output = self.fc(output)
        # output.shape:(batch_size,num_steps,vocab_size)
        return output, state
```

```python
state = decoder.init_state(encoder(X))
output, state = decoder(X, state)
# output.shape = (batch_size, seq_len, vocab_size)
```

##### 整体模型

```python
class EncoderDecoder(nn.Module):
    def __init__(self, encoder, decoder, **kwargs):
        super(EncoderDecoder, self).__init__(**kwargs)
        self.encoder = encoder
        self.decoder = decoder

    def forward(self, enc_X, dec_X, *args):
        enc_output = self.encoder(enc_X, *args)
        dec_state = self.decoder.init_state(enc_output, *args)
        return self.decoder(dec_X, dec_state)
```

##### 训练

```python
# index=0,即padding项不用计算loss.
self.criterion = nn.CrossEntropyLoss(ignore_index=0).to(device)  
self.optimizer = optim.Adam(self.model.parameters(), lr=0.001)

def train(self, train_loader):
    self.model.train()
    total_loss = 0
    for epoch in range(self.num_epochs):
        for src, tgt in train_loader:
            # src.shape=(batch_size,14), tgt.shape=(batch_size,11)
            src, tgt = src.to(self.device), tgt.to(self.device)
            # Teacher forcing
            # 解码器输入去掉最后一个token
            output, _ = self.model(src, tgt[:,:-1])  
            loss = self.criterion(output.view(-1, output.shape[-1]), tgt[:,1:].reshape(-1))
            self.optimizer.zero_grad()
            loss.backward()
            self.optimizer.step()
            total_loss += loss.item()
        print(f"Epoch [{epoch+1}/{self.num_epochs}], Loss: {total_loss / len(train_loader):.4f}")
```

解码器输出是对下一个词的预测，因此给定的target应去掉结束符，输入 `tgt[:,:-1]`。

计算损失时 target 应去掉起始符，输入 `tgt[:,1:]`.  例如：

```
解码器输入: [<s>, "我", "爱", "学习"] (即tgt[:,:-1])
解码器输出: ["我", "爱", "学习", "</s>"]  ← 预测的是下一个词
计算损失时对比: ["我", "爱", "学习", "</s>"] (即tgt[:,1:])
```

##### 测试

- **每个解码器当前时间步的输入都将来自于前一时间步的预测词元**

<img src="./pytorch学习.assets/QQ20250512-175438.png" style="zoom:67%;" />

```python
def translate_test(self, sentence, sp_en, sp_zh):
    self.model.eval()
    src_ids = sp_en.encode(sentence, out_type=int)
    src_tensor = torch.tensor(src_ids).unsqueeze(0).to(self.device)
    # Encoder
    with torch.no_grad():
        _, state = self.model.encoder(src_tensor)
    # Decoder 自回归生成
    tgt_ids = [sp_zh.bos_id()]      # 起始符
    for _ in range(50):             # 最大生成长度
        # 用最后的token预测新的token
        tgt_tensor = torch.tensor([tgt_ids[-1]]).to(self.device)
        output, state = self.model.decoder(tgt_tensor.unsqueeze(0), state)
        next_token = output.argmax(-1).item()
        tgt_ids.append(next_token)
        if next_token == sp_zh.eos_id():        # 结束符
            break
    return sp_zh.decode(tgt_ids[1:-1])
```

##### 效果评估

```python
from torchtext.data.metrics import bleu_score
# 计算BLEU值
predcorpus = translate_test("Hello world", sp_en, sp_zh)
bleu = bleu_score(["Hello world"], [predcorpus])
```



### 11、BERT模型

Bidirectional Encoder Representations from Transformers

BERT架构：**只有编码器的Transformer**

NLP里的迁移学习：

使用预训练好的模型来抽取词、句子的特征

<img src="./pytorch学习.assets/image-20260307224043322.png" alt="image-20260307224043322" style="zoom:50%;" />

#### 基本使用：提取文本特征

- 1. 使用 BertTokenizer 分词
  2. 经过 BertModel 前向传播得到输出 outputs
  3. outputs.last_hidden_state 即代表每个 token 的向量表示(特征)

```python
import torch
from transformers import BertTokenizer, BertModel

# 1. 加载预训练模型和分词器
# 'bert-base-chinese' 是中文模型，'bert-base-uncased' 是英文模型
model_name = 'bert-base-chinese'
tokenizer = BertTokenizer.from_pretrained(model_name)
model = BertModel.from_pretrained(model_name).to('cuda')

# 2. 准备输入文本
text = "我喜欢深度学习"
# 3. 文本预处理（分词、添加特殊标记 [CLS]/[SEP]、转化为 ID）
inputs = tokenizer(text, return_tensors="pt").to('cuda')
# {'input_ids': tensor([[ 101, 2769, 1599, 3614, 3918, 2428, 2110,  739,  102]]), 
# 'token_type_ids': tensor([[0, 0, 0, 0, 0, 0, 0, 0, 0]]), 
# 'attention_mask': tensor([[1, 1, 1, 1, 1, 1, 1, 1, 1]])}
# 4. 前向传播
with torch.no_grad():
    outputs = model(**inputs)

# 5. 获取结果
# last_hidden_state: [batch_size, seq_len, hidden_size]
# 包含了每个 Token 的向量表示(特征)
last_hidden_state = outputs.last_hidden_state
# pooler_output: [batch_size, hidden_size]
# 通常用于代表整句话的特征（对应 [CLS] 标签经过线性层处理后的结果）
sentence_embedding = outputs.pooler_output

print(f"输入文本形状: {inputs['input_ids'].shape}") # [1, 9]
print(f"特征向量形状: {last_hidden_state.shape}")   # [1,9,768]
print(f"整句表示形状: {sentence_embedding.shape}")  # [1, 768]
```



### 12、GPT模型

- **GPT** 是“单向”的（Decoder），它是专门为了文本生成而设计的。

文本生成的实现：

1. **输入**：`"在一个遥远的星球上"`
2. **模型计算**：它把这些词编码成向量，算出词表中每个词出现的概率。
3. **预测**：它发现“住”这个词概率最高，于是选择了“住”。
4. 循环（自回归/Auto-regressive）
   - 它把生成的“住”拼接到原来的输入后面，变成：`"在一个遥远的星球上，住"`
   - 再次输入模型，预测下一个词（可能是“着”）。
   - 再拼接，变成：`"在一个遥远的星球上，住着"`
5. **停止**：直到模型预测出了“结束符号”或者达到了你设定的字数限制。



```python
# 1.加载一个中文GPT-2模型和分词器
model_name = "uer/gpt2-chinese-cluecorpussmall"
tokenizer = BertTokenizer.from_pretrained(model_name)
model = GPT2LMHeadModel.from_pretrained(model_name)

# 2.准备初始文本(开头)
prompt = "在一个遥远的星球上，住着一群"
inputs = tokenizer(prompt, return_tensors="pt")

# 3.使用generate 方法生成后续文本
# max_length: 生成文本的总长度
# do_sample: 是否使用采样（让生成更有创意）
# top_k: 在概率最高的 k 个词中采样
# top_p: 累计概率采样（核采样）
output_sequences = model.generate(
    input_ids=inputs["input_ids"],
    max_length=50,
    do_sample=True,
    top_k=50,
    top_p=0.95,
    repetition_penalty=1.2     # 防止模型一直重复同一句话
)   # 输出token_ids, shape=[1,50]
# 4.解码并打印结果
generated_text = tokenizer.decode(output_sequences[0], skip_special_tokens=True)
print("--- 生成结果 ---")
print(generated_text.replace(" ", ""))  # 去除分词带来的空格
```



#### GPT 与 BERT 的区别

生成式模型（GPT）与理解式模型（BERT）的区别

| 特性         | BERT (Encoder-only)                | GPT (Decoder-only)                   |
| :----------- | :--------------------------------- | :----------------------------------- |
| **主要目标** | **理解**：分类、命名实体识别、填空 | **生成**：写文章、对话、写代码       |
| **阅读方式** | **双向**：同时看左边和右边的词     | **单向**：只看左边的词，预测下一个词 |
| **工作原理** | 把一句话压缩成一个**特征向量**     | 根据前面的词，不断地**预测下一个词** |
| **比喻**     | 像一个**阅读理解老师**             | 像一个**故事接龙高手**               |



### 13、CLIP模型

**CLIP 的核心思想：双编码器对齐**

1. **图像编码器 (Image Encoder)**：把图片变成一串数字（向量）。
2. **文本编码器 (Text Encoder)**：把文字变成一串数字（向量）。

**CLIP 的“魔法”：** 它在海量互联网数据（4 亿对图片和描述）上进行训练，学习的目标是：**如果一张图片和一段文字是匹配的，那么它们编码后的“向量”在数学空间里的距离 (余弦相似度) 就要尽可能近；如果不匹配，就尽可能远。**

**该模型学习将图像和文本映射到同一个Embedding空间中，使得匹配的图和文Embedding彼此靠近，而不匹配的图和文Embedding彼此相距较远**

- **结果：** 模型不再仅仅是“识别猫”，而是理解了“猫”这个**概念**在图像和文字中是通用的。

<img src="pytorch学习.assets/v2-18f2f84eb62d426855509828b4def5b0_1440w.jpg" alt="img" style="zoom:50%;" />

```python
import torch
from PIL import Image
import requests
from transformers import CLIPProcessor, CLIPModel

# 1. 加载预训练好的 CLIP 模型和处理器
# 这个模型包含了【图像编码器】和【文本编码器】
model_name = "openai/clip-vit-base-patch32"
model = CLIPModel.from_pretrained(model_name)
processor = CLIPProcessor.from_pretrained(model_name)

# 2. 准备一张图片（这里从网上下载一张猫的图片）
url = "http://images.cocodataset.org/val2017/000000039769.jpg"
image = Image.open(requests.get(url, stream=True).raw)
# 3. 准备候选的文本描述（我们想让模型猜这张图是什么）
candidate_labels = ["a photo of a cat", "a photo of a dog", "a photo of a remote control"]
# 4.预处理:把图片转为像素张量，把文字转为 Token ID
inputs = processor(text=candidate_labels, images=image, return_tensors="pt", padding=True)
# 5.模型推理
with torch.no_grad():
    outputs = model(**inputs)
print(f"文本编码表示:{outputs.text_embeds.shape}")
print(f"图像编码表示:{outputs.image_embeds.shape}")

# 6.获取匹配分数
# CLIP计算图像向量和每个文本向量的"余弦相似度"
logits_per_image = outputs.logits_per_image     # 图像对文本的分数
probs = logits_per_image.softmax(dim=1)     # 转化为概率分布

# 7.打印结果
for label, prob in zip(candidate_labels, probs[0]):
    print(f"候选标签: {label:25} 匹配概率: {prob.item():.4f}")

# 找出概率最大的
index = probs.argmax().item()
print(f"模型认为最可能的描述是: {candidate_labels[index]}")
```





## 十三、注意力机制

### 1.随意线索

- 随意线索：主动想的事情。

- 不随意线索：不是主动想的事情。

**注意力机制考虑的是随意线索。**

- 随意线索，称为**查询**(query)
- **输入**是一个 key-value 对，**key代表不随意线索**
- 通过注意力池化层来有偏向性的选择某些输入。



### 2、注意力池化层

<img src="./pytorch学习.assets/image-20250810215454625.png" alt="image-20250810215454625" style="zoom: 67%;" />

#### 非参注意力池化层

- 给定数据 $(x_i, y_i)$ ，$i=1,...,n$
- 平均池化是最简单的方式，不考虑输入的x的值

<img src="./pytorch学习.assets/image-20250809161801453.png" alt="image-20250809161801453" style="zoom:50%;" />

- 更好的方案 **Nadaraya-Watson 核回归**。

<img src="./pytorch学习.assets/image-20250809161920805.png" alt="image-20250809161920805" style="zoom:67%;" />

- **$f(x)$ 称为一个 query过程，$x_j$ 称为 key，$y_i$ 称为 value.** 
-  $K(x)$ 是一个核函数。 $K(x-x_i)$ 表示 $x$ 和 $x_i$ 的距离，距离越近，函数值越大。

#### 高斯核函数

<img src="./pytorch学习.assets/image-20250809162825961.png" alt="image-20250809162825961" style="zoom:50%;" />

那么，

<img src="./pytorch学习.assets/image-20250809162853232.png" alt="image-20250809162853232" style="zoom: 50%;" />



#### 参数化的注意力机制

在非参的基础上引入可以学习的参数 w .

<img src="./pytorch学习.assets/image-20250809162944804.png" alt="image-20250809162944804" style="zoom: 50%;" />



注意力机制中，通过**query(随意线索)**和 **key (不随意线索)**来偏向性的选择输入。

可以一般的写作 <img src="./pytorch学习.assets/image-20250809163430222.png" alt="image-20250809163430222" style="zoom: 33%;" />，其中 <img src="./pytorch学习.assets/image-20250809163458875.png" alt="image-20250809163458875" style="zoom: 33%;" /> 是注意力权重。



### 3、注意力分数

<img src="./pytorch学习.assets/image-20250810215732706.png" alt="image-20250810215732706" style="zoom: 50%;" />

#### 

#### Scaled Dot-Product Attention

缩放点积注意力分数

<img src="./pytorch学习.assets/image-20250810222550674.png" alt="image-20250810222550674" style="zoom:50%;" />

- $ q $ 和 $k_i$ 的点积，除以根号长度d.

**向量化形式：**

<img src="./pytorch学习.assets/image-20250810222726711.png" alt="image-20250810222726711" style="zoom:50%;" />

**总结**

- **注意力分数是 query 和 key 的相似度**，注意力权重是分数的 softmax结果。
- 计算得到的 $f$ 是**包含了上下文信息的重组特征**。

**代码：**

```python
## 4.pytorch自带的缩放点积注意力
query = torch.randn(2, 5, 64)  # [batch_size, target_seq_len, embed_dim]
key = torch.randn(2, 6, 64)     # [batch_size, source_seq_len, embed_dim]
value = torch.randn(2, 6, 64)    # [batch_size, source_seq_len, num_values]

# 计算注意力输出
output = nn.functional.scaled_dot_product_attention(
    query, key, value,
    attn_mask=None, 
    dropout_p=0.5,
    is_causal=False
)       # shape=[batch_size, target_seq_len, num_values]
```

- **`query`**: `(..., L, E)`
  - `L` 是目标序列长度（通常是解码器侧的序列长度）
  - `E` 是嵌入维度（`embed_dim`）
- **`key`**: `(..., S, E)`
  - `S` 是源序列长度（通常是编码器侧的序列长度）
  - `E` 必须与 `query` 的 `E` 相同
- **`value`**: `(..., S, Ev)`
  - `Ev` 是 `value` 的嵌入维度，可以与 `E` 不同（但通常设为相同）



### 5、自注意力机制

#### 定义

- 给定序列 $x_1, ... , x_n $，<img src="./pytorch学习.assets/image-20250817225907315.png" alt="image-20250817225907315" style="zoom:25%;" />

- 自注意力池化层**将 $x_i$ 当做 key, value, query** 来对序列抽取特征得到 $y_1, ... , y_n $

<img src="./pytorch学习.assets/image-20250817230152028.png" alt="image-20250817230152028" style="zoom:67%;" />



<img src="./pytorch学习.assets/image-20250817230223129.png" alt="image-20250817230223129" style="zoom:50%;" />

#### 示例代码：

```python
class SelfAttention(nn.Module):
    def __init__(self, dim_embedding, dim_qk, dim_v) -> None:
        super(SelfAttention, self).__init__()
        self.dim_embedding = dim_embedding
        self.dim_qk = dim_qk
        self.dim_v = dim_v

        # 定义线性变换函数
        self.linear_q = nn.Linear(dim_embedding, dim_qk, bias=False)
        self.linear_k = nn.Linear(dim_embedding, dim_qk, bias=False)
        self.linear_v = nn.Linear(dim_embedding, dim_v, bias=False)
        self._norm_fact = 1 / math.sqrt(dim_embedding)
```

```python
    def forward(self, x):
        # x: [batch_size, seq_len, dim_embedding]
        # 根据文本获得相应维度
        batch_size, n, dim_embedding = x.shape
        assert dim_embedding == self.dim_embedding, "dim_embedding 维度不匹配"
        q = self.linear_q(x)
        print("Q.shape = ", q.shape)    # [batch_size, seq_len, dim_QK]
        k = self.linear_k(x)
        print("K.shape = ", k.shape)    # [batch_size, seq_len, dim_QK]
        v = self.linear_v(x)
        print("V.shape = ", v.shape)    # [batch_size, seq_len, dim_V]
        # 注意力分数，Q*K的转置，并除以根号dk
        att_score = torch.bmm(q, k.transpose(1,2)) * self._norm_fact
        # 注意力权重
        att_weight = torch.softmax(att_score, dim=-1)
        # 最终得分
        attention = torch.bmm(att_weight, v)
        return attention
```

```python
if __name__ == "__main__":
    batch_size = 3      # 每次选取3句话
    dim_embedding = 6   # input_size
    seq_len = 4         # 每句话固定有4个单词
    dim_V = 8           # V向量的长度(V向量长度可以与Q and K不一样)
    dim_QK = 7    #Q and K向量的长度(dim_embedding经过Wq、Wk变换后QK向量长度变为dim_QK)
    # 输入数据 x
    x = torch.randn(batch_size, seq_len, dim_embedding)
    attention = SelfAttention(dim_embedding, dim_QK, dim_V)
    att = attention(x)
    print("output.shape= ",att.shape)    # [batch_size, seq_len, dim_V]
```



#### 位置编码

- 跟CNN, RNN不同，自注意力并没有记录位置信息。
- **位置编码将位置信息注入到输入**里：
  - 假设长度为 n 的序列是 **$ X ∈ R^{n×d} $** ，那么使用**位置编码矩阵 $ P∈ R^{n×d} $** 来输出 **$X+P$** 作为自编码输入。
- P 的元素计算如下（奇数列与偶数列不同）

<img src="./pytorch学习.assets/image-20250817232628774.png" alt="image-20250817232628774" style="zoom: 50%;" />



### 6、Transformer架构

#### 6.1 定义

- 基于编码器-解码器架构来处理序列对。

#### 6.2 多头注意力Multi-head attention

<img src="./pytorch学习.assets/image-20250823160845272.png" alt="image-20250823160845272" style="zoom:67%;" />

- 对同一 key，value，query，希望抽取不同的信息(例如短距离关系和长距离关系)
- **每个 attention 块称为一个头(head)**
- 多头注意力使用 **h** 个独立的注意力池化
- **合并多个头(head)的输出得到最终输出**

**参数：**

<img src="./pytorch学习.assets/image-20250823161031560.png" alt="image-20250823161031560" style="zoom: 50%;" />

<img src="./pytorch学习.assets/image-20250823161110079.png" alt="image-20250823161110079" style="zoom:50%;" />

<img src="./pytorch学习.assets/image-20250823161133191.png" alt="image-20250823161133191" style="zoom:50%;" />

<img src="./pytorch学习.assets/image-20250823161149355.png" alt="image-20250823161149355" style="zoom:50%;" />

- 多头注意力的输出：

<img src="./pytorch学习.assets/image-20250823161340601.png" alt="image-20250823161340601" style="zoom:50%;" />

#### 6.3 有掩码的多头注意力

- 解码器对序列中的一个元素输出时，不应该考虑该元素之后的元素
- 可以通过掩码来实现，也就是计算 $x_i$ 输出时，假装当前序列长度为 $i$ 

#### 6.4 基于位置的前馈网络 FFN

- 作用两个全连接层
- 第一层，将输入形状由 (b, n, d) 变换成 (bn, d)
- 第二层，将 (bn, d) 变回 (b, n, d)

- 等价于两层核窗口为1的一维卷积层

**b: batch_size，n: 序列长度，d：维度**

#### 6.5 Add & Norm

**采用 Resnet残差连接和 layer norm.**

<img src="./pytorch学习.assets/image-20250916163128083.png" alt="image-20250916163128083" style="zoom:67%;" />

#### 6.6 信息传递

- **编码器**中的输出 $ y_1，...，y_n$
- 将其作为**解码器**中第 $i$ 个 transformer 块中多头注意力的 **key** 和 **value**。
  - 该 attention 块的query来自目标序列。
- 意味着编码器和解码器中块的个数和输出维度都是一样的。

#### 6.7 预测

- 预测第 t+1 个输出时，解码器中输入前 t 个预测值。

- 在自注意力中，前 t 个预测值作为 key 和 value，第 t 个预测值作为 query

#### 6.8 总结

-  Transformer是一个纯使用注意力的编码-解码器
- **编码器和解码器都有 n 个 transformer块**
- **每个块里使用了多头注意力，基于位置的前馈网络，层归一化**。

<img src="./pytorch学习.assets/image-20250916163035328.png" alt="image-20250916163035328" style="zoom:67%;" />



### 7、多头注意力代码

#### 网络结构

```python
import torch
import torch.nn as nn
class MultiHeadAttention(nn.Module):
    def __init__(self, key_size, query_size, value_size, 
                 num_hiddens, num_heads, bias=False, **kwargs):
        super(MultiHeadAttention, self).__init__(**kwargs)
        # 多头
        self.num_heads = num_heads
        # 缩放点积注意力
        self.attention = nn.functional.scaled_dot_product_attention
        self.W_q = nn.Linear(query_size, num_hiddens, bias=bias)
        self.W_k = nn.Linear(key_size, num_hiddens, bias=bias)
        self.W_v = nn.Linear(value_size, num_hiddens, bias=bias)
        self.W_o = nn.Linear(num_hiddens, num_hiddens, bias=bias)

    def forward(self, queries, keys, values, valid_lens):
        # 输入queries, keys, values的形状
        # (batch_size, num_query或num_keys, num_hiddens)
        # valid_lens 的形状
        # (batch_size, ) 或 (batch_size, num_query)
        batch_size, num_query, num_keys = queries.shape[0], queries.shape[1], keys.shape[1]
        queries = self.transpose_qkv(self.W_q(queries), self.num_heads)
        keys = self.transpose_qkv(self.W_k(keys), self.num_heads)
        values = self.transpose_qkv(self.W_v(values), self.num_heads)

        if valid_lens is not None:
            # 制作掩码矩阵，形状为 (batch_size, num_heads, num_query, num_keys)
            attn_mask = torch.zeros([batch_size, num_query], dtype=torch.bool)
            mask = torch.arange(num_query) < valid_lens.unsqueeze(1)    # (batch_size, num_query)         
            attn_mask[mask] = True
            attn_mask_4d = attn_mask[:, None, :, None]    # (batch_size, 1, num_query, 1)
            attn_mask_4d = attn_mask_4d.expand(batch_size, self.num_heads, num_query, num_keys)

        output = self.attention(queries, keys, values, attn_mask_4d)
        output_concat = self.transpose_output(output)   # (batch_size, num_query或num_keys, num_hiddens)
        return self.W_o(output_concat)
```

#### 形状变化

```python
    def transpose_qkv(self, X, num_heads):
        """为了多头注意力的并行计算而变换形状"""
        # 输入X的形状: (batch_size, num_query或num_keys, num_hiddens)
        # 输出X的形状：(batch_size, num_heads, num_query或num_keys, num_hiddens/num_heads)
        X = X.reshape(X.shape[0], X.shape[1], num_heads, -1)    #拆成四维
        X = X.permute(0,2,1,3)      
        return X
    
    def transpose_output(self, X):
        """逆转transpose_qkv函数的操作"""
        X = X.permute(0, 2, 1, 3)
        return X.reshape(X.shape[0], X.shape[1], -1)
```

#### 前向传播的步骤

- queries，keys，values 输入全连接层
  - **queries 的形状为 (batch_size, num_query, num_hiddens)**
  - **keys 和 values 的形状为 (batch_size, num_keys, num_hiddens)**
- 经过形状变换，再输入到自注意力块 **scaled_dot_product_attention** 中
  - **queries 的形状为 (batch_size,  num_heads,  num_query,  head_dims)**
  - **keys 和 values 的形状为 (batch_size,  num_heads,  num_keys,  head_dims)**
  - **attn_mask 的形状为 (batch_size,  num_heads,  num_query,  num_keys)**
- 输出形状逆变换后，输入到最后的输出全连接层。
  - **最后输出形状为 (batch_size,  num_query,  num_hiddens)**

#### 测试

```python
if __name__ == "__main__":
    num_hiddens, num_heads = 100, 5
    key_size, query_size, value_size = 100, 100, 100
    attention = MultiHeadAttention(key_size, query_size, value_size, num_hiddens, num_heads)

    batch_size, num_queries, num_kvpairs = 2, 4, 6
    valid_lens = torch.tensor([3,2])
    # query
    X = torch.ones((batch_size, num_queries, num_hiddens))
    # key, value  
    Y = torch.ones((batch_size, num_kvpairs, num_hiddens))  
    output = attention(X, Y, Y, valid_lens)
    # output.shape = [batch_size, num_query, num_hiddens]
```

#### **pytorch多头注意力模块**

```python
# 嵌入维度、注意力头数
embed_dim, num_heads = 512, 8
# 创建多头注意力层
multihead_attn = nn.MultiheadAttention(embed_dim, num_heads, dropout=0.5)

num_query, num_kvpairs, batch_size = 40, 100, 32
# 输入数据维度: (seq_len, batch_size, embed_dim)
query = torch.randn((num_query, batch_size, embed_dim))
key = torch.randn((num_kvpairs, batch_size, embed_dim))
value = torch.randn((num_kvpairs, batch_size, embed_dim))

# 前向传播
attn_output, attn_weights = multihead_attn(query, key, value)
print(f"输出形状: {attn_output.shape}")		# (num_query, batch_size, embed_dim)
print(f"注意力权重形状: {attn_weights.shape}")	# (batch_size, num_query, num_kvpairs)
```



### 8、Transformer代码

#### Pytorch transformer模块

```python
# pytorch自带transformer模块使用
transformer_model = nn.Transformer(
    d_model=512,      # 嵌入维度embed_dim
    nhead=8,        # 注意力头数
    num_encoder_layers=6,   # 编码器层数
    num_decoder_layers=6,   # 解码器层数
    dim_feedforward=2048,   # 前馈网络隐藏层维度（通常是d_model的4倍）
    dropout=0.1,            # dropout率
    batch_first=True,   # 输入形状为(batch_size, seq_len, d_model)
)

src = torch.rand(32, 10, 512)  # (batch_size, src_seq_len, embed_dim)
tgt = torch.rand(32, 20, 512)  # (batch_size, tgt_seq_len, embed_dim)
output = transformer_model(src, tgt)
print(output.shape)     # (batch_size, tgt_seq_len, embed_dim)
```



#### 时间序列预测例子

##### 网络结构

```python
class TimeSeriesTransformer(nn.Module):
    def __init__(self, input_dim, d_model, nhead, num_layers,
                 ouput_dim, pred_len):
        super().__init__()
        self.pred_len = pred_len    # 要预测长度
        # 输入层
        self.input_project = nn.Linear(input_dim, d_model)
        # 位置编码
        self.pos_encoder = PositionalEncoding(d_model, dropout=0.1)

        # Transformer编码器
        encoder_layer = nn.TransformerEncoderLayer(
            d_model=d_model,
            nhead=nhead,
            dim_feedforward=4*d_model,
            dropout=0.1,
            batch_first=True,
        )
        self.tranformer_encoder = nn.TransformerEncoder(encoder_layer, num_layers)

        # 自定义解码器
        self.decoder = nn.Sequential(
            nn.Linear(d_model, d_model//2),
            nn.ReLU(),
            nn.Linear(d_model//2, ouput_dim*pred_len),
        )
```

```python
    def forward(self, x):
        # x形状: (batch_size, seq_len, input_dim)
        batch_size = x.shape[0]
        # 输入投影、位置编码
        x = self.input_project(x)
        x = self.pos_encoder(x)
        # Transformer编码
        encoded = self.tranformer_encoder(x)
        # 使用最后一个时间步进行预测
        last_hidden = encoded[:, -1, :]     # (batch_size, d_model)
        # 预测未来多个时间步
        predict = self.decoder(last_hidden) # (batch_size, output_dim*pred_len)
        predict = predict.view(batch_size, self.pred_len, -1)

        return predict
```

```python
model = TimeSeriesTransformer(
    input_dim=input_dim,
    d_model=64,
    nhead=4,
    num_layers=3,
    ouput_dim=input_dim,
    pred_len=pred_len
).to(device)
```

##### 数据集

```python
from torch.utils.data import DataLoader, TensorDataset
	# 时间序列数据
    seq_len = 50
    pred_len = 10
    input_dim = 1   # 单变量时间序列
    batch_size = 32

    # 生成正弦波数据
    t = torch.linspace(0, 4*np.pi, 1000)
    data = torch.sin(t).unsqueeze(1)    #(1000, 1)

    # 创建滑动窗口
    X, Y = [], []
    for i in range(len(data) - seq_len - pred_len):
        X.append(data[i:i+seq_len])
        Y.append(data[i+seq_len : i+seq_len+pred_len])
    X = torch.stack(X)      # (num_samples, seq_len, input_dim)
    Y = torch.stack(Y)      # (num_samples, pred_len, input_dim)
    dataset = TensorDataset(X, Y)
    dataloder = DataLoader(dataset, batch_size=batch_size, shuffle=True)
```

##### 模型训练

```python
def train_time_series(model, dataloader, device, epoches=300, lr=1e-3):
    # 模型训练
    optimizer = torch.optim.Adam(model.parameters(), lr=lr)
    criterion = nn.MSELoss().to(device)

    model.train()
    for epoch in range(epoches):
        total_loss = 0
        for x, y in dataloader:
            x, y = x.to(device), y.to(device)
            predictions = model(x)
            loss = criterion(predictions, y)

            optimizer.zero_grad()
            loss.backward()
            optimizer.step()

            total_loss += loss.item()
        total_loss /= len(dataloader)
        if(epoch + 1)%10 == 0:
            print(f"Epoch: [{epoch+1}/{epoches}]  loss:{total_loss:.6f}")
```

##### 模型测试与可视化

```python
    # 模型测试
    test_X = data[50: 50+seq_len].unsqueeze(0)      # (batch_size, seq_len, 1)
    test_Y = data[50+seq_len : 50+seq_len+pred_len]
    model.eval()
    test_pred = model(test_X.to(device)).detach().cpu()     # (batch_size, pred_len, 1)
    print(test_pred.reshape(-1).shape)
    x_t = t[50+seq_len : 50+seq_len+pred_len].unsqueeze(-1).numpy()
    plt.plot(x_t, test_Y.numpy(), 'b', x_t, test_pred.numpy().reshape(-1, 1), 'r')
    plt.show()
```





## 十四、扩散模型

扩散模型(DDPM，Denoising Diffusion Probabilistic Models)的过程分为两个阶段：**前向过程（加噪）和反向过程（去噪）**。

<img src="./pytorch学习.assets/image-20260204102239238.png" alt="image-20260204102239238" style="zoom:33%;" />

#### 1. 前向过程 (Forward Diffusion Process)

我们将原始数据 $x0$ 逐渐添加高斯噪声，直到它变成纯噪声 $xT$。 每一阶段的加噪公式为：

![image-20260202104429073](./pytorch学习.assets/image-20260202104429073.png)

其中 $β_t$ 是预定义的噪声方差序列。

```python
# 例如
beta = torch.linspace(0.0001, 0.02, timesteps).to(device)
```

**关键技巧（重参数化）：** 我们不需要一步步加噪，可以直接从 $x0$ 采样得到 $xt$：

![image-20260202104956097](./pytorch学习.assets/image-20260202104956097.png)

这里<img src="./pytorch学习.assets/image-20260202105243974.png" alt="image-20260202105243974" style="zoom: 80%;" />，<img src="./pytorch学习.assets/image-20260202105330805.png" alt="image-20260202105330805" style="zoom:80%;" />

#### 2. 反向过程 (Reverse Denoising Process)

我们的目标是学习一个模型  $p_\theta(x_{t-1}|x_t)$ 来撤销噪声。由于无法直接求出分布，==我们使用神经网络（通常是 **U-Net**）来预测在== $xt$ ==时刻添加的噪声== $ϵ$。给模型输入含噪数据 $x_t$ 和时间步 $t$ ，让模型预测 “加噪过程中引入的噪声 $ϵ$

#### 3. 损失函数 (Loss Function)

扩散模型的训练目标极其简单，就是预测噪声的均方误差（MSE）：

![image-20260202110154319](./pytorch学习.assets/image-20260202110154319.png)

其中 $\epsilon$ 是真实的噪声，$\epsilon_{\theta}$ 是模型预测的噪声。

#### 4.Diffusion代码

```python
#1. 超参数与噪声调度
timesteps = 200
# 噪声方差序列
beta = torch.linspace(0.0001, 0.02, timesteps).to(device)
alpha = 1. - beta
alpha_cumprod = torch.cumprod(alpha, dim=0)
```

```python
def q_sample(x_0, t):
    """前向加噪过程"""
    noise = torch.randn_like(x_0)
    sqrt_alpha_cumprod_t = alpha_cumprod[t].sqrt().view(-1, 1, 1, 1)
    sqrt_one_minus_alpha_cumprod_t = (1 - alpha_cumprod[t]).sqrt().view(-1, 1, 1, 1)
    return sqrt_alpha_cumprod_t * x_0 + sqrt_one_minus_alpha_cumprod_t * noise, noise
```

```python
# 2. 简易UNet模型(包含时间嵌入)
class SimpleUnet(nn.Module):
    def __init__(self, *args, **kwargs) -> None:
        """输入图像，输出图像中加入的噪声"""
        super().__init__(*args, **kwargs)
        self.time_mlp = nn.Linear(1, 128)
        self.conv1 = nn.Conv2d(1, 64, 3, padding=1)
        self.conv2 = nn.Conv2d(64, 64, 3, padding=1)
        self.conv3 = nn.Conv2d(64, 1, 3, padding=1)
    
    def forward(self, x, t):
        # 简单的时间编码
        t_emb = self.time_mlp(t.float().view(-1, 1)).view(-1, 128, 1, 1)
        h = F.relu(self.conv1(x))
        h = F.relu(self.conv2(h))
        return self.conv3(h)    # 预测噪声
    
# 3.准备数据
transforms = transforms.Compose([transforms.Resize(28), transforms.ToTensor(), transforms.Normalize([0.5], [0.5])])
dataset = datasets.MNIST("./data", train=True, download=True, transform=transforms)
dataloader = DataLoader(dataset, batch_size=64, shuffle=True)
```

```python
# 4.训练
model = SimpleUnet().to(device)
optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)
for epoch in range(50):
    for i, (images, _) in enumerate(dataloader):
        images = images.to(device)
        # 施加噪声的程度
        t = torch.randint(0, timesteps, (images.shape[0], )).to(device)
        # 给图像加噪，得到t步加噪后的结果
        x_noisy, noise = q_sample(images, t)
        # 输入Unet, 输出预测的噪声
        predicted_noise = model(x_noisy, t)
        loss = F.mse_loss(noise, predicted_noise)
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
    print(f"Epoch {epoch} Loss: {loss.item():.3f}")
```

```python
@torch.no_grad()
def sample():
    model.eval()
    img = torch.randn((1, 1, 28, 28)).to(device)
    for i in reversed(range(timesteps)):
        t = torch.tensor([i]).to(device)
        predicted_noise = model(img, t)
        # 反向计算
        alpha_t = alpha[i]
        alpha_cumprod_t = alpha_cumprod[i]
        beta_t = beta[i]
        mu = (1 / alpha_t.sqrt()) * (img - (beta_t / (1 - alpha_cumprod_t).sqrt()) * predicted_noise)
        if i > 0:
            noise = torch.randn_like(img)
            img = mu + beta_t.sqrt() * noise
        else:
            img = mu
    plt.imshow(img.cpu().squeeze(), cmap="gray")
    plt.show()

sample()
```



生成结果

<img src="./pytorch学习.assets/image-20260204101041894.png" alt="image-20260204101041894" style="zoom:80%;" />

#### 5.stable diffusion

Stable Diffusion 是基于 latent 空间扩散的文本到图像模型，其核心是 “将扩散过程迁移到图像的 latent 表示上”，流程如下：

- 首先通过 自动编码器(Auto-encoder) 将原始图像压缩为低维的 latent 表示（即 “图片压缩后的版本”），同时训练对应的解码器（Decoder），使其能将 latent 表示还原为高清图像；
- 文本编码器（如 CLIP 的文本模块）将文字描述编码为文本特征向量；
- 扩散模型（以去噪 U-Net 为核心）在 latent 空间中运作：以 “带噪声的 latent 表示 + 文本特征 + 步数编号” 为输入，通过噪声预测器逐步去噪，生成与文字匹配的 “干净 latent 表示”；
- 最后用解码器将这个 latent 表示还原为最终的高清图像。



## 十五、变分自编码器VAE

### 1、自编码器与变分自编码器

<img src="pytorch学习.assets/96596f12097cdee05b17f8882afe2760.png" alt="625fa51c44a542048619905da6b14d3b.png" style="zoom:67%;" />

- **编码器（Encoder）：**将输入数据映射到低维潜在空间，捕捉输入数据的重要特征。
- **解码器（Decoder）：** 将编码的潜在表示映射回原始输入空间，重构原始数据。

在自编码器中，潜在表示是一个**固定值**，而 VAE 中，潜在表示则是一个**概率分布**。

### 2、数学推导

生成模型的根本目的，求出数据 {x1, x2, ..., xn} 的分布p(X)，基本求解方法：

![image-20260518231148271](pytorch学习.assets/image-20260518231148271.png)

但是 $p(x|z)$ 是没办法获得的，我们可以用已有的样本数据集 {x_1, …, x_n} 去得到基于已有样本的 z ，也即后验分布 p(z|x)，从而我们可以根据这些部分 z ，去近似求取 p(x)，或者从训练角度来说，**去最大化 p(x)**。

- Encoder：根据 x 求 z， 即 $p(z|x)$

- Decoder：根据 z 求 x，即 $p(x|z)$

用 Encoder 神经网络可以建模出一个 $q(z|x)$ ，来近似$p(z|x)$，两个分布的差异可以用KL散度来近似，

![image-20260518231629369](pytorch学习.assets/image-20260518231629369.png)

经过推导可以得到，

![image-20260518231651537](pytorch学习.assets/image-20260518231651537.png)

右边的项称为**变分下界 ELBO**，**最大化 p(x) 的过程就转化成了最大化变分下界**。

如何描述潜在空间 z ：可以用正态分布来表征。使用两个神经网络分别输出均值 $μ$ 和标准差 $σ$ .

![\mu = f_1(x) \\ \log \sigma^2 = f_2(x)](pytorch学习.assets/sigma^2 %3D f_2(x).png)

整个模型：

- 首先，样本进入 Encoder，Encoder 学习并输出潜在空间的平均值和标准差，得到潜在空间 Z，


- 然后再从潜在空间中采样得到 z，并进入 Decoder，Decoder 根据采样进行重构，重新生成样本。


- 根据我们的目标函数，只需要保证重构尽可能准确 + 潜在空间接近标准正态分布即可，即 ELBO 最大化。那么我们可以直接对 ELBO 进行取反作为我们的损失函数：

![eq?%5Cmathcal%7BL%7D%20%3D%20-%20%5Cmathbb%7BE%7D_%7Bz%5Csim%20q%7D%5B%5Clog%7Bp%28x%7Cz%29%7D%5D%20&plus;%20D%5Bq%28z%7Cx%29%7C%7Cp%28z%29%5D](pytorch学习.assets/log{p(xz)}] &plus; D[q(zx)p(z)].png)

### 3、代码实现：

```py
class VAE(nn.Module):
    def __init__(self, input_dim: int, latent_dim: int, hidden_dim: int = 256):
        super().__init__()
        self.latent_dim = latent_dim
        
        # 编码器
        self.encoder = nn.Sequential(
            nn.Linear(input_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, hidden_dim),
            nn.ReLU(),
        )
        self.fc_mean = nn.Linear(hidden_dim, latent_dim)
        self.fc_logvar = nn.Linear(hidden_dim, latent_dim)
        
        # 解码器
        self.decoder = nn.Sequential(
            nn.Linear(latent_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, hidden_dim),
            nn.ReLU(),
            nn.Linear(hidden_dim, input_dim),
            nn.Sigmoid(),
        )
    
    def reparameterize(self, mean, logvar):
        std = torch.exp(0.5 * logvar)
        eps = torch.randn_like(std)
        return mean + std * eps
    
    def forward(self, x):
        mean = self.fc_mean(self.encoder(x))
        logvar = self.fc_logvar(self.encoder(x))
        z = self.reparameterize(mean, logvar)
        x_recon = self.decoder(z)
        return x_recon, mean, logvar


def loss_function(x_recon, x, mean, logvar):
    recon = nn.functional.binary_cross_entropy(x_recon, x, reduction='sum')
    kl = -0.5 * torch.sum(1 + logvar - mean.pow(2) - logvar.exp())
    return recon + kl
```





## 十五、问题处理

### 1、模型选择

- 验证数据集：用来评估模型好坏的数据集。用于调整超参数
- 测试数据集：只用一次的数据集。

K 折交叉验证：

<img src="./pytorch学习.assets/QQ20250512-175541.png" style="zoom:50%;" />



### 2、梯度消失与梯度爆炸

解决梯度消失：

解决梯度爆炸：

1、梯度裁剪



### 3、ONNX部署和推理

**安装onnx**

```python
# 安装onnx
pip install onnx 
# 安装onnx runtime
pip install onnxruntime # 使用CPU进行推理
# pip install onnxruntime-gpu # 使用GPU进行推理
```

**模型转换为 onnx**

```python
import torch.onnx
import onnx

def exported_as_onnx(torch_model, onnx_file_name, input_shape, checkpoint, device):
    # 需要转换的模型
    model = torch_model
    # 加载权重
    model.load_state_dict(torch.load(checkpoint))
    model.eval()
    # 定义输入
    dummy_input = torch.randn(input_shape, requires_grad=True, device=device) 
    # 导出模型
    torch.onnx.export(model,        # 模型的名称
                    dummy_input,   # 一组实例输入
                    onnx_file_name,   # 文件保存路径/名称
                    opset_version=15,          # ONNX 算子集的版本
                    input_names = ['input'],   # 输入模型的张量的名称
                    output_names = ['output'], # 输出模型的张量的名称
                    # dynamic_axes将batch_size的维度指定为动态，
                    # 后续进行推理的数据可以与导出的dummy_input的batch_size不同
                    dynamic_axes={'input' : {0 : 'batch_size'},    
                                    'output' : {0 : 'batch_size'}})
    print(f"onnx model save in {os.path.dirname(onnx_file_name)}")
```

```python
# 导出onnx
exported_as_onnx(agent.model, "simpleCNN.onnx", [1,1,28,28], checkpoint="simpleCNN.pth", device=device)
```

**检测onnx模型是否可用**

```python
def check_onnx(onnx_model):
    """检测onnx模型是否可用"""
    try:
        onnx.checker.check_model(onnx_model)
    except onnx.checker.ValidationError as e:
        print("The model is invalid: %s"%e)
    else:
        # 模型可用时，将不会报出异常，并会输出“The model is valid!”
        print("The model is valid!")
```

```python
check_onnx("simpleCNN.onnx")
```

使用 Netron工具查看onnx模型的结构：

Netron下载网址：https://github.com/lutzroeder/netron



**使用ONNX Runtime进行推理**

```python
import onnxruntime
import numpy as np

onnx_file_name = "simpleCNN.onnx"
# 定义一个 ONNX Runtime 推理器
ort_session = onnxruntime.InferenceSession(onnx_file_name)
# 构建输入数据的字典
input_tensor = np.ones([1,1,28,28],dtype=np.float32)
ort_inputs = {ort_session.get_inputs()[0].name : input_tensor}
# 执行推理,
ort_output = ort_session.run(None, ort_inputs)[0]
```

onnx的输入和输出都是 numpy 数组。



### 4、BN 和 LN的区别

BatchNorm 和 LayerNorm的区别

BatchNorm（批量归一化）：对每个特征/通道里的元素进行归一化。不适合序列长度会变的NLP应用。

LayerNorm（层归一化）：对每个样本里的元素进行归一化。

<img src="./pytorch学习.assets/image-20250916160416822.png" alt="image-20250916160416822" style="zoom: 67%;" />
