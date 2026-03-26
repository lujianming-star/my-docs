# mujoco

## 一、MJCF

### 1、常用快捷键

启动

编译和release版本的simulate程序都在bin路径下面
python版本可使用 `python -m mujoco.viewer` 启动

常用操作

* 双击选中的物体并高亮
* 双击选中物体后，按住ctrl+左键是调整姿态
* 双击选中物体后，按住ctrl+右键是在双击选中的位置施加一个力
* +和-是仿真世界时间流逝速度
* ctrl+A相机视角回正

快捷键

| key       | function               |
| --------- | ---------------------- |
| F1        | help                   |
| F2        | info                   |
| F4        | sensors                |
| F5        | 全屏                   |
| F6        | 切换可视化坐标系       |
| F7        | 实体名字标签           |
| TAB       | 隐藏左侧工具栏         |
| Backspace | 重置世界               |
| Q         | Camera可视化           |
| T         | 几何体透明化           |
| U         | 驱动器方向可视化       |
| D         | 只显示body             |
| F         | 接触力大小及方向可视化 |
| J         | 关节方向可视化         |
| C         | 接触点可视化           |
| V         | 肌腱可视化             |
| M         | 质心可视化             |

### 2、visual world参数

#### 世界根节点

```xml
<mujoco model="模型名称">
    ....
</mujoco>
```

#### compiler节点

```xml
<compiler angle="radian/degree" autolimits="true" meshdir="网格文件夹路径" texturedir="纹理文件夹路径" assetdir="asset路径" >
```

-  `angle` 定义角度单位
- `autolimits` 受力限制，设置为 true时，“forcelimited”、“ctrllimited” 和 “actlimited”都会默认开启
- 

#### option节点

```xml
<option timestep="0.002" gravity="0 0 -9.81" integrator="implicitfast"/>
```

* timestep：仿真步长
* gravity 重力加速度
* integrator= [Euler / RK4 / implicit / implicitfast ] 积分器，默认欧拉，用于仿真世界每步就求解计算，各个优势见下图
* iterations="100" 约束求解器最大迭代次数,按需配置。

![image-20260226224943940](./mujoco指南.assets/image-20260226224943940.png)

#### visual节点

```xml
<visual>
    <global realtime="1"/>
    <quality shadowsize="16384" numslices="28" offsamples="4" />
    <headlight diffuse="1 1 1" specular="0.5 0.5 0.5" active="1" />
    <rgba fog="0 1 0 1" haze="1 0 0 1"/>
</visual>
```

* global: realtime仿真速度比例，在simulate中可以使用，大于1的按1计算
* quality: 画面质量
* headlight：和simulate中自由相机相同方向的光源
* map：鼠标影响操作
* scale：渲染缩放
* rgba: fog 迷雾颜色；haze 地平线颜色

#### 资源配置

基本天空盒场景

```xml
    <!-- 场景资产 -->
    <asset>
        <texture type="skybox" builtin="flat" rgb1="0 0 0" rgb2="0 0 0" width="512" height="3072"/>
        <texture type="2d" name="groundplane" builtin="checker" mark="edge" rgb1="0.2 0.3 0.4" rgb2="0.1 0.2 0.3" markrgb="0.8 0.8 0.8" width="300" height="300"/>
        <material name="groundplane" texture="groundplane" texuniform="true" texrepeat="5 5" reflectance="0.2"/>
    </asset>
```

### 3、worldbody属性

<img src="./mujoco指南.assets/image-20260226233622783.png" alt="image-20260226233622783" style="zoom:50%;" />

```xml
        <body name="base" pos="0 0 0" quat="1 0 0 0">
            <geom type="cylinder" mass="100" size="0.05 0.5" rgba=".2 .2 .2 1" />
            <body name="pointer" pos="0 0 0.51" quat="1 0 0 0">
                <joint type="hinge" name="pivot" pos="0 0 0" axis="0 0 1" damping="0" frictionloss="0" stiffness="0" />
                <geom type="capsule" mass="0.01" fromto="0 0 0 0.2 0 0" size="0.01" rgba="0.8 0.2 0.2 0.5" />
                <site name="imu" pos="0.05 0 0.02" size="0.02" rgba="0 0 1 .5"/>
                <!-- 将相机绑定在body上 -->
                <camera name="this_camera" mode="fixed" pos="0.4 0 0.1" euler="0 1.2 1.57" principalpixel="50 50" focalpixel="1080 1920" sensorsize="4 4" resolution="1280 1080"/>
            </body>
        </body>
```



#### body

此元素用于通过嵌套构建运动学树。

- name：物体名称
- pos：3D位置
- quat, axisangle, xyaxes, zaxis, euler：物体姿态

#### **inertial**

此元素指定物体的质量和惯性属性

- pos：惯性框架的位置
- quat, axisangle, xyaxes, zaxis, euler：惯性框架的方向
- mass：物体质量，单位kg
- diaginertia：对角惯性矩阵

#### geom

* type="[plane / hfield / sphere / capsule / ellipsoid / cylinder / box / mesh / sdf]
* class: 用于设置未指定属性的默认类。
* size="0 0 0"（三个参数根据type选择填写）
* pos="0 0 0"（位置）
* contype: int, “1” 接触对掩码
* conaffinity: int, “1” 接触过滤掩码
  * contype=0 conaffinity=0时代表不参与碰撞
* condim="[1 / 3 / 4 / 6]"（见下表）
* group: int, “0” 指定 geom 所属的整数组，用来设置启用或禁用整个 geom 组的渲染。默认情况下，组 0、1 和 2 是可见的，而所有其他组都是不可见的
* priority="0"（碰撞优先级）
* material="xxx"（材质名）
* rgba="0 0 0 0"（几何体颜色，比材质省资源）
* friction="1 0.005 0.0001"（滑动摩擦，扭转摩擦，滚动摩擦系数）
  * **动摩擦系数（friction[0]）**：`0.5 ~ 2.0`
    一般推荐 `1.0` 左右，太小容易滑落，太大可能导致数值不稳定或动作不自然。
  * **扭转摩擦系数（friction[1]）**：`0.001 ~ 0.01`
  * **滚动摩擦系数（friction[2]）**：`0.0001 ~ 0.01`

* mass（质量，单位kg，它和密度只能有一个），density="0"（密度，单位kg/m³）
* shellinertia=[true / false]（开了就是质量集中在边缘，关了就是均匀密度）
* solref, solimp 用于接触仿真的约束求解器参数
* quat, axisangle, xyaxes, zaxis, euler ：geom的姿态

| type      | size参数量 | 描述                                                         |
| --------- | ---------- | ------------------------------------------------------------ |
| plane     | 3          | X 半长;Y半长;渲染时网格线间距。如果 X half-size或 Y half-size 为 0，则平面在尺寸为 0 的维度中呈现为无限 |
| hfield    | 0          | 将忽略几何大小，并改用高度字段大小                           |
| sphere    | 1          | 球体的半径                                                   |
| capsule   | 1 or 2     | 胶囊两侧半球半径;不使用 fromto 时cylinder部分的半长          |
| ellipsoid | 3          | X半径;Y 半径;Z 半径                                          |
| cylinder  | 1 or 2     | 圆柱体半径;不使用 fromto 时的半长                            |
| box       | 3          | X半长;Y半长;Z半长                                            |
| mesh      | 0          | 将忽略几何尺寸，改用网格尺寸                                 |

| condim | Description                                                  |
| ------ | ------------------------------------------------------------ |
| 1      | 无摩擦接触                                                   |
| 3      | 有规律的摩擦接触，在切线平面上有相反的滑移                   |
| 4      | 摩擦接触，切线平面的反向滑移和围绕接触法线的旋转。这是 可用于对软接触进行建模（与接触穿透无关） |
| 6      | 摩擦接触、切线平面内的反滑移、围绕接触法线旋转和旋转 围绕切线平面的两个轴。后一种摩擦效应有助于预防 无限滚动的对象 |

1. `solref="0.001 1"` (Solver Reference)

`solref` 定义了约束响应的**动力学特性**，通常包含两个值：`[timeconst, dampratio]`。

- 第一个值 `timeconst` (时间常数, 0.001)
  - 它代表了约束恢复（消除穿透）的速度。
  - 数值越小，约束越“硬”，系统会尝试在极短的时间内纠正穿透。
  - **0.001** 是一个非常小的值（1毫秒），意味着这个物体非常硬，一旦发生碰撞，引擎会强制要求它立刻分开，几乎不允许穿透。
- 第二个值 `dampratio` (阻尼比, 1)
  - 控制震荡。
  - **1** 代表**临界阻尼（Critically Damped）**。这意味着物体碰撞后会平稳地停止，不会像弹簧一样反复抖动或弹跳。
  - 如果小于 1，物体会发生震荡；如果大于 1，则恢复过程会变得非常缓慢（过阻尼）。

2. `solimp="0.998 0.998 0.001"` (Solver Impedance)

`solimp` 定义了约束的**阻抗（Impedance）**，即刚度随穿透深度变化的曲线。通常格式为 `[dmin, dmax, width, mid, power]`（常用前三个）。

- 前两个值 `dmin` 和 `dmax` (0.998 0.998)
  - 它们定义了阻抗的范围（0 到 1 之间）。
  - **0.998** 意味着该约束拥有 **99.8% 的最大刚度**。
  - 由于 `dmin` 和 `dmax` 相等且非常接近 1，这意味着这个约束在任何情况下都是**几乎全硬的**，不随穿透深度变化。
- 第三个值 `width` (0.001)
  - 定义了从“软”到“硬”过渡的区域宽度。
  - 由于你的 `dmin` 和 `dmax` 已经几乎相等，这个 `width` 的影响变得微乎其微。

默认值 `solref="0.02 1"，solimp="0.9 0.95 0.001"`



#### site

简易版geom，不作为碰撞体积和质量计算，只能使用简易几何体，适用于在某些小部位**安装传感器**或者**小结构渲染**等，其属性和geom非常相近

#### joint

此元素创建一个关节。如运动学树中所述，关节在其定义的物体与该物体的父物体之间创建运动自由度。如果没有定义关节，则该物体被焊接到其父物体上。

* name
* tpye="[free / ball / slide / hinge]" 自由关节；球形关节；滑轨；旋转关节
* pos="0 0 0" 关节在body的位置
* axis="0 0 1" 指定铰链关节的旋转轴，只有slide和hinge有用
* stiffness="0"  关节刚度，数值正让关节具有弹性
* range="0 0" 关节限制
* limited="auto" 此属性指定关节是否有限制
* damping="0" 阻尼
* frictionloss="0" 关节摩擦损失
* armature="0" 与关节运动相关的附加惯性，正的 armature 能显著提高仿真稳定性
* ref 角度偏置

```xml
<joint type="hinge" name="pivot" pos="0 0 0" axis="0 0 1" damping="0.5" frictionloss="0.01" armature="0.01" />
```



#### camera

此元素创建一个摄像头

- name
- class
- pos = “0 0 0”  :  位置
- quat, axisangle, xyaxes, zaxis, euler： 方向
- mode: [fixed, track, trackcom, targetbody, targetbodycom], “fixed”
  - **`track`**: 摄像头与目标保持相对距离，跟随目标移动，但不随目标旋转。
  - **`trackcom`**: 跟随目标的质心（Center of Mass）。
  - **`targetbody`**: 摄像头位置固定，但镜头方向始终指向目标物体。
- target:  当摄像头模式为“targetbody”或“targetbodycom”时，此属性变为必需。它指定摄像头应瞄准哪个物体。
- fovy = “45”  摄像头的垂直视场。
- resolution=“1 1”:  摄像头的分辨率，单位为像素
- focal=“0 0”： 摄像头的焦距，单位为像素
- focalpixel=“0 0”:  摄像头的焦距，单位为像素
- principal=“0 0”: 摄像头主点相对于摄像头中心的偏移，单位为长度
- principalpixel="0 0" :  摄像头主点相对于摄像头中心的偏移，单位为像素
- sensorsize = “0 0” :  摄像头传感器的尺寸，单位为长度。

放置camera的不同方式：

1. 固定摄像头 (Fixed Camera)

这种摄像头固定在世界坐标系（`worldbody`）中，位置和角度在仿真过程中保持不变。常用于全局视野或监控某个特定区域。

```xml
<worldbody>
    <!-- pos: 坐标, euler: 欧拉角 (度), fovy: 垂直视角范围 -->
    <camera name="top_view" pos="0 0 2" euler="0 0 0" fovy="45"/>
    <camera name="side_view" pos="2 -2 1" euler="60 0 90"/>
</worldbody>
```

------

2. 随动摄像头 (Body-Attached Camera)

将摄像头定义在某个 `body` 内部。它会随着该物体的移动和旋转而移动，就像是在机器人头上或手上绑了一个摄像头。

```xml
<body name="robot_head" pos="0 0 0.5">
    <joint type="hinge" name="head_joint"/>
    <geom type="sphere" size="0.1"/>
    
    <!-- 摄像头会随着 robot_head 的旋转而旋转 -->
    <camera name="eye_view" pos="0.1 0 0" euler="0 90 0"/>
</body>
```

------

3. 追踪摄像头 (Tracking Camera)

这种摄像头可以自动“盯着”某个物体看，或者跟随物体的位移。这是通过 `mode` 属性实现的。

```xml
<worldbody>
    <body name="target_box" pos="1 1 0">
        <freejoint/>
        <geom type="box" size="0.1 0.1 0.1" rgba="1 0 0 1"/>
    </body>

    <!-- 始终盯着 target_box 看的摄像头 -->
    <camera name="look_at_box" pos="3 3 2" mode="targetbody" target="target_box"/>
</worldbody>
```

根据相机的焦距 f 和传感器的尺寸 h 计算视场角 fovy

<img src="./mujoco指南.assets/image-20260227225138241.png" alt="image-20260227225138241" style="zoom:67%;" />

### 4、actuator

<img src="./mujoco指南.assets/image-20260227115046028.png" alt="image-20260227115046028" style="zoom:50%;" />

#### general

general驱动器类似编程语言中的父对象，后面很多驱动器继承该驱动器的属性，建模的时候不要使用该驱动器。

- name
- class
- ctrllimited=[false/true/auto] 控制限制，指对驱动器输入值限制，默认 auto
- ctrlrange="0 0" 控制范围
- forcelimited=[false / true / auto]  驱动器输出力限制
- forcerange="0 0"  力范围
- actlimited=[false / true / auto]  驱动器活动范围限制
- actrange="0 0"  活动范围
- gear: “1 0 0 0 0 0”  对力进行缩放，第一个参数有效
- joint：将驱动器对应到具体的关节上
- tendon="string"  肌腱，抽象控制器组合，比如双轮同时控制，多个控制器合成一控制输入

#### motor

扭矩控制器，和电机差不多。此元素没有自定义属性。它只有通用属性，即

- name, class, group, ctrllimited, forcelimited, ctrlrange, forcerange, gear, joint, tendon

此控制器需要自己在代码中设计PID控制器来控制

#### position

此元素创建一个带有可选一阶滤波器的位置伺服。

- kp=" 0 "（反馈增益，比例，相当于输入 kp）
- kv=" 0 "  阻尼，使用这个建议 option中积分器改成 implicitfast 或者 implicit
- dampratio=" 0 "  阻尼比，加了阻尼才能加这个，计算方式为 2 √(kp*m)，值为 1 对应于临界阻尼振荡器，该振荡器通常会产生理想的行为。小于或大于 1 的值分别对应于欠阻尼和过阻尼振荡。小于或大于 1 的值分别对应于欠阻尼和过阻尼振荡。
- timeconst=" 0 "  大于 0 为一阶滤波器时间常数，等于 0 不使用滤波器）。
- inheritrange=" 0 "  等于1时自动将执行器的ctrlrange设置为与传动目标joint的range匹配。

```xml
<actuator>
  <!-- gear="1" 表示输入的 ctrl 值 1.0 就等于 1Nm 的力矩 -->
  <motor name="m_shoulder_pan" joint="shoulder_pan" gear="1" ctrlrange="-10 10"/>
  <position name="m_wrist_1" joint="wrist_1" kp="100" ctrlrange="-3.14 3.14" forcerange="-10 10"/>
  
</actuator>
```



### 5、default

为其他的元素定义默认属性

```xml
    <default>
        <default class="collision_box">             <!-- 定义一个通用属性 -->
            <geom type="box" size="0.1 0.1 0.1" contype="1" conaffinity="1" material="y2c" />
        </default>
        <default class="visual_box">
            <geom type="box" size="0.1 0.1 0.1" contype="0" conaffinity="0" material="r2b" />
        </default>
        <default class="collision">
            <geom contype="1" conaffinity="1" material="y2c" />
        </default>
        <default class="visual">
            <geom contype="0" conaffinity="0" material="r2b" />
        </default>
        <!-- 为所有的joint属性添加一个通用属性 -->
        <joint damping="0.001" armature="0.01" frictionloss="0.1" />
    </default>
```

