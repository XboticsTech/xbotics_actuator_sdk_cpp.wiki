# 故障排查 · Troubleshooting

| 现象 · Symptom | 排查方式 · Action |
|---|---|
| `Missing ...libpnd.so.1` | 检查压缩包是否匹配目标架构。Check the package ABI and preserve its directory structure. |
| `Exec format error` / `wrong ELF class` | 对照 `file build/sdk_version` 和 `dpkg --print-architecture`。Compare the application ABI with the target userspace. |
| `libssl.so.3` / `libuv.so.1` missing | 在 Ubuntu 22.04 上安装 `libssl3`、`libuv1`。Install the runtime packages for your architecture. |
| `GLIBCXX` / `GLIBC` version error | 运行环境过旧。Use a runtime compatible with the Ubuntu 22.04 build. Do not replace system libraries manually. |
| 版本不一致 · Version mismatch | 执行 `ldd build/sdk_version`，检查两个库是否来自同一目录。Check for conflicting library paths and rebuild in a fresh directory. |
| 认证失败 · Authentication failure | 检查 TLS 地址及凭据是否注入当前进程。Confirm broker access and environment settings without logging secrets. |
| 找不到设备 · No matching modules | 检查子网、广播地址、族名和设备供电。Verify the correct interface, device family and discovery time. |
| 反馈超时 · Feedback timeout | 检查链路和组成员。Check connectivity to every member. Do not reuse a previous frame as a new reading. |

## 提交问题 · Report an issue

请在 [GitHub Issues](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/issues) 附上系统版本、架构、SDK 版本、最小复现步骤和脱敏后的错误信息。请删除密码、令牌、设备序列号和内部网络信息。

Include the OS, target ABI, SDK version, reproduction steps and redacted errors. Remove credentials, serial numbers and internal network details.
