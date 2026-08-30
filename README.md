# CylinderGrooveDetector

基于 Basler 线阵相机与 C++ 的圆柱体表面纵向刻痕在线检测系统。  
支持高速图像采集、实时缺陷识别、TCP 远程控制和图像流传输。

## 功能特性

- 使用 Basler racer 系列线阵相机（CXP 接口）
- 支持内部自由运行和外部编码器触发（LineStart / FrameStart）
- 实时刻痕检测算法（FFT 频谱分析 + 多特征判断）
- 异步检测与图像传输，确保 100 fps 流畅运行
- TCP 服务器：接收指令控制相机参数，发送缺陷事件和 JPEG 图像流
- 自动保存缺陷图片与日志

## 硬件要求

- Basler r2L2048-172cm（或其他 racer 线阵相机）
- 兼容的 CXP 采集卡
- 可选：OMRON E6B2-CWZ6C 编码器（用于外部触发）

## 软件依赖

- Windows 10/11 x64
- Visual Studio 2019/2022
- [Basler pylon SDK](https://www.baslerweb.com/en/downloads/software-downloads/)
- [OpenCV 4.x](https://opencv.org/releases/)

## 编译步骤

1. 克隆仓库：
   ```bash
   git clone https://github.com/yourname/CylinderGrooveDetector.git

2. 安装 pylon 和 OpenCV，并记录安装路径。

3. 在 Visual Studio 中打开项目（或新建控制台工程并添加源文件）。

4. 配置项目属性：

  包含目录：添加 pylon 的 Development\include 和 OpenCV 的 build\include

  库目录：添加 pylon 的 Development\lib\x64 和 OpenCV 的 build\x64\vc16\lib

  附加依赖项：PylonBase_v5_0.lib、opencv_world4xx.lib

  运行环境：将 pylon 的 Runtime\x64 和 OpenCV 的 x64\vc16\bin 加入系统 PATH

5. 编译项目（x64 Release）。
