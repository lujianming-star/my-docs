树莓派3b引脚图

![image-20240712143755568](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20240712143755568.png)

## 一、Rpi.GPIO库

### 1、GPIO.output

```python
import RPi.GPIO as GPIO
import time
GPIO.setmode(GPIO.BOARD)	#设置引脚编号模式
# GPIO.BOARD 或 GPIO.BCM
GPIO.setup(13,GPIO.OUT)		# 设置引脚模式
print("hello world")
while True:
    GPIO.output(13, GPIO.HIGH)         #将15引脚电压置高，点亮LED灯
    time.sleep(1)                      #延时1秒
    GPIO.output(13, GPIO.LOW)          #将15引脚电压置低，熄灭LED灯
    time.sleep(1)     
```

### 2、GPIO.input

```python
import RPi.GPIO as GPIO
import time
GPIO.setmode(GPIO.BOARD)
GPIO.setup(5,GPIO.IN,pull_up_down=GPIO.PUD_UP)
# 设置引脚模式，输入，上拉
while True:
    if GPIO.input(5)==GPIO.LOW:		#检测5号引脚电平
        print("low level")
    elif GPIO.input(5)==GPIO.HIGH:
        print("high level")
```

### 3、GPIO.pwm

```python
import RPi.GPIO as GPIO
import time
GPIO.setmode(GPIO.BCM)
GPIO.setup(13,GPIO.OUT)
blink = GPIO.PWM(13,1000)	# 配置13号引脚为PWM，频率1000Hz
while True:
    for i in range(100):
        blink.start(i)		# 设置占空比
        print(i)
        time.sleep(0.1)
    for i in range(100,0,-1):
        blink.start(i)
        print(i)
        time.sleep(0.1)
    blink.stop()			# 停止输出
```

## 二、串口serial

```python
# -*- coding: utf-8 -*
import serial
import time
com_tx=0
oders=123
ser = serial.Serial("/dev/ttyAMA0",115200)  # 使用GPIO串口
#ser = serial.Serial("/dev/ttyUSB0",115200) # 使用USB串口
if not ser.isOpen():
    print("open failed")
else:
    print("open success: ")
    print(ser)

try:
    while True:
        count = ser.inWaiting()
        if count > 0:
            recv = ser.read(count)      # 读取count个字节
            print("rece:",recv)
            com_tx = 'a'+str(oders)		# 将整型转为字符串
            print("transmit",com_tx)
            ser.write(com_tx.encode())  # 将字符串编码后发送
        time.sleep(0.05) 
except KeyboardInterrupt:
    if ser != None:
        ser.close()

```

```python
# 避免串口变化报错
try:
    ser = serial.Serial("/dev/ttyUSB1",115200) # 使用USB串口
except serial.serialutil.SerialException:
    ser = serial.Serial("/dev/ttyUSB0",115200) 
```



## 三、OpenCV

### 3.1 图像基础

#### 1、读取图像

```python
import cv2
img = cv2.imread('test.jpg',0)
# 读入图像
# 参数1：图像路径
# 参数2：cv2.IMREAD_COLOR：读入一副彩色图像
# cv2.IMREAD_GRAYSCALE：以灰度模式读入图像
cv2.namedWindow('image', cv2.WINDOW_NORMAL)
# 窗口命名
# 参数1：窗口名
cv2.imshow('image',img)
# 显示图像
# 参数1：窗口名
# 参数2：图像
cv2.waitKey(0)
cv2.destroyAllWindows()
```

```python
# 保存图像
cv2.imwrite('messigray.png',img)
```



#### 2、**用摄像头捕获视频**

```python
import cv2
cap = cv2.VideoCapture(0)
# 开摄像头，0是电脑自带，1是外部
while cap.isOpened():
# Capture frame-by-frame
    ret, frame = cap.read()	# 开始捕获
	# 参数1：读取帧是True / Flase
    # 参数2：每一帧
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)	
    # 每一帧的显示方式
    cv2.imshow('frame',gray)
    if cv2.waitKey(1) & 0xFF == ord('q'):	# 按q退出
        break
# When everything done, release the capture
cap.release()
cv2.destroyAllWindows()
```

```python
frame_count = 0
fps = 0
start_time = time.time()
# 获取帧率
def fps_get():
    global frame_count,start_time,fps
    frame_count += 1
    print("count:",frame_count)
    if time.time() - start_time >= 1:
        fps = int(frame_count / (time.time() - start_time))
        print("FPS:", fps)
        frame_count = 0
        start_time = time.time()
    return fps

fps = fps_get()
cv2.putText(frame, 'fps:'+str(fps), (10, 40), cv2.FONT_HERSHEY_SIMPLEX, 0.8, (255, 0, 0), 2)
```



#### 3、绘图

```python
import cv2

img = cv2.imread('test.jpg',cv2.IMREAD_COLOR)
cv2.line(img=img,pt1=(0,0),pt2=(511,511),color=(255,0,0),thickness=5)
cv2.imshow('image',img)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

```python
# 画线
cv2.line(img=img,pt1=(0,0),pt2=(511,511),color=(255,0,0),thickness=5)
# img：你想要绘制图形的那幅图像。
# 直线起点
# 直线终点
# color：形状的颜色。以 RGB 为例，需要传入一个元组，例如：（255,0,0）
# thickness：线条的粗细。
```

```python
# 画矩形
cv2.rectangle(img,(384,0),(510,128),(0,255,0),3)
# img：你想要绘制图形的那幅图像。
# 左上角坐标
# 右下角坐标
# color：形状的颜色。
# thickness：线条的粗细。
```

```python
# 画多边形
# 生成多边形的各个顶点坐标
pts = np.array([[200, 50], [300, 200], [200, 350], [100, 200]], np.int32)

# 重新整形顶点数组，将其变为顶点数 x 1 x 2 的形状
pts = pts.reshape((-1, 1, 2))

cv2.polylines(img, [pts], True, (0, 255, 0), 8)
# 第一个参数为图像，
# 第二个参数为顶点数组，
# 第三个参数为True表示封闭多边形，
# 颜色为绿色，线宽为8
```



```python
# 画圆
cv2.circle(img=img, center=(447, 63), radius=63, color=(0, 0, 255), thickness=1)
```

```python
# 标上字体
font=cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(img,'OpenCV',(10,500), font, 4,(255,255,255),2)
# 图像
# 文字
# 位置
# 字体
# 字体大小
# 颜色
# 线条的粗细
```

### 3.2核心操作

#### 1、**图像的基础操作**

```python
# 获取并修改像素值
import cv2
import numpy as np
img=cv2.imread('test.jpg')
px = img[100,100]   # 获取[100,100]像素的B，R，G值
img[100,100]=[255,255,255]  # 修改像素值
print(px)

# 获取图像属性
print(img.shape)
# 返回值是一个包含行数，列数，通道数的元组
# 如果图像是灰度图，返回值仅有行数和列数
print(img.size)
# 返回图像的像素数目
print(img.dtype)
# 返回的是图像的数据类型
```

**图像** **ROI**，要对一幅图像的特定区域进行操作

```python
import cv2
import numpy as np
img=cv2.imread('test.jpg')
ball=img[280:340,330:390]	# 选择球的部分并把他拷贝到图像的其他区域
img[273:333,100:160]=bal
```

**拆分及合并图像通道**

```python
import cv2
import numpy as np
img = cv2.imread("test.jpg")
b,g,r=cv2.split(img)	#拆分通道
#或者 b=img[:,:,0]
# img=cv2.merge(b,g,r)	# 合并通道
img = cv2.imshow("img",img)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

#### 2、**图像上的算术运算**

**图像加法**

```python
import cv2
import numpy as np
img = cv2.imread("test.jpg")
print(cv2.add(img,img))		# 大小相同才能加
```

**图像混合**

```python
img1 = cv2.imread("test.jpg")
img2 = cv2.imread("phto.jpg")
# 先将图像转为相同大小
down_points = (300, 200)
img1 = cv2.resize(img1, down_points, interpolation= cv2.INTER_LINEAR)
img2 = cv2.resize(img2, down_points, interpolation= cv2.INTER_LINEAR)
# 图像混合，按权重相加
# g (x) = (1 − α) f0 (x) + αf1 (x)
dst=cv2.addWeighted(img1,0.7,img2,0.3,0)
cv2.imshow("dst",dst)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

#### 3、**使用** **OpenCV** **检测程序效率**

```python
e1 = cv2.getTickCount()
# your code execution
e2 = cv2.getTickCount()
time = (e2 - e1)/ cv2.getTickFrequency()
```

### 3.3**OpenCV** **中的图像处理**

#### 1、**颜色空间转换**

```python
cv2.cvtColor(input_image，flag)
```

BGR*↔*Gray 的转换，我们用的 flag 就是 **cv2.COLOR_BGR2GRAY**

BGR*↔*HSV 的转换，我们用的 flag 就是 **cv2.COLOR_BGR2HSV**

H（色彩/色度）的取值范围是 [0，179]，

S（饱和度）的取值范围 [0，255]，

V（亮度）的取值范围 [0，255]

#### 2、**物体跟踪**

```python
import cv2
import numpy as np
cap=cv2.VideoCapture(0)
# 设定蓝色的阈值
lower_blue=np.array([110,50,50])
upper_blue=np.array([130,255,255])
while cap.isOpened():
    # 获取每一帧
    ret,frame=cap.read()
    # 转换到 HSV
    hsv=cv2.cvtColor(frame,cv2.COLOR_BGR2HSV)
    # 根据阈值构建掩模
    mask=cv2.inRange(hsv,lower_blue,upper_blue)
    # 对原图像和掩模进行位运算
    res=cv2.bitwise_and(frame,frame,mask=mask)
    # 显示图像
    cv2.imshow('frame',frame)
    cv2.imshow('mask',mask)
    cv2.imshow('res',res)
    k=cv2.waitKey(5)&0xFF	# 按esc退出
    if k==27:
    	break
# 关闭窗口
cv2.destroyAllWindows()
```

设定阈值和创建掩膜的另一种方法

```python
# 在get_hsv里得到hsv阈值，对下方数值进行更改
color_dist={'red':{'low':np.array([0,60,60]),'up':np.array([6,255,255])},
            'blue':{'low':np.array([57,28,113]),'up':np.array([130,241,183])},
            'green':{'low':np.array([57,68,88]),'up':np.array([92,255,255])},
            }
            
mask=cv2.inRange(erode_hsv,color_dist['blue']['low'],color_dist['blue']['up'])          
```

#### 3、**几何变换**

**扩展缩放 cv2.resize**

```python
import cv2
import numpy as np
img=cv2.imread('messi5.jpg')
# 设置缩放因子fx,fy
img=cv2.resize(img,None,fx=2,fy=2,interpolation=cv2.INTER_CUBIC)
# 设置输出图像的尺寸
down_points = (300, 200)
img = cv2.resize(img, down_points, interpolation= cv2.INTER_LINEAR)
```

**平移** **cv2.warpAffine()**

参数1：图片

参数2：移动矩阵

![image-20240217220109350](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20240217220109350.png)

参数3：img.shape的宽（列）和高（行）

```python
move = (100,100)        # 平移的x,y距离
M = np.array([[1,0,move[0]],[0,1,move[1]]],dtype=np.float32)
rows,cols,channel = img.shape
img2 = cv2.warpAffine(img,M,(cols,rows))
```

**旋转 cv2.getRotationMatrix2D**

参数1：旋转中心，

参数2：旋转角度，

参数3：旋转后的缩放因子

```python
rows,cols,channel=img.shape
M=cv2.getRotationMatrix2D((cols/2,rows/2),45,0.6)
# 构造旋转矩阵M
dst=cv2.warpAffine(img,M,(2*cols,2*rows))
cv2.imshow("img",dst)
```

**透视变换 **

```python
cv2.getPerspectiveTransform(pts1,pts2)	#变换矩阵
```

参数1：原图片4个角点坐标，（使用Setpoints函数点鼠标获取）

参数2：变换后图片4个角点坐标

```python
cv2.warpPerspective(img,M,(3000,1000))	# 透视变换
```

参数1：原图片，

参数2：变换矩阵，

参数3：变换后图像宽和高

```python
import cv2
import numpy as np
from get_points import SetPoints

img=cv2.imread('sudokusmall.png')
rows,cols,ch=img.shape

# SetPoints("win0",img)
left_up = [827,708]
right_up = [3354,674]
left_down = [659,1727]
right_down = [3395,1789]

pts1 = np.float32([left_up,right_up,left_down,right_down])
pts2 = np.float32([[0,0],[3000,0],[0,1000],[3000,1000]])

M=cv2.getPerspectiveTransform(pts1,pts2)
dst=cv2.warpPerspective(img,M,(3000,1000))
cv2.imshow("output",dst)
```

#### 4、**图像阈值**

（1）简单阈值 **cv2.threshhold()**

参数1：原图片（灰度图）

参数2：对像素值进行分类的阈值

参数3：当像素值高于（有时是小于）阈值时应该被赋予的新的像素值

参数4：阈值方法，包括

• **cv2.THRESH_BINARY**		二值化阈值

• **cv2.THRESH_BINARY_INV	**		反向二值化

• **cv2.THRESH_TOZERO**				超过阈值倍置为0

• **cv2.THRESH_TOZERO_INV**		低于阈值被置为0

返回值：**retVal**， 阈值化后的图像

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20240217232001643.png" alt="image-20240217232001643" style="zoom:50%;" />

```python
img=cv2.imread('thred.jpg',0)	# 参数0，以灰度读取
ret,thresh1=cv2.threshold(img,127,255,cv2.THRESH_BINARY)
cv2.imshow("output",thresh1)
```

（2）自适应阈值

参数1：原图像

参数2：当像素值高于（有时是小于）阈值时应该被赋予的新的像素值

参数3：计算自适应阈值的方法

**– cv2.ADPTIVE_THRESH_MEAN_C**：阈值取自相邻区域的平均值

**– cv2.ADPTIVE_THRESH_GAUSSIAN_C**：阈值取值相邻区域的加权和。

参数4：阈值方法

参数5：邻域大小（用来计算阈值的区域大小），只能是奇数3，5，7等

参数6：阈值就等于的平均值或者加权平均值减去这个常数

```python
img=cv2.imread('sudokusmall.jpg',0)
img = cv2.medianBlur(img,5)

th3 = cv2.adaptiveThreshold(img,255,cv2.ADAPTIVE_THRESH_GAUSSIAN_C,\
cv2.THRESH_BINARY,11,2)
cv2.imshow("th3",th3)
```

(3)大津算法二值化

```python
ret, thresh = cv2.threshold(imgray, 0, 255, cv2.THRESH_BINARY | cv2.THRESH_OTSU)
```



#### 5、**图像平滑**

**2D** **卷积**

```python
img=cv2.imread('test.jpg')
kernel = np.ones((5,5),np.float32)/25	# 卷积核
dst = cv2.filter2D(img,-1,kernel)		# 2D卷积
cv2.imshow("output",dst)
```

（1）平均滤波，使图像变模糊

```python
blur = cv2.blur(img,(5,5))	#参数：图片，卷积核
cv2.imshow("output",blur)
```

（2）高斯滤波

```py
blur = cv2.GaussianBlur(img,(5,5),0)
#参数：图片，卷积核，0（自动计算标准差）
cv2.imshow("output",blur)
```

（3）中值模糊

```
median = cv2.medianBlur(img,5)
```

（4）双边滤波

在保持边界清晰的情况下有效的去除噪音。

```
#9 邻域直径，两个 75 分别是空间高斯函数标准差，灰度值相似性高斯函数标准差
blur = cv2.bilateralFilter(img,9,75,75)
```

#### 6、**形态学转换**

**腐蚀 cv2.erode（）**

para1: 图片

para2: 核

对于去除白噪声很有用，也可以用来断开两个连在一块的物体等。

```python
img = cv2.imread('phto.jpg',0)
#设置结构单元
kernel = np.ones((5,5),np.uint8)
#或者
kernel = cv2.getStructuringElement(cv2.MORPH_RECT,(5,5))

erosion = cv2.erode(img,kernel)
cv2.imshow("erode",erosion)
```

**膨胀**

与腐蚀相反

```python
dilation = cv2.dilate(img,kernel)
```

**开运算**

去除噪声

```python
opening = cv2.morphologyEx(img, cv2.MORPH_OPEN, kernel)
```

**闭运算**

用来填充前景物体中的小洞，或者前景物体上的小黑点。

```python
closing = cv2.morphologyEx(img, cv2.MORPH_CLOSE, kernel)
```

#### 7、Canny边缘检测

**cv2.Canny**()

para1: 图片

para2: minVal灰度阈值

para3: maxval灰度阈值

```python
img = cv2.imread('phto.jpg',0)
edge = cv2.Canny(img,100,200)
cv2.imshow("phto",img)
cv2.imshow("canny",edge)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

#### 8、OpenCV中的轮廓

为了更加准确，要使用二值化图像。在寻找轮廓之前，要进行阈值化处理

或者 Canny 边界检测。

##### （1）查找轮廓 

**cv2.findContours()** 

para1: 阈值化后的图片

para2: 轮廓检索模式 **cv2.RETR_TREE**

para3: 轮廓近似方法 **cv2.CHAIN_APPROX_SIMPLE**

return1: 轮廓  

return2: （轮廓的）层析结构  

##### （2）绘制轮廓

 **cv2.drawContours()** 

para1: 原始图片

para2: 查找得到的轮廓

para3: 轮廓的索引，当设置为 -1 时绘制所有轮廓

para4: 轮廓的颜色

para5: 轮廓的厚度

return :图像

```python
img = cv2.imread("phto.jpg")
imgray = cv2.cvtColor(img,cv2.COLOR_BGR2GRAY)	# 得到灰度图像
ret,thresh = cv2.threshold(imgray,127,255,0)	# 阈值化
contours,hierarchy = cv2.findContours(thresh,cv2.RETR_TREE,cv2.CHAIN_APPROX_SIMPLE)	# 查找轮廓
img2 = cv2.drawContours(imgray,contours,-1,(0,255,0),2)		# 绘制轮廓
```

##### （3）轮廓特征

• 查找轮廓的不同特征，例如面积，周长，重心，边界框等。

**面积** **cv2.contourArea()**

para: 轮廓的第一个坐标

```python
contours,hierarchy = cv2.findContours(thresh,cv2.RETR_TREE,cv2.CHAIN_APPROX_SIMPLE)

area = cv2.contourArea(contours[0])
print("area:{:.2f}".format(area))
```

**轮廓周长 cv2.arcLength()** 

para1: 轮廓的第一个坐标

para2: 用来指定对象的形状是闭合的（**True**），还是打开的

```python
perimeter = cv2.arcLength(contours[0],True)
```

**轮廓近似 cv2.approxPolyDP()** 

假设我们要在一幅图像中查找一个矩形，但是由于图像的种种原因，我们不能得到一个完美的矩形,就可以使用这个函数来近似这个形状.

para1: 轮廓的第一个坐标

para2: 从原始轮廓到近似轮廓的最大距离

para3: 设定弧线是否闭合

```python
epsilon = 0.1*cv2.arcLength(contours[0],True)
approx = cv2.approxPolyDP(contours[0],epsilon,True)
```

**边界矩形**

**直边界矩形** **cv2.boundingRect()**

它不会考虑对象是否旋转。所以边界矩形的面积不是最小的.

```python
x,y,w,h = cv2.boundingRect(contours[1])
img2= cv2.rectangle(img,(x,y),(x+w,y+h),(0,255,0),2)
```

**旋转的边界矩形** **cv2.minAreaRect()**

```python
# 得到旋转矩形4个顶点坐标
rect = cv2.minAreaRect(contours[1])
box = cv2.boxPoints(rect)
# 根据4个顶点绘制多边形
pts = np.array([box[0],box[1],box[2],box[3]],np.int32)
img2 = cv2.polylines(img,[pts],True,(0,255,0),2)
```



```python
import apriltag
import cv2
import serial
import time
cap=cv2.VideoCapture(0)
usb0 = "/dev/ttyUSB0"
usb1 = "/dev/ttyUSB1"
detector = apriltag.Detector()   # 创建一个apriltag检测器
try:
    ser = serial.Serial("/dev/ttyUSB1",115200) # 使用USB串口
except serial.serialutil.SerialException:
    ser = serial.Serial("/dev/ttyUSB0",115200) 
frame_count = 0
start_time = time.time()
fps = 0

cap.set(cv2.CAP_PROP_FRAME_WIDTH,300)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 300)

def fps_get():			# 检测帧率
    global frame_count,start_time,fps
    frame_count += 1
    if time.time() - start_time >= 1:
        fps = int(frame_count / (time.time() - start_time))
#         print("FPS:", fps)
        frame_count = 0
        start_time = time.time()
    return fps

if __name__ == '__main__':
    while cap.isOpened():
        ret,frame=cap.read()		# 读取摄像头
        gs = cv2.GaussianBlur(frame, (3, 3), 0)  # 高斯滤波
        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)	# 灰度化
        try:
            tags = detector.detect(gray)			# 检测apriltags
            if tags:
                print(tags[0].tag_id)
                com_tx = 'a' + str(tags[0].tag_id)  # 将整型转为字符串
                print("transmit", com_tx)
                ser.write(com_tx.encode())  # 编码后发送到串口
        except IndexError:
            print("tags not found")

        for tag in tags:
            cv2.circle(frame, tuple(tag.corners[0].astype(int)), 4, (255, 0, 255), 2)  # left-top
            cv2.circle(frame, tuple(tag.corners[1].astype(int)), 4, (255, 0, 255), 2)  # right-top
            cv2.circle(frame, tuple(tag.corners[2].astype(int)), 4, (255, 0, 255), 2)  # right-bottom
            cv2.circle(frame, tuple(tag.corners[3].astype(int)), 4, (255, 0, 255), 2)  # left-bottom

        fps = fps_get()     # 摄像头帧率
        cv2.putText(frame, 'fps:'+str(fps), (10, 40), cv2.FONT_HERSHEY_SIMPLEX, 0.8, (255, 0, 0), 2)
        # 显示图像
        cv2.imshow('frame',frame)
        k=cv2.waitKey(5)&0xFF
        if k==27:
            break
    # 关闭窗口
    cv2.destroyAllWindows()

```



### 3.4 YOLOV5目标检测

将models和utils文件夹复制到项目路径中

```python
import torch
# 加载模型
weights = r'F:/pycharm/yolov5-master/yolov5-master/runs/train/exp13/weights/best.pt'	#训练好的best.pt路径
model = torch.hub.load('ultralytics/yolov5', 'custom', path=weights, force_reload=True)
# 加载本地下载好的模型
model = torch.hub.load('C:/Users/K/.cache/torch/hub/ultralytics_yolov5_master', 'custom', path=weights, trust_repo=True, source='local')

# 检测一张图片
img = cv2.imread("149.jpg")
results = model(img, augment=False)  # 预测
results.print()
results.show()

# 摄像头
results = model(frame, augment=False)  # 预测
for *xyxy, conf, cls in results.xyxy[0].cpu().numpy():
	x1, y1, x2, y2 = map(int, xyxy)
	label = f'{model.names[int(cls)]} {conf:.2f}'  # 得到所属类别，置信度，组成一个字符串
	cv2.rectangle(frame, (x1, y1), (x2, y2), (0, 255, 0), 2)  # 画框
	cv2.putText(frame, label, (x1, y1 - 10), cv2.FONT_HERSHEY_SIMPLEX, 0.5, (0, 255, 0), 2)  # 标注label和置信度
```

