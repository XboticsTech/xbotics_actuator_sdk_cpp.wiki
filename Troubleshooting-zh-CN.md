[English](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Troubleshooting) · **简体中文** · [首页](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home-zh-CN)

# 故障排查

| 现象 | 排查方式 |
|---|---|
| `Missing ...libpnd.so.1` | 检查安装包是否匹配目标架构，并保留完整的解压目录结构。 |
| `Exec format error` / `wrong ELF class` | 对照 `file build/sdk_version` 和 `dpkg --print-architecture` 的输出。 |
| 缺少 `libssl.so.3` 或 `libuv.so.1` | 在 Ubuntu 22.04 上安装对应架构的 `libssl3` 和 `libuv1`。 |
| `GLIBCXX` 或 `GLIBC` 版本错误 | 使用兼容 Ubuntu 22.04 的运行环境，不要手动替换系统库。 |
| 版本不一致 | 用 `ldd build/sdk_version` 核对两个库的路径，并在新目录重新构建。 |
| 认证失败 | 检查服务连通性、TLS 地址和环境变量，避免记录凭据。 |
| 找不到设备 | 检查供电、网卡、广播地址、族名和发现等待时间。 |
| 反馈超时 | 检查组内各设备的连通性，丢弃旧帧。 |

## 提交问题

[提交问题](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/issues/new?template=sdk-support-zh.md)时，请提供系统版本、目标架构、SDK 版本和首次出现错误的操作步骤。

**问题页面对外公开。** 上传日志或截图前，请移除凭据、序列号、内网地址和客户数据。

---

[← 接口速查](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/API-zh-CN) · [首页 →](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home-zh-CN)
