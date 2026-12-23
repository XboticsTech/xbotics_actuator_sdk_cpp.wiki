[English](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home) · **简体中文**

# Xbotics 执行器 C++ SDK

[![SDK](https://img.shields.io/github/v/release/XboticsTech/xbotics_actuator_sdk_cpp?label=SDK)](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases/latest) · [下载安装包](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases/latest) · [仓库首页](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/blob/main/README.zh-CN.md)

## 首次连接

1. [安装 SDK](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Integration-zh-CN)，离线运行 `sdk_version`。两个库的版本号都应与所下载的版本一致。
2. [发现执行器](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Discovery-and-feedback-zh-CN)，运行 `read_feedback`。示例会读取位置、速度和设备错误码，不发送运动指令。

## 开发与支持

| 任务 | 文档 |
|---|---|
| 将 SDK 接入现有 C++ 工程或部署到目标设备 | [CMake 集成](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Integration-zh-CN) |
| 查找头文件、方法签名和数据生命周期 | [接口速查](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/API-zh-CN) |
| 解决动态库缺失、认证失败或反馈超时 | [故障排查](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Troubleshooting-zh-CN) |

**兼容性** — 头文件与动态库应来自同一版本。已有项目可继续使用 `PNDrive::Cpp` 构建目标和 `Pnd` 命名空间。

Linux x86_64 已在本机完成离线验证，ARM64 和 ARMv7 hard-float 通过 QEMU 完成离线验证。验证范围不包括在线认证和实机操作。
