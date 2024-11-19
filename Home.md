## 介绍：
USB磁强计是用于测量探针尖端附近磁场的产品，[产品介绍](https://www.dowaytech.com/sensor/usb_magnetometer.html)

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
### UI
UI分为四个部分：
主面板：
![image](https://github.com/user-attachments/assets/d4ed76a7-c791-457a-9f11-ca7f803a65c5)

校准：
![image](https://github.com/user-attachments/assets/536a3e95-0a53-40b7-9c41-4229f4b9ace0)

命令：
![image](https://github.com/user-attachments/assets/c9d453b2-68dd-464c-aa26-1423258918d4)

配置：
![image](https://github.com/user-attachments/assets/5b0e7b54-2158-42c1-94c0-c672e58021f8)



