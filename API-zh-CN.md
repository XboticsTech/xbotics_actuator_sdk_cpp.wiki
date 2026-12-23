[English](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/API) · **简体中文** · [首页](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home-zh-CN)

# 接口速查

在 `include/` 中可查看 `Pnd` 命名空间下的 C++ 声明。底层 C 接口见 `aios.h`。

| 头文件 | API | 用途 |
| --- | --- | --- |
| `version.hpp` | `getCppVersion()`, `getCVersion()` | 离线核对两个运行库版本 |
| `lookup.hpp` | `Lookup(&network)`, `getEntryList()` | 发现设备和读取列表 |
| `lookup.hpp` | `getGroupFromFamily(family)`, `getGroupFromIps(ips)` | 按族名或 IP 分组 |
| `group.hpp` | `size()`, `sendFeedbackRequest()` | 确认组大小并请求反馈 |
| `group.hpp` | `getNextFeedback(frame, timeout_ms)` | 超时返回 false |
| `groupFeedback.hpp` | `GroupFeedback(count)`, `frame[i]` | 每个模块对应一个反馈槽 |
| `groupCommand.hpp` | `GroupCommand(count)`, `setPosition(values)`, `clear()` | 在内存中准备或清空命令 |
| `group.hpp` | `sendCommand(command)` | 向设备发送命令，可能造成运动 |

## 对象与数据

- 一个应用通常只需一个 `Lookup`。使用分组前检查指针和模块数量。
- `GroupCommand`、`GroupFeedback` 和命令向量的长度应与分组大小一致。
- 读取下一帧会覆盖之前的反馈。如需保留，请先复制测量值。
- 请根据具体设备的标定关系将电机位置转换为关节坐标。两个示例都不会发送运动指令。

---

[← 设备发现与反馈](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Discovery-and-feedback-zh-CN) · [故障排查 →](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Troubleshooting-zh-CN)
