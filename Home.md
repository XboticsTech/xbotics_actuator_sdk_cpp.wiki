# Xbotics actuator C++ SDK 1.5.1

[下载预编译包 · Downloads](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases/tag/v1.5.1) · [仓库 · Repository](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp) · [Python SDK](https://github.com/XboticsTech/xbotics_actuator_sdk_python)

首次使用建议先运行离线版本检查，再接入执行器网络读取反馈。支持 Linux x86_64、ARM64 和 ARMv7 hard-float。示例不会发送运动命令。

Start with the offline version check, then connect to the actuator network to read one feedback frame. Packages are available for Linux x86_64, ARM64 and ARMv7 hard-float.

| 步骤 · Guide | 内容 · What you will do |
|---|---|
| [1. 安装与集成 · Integration](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Integration) | 选择架构、校验下载文件、编译示例并链接自己的工程。Select the package, verify it and link your application. |
| [2. 设备发现与反馈 · Discovery and feedback](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Discovery-and-feedback) | 配置认证、按族名发现设备、读取一帧反馈。Configure authentication and read a frame. |
| [3. 接口速查 · API reference](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/API) | 查看对象、方法和数据生命周期。Look up common calls and object lifetimes. |
| [4. 故障排查 · Troubleshooting](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Troubleshooting) | 定位依赖、架构、网络和超时问题。Diagnose loader errors and network timeouts. |

**验证范围 · Validation** — Linux x86_64 本机运行，ARM64 和 ARMv7 通过 QEMU 离线运行。未覆盖硬件联调和在线认证。Offline checks ran natively on x86_64 and under QEMU for both ARM builds. Live authentication and hardware operation were not tested.
