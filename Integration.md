# CMake 接入 · CMake integration

SDK 提供编译好的动态库。以下步骤只编译你的应用和示例。请保留同一版本的 `cmake/`、`include/` 和 `lib/`，避免跨版本混用。

The SDK ships as prebuilt shared libraries. Keep the CMake configuration, headers and libraries from one release together. Only your application and the examples need to be compiled.

## 1. 选择安装包 · Select a package

在目标机运行 `uname -m` 和 `dpkg --print-architecture`。以用户空间 ABI 为准。例如 64 位内核可能运行 32 位应用。

Check the target userspace ABI with `dpkg --print-architecture`. A 64-bit kernel can run a 32-bit userspace. Download the matching archive and `SHA256SUMS` from [v1.5.1](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases/tag/v1.5.1) into an empty directory.

| Ubuntu ABI | SDK directory | Application ABI |
|---|---|---|
| amd64 | linux_x86_64 | x86-64 |
| arm64 | linux_arm64 | AArch64 |
| armhf | linux_armv7l | ARMv7 hard-float |

仅下载一个架构的压缩包和校验文件，然后在下载目录运行以下命令。安装命令以 Ubuntu 22.04 为例。

Download one architecture archive and the checksum file. On Ubuntu 22.04 run the following commands from the download directory.

```sh
sha256sum --check --ignore-missing SHA256SUMS
tar -xzf pnd-actuator-sdk-cpp-1.5.1-linux-*.tar.gz
cd pnd-actuator-sdk-cpp-1.5.1-linux-*/
sudo apt-get install build-essential cmake libssl3 libuv1
cmake -S . -B build
cmake --build build --parallel
./build/sdk_version
```

校验失败请停止使用并重新下载。离线示例不访问执行器，预期输出如下。

Stop if checksum verification fails. The version example runs offline and should print

```text
C++ SDK 1.5.1
Core 1.5.1
```

## 2. 集成到应用 · Use in an application

将示例 `examples/sdk_version.cpp` 复制为应用目录下的 `main.cpp`，在同一目录创建以下 `CMakeLists.txt`。

Copy the SDK's `examples/sdk_version.cpp` to `main.cpp` in a separate application directory and add this `CMakeLists.txt` next to it.

```cmake
cmake_minimum_required(VERSION 3.14)
project(MyActuatorApp LANGUAGES CXX)
find_package(PNDrive CONFIG REQUIRED)
add_executable(my_app main.cpp)
target_link_libraries(my_app PRIVATE PNDrive::Cpp)
```

```sh
cmake -S . -B build -DPNDrive_DIR=/absolute/path/to/sdk/cmake
cmake --build build
./build/my_app
```

将路径替换为实际解压目录下的 `cmake` 目录。交叉编译时，工具链需正确设置目标处理器和 sysroot。使用兼容 GCC 11 的 libstdc++，C++14 或更新标准。

Replace the path with the extracted SDK's `cmake` directory. For cross-compilation, supply a toolchain with the target processor and sysroot. Use GCC 11-compatible libstdc++ and C++14 or newer.

## 3. 部署 · Deploy

部署时将同一架构的两个文件 `libpndc++.so.1` 和 `libpnd.so.1` 放在一起。为应用设置安装时的运行路径，或在启动应用时指定库目录。

Keep both shared libraries in the same directory. Set an install RPATH for your executable or scope the library path to one process. For example, with the x86_64 SDK extracted under `/opt/pnd`

```sh
LD_LIBRARY_PATH=/opt/pnd/lib/linux_x86_64 ./build/my_app
```
