[English](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Integration) · **简体中文** · [首页](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home-zh-CN)

# 安装与 CMake 集成

SDK 已提供预编译动态库。请将同一版本的 `cmake/`、`include/` 和 `lib/` 放在一起。只需编译示例和应用程序。

## 1. 下载与校验

在目标 Ubuntu 系统上运行 `dpkg --print-architecture`。如果结果与 `uname -m` 显示的内核架构不同，请按前者选择安装包。

| 命令输出 | 平台 | 下载 |
|---|---|---|
| `amd64` | Linux x86_64 | [x86_64.tar.gz](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases/latest/download/xbotics-actuator-sdk-cpp-linux-x86_64.tar.gz) |
| `arm64` | Linux ARM64 | [arm64.tar.gz](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases/latest/download/xbotics-actuator-sdk-cpp-linux-arm64.tar.gz) |
| `armhf` | Linux ARMv7 hard-float | [armv7l.tar.gz](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases/latest/download/xbotics-actuator-sdk-cpp-linux-armv7l.tar.gz) |

将一个安装包和 [xbotics-sha256.txt](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases/latest/download/xbotics-sha256.txt) 保存到同一个空目录，在该目录运行以下命令。确认所选文件校验通过后再继续。

```sh
sha256sum --check --ignore-missing xbotics-sha256.txt &&
tar -xzf xbotics-actuator-sdk-cpp-linux-*.tar.gz &&
cd xbotics-actuator-sdk-cpp/
```

如需复现已有部署，请从[历史版本](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases)选择指定版本，并使用该版本随附的校验文件。升级时请解压到新目录，避免混用不同版本的库和头文件。

### 在 Ubuntu 22.04 上编译示例

如果已克隆仓库，可在仓库根目录从这一步开始。版本检查无需设备或凭据。

```sh
sudo apt-get install build-essential cmake libssl3 libuv1
cmake -S . -B build
cmake --build build --parallel
./build/sdk_version
```

确认 `C++ SDK` 和 `Core` 两行的版本号都与所下载的版本一致。

如需连接设备，请前往[设备发现与反馈](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Discovery-and-feedback-zh-CN)。如需编译自己的应用，请继续阅读下文。

## 2. 链接应用程序

将 `examples/sdk_version.cpp` 复制到独立的应用目录并命名为 `main.cpp`，在同一目录创建以下 `CMakeLists.txt`。

```cmake
cmake_minimum_required(VERSION 3.14)
project(MyActuatorApp LANGUAGES CXX)
find_package(PNDrive CONFIG REQUIRED)
add_executable(my_app main.cpp)
target_link_libraries(my_app PRIVATE PNDrive::Cpp)
```

在应用目录中运行以下命令，将示例路径替换为 SDK 的 `cmake` 目录的绝对路径。

```sh
cmake -S . -B build -DPNDrive_DIR=/absolute/path/to/sdk/cmake
cmake --build build
./build/my_app
```

请使用 C++14 或更新标准和兼容 GCC 11 的 libstdc++。交叉编译时，请在工具链中设置目标处理器和 sysroot。

## 3. 部署

将同一架构的 `libpndc++.so.1` 和 `libpnd.so.1` 放在一起。可为应用设置安装时的 RPATH，或在启动时指定库目录。以下示例假设 x86_64 SDK 位于 `/opt/pnd`。

```sh
LD_LIBRARY_PATH=/opt/pnd/lib/linux_x86_64 ./build/my_app
```

---

[← 首页](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home-zh-CN) · [设备发现与反馈 →](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Discovery-and-feedback-zh-CN)
