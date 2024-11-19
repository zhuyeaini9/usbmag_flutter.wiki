## 介绍：
USB磁强计是用于测量探针尖端附近磁场强度的产品，[产品介绍](https://www.dowaytech.com/sensor/usb_magnetometer.html)

本软件是该产品的配套简化版GUI软件。
## 下载：
https://github.com/zhuyeaini9/usbmag_flutter/releases
## 从源码构建：
源码使用flutter编写，支持跨平台Windows/Linux/MacOS/Android，下面以Windows平台作为例子，其他平台类似。
树莓派(Raspberry Pi)安装Flutter可以参考：[https://snapcraft.io/install/flutter/raspbian](https://snapcraft.io/install/flutter/raspbian)
1. 下载Flutter SDK，添加flutter到环境变量，具体参考 [https://docs.flutter.dev/get-started/install](https://docs.flutter.dev/get-started/install)
2. 下载本仓库源代码，假设放在目录c:/code/下面：

    ![image](https://github.com/user-attachments/assets/3663f708-a29f-4282-83b8-390a649ed91a)

3. 配置VSCode作为flutter代码编辑器，具体可参考[VSCode](https://docs.flutter.dev/get-started/install/windows/desktop#configure-a-text-editor-or-ide)
4. 使用VSCode打开目录C:\Code\usbmag_flutter\usbmag_app

    ![image](https://github.com/user-attachments/assets/06462194-256e-4041-ab69-ff351e65f208)

5. 在VSCode终端中，输入 flutter run -d windows 构建和运行程序。

    ![image](https://github.com/user-attachments/assets/f7dfe116-b902-4c70-9852-f6f72db50c5c)

6. 主界面大概如下：
        
    ![image](https://github.com/user-attachments/assets/7a3ec5f2-33fc-42af-9891-864591cde8d9)

## 修改源码：
### UI界面
UI分为四个部分：
1. 主面板
2. 校准
3. 命令
4. 配置

代码在**C:\Code\usbmag_flutter\usbmag_common\lib\usbmag_common.dart**中。

#### 主面板：
在**getMainPanel**函数中，构建主面板UI，可以在这里修改主面板的UI
![image](https://github.com/user-attachments/assets/d4ed76a7-c791-457a-9f11-ca7f803a65c5)

#### 校准：
在**getCalibratePanel**函数中，构建校准UI，可以在这里修改校准的UI
![image](https://github.com/user-attachments/assets/536a3e95-0a53-40b7-9c41-4229f4b9ace0)

#### 命令：
在**getCmdPanel**函数中，构建命令UI，可以在这里修改命令的UI
![image](https://github.com/user-attachments/assets/c9d453b2-68dd-464c-aa26-1423258918d4)

#### 配置：
在**getConfigPanel**函数中，构建配置UI，可以在这里修改配置的UI
![image](https://github.com/user-attachments/assets/5b0e7b54-2158-42c1-94c0-c672e58021f8)

### 串口逻辑
代码在**C:\Code\usbmag_flutter\usbmag_app\lib\main.dart**中，
主要有如下：
1. 打开串口
2. 关闭串口
3. 发送数据
4. 处理返回数据

#### 打开串口：
函数openDevice处理相关逻辑。
#### 关闭串口：
函数closeDevice处理相关逻辑。
#### 发送数据
函数sendMsg处理相关逻辑。
#### 处理返回数据：
在打开串口函数openDevice中，会调用串口的listen函数来处理返回数据：
![image](https://github.com/user-attachments/assets/251c62cb-6b5f-40db-b02f-149efa74ed18)

其中函数checkSingle，handleRcData，handleVcData，handleCmdData的具体实现
可以在C:\Code\usbmag_flutter\usbmag_common\lib\usbmag_common.dart找到。

**checkSingle**是用来检测单轴或三轴磁力计。

**handleRcData**是处理主面板界面返回的磁场数据。

**handleVcData**是处理校准界面返回的校准数据。

**handleCmdData**是处理命令界面返回的数据。

可以在这些地方修改相关的应用逻辑。


