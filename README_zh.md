# 【开发板名称】   贝启 AI Mini PC开发板

**简介**

在数字展示与沉浸式体验的时代，每个空间都需要一颗智慧的“大脑”。BQAIMiNi PC正是为此而生--它将专业级算力、多屏控制与灵活扩展融为一体，以迷你尺寸重新定义视觉计算的可能性。BQAI Mini PC 采用CP8180 SoC，基于UEFI标准固件可运行 Debian、Ubuntu、OpenHarmony、Deepin、OpenEuler操作系统,45TOPS综合算力，支持HDMIIN(4K@60Hz)输入、4xHDMI OUT (4K@60Hz)输出，可实现多屏信息拼接展示。板载PClex16插槽可扩展显卡或AI加速卡，满足复杂视觉计算需求。适用于数字李生、元宇宙、文旅、博物馆、宴会厅、展览展厅。

   贝启 AI Mini PC开发板外观图如图1所示：

![   贝启 AI Mini PC开发板外观图](picture/screen.png)


​图1：   贝启 AI Mini PC开发板外观图

**一、开发板详情**

**1、   贝启AI Mini PC开发板接口示意图**

![贝启AI Mini PC开发板接口说明](picture/front.png)


​图2：   贝启 AI Mini PC开发板接口示意图
                                                                     

**二、开发板规格**

![贝启AI Mini PC开发板技术规格](picture/technical.png)


​图3：贝启AI Mini PC开发板核心规格如图所示


							
**三、开发板应用场景**
![贝启AI Mini PC开发板技术应用场景](picture/application_1.png)
![贝启AI Mini PC开发板技术应用场景](picture/application_2.png)
![贝启AI Mini PC开发板技术应用场景](picture/application_3.png)
![贝启AI Mini PC开发板技术多系统支持](picture/multi-system.png)




**四、搭建开发环境**

**安装依赖工具**

安装命令如下：

```
apt update
apt install -y git curl sudo wget python3-pip python-is-python3 \
             lsb-release p7zip-full p7zip-rar bison build-essential
```

**获取标准系统源码**

**前提条件**

1）注册github账号

2）配置 Git 用户信息

```
git config --global user.name "your_account_name"

git config --global user.email "your_email@example.com"
```

3）安装repo工具，可以执行如下命令。

```
curl https://storage.googleapis.com/git-repo-downloads/repo -o repo
chmod +x repo
mv ./repo /usr/bin/
//注意：repo 工具依赖 python3，上述步骤已安装 python-is-python3 确保 python 命令可用。
```

**代码下载与工作空间设置**


1） 创建并初始化工作空间

```
mkdir workspace
cd workspace
repo init -u git@github.com:bearkey-cix-linux/manifest.git -b 25q4_bq8180_release
```

2） 同步代码

```
repo sync -c
```

**编译环境准备**

加载环境变量

```
source ./build-scripts/envtool.sh
```
**初始化环境**

```
export USER=root
newer_env
```
**下载编译资源**

```
source ./build-scripts/envtool.sh
updateres
//资源包体积较大，下载时间较长属正常现象
//如果执行过程中报错提示"资源不完整"或解压失败，请重复执行该命令，直到成功为止
```
**五、编译调试**

**1、编译**

1） 进入源码根目录，执行如下命令进行版本编译。

```
source ./build-scripts/envtool.sh

# 注意：该命令在 Docker 容器编译环境中使用；
export USER=root 

build all 
```
开始编译

2） 编译产物

编译成功后，生成的镜像文件位于
```
./output/cix_evb/images/
```

3） 编译源码完成，请进行镜像烧录。

**2、固件包制作**
进入到镜像生成路径使用zstd压缩文件

```
cd output/cix_evb/images/

zstd linux-fs.sdcard -o linux-fs.sdcard.zst
```






