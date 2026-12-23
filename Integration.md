**English** · [简体中文](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Integration-zh-CN) · [Home](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home)

# Installation and CMake integration

The SDK ships as prebuilt shared libraries. Keep `cmake/`, `include/` and `lib/` from the same release together. You only need to compile the examples and your application.

## 1. Download and verify

On the target Ubuntu system, run `dpkg --print-architecture`. Select the matching package even if `uname -m` reports a different kernel architecture.

| Command output | Platform | Download |
|---|---|---|
| `amd64` | Linux x86_64 | [x86_64.tar.gz](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases/latest/download/xbotics-actuator-sdk-cpp-linux-x86_64.tar.gz) |
| `arm64` | Linux ARM64 | [arm64.tar.gz](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases/latest/download/xbotics-actuator-sdk-cpp-linux-arm64.tar.gz) |
| `armhf` | Linux ARMv7 hard-float | [armv7l.tar.gz](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases/latest/download/xbotics-actuator-sdk-cpp-linux-armv7l.tar.gz) |

Save one archive and [xbotics-sha256.txt](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases/latest/download/xbotics-sha256.txt) in an empty directory. Run these commands there. Continue only if the selected file reports `OK`.

```sh
sha256sum --check --ignore-missing xbotics-sha256.txt &&
tar -xzf xbotics-actuator-sdk-cpp-linux-*.tar.gz &&
cd xbotics-actuator-sdk-cpp/
```

For reproducible deployments, choose a specific tag from [all releases](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases) and use its matching checksums. Extract each upgrade into a fresh directory to keep headers and libraries together.

### Build the examples on Ubuntu 22.04

If you cloned the repository, start here from its root. The version check requires no device or credentials.

```sh
sudo apt-get install build-essential cmake libssl3 libuv1
cmake -S . -B build
cmake --build build --parallel
./build/sdk_version
```

Check that both `C++ SDK` and `Core` report the version you downloaded.

To test a device now, go to [Discovery and feedback](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Discovery-and-feedback). To build your own application, continue below.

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
