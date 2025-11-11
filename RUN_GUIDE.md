# Era-BMPC 运行指南

本文档提供了 Era-BMPC 项目的详细运行指南，包括环境准备、编译步骤和运行示例。

## 项目概述

Era-BMPC 是一个基于分支模型预测控制（Branch MPC）的自动驾驶车辆运动规划系统，实现了论文《An Efficient Risk-aware Branch MPC for Automated Driving that is Robust to Uncertain Vehicle Behaviors》中的算法。

## 系统要求

- Ubuntu 18.04/20.04
- ROS Melodic/Noetic
- Eigen3
- OpenMP
- C++17 编译器

## 环境准备

### 1. 安装 ROS

如果您尚未安装 ROS，请根据您的 Ubuntu 版本安装对应的 ROS 发行版：

**Ubuntu 18.04 (ROS Melodic):**
```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
sudo apt update
sudo apt install ros-melodic-desktop-full
```

**Ubuntu 20.04 (ROS Noetic):**
```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
sudo apt update
sudo apt install ros-noetic-desktop-full
```

### 2. 安装依赖

```bash
sudo apt install python3-catkin-tools
sudo apt install libeigen3-dev
sudo apt install libomp-dev
```

### 3. 初始化 ROS 环境

```bash
echo "source /opt/ros/$ROS_DISTRO/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

## 编译项目

### 1. 创建 Catkin 工作空间

```bash
cd ~
mkdir -p catkin_ws/src
cd catkin_ws/
```

### 2. 克隆项目

```bash
cd src/
git clone <repository-url> Era-BMPC
```

或者如果您已经下载了项目代码：

```bash
cp -r /path/to/Era-BMPC .
```

### 3. 编译项目

```bash
cd ~/catkin_ws
catkin_make
```

或者使用 catkin build：

```bash
catkin build
```

### 4. 设置工作空间环境

```bash
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/bashrc
```

## 运行项目

### 重要提示

**必须按照以下顺序运行节点：**

1. 首先启动 `cilqr_tree_node`（运动规划器）
2. 然后启动 `simple_simulation`（仿真环境）

这是因为仿真节点需要连接到运动规划器提供的服务。

### 1. 启动运动规划器

```bash
source ~/catkin_ws/devel/setup.bash
roslaunch cilqr_tree cilqr_tree_node.launch
```

该节点会启动运动规划器服务，等待仿真节点的请求。

### 2. 启动仿真环境

在新的终端中运行：

```bash
source ~/catkin_ws/devel/setup.bash
```

#### 运行高速公路场景

```bash
roslaunch simple_simulation simulation.launch scenario:=highway
```

#### 运行交叉路口场景

```bash
roslaunch simple_simulation simulation.launch scenario:=intersection
```

## 可视化

项目会自动启动 RViz 进行可视化。您也可以手动启动 RViz：

```bash
rviz -d ~/catkin_ws/src/Era-BMPC/simple_simulation/rviz/intersection.rviz
```

## 配置文件说明

### 运动规划器配置

- `cilqr_tree/config/cilqr_tree.yaml`: 运动规划器的参数配置，包括优化参数、权重等

### 仿真配置

- `simple_simulation/config/sim_config.yaml`: 仿真基本配置
- `simple_simulation/config/highway.yaml`: 高速公路场景配置
- `simple_simulation/config/intersection.yaml`: 交叉路口场景配置
- `simple_simulation/config/behavior_planner.yaml`: 行为规划器配置

## 故障排除

### 1. 编译错误

如果遇到编译错误，请检查：

- 是否安装了所有依赖项
- 是否正确设置了 ROS 环境
- 是否使用了 C++17 兼容的编译器

### 2. 运行时错误

如果节点启动失败：

- 确保按照正确顺序启动节点（先运动规划器，后仿真）
- 检查 ROS Master 是否正在运行：`roscore`
- 检查节点是否正确编译：`rospack find cilqr_tree`

### 3. 服务连接失败

如果仿真节点无法连接到运动规划器服务：

- 确保运动规划器节点已经成功启动
- 检查服务是否可用：`rosservice list | grep motion_planner`
- 查看节点日志以获取详细错误信息

## 参数调整

您可以通过修改配置文件来调整系统行为：

### 运动规划器参数

在 `cilqr_tree.yaml` 中：

- `alpha`: 风险感知参数
- `num_branch`: 分支数量
- `N`: 预测步长
- `MAX_ITER`: 最大迭代次数
- `weight_state`, `weight_input`: 成本函数权重

### 仿真参数

在场景配置文件中：

- 车辆初始状态
- 场景几何形状
- 周围车辆行为

## 性能优化

- 确保 OpenMP 已正确安装和启用
- 调整 `cilqr_tree.yaml` 中的 `MAX_ITER` 和 `MAX_OUTER_ITER` 参数
- 根据硬件性能调整并行线程数

## 常见问题

### Q: 仿真运行缓慢怎么办？

A: 可以尝试减少预测步长 `N` 或降低仿真频率。

### Q: 如何添加新场景？

A: 参考 `highway.yaml` 和 `intersection.yaml` 创建新的配置文件。

### Q: 如何调整车辆参数？

A: 修改场景配置文件中的 `vehicle_sizes` 和 `multi_vehicle_states`。

## 联系方式

如有问题，请通过以下方式联系：

- 提交 Issue 到项目仓库
- 发送邮件至项目维护者

---

**注意**: 本项目仅用于研究和教育目的。