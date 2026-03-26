## 第一章 基本指令

### 1、目录结构

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20231202220712124.png" alt="image-20231202220712124" style="zoom: 67%;" />

### 2、系统命令

```shell
$ users 	# 显示当前登录系统的所有用户名字
$ who 		# 显示已登陆到系统的用户的详细信息,包含登陆账号、使用的终端机、登陆的时间、何处登陆等
$ uname -a		# 打印系统信息
$ free -h		# 显示系统内存使用情况
$ ps aux		# 显示当前进程信息快照
$ top -d 刷新时间 # 动态的显示系统进程信息
$ kill -9 ID号	# 结束指定进程
$ cd /proc/ID号 	#进入某个进程ID
$ shutdown now   # 关机
$ reboot 		 # 重启
$ clear				#清屏
$ sudo !!			#以管理员权限重复执行上一条命令
```

```sh
# 打开任务管理器
gnome-system-monitor
```



```
$ ifconfig :显示网络接口信息
$ ping : 测试网络连接是否正常(后接网址或ip地址)
$ netstat -anp: 显示网络连接状态
$ route: 显示和设置路由表信息
```

| [ctrl]+u/[ctrl]+k | 分别是从光标处向前删除指令串 ([ctrl]+u) 及向后删除指令串 ([ctrl]+k)。 |
| ----------------- | ------------------------------------------------------------ |
| [ctrl]+a/[ctrl]+e | 分别是让光标移动到整个指令串的最前面 ([ctrl]+a) 或最后面 ([ctrl]+e)。 |

### 3、ssh远程链接

```sh
# 安装ssh
sudo apt install openssh-server
# 检查ssh服务状态
sudo systemctl status ssh
# ssh连接
ssh root@192.168....
```



## 第二章 文件权限与目录配置

### 1、用 su - 切换身份成为 root

用 `su - 用户名` 切换回普通用户

### 2、获取指令的帮助

指令 --help

### 3、 ls -al 

```shell
# 列出一个文件的属性s
$ ls -ld 文件名
```

![image-20231125233724899](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20231125233724899.png)

**第一栏代表这个文件的类型与权限**

**第二栏表示有多少档名连结到此节点****(i-node)****：**

**第三栏表示这个文件(或目录)的『拥有者账号』**

**第四栏表示这个文件的所属群组**

**第五栏为这个文件的容量大小，默认单位为** **bytes****；**

**第六栏为这个文件的建档日期或者是最近的修改日期：**

**第七栏为这个文件的档名**

这个字段就是档名了。比较特殊的是：如果档名之前多一个『 . 』，则代表这个文件为『隐藏档』

![image-20231125233851543](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20231125233851543.png)

第一个字符代表这个文件是『目录、文件或链接文件等等』：

o 当为[ **d** ]则是目录，例如上表档名为『.config』的那一行；

o 当为[ **-** ]则是文件，例如上表档名为『initial-setup-ks.cfg』那一行；

o 若是[ **l** ]则表示为连结档(link file)；

o 若是[ **b** ]则表示为装置文件里面的可供储存的接口设备(可随机存取装置)；

o 若是[ **c** ]则表示为装置文件里面的串行端口设备，例如键盘、鼠标(一次性读取装置)。

接下来的字符中，以三个为一组，且均为『rwx』 的三个参数的组合。其中，**[ r ]代表可读(read)、[ w ]代表**

**可写(write)、[ x ]代表可执行(execute)**。 要注意的是，这三个权限的位置不会改变，如果没有权限，就会出

现减号[ - ]而已。

o **第一组为『文件拥有者可具备的权限』**，以『initial-setup-ks.cfg』那个文件为例， 该文件的拥有者

可以读写，但不可执行；

o **第二组为『加入此群组之账号的权限』**；

o **第三组为『非本人且没有加入本群组之其他账号的权限』**。



若有一个文件的类型与权限数据为『-rwxr-xr--』，请说明其意义为何？

答：

1 为：代表这个文件名为目录或文件，本例中为文件(-)；

234 为：拥有者的权限，本例中为可读、可写、可执行(rwx)；

567 为：同群组用户权力，本例中为可读可执行(rx)；

890 为：其他用户权力，本例中为可读(r)，就是只读之意

### 3、新建群组、用户

```shell
$ groupadd 群组名   # 需要在root用户下

$ useradd –d  /home/用户名 
```

### 4、**如何改变文件属性与权限**

- **chgrp ：改变文件所属群组**

```shell
$ chgrp 群组名 文件名  //需要在root用户下
```

- **chown ：改变文件拥有者**

```shell
$ chown 用户名 文件名 //需要在root用户下
```

- **chmod ：改变文件的权限, SUID, SGID, SBIT 等等的特性**

（1）数字类型改变文件权限

用数字代表权限

r:4

w:2

x:1

例如当权限为： [-rwxrwx---]  ，分数则是：

owner = rwx = 4+2+1 = 7

group = rwx = 4+2+1 = 7

others= --- = 0+0+0 = 0

则更改指令为

```shell
[root@study ~]# chmod [-R] xyz 文件或目录

选项与参数：

xyz : 就是刚刚提到的数字类型的权限属性，为 rwx 属性数值的相加。

-R : 进行递归(recursive)的持续变更，亦即连同次目录下的所有文件都会变更
```

```shell
若将文件的所有权限都启用

chmod 777 文件名

如果有些文件你不希望被其他人看到

chmod 740 filename
```

(2)**符号类型改变文件权限**

![image-20231206235206084](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20231206235206084.png)

u代表user，g代表group，o代表others，a代表全体。

例如设定一个文件的权限成为『-rwxr-xr-x』

```
chmod u=rwx,go=rx filename
```

增加每个人均可写入的权限

```
chmod a+w filename
```

例如要拿掉全部人的可执行权限

```
chmod a-x filename
```

### 5、文件种类

**正规文件****(regular file )**：

​	纯文本档(ASCII)：

​	二进制文件(binary)：

​	数据格式文件(data)：

**目录****(directory)**：

**连结档****(link)**：

**设备与装置文件****(device)**：

​	区块(block)设备档 ：

​	字符(character)设备文件：

**资料接口文件****(sockets)**：

**数据输送文件****(FIFO, pipe)**：



*.sh ： 脚本或批处理文件 (scripts)，因为批处理文件为使用 shell 写成的，所以扩展名就编成 .sh 

## 第六章 文件与目录管理

### 6.1绝对路径与相对路径

. ：代表当前的目录，也可以使用 ./ 来表示；

.. ：代表上一层目录，也可以 ../ 来代表。

~ ：代表用户所在的家目录

—: 代表前一个工作目录

** 绝对路径**：**路径的写法『一定由根目录 / 写起』**，例如： /usr/share/doc 这个目录。

** 相对路径**：路径的写法『不是由 / 写起』，例如由 /usr/share/doc 要到 /usr/share/man 底下时，可以写成：

『cd ../man』这就是相对路径的写法啦！相对路径意指『相对于目前工作目录的路径！』

例题：

如何先进入/var/spool/mail/目录，再进入到/var/spool/cron/目录内？

答：

由于/var/spool/mail 与/var/spool/cron 是同样在/var/spool/目录中，因此最简单的指令下达方法为：

```
cd /var/spool/mail

cd ../cron
```

## 

#### 1、处理目录的命令

- **ls**（英文全拼：list files）: 列出目录及文件名
- **cd**（英文全拼：change directory）：切换目录
- **pwd**（英文全拼：print work directory）：显示目前的目录
- **mkdir**（英文全拼：make directory）：创建一个新的目录
- **rmdir**（英文全拼：remove directory）：删除一个空的目录
- **cp**（英文全拼：copy file）: 复制文件或目录
- **rm**（英文全拼：remove）: 删除文件或目录
- **mv**（英文全拼：move file）: 移动文件与目录，或修改文件与目录的名称

```
#使用绝对路径切换到 runoob 目录
[root@www ~]# cd /root/runoob/

#使用相对路径切换到 runoob 目录
[root@www ~]# cd ./runoob/

# 表示回到自己的家目录，亦即是 /root 这个目录
[root@www runoob]# cd ~

# 表示去到目前的上一级目录，亦即是 /root 的上一级目录的意思；
[root@www ~]# cd ..
```

```
#使用 mkdir 命令创建 runoob 目录
[root@study tmp]# mkdir runoob
[root@study tmp]# mkdir -p test1/test2/test3/test4	#自行建立多层目录
范例：建立权限为 rwx--x--x 的目录
[root@study tmp]# mkdir -m 711 test2
```

```
#删除test文件夹，只能删除空的文件夹
[root@study tmp]# rmdir test
#把文件夹和里面的内容都删除
[root@study tmp]# rm -r test
```

### 6.2文件与目录管理

#### 1、ls

-a ：全部的文件，连同隐藏档( 开头为 . 的文件) 一起列出来(常用)

-d ：仅列出目录本身，而不是列出目录内的文件数据(常用)

-l ：长数据串行出，包含文件的属性与权限等等数据；(常用)

```
# 列出一个文件的属性
$ ls -ld 文件名

# 列出两个路径的文件属性
$ ls -ld 路径1 路径2

# 列出一个目录下所有文件（含属性）
$ ls -al
```

#### 2、**cp (****复制文件或目录****)**

```
[root@study ~]# cp  来源文件 目标文件
```

-a ：相当于 -dr --preserve=all 的意思，至于 dr 请参考下列说明；(常用)

-i ：若目标文件(destination)已经存在时，在覆盖时会先询问动作的进行(常用)

-p ：连同文件的属性(权限、用户、时间)一起复制过去，而非使用默认属性(备份常用)；

-r ：递归持续复制，用于目录的复制行为；(常用)

```
范例四：将范例一复制的 bashrc 建立一个连结档 (symbolic link)
[root@study tmp]# ls -l bashrc
-rw-r--r--. 1 root root 176 Jun 11 19:01 bashrc <==先观察一下文件情况

[root@study tmp]# cp -s bashrc bashrc_slink		#创建符号链接

[root@study tmp]# cp -l bashrc bashrc_hlink		#创建实体连接

[root@study tmp]# ls -l bashrc*			#带*号，把连接档也列出
```

#### 3、**rm (****移除文件或目录****)**

```
[root@study ~]# rm [-fir] 文件或目录
选项与参数：
-f ：就是 force 的意思，忽略不存在的文件，不会出现警告讯息；
-i ：互动模式，在删除前会询问使用者是否动作
-r ：递归删除啊！最常用在目录的删除了！这是非常危险的选项！！！
```

```sh
# 找到并删除
find /path/to/directory -type f -name "1.txt"
find /path/to/directory -type f -name "1.txt" -delete
```



#### 4、**mv (****移动文件与目录，或更名****)**

```shell
[root@study ~]# mv [-fiu] source destination
[root@study ~]# mv [options] source1 source2 source3 .... directory
选项与参数：
-f ：force 强制的意思，如果目标文件已经存在，不会询问而直接覆盖；
-i ：若目标文件 (destination) 已经存在时，就会询问是否覆盖！
-u ：若目标文件已经存在，且 source 比较新，才会更新 (update)

# 例将某个文件移动到某个目录去
[root@study tmp]# mv bashrc mvtest
# 将文件 old_name.txt 重命名为 new_name.txt
$ mv old_name.txt new_name.txt
```

#### 5、tar（解压文件）

```
$ tar 压缩文件名
⚫ -c(create)：表示创建用来生成文件包 。
⚫ -x：表示提取，从文件包中提取文件。
⚫ -t：可以查看压缩的文件。
⚫ -z：使用 gzip 方式进行处理，它与”c“结合就表示压缩，与”x“结合就
表示解压缩。
⚫ -j：使用 bzip2 方式进行处理，它与”c“结合就表示压缩，与”x“结合
就表示解压缩。
⚫ -v(verbose)：详细报告 tar 处理的信息。
⚫ -f(file)：表示文件，后面接着一个文件名。 -C <指定目录> 解压到指定
目录。
```

```shell
① 把目录 dira 压缩、打包为 dira.tar.gz 文件：
$ tar czvf dira.tar.gz dira
③ 解压文件，可以用-C 指定解压到哪个目录：
$ tar xzvf dira.tar.gz 		//解压到当前目录
$ tar xJvf dira.tar.xz		//解压到当前目录
$ tar xzvf dira.tar.gz -C /home/book //解压到/home/book。
$ unrar e file.rar 			//解压rar到当前目录
$ unzip file.zip 			//解压zip
$ unrar x 压缩文件.rar 目标文件夹/		//解压到指定目录
```

#### 6、ln 创建符号连接



创建软件的桌面快捷方式：

```sh
ln -s /opt/zotero/Zotero-6.0.18_linux-x86_64/zotero.desktop ~/.local/share/applications/zotero.desktop
```



### 6.3文件内容查阅

 cat 由第一行开始显示文件内容

 tac 从最后一行开始显示，可以看出 tac 是 cat 的倒着写！

 nl 显示的时候，顺道输出行号！

 more 一页一页的显示文件内容

 less 与 more 类似，但是比 more 更好的是，他可以往前翻页！

 head 只看头几行

 tail 只看尾巴几行

 od 以二进制的方式读取文件内容！

#### 1、cat（全部显示）

```
范例一：检阅 /etc/issue 这个文件的内容
[root@study ~]# cat /etc/issue

范例二：承上题，如果还要加印行号呢？
[root@study ~]# cat -n /etc/issue
```

#### 2、more (一页一页翻动)

```
[root@study ~]# more /etc/man_db.conf
```

在最后一行可以输入

 空格键 (space)：代表向下翻一页；

 Enter ：代表向下翻『一行』；

 /字符串 ：代表在这个显示的内容当中，向下搜寻『字符串』这个关键词；

 :f ：立刻显示出文件名以及目前显示的行数；

 q ：代表立刻离开 more ，不再显示该文件内容。

 b 或 [ctrl]-b ：代表往回翻页，不过这动作只对文件有用，对管线无用。

#### 3、**less (****一页一页翻动****)**

```
[root@study ~]# less /etc/man_db.conf
```

 空格键 ：向下翻动一页；

 [pagedown]：向下翻动一页；

 [pageup] ：向上翻动一页；

#### 4、查看非纯文档

[root@study ~]# **od [-t TYPE]** **文件**

选项或参数：

-t ：后面可以接各种『类型 (TYPE)』的输出，例如：

 a ：利用默认的字符来输出；

 c ：使用 ASCII 字符来输出

 d[size] ：利用十进制(decimal)来输出数据，每个整数占用 size bytes ；

 f[size] ：利用浮点数(floating)来输出数据，每个数占用 size bytes ；

 o[size] ：利用八进制(octal)来输出数据，每个整数占用 size bytes ；

 x[size] ：利用十六进制(hexadecimal)来输出数据，每个整数占用 size bytes ；

```
范例一：请将/usr/bin/passwd 的内容使用 ASCII 方式来展现！
[root@study ~]# od -t c /usr/bin/passwd
```

#### 5、**修改文件时间或建置新档：** **touch**

文件时间：

**mtime**：内容更新时间

**ctime**：权限和属性更新时间

**atime**：读取时间

```
 # 显示文件的ctime
 ls -l --time=ctime /etc/man_db.conf
```

```
# 修改文件时间
[root@study ~]# touch [-acdmt] 文件
选项与参数：
-a ：仅修订 access time；
-c ：仅修改文件的时间，若该文件不存在则不建立新文件；
-d ：后面可以接欲修订的日期而不用目前的日期，也可以使用 --date="日期或时间"
-m ：仅修改 mtime ；
-t ：后面可以接欲修订的时间而不用目前的时间，格式为[YYYYMMDDhhmm]

范例四：将上个范例的 bashrc 日期改为 2014/06/15 2:02
[dmtsai@study tmp]# touch -t 201406150202 bashrc
```

#### 6、观察文件类型：file

```
[root@study ~]# file ~/.bashrc
/root/.bashrc: ASCII text <==告诉我们是 ASCII 的纯文本档啊！
```

#### 7、查找字符串 : grep

```
例：
$ grep  -nri  "HELLO"
示例功能：查找当前路径下，文件内容中含有“HELLO”的文件，
	-n：显示查找字符串所在行
	-r：递归的查找，即包含子文件的内容
	-i：忽略大小写
	返回包含查找字符串的相对路径，所在行，该行内容。
```

在文件file_name中搜索字符串match_pattern

```
grep match_pattern file_name
grep "match_pattern" file_name
```



### 6.5指令与文件的搜索

#### 1、文档名的搜寻find

**whereis (****由一些特定的目录中寻找文件文件名)**

```
[root@study ~]# whereis [-bmsu] 文件或目录名
选项与参数：
-l :可以列出 whereis 会去查询的几个主要目录而已
-b :只找 binary 格式的文件
-m :只找在说明文件 manual 路径下的文件
-s :只找 source 来源文件
-u :搜寻不在上述三个项目当中的其他特殊文件
```

 **find**

```shell
[root@study ~]# find [PATH] [option] [action]
选项与参数：
1. 与时间有关的选项：共有 -atime, -ctime 与 -mtime ，以 -mtime 说明
 -mtime n ：n 为数字，意义为在 n 天之前的『一天之内』被更动过内容的文件；
 -mtime +n ：列出在 n 天之前(不含 n 天本身)被更动过内容的文件档名；
 -mtime -n ：列出在 n 天之内(含 n 天本身)被更动过内容的文件档名。

范例一：将过去系统上面 24 小时内有更动过内容 (mtime) 的文件列出
[root@study ~]# find / -mtime 0
例二：查找某目录下的文件u-boot.cfg
find ~/learn_linux -name "u-boot.cfg"
查找以.cfg结尾的文件
find ~/learn_linux -name "*.cfg"
```

```
2. 与使用者或组名有关的参数：
 -uid n ：n 为数字，这个数字是用户的账号 ID，亦即 UID ，这个 UID 是记录在
 -user name ：name 为使用者账号名称喔！例如 dmtsai
 -group name：name 为组名喔，例如 users ；
 -nouser ：寻找文件的拥有者不存在 /etc/passwd 的人！
 -nogroup ：寻找文件的拥有群组不存在于 /etc/group 的文件！

范例三：搜寻 /home 底下属于 dmtsai 的文件
[root@study ~]# find /home -user dmtsai
```

```
3. 与文件权限及名称有关的参数：
 -name filename：搜寻文件名为 filename 的文件；
 -type TYPE ：搜寻文件的类型为 TYPE 的，类型主要有：一般正规文件 (f), 装置文件 (b, c),
 目录 (d), 连结档 (l), socket (s), 及 FIFO (p) 等属性。
 
 范例五：找出档名为 passwd 这个文件
[root@study ~]# find / -name passwd

范例六：找出 /run 目录下，文件类型为 Socket 的檔名有哪些？
[root@study ~]# find /run -type s
```



## 第七章 **Linux** **磁盘与文件系统管理**

Linux 系统中磁盘管理就是将硬盘通过挂载的方式挂载到 Linux 文件系统中。

### **7.1 **文件系统特性

#### 1、文件系统

文件系统通常会将这两部份的数据分别存放在不同的区块，权限与属性放置到

inode 中，至于实际数据则放置到 data block 区块中。 另外，还有一个超级区块 (superblock) 会记录整个文件系统的整体信息，包括 inode 与 block 的总量、使用量、剩余量等。



** superblock：**记录此 filesystem 的整体信息，包括 inode/block 的总量、使用量、剩余量， 以及文件系统的格式与相关信息等；

** inode：**记录文件的属性，一个文件占用一个 inode，同时记录此文件的数据所在的 block 号码；

** block：**实际记录文件的内容，若文件太大时，会占用多个 block 。

#### 2、inode记录的数据

 该文件的存取模式(read/write/excute)；

 该文件的拥有者与群组(owner/group)；

 该文件的容量；

 该文件建立或状态改变的时间(ctime)； 最近一次的读取时间(atime)；

 最近修改的时间(mtime)；

 定义文件特性的旗标(flag)，如 SetUID...；

 该文件真正内容的指向 (pointer)；

#### 3、与目录树的关系

**当我们在 Linux 下的文件系统建立一个目录时，文件系统会分配一个 inode 与至少一块 block 给该目录。**

**当我们在 Linux 下的 ext2 建立一个一般文件时， ext2 会分配一个 inode 与相对于该文件大小的**

**block 数量给该文件。**例如：假设我的一个 block 为 4 Kbytes ，而我要建立一个 100 KBytes 的文件，那么 linux 将分配一个 inode 与 25 个 block 来储存该文件！ 但同时请注意，由于 inode 仅有 12 个直接指向，因此还要多一个 block 来作为区块号码的记录喔！

**目录树的读取**

系统透过挂载的信息可以找到挂载点的 inode 号码，此时就能够得到根目录的 inode 内容，并依据该 inode 读取根目录的 block 内的文件名数据，再一层一层的往下读到正确的档名。

```
# 找到挂载点的indoe
$ ll -di / /etc /etc/passwd		#找到三个目录/  /etc /etc/passwd
```

### 7.2**磁盘与目录的容量**

```shell
[root@study ~]# df [-ahikHTm] [目录或文件名]
-h ：以人们较易阅读的 GBytes, MBytes, KBytes 等格式自行显示；
-i ：不用磁盘容量，而以 inode 的数量来显示
```



```shell
范例一：将系统内所有的 filesystem 列出来！
[root@study ~]# df
```

 Filesystem：代表该文件系统是在哪个 partition ，所以列出装置名称；

 1k-blocks：说明底下的数字单位是 1KB 呦！可利用 -h 或 -m 来改变容量；

 Used：顾名思义，就是使用掉的磁盘空间啦！

 Available：也就是剩下的磁盘空间大小；

 Use%：就是磁盘的使用率啦！如果使用率高达 90% 以上时， 最好需要注意一下了，免得容量不足造成系统问题喔！(例如最容易被灌爆的 /var/spool/mail 这个放置邮件的磁盘)

 Mounted on：就是磁盘挂载的目录所在啦！(挂载点啦！)

```shell
范例二：将容量结果以易读的容量格式显示出来
[root@study ~]# df -h
```

```shell
范例四：将 /etc 底下的可用的磁盘容量以易读的容量格式显示
[root@study ~]# df -h /etc
```

```shell
范例五：列出目前目录下的所有文件容量
[root@study ~]# du -ah
```

### 7.3Linux挂载移动盘

[嵌入式 Linux 入门（九、Linux 下的磁盘管理）_磁盘分区嵌入式开发-CSDN博客](https://blog.csdn.net/weixin_42328389/article/details/126054340?spm=1001.2014.3001.5501)

## 第八章 软件安装

#### 1、dpkg工具

dpkg 工具，Ubuntu 底层的包管理工具，主要用于对已下载到本地和已经安装的deb包进行管理。

```
安装软件: dpkg -i xxxx.deb

查看安装目录:dpkg -L xxxx   
#使用此命令不需要加.deb后缀，下面没有后缀的相同

显示版本:dpkg -l xxxx

查找包的详细信息:dpkg -s xxxx

列出deb包的内容:dpkg -c xxxx.deb

卸载软件（保留配置）:dpkg -r xxxx

卸载软件（不保留配置）:dpkg -P xxxx

解开 deb 包的内容 ：dpkg –unpack xxxx.deb

配置包：dpkg –configure xxxx

```

#### 2、apt工具

apt-get 命令，主要用于自动从互联网的软件仓库中搜索、安装、升级、卸载软件

```
apt install xxxx	#安装指定的软件包
#比如安装 git：
apt install git        
```

![img](https://i-blog.csdnimg.cn/blog_migrate/aa6af0270ac8aed2a116dde413a64168.png)



3、安装方法

（1）下载.deb安装包

使用以下指令来安装

```sh
dpkg -i xxxx.deb
```

(2)应用商店安装

(3)使用apt命令安装

安装python的包

```
pip intall package_name -i https://pypi.tuna.tsinghua.edu.cn/simple
```

#### 卸载软件包方法

1. apt

```sh
**列出已安装的软件包**
sudo apt list --installed
sudo apt-get remove <package>
```

2. dpkg

```sh
dpkg --list
sudo dpkg -r <application_name>
```

3. synaptic工具

```
sudo apt install synaptic
```

清除APT缓存

```
sudo apt-get clean
```

清理用户缓存

```
rm -rf ~/.cache/*
```



#### 3、wget工具

`wget` 命令的基本语法如下：

```shell
wget [选项] [URL]
# URL 是要下载的文件的地址。
```

下面是一些常用的 wget 命令选项的说明：

**-O 文件名：将下载的文件保存为指定的文件名。**
**-P 目录：将下载的文件保存到指定的目录。**
-c：继续下载中断的文件，支持断点续传。
-r：递归下载，下载指定 URL 中的所有链接。
-b：后台下载，将下载任务放到后台执行。
-q：静默模式，减少输出信息。
-y：在执行操作时自动回答 “yes”，省去用户确认步骤。

例如

下载指定 URL 的文件，并保存为指定的文件名：

```shell
wget http://example.com/file.zip -O myfile.zip
```

递归下载指定 URL 中的所有链接，并保存到指定的目录：

```shell
wget -r -np -nH --cut-dirs=2 http://example.com/dir/ -P /path/to/save
```

#### 4、scp工具

```
scp [选项] <源文件路径> <目标路径>
```

- **`-P`**：指定远程服务器的 SSH 端口（默认为 22）。
- **`-r`**：递归复制目录（用于文件夹）。
- **`-i`**：指定私钥文件（用于密钥认证）。
- **`-v`**：显示详细传输信息（调试用）。
- **`-C`**：启用压缩传输（节省带宽）。

从本地复制到远程服务器：

```sh
scp /path/to/local/file.txt username@remote_host:/path/to/destination/
```

从远程服务器复制到本地：

```
scp username@remote_host:/path/to/remote/file.txt /local/destination/
```



## 第九章 vi指令

打开文件的方式

#### 1、gedit

```
gedit 文件名
```

#### 2、vi指令

(1)三种模式

a) 一般模式（光标移动、复制、粘贴、删除）

b) 编辑模式（编辑文本）

c) 命令行模式（查找和替换）

![image-20240205212623646](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20240205212623646.png)

(2)调到指定行

```
$ :		# 进入命令模式
$ : set number # 显示行号
$ : 行号		# 调到某一行
```

(3)翻页

```
$ :		# 进入命令模式
ctrl+f  # 翻页
ctrl+b	# 向后翻页
G		# 转至文件结尾
```

（4）编辑

```
# 进入一般模式
$ dw 	# 删除一个单词
$ D		# 删除光标后的内容
$ dd    # 删除光标所在行
$ u		# 撤销
$ o		# 在当前行下面新增一行
```

（5）搜索和替换

```
# 进入一般模式
$ /pattern 	# 从光标开始处向文件尾搜索 pattern，后按下 n 或 N
$ :%s/p1/p2/g 	# 将文件中所有的 p1 均用 p2 替换
$ :%s/p1/p2/gc 	# 替换时需要确认
```

(6) 复制粘贴

```
# 进入一般模式
复制：
复制一行则：yy
复制三行则：3yy，即从当前光标+下两行。
复制当前光标所在的位置到行尾：y$
复制当前光标所在的位置到行首：y^

剪切：
剪切一行：dd
剪切三行：3dd,即从当前行+下两行被剪切了。
剪切当前行光标所在的位置到行尾：d$
剪切当前行光标所在的位置到行首：d^

粘贴：
用v选中文本之后可以按y进行复制，如果按d就表示剪切，之后按p进行粘贴。

撤销与恢复：
'u' : 撤销上一个编辑操作
'ctrl + r' : 恢复，即回退前一个命令
'U' : 行撤销，撤销所有在前一个编辑行上的操作
```



## 第十章 认识与学习BASH

### **10.1 Shell** **简介**

比如我们输入“ls” 并回车时，Shell 程序找到 “ls” 程序并运行，把结果打印出来。

**Shell命令分为内置命令和外部命令**

**当一个命令被敲下， Shell 首先回到内存中去寻找它的内置命令，当遍历所有内置命令没有找到的时候，它会去设置好的 环境变量 中寻找外部命令，其实就是寻找所对应的应用程序**

#### 1、 **type**

**查询指令是否为** **Bash shell** 的内建命令

```shell
[dmtsai@study ~]$ type [-tpa] name
选项与参数：
 ：不加任何选项与参数时，type 会显示出 name 是外部指令还是 bash 内建指令
-t ：当加入 -t 参数时，type 会将 name 以底下这些字眼显示出他的意义：
 file ：表示为外部指令；
 alias ：表示该指令为命令别名所设定的名称；
 builtin ：表示该指令为 bash 内建的指令功能；
```

```shell
范例一：查询一下 ls 这个指令是否为 bash 内建？
[dmtsai@study ~]$ type -t ls
```

#### 2、shell脚本解释器

```shell
#查看shell的脚本解释器
$ echo $SHELL
/bin/bash
```



### **10.2 Shell** **的变量功能**

#### 1、变量的取用与设定echo

```shell
# 变量的取用
请在屏幕上面显示出您的环境变量 HOME 与 MAIL：
[dmtsai@study ~]$ echo $HOME
[dmtsai@study ~]$ echo $MAIL

# 设定或修改变量的内容
[dmtsai@study ~]$ echo $MYNAME
# <==这里并没有任何数据～因为这个变量尚未被设定！是空的！
[dmtsai@study ~]$ MYNAME=VBird	# 不能有空格
[dmtsai@study ~]$ echo $MYNAME
# VBird <==出现了！因为这个变量已经被设定了！

# 范例三：我要在 PATH 这个变量当中『累加』:/home/dmtsai/bin 这个目录
[dmtsai@study ~]$ PATH=$PATH:/home/dmtsai/bin	#只对PATH变量适用
[dmtsai@study ~]$ PATH="$PATH":/home/dmtsai/bin
[dmtsai@study ~]$ PATH=${PATH}:/home/dmtsai/bin

# 范例七：取消刚刚设定的 name 这个变量内容
[dmtsai@study ~]$ unset name
```

```shell
# 打印环境变量
$ echo $PATH
```

这个 PATH 环境变量意思是：可执行程序的搜索目录，可执行程序包括 Linux 系统命令和用户的应用程序。

#### 2、**环境变量的功能**

```shell
# 用 env 观察环境变量与常见环境变量说明
# 范例一：列出目前的 shell 环境下的所有环境变量与其内容。
[dmtsai@study ~]$ env

# 用 set 观察所有变量 (含环境变量与自定义变量)
[dmtsai@study ~]$ set
```

子程序仅会继承父程序的环境变量， 子程序不会继承父程序的自定义变量

**将自定义变量变成环境变量的话，就可以让该变量值继续存**

**在于子程序**

```shell
[dmtsai@study ~]$ export 变量名称
#export 命令把 Shell 变量变成了用户变量，使得在同一个终端中的所有 shell 都可以打印变量
#export设置的环境变量，在终端关闭后失效，是临时的环境变量
```

#### 3、设置环境变量

（1）对全部用户，永久有效的环境变量

![img](https://i-blog.csdnimg.cn/blog_migrate/e791c0fcb3ccac958a218d931e1ce406.png)

使用第2种方式，在/etc/bash.bashrc中添加环境变量

![image-20241015112641951](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241015112641951.png)

打开新的终端，永久环境变量生效

```
ljm@ljm-virtual-machine:/etc$ echo $myname 
My name is ljm!
```

（2）对单个用户，永久有效的环境变量

![a95c68ba591df86a10236e8932992814 - 副本](F:\100ask_linux\a95c68ba591df86a10236e8932992814 - 副本.png)

![a95c68ba591df86a10236e8932992814](F:\100ask_linux\a95c68ba591df86a10236e8932992814.png)

```shell
# 范例：我要在 PATH 这个变量当中『累加』:/home/dmtsai/bin 这个目录
export PATH=$PATH:/home/dmtsai/bin	#只对PATH变量适用
```

```shell
# 一般来说，先找到工具的路径，再添加环境变量，如：
$ which gcc
/usr/bin/gcc
$ export PATH=$PATH:/usr/bin/gcc
```



```
# 在打开新终端时执行某个脚本
# 在上述一种文件的末尾添加
bash myscript.sh
```



### 10.3 Shell脚本编程

**作用**

1. 重复步骤的执行；

2. 批量事物的处理；

3. 定时任务执行；

#### 1、将.c程序变成shell指令

```shell
#将hello.c程序变成一个shell命令
#将hello放到环境变量路径中去
$ sudo mv hello /usr/bin/

#之后可直接使用hello执行命令
$ hello
hello,world!
```

#### 2、创建一个shell脚本

```
$ vi hello.sh

#编辑内容
#!/bin/bash
echo "hello world!"
```

![image-20241014234855744](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241014234855744.png)

#### 3、运行Shell脚本

3种方式

```shell
$ chmod +x hello.sh
$ ./hello.sh
```

```shell
$ . hello.sh
```

```shell
source hello.sh
```





## 第十一章 GCC编译

gcc编译过程

预编译->编译->汇编->链接

![image-20241015171125191](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241015171125191.png)

### 11.1 gcc指令

GCC 是一个可移植的编译器，可运行在很多平台上

```shell
$ gcc -o 可执行文件名 源文件名 # 编译
$ ./可执行文件名			# 运行
例
$ gcc -o hello hello.c
$ ./hello
```

常用编译选项

`-c`	把预处理、编译、汇编都做了，但是不链接。只编译不链接为可执行文件，编译器将输入的.c 文件编译为.o 的目标文件，通常用于编译不包含主程序的子程序文件。
`-o`	-o output_filename 指定输出文件
`-I`	指定头文件目录
`-E`	预处理，开发过程中想快速确定某个宏可以使用“-E -dM”
`-L`	指定链接时库文件目录
`-l`	指定链接哪一个库文件
`-g`	添加调试信息，如果要使用调试工具(如GDB)的话就必须加入此选项，此选项指示编译的时候生成调试所需的符号信息。

（1）**-c选项 只编译不链接**

```
#一起编译、链接
gcc -o test main.c sub.c
#分开编译，统一链接
gcc -c -o main.o main.c
gcc -c -o sub.o sub.c
gcc -o test main.o sub.o
```

（2）`-I`**选项 指定头文件目录**

对于<>的头文件，linux会去编译工具链目录查找，对于" "的头文件，会在当前目录找。<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241020202001272.png" alt="image-20241020202001272" style="zoom:80%;" />

```shell
#在-I后面加上要指定的头文件目录，就不会出现找不到文件的问题
gcc -c -o hello.o hello.c -I ./
```

(3) 制作链接库

静态链接库(以lib为前缀，.a为后缀)

```shell
gcc -c -o main.o main.c
gcc -c -o sub.o sub.c
#将几个.o文件压缩成一个.a的链接库
ar crs libsub.a sub.o sub2.o sub3.o(可以使用多个.o 生成静态库)
#将主程序和链接库一起链接
gcc -o test main.o libsub.a
```

动态链接库(以lib为前缀，.so为后缀)

```shell
gcc -c -o main.o main.c
gcc -c -o sub.o sub.c
#将几个.o文件压缩成一个.so的链接库
gcc -shared libsub.so sub.o sub2.o sub3.o(可以使用多个.o 生成静态库)
#将主程序和链接库一起链接
gcc -o test2 main.o libsub.so
```

动态链接库的大小比静态库要小

(3)很有用的指令

```shell
gcc -E main.c  				#查看预处理结果，比如头文件是哪个
gcc -E -dM main.c > 1.txt 	#把所有的宏展开，存在 1.txt 里
gcc -Wp,-MD,abc.dep -c -o main.o main.c # 生成依赖文件 abc.dep
echo 'main(){}'| gcc -E -v - 	#它会列出头文件目录、库目录
```





### 11.2 交叉编译器

在linux上使用gcc编译得到的可执行文件是x86架构的，不能在arm开发板上运行。

所以需要使用交叉编译工具`arm-linux-gnueabihf-gcc` 在linux上编译，在开发板上运行.不同的板子，交叉编译器不一样

```shell
$ arm-linux-gnueabihf-gcc -o 可执行文件名 源文件名
$ arm-linux-gnueabihf-gcc -o armhello hello.c
```

```shell
#imx6DL
#配置环境变量
. /opt/fsl-imx-x11/4.1.15-2.1.0/environment-setup-cortexa9hf-neon-poky-linux-gnueabi
# 变量CC指向交叉编译指令
export CC="arm-poky-linux-gnueabi-gcc  -march=armv7-a -mfpu=neon  -mfloat-abi=hard -mcpu=cortex-a9 --sysroot=/opt/fsl-imx-x11/4.1.15-2.1.0/sysroots/cortexa9hf-neon-poky-linux-gnueabi"
$CC -o ......
```



### 11.3 makefile

make工具的作用

1. 多个文件的自动编译；
2. 每次执行 make 命令，只重新编译修改后的文件；

make工具通过一个称为 Makefile 的文件来完成并自动维护编译工作，Makefile文件描述了整个工程的编译、连接规则。

例子：

①创建2个.c文件，1个主程序文件

```c
//hello.c
#include <stdio.h>		//<>的头文件会去编译工具链寻找
void testb();
void testc();
int main(int argc, char **argv)
{
	printf("hello world\r\n");
	testb();
	testc();
	return 0;
}
```

```c
//fun1.c
#include <stdio.h>
void testb()
{
	printf("run b\r\n");
}
```

```c
//fun2.c
#include <stdio.h>
void testc()
{
	printf("run c\r\n");
}
```

②创建Makefile

把每一个 `.c` 先生成 `.o` 文件，然后再由 所有的 `.o` 文件生成 最终的文件，这样如果单独修改了某个文件 ，只需要把修改过的 `.c` 文件重新编译就行了

在.c文件所在目录下创建Makefile文件

```shell
$ vi Makefile
```

Makefile文件内容

```
目标文件: 依赖文件1 依赖文件2 
(tab)命令
```

当依赖比目标的时间更新时，执行下一行的指令

```makefile
makefile_test:hello.o fun1.o fun2.o
		gcc hello.o fun1.o fun2.o -o makefile_test
#要生成hello.o，需要hello.c文件，若hello.c比hello.o新，则执行下一行的gcc指令
hello.o: hello.c
	gcc -c hello.c

fun1.o: fun1.c
	gcc -c fun1.c

fun2.o: fun2.c
	gcc -c fun2.c
```

```shell
#编译，运行
$ make
gcc -c hello.c
gcc -c fun1.c
gcc -c fun2.c
gcc hello.o fun1.o fun2.o -o makefile_test

$ ./makefile_test
hello world
run b
run c
```

```
make [目标]
若无目标名，则默认生成第一个目标
若有目标名，则生成该目标
```

#### (1)通配符%

```makefile
test:hello.o fun1.o fun2.o
		gcc -o test $^ 
%.o: %.c
	gcc -c $@ $<
%.o：表示所用的.o文件
%.c：表示所有的.c文件
$@：表示目标文件
$<：表示第1个依赖文件
$^：表示所有依赖文件
```

#### (2)假想目标.PHONY

```makefile
test:hello.o fun1.o fun2.o
		gcc -o test $^ 
%.o: %.c
	gcc -c $@ $<
clean:
	rm *.o test		#删除这两类文件
#将clean定义为假想目标,不会判断名为“clean”的文件是否存在.
.PHONY: clean
```

#### (3)变量

```
A := xxx	#A的值即可确定,即时变量
B = xxx		#B的值使用时才确定,延时变量
?=			#延时变量,如果是第1次定义才起效
+=			#附加
```

```makefile
#Makefile
A := $(C)
B = $(C)
C = abc
all:				#默认生成
    @echo A = $(A)		#加上@时，该指令不会显示
    @echo B = $(B)
C += 123
```

```shell
make输出:
A =
B = abc 123
#还可通过命令行传入变量值
make C=456
```

#### (4)函数

**foreach函数**

`$(foreach var,list,text)` 对一个列表的元素进行映射

```makefile
A = a b c		#A是一个列表
# 对列表A的每个元素，都生成.o文件
B = $(foreach f, $(A), $(f).o)
all:
	@echo B = $(B)
```

**filter函数**

```
$(filter pattern...,text) # 在text中取出符合patten格式的值
$(filter-out pattern...,text) # 在text中取出不符合patten格式的值
```

```makefile
C = a b c d/
#在C中取出目录型的文件：d/
D = $(filter %/, $(C))
E = $(filter-out %/, $(C))
```

**wildcard函数**

```shell
$(wildcard pattern) # pattern定义了文件名的格式, wildcard取出其中存在的文件。
```

```makefile
#取出目录内的.c文件
files = $(wildcard *.c)
all:
	@echo files = $(files)
#输出
files = fun1.c fun2.c hello.c
```

**patsubst函数**

```
$(patsubst pattern,replacement,$(var))
```

patsubst 函数是从 var 变量里面取出每一个值，如果这个符合 pattern 格式，把它替换成replacement 格式

```makefile
files2 = a.c b.c c.c d.c e.c abc
#.c后缀的文件都替换成.d后缀
dep_files = $(patsubst %.c,%.d,$(files2))
all:
	@echo dep_files = $(dep_files)
```

#### (5)示例

上述makefile都没有引入.h文件的依赖，导致.h文件内容的修改不会被重新编译

```shell
gcc -M fun.c	#打印出依赖.h
gcc -M -MF fun.d fun.c		#把依赖写入文件fun.d
#编译fun.c，把依赖写入文件fun.d
gcc -c -o fun.o fun.c -MD -MF fun.d		
```

先生成.o.d依赖

```makefile
test: $(objs)
	gcc -o test $^
objs = a.o b.o c.o
#将.o文件都替换成.o.d的依赖文件，得到dep_files
dep_files := $(patsubst %,.%.d, $(objs))
#判断dep_files是否存在
dep_files := $(wildcard $(dep_files))

ifneq ($(dep_files),)	#若不为空，则include
include $(dep_files)
endif
%.o : %.c
	gcc -c -o $@ $< -MD -MF .$@.d
clean:		
	rm *.o test
distclean:		#清除依赖文件
	rm $(dep_files)
.PHONY: clean
```

添加CFLAGS编译参数

```makefile
#把所有的警告都当成错误
CFLAGS = -Werror
```

一般将所有.h文件都放到一个include文件夹

```makefile
#指定gcc编译首先去include文件夹下寻找.h文件
CFLAGS = -Werror -Iinclude
```

```makefile
%.o : %.c
	gcc ${CFLAGS} -c -o $@ $< -MD -MF .$@.d
```

#### (6)通用makefile

支持多目录编译

```
#使用“-f”选项指定文件，不再使用名为“Makefile”的文件
make -f Makefile.build
#我们可以使用“-C”选项指定目录，切换到其他目录里去，执行其它目录里的makefile
make -C a/ -f Makefile.build
```

1、目录结构

```
——example
	--a
		Makefile, sub2.c, sub3.c
	--include
		sub.h,sub2.h, sub3.h
	main.c, sub.c, Makefile, Makefile.build
```

2、确定编译哪些源文件

顶层Makefile

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241023113711456.png" alt="image-20241023113711456" style="zoom:80%;" />

子目录的Makefile

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241023113834155.png" alt="image-20241023113834155" style="zoom:80%;" />

3、确定编译选项、链接选项

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241023113902229.png" alt="image-20241023113902229" style="zoom:80%;" />

- 修改顶层目录Makefile的CFLAGS，这是编译所有.c文件时都要用的编译选项

- 修改各自子目录下的Makefile：

  <img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241023114020198.png" alt="image-20241023114020198" style="zoom:80%;" />

   "EXTRA_CFLAGS",    它给当前目录下的所有文件(不含其下的子目录)设置额外的编译选项, 可以不设置

    "CFLAGS_xxx.o",    它给当前目录下的xxx.c设置它自己的编译选项, 可以不设置

4、使用哪个编译器

![image-20241023204841086](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241023204841086.png)

5、确定应用程序的名字：

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241023114137289.png" alt="image-20241023114137289" style="zoom:80%;" />

6、执行"make"来编译，执行"make clean"来清除，执行"make distclean"来彻底清除

