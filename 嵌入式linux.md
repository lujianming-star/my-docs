### 一、系统环境搭建步骤

1、编译uboot

2、编译linux内核

3、制作根文件系统

4、系统烧写

### 二、

#### 1、安装交叉编译工具链

#### 2、开发板与PC，ubuntu网络互通

更改windows外接USB网卡的IP，更改Ubuntu的桥接网卡的IP

开发板192.168.0.232

ubuntu 192.168.0.231

windows 192.168.0.230

#### 3、NFS文件共享

[嵌入式 Linux 入门 环境篇（五、NFS 文件共享）_嵌入式linux nfs-CSDN博客](https://blog.csdn.net/weixin_42328389/article/details/127222032?spm=1001.2014.3001.5501)

#### 4、开发板挂载NFS系统

通过 NFS 我们可以在[开发板](https://so.csdn.net/so/search?q=开发板&spm=1001.2101.3001.7020)上直接通过网络访问 Ubuntu 虚拟机上的文件

ubuntu上创建的nfs文件夹在/home/ljm/linux/nfs

（1）开发板挂载NFS文件系统

首先确保开发板可以ping通ubuntu，登录到开发板后执行下列指令

使用`showmount -e` 指令在开发板查看主机的共享文件夹

```
$ showmount -e ubuntu的ip地址
```

挂载指令

```shell
$ mount -t nfs -o nolock,nfsvers=3 192.168.0.231:/home/ljm/linux/nfs /mnt
#挂载类型：nfs
#挂载的ubuntu ip:192.168.2.139
#挂载的ubuntu的目录:/home/ljm/linux/nfs
#挂载到开发板的目录: /mnt
```

挂载之后，将交叉编译后的hello程序复制到ubuntu的nfs目录下，就可以在开发板的mnt中找到hello程序并运行

### 第十二章 文件IO

系统调用IO：**open/read/write/lseek/close**

标准IO：**fopen/fread/fwrite/flseek/fclose**

#### 1、open函数

(1)打开文件

```c
fd = open(argv[1], O_RDWR);     //参数1：文件名，参数2：O_RDWR可读可写
```



```
#查看系统参考手册
$ man man
```

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241023211709749.png" alt="image-20241023211709749" style="zoom:80%;" />

**参考系统手册完成open.c的编写，查看某些系统函数的参数，返回值，以及需要调用的头文件**

```shell
#在第2页里有系统接口函数说明
$ man 2 open
# 查看printf库的内容
$ man 3 printf
```

需要包含的头文件，和声明示例

```c
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
int open(const char *pathname, int flags);
int open(const char *pathname, int flags, mode_t mode);
```

```c
fd = open(argv[1], O_RDWR);     //参数1：文件名，参数2：O_RDWR可读可写
//返回文件句柄fd
```

```shell
#编译运行open.c
gcc -o open open.c
#加上& 表示在后台运行，会输出进程ID
./open 1.txt &
#进入该进程ID
cd /proc/ID号
```

(2)创建文件

```c
fd = open(argv[1], O_RDWR | O_CREAT | O_TRUNC, 0777);
//可读可写，若不存在则创建文件，若已经存在则
//0777代表创建该文件的权限,注意open函数里指定有些权限不能给予
```

```shell
#用法
$ gcc -o create create.c
$ ./create 1.txt
```

#### 2、write函数

写文件

```c
#include <unistd.h>

ssize_t write(int fd, const void *buf, size_t count);
//往fd中写入count个字节的buf内容
//返回一次写入的字节数
```

```c
//源码
    for (i = 2; i < argc; i++)      //写入argv[2]及后面的数据
    {
        len = write(fd, argv[i], strlen(argv[i]));  //返回一次写入的字节数
        if (len != strlen(argv[i]))
        {
            perror("write");
            break;
        }
        write(fd, "\r\n", 2); //每写入一个串，就换行
    }
```

```shell
#用法
$ gcc -o write write.c
$ ./write 1.txt iamljm hello
#这样会依次在最后写入字符串
```

```shell
#另外的写入文件的方式
$ echo str1 > 1.txt		#写入str1
$ echo str2 >> 1.txt	#追加写入str2
```

#### 3、read函数

```c
#include <unistd.h>
ssize_t read(int fd, void *buf, size_t count);
```

从文件句柄fd中读出count个字节，存入buf中，返回读出的字节数

```c
len = read(fd, buf, sizeof(buf)-1); //读字节存入buf
```

```shell
#用法
$ gcc -o read read.c
$ ./read 1.txt
#读出文件里的所有字节
```

#### 4、内部机制

应用程序app通过调用glibc提供的系统接口函数来访问linux内核

```shell
$ gcc -o app_libc_kernel 06_app_libc_kernel.c
#后台运行
$ ./app_libc_kernel 1.txt &
[1] 10167	#进程ID
fd = 3
$ ps		#显示进程信息
    PID TTY          TIME CMD
  10008 pts/1    00:00:00 bash
  10167 pts/1    00:00:00 app_libc_kernel
  10168 pts/1    00:00:00 ps

$ cd /proc/10167/fd
$ ls -l
```

lrwx------ 1 ljm ljm 64 10月 25 11:03 0 -> /dev/pts/1     stdin
lrwx------ 1 ljm ljm 64 10月 25 11:03 1 -> /dev/pts/1	stdout
lrwx------ 1 ljm ljm 64 10月 25 11:03 2 -> /dev/pts/1	stderr
lr-x------ 1 ljm ljm 64 10月 25 11:03 3 -> /home/ljm/learn_linux/06_fileio/06_app_libc_kernel/1.txt

上图代表文件打开的0，1，2号文件

```
使用scanf()可以从0号文件句柄读到数据
使用printf()向1号文件句柄打印信息
使用perror()向2号文件句柄打印错误信息
```

每个进程有自己的"文件句柄空间，即fd"

#### 5、dup函数

复制一个文件句柄fd，当再次从同一个文件read数据时，会从下一个位置读取

```c
#include <unistd.h>

int dup(int oldfd);
int dup2(int oldfd, int newfd);
int dup3(int oldfd, int newfd, int flags);
```

```c
int fd = open(argv[1], O_RDONLY);
int fd2 = open(argv[1], O_RDONLY);
int fd3 = dup(fd);
read(fd, buf, 1);     //从文件句柄fd读1个字节到Buf
read(fd2, buf2, 1);
printf("data get from fd : %c\n", buf[0]);
printf("fd2 = %d\n", fd2);
read(fd3, buf, 1);
printf("data get from fd3: %c\n", buf[0]);
```

```shell
#运行
$ ./dup 1.txt		#1.txt内容为123
fd = 3		#3号句柄
fd2 = 4
fd3 = 5
data get from fd : 1	#读到数据1
data get from fd2: 1	#读到数据1
data get from fd3: 2	#读到数据2
```

对于dup2函数，可以指定新的文件句柄号，将旧的文件句柄复制到新的文件句柄

```c
int dup2(int oldfd, int newfd);
```

```c
fd = open(argv[1], O_RDWR | O_CREAT | O_TRUNC, 0777);
dup2(fd, 1);
//printf的内容将被重定向到fd对应的文件
printf("hello, world\n");  /* 打印到fd=1的文件   */
```

```shell
$ ./dup2 1.txt
$ cat 1.txt		#1.txt的内容变成了hello,world
hello, world
```

#### 6、Framebuffer应用编程

##### (1) 含义

- 在 Linux 系统中通过 Framebuffer 驱动程序来控制 LCD。
- Framebuffer 就是一块内存，里面保存着一帧图像。

- **Framebuffer 中保存着一帧图像的每一个像素颜色值**。

- 假设 LCD 的分辨率是 1024x768，每一个像素的颜色用 32 位来表示，那么 Framebuffer 的大小就是：1024x768x32/8=3145728 字节。

##### **(2) LCD的驱动原理：**

①驱动程序设置好 LCD 控制器：

​	根据 LCD 分辨率、BPP 分配 Framebuffer。

②APP 使用 ioctl 获得 LCD 分辨率、BPP

③APP 通过 mmap 映射 Framebuffer，在 Framebuffer 中写入数据

可以用以下公式算出**(x,y)坐标处像素对应的 Framebuffer 地址**：

```
(x，y)像素起始地址=fb_base+(xres*bpp/8)*y + x*bpp/8
```

fb_base为framebuffer的起始地址，

xres为LCD屏幕的行分辨率，bpp为颜色位数

##### (3) 涉及的API

①**open函数**

```c
//打开设备节点
fd_fb = open("/dev/fb0", O_RDWR);
```

②**ioctl** **函数**

控制设备

```c
#include <sys/ioctl.h>
int ioctl(int fd, unsigned long request, ...);
```

fd 表示文件描述符；

request 表示与驱动程序交互的命令，用不同的命令控制驱动程序输出我们需要的数据；

… 表示可变参数 arg，根据 request 命令，设备驱动程序返回输出的数据。

返回值：打开成功返回文件描述符，失败将返回-1。

```c
static struct fb_var_screeninfo var;
//从LCD设备里读出屏幕的可变信息到var中
ioctl(fd_fb, FBIOGET_VSCREENINFO, &var)
```

fb_var_screeninfo里重要的成员有：行分辨率xres, 列分辨率yres, 颜色位数bits_per_pixel

③**mmap函数**

映射设备文件到内存中，获取framebuffer的基地址

```c
#include <sys/mman.h>
void *mmap(void *addr, size_t length, int prot, int flags,int fd, off_t offset);
```

addr 表示指定映射的內存起始地址，通常设为 NULL 表示让系统自动选定地址，并在成功映射后返回该地址；

length 表示将文件中多大的内容映射到内存中；

prot 表示映射区域的保护方式.

Flags 表示影响映射区域的不同特性

返回值：若成功映射，将返回指向映射的区域的指针，失败将返回-1。

```c
//framebuffer的大小
screen_size = var.xres * var.yres * var.bits_per_pixel / 8;
fb_base = (unsigned char *)mmap(NULL , screen_size, PROT_READ | PROT_WRITE, MAP_SHARED, fd_fb, 0);
```

代码在\07_framebuffer的show_pixel.c

```shell
#编译
$ ${CC} -o show_pixel show_pixel.c
$ mv show_pixel ~/linux/nfs/
#在开发板上挂载，运行
$ mount -t nfs -o nolock,nfsvers=3 192.168.0.231:/home/ljm/linux/nfs /mnt
$ ./show_pixel
```

### 第十三章 文字显示

#### 1、字符点阵显示

代码在/08_show_ascii

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241026115913386.png" alt="image-20241026115913386" style="zoom:80%;" />

- 在 Linux 内核源码中有这个文件：**lib\fonts\font_8x16.c**，里面以数组形式保存各个字符的点阵，字符的大小是8x16
- **有 16 行数值，每行 1 个字节。每一个节对应右侧一行中 8 个像素**：

- 像素从右边数起，bit0 对应第 0 个像素，bit1 对应第 1 个像素，……，bit7 对应第 7 个像素。某位的值为 1 时，表示对应的像素要被点亮；值为 0 时表示对应的像素要熄灭。

- 所以要显示某个字符时，根据它的 ASCII 码在 fontdata_8x16 数组中找到

它的点阵，然后取出这 16 个字节去描画 16 行像素。

```c
void lcd_put_ascii(int x, int y, unsigned char c)
{
	//代表字符c的首地址
	unsigned char *dots = (unsigned char *)&fontdata_8x16[c*16];
	int i, b;
	unsigned char byte;
	//1个字符有16个字节
	for (i = 0; i < 16; i++)
	{
		byte = dots[i];
		for (b = 7; b >= 0; b--)	//每个字节有8位
		{
			if (byte & (1<<b))		//判断这1位是0还是1
			{
				/*显示为1*/
				lcd_put_pixel(x+7-b, y+i, 0xffffff); /* 白 */
			}
			else
			{
				/*显示为0*/
				lcd_put_pixel(x+7-b, y+i, 0); /* 黑 */
			}
		}
	}
}
```

#### 2、交叉编译freetype

(1)头文件

**编译程序时去哪找头文件？**

系统目录：就是交叉编译工具链里的某个 include 目录；也可以自己指定：

编译时用 “ -I dir ”选项指定。

**链接时去哪找库文件？**

系统目录：就是交叉编译工具链里的某个 lib 目录；也可以自己指定：链接

时用 “ -L dir ”选项指定。

**运行时去哪找库文件？**

系统目录：就是板子上的/lib、/usr/lib 目录；也可以自己指定：运行程

序用环境变量 LD_LIBRARY_PATH 指定。

**运行时不需要头文件，所以头文件不用放到板子上**

(2) 怎么确定系统目录

```shell
echo 'main(){}'| arm-poky-linux-gnueabi-gcc -E -v -
```

(3) 交叉编译开源软件时，如果它里面有 configure，万能命令如下：

```shell
./configure --host=arm-poky-linux-gnueabi --prefix=$PWD/tmp
make
make install
```

就可以在当前目录的 tmp 目录下看见 bin, lib, include 等目录，里面存

有可执行程序、库、头文件。

进入tmp目录下的include目录，将头文件的内容全部拷贝到系统目录，将库文件的内容拷贝到库文件的系统目录

```shell
cd ./tmp/include
cp * -rf /opt/fsl-imx-x11/4.1.15-2.1.0/sysroots/x86_64-pokysdk-linux/usr/lib/arm-poky-linux-gnueabi/gcc/arm-poky-linux-gnueabi/5.3.0/include
cd ./tmp/lib
cp * -rfd /opt/fsl-imx-x11/4.1.15-2.1.0/sysroots/x86_64-pokysdk-linux/usr/lib/arm-poky-linux-gnueabi/gcc/arm-poky-linux-gnueabi/5.3.0/
```

#### 3、使用freetype显示单个文字

代码在\10_freetype\02_freetype_show_font

```shell
#编译
${CC} -o freetype_show_font freetype_show_font.c -lfreetype
#将程序和字体文件都拷到nfs中
cp freetype_show_font simsun.ttc ~/linux/nfs
#在开发板上运行，需要加上字体文件参数和字体大小参数
./freetype_show_font simsun.ttc 100
```

#### 4、使用freetype显示一行文字

代码在\10_freetype\04_show_line

```shell
${CC} -o show_line show_line.c -lfreetype
mv show_line ~/linux/nfs
#指定字体文件，显示坐标，字体大小<font_file> <lcd_x> <lcd_y> [font_size]
./show_line simsun.ttc 10 10 50
```

### 第十四章 输入系统应用编程

#### 1、输入系统框架

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241027114355404.png" alt="image-20241027114355404" style="zoom: 67%;" />

假设用户程序直接访问/dev/input/event0 设备节点，或者使用 tslib 访问设备节点，数据的流程如下：

①**APP 发起读操作，若无数据则休眠**；

②用户操作设备，硬件上产生中断；

③**输入系统驱动层对应的驱动程序处理中断**：

​	读取到数据，转换为标准的输入事件，**向核心层汇报**。

​	所谓**输入事件就是一个“struct input_event”结构体**。

④核心层可以决定把输入事件转发给上面哪个 handler 来处理，比如：evdev_handler、kbd_handler、joydev_handler 等等。

⑤APP 对输入事件的处理：

APP 获 得 数 据 的 方 法 有 2 种 ： 直 接 访 问 设 备 节 点 ( 比 如

/dev/input/event0,1,2,...)，或者通过 tslib、libinput 这类库来间接访

问设备节点。

##### (1) linux内核对输入设备的表示

![image-20241027114920348](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241027114920348.png)

##### (2) 输入事件的表示

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241027115025537.png" alt="image-20241027115025537" style="zoom:67%;" />

input_event ：type(哪类事件)、code(哪个事件)、value(事件值)

**①type：表示哪类事件**

比如 EV_KEY 表示按键类、EV_REL 表示相对位移(比如鼠标)，EV_ABS 表示

绝对位置(比如触摸屏)。

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241027120303146.png" alt="image-20241027120303146" style="zoom:67%;" />

**②code：表示该类事件下的哪一个事件**

比如对于 EV_KEY(按键)类事件，它表示键盘。

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241027120336060.png" alt="image-20241027120336060" style="zoom:67%;" />

对于触摸屏，它提供的是绝对位置信息，有 X 方向、Y 方向，还有压力值。

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241027115324752.png" alt="image-20241027115324752" style="zoom:67%;" />

**③value：表示事件值**

对于按键，它的 value 可以是 0(表示按键被按下)、1(表示按键被松开)、

2(表示长按)；对于触摸屏，它的 value 就是坐标值、压力值。

④事件之间的界线

APP 怎么知道它已经读到了完整的数据？

驱动程序上报完一系列的数据后，会上报一个“同步事件”，表示数据上报完

毕。同步事件也是一个 input_event 结构体，它的 type、code、value 三项都

是 0。

#### 2、调试技巧

（1）查看输入设备节点 `ls /dev/input/* -l`

```shell
root@imx6qsabresd:/# ls /dev/input/* -l
crw-rw---- 1 root input 13, 64 Oct 27 11:45 /dev/input/event0
crw-rw---- 1 root input 13, 65 Oct 27 11:45 /dev/input/event1
crw-rw---- 1 root input 13, 66 Oct 27 11:45 /dev/input/event2
lrwxrwxrwx 1 root root       6 Oct 27 11:45 /dev/input/keypad -> event2
crw-rw---- 1 root input 13, 63 Oct 27 11:45 /dev/input/mice
crw-rw---- 1 root input 13, 32 Oct 27 11:45 /dev/input/mouse0
crw-rw---- 1 root input 13, 33 Oct 27 11:45 /dev/input/mouse1
lrwxrwxrwx 1 root root       6 Oct 27 11:45 /dev/input/touchscreen0 -> event0

/dev/input/by-path:
total 0
lrwxrwxrwx 1 root root 9 Oct 27 11:45 platform-21a8000.i2c-event -> ../event1
lrwxrwxrwx 1 root root 9 Oct 27 11:45 platform-gpio-keys-event -> ../event2

```

(2) 确定设备节点对应的硬件

```shell
cat /proc/bus/input/devices
```

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241027120728152.png" alt="image-20241027120728152" style="zoom: 80%;" />

![image-20241027120749913](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241027120749913.png)

EV=b代表1011，支持0号，1号，3号事件，即

\#define EV_SYN      0x00

\#define EV_KEY      0x01

\#define EV_ABS      0x03

(3)调试输入设备

```shell
hexdump /dev/input/event0
```

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241027150559817.png" alt="image-20241027150559817" style="zoom:80%;" />

type=0003对于EV_ABS，code 为 0x35 对 应ABS_MT_POSITION_X；code 为 0x36 对应 ABS_MT_POSITION_Y。type=0000代表同步事件

#### 3、编写APP获取输入信息

app访问硬件的4种方式：查询，休眠-唤醒，poll方式，异步通知

(1)**现场编程读取** 01_get_input_info.c

代码在11_input/01_app_demo/01_get_input_info.c

```c
#include <linux/input.h>		//包含输入设备头文件
struct input_id id;
unsigned int evbit[2];
fd = open(argv[1], O_RDWR);		//打开设备节点
err = ioctl(fd, EVIOCGID, &id);		//控制输入设备，EVIOCGID获取设备ID，
len = ioctl(fd, EVIOCGBIT(0, sizeof(evbit)), &evbit);	//获取输入设备对应的事件bit，返回读到了多少数据
```

```shell
#运行指令
./01_get_input_info /dev/input/event0
```

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241027204255795.png" alt="image-20241027204255795" style="zoom:67%;" />

打印出id信息和所支持的事件类型

(2) **查询方式**

APP 调用 open 函数时，传入“O_NONBLOCK”表示“非阻塞”。

APP 调用 read 函数读取数据时，如果驱动程序中有数据，那么 APP 的 read函数会返回数据，否则也会立刻返回错误。

(3)**唤醒方式**

APP 调用 open 函数时，不要传入“O_NONBLOCK”。

APP 调用 read 函数读取数据时，如果驱动程序中有数据，那么 APP 的 read函数会返回数据；否则 APP 就会在内核态休眠。

代码在11_input/01_app_demo/02_input_read.c

```c
//打开输入设备
if (argc == 3 && !strcmp(argv[2], "noblock"))	//传入了noblock参数，以非阻塞方式打开
	fd = open(argv[1], O_RDWR | O_NONBLOCK);
else								//以休眠-唤醒的方式打开
	fd = open(argv[1], O_RDWR);
//读取数据
struct input_event event;
len = read(fd, &event, sizeof(event));	//将读出的数据存到event结构体
if (len == sizeof(event))
	printf("get event: type = 0x%x, code = 0x%x, value = 0x%x\n", event.type, event.code, event.value);
else
	printf("read err %d\n", len);
```

```shell
#运行指令
./02_input_read /dev/input/event0 noblock
#或者
./02_input_read /dev/input/event0
```

以休眠-唤醒来读取时，触摸屏幕，就会打印出信息

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241027212349173.png" alt="image-20241027212349173" style="zoom:80%;" />



(4) **POLL/SELECT机制**

设置闹钟来等待某些事件发生。**指定超时时间**，在这段时间内，**条件合适时(比如有数据可读、有空间可写)就会立刻返回**，否则等到“超时时间”结束时返回错误。

```c
#include <poll.h>
int poll(struct pollfd *fds, nfds_t nfds, int timeout);
```

```c
//参数1fds是一个结构体数组
//确定要监测哪个文件fd，查询什么事件events，
struct pollfd {
int   fd;         /* file descriptor */
short events;     /* requested events */
short revents;    /* returned events */
           };
//监测出的事件存在revents中
```

监测的事件类型有

```
事件类型 说明
POLLIN 有数据可读
POLLRDNORM 等同于 POLLIN
POLLPRI 高优先级数据可读
POLLOUT 可以写数据
POLLWRNORM 等同于 POLLOUT
POLLERR 发生了错误
POLLHUP 挂起
POLLNVAL 无效的请求，一般是 fd 未 open
```

```c
//源码
struct pollfd fds[1];	//只监测1种事件
nfds_t nfds = 1;		//只监测1种事件
fd = open(argv[1], O_RDWR | O_NONBLOCK);	//非阻塞打开
```

```c
fds[0].fd = fd;		//要监测的文件
fds[0].events  = POLLIN;	//期望“读事件”
fds[0].revents = 0;			//状态返回，清零
ret = poll(fds, nfds, 5000);
if (ret > 0)				//代表有事件数据
{
    if (fds[0].revents == POLLIN)	//监测的事件正确，才读取数据
    {
        //poll闹钟响起，就一直读取数据
        while (read(fd, &event, sizeof(event)) == sizeof(event))
        {
            printf("get event: type = 0x%x, code = 0x%x, value = 0x%x\n", event.type, event.code, event.value);
        }
    }
}
else if (ret == 0)		//超时
    printf("time out\n");
else					//出错
    printf("poll err\n");
```

```c
#运行指令
./03_input_read_poll /dev/input/event0
```

超过时间没动作，输出timeout，否则打印事件信息

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241028142206918.png" alt="image-20241028142206918" style="zoom:80%;" />

**(5) 异步通知方式**

 APP 可以忙自己的事，当驱动程序用数据时它会主动给APP 发信号，令 APP 执行信号处理函数

- APP 注册**信号处理函数**

- 由驱动程序向应用程序发送**SIGIO**信号，表示有IO事件要处理

- APP 收到后执行信号处理函数，

```c
#include <signal.h>
typedef void (*sighandler_t)(int);		//信号处理函数
sighandler_t signal(int signum, sighandler_t handler);
```

```c
//源码
/* 注册信号处理函数 */
signal(SIGIO, my_sig_handler);
/* 打开驱动程序 */
fd = open(argv[1], O_RDWR | O_NONBLOCK);
/* 把APP的进程号告诉驱动程序 */
fcntl(fd, F_SETOWN, getpid());
/* 使能"异步通知" */
flags = fcntl(fd, F_GETFL);
fcntl(fd, F_SETFL, flags | FASYNC);	//设置flag里面的FASYNC位为1
while (1)		//主任务
{
    printf("main loop count = %d\n", count++);
    sleep(2);
}
```

```c
void my_sig_handler(int sig)	//信号处理函数，读取事件数据
{
	struct input_event event;
	while (read(fd, &event, sizeof(event)) == sizeof(event))
	{
		printf("get event: type = 0x%x, code = 0x%x, value = 0x%x\n", event.type, event.code, event.value);		
	}
}
```

```shell
#运行指令
./05_input_read_fasync /dev/input/event0
```

有触屏动作时，就中断主进程，进入信号处理函数

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241028145030986.png" alt="image-20241028145030986" style="zoom:80%;" />

#### 4、使用tslib读取触摸屏数据

tslib是一个触摸屏的开源库

（1）交叉编译tslib

参考交叉编译freetype

交叉编译 tslib，把头文件、库文件放到工具链目录下

(2) **测试** **tslib**

把前面编译出来的 tslib-1.21/tmp/部分文件复制到板子，把库文件放到系统库里

```shell
cp /mnt/tslib-1.21/tmp/lib/ts -rfd /lib
cp /mnt/tslib-1.21/tmp/lib/*so* -d /lib
cp /mnt/tslib-1.21/tmp/bin/* /bin
cp /mnt/tslib-1.21/tmp/etc/ts.conf -d /etc
```

```shell
./tmp/bin/ts_test_mt
```

### 第十五章 网络编程

数据传输三要素：来源，目的，长度

**服务器：被动地响应请求；客户端：主动地发起请求**

![image-20241030215854803](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241030215854803.png)

网站服务器平时安静地呆着，浏览器主动发起数据请求

#### 15.1网络通信概述

**IP和端口**：表示来源时，会有不同的IP，不同的端口，同一个IP下会有多个端口

**传输方式**：**TCP**(可靠，有连接)， **UDP**(不可靠，无连接)

#### 15.2 TCP传输

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241101120303162.png" alt="image-20241101120303162" style="zoom:67%;" />

**服务器**需要不断的监测某个端口：

- 打开通信终端：socket()
- 绑定服务器的IP, 端口 :bind( )
- 开始监测数据：listen( )
- 接收连接：accept( )
- 收发数据：send, recv( )

**客户端**

- 打开通信终端：socket()
- 建立连接：connect()
- 收发数据：send, recv( )

##### 1、相关API

**socket()** 

**打开通信终端**

```c
#include <sys/types.h>         
#include <sys/socket.h>

int socket(int domain, int type,int protocol);**
/*domain 主机采用的通讯协族(AF_UNIX 和 AF_INET 等)。一般使用AF_INET 
 type 网络程序所采用的通讯协议(SOCK_STREAM,SOCK_DGRAM 等)。
 SOCK_STREAM ： TCP 协议。
 SOCK_DGRAM ： UDP 协议，
protocol。一般定为0
*/
```

```c
//例
int iSocketServer = socket(AF_INET, SOCK_STREAM, 0);
//成功时返回文件描述符，失败时返回-1
//在server.c是iSocketServer，在client.c是iSocketClient
```

**bind()** 

**绑定服务器的IP, 端口 **

```c
int bind(int sockfd, struct sockaddr *my_addr, int addrlen);
/* sockfd 是由 socket 函数调用返回的文件描述符。
   my_addr 服务器地址。
   addrlen 是 sockaddr 结构的长度。*/
```

**struct sockaddr**的内容

```c
struct sockaddr_in{
unsigned short sin_family;
unsigned short sin_port;
struct in_addr sin_addr;
unsigned char sin_zero[8];
}
#define SERVER_PORT 8888
struct sockaddr_in tSocketServerAddr;	//服务器地址
//初始化sockaddr结构体的参数
tSocketServerAddr.sin_family = AF_INET;		//IPv4协议
tSocketServerAddr.sin_port = htons(SERVER_PORT); //要监听的端口号8888 ,htons将主机字节序转换成网络字节序*/
tSocketServerAddr.sin_addr.s_addr = INADDR_ANY;	//监测所有IP，可以和任何主机通信
memset(tSocketServerAddr.sin_zero, 0, 8);	//赋为0即可
```

```c
//例子
int	iRet = bind(iSocketServer, (const struct sockaddr *)&tSocketServerAddr, sizeof(struct sockaddr));
//绑定成功返回0，失败返回-1
```

**listen()**

**开始监听数据**

```c
int listen(int sockfd,int backlog);
/* sockfd 是 socket返回的文件描述符。
backlog 当有多个客户端程序和服务端相连时，设置请求排队的最大长度。*/
```

```c
//例子
iRet = listen(iSocketServer, 10);	//可以同时监听10路连接
```

**accept()** 

**接收来自客户端的连接请求**

```c
int accept(int sockfd, struct sockaddr *addr,int *addrlen);
/*
sockfd 是 socket返回的文件描述符
addr：存放客户端的地址信息
addrlen：地址的长度 */
```

```c
//例子
struct sockaddr_in tSocketClientAddr;	//客户端地址
int iAddrLen = sizeof(struct sockaddr);	//地址长度
int iSocketClient = accept(iSocketServer, (struct sockaddr *)&tSocketClientAddr, &iAddrLen);

/*accept 调用时，服务器端的程序会一直阻塞到有一个客户程序发出了连接。
accept 成功时返回最后的服务器端的文件描述符，这个时候服务器端可以向该
描述符写信息了，失败时返回-1 */
```

**recv()**

**客户或者服务器都用 recv 函数从 TCP 连接的另一端接收数据。**

```c
ssize_t recv(int sockfd, void *buf, size_t len, int flags);
/*accept返回的客户端文件描述符；
buf 缓冲区，用来存放 recv 函数接收到的数据；
len buf 的长度；
flags 一般置 0。*/
```

```c
/* 接收客户端发来的数据并显示出来 */
unsigned char ucRecvBuf[1000];
int iRecvLen = recv(iSocketClient, ucRecvBuf, 999, 0);
if (iRecvLen <= 0)		//接受错误
{
	close(iSocketClient);	//关闭
	return -1;
}
else	//收到数据
{
	ucRecvBuf[iRecvLen] = '\0';	//字符串结尾
	//打印出客户端编号和对应的数据
	printf("Get Msg From Client %d: %s\n", iClientNum, ucRecvBuf);
}
```

**fork()**

**复制一个子进程**

```c
if(!fork())
{  //... 
}
//fork复制子进程成功时，返回0，if里的内容由子进程来运行，主进程则去运行其他程序
```

**connect( )**

**与服务器建立连接**

```c
int connect(int sockfd, struct sockaddr * serv_addr,int addrlen);
/*在 connect 中所指定的地址是想与之通信的服务器的地址。
sockfd 是 socket 函数返回的文件描述符。
serv_addr 储存了服务器端的连接信息，其中 sin_add 是服务端的地址。
addrlen 是 serv_addr 的长度*/
```

 connect 函数是客户端用来同服务端连接的.成功时返回 0，失败时返回-1。

```c
struct sockaddr_in tSocketServerAddr;	//服务器地址
tSocketServerAddr.sin_family = AF_INET;
tSocketServerAddr.sin_port = htons(SERVER_PORT);	//端口号  
//将命令行参数argv[1]给定的IP地址转换，存入tSocketServerAddr.sin_addr中
inet_aton(argv[1], &tSocketServerAddr.sin_addr);	
memset(tSocketServerAddr.sin_zero, 0, 8);
//与指定IP的服务器建立连接
iRet = connect(iSocketClient, (const struct sockaddr *)&tSocketServerAddr, sizeof(struct sockaddr));	
```

**send()**

**客户或者服务器都用 send 函数来向 TCP 连接的另一端发送数据**

```c
ssize_t send(int sockfd, const void *buf, size_t len, int flags);
/*sockfd 指定发送端描述符；
buf 发送数据缓冲区；
len 要发送的数据的字节数；
flags 一般置 0。*/
```

```c
unsigned char ucSendBuf[1000];
if (fgets(ucSendBuf, 999, stdin))	//从stdin中读取数据存入ucSendbuf
{
//发送数据
int iSendLen = send(iSocketClient, ucSendBuf, strlen(ucSendBuf), 0);
}
```

##### 2、程序运行

代码在12_socket/tcp

```shell
#终端1
$ ./server
#终端2
$ ./client 192.168.59.128
```



<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241101211358938.png" alt="image-20241101211358938" style="zoom:80%;" />

![image-20241101211418412](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241101211418412.png)

##### 3、僵死进程处理

当杀死客户端./client程序时，使用`ps -A`查看进程时，出现 server <defunct>的进程，称为僵死进程。需要由父进程收尸。

```c
//在server.c的main函数里加入下面语句
signal(SIGCHLD,SIG_IGN);
```

#### 15.3 UDP传输

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241102145215171.png" alt="image-20241102145215171" style="zoom:67%;" />

**服务器**需要不断的监测某个端口：

- 打开通信终端：socket()
- 绑定服务器的IP, 端口 :bind( )
- 收发数据：sendto(), recvfrom( )

**客户端**

- 打开通信终端：socket()
- 建立连接：connect()      (可选)
- 收发数据：send(), sendto(), recv(), recvfrom()

##### 1、相关API

**recvfrom( )**

**获得发送者的地址和发送来的数据**

```c
ssize_t recvfrom(int sockfd, void *buf, size_t len, int flags,
 struct sockaddr *src_addr, socklen_t *addrlen);
 /*
 sockfd socket返回的客户端描述符
 buf	接收数据缓冲区
 len	缓冲区长度
 flags	一般为0
src_addr 是一个 struct sockaddr 类型的变量，该变量保存源机的 IP 地
址及端口号。
addrlen 常置为 sizeof(struct sockaddr)
```

```c
int iAddrLen = sizeof(struct sockaddr);
unsigned char ucRecvBuf[1000];	
//接收数据，获得发送者的地址数据存入tSocketClientAddr，传输的信息存入ucRecvBuf
int iRecvLen = recvfrom(iSocketServer, ucRecvBuf, 999, 0, (struct sockaddr *)&tSocketClientAddr, &iAddrLen);
```

**sendto( )**

**和 send 相似，区别在于 sendto 允许指定一个目标地址。使用sendto发送时，可不使用connect函数建立连接**

```c
ssize_t sendto(int sockfd, const void *buf, size_t len, int flags,const struct sockaddr *dest_addr, socklen_t addrlen);
/*sockfd 指定发送端描述符；
buf 发送数据缓冲区；
len 要发送的数据的字节数；
flags 一般置 0
dest_addr 表示目地机的 IP 地址和端口号信息
addrlen 常常被赋值为 sizeof （struct sockaddr）*/
```

```c
struct sockaddr_in tSocketServerAddr;
unsigned char ucSendBuf[1000];
//服务器地址结构体
tSocketServerAddr.sin_family      = AF_INET;
tSocketServerAddr.sin_port        = htons(SERVER_PORT);  /* host to net */
inet_aton(argv[1], &tSocketServerAddr.sin_addr)

int iAddrLen = sizeof(struct sockaddr);
//使用sendto发送时，不需要用connect()建立连接
iSendLen = sendto(iSocketClient, ucSendBuf, strlen(ucSendBuf), 0,
(const struct sockaddr *)&tSocketServerAddr, iAddrLen);
```

**sendto** 函数也返回实际发送的数据字节长度或在出现发送错误时返回-1。

##### 2、程序运行

代码在12_socket/udp

### 第十六章 多线程编程

多进程：很多个main函数

多线程：1个main函数

```shell
#查看进程
$ ps
#查看线程
$ ps -t
```



#### 1、创建线程

```c
#include <pthread.h>

int pthread_create(pthread_t *thread, const pthread_attr_t *attr,
void *(*start_routine) (void *), void *arg);
/*
thread pthread_t 指针，用来保存新建线程的线程号；
attr 线程的属性，一般传入 NULL 表示默认属性；
start_routine，线程执行的函数。返回值为 void*，形参为 void*。
arg 向线程处理函数传入的参数，若不传入，可用 NULL 填充 */
```

```c
static void *my_thread_func (void *data)	//线程函数
{
	while (1)
	{   }
	return NULL;
}
pthread_t tid;
int ret = pthread_create(&tid, NULL, my_thread_func, NULL);
//创建成功，返回0
```

#### 2、信号量

进行线程间的通信

```c
#include <semaphore.h>
static sem_t g_sem;		//定义1个信号量
```

```c
//初始化信号量
int sem_init(sem_t *sem, int pshared, unsigned int value);
/* sem: 信号量地址
   pshared:一般为0，表示线程与线程通信
   value: 信号量初始值，一般为0
*/
sem_init(&g_sem, 0, 0);
```

```c
//唤醒信号量
int sem_post(sem_t *sem);	//参数为信号量
//例，在一个线程中唤醒
sem_post(&g_sem);
```

```c
/* 等待信号量 */
int sem_wait(sem_t *sem);	//参数为信号量
//在另一个线程里等待
sem_wait(&g_sem);
//信号量没有被唤醒时，线程一直阻塞
```

#### 3、互斥锁

对共享数据加锁，防止产生脏数据

```c
//创建互斥量
static pthread_mutex_t g_tMutex  = PTHREAD_MUTEX_INITIALIZER;
```

```c
//获得互斥锁
pthread_mutex_lock(&g_tMutex);
//释放互斥锁
pthread_mutex_unlock(&g_tMutex);
```

实例

```c
//线程1，读取标准输入，发给接收线程
char buf[1000];		//临时缓冲
fgets(buf, 1000, stdin);
//获得互斥锁
pthread_mutex_lock(&g_tMutex);
memcpy(g_buf, buf, 1000);	//将临时缓冲拷贝到g_buf
//释放互斥锁
pthread_mutex_unlock(&g_tMutex);
```

```c
//线程2，接收线程
//获得互斥锁
pthread_mutex_lock(&g_tMutex);
printf("recv: %s\n", g_buf);
//释放互斥锁
pthread_mutex_unlock(&g_tMutex);
```

#### 4、条件变量

与信号量类似，用作线程间的通信，需要与互斥量组合使用

```c
//定义一个条件变量
static pthread_cond_t  g_tConVar = PTHREAD_COND_INITIALIZER;
```

```c
//等待条件成立
int pthread_cond_wait(pthread_cond_t *cv, pthread_mutex_t *external_mutex)
/* cv：条件变量，external_mutex：互斥锁
```

```c
//唤醒条件变量
int pthread_cond_signal(pthread_cond_t *cv)
```

实例

```c
//线程1，读取标准输入，发给接收线程
fgets(buf, 1000, stdin);
pthread_mutex_lock(&g_tMutex);
memcpy(g_buf, buf, 1000);
//唤醒等待条件变量的线程
pthread_cond_signal(&g_tConVar); /* 通知接收线程 */
pthread_mutex_unlock(&g_tMutex);
```

```c
//获得互斥锁
pthread_mutex_lock(&g_tMutex);
//等待条件成立.若条件成立：执行下面代码；条件不成立：释放互斥锁，继续等待
pthread_cond_wait(&g_tConVar, &g_tMutex);	

/* 打印 */
printf("recv: %s\n", g_buf);
pthread_mutex_unlock(&g_tMutex);
```

### 第十七章 串口应用程序

#### 1、硬件基础

(1)波特率，数据位：8，停止位：1，校验位：0，流量控制：off

(2) tty设备节点

```
    for index, im_file in enumerate(images):
        im_data = cv2.imread(im_file)
        if im_data is None:
            raise ValueError(f"unable to read images: {im_file}")

        im_data = cv2.cvtColor(im_data, cv2.COLOR_BGR2RGB)

        h, w = im_data.shape[:2]
        scale = target_size / min(h, w)
        new_h, new_w = int(h * scale), int(w * scale)
        im_data = cv2.resize(im_data, (new_w, new_h), interpolation=cv2.INTER_CUBIC)

        h_start = (new_h - target_size) // 2
        w_start = (new_w - target_size) // 2
        im_data = im_data[h_start:h_start+target_size, w_start:w_start+target_size]

        input_array[index] = im_data.transpose(2, 0, 1).astype(np.float32)
```

