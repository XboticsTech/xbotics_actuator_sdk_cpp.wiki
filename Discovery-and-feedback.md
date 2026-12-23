# 设备发现与反馈 · Discovery and feedback

## 连接前 · Before connecting

先通过离线版本检查。确认本机连接到目标执行器所在子网，运行 `ip -4 addr` 查看对应网卡的 `brd` 地址。请使用实际广播地址和设备族名。不要直接套用其他网络的配置。

Run the offline version check first. Use `ip -4 addr` to identify the broadcast address (`brd`) of the actuator network. Use the family configured on your devices.

Linux 版启用了 MQTT 认证。需要认证时，通过部署环境注入以下变量。请勿将凭据写入代码、终端历史或问题报告。凭据缺失可能导致进程在发现阶段退出。

MQTT authentication is enabled. When authentication is required, inject these environment variables through your deployment environment. Missing settings can terminate the process during discovery. Keep credentials out of source code, shell history and support reports.

| Variable | 用途 · Purpose |
|---|---|
| `PND_MQTT_ADDRESS` | TLS 服务地址 · Broker URI in the form `mqtts://host:port` |
| `PND_MQTT_USERNAME` | 分配的用户名 · Assigned username |
| `PND_MQTT_PASSWORD` | 分配的密码 · Assigned password |

## 读取一帧 · Read a single frame

设置以下两个示例参数后运行。程序请求反馈，不发送运动指令。

Set the two arguments to match your installation. The example requests feedback without issuing motion commands.

```sh
./build/read_feedback "${BROADCAST_ADDRESS:?set broadcast address}" "${FAMILY:?set family}"
```

1. `Pnd::Lookup` 在后台发现设备。示例等待一秒后暂停广播。Discovery runs in the background. The example pauses broadcasts after one second.
2. `getGroupFromFamily` 按族名建立分组。找不到设备时先检查地址与族名。The example exits if the family has no matching devices.
3. `GroupFeedback` 的长度与分组大小相同。Each module has one slot in the feedback frame.
4. `sendFeedbackRequest()` 请求反馈，`getNextFeedback(frame, 1000)` 最多等待 1000 毫秒。Process the frame only if both calls succeed.

| Output | 含义 · Meaning | Unit |
|---|---|---|
| `module` | 组内索引 · Index in this group | zero-based |
| `position` | 电机位置 · Motor position | turns |
| `velocity` | 电机速度 · Motor velocity | turns/s |
| `error` | 执行器错误码 · Device error code | device-specific |

索引不代表永久设备身份。发送任何运动指令前，先核对设备身份、单位和限位。超时或无效反馈不可作为新的测量值使用。

A group index is not a persistent device identifier. Verify device identity, units and limits before commanding motion. Discard invalid or timed-out feedback.
