# Matplotlib库

### 一、Pyplot绘图

- `plot()`：用于绘制线图和散点图
- `scatter()`：用于绘制散点图
- `bar()`：用于绘制垂直条形图和水平条形图
- `hist()`：用于绘制直方图
- `pie()`：用于绘制饼图
- `imshow()`：用于绘制图像
- `subplots()`：用于创建子图

### 二、绘图标记、绘图线、颜色

```python
# 画单条线
plot([x], y, [fmt])
# 画多条线
plot([x], y, [fmt], [x2], y2, [fmt2])
```

- **x, y：**点或线的节点，x 为 x 轴数据，y 为 y 轴数据，数据可以列表或数组。
- **fmt：**可选，定义基本格式（如标记、线条样式和颜色）。
- `fmt = [marker][line][color]`



**颜色字符：**'b' 蓝色，'m' 洋红色，'g' 绿色，'y' 黄色，'r' 红色，'k' 黑色，'w' 白色，'c' 青绿色，'#008000' RGB 颜色符串。多条曲线不指定颜色时，会自动选择不同颜色。

**线型参数：**'‐' 实线，'‐‐' 破折线，'‐.' 点划线，':' 虚线。

**标记字符：**'.' 点标记，',' 像素标记(极小点)，'o' 实心圈标记，'v' 倒三角标记，'^' 上三角标记，'>' 右三角标记，'<' 左三角标记...等等。

```python
import matplotlib.pyplot as plt
import numpy as np
xpoints = np.array([1, 2, 3, 4])
ypoints = np.array([6, 2, 13, 10])

plt.plot(xpoints,ypoints, 'o:r')	# 实心圆标记、虚线、红色
plt.show()
```

```python
plt.plot(ypoints, linestyle = 'dotted')

plt.plot(ypoints, color = 'r')
```



### 三、轴标签、标题、图例

```python
from matplotlib import pyplot as plt
import numpy as np
import math

x=np.arange(0,math.pi*2,0.05)
y=np.sin(x)

plt.title("RUNOOB TEST TITLE")
# 设置坐标轴名称
plt.xlabel("x - label")
plt.ylabel("y - label")
#设置坐标轴范围
plt.xlim((-5, 5))
plt.ylim((-2, 2))
#设置坐标轴刻度
my_x_ticks = np.arange(-5, 5, 0.5)
my_y_ticks = np.arange(-2, 2, 0.3)
plt.xticks(my_x_ticks)
plt.yticks(my_y_ticks)
plt.grid()	# 网格线

plt.show()
```

**title()**，**xlabel()** ，**ylabel()**  方法提供了 **loc** 参数来设置标题显示的位置，可以设置为: **'left', 'right', 和 'center'， 默认值为 'center'**。

**设置图例**

```python
plt.plot(x, y, label='网络1')
plt.plot(x,z, label='复合网络')
plt.legend()
```



需要显示中文，则在文件开头添加

```python
plt.rcParams['font.sans-serif'] = ['SimHei']      # 用来正常显示中文标签
plt.rcParams['axes.unicode_minus'] = False        # 用来正常显示负号
```



### 三、绘制多图

```
subplot(nrows, ncols, index, **kwargs)
参数1：行数
参数2：列数
参数3：索引
```

```python
import matplotlib.pyplot as plt
import numpy as np

#plot 1:
xpoints = np.array([0, 6])
ypoints = np.array([0, 100])

plt.subplot(1, 2, 1)	# 创建1行两列的子图区域，将图像放在第一个位置
plt.plot(xpoints,ypoints)
plt.title("plot 1")

#plot 2:
x = np.array([1, 2, 3, 4])
y = np.array([1, 4, 9, 16])

plt.subplot(1, 2, 2)
plt.plot(x,y)
plt.title("plot 2")

plt.suptitle("RUNOOB subplot Test")		# 大标题
plt.show()
```

### 四、散点图

```python
plt.scatter(x, y, s=None, c=None, marker=None)

# x，y：长度相同的数组，也就是我们即将绘制散点图的数据点，输入数据。
# s：点的大小，默认 20，也可以是个数组，数组每个参数为对应点的大小。
# c：点的颜色，默认蓝色 'b'，也可以是个 RGB 或 RGBA 二维行数组。
# marker：点的样式，默认小圆圈 'o'。
```



```python
# 例1
import matplotlib.pyplot as plt
import numpy as np

x = np.array([1, 2, 3, 4, 5, 6, 7, 8])
y = np.array([1, 4, 9, 16, 7, 11, 23, 18])
sizes = np.array([20,50,100,200,500,1000,60,90])
plt.scatter(x, y, s=sizes)
plt.show()
```

```python
# 绘制两组散点图
import matplotlib.pyplot as plt
import numpy as np

x = np.array([5,7,8,7,2,17,2,9,4,11,12,9,6])
y = np.array([99,86,87,88,111,86,103,87,94,78,77,85,86])
plt.scatter(x, y, color = 'hotpink')

x = np.array([2,2,8,1,15,8,12,9,7,3,11,4,7,14,12])
y = np.array([100,105,84,105,90,99,90,95,94,100,79,112,91,80,85])
plt.scatter(x, y, color = '#88c999')

plt.show()
```



### 五、读取图像

```python
import matplotlib.pyplot as plt
import matplotlib.image as mpimg

# 读取图像
image = mpimg.imread("data/image.png")      # 返回 NumPy 数组，形状为 (H, W, C)
print(image.shape)
print(image.dtype)
plt.imshow(image)
plt.show()
```

#### 绘制边框

```python
# 读取图像
image = mpimg.imread("data/image.png")      # 返回 NumPy 数组，形状为 (H, W, C)
fig, ax = plt.subplots()
ax.imshow(image)

# 定义矩形框坐标 (x, y, width, height)
rect = patches.Rectangle(
    (100, 120), 60, 60,     # (x,y)为左上角，width和height为宽高
    linewidth=2, edgecolor='r', facecolor='none'    # 边框红色，无填充
)
ax.add_patch(rect)
plt.show()
```



### 六、图片保存

```python
import matplotlib.pyplot as plt
import numpy as np

# 创建一些示例数据
x = np.linspace(0, 10, 100)
y = np.sin(x)

# 创建一个折线图
plt.plot(x, y)

# 使用plt.savefig()保存图像
plt.savefig('sine_wave.png')

# 显示图像
plt.show()

```

