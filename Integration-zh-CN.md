[English](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Integration) · **简体中文** · [首页](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home-zh-CN)

# 安装与 CMake 集成

SDK 已提供预编译动态库。请将同一版本的 `cmake/`、`include/` 和 `lib/` 放在一起。只需编译示例和应用程序。

## 1. 选择安装包

在目标机运行 `uname -m` 和 `dpkg --print-architecture`。64 位内核也可能运行 32 位应用，请以目标用户空间的 ABI 为准。

| Ubuntu ABI | SDK 目录 | 应用架构 |
|---|---|---|
| amd64 | linux_x86_64 | x86-64 |
| arm64 | linux_arm64 | AArch64 |
| armhf | linux_armv7l | ARMv7 hard-float |

从 [v1.5.1](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases/tag/v1.5.1) 下载一个对应架构的压缩包和 `SHA256SUMS`，放入空目录。以下命令适用于 Ubuntu 22.04。请在下载目录执行，校验失败时停止操作。

```sh
sha256sum --check --ignore-missing SHA256SUMS &&
tar -xzf pnd-actuator-sdk-cpp-1.5.1-linux-*.tar.gz &&
cd pnd-actuator-sdk-cpp-1.5.1-linux-*/ &&
sudo apt-get install build-essential cmake libssl3 libuv1 &&
cmake -S . -B build &&
cmake --build build --parallel &&
./build/sdk_version
```

离线示例无需连接设备或提供凭据。预期输出如下。

```text
C++ SDK 1.5.1
Core 1.5.1
```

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
