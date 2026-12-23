**English** · [简体中文](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/API-zh-CN) · [Home](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home)

# API reference

See `include/` for C++ declarations in namespace `Pnd` and `aios.h` for the C interface.

| Header | API | Usage |
| --- | --- | --- |
| `version.hpp` | `getCppVersion()`, `getCVersion()` | Check both loaded versions offline. |
| `lookup.hpp` | `Lookup(&network)`, `getEntryList()` | Discover modules and inspect the registry. |
| `lookup.hpp` | `getGroupFromFamily(family)`, `getGroupFromIps(ips)` | Resolve a group and check the returned pointer. |
| `group.hpp` | `size()`, `sendFeedbackRequest()` | Check group size and request feedback. |
| `group.hpp` | `getNextFeedback(frame, timeout_ms)` | Returns `false` on timeout. Read the frame only on success. |
| `groupFeedback.hpp` | `GroupFeedback(count)`, `frame[i]` | Read module data for indices below `count`. |
| `groupCommand.hpp` | `GroupCommand(count)`, `setPosition(values)`, `clear()` | Prepare or clear a command in memory. |
| `group.hpp` | `sendCommand(command)` | Transmit to devices. This may cause motion. |

## Object lifetimes

- Use one `Lookup` per application. Check the group pointer and module count before use.
- Match the lengths of `GroupCommand`, `GroupFeedback` and command vectors to the group size.
- Reading another frame overwrites the previous values. Copy any measurements you need to keep.
- Use device-specific calibration to convert motor positions to joint coordinates. Neither SDK example sends motion commands.

---

[← Discovery and feedback](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Discovery-and-feedback) · [Troubleshooting →](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Troubleshooting)
