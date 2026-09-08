## 一. ROS2第一个节点

### 1.1 编程基础

##### 1.1.1 C++节点

ros中c++头文件的所在路径

```
/opt/ros/humble/include/
```

(1) **创建目录,用VSCODE打开**

```shell
mkdir -p myworkspace/src
code myworkspace
```

**新建cpp文件**

```cc
// 包含rclcpp头文件
#include "rclcpp/rclcpp.hpp"
int main(int argc, char **argv)
{
    // 调用rclcpp的初始化函数
    rclcpp::init(argc, argv);
    // 调用rclcpp的循环运行我们创建的first_node节点
    rclcpp::spin(std::make_shared<rclcpp::Node>("first_node"));
    return 0;
}

```

(2) **使用cmake编译**

cmake通过调用`CMakeLists.txt`直接生成`Makefile`

在 `myworkspace` 下新建 `CMakeLists.txt`

内容:

```makefile
cmake_minimum_required(VERSION 3.22)
set (CMAKE_C_COMPILER "/usr/bin/gcc")           # 设置所需的gcc、g++编译器
set (CMAKE_CXX_COMPILER "/usr/bin/g++")

# 项目名
project(first_node)

# 查找rclcpp路径
find_package(rclcpp REQUIRED)
# add_executable - 生成first_node可执行文件       
add_executable(first_node ./src/first_ros2_node.cpp)
# target_link_libraries - 为first_node(目标) 添加需要动态链接库，相同于指定g++编译器-l参数
target_link_libraries(first_node rclcpp::rclcpp)
```

**编译代码**

```shell
cd myworkspace
mkdir build 
cd build
cmake ..
make
# 在build目录下得到生成的节点
```

(3) **查看运行节点**

```shell
# 运行节点
first_node
# 新建一个终端，查看正在运行的节点
ros2 node list
```



##### 1.1.2 python节点

ros中python包的所在路径

```
/opt/ros/humble/lib/python3.10/site-packages
/opt/ros/humble/local/lib/python3.10/dist-packages/
```

**编写代码**

```python
# 导入rclpy库
import rclpy
from rclpy.node import Node
# 调用rclcpp的初始化函数
rclpy.init() 
# 调用rclcpp的循环运行我们创建的second_node节点
rclpy.spin(Node("second_node"))

```

**运行代码**

```
python3 second_ros2_node.py
```



### 1.2 ROS2节点介绍

**ROS2中每一个节点也是只负责一个单独的模块化的功能**

（比如一个节点负责控制车轮转动，一个节点负责从激光雷达获取数据、一个节点负责处理激光雷达的数据、一个节点负责定位等等）

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20250220230609014.png" alt="image-20250220230609014" style="zoom:50%;" />

##### 1.2.1 节点之间如何交互

- 话题-topics
- 服务-services
- 动作-Action
- 参数-parameters

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20250220230828197.png" alt="image-20250220230828197" style="zoom:50%;" />

##### 1.2.2 如何启动一个节点

```

# 启动某个包中的某个节点
ros2 run <package_name> <executable_name>
# 例如
ros2 run turtlesim turtlesim_node
```

查看节点列表(常用)：

```
ros2 node list
```

查看节点信息(常用)：

```
ros2 node info <node_name>
```

重映射节点名称

```
ros2 run turtlesim turtlesim_node --ros-args --remap __node:=my_turtle
```

运行节点时设置参数

```
ros2 run example_parameters_rclcpp parameters_basic --ros-args -p rcl_log_level:=10
```



### 1.3 功能包与工作空间

##### 1.工作空间

**一个工作空间下可以有多个功能包，一个功能包可以有多个节点存在**

工作空间是包含若干个功能包的目录

##### 2. 功能包

功能包可以理解为存放节点的地方，ROS2中功能包根据编译方式的不同分为三种类型。

- ament_python，适用于python程序
- cmake，适用于C++
- ament_cmake，适用于C++程序,是cmake的增强版

##### 3.功能包指令

**获取功能包**

```sh
sudo apt install ros-<version>-package_name
```

**创建功能包**

```sh
ros2 pkg create <package-name>  --build-type  {cmake,ament_cmake,ament_python}  --dependencies <依赖名字>
```

**列出节点**

```sh
# 列出所有
ros2 pkg executables
# 列出turtlesim功能包的所有可执行文件(节点)
ros2 pkg executables turtlesim

```

**列出所有的包**

```sh
ros2 pkg list
```

**输出某个包所在路径的前缀**

```sh
ros2 pkg prefix  <package-name>
# 例如
ros2 pkg prefix turtlesim
```

**列出包的清单描述文件**

> 每一个功能包都有一个标配的manifest.xml文件，用于记录这个包的名字，构建工具，编译信息，拥有者，干啥用的等信息。
>
> 通过这个信息，就可以自动为该功能包安装依赖，构建时确定编译顺序等

查看小乌龟模拟器功能包的信息。

```sh
ros2 pkg xml turtlesim 
```



### 1.4 Colcon构建工具

安装 colcon

```
sudo apt-get install python3-colcon-common-extensions
```

创建工作空间

```shell
cd myworkspace
mkdir colcon_test_ws && cd colcon_test_ws
```

编译

```shell
colcon build
```

完成后得到

```
.
├── build
├── install
├── log
└── src

4 directories, 0 files

build 目录存储的是中间文件。对于每个包，将创建一个子文件夹，在其中调用例如CMake
install 目录是每个软件包将安装到的位置。默认情况下，每个包都将安装到单独的子目录中。
log 目录包含有关每个colcon调用的各种日志信息。
```

1. **只编译一个包**

```
colcon build --packages-select YOUR_PKG_NAME 
```

2. **不编译测试单元**

```
colcon build --packages-select YOUR_PKG_NAME  --cmake-args -DBUILD_TESTING=0
```

3. **运行编译的包的测试**

```
colcon test
```

4. **允许通过更改src下的部分文件来改变install**

每次调整 python 脚本时都不必重新build了

```
colcon build --symlink-install
```

5. **清除编译的内容**

```
colcon build --cmake-clean-cache
```



在conda环境中编译会报错，解决方式：

```sh
conda install -c conda-forge  catkin_pkg empy lark
```



### 1.5 使用RCLCPP编写节点

##### 1.创建工作空间

```sh
cd learn_ros
mkdir -p chapt2_ws/src/
```

##### 2.创建功能包

创建example_cpp功能包，使用ament-cmake作为编译类型，并为其添加rclcpp依赖。

```sh
cd chapt2_ws/src
ros2 pkg create example_cpp --build-type ament_cmake --dependencies rclcpp
```

    pkg create 是创建包的意思
    --build-type 用来指定该包的编译类型，一共有三个可选项ament_python、ament_cmake、cmake
    --dependencies 指的是这个功能包的依赖，这里是一个ros2的C++客户端接口rclcpp
    --node-name	 要新建的节点，添加此参数就不用修改CMakeLists

工作空间下的目录如下：

```
.
└── src
    └── example_cpp
        ├── CMakeLists.txt
        ├── include
        │   └── example_cpp
        ├── package.xml
        └── src
5 directories, 2 files
```

##### 3.创建节点

在example_cpp/src下创建一个node_01.cpp文件

<img src="C:\Users\K\AppData\Roaming\Typora\typora-user-images\image-20250222111245551.png" alt="image-20250222111245551"  />

编写代码

```c++
#include "rclcpp/rclcpp.hpp"

int main(int argc, char **argv)
{
    /* 初始化rclcpp  */
    rclcpp::init(argc, argv);
    /*产生一个node_01的节点*/
    auto node = std::make_shared<rclcpp::Node>("node_01");
    // 打印一句自我介绍
    RCLCPP_INFO(node->get_logger(), "node_01节点已经启动.");
    /* 运行节点，并检测退出信号 Ctrl+C*/
    rclcpp::spin(node);
    /* 停止运行 */
    rclcpp::shutdown();
    return 0;
}
```

`std::make_shared<rclcpp::Node>("node_01")`

- **`std::make_shared`**：用于动态分配对象并返回一个 `std::shared_ptr` 智能指针。智能指针会自动管理内存，当没有其他指针引用该对象时，会自动释放内存。
- **`rclcpp::Node`**：这是 ROS 2 中表示节点的类。**每个 ROS 2 节点都是一个 `rclcpp::Node` 对象**。
- **`"node_01"`**：这是节点的名称。

 `RCLCPP_INFO`

- **`RCLCPP_INFO`**：用于打印 **INFO 级别** 的日志信息。通常用于输出程序运行的状态或关键信息。
- 类似的日志宏还有：
  - `RCLCPP_DEBUG`：调试信息，通常用于开发阶段。
  - `RCLCPP_WARN`：警告信息。
  - `RCLCPP_ERROR`：错误信息。
  - `RCLCPP_FATAL`：致命错误信息。

------

2. `node->get_logger()`

- **`node->get_logger()`**：这是 `rclcpp::Node` 类的一个成员函数，用于获取与该节点关联的 **日志器（Logger）**。
- 在 ROS 2 中，每个节点都有一个日志器，用于管理日志输出。



##### 4.修改CMakeLists.txt

```makefile
# 在CmakeLists.txt最后一行加入下面两行代码。
# 让编译器编译node_01.cpp这个文件，生成节点node_01
add_executable(node_01 src/node_01.cpp)
ament_target_dependencies(node_01 rclcpp)

# 并使用install指令将其安装到install目录
install(TARGETS
  node_01
  DESTINATION lib/${PROJECT_NAME}
)
```

##### 5.编译运行节点

```shell
# 到工作空间目录下
cd chat2_ws

# 编译节点
colcon build

# source环境
source install/setup.bash

# 运行节点
ros2 run example_cpp node_01
```

编译生成的可执行文件 `node_01`在这一目录下：

`chat2_ws/install/example_cpp/lib/example_cpp`

### 1.6使用RCLPY编写节点

##### 1.创建功能包

```shell
cd chapt2_ws/src/
ros2 pkg create example_py  --build-type ament_python --dependencies rclpy
```

工作空间下的目录如下：

```
.
├── example_py
│   └── __init__.py
├── package.xml
├── resource
│   └── example_py
├── setup.cfg
├── setup.py
└── test
    ├── test_copyright.py
    ├── test_flake8.py
    └── test_pep257.py

3 directories, 8 files
```

##### 2.创建节点

在`example_py/example_py`下创建`node_02.py`

```python
import rclpy
from rclpy.node import Node

def main(args=None):
    """
    ros2运行该节点的入口函数
    编写ROS2节点的一般步骤
    1. 导入库文件
    2. 初始化客户端库
    3. 新建节点对象
    4. spin循环节点
    5. 关闭客户端库
    """
    rclpy.init() # 初始化rclpy
    node = Node("node_02")  # 新建一个节点
    node.get_logger().info("大家好，我是node_02.")
    rclpy.spin(node) # 保持节点运行，检测是否收到退出指令（Ctrl+C）
    rclpy.shutdown() # 关闭rclpy
```

##### 3.修改 `setup.py`

声明一个ROS2的节点，声明后使用`colcon build`才能检测到

```
    entry_points={
        'console_scripts': [
            "node_02 = example_py.node_02:main"
        ],
    },
)
```

##### 4.编译运行节点

```shell
# 到工作空间目录下
cd chat2_ws

# 编译节点
colcon build

# source环境
source install/setup.bash

# 运行节点
ros2 run example_py node_02
```

编译生成的可执行文件 `node_02`在这一目录下：

`chat2_ws/install/example_py/lib/example_py`



### 1.7 使用面向对象方式编写节点

#### (1) C++节点

`node_03.cpp`

```c++
/*产生一个node_03的节点*/
auto node = std::make_shared<Node03>("node_03");
```



```c++
#include "rclcpp/rclcpp.hpp"

//创建一个类节点，名字叫做Node03,继承自Node.
class Node03 : public rclcpp::Node
{
public:
    // 构造函数,有一个参数为节点名称
    Node03(std::string name) : Node(name)
    {
        RCLCPP_INFO(this->get_logger(), "大家好，我是%s.",name.c_str());
    }
};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    /*产生一个node_03的节点*/
    auto node = std::make_shared<Node03>("node_03");
    /* 运行节点，并检测退出信号*/
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

接着修改`CMakeLists.txt`，添加下方代码。

```makefile
add_executable(node_03 src/node_03.cpp)
ament_target_dependencies(node_03 rclcpp)

install(TARGETS
  node_03
  DESTINATION lib/${PROJECT_NAME}
)
```

接着即可自行编译测试

#### (2) python节点

```python
import rclpy
from rclpy.node import Node

class Node04(Node):
    """
    创建一个Node04节点
    """
    def __init__(self,name):
        super().__init__(name)
        self.get_logger().info("大家好，我是%s!" % name)

def main(args=None):
    rclpy.init() # 初始化rclpy
    node = Node04("node_04")  # 新建一个节点
    rclpy.spin(node) # 保持节点运行，检测是否收到退出指令（Ctrl+C）
    rclpy.shutdown() # 关闭rclpy
```

接着修改`setup.py`

```python
    entry_points={
        'console_scripts': [
            "node_02 = example_py.node_02:main",
            "node_04 = example_py.node_04:main"
            # "节点名 = 包名.py文件名:main"
        ],
    },
```



## 二、节点通信：话题

### 2.1基础

使用`ping`命令进行基于UDP的网络通信：

```shell
ping 192.168.0.1
# 该命令将向IP地址为192.168.0.1的主机发送ICMP Echo请求，并等待接收相应的回复。
```

使用`nc`命令进行基于TCP的网络通信：

```shell
nc -l 1234
#该命令将在本地监听端口1234，并等待与之建立TCP连接的客户端。
```

通过在另一个终端窗口中执行以下命令，可以建立与本地1234端口的TCP连接并在连接上发送消息：

```shell
echo "Hello, TCP!" | nc 127.0.0.1 1234
```

**基于共享内存的进程间通信（IPC）方式**

通过共享内存区域在同一计算机系统内的不同进程之间进行通信。

通过`ipcs`命令查看当前系统中的共享内存段：

```
ipcs -m
```

使用`ipcrm`命令删除不再需要的共享内存段：

```
ipcrm -m <shmid>
```

### 2.2话题

##### 1.订阅发布类型

一个节点发布数据到某个话题上，另外一个节点通过订阅话题拿到数据。

![image-20250513170233448](./ROS2.assets/image-20250513170233448.png)

节点间可以是，1对1，1对多，多对1，多对多

<img src="./ROS2.assets/image-20250513170312633.png" alt="image-20250513170312633" style="zoom: 80%;" />

还可以自己发布，自己订阅

![image-20250513170346661](./ROS2.assets/image-20250513170346661.png)

##### 2.话题工具

（1）rqt工具

用于查看节点和节点之间的数据关系

```shell
# 运行两个节点
ros2 run demo_nodes_py listener
ros2 run demo_nodes_cpp talker
# 查看关系
rqt_graph
```

![image-20250513170604399](./ROS2.assets/image-20250513170604399.png)

- talker 发布者节点
- listener 订阅者节点
- chatter 话题名称

**返回系统中当前活动的所有主题的列表**

```shell
ros2 topic list
# 增加显示消息类型
ros2 topic list -t
```

![image-20210803114756448](https://fishros.com/d2lros2/humble/chapt3/get_started/1.ROS2%E8%AF%9D%E9%A2%98%E5%85%A5%E9%97%A8/imgs/image-20210803114756448.png)

**打印话题的实时内容**

```
ros2 topic echo /chatter
```

<img src="https://fishros.com/d2lros2/humble/chapt3/get_started/1.ROS2%E8%AF%9D%E9%A2%98%E5%85%A5%E9%97%A8/imgs/image-20210803115124591.png" alt="image-20210803115124591" style="zoom:67%;" />

**查看主题信息**

```
ros2 topic info  /chatter
```

![image-20210803115320265](https://fishros.com/d2lros2/humble/chapt3/get_started/1.ROS2%E8%AF%9D%E9%A2%98%E5%85%A5%E9%97%A8/imgs/image-20210803115320265.png)

**查看消息类型**

上面一个指令告诉大家这个消息是std_msgs/msg/String，那String里面有什么呢？

```
ros2 interface show std_msgs/msg/String
```

**手动发布命令**

关闭发布者，我们手动来发布命令

```shell
# 向/chatter话题发送类型为std_msgs/msg/String的信息
# 消息的语法满足yaml
ros2 topic pub /chatter std_msgs/msg/String 'data: "123"'
```



### 2.3RCLCPP实现话题通信

##### 1.创建节点

控制节点创建一个话题发布者，发布控制命令（command）话题，**接口类型为字符串**（string）（前进、后退、左转、右转、停止）。

被控节点创建一个订阅者，订阅控制命令，收到控制命令后根据命令内容打印对应速度出来。

![image-20250513170821644](./ROS2.assets/image-20250513170821644.png)

- 创建`chapt3_ws`工作空间、

- `example_topic_rclcpp`功能包

- `topic_publisher_01.cpp`

```shell
mkdir -p chapt3/chapt3_ws/src
cd chapt3/chapt3_ws/src
# 两个依赖：rclcpp std_msgs
ros2 pkg create example_topic_rclcpp --build-type ament_cmake --dependencies rclcpp std_msgs
touch example_topic_rclcpp/src/topic_publisher_01.cpp
```

编写节点

```c++
#include "rclcpp/rclcpp.hpp"
#include "std_msgs/msg/string.hpp"		//消息接口
class TopicPublisher01 : public rclcpp::Node
{
public:
    // 构造函数,有一个参数为节点名称
    TopicPublisher01(std::string name) : Node(name)
    {
        RCLCPP_INFO(this->get_logger(), "%s节点已经启动.", name.c_str());
    }
private:
    // 声明节点
};
```

更改`CMakeLists`，编译测试



##### 2.编写发布者

API: ==**create_publisher< >()**==

```c++
using MsgT = std_msgs::msg::String;         //给消息类型取个别名
rclcpp::Publisher<MsgT>::SharedPtr command_publisher_ = create_publisher<MsgT>(topic_name , qos)
```

- 参数:

  topic_name –话题名称。

  qos – 消息长度。

- 返回:

  指向发布者的共享指针，类型为 ==rclcpp::Publisher<MsgT>::SharedPtr==

**在构造函数处定义Publisher**：

```c++
// 构造函数,有一个参数为节点名称
TopicPublisher01(std::string name) : Node(name)
{
    // 创建发布者,话题名为"command"，消息队列长度为10
    command_publisher_ = this->create_publisher<MsgT>("command", 10);
}
```

**在 private 处声明**

```c++
private:
    // 声明话题发布者
    rclcpp::Publisher<MsgT>::SharedPtr command_publisher_;
```

##### 3.使用定时器

使用定时器定时发布数据

API:  ==create_wall_timer()==

```c++
rclcpp::TimerBase::SharedPtr timer1 = create_wall_timer(period, callback); 
```

- 参数

​	period，回调函数调用周期。

​	callback，回调函数。

- 返回：

​	指向定时器的共享指针，类型为 ==rclcpp::TimerBase::SharedPtr==

**举例**

```c++
TopicPublisher01(std::string name) : Node(name)
{
    // 创建定时器，500ms为周期，定时发布
    timer_ = this->create_wall_timer(std::chrono::milliseconds(500), std::bind(&TopicPublisher01::timer_callback, this));
}
```

```c++
private:
    void timer_callback()		//定时器回调函数
    {
        // 创建消息
        MsgT message;
        message.data = "forward";	//定义数据
        // 日志打印
        RCLCPP_INFO(this->get_logger(), "Publishing: '%s'", message.data.c_str());
        // 发布消息(调用pubilsh()成员函数)
        command_publisher_->publish(message);
    }
    // 声明话题发布者指针
    rclcpp::Publisher<MsgT>::SharedPtr command_publisher_;
    // 声明定时器指针
    rclcpp::TimerBase::SharedPtr timer_;
```

编译测试

```shell
colcon build --packages-select example_topic_rclcpp
source install/setup.bash
ros2 run example_topic_rclcpp topic_publisher_01
```



##### 4.编写订阅者

**创建订阅者节点** `topic_subscribe_01.cpp`

```shell
cd chapt3_ws/src/example_topic_rclcpp
touch src/topic_subscribe_01.cpp
```

API:  ==create_subscription<>()==

```c++
rclcpp::Subscription<MsgT>::SharedPtr command_subscribe_ = 
command_subscribe_ = create_subscription<MsgT>(topic_name, qos, callback);
```

- 参数:

  topic_name –话题名称。

  qos – 消息长度。

  callback - 回调函数名

- 返回:

  指向发布者的共享指针，类型为 ==rclcpp::Subscription<MsgT>::SharedPtr==

**编写节点**

```c++
class TopicSubscribe01 : public rclcpp::Node
{
public:
    // 构造函数,有一个参数为节点名称
    TopicSubscribe01(std::string name) : Node(name)
    {
        // 创建一个订阅者订阅话题
        command_subscribe_ = this->create_subscription<MsgT>("command", 10, 
                std::bind(&TopicSubscribe01::command_callback, this, std::placeholders::_1));
    }
};
```

```c++
private:
	//接收指令回调函数
    void command_callback(const MsgT::SharedPtr msg)	
    {
        double speed = 0.0;
        if(msg->data == "forward")	//指令争取，speed赋值0.2
        {
            speed = 0.2;
        }
        RCLCPP_INFO(this->get_logger(),"收到[%s]指令，发送速度 %f", msg->data.c_str(),speed);
    }
    // 声明一个订阅者
    rclcpp::Subscription<MsgT>::SharedPtr command_subscribe_;
```

更改`CMakeLists`，编译测试



##### 5.订阅发布测试

运行订阅节点

```shell
cd chapt3/chapt3_ws/
source install/setup.bash
ros2 run example_topic_rclcpp topic_subscribe_01
```

运行发布节点

```shell
cd chapt3/chapt3_ws/
source install/setup.bash
ros2 run example_topic_rclcpp topic_publisher_01
```

结果

<img src="./ROS2.assets/image-20250513172031987.png" alt="image-20250513172031987" style="zoom:80%;" />

<img src="./ROS2.assets/image-20250513172051439.png" alt="image-20250513172051439" style="zoom:80%;" />



### 2.4 RCLPY实现话题通信

##### 1.创建功能包和节点

创建功能包

```shell
cd chapt3_ws/src/
ros2 pkg create example_topic_rclpy  --build-type ament_python --dependencies rclpy
```

创建节点文件

```shell
cd example_topic_rclpy/example_topic_rclpy
touch topic_subscribe_02.py
touch topic_publisher_02.py
```

##### 2.编写发布者

```py
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class NodePublisher02(Node):
    def __init__(self,name):
        super().__init__(name)
        self.get_logger().info("大家好，我是%s!" % name)
        # 创建发布者
        self.command_publisher_ = self.create_publisher(String,"command", 10) 
        # 创建定时器
        self.timer = self.create_timer(0.5, self.timer_callback)
    
    def timer_callback(self):
        # 定时器回调函数
        msg = String()
        msg.data = 'backup'
        self.command_publisher_.publish(msg) 				#向话题发送数据
        self.get_logger().info(f'发布了指令：{msg.data}')    #打印一下发布的数据
```

##### 3.编写订阅者

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class NodeSubscribe02(Node):
    def __init__(self,name):
        super().__init__(name)
        self.get_logger().info("大家好，我是%s!" % name)
        # 创建订阅者
        self.command_subscribe_ = self.create_subscription(String,"command",self.command_callback,10)
    def command_callback(self,msg):		#回调函数
        speed = 0.0
        if msg.data=="backup":
            speed = -0.2
        self.get_logger().info(f'收到[{msg.data}]命令，发送速度{speed}')
```

修改`setup.py`

##### 4.运行测试

发布节点

```shell
cd chapt3/chapt3_ws/
source install/setup.bash
ros2 run example_topic_rclpy topic_publisher_02Copy to clipboardErrorCopied
```

订阅节点

```shell
cd chapt3/chapt3_ws/
source install/setup.bash
ros2 run example_topic_rclpy topic_subscribe_02
```



## 三、节点通信：服务

服务分为客户端和服务端

![image-20250513172233789](./ROS2.assets/image-20250513172233789.png)

<img src="./ROS2.assets/image-20250513172308492.png" alt="image-20250513172308492" style="zoom:50%;" />

- 客户端：发送请求
- 服务端：响应请求

所以服务-客户端模型，也可以成为请求-响应模型。

只有一个节点可以作为服务器，可以由很多个节点作为客户端

### 3.1常用指令

**查看服务列表**

```
ros2 service list
```

**客户端向服务器发送请求**

```shell
# ros2 service call 服务名称 消息接口 参数
ros2 service call /add_two_ints example_interfaces/srv/AddTwoInts "{a: 5,b: 10}"
```

**查看服务接口类型**

```shell
# ros2 service type 服务名称
ros2 service type /add_two_ints
```

**查找使用某一接口的服务**

```
ros2 service find example_interfaces/srv/AddTwoInts
```



### 3.2 RCLCPP实现服务通信

##### 1.创建功能包和节点

```shell
cd chapt3/chapt3_ws/src
ros2 pkg create example_service_rclcpp --build-type ament_cmake --dependencies rclcpp example_interfaces
touch example_service_rclcpp/src/service_server_01.cpp
touch example_service_rclcpp/src/service_client_01.cpp
```

**编写节点**

`service_server_01.cpp`

```c++
#include "rclcpp/rclcpp.hpp"
//使用ROS中自带的一个服务接口：对两个整数进行相加
#include "example_interfaces/srv/add_two_ints.hpp"

class ServiceServer01 : public rclcpp::Node {
public:
  ServiceServer01(std::string name) : Node(name) {
    RCLCPP_INFO(this->get_logger(), "节点已启动：%s.", name.c_str());
  }
private:
};
```

`service_client_01.cpp`

```c++
class ServiceClient01 : public rclcpp::Node {
public:
  // 构造函数,有一个参数为节点名称
  ServiceClient01(std::string name) : Node(name) {
    RCLCPP_INFO(this->get_logger(), "节点已启动：%s.", name.c_str());
  }
private:
};
```

##### 2.服务端实现

API:  ==create_service<ServiceT>()==

```c++
using ServiceT = example_interfaces::srv::AddTwoInts;	//服务接口
rclcpp::Service<ServiceT>::SharedPtr add_ints_server_ = create_service<ServiceT>(service_name, callback);
```

- 参数

- ServiceT，消息接口`example_interfaces::srv::AddTwoInts`
- service_name，服务名称
- callback，回调函数，使用成员函数作为回调函数，std::bind进行转换

- 返回:
- 指向服务器的共享指针，类型为 ==rclcpp::Service<ServiceT>::SharedPtr==

**在构造函数处定义Server**：

```c++
ServiceServer01(std::string name) : Node(name) {
    // 创建服务
add_ints_server_ =
  this->create_service<ServiceT>(
    "add_two_ints_srv",
    std::bind(&ServiceServer01::handle_add_two_ints, this,
              std::placeholders::_1, std::placeholders::_2));
}
```

**在 private 处声明**

```c++
private:
  // 声明一个服务
  rclcpp::Service<ServiceT>::SharedPtr add_ints_server_;
  // 收到请求的处理函数, 两个参数是request和response
  void handle_add_two_ints(
    const std::shared_ptr<ServiceT::Request> request,
    std::shared_ptr<ServiceT::Response> response) 
  {
    RCLCPP_INFO(this->get_logger(), "收到a: %ld b: %ld", request->a,
                request->b);
      //对客户端发来的两个数据a和b进行相加，然后返回
    response->sum = request->a + request->b;
  };
```

##### 3.客户端实现

**创建客户端**

API：==create_client<ServiceT>( )==

```c++
rclcpp::Client<ServiceT>::SharedPtr client_ = create_client<ServiceT>(service_name);
```

- 参数

- ServiceT，消息接口`example_interfaces::srv::AddTwoInts`
- service_name，服务名称

- 返回:
- 指向客户端的共享指针，类型为 ==rclcpp::Client<ServiceT>::SharedPtr==



**发送异步请求**

API:  ==async_send_request()==

- 参数

- request，请求的消息，这里用于放a，b两个数。
- CallBack，回调函数，异步接收服务器的返回的函数。



**等待服务上线**

API： ==wait_for_service()==

- 参数

- 等待的时间

- 返回值

- bool类型，上线了就是true，不上线就是false。



```c++
public:
ServiceClient01(std::string name) : Node(name) {
	// 创建客户端
	client_ = this->create_client<ServiceT>("add_two_ints_srv");
}
```

```c++
// 发送请求函数    
void send_request(int a, int b) 
    {
        RCLCPP_INFO(this->get_logger(), "计算%d+%d", a, b);
    
        // 1.等待服务端上线
        while (!client_->wait_for_service(std::chrono::seconds(1))) 
        {
          //等待时检测rclcpp的状态
          if (!rclcpp::ok()) {
            RCLCPP_ERROR(this->get_logger(), "等待服务的过程中被打断...");
            return;
          }
          RCLCPP_INFO(this->get_logger(), "等待服务端上线中");
        }
        // 2.构造request
        auto request = std::make_shared<example_interfaces::srv::AddTwoInts_Request>();
        request->a = a;
        request->b = b;
        // 3.发送异步请求，然后等待返回，返回时调用回调函数
        client_->async_send_request(request,      std::bind(&ServiceClient01::result_callback_,this,std::placeholders::_1));
    }
```



```c++
private:
  // 声明客户端
  rclcpp::Client<ServiceT>::SharedPtr client_;
      // 发送请求后，得到回应，调用回调函数
    void result_callback_(rclcpp::Client<ServiceT>::SharedFuture result_future)
    {
        auto response = result_future.get();    //获取服务器返回的结果
        RCLCPP_INFO(this->get_logger(), "计算结果：%ld", response->sum);
    }
```



最后还要修改下主函数，用于调用服务端发送请求。

```c++
int main(int argc, char** argv) {
  rclcpp::init(argc, argv);
  /*创建对应节点的共享指针对象*/
  auto node = std::make_shared<ServiceClient01>("service_client_01");
  /* 运行节点，并检测退出信号*/
  //增加这一行，node->send_request(5, 6);，计算5+6结果
  node->send_request(5, 6);
  rclcpp::spin(node);
  rclcpp::shutdown();
  return 0;
}
```



##### 4.运行测试

运行服务器节点

```shell
cd chapt3/chapt3_ws/
colcon build --packages-select example_service_rclcpp
source install/setup.bash
ros2 run example_service_rclcpp service_server_01
```

运行客户端节点

```shell
cd chapt3/chapt3_ws/
source install/setup.bash
ros2 run example_service_rclcpp service_client_01
```

<img src="./ROS2.assets/image-20250513214757315.png" alt="image-20250513214757315" style="zoom: 80%;" />

<img src="./ROS2.assets/image-20250513214821206.png" alt="image-20250513214821206" style="zoom:80%;" />



### 3.3 RCLPY实现服务通信

##### 1.创建功能包和节点

```shell
cd chapt3/chapt3_ws/src
ros2 pkg create example_service_rclpy --build-type ament_python --dependencies rclpy example_interfaces  --node-name service_server_02
```

```shell
cd example_service_rclpy/example_service_rclpy/
touch service_client_02.py
```

**编写节点**

service_server_02

```python
import rclpy
from rclpy.node import Node

class ServiceServer02(Node):
    def __init__(self,name):
        super().__init__(name)
        self.get_logger().info("节点已启动：%s!" % name)
        
def main(args=None):
    rclpy.init(args=args) # 初始化rclpy
    node = ServiceServer02("service_server_02")  # 新建一个节点
    rclpy.spin(node) # 保持节点运行，检测是否收到退出指令（Ctrl+C）
    rclpy.shutdown() # 关闭rclpy
```

service_client_02

```python
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

class ServiceClient02(Node):
    def __init__(self,name):
        super().__init__(name)
        self.get_logger().info("节点已启动：%s!" % name)

def main(args=None):
    rclpy.init(args=args) # 初始化rclpy
    node = ServiceClient02("service_client_02")  # 新建一个节点
    node.send_request(3,4)
    rclpy.spin(node) # 保持节点运行，检测是否收到退出指令（Ctrl+C）
    rclpy.shutdown() # 关闭rclpy
```

##### 2.服务端实现

API：==create_service(srv_type, srv_name, callback)==

- 参数
- 服务类型
- 服务的名称
- 回调函数

```python
from example_interfaces.srv import AddTwoInts
class ServiceServer02(Node):
    def __init__(self,name):
        super().__init__(name)
        self.get_logger().info("节点已启动：%s!" % name)
        # 创建服务端
        self.add_ints_server_ = self.create_service(AddTwoInts,"add_two_ints_srv", self.handle_add_two_ints) 
	
    def handle_add_two_ints(self,request, response):
        # 回调函数
        self.get_logger().info(f"收到请求，计算{request.a} + {request.b}")
        response.sum = request.a + request.b
        return response
```



##### 3.客户端实现

API：==create_client(srv_type, srv_name)== 

- 参数
- 服务类型
- 服务的名称

```python
from example_interfaces.srv import AddTwoInts

class ServiceClient02(Node):
    def __init__(self,name):
        super().__init__(name)
        self.get_logger().info("节点已启动：%s!" % name)
        # 创建客户端
        self.client_ = self.create_client(AddTwoInts,"add_two_ints_srv") 

    def result_callback_(self, result_future):
        # 回调函数
        response = result_future.result()
        self.get_logger().info(f"收到返回结果：{response.sum}")
```

**发送请求**

```python
def send_request(self, a, b):
    while rclpy.ok() and self.client_.wait_for_service(1)==False:
        self.get_logger().info(f"等待服务端上线....")
    request = AddTwoInts.Request()
    request.a = a
    request.b = b
    self.client_.call_async(request).add_done_callback(self.result_callback_)
```

使用 `call_async` 发送异步请求，使用 `add_done_callback` 添加回调函数。

```python
def main(args=None):
    rclpy.init(args=args) # 初始化rclpy
    node = ServiceClient02("service_client_02")  # 新建一个节点
    # 调用函数发送请求
    node.send_request(3,4)
    rclpy.spin(node) # 保持节点运行，检测是否收到退出指令（Ctrl+C）
    rclpy.shutdown() # 关闭rclpy
```

##### 4.运行测试

客户端节点

```shell
colcon build --packages-select example_service_rclpy
source install/setup.bash
ros2 run example_service_rclpy service_client_02
```

服务器节点

```shell
source install/setup.bash
ros2 run example_service_rclpy service_server_02
```



### 3.4 ROS2接口介绍

##### 1.查看自带的接口

```shell
ros2 interface package 接口包名
```

```shell
# 比如：传感器类的消息包sensor_msgs
ros2 interface package sensor_msgs
sensor_msgs/msg/JointState  #机器人关节数据
sensor_msgs/msg/Temperature #温度数据
sensor_msgs/msg/Imu #加速度传感器
sensor_msgs/msg/Image #图像
sensor_msgs/msg/LaserScan #雷达数据
......

```

##### 2.接口数据类型

基础类型

```
bool
byte
char
float32,float64
int8,uint8
int16,uint16
int32,uint32
int64,uint64
string
```

包装类型

```
uint32 id
string image_name
sensor_msgs/Image
```

##### 3.自定义接口

3种接口文件格式：

```
话题接口格式：xxx.msg
服务接口格式：xxx.srv
动作接口格式：xxx.action
```

举例：

服务接口`MoveRobot.srv`

```c++
# 前进后退的距离
float32 distance
# 当前的位置
float32 pose
```

话题接口，采用基础类型 `RobotStatus.msg`

```c++
uint32 STATUS_MOVEING = 1
uint32 STATUS_STOP = 1
uint32  status
float32 pose
```

话题接口，混合包装类型 `RobotPose.msg`

```c++
uint32 STATUS_MOVEING = 1
uint32 STATUS_STOP = 2
uint32  status
geometry_msgs/Pose pose
```

##### 4.创建接口功能包

```shell
ros2 pkg create example_ros2_interfaces --build-type ament_cmake --dependencies rosidl_default_generators geometry_msgs
# 功能包名：example_ros2_interfaces
# 类型：ament_cmake
# 依赖：rosidl_default_generators (必须)、geometry_msgs (可选)
```

话题接口放到`msg`文件夹下，以`.msg`结尾。服务接口放到`srv`文件夹下，以`srv`结尾。

```
example_ros2_interfaces
├── CMakeLists.txt
├── msg
│   ├── RobotPose.msg
│   └── RobotStatus.msg
├── package.xml
└── srv
    └── MoveRobot.srv
```



**修改** `CMakeLists.txt`

```cmake
find_package(rosidl_default_generators REQUIRED)
find_package(geometry_msgs REQUIRED)
# 添加下面的内容
rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/RobotPose.msg"
  "msg/RobotStatus.msg"
  "srv/MoveRobot.srv"
  DEPENDENCIES geometry_msgs
)
```

**修改**`package.xml`

```xml
  <buildtool_depend>ament_cmake</buildtool_depend>

  <depend>rosidl_default_generators</depend>
  <depend>geometry_msgs</depend>
  
  <member_of_group>rosidl_interface_packages</member_of_group> #添加这一行

  <test_depend>ament_lint_auto</test_depend>
  <test_depend>ament_lint_common</test_depend>
```

编译

```
colcon build --packages-select example_ros2_interfaces
```

**查看接口列表**

```
ros2 interface list
```



## 四、节点通信：参数

### 3.1参数定义

##### 1.定义

- 参数是节点的一个配置值。
- ROS2参数由键值对组成。例如，name: velocity，value: 10.

名字的数据类型：string

值的数据类型：

- bool 和bool[]，布尔类型用来表示开关。
- int64 和int64[]，整型。
- float64 和float64[]，浮点型
- string 和string[]，字符串
- byte[]，字节数组，这个可以用来表示图片，点云数据等信息。

##### 2.常见指令

```shell
运行一个节点
ros2 run turtlesim turtlesim_node
```

**查看节点的参数列表**

```
ros2 param list
```

<img src="./ROS2.assets/image-20210903125400440.png" alt="image-20210903125400440" style="zoom: 80%;" />

**查看一个参数的详细信息**

```shell
ros2 param describe <node_name> <param_name>
# 例如
ros2 param describe /turtlesim background_b
```

<img src="./ROS2.assets/image-20210903150815050.png" alt="image-20210903150815050" style="zoom:80%;" />

**获取参数的值**

```shell
ros2 param get <node_name> <param_name>
# 例如
ros2 param get /turtlesim background_b
```

**设置参数值**

```shell
ros2 param set <node_name> <parameter_name> <value>

ros2 param set /turtlesim background_r 44
ros2 param set /turtlesim background_g 156
ros2 param set /turtlesim background_b 10
```

**保存参数值**

```sh
ros2 param dump <node_name> > file.yaml		# 覆盖原来的yaml文件
ros2 param dump <node_name> >> file.yaml	# 在原来的yaml后面追加内容
# 如
ros2 param dump /turtlesim > turtlesim.yaml
# 查看
cat ./turtlesim.yaml
```

**加载参数值**

```shell
# 运行
ros2 run turtlesim turtlesim_node
# 加载
ros2 param load  /turtlesim ./turtlesim.yaml
```

**启动节点时加载参数快照**

```sh
ros2 run <package_name> <executable_name> --ros-args --params-file <file_name>
ros2 run turtlesim turtlesim_node --ros-args --params-file ./turtlesim.yaml
```



### 3.2参数的RCLCPP实现

##### 1.创建功能包和节点

```shell
mkdir chapt4_ws/
ros2 pkg create example_parameters_rclcpp --build-type ament_cmake --dependencies rclcpp --destination-directory src --node-name parameters_basic 
```

```c++
#include <chrono>
#include "rclcpp/rclcpp.hpp"

class ParametersBasicNode : public rclcpp::Node {
 public:
    ParametersBasicNode(std::string name) : Node(name) {
    RCLCPP_INFO(this->get_logger(), "节点已启动：%s.", name.c_str());
  }
 private:
};
```

##### 2.参数控制函数

==declare_parameter(node_name, init_value)==            

声明和初始化一个参数

- 参数名
- 初始值

```c++
this->declare_parameter("rcl_log_level", 0);     /*声明参数*/
```

==get_parameter(node_name, param)==

通过参数名字获取一个参数

- 参数名
- 存放参数值的变量

```c++
int log_level;
this->get_parameter("rcl_log_level", log_level); /*获取参数*/
```

describe_parameter(name)  通过参数名字获取参数的描述    

set_parameter                设置参数的值

```c++
/*设置日志级别*/
this->get_logger().set_level((rclcpp::Logger::Level)log_level);
```

举例：parameters_basic.cpp

```c++
class ParametersBasicNode : public rclcpp::Node {
 public:
  // 构造函数,有一个参数为节点名称
  explicit ParametersBasicNode(std::string name) : Node(name) {
    RCLCPP_INFO(this->get_logger(), "节点已启动：%s.", name.c_str());
    this->declare_parameter("rcl_log_level", 0);     /*声明参数*/
    this->get_parameter("rcl_log_level", log_level); /*获取参数*/
    /*设置日志级别*/
    this->get_logger().set_level((rclcpp::Logger::Level)log_level);
    using namespace std::literals::chrono_literals;
    timer_ = this->create_wall_timer(
        500ms, std::bind(&ParametersBasicNode::timer_callback, this));
  }

 private:
  int log_level;
  rclcpp::TimerBase::SharedPtr timer_;

  void timer_callback() {
    this->get_parameter("rcl_log_level", log_level); /*获取参数*/
    /*设置日志级别*/
    this->get_logger().set_level((rclcpp::Logger::Level)log_level);
    std::cout<<"======================================================"<<std::endl;
    RCLCPP_DEBUG(this->get_logger(), "我是DEBUG级别的日志，我被打印出来了!");
    RCLCPP_INFO(this->get_logger(), "我是INFO级别的日志，我被打印出来了!");
    RCLCPP_WARN(this->get_logger(), "我是WARN级别的日志，我被打印出来了!");
    RCLCPP_ERROR(this->get_logger(), "我是ERROR级别的日志，我被打印出来了!");
    RCLCPP_FATAL(this->get_logger(), "我是FATAL级别的日志，我被打印出来了!");
  }
};
```

##### 3.编译测试

```
colcon build --packages-select example_parameters_rclcpp
source install/setup.bash
ros2 run example_parameters_rclcpp parameters_basic
```

**运行时指定参数的值** `--ros-args -p`

```sh
ros2 run example_parameters_rclcpp parameters_basic --ros-args -p rcl_log_level:=10
```

<img src="./ROS2.assets/image-20220614020525157.png" alt="image-20220614020525157" style="zoom:67%;" />

**运行时改变参数的值** `ros2 param set`

```sh
#查看参数列表
ros2 param list 
#设置参数级别
ros2 param set /parameters_basic rcl_log_level 10
```

### 3.3参数的RCLPY实现

##### 1.创建功能包和节点

```shell
cd chapt4_ws/
ros2 pkg create example_parameters_rclpy --build-type ament_python --dependencies rclpy --destination-directory src --node-name parameters_basic 
```

```python
import rclpy
from rclpy.node import Node
class ParametersBasicNode(Node):
    """
    创建一个ParametersBasicNode节点，并在初始化时输出一个话
    """
    def __init__(self,name):
        super().__init__(name)
        self.get_logger().info(f"节点已启动：{name}!")
```

##### 2.参数控制函数

```python
# 声明参数
self.declare_parameter('rcl_log_level', 0)		# 参数名，初始值
```

```python
# 获取参数
log_level = self.get_parameter("rcl_log_level").value
```

```python
# 设置参数
self.get_logger().set_level(log_level)
```

举例：

```python
class ParametersBasicNode(Node):
    def __init__(self, name):
        super().__init__(name)
        self.get_logger().info(f"节点已启动：{name}!")
        # 声明参数
        self.declare_parameter('rcl_log_level', 0)
        # 获取参数
        log_level = self.get_parameter("rcl_log_level").value
        # 设置参数
        self.get_logger().set_level(log_level)
        # 定时修改
        self.timer = self.create_timer(0.5, self.timer_callback)

    def timer_callback(self):
        """定时器回调函数"""
        # 获取参数
        log_level = self.get_parameter("rcl_log_level").value
        # 设置参数
        self.get_logger().set_level(log_level)
        print(
            f"========================{log_level}=============================")
        self.get_logger().debug("我是DEBUG级别的日志，我被打印出来了!")
        self.get_logger().info("我是INFO级别的日志，我被打印出来了!")
        self.get_logger().warn("我是WARN级别的日志，我被打印出来了!")
        self.get_logger().error("我是ERROR级别的日志，我被打印出来了!")
        self.get_logger().fatal("我是FATAL级别的日志，我被打印出来了!")
```

##### 3.编译测试

```
colcon build  --packages-select example_parameters_rclpy
source install/setup.bash
ros2 run example_parameters_rclpy parameters_basic
```



## 五、节点通信：动作

### 5.1定义与常见指令

Action是由话题和服务共同构建出来的（一个Action = 三个服务+两个话题） 

**三个服务**分别是：

1. 目标传递服务 (Goal Service)

2. 结果传递服务 (Result Service)

3. 取消执行服务 

**两个话题**：

1. 反馈话题（服务发布，客户端订阅） (Feedback Topic)
2. 状态话题（服务端发布，客户端订阅）

<img src="./ROS2.assets/image-20250515212654868.png" alt="image-20250515212654868" style="zoom: 80%;" />



运行小海龟节点：

```
ros2 run turtlesim turtlesim_node
ros2 run turtlesim turtle_teleop_key
```

```
其中，绝对旋转是通过Action来控制的：
使用方向键移动乌龟。
用G、B、V、C、D、E、R、T键旋转到绝对方向。'F'可以取消旋转。
```

##### 1.action list

列出运行节点的action。

```sh
ros2 action list
ros2 action list -t		# 查看action的类型
```

<img src="./ROS2.assets/image-20250515215359853.png" alt="image-20250515215359853" style="zoom: 80%;" />

获取action接口的信息

```sh
ros2 interface show turtlesim/action/RotateAbsolute 
```

<img src="./ROS2.assets/image-20250515215530496.png" alt="image-20250515215530496" style="zoom:67%;" />

##### 2.action info

查看action信息

```
ros2 action info /turtle1/rotate_absolute 
```

可以看到action客户端和服务端的名字和数量。

<img src="./ROS2.assets/image-20250515215647986.png" alt="image-20250515215647986" style="zoom: 80%;" />

##### 3.action send_goal

发送目标请求到服务端.

```sh
ros2 action send_goal action名 action类型 "{接口: 值}"
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.6}"
```

<img src="./ROS2.assets/image-20250515220032675.png" alt="image-20250515220032675" style="zoom:67%;" />

加上feedback参数，可以看到goal和result之间的反馈。

```sh
ros2 action send_goal /turtle1/rotate_absolute turtlesim/action/RotateAbsolute "{theta: 1.5}" --feedback
```

<img src="./ROS2.assets/image-20250515220143069.png" alt="image-20250515220143069" style="zoom:67%;" />

##### 4.自定义通信接口

**创建功能包**

```sh
cd chapt4_ws/
ros2 pkg create robot_control_interfaces --build-type ament_cmake --destination-directory src --dependencies rosidl_default_generators
```

**创建接口文件**

```sh
mkdir -p src/robot_control_interfaces/action
touch src/robot_control_interfaces/action/MoveRobot.action
```

修改packages.xml

```xml
  <depend>rosidl_default_generators</depend>
  <member_of_group>rosidl_interface_packages</member_of_group>
```

修改CMakeLists.txt

```cmake
find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)
rosidl_generate_interfaces(${PROJECT_NAME}
  "action/MoveRobot.action"
)
```

**编写接口** `MoveRobot.action`

```python
# Goal: 要移动的距离
float32 distance
---
# Result: 最终的位置
float32 pose
---
# Feedback: 中间反馈的位置和状态
float32 pose
uint32 status
uint32 STATUS_MOVEING = 3
uint32 STATUS_STOP = 4

```





通信机制对比：

- 话题，适用于节点间单向的频繁的数据传输，

- 服务，适用于节点间双向的数据传递，

- 参数，用于动态调整节点的设置





## 六、ROS常用工具

### 6.1启动工具-Launch

编写一个类似于脚本的文件来管理节点的启动

##### 1.创建功能包和launch文件

```sh
mkdir -p chapt5_ws/src
cd chapt5_ws
ros2 pkg create robot_startup --build-type ament_cmake --destination-directory src
```

```sh
# 创建launch 目录
mkdir -p src/robot_startup/launch
touch src/robot_startup/launch/example_action.launch.py
```

##### 2.编写launch.py文件

```python
# 导入库
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    """launch内容描述函数，由ros2 launch 扫描调用"""
    action_robot_01 = Node(
        package="example_action_rclcpp",        # 功能包
        executable="action_robot_01"            # 节点名
    )
    action_control_01 = Node(
        package="example_action_rclcpp",
        executable="action_control_01"
    )
    # 创建LaunchDescription对象launch_description,用于描述launch文件
    launch_description = LaunchDescription(
        [action_robot_01, action_control_01])	# 节点
    # 返回让ROS2根据launch描述执行节点
    return launch_description

```

##### 3.修改CMakeList

```cmake
install(DIRECTORY launch
  DESTINATION share/${PROJECT_NAME})
```

如果使用的是 **ament_python** 版的功能包，则需要修改 `setup.py`

```py
from setuptools import setup
from glob import glob	# 导入头文件
import os

setup(
    name=package_name,
    version='0.0.0',
    packages=[package_name],
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
        (os.path.join('share', package_name, 'launch'), glob('launch/*.launch.py')),	# 添加这一行
    ],
)

```



##### 4.编译测试

```
cd chapt5_ws
colcon build
```

```sh
# source 第四章的工作目录，这样才能找到对应的节点
source ../chat4_ws/install/setup.bash
source install/setup.bash
# 启动节点
ros2 launch robot_startup example_action.launch.py
```





## 七、机器人学

### 7.1姿态转换

##### 1.安装 transforms3d

```
pip install transforms3d
```

##### 2.四元数相关转换

2.1 四元数与旋转矩阵互转

```python
import transforms3d as tfs
import numpy as np 
# 四元数转旋转矩阵
tfs.quaternions.quat2mat([1,0,0,0])
# 旋转矩阵转四元数
tfs.quaternions.mat2quat(np.asarray([[1., 0., 0.],[0., 1., 0.],[0., 0., 1.]]))
```

2.2 四元数与轴角互转

```python
# 四元数转旋轴角
tfs.quaternions.quat2axangle([1,0,0,0])
# 轴角转四元数
tfs.quaternions.axangle2quat([1,0,0],0.5)
```

##### 3.欧拉角相关转换

3.1 欧拉角与四元数互转

```python
# 固定轴欧拉角转四元数
tfs.euler.euler2quat(0,0,0,"sxyz")
# 四元数转固定轴欧拉角
tfs.euler.quat2euler([1,0,0,0],"sxyz")
```

3.2 欧拉角与旋转矩阵互转

```python
# 固定轴欧拉角转旋转矩阵
tfs.euler.euler2mat(0,0,0,"sxyz")
# 旋转矩阵转固定轴欧拉角
tfs.euler.mat2euler(np.asarray([[1., 0., 0.],[0., 1., 0.],[0., 0., 1.]]),"sxyz")
```

3.3 欧拉角与轴角互转

```python
# 固定轴欧拉角轴角
tfs.euler.euler2axangle(0,0,0,"sxyz")
# 轴角转固定轴欧拉角
tfs.euler.axangle2euler([1,0,0],0.5,"sxyz")
```

##### 4.轴角相关转换

4.1 轴角与旋转矩阵互转

```python
# 轴角转旋转矩阵
tfs.axangles.axangle2mat([1,0,0],0.5)
# 旋转矩阵转轴角
tfs.axangles.mat2axangle(np.asarray([[1., 0., 0.],[0., 1., 0.],[0., 0., 1.]]))
```

### 7.2齐次矩阵

##### 1.合成齐次矩阵

```python
# 定义旋转矩阵R和平移向量t
R = np.array([[1., 0., 0.],[0., 1., 0.],[0., 0., 1.]])
t = np.array([1,0,1])
```

```python
# 合成齐次矩阵
T = tfs.affines.compose(t,R,[1,1,1])
```

<img src="./ROS2.assets/image-20250528160848509.png" alt="image-20250528160848509" style="zoom:80%;" />

<img src="./ROS2.assets/image-20250528161313346.png" alt="image-20250528161313346" style="zoom:80%;" />

![image-20260327210925073](ROS2.assets/image-20260327210925073.png)

<img src="ROS2.assets/image-20260327211135855.png" alt="image-20260327211135855" style="zoom:80%;" />

$$ _B^AT $$ ：坐标系B相对于坐标系A的变换矩阵

有 $$  _B^AT =  _A^BT ^{-1} $$ 

### 7.3 TF2变换

<img src="./ROS2.assets/image-20250528163932339.png" alt="image-20250528163932339" style="zoom:50%;" />

- 基坐标系 {B} 与相机坐标系 {C} 的变换关系 T_BC
- 相机坐标系 {B} 与工件坐标系 {P} 的变换关系 T_BP
- 基坐标系 {B} 与工件坐标系 {P} 的变换关系 T_BP



##### 1.坐标广播

用tf的坐标广播工具进行广播坐标关系，广播时需要三个数据：

- 父坐标系名称（字符串）
- 子坐标系名称（字符串）
- 父子之间的变换关系（平移关系和旋转关系）

```sh
$ ros2 run tf2_ros static_transform_publisher 
>>A command line utility for manually sending a transform.
Usage: static_transform_publisher x y z qx qy qz qw frame_id child_frame_id 
OR 
Usage: static_transform_publisher x y z yaw pitch roll frame_id child_frame_id 
# 可以使用xyz+四元数，或者xyz+欧拉角的方式进行坐标广播
```

<img src="./ROS2.assets/image-20250528164411958.png" alt="image-20250528164411958" style="zoom:50%;" />

1.发布B到C的位姿

打开1个终端

```sh
# x=0,y=0,z=3, yaw=0 pitch=0 roll=3.14
ros2 run tf2_ros static_transform_publisher 0 0 3 0 0 3.14 B C
```

2.发布C到P的位姿

打开新终端

```sh
ros2 run tf2_ros static_transform_publisher 2 1 2 0 0 0 C P
```

##### 2.监听/获取TF关系

打开新终端

```sh
# 获取坐标系B到P的变换关系
ros2 run tf2_ros tf2_echo B P
```

得到

<img src="./ROS2.assets/image-20250528165233949.png" alt="image-20250528165233949" style="zoom: 80%;" />

##### 3.使用rqt_tf_tree查看变换关系

安装

```
sudo apt install ros-humble-rqt-tf-tree
```

删除原有rqt缓存

```
rm ~/.config/ros.org/rqt_gui.ini
```

启动rqt

```sh
rqt
```

在 Plugins`->`Visualization`->`TF Tree 中查看TF信息

<img src="./ROS2.assets/image-20250528170125831.png" alt="image-20250528170125831" style="zoom:50%;" />



##### 4.可视化坐标变换

运行上一节的示例。打开 rviz2

```sh
$ rviz2
```

“Add" 添加TF2插件

<img src="./ROS2.assets/image-20250528171537605.png" alt="image-20250528171537605" style="zoom:50%;" />

修改 fix_frame，Show Names，Marker Scale

<img src="./ROS2.assets/image-20250528172101307.png" alt="image-20250528172101307" style="zoom: 50%;" />

### 7.4 四元数计算

| `quat_conjugate`                     | $R^T$                | 旋转取反（针对单位四元数） |
| ------------------------------------ | -------------------- | -------------------------- |
| `quat_inv`                           | $R^{-1}$ (即 $R^T$ ) | 逆旋转                     |
| `quat_mul`                           | $R_1R_2$             | 旋转组合（相继旋转）       |
| `quat_apply` / `quat_rotate`         | $Rv$                 | 对向量实施旋转             |
| `quat_apply_inv` / `quat_rotate_inv` | $R^Tv$               | 对向量实施逆旋转           |
| `quat_error_magnitude`               | angle⁡($R_1^TR_2$)    | 两个姿态之间的弧度差       |

##### 1. `quat_conjugate` 

(四元数共轭)

- **计算：** 若 q=[w,x,y,z]*q*=[*w*,*x*,*y*,*z*]，则共轭 $q^∗=[w,−x,−y,−z]$
- **对应旋转矩阵：** **矩阵转置 $R^T$** 。
- **物理意义：** 对于单位四元数，共轭代表了相反方向的旋转。在旋转矩阵中，正交矩阵的转置等于其逆（$R^T = R^{-1}$），同样表示反向旋转。

##### 2. `quat_inv` 

(四元数求逆)

- **计算：** 如果是单位四元数（模长为1），则 $q^{−1}=q^∗$。
- **对应旋转矩阵：** **矩阵求逆 $R^{−1}$ (即 $R^{T}$)**。

##### 3. `quat_mul` 

(四元数乘法)

- **计算：** $q_{result}=q1⊗q2$
- **对应旋转矩阵：** 矩阵乘法 $R1⋅R2$。
- **物理意义：** 旋转的组合（级联）。先进行 q2 旋转，再进行 q1 旋转

##### 4. `quat_apply(quat, v)` 

(应用四元数旋转)

- **计算：** $v′=q⋅v⋅q^{−1}$ (将向量 v 视为实部为0的四元数)。
- **对应旋转矩阵：** **矩阵与向量相乘 $v′=R⋅v$**
- **物理意义：** 将一个点或向量按四元数定义的旋转角度和轴进行旋转，得到在新坐标系下的坐标或旋转后的位置。

##### 5. `quat_apply_inverse(quat, v)` 

(应用四元数逆旋转)

- **计算：** $v′=q^{−1}⋅v⋅q$
- **对应旋转矩阵：** **$v′=R^T⋅v$**
- **物理意义：** 将向量按相反方向旋转。常用于将向量从“世界坐标系”转换回“局部坐标系”（Body Frame）

##### 6. `quat_error_magnitude` 

(四元数误差幅度)

- **计算：** 计算两个四元数 q1*q*1 和 q2*q*2 之间的角距离。
- **对应旋转矩阵：** 旋转矩阵夹角 
- **物理意义：** 衡量两个姿态（Orientation）之间的差异大小。结果是一个标量弧度值，表示从一个姿态旋转到另一个姿态所需旋转的最小角度。



## 八、机器人建模与仿真

### 8.1URDF建模语言的描述：

https://fishros.com/d2lros2/#/humble/chapt8/get_started/1.URDF%E7%BB%9F%E4%B8%80%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%BB%BA%E6%A8%A1%E8%AF%AD%E8%A8%80

### 8.2 rviz2 可视化URDF模型

##### 1.创建功能包和urdf文件

```sh
mkdir -p chat8_ws/src
cd chat8_ws/src
ros2 pkg create fishbot_description --build-type ament_python
```

建立URDF文件夹，创建urdf文件

```sh
cd fishbot_description && mkdir urdf 
touch fishbot_base.urdf
```

编辑`fishbot_base.urdf`

```xml
<?xml version="1.0"?>
<robot name="fishbot">
    
  <!-- base link -->
  <link name="base_link">
      <visual>
      <origin xyz="0 0 0.0" rpy="0 0 0"/>
      <geometry>
        <cylinder length="0.12" radius="0.10"/>
      </geometry>
    </visual>
  </link>
    
  <!-- laser link -->
  <link name="laser_link">
      <visual>
      <origin xyz="0 0 0" rpy="0 0 0"/>
      <geometry>
        <cylinder length="0.02" radius="0.02"/>
      </geometry>
      <material name="black">
          <color rgba="0.0 0.0 0.0 0.8" /> 
      </material>
    </visual>
  </link>
    
  <!-- laser joint -->
    <joint name="laser_joint" type="fixed">
        <parent link="base_link" />
        <child link="laser_link" />
        <origin xyz="0 0 0.075" />
    </joint>

</robot>
```

##### 2.创建launch文件

在目录`src/fishbot_description`下创建`launch`文件夹并在其下新建`display_rviz2.launch.py`文件

```sh
cd ..
mkdir launch && cd launch
touch display_rviz2.launch.py
```

完成后的目录结构：

```
├── fishbot_description
│   ├── __init__.py
├── launch
│   └── display_rviz2.launch.py
├── package.xml
├── setup.cfg
├── setup.py
└── urdf
    └── fishbot_base.urdf
```

需要先安装 `joint_state_publisher_gui` 和 `robot_state_publisher` 两个包

```
sudo apt install ros-$ROS_DISTRO-joint-state-publisher-gui ros-$ROS_DISTRO-robot-state-publisher
```

编写 launch 文件

```python
import os
from launch import LaunchDescription
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node
from launch_ros.substitutions import FindPackageShare


def generate_launch_description():
    package_name = 'fishbot_description'
    urdf_name = "fishbot_base.urdf"

    ld = LaunchDescription()
    pkg_share = FindPackageShare(package=package_name).find(package_name) 
    urdf_model_path = os.path.join(pkg_share, f'urdf/{urdf_name}')

    robot_state_publisher_node = Node(
        package='robot_state_publisher',
        executable='robot_state_publisher',
        arguments=[urdf_model_path]			# 以urdf模型文件的路径为参数
        )

    joint_state_publisher_node = Node(
        package='joint_state_publisher_gui',
        executable='joint_state_publisher_gui',
        name='joint_state_publisher_gui',
        arguments=[urdf_model_path]			# 以urdf模型文件的路径为参数
        )

    rviz2_node = Node(
        package='rviz2',
        executable='rviz2',
        name='rviz2',
        output='screen',
        )

    ld.add_action(robot_state_publisher_node)		# 添加3个节点
    ld.add_action(joint_state_publisher_node)
    ld.add_action(rviz2_node)

    return ld
```

想要可视化模型需要三个节点参与

- `joint_state_publisher_gui` 负责发布机器人关节数据信息，通过`joint_states`话题发布
- `robot_state_publisher_node`负责发布机器人模型信息`robot_description`，并将`joint_states`数据转换tf信息发布
- `rviz2_node`负责显示机器人的信息

<img src="./ROS2.assets/image-20250529111248938.png" alt="image-20250529111248938" style="zoom: 80%;" />

##### 3.修改setup.py

导入头文件

```python
from glob import glob
import os
```

增加`data_files`

```python
package_name = 'fishbot_description'													# 添加
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
        (os.path.join('share', package_name, 'launch'), glob('launch/*.launch.py')),	# 添加
        (os.path.join('share', package_name, 'urdf'), glob('urdf/**')),					# 添加
    ],
```

##### 4.编译测试

```
cd chat8_ws
colcon build
```

```
source install/setup.bash
ros2 launch fishbot_description display_rviz2.launch.py
```

添加robotmodel模块，分别选择link名称如下，即可看到机器人的模型显示

<img src="./ROS2.assets/image-20220113104129248.png" alt="image-20220113104129248" style="zoom:67%;" />



## 九、SLAM建图

### 前期准备：环境与依赖安装

请打开终端，执行以下命令安装 Gazebo 仿真器、TurtleBot3 功能包、SLAM 工具箱以及 Navigation2（导航）相关的依赖：

```bash
sudo apt update
sudo apt install ros-humble-navigation2 ros-humble-nav2-bringup \
                 ros-humble-turtlebot3-gazebo \
                 ros-humble-turtlebot3-teleop \
                 ros-humble-slam-toolbox -y
```

配置环境变量

TurtleBot3 有多种型号（如 `burger`, `waffle`, `waffle_pi`）。我们需要在环境变量中指定使用哪一个。我们这里选择带有激光雷达和相机的 `waffle` 型号。

为了避免每次开终端都要重新配置，建议直接写入 `~/.bashrc`：

```bash
echo 'export TURTLEBOT3_MODEL=waffle' >> ~/.bashrc
source ~/.bashrc
```

------

### 1.启动 Gazebo 仿真环境

首先，我们需要在 Gazebo 中加载一个包含障碍物的虚拟世界，并将机器人放入其中。

打开**终端 1**，运行以下命令：

```bash
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

- **效果**：Gazebo 窗口会打开，你会看到一个环形多障碍物的房间，中心停放着一台 TurtleBot3 (Waffle) 机器人。

------

### 2.启动 SLAM 建图节点

接下来，我们需要启动建图算法。`slam_toolbox` 是目前 ROS 2 中最稳定、性能最好的 2D 激光 SLAM 算法之一。

打开**终端 2**，运行以下命令：

```bash
ros2 launch slam_toolbox online_async_launch.py use_sim_time:=True
```

- **核心参数解析**：`use_sim_time:=True` 非常关键！它告诉 SLAM 节点使用仿真器（Gazebo）发布的时间戳，而不是你电脑的真实系统时间。如果不加这个参数，算法将无法同步数据，导致建图失败。

------

### 3.启动 RViz2 进行可视化

虽然建图算法已经运行，但我们需要一个界面来直观地观察地图是如何被构建的。

打开**终端 3**，运行以下命令：

```
ros2 run rviz2 rviz2
```

此时 RViz2 是一个空白界面，你需要手动添加显示项：

1. **设置 Fixed Frame**：在左侧面板最上方，将 `Fixed Frame` 从 `map` 改为 `odom`（或者保持 `map`，取决于 TF 树是否建立完成）。
2. **添加地图显示（Map）**：
   - 点击左下角的 `Add` 按钮。
   - 在弹出的列表中选择 `Map` 选项。
   - 展开左侧的 `Map` 属性栏，将 `Topic` 更改为 `/map`。此时你应该能看到生成的灰色栅格地图。
3. **添加激光雷达数据（LaserScan）**：
   - 点击 `Add`。
   - 选择 `LaserScan`。
   - 将 `Topic` 设为 `/scan`。
   - 将 `Size` 稍微调大（如 0.05），方便看清激光红点。
4. **添加机器人模型（RobotModel）**：
   - 点击 `Add`，选择 `RobotModel`。即可在地图中心看到机器人的三维模型。

------

### 4.键盘控制机器人移动建图

现在一切准备就绪，我们需要控制机器人四处走动，让激光雷达扫描未知的区域以扩展地图。

打开**终端 4**，运行键盘控制节点：

```
ros2 run turtlebot3_teleop teleop_keyboard
```

- **控制方式**：
  - **w** / **x**：增加/减小线速度（前进/后退）。
  - **a** / **d**：增加/减小角速度（左转/右转）。
  - **s**：紧急停止。
- **操作建议**：在仿真环境中移动机器人时**速度要慢**。转弯过快会导致激光雷达数据匹配失败（即地图“漂移”或重叠）。

请看着 RViz2 界面，控制机器人缓慢在 Gazebo 的房间里走完一整圈。你会发现未探测的黑色区域逐渐变成已知无障碍的白色区域，墙壁（黑色线条）也会逐渐闭合。

<img src="ROS2.assets/image-20260613164033878.png" alt="image-20260613164033878" style="zoom: 67%;" />

------

### 5.保存地图

当你在 RViz 中看到一幅完整且闭合的地图后，需要将其保存到本地，以便后续用于自主导航（Navigation2）。

打开**终端 5**（控制机器人的终端可以先用 `Ctrl + C` 退出），运行保存命令：

```
ros2 run nav2_map_server map_saver_cli -f ~/my_map
```

- **执行结果**：系统会在你的家目录（`~`）下生成两个文件：
  1. `my_map.pgm`：栅格地图的图片文件。
  2. `my_map.yaml`：地图的元数据配置文件（描述了地图的分辨率、原点位置等信息）。

### 6.加载地图导航

终端 1：启动仿真环境 (提供机器人和物理世界)

```
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

- **作用**：建立物理仿真，发布 `/odom` -> `/base_link` 的坐标变换。

终端 2：启动导航与定位 (加载地图 + 启动 AMCL 定位)

这里我们要使用 `bringup_launch.py`，它会同时启动 `map_server`（加载地图）和 `amcl`（定位服务）。

```
ros2 launch nav2_bringup bringup_launch.py map:=/home/你的用户名/my_map.yaml use_sim_time:=True
```

终端 3：启动专为导航配置的 RViz2

Nav2 官方提供了一个配置好的 RViz 界面，能自动添加地图、雷达和机器人模型。

```
ros2 launch nav2_bringup rviz_launch.py
```

1. 在 RViz2 顶部的工具栏中，找到 **"2D Pose Estimate"** 按钮（通常是一个绿色的箭头图标）。
2. 点击该按钮，然后看准 Gazebo 中机器人的实际位置和朝向。
3. 在 RViz2 的主视窗中，**点击并拖动**鼠标，画出一个绿色箭头，代表机器人在地图中的初始位置和朝向。

![image-20260613171757767](ROS2.assets/image-20260613171757767.png)
