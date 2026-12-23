**English** · [简体中文](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Discovery-and-feedback-zh-CN) · [Home](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home)

# Discovery and feedback

## Before connecting

Complete the offline version check. Run `ip -4 addr` and find the broadcast address (`brd`) of the interface on the actuator subnet. Confirm the family name configured on the devices.

Linux builds enable MQTT authentication. When required, supply these variables through your deployment environment. Missing settings can terminate the process during discovery. Keep credentials out of source code, shell history and support reports.

| Variable | Purpose |
|---|---|
| `PND_MQTT_ADDRESS` | TLS broker URI in the form `mqtts://host:port` |
| `PND_MQTT_USERNAME` | Assigned username |
| `PND_MQTT_PASSWORD` | Assigned password |

## Read one frame

Set `BROADCAST_ADDRESS` and `FAMILY` to the broadcast address and family name. Run this example from the SDK root. It requests feedback without sending motion commands.

```sh
./build/read_feedback "${BROADCAST_ADDRESS:?set broadcast address}" "${FAMILY:?set family}"
```

1. `Pnd::Lookup` discovers devices in the background. The example waits one second before pausing broadcasts.
2. `getGroupFromFamily` selects matching devices. If none are found, check the address and family name.
3. `GroupFeedback` allocates one slot per module in the group.
4. `sendFeedbackRequest()` requests a frame. `getNextFeedback(frame, 1000)` waits up to 1000 ms. Only read the frame if both calls succeed.

| Output | Meaning | Unit or format |
|---|---|---|
| `module` | Index in the group | Zero-based |
| `position` | Motor position | Turns |
| `velocity` | Motor velocity | Turns/s |
| `error` | Error code | Device-specific |

A group index is not a persistent device identifier. Check device identity, units and limits before commanding motion. Discard invalid or timed-out feedback.

---

[← Installation and CMake integration](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Integration) · [API reference →](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/API)
