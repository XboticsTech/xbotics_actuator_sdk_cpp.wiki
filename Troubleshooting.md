**English** · [简体中文](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Troubleshooting-zh-CN) · [Home](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home)

# Troubleshooting

| Symptom | Action |
|---|---|
| `Missing ...libpnd.so.1` | Check the package ABI and keep the extracted directory structure intact. |
| `Exec format error` / `wrong ELF class` | Compare `file build/sdk_version` with `dpkg --print-architecture`. |
| Missing `libssl.so.3` or `libuv.so.1` | Install `libssl3` and `libuv1` for your architecture on Ubuntu 22.04. |
| `GLIBCXX` / `GLIBC` version error | Use an Ubuntu 22.04-compatible runtime. Avoid replacing system libraries manually. |
| Version mismatch | Run `ldd build/sdk_version` to check both library paths. Rebuild in a fresh directory. |
| Authentication failed | Check broker access, TLS address and environment variables. Never log secrets. |
| No matching modules | Check power, interface, broadcast address, family name and discovery time. |
| Feedback timeout | Check every group member's connectivity. Discard the old frame. |

## Report an issue

[Report a problem](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/issues/new?template=sdk-support.md) with your OS, architecture, SDK version and the first failing step.

**Issues are public.** Remove credentials, serial numbers, internal addresses and customer data before sharing logs or screenshots.

---

[← API reference](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/API) · [Home →](https://github.com/XboticsTech/xbotics_actuator_sdk_cpp/wiki/Home)
