# 接口速查 · API reference

下表列出 C++ 示例常用接口。完整声明和数据结构见 SDK 的 `include/` 目录。除底层 C 接口外，类型和函数都在 `Pnd` 命名空间中。

The table covers common C++ calls in namespace `Pnd`. See the matching headers in `include/` for complete signatures and the C interface in `aios.h`.

| Header | API | 用途 · Usage |
|---|---|---|
| `version.hpp` | `getCppVersion()`, `getCVersion()` | 离线核对两个运行库版本 · Check both loaded versions offline. |
| `lookup.hpp` | `Lookup(&network)`, `getEntryList()` | 发现设备和读取列表 · Discover modules and inspect the registry. |
| `lookup.hpp` | `getGroupFromFamily(family)`, `getGroupFromIps(ips)` | 按族名或 IP 分组 · Resolve a group and check the returned pointer. |
| `group.hpp` | `size()`, `sendFeedbackRequest()` | 确认组大小并请求反馈 · Check group size and request feedback. |
| `group.hpp` | `getNextFeedback(frame, timeout_ms)` | 超时返回 false · Check for success before accessing the frame. |
| `groupFeedback.hpp` | `GroupFeedback(count)`, `frame[i]` | 每个模块对应一个反馈槽 · Read module data for indices below `count`. |
| `groupCommand.hpp` | `GroupCommand(count)`, `setPosition(values)`, `clear()` | 在内存中准备或清空命令 · Prepare or clear a command in memory. |
| `group.hpp` | `sendCommand(command)` | 向设备发送命令，可能造成运动 · Transmit to devices. This may cause motion. |

## 对象与数据 · Object lifetimes

- 一个应用通常只需一个 `Lookup`。使用分组前检查指针和模块数量。Use one lookup per application and verify the group before use.
- `GroupCommand` 和 `GroupFeedback` 的长度应与分组大小一致。命令向量也应逐一对应模块。Match all command and feedback lengths to the group.
- 读取下一帧会覆盖反馈数据。如需保留，请复制数值。Copy values you need to retain before requesting another frame.
- 组内索引、位置单位与机械关节定义可能不同。Use device-specific calibration for joint coordinates. No example in this distribution sends a motion command.
