**English** · [简体中文](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home-zh-CN)

# Xbotics actuator C++ SDK 1.5.1

[Download v1.5.1](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases/tag/v1.5.1) · [Repository](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp) · [Python SDK](https://github.com/XboticsTech/xbotics_actuator_sdk_python)

Start by running `sdk_version` offline. Once both libraries report 1.5.1, connect to the actuator network and use `read_feedback` to request one frame. Neither example sends motion commands.

| Guide | What you will learn |
|---|---|
| [Installation and CMake integration](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Integration) | Choose a Linux package, verify its checksum and link your application. |
| [Discovery and feedback](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Discovery-and-feedback) | Configure authentication, discover a device family and read feedback. |
| [API reference](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/API) | Look up C++ methods, headers and object lifetimes. |
| [Troubleshooting](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Troubleshooting) | Diagnose library, network and authentication errors. |

Offline checks ran natively on Linux x86_64 and under QEMU for ARM64 and ARMv7 hard-float. Live authentication and hardware operation have not been tested.
