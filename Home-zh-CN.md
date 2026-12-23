[English](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home) · **简体中文**

# Xbotics 执行器 C++ SDK 1.5.1

[下载 v1.5.1](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases/tag/v1.5.1) · [仓库](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp) · [Python SDK](https://github.com/XboticsTech/xbotics_actuator_sdk_python)

先运行离线示例 `sdk_version`。确认两个库都显示 1.5.1 后，再接入执行器网络，运行 `read_feedback` 读取一帧反馈。两个示例都不会发送运动指令。

| 指南 | 内容 |
|---|---|
| [安装与 CMake 集成](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Integration-zh-CN) | 选择 Linux 安装包、校验文件并链接应用程序。 |
| [设备发现与反馈](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Discovery-and-feedback-zh-CN) | 配置认证、按族名发现设备并读取反馈。 |
| [接口速查](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/API-zh-CN) | 查阅 C++ 方法、头文件及对象生命周期。 |
| [故障排查](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Troubleshooting-zh-CN) | 排查动态库、网络和认证错误。 |

Linux x86_64 已在本机通过离线检查，ARM64 和 ARMv7 hard-float 已通过 QEMU 离线检查。尚未进行在线认证和执行器实机测试。
