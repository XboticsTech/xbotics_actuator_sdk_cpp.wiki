**English** · [简体中文](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Integration-zh-CN) · [Home](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home)

# Installation and CMake integration

The SDK ships as prebuilt shared libraries. Keep `cmake/`, `include/` and `lib/` from the same release together. You only need to compile the examples and your application.

## 1. Choose your package

Run `uname -m` and `dpkg --print-architecture` on the target. Choose the package for the userspace ABI. A 64-bit kernel can run 32-bit applications.

| Ubuntu ABI | SDK directory | Application ABI |
|---|---|---|
| amd64 | linux_x86_64 | x86-64 |
| arm64 | linux_arm64 | AArch64 |
| armhf | linux_armv7l | ARMv7 hard-float |

Download one matching archive and `SHA256SUMS` from [v1.5.1](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases/tag/v1.5.1) into an empty directory. Run the following commands there on Ubuntu 22.04. Stop if verification fails.

```sh
sha256sum --check --ignore-missing SHA256SUMS &&
tar -xzf pnd-actuator-sdk-cpp-1.5.1-linux-*.tar.gz &&
cd pnd-actuator-sdk-cpp-1.5.1-linux-*/ &&
sudo apt-get install build-essential cmake libssl3 libuv1 &&
cmake -S . -B build &&
cmake --build build --parallel &&
./build/sdk_version
```

The offline example requires no device or credentials. Expect the following output.

```text
C++ SDK 1.5.1
Core 1.5.1
```

## 2. Link your application

Copy `examples/sdk_version.cpp` into a separate project directory as `main.cpp`. Create this `CMakeLists.txt` beside it.

```cmake
cmake_minimum_required(VERSION 3.14)
project(MyActuatorApp LANGUAGES CXX)
find_package(PNDrive CONFIG REQUIRED)
add_executable(my_app main.cpp)
target_link_libraries(my_app PRIVATE PNDrive::Cpp)
```

Run these commands from the application directory. Replace the example path with the absolute path to the SDK's `cmake` directory.

```sh
cmake -S . -B build -DPNDrive_DIR=/absolute/path/to/sdk/cmake
cmake --build build
./build/my_app
```

Use C++14 or later and GCC 11-compatible libstdc++. For cross-compilation, set the target processor and sysroot in your toolchain.

## 3. Deploy

Keep `libpndc++.so.1` and `libpnd.so.1` for the same architecture together. Set the executable's install RPATH or specify the library directory for one process. This example assumes the x86_64 SDK is in `/opt/pnd`.

```sh
LD_LIBRARY_PATH=/opt/pnd/lib/linux_x86_64 ./build/my_app
```

---

[← Home](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home) · [Discovery and feedback →](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Discovery-and-feedback)
