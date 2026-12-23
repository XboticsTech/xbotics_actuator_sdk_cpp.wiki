**English** · [简体中文](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home-zh-CN)

# Xbotics Actuator SDK for C++

[![SDK](https://img.shields.io/github/v/release/XboticsTech/xbotics_actuator_sdk_cpp?label=SDK)](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases/latest) · [Download packages](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/releases/latest) · [Repository](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp)

## First connection

1. [Install the SDK](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Integration) and run `sdk_version`. Both versions should match the release you downloaded. This step works offline.
2. [Discover your actuators](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Discovery-and-feedback) and run `read_feedback`. The example reads position, velocity and device errors without sending motion commands.

## Working with the SDK

| Task | Guide |
|---|---|
| Link an existing C++ project or deploy it to a target device | [CMake integration](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Integration) |
| Find headers, method signatures and data lifetimes | [API reference](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/API) |
| Diagnose missing libraries, authentication errors or timeouts | [Troubleshooting](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Troubleshooting) |

**Compatibility** — Use the headers and libraries from the same release. Existing applications can keep the `PNDrive::Cpp` target and `Pnd` namespace.

Offline checks ran natively on Linux x86_64 and under QEMU for ARM64 and ARMv7 hard-float. They do not cover live authentication or hardware operation.
