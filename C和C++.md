# C语言

## 一、构造数据类型

char，unsigned char ，1个字节

int 	unsigned int ，4个字节

```c
typedef 数据类型 别名
typedef int zx;
```



### 1.1 枚举类型

##### 1、定义

```c
enum 名 {枚举值表};
```

```c
//例如，默认第一个枚举值对应0，依次为1，2……
enum Day{SUN,MON,TUE,WED,THU,FRI,SAT};
//也可以指定整数值
enum Day{SUN=7,MON=1,TUE,WED,THU,FRI,SAT};
//用枚举类型定义变量名
Day d1;
```

##### 2、赋值和运算

只能给枚举变量赋枚举值

```c
Day day;
day = SUN; //OK
day = 1;	//error
```

枚举值间的比较是其对应的整数之间的比较

```c
Day workday;
if(workday==mon)
```

枚举值可以加减一个整数n，得到其前后第n个元素的值

```c
workday=SUN;
workday=(Day)(workday+2);
```

### 1.2数组类型

#### 1、一维数组

```c
数据类型 数组名[长度];
int a[4];
```

**首地址对应数组名，第i个元素的地址=首地址+i*数据类型**

```c
//初始化
int a[6]={0,1,2,3,4,5};
char b[6]={'a','b','9'};	//部分初始化
int c[]={1,2,3,4};
static int a[10];	//处置默认为01
```

```c
//普通数组的遍历
for(int i=0; i<sizeof(a)/sizeof(a[0]),i++)
	printf("%d\n",a[i]);
```



#### 2、**一维字符数组**

(1) 定义

```c
char name[4]={'T','A','B'}	//字符数组
//规定以'\0'作为结束符，占用空间，但不计入串长度
char c[]="CHINA";	//字符串,"\0"计入长度
```

**字符串处理库函数**

```c
#include <string.h>
//合并两个字符串
char s1[20]={"I am a"};
char s2[]={"boy"};
strcat(s1,s2);	//将第二个字符串接到s1后
```

```c
//复制两个字符串的函数
char s1[20]={"I am a"};
char s2[]={"boy"};
strcpy(s1,s2);	//s1的内容被s2覆盖
```

```c
//比较两个字符串
int re = strcmp(s1,s2);
/* s1>s2 ,re=1
	s1<s2, re=-1
	s1==s2, re=0 */
```

```c
//求字符串长度的函数，实际元素数
strlen(s1);
//求数组的内存空间，空间大小
sizeof(s1);
```

```
//字母大小写转化
strlwr(s1);		//转小写
strupr(s1);		//转大写
```

(2) string类

```c
#include <string.h>
string str1="CHINA";
string str2="HUST";
```

```c
//赋值
str2 = str1;
//连接
str1 = str1 + str2;
//比较，可直接使用==,>,<, !=
```

字符串数组

```c
string name[4]={"zhang","Li","fu","wang"};
```

遍历框架

```c
for(int i=0;i<strlen(str); i++){}
for(int i=0;str[i]!='\0'; i++){}
```

#### 3、二维数组

```c
//赋值
int a[3][4];
int a[3][4]={{1,2,3,4},{5,6,7,8},{9,10,11,12}};
int a[][4]={{1,2},{5,6,7,8},{9,10,11,12}};
```

**二维字符数组**

```c
char b[2][10]={"hust","武汉"};
//b[0]="hust"
//b[1]="武汉"
//b[0][0]='h'
```

### 1.3结构类型

#### 1、结构体

(1) **定义**

```c
struct 名{成员列表}变量名列表;
```

```c
struct Student
{
	int num;
	char name[20];
	char sex;
};
struct Student std1, std2;
//也可以用typedef创建新类型
typedef struct
{
    int a;
    char b;
    double c;
} Simple2;
//现在可以用Simple2作为类型声明新的结构体变量
Simple2 u1, u2[20], *u3;
```

(2) **初始化**

```c
struct Student std1={2,"zhangsan",'f'};
```

(3) **引用和赋值**

```c
变量名.成员名
std.name = 'li4';
std2 = std1;
```

(4) **结构体嵌套**

```c
struct Date
{
	int month;
	int year;
}
struct Student
{
	int num;
	char name[20];
	char sex;
	struct Date birthday;
};
```

(5) **成员函数**

```c
struct Student
{
	int num;
    int (* add)(int, int);	//必须用函数指针定义
};
int add(int n1, int n2)
{
    return n1+n2;
}
int main()
{
    struct Student p;
    p.add =add;	 // 将函数指针指向 add 函数，进行初始化
    int result = p.add(5,7);
}
```

（6）定义一个返回结构体变量的函数

```c
typedef struct
{
    int x;
    int y;
} Point;
Point createPoint(int x, int y)
{
	Point temp;
	temp.x = x;
	temp.y = y;
	return temp;
}
//调用
struct Point p;
p = createPoint(5,10);
```



### 1.4指针类型

**一个变量的地址成为该变量的指针**

间接访问: 将变量的地址存放在另一个单元p中

#### 1、指针变量

**(1) 定义**

```c
数据类型 *变量名
int *p;		//p指向整型数据
int i;
int *i_pointer = &i;
//或者 int *i_pointer; i_pointer = &i;
//若i=3, 则*i_pointer = 3
```

获得变量值：变量名 .

 获得变量地址：&变量名

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241028113446891.png" alt="image-20241028113446891" style="zoom:67%;" />

**(2) 指向结构体类型的指针变量**

```c
struct Student{ ...};
Student st1;
Student *p = &st1;
//访问成员
(*p).name 或者，p->name, 或者 st1.name
```

**(3) 指针变量的运算**

```
p++	//指向下一元素
*p++, *(p++)	//先得到p指向的变量的值，再指向下一元素
*(++p)			//先指向下一元素，再取*p
(*p)++			//p指向的元素值+1
```

```c
//输出
int a[10];
for(p=a;p<a+10;p++)	print("%d",*p);
for(i=0;i<10;i++)	printf("%d",*p++);
char *p = "hello";
while(*p != '\0')
    printf("%c ",*p++);
for (int i = 0; *(p + i) != '\0'; i++) 
    printf("%c ", *(p + i));
```

**指向常量的指针**

```c
const int *p;
const int x=0;
p = &x;
```

**空指针**

```c
int *ptr = NULL;
```

**通用指针**

`void *` 是一种通用指针，可以指向任何类型的数据，**通常用作函数的形参**

```c
void *p;
int a = 10;
// 将 int 指针赋给 void *
p = &a;
// 将 void * 转换回 int *，然后解引用，(不能直接用*p解引用)
printf("%d\n", *(int *)p);
```



#### 2、指向二维数组的指针

```c
int a[3][4];
//首地址: a[0], &a[0][0], a, *a

a[1]+2 = &a[1][2]  a[1][2]=*(a[1]+2)  a[i][j]=*(a[i]+j)
```

```c
//行指针
a+1为a[1]的地址
//列指针
a[1]+1为a[1][1]的地址
```

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241028153339663.png" alt="image-20241028153339663" style="zoom: 67%;" />

**用指针对应二维数组的元素**

```c
int *p=a[0];
a[i][j] = *(p+m*i+j);	//m是第2维的维数
//例如对于a[3][4]的数组，
a[1][2] = *(p+4*1+2);
```

#### 3、字符串指针

```c
//定义
char *str = "I love China";
//赋值
char *str;
str = "I love China";
//访问
*(str+2)='l';
```

```c
//3种方法定义一个字符串
char str[] = "I love China";
string str = "I love China";
char *str = "I love China";
```

#### 4、指针数组，二级指针

```c
//定义
int *p[4];		//4个元素都为指向int型的指针
```

```c
float a[]={100,200,300};
float *p[]={&a[0],&a[1],&a[2]}	
//赋值p[i]=&a[i]
//*p[i]就是a[i]的值
```

**字符指针数组**

```c
char *str[] = {"China","Japan"};
char **sp = str;
//str[0] = "China", str[0][0]='C';
//str[1] = "Japan"
//*(sp[0]+1) = 'h', *(sp[1]+1) = 'a'
//*(sp+1) = "Japan"
```

#### 5、函数指针

函数指针是**指向函数**的指针变量。

```c
//声明
typedef int (*fun_ptr)(int,int); // 声明一个指向同样参数、返回值的函数指针类型
```

**回调函数**：一个通过函数指针调用的函数

```c
//第3个参数为函数指针
void array_sum(int *array, size_t num, int (*cal_handler)(void))
{
    for (size_t i=0; i<num; i++)
        array[i] = cal_handler();
}
// 回调函数
int cal_handler(void)
{
    return rand();
}

int main(void)
{
    int myarray[10];
    //第3个实参传入一个函数
    //cal_handler不能加括号
    array_sum(myarray, 10, cal_handler);
    for(int i = 0; i < 10; i++) 
        printf("%d ", myarray[i]);
    return 0;
}
```

`size_t` 的大小与平台有关。在 32 位系统上通常为 4 字节，在 64 位系统上通常为 8 字节，代表无符号整型

### 1.5 引用类型

```c
//定义
类型 &引用变量名 = 原变量名
int m;
int &remax = m;		//两者占用同一地址
```

注意：

1. 引用变量再定义时就要初始化
2. 初始化之后，不能再引用别的变量
3. 引用和变量一样有地址

![image-20241028163835874](C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20241028163835874.png)

### 1.6 可变参数

```c
#include <stdarg.h>
int func_name(int arg1, ...);
//省略号代表可变参数列表，...前面的一个参数代表可变参数的个数
```

```c
va_start(va_list,num)	//初始化可变参数列表
/*参数: va_list类型变量
		可变参数个数	*/ 
va_arg(va_list, int);	//依次访问可变参数
/*参数: va_list类型变量
		可变参数类型	*/
va_end(va_list);			//清理valist的内存
```

实例

```c
#include <stdio.h>
#include <stdarg.h>
double average(int num,...)
{
    va_list valist;		//使用va_list类型定义一个可变参数列表，存放...
    double sum = 0.0;
    va_start(valist, num);	//初始化可变参数
    for (int i = 0; i < num; i++)
    {
       sum += va_arg(valist, int);	//依次访问可变参数
    }
    va_end(valist);			//清理valist的内存
    return sum/num;
}
int main()
{
    //计算几个数的平均值
   printf("Average of 2, 3, 4, 5 = %f\n", average(4, 2,3,4,5));
}
```



## 二、C预处理器

| #define | 定义宏                                                      |
| ------- | ----------------------------------------------------------- |
| #undef  | 取消已定义的宏                                              |
| #ifdef  | 如果宏已经定义，则返回真                                    |
| #ifndef | 如果宏没有定义，则返回真                                    |
| #if     | 如果给定条件为真，则编译下面代码                            |
| #else   | #if 的替代方案                                              |
| #elif   | 如果前面的 #if 给定条件不为真，当前条件为真，则编译下面代码 |
| #endif  | 结束一个 #if……#else 条件编译块                              |

#### 1、预处理器实例

```c
#undef  FILE_SIZE
#define FILE_SIZE 42
//取消已定义的 FILE_SIZE，并定义它为 42
```

```c
#ifndef MESSAGE
   #define MESSAGE "You wish!"
#endif
//只有当 MESSAGE 未定义时，才定义 MESSAGE
```

```c
#ifndef HEADER_FILE
#define HEADER_FILE

//the entire header file file

#endif
//防止一个头文件被引用两次
```

```c
#ifdef DEBUG
   /* Your debugging statements here */
#endif
/*如果定义了 DEBUG，则执行处理语句。在编译时，如果您向 gcc 编译器传递了 -DDEBUG 开关量，这个指令就非常有用。它定义了 DEBUG，您可以在编译期间随时开启或关闭调试*/
```

#### 2、预定义宏

| `__DATE__` | 当前日期，一个以 "MMM DD YYYY" 格式表示的字符常量。 |
| ---------- | --------------------------------------------------- |
| `__TIME__` | 当前时间，一个以 "HH:MM:SS" 格式表示的字符常量。    |
| `__FILE__` | 这会包含当前文件名，一个字符串常量。                |
| `__LINE__` | 这会包含当前行号，一个十进制常量。                  |
| `__STDC__` | 当编译器以 ANSI 标准编译时，则定义为 1。            |

```c
#include <stdio.h>
 
int main()
{
   printf("File :%s\n", __FILE__ );
   printf("Date :%s\n", __DATE__ );
   printf("Time :%s\n", __TIME__ );
   printf("Line :%d\n", __LINE__ );
   printf("ANSI :%d\n", __STDC__ );
}
```

```c
//输出
File :test.c
Date :Jun 2 2012
Time :03:36:24
Line :8
ANSI :1
```

#### 3、带参宏

使用带参数的宏来模拟函数，宏右侧的内容类似函数的返回值

```c
#define square(x) ((x) * (x))
#define MAX(x,y) ((x) > (y) ? (x) : (y))
//模拟的函数如果一行写不下，可以加\续行
```

## 三、内存管理

 注意：**#include<stdlib.h>**，返回值都是一个void指针

| 1    | **void \*calloc(int num, int size);** 在内存中动态地分配 num 个长度为 size 的连续空间，并将每一个字节都初始化为 0。所以它的结果是分配了 num*size 个字节长度的内存空间，并且每个字节的值都是 0。 |
| ---- | ------------------------------------------------------------ |
| 2    | **void free(void \*address);** 用于释放先前分配的内存。它接受一个指向要释放内存的指针作为参数。 |
| 3    | **void \*malloc(int num);** 用于动态分配内存。它接受一个参数，即需要分配的内存大小（以字节为单位），并返回一个指向分配内存的指针。 |
| 4    | **void \*realloc(void \*address, int newsize);** 该函数重新分配内存，把内存扩展到 **newsize**。 |

#### 1、动态分配内存

```c
char *description;
//动态分配内存，分配50个字节大小，并将返回的指针转化为char *
description = (char *)malloc( 50 * sizeof(char) );
```

int是4个字节，char和unsigned char都是1个字节。1个字符占用1个字节。

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
 
int main()
{
   char name[100];
   char *description;
   strcpy(name, "Zara Ali"); 
   //动态分配内存，分配50个字节大小，并将返回的指针转化为char *
   description = (char *)malloc( 50 * sizeof(char) );
   if( description == NULL )	//空指针，创建失败
      fprintf(stderr, "Error - unable to allocate required memory\n");
   else
      strcpy( description, "Zara ali a DPS student in class 10th");
   printf("Name = %s\n", name );
   printf("Description: %s\n", description );
}
```

对于已经确定大小的name数组，内存大小不能再变更。但description可以改变

```c
//也可以使用calloc来分配
description = calloc(200, sizeof(char));
```



#### 2、重新调制内存大小和释放内存

```c
//对原来的地址重新分配一个100字节的空间
description = (char *) realloc( description, 100 * sizeof(char) );
```

```c
/* 假设您想要存储更大的描述信息 */
   description = (char *) realloc( description, 100 * sizeof(char) );
   if( description == NULL )
   {
      fprintf(stderr, "Error - unable to allocate required memory\n");
   }
   else
   {
      strcat( description, "She is in class 10th");
   }   
   printf("Name = %s\n", name );
   printf("Description: %s\n", description );
   /* 使用 free() 函数释放内存 */
   free(description);
```

当赋值的内存大小超过分配的内存大小，系统会增加新的内存，但这样使用free()释放内存时则会出错

## 四、文件读写

#### 1、打开文件

```c
FILE *fopen( const char *filename, const char *mode );
```

**filename**: 表示文件路径的字符串

**mode**:

| r    | 允许读取文件。                                               |
| ---- | ------------------------------------------------------------ |
| w    | 允许写入文件。如果文件不存在，则会创建一个新文件。从文件的开头写入内容。 |
| a    | 以追加模式写入文件。如果文件不存在，则会创建一个新文件。在已有的文件内容中追加内容。 |
| r+   | 允许读写文件。                                               |
| w+   | 允许读写文件。如果文件已存在，则文件会被截断为零长度，如果文件不存在，则会创建一个新文件。 |
| a+   | 允许读写文件。如果文件不存在，则会创建一个新文件。读取会从文件的开头开始，写入则只能是追加模式。 |

如果处理的是二进制文件，则需使用下面的访问模式来取代上面的访问模式：

```c
"rb", "wb", "ab", "rb+", "r+b", "wb+", "w+b", "ab+", "a+b"
```

返回一个FILE型的文件流。

#### 2、关闭文件

```c
 int fclose( FILE *fp );
```

如果成功关闭文件，**fclose( )** 函数返回零，如果关闭文件时发生错误，函数返回 **EOF**。

#### 3、写入文件

把参数 c 的字符值写入到 fp 所指向的输出流中。

```c
//如果写入成功，它会返回写入的字符，如果发生错误，则会返回 EOF
int fputc( int c, FILE *fp );
```

把字符串 **s** 写入到 fp 所指向的输出流中。

```c
//如果写入成功，它会返回一个非负值，如果发生错误，则会返回 EOF
int fputs( const char *s, FILE *fp );
```

也可以使用`fprintf`()写入字符串

```c
 int fprintf(FILE *fp,const char *format, ...)
```



实例

```c
#include <stdio.h>
int main()
{
   FILE *fp = NULL;
 
   fp = fopen("/tmp/test.txt", "w+");
    //向fp流写入一个字符串
   fprintf(fp, "This is testing for fprintf...\n");
   fputs("This is testing for fputs...\n", fp);
   fclose(fp);
}
```

#### 4、读取文件

从文件读取单个字符

```c
//返回值是读取的字符，如果发生错误则返回 EOF
int fgetc( FILE * fp );
```

从文件读取一个字符串

```c
//从 fp 所指向的输入流中读取 n - 1 个字符。它会把读取的字符串复制到缓冲区 buf，并在最后追加一个 null 字符来终止字符串
char *fgets( char *buf, int n, FILE *fp );
```

如果这个函数在读取最后一个字符之前就**遇到一个换行符 '\n' 或文件的末尾** EOF，则只会返回读取到的字符，包括换行符.

也可以使用`fscanf`(), 从文件中读取字符串，但是在**遇到第一个空格和换行符**时，它会停止读取。

```c
int fscanf(FILE *fp, const char *format, ...)
```



实例

```c
FILE *fp = NULL;
char buff[255];

fp = fopen("/tmp/test.txt", "r");
//从fp文件流读取一个字符串存入buff
fscanf(fp, "%s", buff);
printf("1: %s\n", buff );
//从fp文件流读取一个字符串,255个字符，存入buff
fgets(buff, 255, (FILE*)fp);
printf("2: %s\n", buff );

fgets(buff, 255, (FILE*)fp);	//在上一次fgets读取的地方继续读取
printf("3: %s\n", buff );
fclose(fp);
```

#### 5、输入输出

```c
printf( "Enter a value :");
% 输入一个字符串和一个整数
scanf("%s %d", str, &i);
```

**获取/输出一个字符**

```c
int c;
printf( "Enter a value :");
c = getchar( );
printf( "\nYou entered: ");
putchar( c );
```

**获取/输出一个字符串**

```c
char str[100];
printf( "Enter a value :");
gets( str );

printf( "\nYou entered: ");
puts( str );
```



## 五、错误处理

C 语言提供了 **perror()** 和 **strerror()** 函数来显示与 **errno** 相关的文本消息。

- **perror()** 函数显示您传给它的字符串，后跟一个冒号、一个空格和当前 errno 值的错误信息。
- **strerror()** 函数，返回一个指针，指针指向当前 errno 值的错误信息。
- 注意使用 **stderr** 文件流来输出所有的错误

```c
#include <stdio.h>
#include <errno.h>
#include <string.h>
 
extern int errno ;		//在errno.h中定义了，在此初始化为0
int main ()
{
   FILE * pf;
   int errnum;
   pf = fopen ("unexist.txt", "rb");	//打开一个不存在的文件
   if (pf == NULL)
   {
      errnum = errno;
      fprintf(stderr, "错误号: %d\n", errno);
      perror("通过 perror 输出错误");
      fprintf(stderr, "打开文件错误: %s\n", strerror( errnum ));
   }
   else
   {
      fclose (pf);
   }
   return 0;
}
```

```
上述代码输出：
错误号: 2
通过 perror 输出错误: No such file or directory
打开文件错误: No such file or directory
```

## 六、命令行参数

执行程序时，可以从命令行传值给 C 程序。这些值被称为**命令行参数**

通过main函数的参数传递给程序

```c
int main(int argc, char *argv[]);
//或者
int main(int argc, char **argv);
```

- **`argc` (argument count)**: 表示命令行参数的数量，包括程序名本身。因此，`argc` 至少为 1。
- **`argv` (argument vector)**: 是一个指向字符串数组的指针，其中每个字符串是一个命令行参数。数组的第一个元素（即 `argv[0]`）通常是程序的名称。接下来的元素是传递给程序的命令行参数。

```c
#include <stdio.h>

int main( int argc, char *argv[] )  
{
   if( argc == 2 )
      printf("The argument supplied is %s\n", argv[1]);
   else if( argc > 2 )
      printf("Too many arguments supplied.\n");
   else
      printf("One argument expected.\n");
}
```

## 七、特殊关键字

**volatile**

`volatile` 告诉编译器i是随时可能发生变化的，每次使用它的时候必须从`i`的地址中读取

```c
#define   __I     volatile const       /*'read only'*/
#endif
#define     __O     volatile             /*'write only'*/
#define     __IO    volatile             /*'read / write*/
```

一般说来，**volatile**用在如下的几个地方：

- **中断服务程序中**修改的供其它程序检测的变量需要加volatile；
- **多任务环境**下各任务间**共享的标志**应该加volatile；
- 存储器映射的**硬件寄存器**通常也要加volatile说明，因为每次对它的读写都可能由不同意义；

**static**

```c
static int val;			//文件里的static，规定该变量/函数只能在此文件使用
void fun()
{
	static int num=0;		//函数内的static,在调用函数时只初始化一次
    num++;
}
char *average()
{
    //对于返回指针的函数，需要用static来定义要返回的局部变量，防止该指针内存被释放，从而返回空指针
    static char res[]="Hello world";
    return res;
}
```

**函数内的变量，是栈内存**

**动态分配的内存，是堆内存**



# C++

### 一、输入输出

```c
#include <iostream>
using namespace std;
int main()
{
   cout << "Hello World"; // 输出 Hello World
   string s1 = "ljm";
   cout<<s1<<endl;
   return 0;
}
```

```c
char name[50];
int age;
cout<<"Enter your name: ";
cin>>name>>age;
cout<<"Your name is "<<name<<endl;
```

#### 文件读写

C++ 使用 `fstream` 库来进行文件操作，主要包含三个类：

- `ifstream` - 用于读取文件
- `ofstream` - 用于写入文件
- `fstream` - 用于读写文件

**文件写入**

```c++
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    // 创建 ofstream 对象
    ofstream outFile;
    
    // 打开文件（如果不存在会创建）
    outFile.open("example.txt");
    
    // 检查文件是否成功打开
    if (!outFile.is_open()) {
        cout << "文件打开失败！" << endl;
        return 1;
    }
    
    // 写入数据
    outFile << "Hello, World!" << endl;
    outFile << "这是第二行" << endl;
    
    // 关闭文件
    outFile.close();
}
```

```c++
    // 创建 ifstream 对象
    ifstream inFile;
    // 打开文件
    inFile.open("example.txt");
    string line;
    // 逐行读取文件内容
    while (getline(inFile, line)) {
        cout << line << endl;
    }
    // 关闭文件
    inFile.close();
```



### 二、类

```c
class Student
{
   private:
       string Name;
       int Age;
   public:
      void setName(string name);
      void setAge(int age);
      void Show();

};
void Student::setName(string name)
{
   Name = name;
}
void Student::setAge(int age)
{
   Age = age;
}
void Student::Show()
{
   cout << "Name: " << Name << endl;
   cout << "Age: " << Age << endl;
}
```

```c
int main()
{
   Student box1;
   box1.setName("ljm");
   box1.setAge(20);
   box1.Show();
   return 0;
}
```

#### 构造函数与析构函数

**构造函数**

- 函数名与类名相同


- 定义对象后，系统自动调用


```c
Student::Student(string name, int age)
{
   Name = name;
   Age = age;
}
//定义对象
Student st1("ljm",20);
```

```c
//带默认形参的构造函数
Student(string name="ljm",int Age=20);
//默认构造函数，不带参数
Student() {string name="ljm";int Age=20;}
//复制构造函数
Student(Student &a) 
{Name = a.Name; Age = a.Age;}
Student a1("ljm",10);c
Student a2(a1);	//复制a1到a2
```

**析构函数**

- 不带参数，
- 公有成员函数，一个类只能有一个，
- 先创建的对象后析构

```c
//格式
ClassName::~ClassName()
{
    //函数体
}
```

**this指针**

用于指向当前对象。

```c++
class Circle{
   private:
   int r;
   public:
   void set_value(double R) {
      this->r = R;
   }
   void print_value(){
      cout<<"value: "<<this->r<<endl;
   }
};
```



#### 继承

派生类的定义方法：

一般使用public进行继承

```
class 派生类名: public 基类名
{ };
```

```c++
// 基类
class Shape
{
   public:
      void setWidth(int w)
      {  width = w;}
      void setHeight(int h)
      {  height = h;}
   protected:
      int width;
      int height;
};
// 派生类
class Rectangle:public Shape
{
   public:
      int getArea()
      {
         return (width * height);
      }
};
```

```c++
Rectangle Rect;
Rect.setWidth(5);
Rect.setHeight(7);
cout<<"area= "<<Rect.getArea()<<endl;
return 0;
```

**派生类可以访问基类中所有非私有成员，包括public和protected**，除了构造函数和析构函数

**多继承**

一个子类可以有多个父类

```c++
class <派生类名>:<继承方式1><基类名1>,<继承方式2><基类名2>,…
{
<派生类类体>
};
class Rectangle: public Shape, public PaintCost
{	};
```

**派生类的构造函数怎么写：**

```c++
// 基类
class BaseClass {
public:
    // 基类构造函数 1：无参数
    BaseClass() {
        cout << "1111" << endl;
    }
    // 基类构造函数 2：带参数
    BaseClass(const std::string& message) {
        cout << "2222: " << message <<endl;
    }
};
// 派生类
class DerivedClass : public BaseClass {
private:
    int value; // 派生类的成员变量
public:
    // 派生类构造函数 1：无参数
    DerivedClass() : BaseClass() { // 调用基类的默认构造函数
        value = 0;
        cout << "1111_called" << endl;
    }
    // 派生类构造函数 2：带参数
    DerivedClass(const std::string& message, int val) : BaseClass(message)  	{
        // 调用基类的带参数构造函数，并初始化派生类的成员变量
        val = 0;
        cout << "2222_called" << value << endl;
    }
};
```



### 三、命名空间

**用不同的命名空间，区分同名的函数或变量**

```c++
//定义
namespace namespace_name {
   // 代码声明
}
//调用
name::code;  // code 可以是变量或函数
```

例如

```c++
namespace first_space
{
   int num = 10;
   void func()
   {
      cout << "Inside first space"<<endl;
   }
} // namespace first_space

namespace second_space
{
   int num = 20;
   void func()
   {
      cout << "Inside second space"<<endl;
   }
} // namespace second_space
```

```c++
first_space::func();	//调用
second_space::func();
cout << "1 num: "<<first_space::num<<endl;

//使用using namespace指令，就可以在调用时不加空间名
using namespace first_space;
func();
```

**嵌套的命名空间**

```c++
//定义
namespace namespace_name1 {
   // 代码声明
   namespace namespace_name2 {
      // 代码声明
   }
}
//访问
using namespace namespace_name1;
using namespace namespace_name1::namespace_name2;
```

### 四、vetor容器

可以动态分配内存

**创建vector**

```c
vector<int> myVector; // 创建一个存储整数的空 vector
vector<int> myVector(5); // 创建一个包含 5 个整数的 vector，每个值都为默认值（0）
vector<int> myVector(5, 10); // 创建一个包含 5 个整数的 vector，每个值都为 10
vector<int> vec2 = {1, 2, 3, 4}; // 初始化一个包含元素的 vector
```

**添加元素**

```c
myVector.push_back(7); // 将整数 7 添加到 vector 的末尾
```

**访问元素**

```c
int x = myVector[0]; // 获取第一个元素
int y = myVector.at(1); // 获取第二个元素
```

**获取大小**

```c
int size = myVector.size(); // 获取 vector 中的元素数量
```

**迭代访问**

```c
for (auto it = myVector.begin(); it != myVector.end(); ++it) {
    cout << *it << " ";
}
```

```c
for (int element : myVector) {
    cout << element << " ";
}
```

```c++
//容器的头指针
auto it = myVector.begin();
auto it = myVector.data();
//容器的尾指针
auto it = myVector.end();
```

**删除元素**

```c
myVector.erase(myVector.begin() + 2); // 删除第三个元素
myVector.clear(); // 清空 vector
```



### 五、数据结构

#### 固定数组 array

```c++
#include <array>
std::array<T, N> array_name;
//T 是数组中元素的类型。
//N 是数组的大小，必须是一个非负整数。
```

```c++
std::array<int, 5> arr = {1, 2, 3, 4, 5}; // 声明一个定长为5的int数组
```

```c++
//交换两个数组的元素
std::array<int, 3> arr1 = {1, 2, 3};
std::array<int, 3> arr2 = {4, 5, 6};
arr1.swap(arr2);
```



#### 哈希表 unordered_map

通过键值对保存数据，不区分顺序

```c++
#include <unordered_map>
unordered_map<string, int> hashTable;
hashTable["apple"] = 10;
cout << hashTable["apple"]; // 输出 10
```



#### 映射 map

通过键值对保存数据，区分顺序

```c++
//声明一个映射
std::map<key_type, value_type> myMap;
```

```c++
std::map<string, int> myMap;
myMap["apple"] = 10;
cout << myMap["apple"]; // 输出 10
```

```c++
//迭代映射中的元素
//it->first  指向map的键；it->second，指向map的值
foror(auto it=myMap.begin(); it!=myMap.end(); it++)
  cout<<it->first<<" is "<<it->second<<"years old"<<endl;
```

```c++
//删除元素:
myMap.erase(key);
//清空 map:
myMap.clear();
//获取 map 的大小:
size_t size = myMap.size();
```



#### 列表 list

可以双向迭代，有动态大小，快速插入和删除

```c++
#include <list>

//定义
list<int> lst1;           // 空的list
list<int> lst2(5);       // 包含5个默认初始化元素的list
list<int> lst3(5, 10);   // 包含5个元素，每个元素为10
list<int> lst4 = {1, 2, 3, 4};   // 使用初始化列表
```

```c
// 向列表中添加元素
numbers.push_back(10);
numbers.push_back(20);
// 访问并打印列表的第一个元素
cout << numbers.front() << endl;

// 访问并打印列表的最后一个元素
cout << numbers.back() << endl;

// 删除列表中的最后一个元素
numbers.pop_back();
//迭代
for(int elem: lst)
    cout<<elem<<" "<<endl;
```

**常用成员函数**

| `push_back(const T& val)`   | 在链表末尾添加元素             |
| --------------------------- | ------------------------------ |
| `push_front(const T& val)`  | 在链表头部添加元素             |
| `pop_back()`                | 删除链表末尾的元素             |
| `pop_front()`               | 删除链表头部的元素             |
| `insert(iterator pos, val)` | 在指定位置插入元素             |
| `erase(iterator pos)`       | 删除指定位置的元素             |
| `clear()`                   | 清空所有元素                   |
| `size()`                    | 返回链表中的元素数量           |
| `empty()`                   | 检查链表是否为空               |
| `front()`                   | 返回链表第一个元素             |
| `back()`                    | 返回链表最后一个元素           |
| `remove(const T& val)`      | 删除所有等于指定值的元素       |
| `sort()`                    | 对链表中的元素从小到大进行排序 |
| `merge(list& other)`        | 合并另一个已排序的链表         |
| `reverse()`                 | 反转链表                       |
| `begin()` / `end()`         | 链表的头指针/尾指针            |



#### 双端队列 deque

```c++
#include <deque>
//创建队列
std::deque<int> mydeque;
//往队尾插入
mydeque.push_back(5);
mydeque.push_back(10);
//往队头插入
mydeque.push_front(3);
```

其它成员函数与列表一样。



#### 集合 set

它存储了一组唯一的元素，并按照一定的顺序进行排序

```c++
#include <set>
//声明 set 容器
std::set<元素类型> 容器名;
std::set<int> Myset;
```

```c++
//插入元素
Myset.insert(10);
Myset.insert(20);
for(int elem: Myset)
  cout<<elem<<" "<<endl;
```

```c++
//删除元素30
Myset.erase(30);
```

```c++
//查找元素20的位置，返回一个指针
Myset.find(20)
```

```c++
//判断集合是否为空
if (!Myset.empty())
  cout << "The set is not empty." << endl;
```

```c++
// 输出 set 中元素的数量
Myset.size()
```



### 六、算法库 algorithm

C++ 标准库中的 `<algorithm>` 头文件提供了一组**用于操作容器（如数组、向量、列表等）的算法**。这些算法包括**排序、搜索、复制、比较**等.

**基本语法**

```
algorithm_name(container.begin(), container.end(), ...);
```

#### (1) 排序

对数据从小到大排列

```c++
std::sort(container.begin(), container.end());
```

```c++
std::vector<int> vec = {5,1,4,10,2};
//对数据从小到大排列
std::sort(vec.begin(), vec.end());
```

#### (2)查找

找到容器中某个元素的位置

```c++
auto it = find(container.begin(), container.end(), value);
//如果找到，it 将指向匹配的元素；如果没有找到，it 将等于 container.end()。
```

```c++
std::vector<int> numbers = {1, 2, 3, 4, 5};
auto it = std::find(numbers.begin(), numbers.end(), 3);

if (it != numbers.end()) {
    std::cout << "Found: " << *it << std::endl;
```

#### (3) 复制

将一个范围内的元素复制到另一个容器或数组。

```
copy(source_begin, source_end, destination_begin);
```

```c++
std::vector<int> source = {1, 2, 3, 4, 5};
int destination[5];
//将容器source中的元素全部复制到数组destination中
std::copy(source.begin(), source.end(), destination);
//只复制前3个元素
std::copy(source.begin(), source.begin()+3, destination);
```

```c++
// 容器拷贝
std::vector<int> vec = {5,1,4,10,2};
auto vec2 = vec;
```

#### (4)比较

比较两个容器或两个范围内的元素是否相等。

```
bool result = std::equal(first1, last1, first2);
```

```c++
std::vector<int> v1 = {1, 2, 0, 4, 5};
std::vector<int> v2 = {1, 2, 3, 4, 5};
bool is_equal = std::equal(v1.begin(), v1.end(),v2.begin());
```

std::swap：交换两变量的值。

```c++
int a=10;
int b=5;
std::swap(a,b);
cout<<"a: "<<a<<" "<<"b: "<<b;
```

#### (5)修改

**std::reverse**: 反转区间内的元素顺序。

```c++
std::reverse(vec.begin(), vec.end());
```

**std::fill**: 将指定区间内的所有元素赋值为某个值。

```c++
std::fill(vec.begin(), vec.end(), 0);  // 所有元素设为 0
```

**std::replace**: 将区间内的某个值替换为另一个值。

```c++
std::replace(vec.begin(), vec.end(), 1, 99);  // 将所有 1 替换为 99
```

#### (6) 求和、最大最小值

**std::accumulate**（需要 <numeric> 库）：计算范围内元素的累计和。

```c++
#include <numeric>
int sum = std::accumulate(vec.begin(), vec.end(), 0);
// 参数0代表 sum的初值
```

**std::for_each**: 对区间内的每个元素执行操作。

```c++
std::for_each(vec.begin(), vec.end(), [](int& x) { x += 1; });
```

**std::min_element** 和 **std::max_element**: 查找区间内的最小值和最大值。

```c++
auto min_it = std::min_element(vec.begin(), vec.end());
auto max_it = std::max_element(vec.begin(), vec.end());
cout<<"max= "<<*max_it<<endl;
```

```c++
//返回两个值中的最大最小值
auto max_num = std::max(5,10);
auto min_num = std::min(5,10);
//返回绝对值
auto abs_num = std::abs(-10.5);
```

#### (7) 填充向量

```c++
std::vector<int> v(5); // 创建一个包含5个元素的向量
// 使用 std::iota 填充向量，起始值为1
std::iota(v.begin(), v.end(), 1);
for (int i : v)
   std::cout << i << " ";	//输出1，2，3，4，5
```

#### 返回数据的类型

```c++
auto num = -10.5f;
cout<<num<<" type: "<<typeid(num).name()<<endl;
//-10.5 type: f
```



### 七、动态内存管理

#### 1、new

```c
指针名 = new 类型名(初始化值)
int *p;
//用括号内的值初始化空间，new返回空间的首地址
p=new int(6);
cout<<*p;
delete p;	//释放空间
```

**动态分配数组**

```c
指针名 = new 类型名[初始化长度]
int n;
cin>>n;
int *a;
a = new int[n];	//定义任意长度的数组
delete []a;		//释放空间
```

**二维数组**

```c
int **array;
// 假定数组第一维长度为 m， 第二维长度为 n
// 动态分配空间
int m, n;
cin>>m>>n;
array = new int *[m];
for(int i=0; i<m; i++)
	array[i] = new int [n];
```

**对象的动态内存分配**

```c++
class Box
{
   public:
      Box() { cout << "调用构造函数！" <<endl; }
      ~Box() { cout << "调用析构函数！" <<endl; }
};
 
int main( )
{
    //将调用4次构造函数，4次析构函数
   Box* myBoxArray = new Box[4];
   delete [] myBoxArray; // 删除数组
   return 0;
}
```

#### 2、智能指针

智能指针会帮助我们自动释放new出来的内存，从而**避免内存泄漏**

用法：

```c
#include <memory>
auto_ptr<类型> 变量名(new 类型)
auto 变量名 = std::make_auto<类型>(初值);
```



##### (1) unique_ptr

unique_ptr 不能指向同一块内存。

**构造**

```c++
class MyClass {
public:
	MyClass() { cout << "Test的构造函数..." << endl; }
	~MyClass() { cout << "Test的析构函数..." << endl; }

	void doSomething() { cout << "do something......" << endl; }
};
std::unique_ptr<MyClass> t1(new MyClass);
t1->doSomething();
```

```c++
// 空的unique_ptr，可以指向类型为MyClass的对象
std::unique_ptr<MyClass> t1;

// 定义unique_ptr,同时指向类型为MyClass的对象
std::unique_ptr<MyClass> t2(new MyClass);

// 空的unique_ptr，可以指向类型为int的数组对象
std::unique_ptr<int[]> t3;
```

**创建并赋值**  `std::make_unique`

```c++
// 创建一个指向 int 的 unique_ptr，初始值为 42
auto ptr = std::make_unique<int>(42);

// 定义unique_ptr,同时指向类型为MyClass的对象
auto ptr2 = std::make_unique<MyClass>();
ptr2->doSomething();
```

**转移所有权**

```c++
auto ptr1 = std::make_unique<int>(42);
auto ptr2 = std::move(ptr1);  // 将 ptr1 的所有权转移给 ptr2
// 此时 ptr1 为空，ptr2 拥有原来的资源
```

**主动释放**

```c++
std::unique_ptr<Test> t(new Test);
t.reset();	// 释放资源，ptr 现在为空
```



##### (2) shared_ptr

允许多个指针变量共享一块内存

可以记录引用特定内存的智能指针数量，当复制或拷贝时，**引用计数**加1，当智能指针析构时，**引用计数**减1，如果计数为零，代表已经没有指针指向这块内存，那么我们就释放它.

**构造**

```c++
std::shared_ptr<int> up1(new int(10));

// shared_ptr,同时指向类型为MyClass的对象
std::shared_ptr<MyClass> t2(new MyClass);

// 使用智能指针up1构造up2, 此时int(10) 引用计数为2
std::shared_ptr<int> up2(up1);

// 获取智能指针管控的共享指针的数量	use_count()：引用计数
cout << "up2 use_count() = " << up2.use_count() << endl;
```

```c++
//使用make_shared方式构造
auto up3 = make_shared<int>(2); 
auto up4 = make_shared<string>("字符串");
auto up5 = make_shared<MyClass>();
```

**主动释放对象**

```cpp
shared_ptr<int> up1(new int(10));
up1 = nullptr ;	// int(10) 的引用计数减1,计数归零内存释放 
up1 = NULL; // 作用同上 
```

**重置**

```c++
p.reset() //将p重置为空指针，所管理对象引用计数 减1
p.reset(p1) //将p重置为p1（的值）,p 管控的对象计数减1，p接管对p1指针的管控
```

**交换**
p1 和 p2 是智能指针

```cpp
std::swap(p1,p2); // 交换p1 和p2 管理的对象，原对象的引用计数不变
p1.swap(p2);    // 交换p1 和p2 管理的对象，原对象的引用计数不变
```

| 成员方法名      | 功 能                                                        |
| --------------- | ------------------------------------------------------------ |
| operator=()     | 重载赋值号，使得同一类型的 shared_ptr 智能指针可以相互赋值。 |
| operator*()     | 重载 * 号，获取当前 shared_ptr 智能指针对象指向的数据。      |
| operator->()    | 重载 -> 号，当智能指针指向的数据类型为自定义的结构体时，通过 -> 运算符可以获取其内部的指定成员。 |
| get()           | 获得 shared_ptr 对象内部包含的普通指针。                     |
| use_count()     | 返回同当前 shared_ptr 对象（包括它）指向相同的所有 shared_ptr 对象的数量。 |
| unique()        | 判断当前 shared_ptr 对象指向的堆内存，是否不再有其它 shared_ptr 对象再指向它。 |
| operator bool() | 判断当前 shared_ptr 对象是否为空智能指针，如果是空指针，返回 false；反之，返回 true。 |



##### (3) weak_ptr



### 八、chrono时间库

#### (1) 定义时间单位

```c++
namespace chrono = std::chrono;
auto t1 = chrono::nanoseconds(1000);  // 1000 纳秒
auto t2 = chrono::microseconds(100);  // 100 微秒
auto t3 = chrono::milliseconds(10);   // 10 毫秒
auto t4 = chrono::seconds(5);         // 5 秒
auto t5 = chrono::minutes(1);         // 1 分钟
auto t6 = chrono::hours(1);           // 1 小时
```

#### (2) 时间间隔的转换

```c++
auto t1 = chrono::milliseconds(1500);
// 转换为秒（截断为 1 秒）
auto s = chrono::duration_cast<chrono::seconds>(t1); 
cout << s.count(); // 输出：1
```

#### (3) 计算时间差

```c++
auto start = chrono::steady_clock::now();
// 执行一些操作...
auto end = chrono::steady_clock::now();
// 时间差
auto duration = chrono::duration_cast<chrono::milliseconds>(end - start);
cout << "duration: " << duration.count() << " ms\n";
```

#### (4) 时间点转换为字符串

```c++
auto now = chrono::system_clock::now();
auto now_c = chrono::system_clock::to_time_t(now);
std::cout << "Time: " << std::ctime(&now_c); // 输出：Mon Jan 1 12:00:00 2024
```

#### (5) 线程休眠

```c++
#include <thread>
std::this_thread::sleep_for(chrono::milliseconds(100)); // 休眠 100 毫秒
```



### 九、函数模板库

#### (1) Lambda函数

```c++
//语法
[capture list] (parameter list) -> return type { function body }
```

- capture list ：捕获列表。指定 Lambda表达式可以访问的外部变量，以及是按值还是按引用的方式访问。

- parameter list ：参数列表。用于表示 Lambda表达式的参数。
- return type ：返回值类型，可以省略。
- function body ：函数体。

**值捕获**

```c++
int x = 10;
auto f = [x] (int y) -> int {return x+y;}; // 值捕获 x
x = 20; // 修改外部的 x
cout << f(5) << endl; // 输出 15，不受外部 x 的影响
```

**引用捕获**

```c++
int x = 10;
auto f = [&x] (int y) -> int {return x+y;}; // 值捕获 x
x = 20; // 修改外部的 x
cout << f(5) << endl; // 输出 25，受外部 x 的影响
```

**隐式捕获**

```c++
int x = 10;
int y = 20;
auto f = [=, &y] (int z) -> int { return x + y + z; }; // 隐式按值捕获 x，显式按引用捕获 y
x = 30; // 修改外部的 x
y = 40; // 修改外部的 y
cout << f(5) << endl; // 输出 55，不受外部 x 的影响，受外部 y 的影响
```

**定义匿名函数**

```c++
// 定义一个 Lambda表达式，计算两个数的和
auto plus = [] (int a, int b) { return a + b; };
// 调用 Lambda表达式
cout << plus(3, 4) << endl; // 输出 7
```

**Lambda表达式作为函数参数**

```c++
struct Item
{
    Item(int aa, int bb) : a(aa), b(bb) {}
    int a;
    int b;
};
std::vector<Item> vec;
vec.push_back(Item(1, 19));
vec.push_back(Item(10, 3));
vec.push_back(Item(3, 7));
```

```c++
// 使用 Lambda表达式，根据 Item 中的成员 a 升序排序
std::sort(vec.begin(), vec.end(), [](Item &e1, Item &e2){return e1.a < e2.a;});
for(auto &e: vec)
{
  cout<<e.a<<" "<<e.b;
  cout<<endl;
}
```



#### (2) 函数对象 std::function

- **用途**：通用函数包装器，可存储任何可调用对象（函数、Lambda、成员函数等）。

```c++
void printfun(int x) {cout<< x <<endl;}
int main()
{
    //存储函数
   std::function<void(int)> func = printfun;       
   func(53);
   std::function<int(int, int)> func2 = [](int x, int y){return x+y;};     //存储lambda
   cout<<"Lambda: "<<func2(10,15)<<endl;
   return 0;
}
```



#### (3) 预定义函数对象

```c++
//算术操作
std::plus<int> add;        // 等价于 a + b
std::minus<int> sub;       // 等价于 a - b
std::multiplies<int> mul;  // 等价于 a * b
std::divides<int> div;     // 等价于 a / b
std::modulus<int> mod;     // 等价于 a % b
std::negate<int> neg;      // 等价于 -a
```

```
std::cout << add(3, 5); // 输出: 8
```

```c++
//比较操作
std::equal_to<int> eq;       // 等价于 a == b
std::not_equal_to<int> neq;  // 等价于 a != b
std::greater<int> gt;        // 等价于 a > b
std::less<int> lt;           // 等价于 a < b
```

```c++
std::vector<int> vec = {5, 3, 1, 4, 2};
std::sort(vec.begin(), vec.end(), std::greater<int>()); // 降序排序
```



#### (4) 参数绑定 std::bind()

```c++
#include <functional>

void print_sum(int a, int b) { std::cout << a + b << std::endl; }

int main() {
    // 固定参数a的值为10
    auto bind_func = std::bind(print_sum, 10, std::placeholders::_1);
    bind_func(20); // 等价于 print_sum(10, 20)，输出: 30
    return 0;
}
```

- **占位符**：

  `std::placeholders::_1`、`_2`... 表示未绑定的参数位置。

**绑定成员函数**

```c++
class MyClass {
public:
    void print(int x) { std::cout << x << std::endl; }
};

int main() {
    MyClass obj;
    auto bound_member = std::bind(&MyClass::print, &obj, std::placeholders::_1);
    bound_member(42); // 调用 obj.print(42)
    return 0;
}
```



### 十、异常处理

#### (1) 抛出异常

```c++
//格式
throw exception_object("Error message");
```

异常类型：

| `std::exception`        | 所有标准异常的基类          |
| ----------------------- | --------------------------- |
| `std::runtime_error`    | 运行时错误（如文件未找到）  |
| `std::logic_error`      | 逻辑错误（如无效参数）      |
| `std::bad_alloc`        | 内存分配失败（`new` 抛出）  |
| `std::out_of_range`     | 越界访问（如 `vector::at`） |
| `std::invalid_argument` | 表示传递给函数的参数无效。  |

#### (2) 捕获异常

```c++
try {
    // 可能抛出异常的代码
} catch (const std::exception& e) {
    // 捕获所有派生自 std::exception 的异常
}
```

示例

```c++
#include <stdexcept>
#include <iostream>

void check_positive(int x) {
    if (x < 0)		// 抛出异常
        throw std::logic_error("Input must be positive"); 
}

int main() {
    try {
        check_positive(-1);
    } catch (const std::exception& e) {
        std::cerr << "Error: " << e.what() <<endl; // 输出错误信息
    }
}
```

#### (3) 自定义异常类

```c++
class MyException : public std::runtime_error {
   public:
       MyException(const std::string& msg) : std::runtime_error(msg) {}
   };
 
int main() {
      try {
      throw MyException("Something went wrong!");
      } catch (const MyException& e) {
         std::cerr << "Custom error: " << e.what() << std::endl;
      }
      return 0;
}
```

##### 终止程序

```c++
std::terminate();
```



### 十一、其它常用库

#### (1) utility库

##### pair类

一个包含两个元素的容器，通常用于存储和返回两个相关联的值。

```c++
#include <utility>
std::pair<T1, T2> p;
//T1 和 T2 是两个不同的类型
//p 是一个 pair 对象，包含两个元素：first 和 second
```

```c++
//创建 pair 对象
auto p = std::make_pair(x, y);
//first 成员存储 x，second 成员存储 y
auto p = std::make_pair("x", 0.5);
cout << "First: " << p.first << endl;
cout << "Second: " << p.second << endl;
```

#### (2) cstdlib库

##### exit()

终止程序执行，并返回一个状态码。

```c++
std::cout << "This program will exit now." << std::endl;
exit(0); // 正常退出程序
return 0; // 这行代码不会被执行
```

##### system()

`system(const char* command)`: 执行一个命令行字符串。

```
system("pwd"); // 在命令行执行pwd指令
```

##### atoi()、atof()

`atoi(const char* str)`: 将字符串转换为整数。

`atof(const char* str)`: 将字符串转换为浮点数。

```c++
string n1 = "123";
string n2 = "412.23";
int num1 = std::atoi(n1.c_str());
float num2 = std::atof(n2.c_str());
```



### 数学函数库

```c++
#include <cmath>
```

[C++ 标准库  | 菜鸟教程](https://www.runoob.com/cplusplus/cpp-libs-cmath.html)
