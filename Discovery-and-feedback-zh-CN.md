[English](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Discovery-and-feedback) · **简体中文** · [首页](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home-zh-CN)

# 设备发现与反馈

## 连接前

先完成离线版本检查。运行 `ip -4 addr`，找到连接执行器子网的网卡及广播地址（`brd`），再确认设备配置的族名。

Linux 版启用了 MQTT 认证。需要认证时，通过部署环境注入以下变量。缺少配置可能导致进程在发现阶段退出。请勿将凭据写入代码、终端历史或问题报告。

| 环境变量 | 用途 |
|---|---|
| `PND_MQTT_ADDRESS` | TLS 服务地址，格式为 `mqtts://host:port` |
| `PND_MQTT_USERNAME` | 分配的用户名 |
| `PND_MQTT_PASSWORD` | 分配的密码 |

## 读取一帧反馈

将 `BROADCAST_ADDRESS` 和 `FAMILY` 分别设为实际广播地址和设备族名，在 SDK 根目录运行以下示例。程序只请求反馈，不发送运动指令。

```sh
./build/read_feedback "${BROADCAST_ADDRESS:?set broadcast address}" "${FAMILY:?set family}"
```

1. `Pnd::Lookup` 在后台发现设备。示例等待一秒后暂停广播。
2. `getGroupFromFamily` 按族名分组。找不到设备时，请检查广播地址和族名。
3. `GroupFeedback` 为组内每个模块分配一个反馈槽。
4. `sendFeedbackRequest()` 请求反馈，`getNextFeedback(frame, 1000)` 最多等待 1000 毫秒。两个调用都成功后才能读取数据。

| 输出 | 含义 | 单位或格式 |
|---|---|---|
| `module` | 组内索引 | 从 0 开始 |
| `position` | 电机位置 | 转 |
| `velocity` | 电机速度 | 转/秒 |
| `error` | 错误码 | 取决于设备型号 |

组内索引不能作为永久设备标识。发送运动指令前请核对设备身份、单位和限位。丢弃超时或无效的反馈。

---

[← 安装与 CMake 集成](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Integration-zh-CN) · [接口速查 →](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/API-zh-CN)
