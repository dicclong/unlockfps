# unlockfps 7.3 · 原神帧率解锁（重编译版 / 已适配 7.3 · 实测可用）

> Windows 命令行小工具：通过特征码扫描定位游戏内的 FPS 变量，并向游戏进程注入一段 shellcode，绕过原神默认的 60 帧上限（默认目标 120 帧）。**已适配《原神》7.3，实机验证可用。**

本版本是 unlockfps 7.3 的 TDM-GCC 重编译版：静态编译，**不依赖 VC++ 运行库**，单文件即可运行；启动文案已精简，只保留游戏路径并提示“开启后不要关闭本应用”。

## 单一功能与低风险说明（重点）

- **只有解帧一个功能**：本应用只提供“解锁帧率上限”这一项功能，**没有任何其他附加功能**——没有自动战斗、自动拾取、脚本、宏、透视、改数据、插件、广告、更新器或联网模块。
- **只动帧率上限**：仅向游戏进程写入帧率上限数值（默认 120，可随时热键开关或调回 60），不修改任何游戏文件，不读写账号数据，不联网，不常驻后台。
- **封禁风险近乎于零**：应用只改变本地画面帧率这一显示参数，不参与联机对抗、无自动操作、无数据修改，因此封禁风险近乎于零。
- 如实说明：任何第三方工具都无法保证绝对零风险，请在使用前自行评估并遵守游戏用户协议。

## 实测验证（原神 7.3）

```text
游戏路径: D:\Program Files\Genshin Impact bilibili\games\Genshin Impact Game\YuanShen.exe

开启后不要关闭本应用。

PID: 32312
BaseModule(YuanShen.exe): 0x7FF6C6FE0000
Searching for pattern...
Pattern found at offset: 000000000121a40a
Module base address: 0x7FF6C6FE0000
FPS variable address: 0x7FF6CC408C9C
Done

用右ctrl + 箭头键更改限制:
  右ctrl + 上: +20
  右ctrl + 下: -20
  右ctrl + 左: -2
  右ctrl + 右: +2

FPS: 120 - ON
```

- 实测环境：Windows x64 + 原神 7.3（B 服客户端 `YuanShen.exe`）。
- 特征码成功命中（offset `0x121a40a`），FPS 变量写入成功，热键状态显示 `FPS: 120 - ON`。

## 重编译后状态

| 项目 | 状态 |
| --- | --- |
| 版本 | unlockfps 7.3（TDM-GCC 5.1.0 x64 重编译） |
| 适配情况 | 已适配原神 7.3，实测可用（`FPS: 120 - ON`） |
| 文件大小 / SHA256 | 804,864 字节 / `3c85de93e8ea465a09c3dfd7ac011e40bb7eb353db7aebe8f0abc79fc5b18641` |
| 运行库依赖 | 仅 `KERNEL32.dll`、`USER32.dll`、`msvcrt.dll`，免 VC++ 运行库 |
| 启动输出 | 仅 `游戏路径: ...` + 换行 + `开启后不要关闭本应用。` |
| 功能范围 | 仅帧率解锁一项，无任何附加功能 |
| 构建时间 | 2026-12-21 14:11:17 UTC |

## 功能特性

- **解锁帧率上限（唯一功能）**：默认目标 120 帧；目标帧率写入同目录 `fps_config.ini` 的 `FPS=` 项，下次启动继续生效。
- **热键实时调节**（按一次触发一次，无需长按）：

  | 热键 | 作用 |
  | --- | --- |
  | `F9` | 开 / 关解锁（在 60 与上一次帧率之间切换） |
  | `右 Ctrl + ↑` | 目标帧率 +20 |
  | `右 Ctrl + ↓` | 目标帧率 -20 |
  | `右 Ctrl + →` | 目标帧率 +2 |
  | `右 Ctrl + ←` | 目标帧率 -2 |

  帧率下限锁定为 60。
- **精简启动文案**：删除了早期版本开头的版本横幅、链接与致谢三行，只输出游戏路径，并新增提示：`开启后不要关闭本应用。`
- **隐藏控制台**：`fps_config.ini` 中 `hide=1` 时启动后自动隐藏窗口；缺少 `hide` 项时首次启动会自动补写 `hide=0`。
- **自动配置游戏路径**：首次运行且没有配置文件时，等待手动启动游戏（`YuanShen.exe` 或 `GenshinImpact.exe`），记录路径并生成配置；配置里的路径失效时自动重新配置。
- **防重复启动**：检测到游戏已在运行时提示先关闭游戏，避免手动启动导致解锁失效。
- **进程优先级**：启动游戏后将其优先级设为 `HIGH_PRIORITY_CLASS`。
- **参数透传**：快捷方式里附加的命令行参数会原样传给游戏（例如 `-popupwindow`）。
- **零运行库依赖**：仅导入 `KERNEL32.dll`、`USER32.dll`、`msvcrt.dll`，干净系统可直接运行。
- **无其他功能**：没有托盘常驻、没有自动更新、没有遥测/联网、没有插件或脚本系统。

## 快速开始

1. 下载 [`dist/unlockfps_7.3.exe`](dist/unlockfps_7.3.exe)（或 Release 附件），放到任意目录（不必放进游戏目录）。
2. **先确保游戏已完全退出**，以**管理员身份**运行 `unlockfps_7.3.exe`。
3. 首次运行：程序提示等待游戏启动，此时手动打开一次游戏；程序会记录游戏路径并接管启动。游戏关闭后配置写入同目录 `fps_config.ini`。
4. 之后每次只需先关游戏 → 管理员运行解锁器，由解锁器启动游戏；**开启后不要关闭本应用**，关闭后帧率限制会恢复。

> 解锁器需要管理员权限，是因为游戏本身以管理员权限运行，启动它的进程也需要同等权限。

### 配置文件 `fps_config.ini`

```ini
[Setting]
Path=D:\Program Files\Genshin Impact bilibili\games\Genshin Impact Game\YuanShen.exe
FPS=120
hide=0
```

| 键 | 说明 |
| --- | --- |
| `Path` | 游戏主程序完整路径，首次运行自动写入 |
| `FPS` | 目标帧率，默认 120；运行中可用热键调整并自动写回 |
| `hide` | `0` 显示控制台窗口，`1` 隐藏窗口静默运行 |

## 版本对比：7.3（本仓库重编译版）vs 6.7（桌面原版）

| 项目 | 6.7（桌面原版） | 7.3（本仓库，重编译+文案精简） |
| --- | --- | --- |
| 文件大小 | 54,784 字节 | 804,864 字节 |
| SHA256 | `2a56cc34869457c692b5c98bf1464204d9b1f9815c3bb83c0077e273545e02af` | `3c85de93e8ea465a09c3dfd7ac011e40bb7eb353db7aebe8f0abc79fc5b18641` |
| 编译工具链 | MSVC v143 | TDM-GCC 5.1.0（MinGW-w64 x64，静态链接 libstdc++ / libgcc / winpthreads） |
| PE 编译时间 | 2026-07-02 09:45:24 UTC | 2026-12-21 14:11:17 UTC |
| 运行库依赖 | `MSVCP140.dll`、`VCRUNTIME140.dll`、`VCRUNTIME140_1.dll`、`api-ms-win-crt-*` | 无（仅 `KERNEL32.dll`、`USER32.dll`、`msvcrt.dll`） |
| ASLR / DEP 标志 | 有（DllCharacteristics `0x8160`） | 无（DllCharacteristics `0x0`；64 位系统默认强制 DEP，但未启用 ASLR） |
| 启动文案 | 版本横幅 + 链接 + 致谢 + 游戏路径 | 仅 `游戏路径: ...` + `开启后不要关闭本应用。` |
| 内嵌特征码（AOB） | `8B 0D ?? ?? ?? ?? EB ?? 33 C0` | `8B 0D ?? ?? ?? ?? EB ?? 33 C0`（在原神 7.3 实测命中） |
| 功能范围 | 仅帧率解锁 | 仅帧率解锁（无新增附加功能） |
| 数字签名 | 无 | 无 |

**结论**

- 7.3 重编译版相对 6.7 的变化：**换 TDM-GCC 静态编译（免 VC++ 运行库）+ 精简启动文案 + 适配 7.3 环境**；热键、配置项、优先级、参数透传等行为保持一致，未添加任何额外功能。
- 实测收益：干净系统无需装 VC++ 2015-2022 运行库即可运行；启动后只看到游戏路径与“开启后不要关闭本应用”的提示，界面更干净。
- 两者都没有版本资源信息和数字签名，杀毒软件/SmartScreen 可能提示未知发布者；本构建未标记 ASLR/NX。

## 工作原理（简述）

1. `CreateProcessA` 启动游戏并等待其主模块加载。
2. 读取游戏进程 `.text` 节到本地，用 AOB 特征码 `8B 0D ?? ?? ?? ?? EB ?? 33 C0` 定位 FPS 相关函数，再计算 FPS 变量的实际地址；原神 7.3 实测命中在 `.text` 偏移 `0x121a40a`。
3. 通过 `VirtualAllocEx` + `WriteProcessMemory` + `CreateRemoteThread` 向游戏进程注入 shellcode；shellcode 在游戏进程内每 500 ms 读取解锁器的目标帧率并同步写入。
4. 独立热键线程轮询按键，调整目标帧率并写回 `fps_config.ini`。

整个过程只针对帧率上限这一个数值，不触碰其他游戏逻辑或数据。

## 从源码构建

`src/main.cpp` 与 `src/inireader.h` 为本版本源码，对应 6.7 版本逻辑，仅做以下改动：删除开头三行文案打印、在游戏路径后新增 `开启后不要关闭本应用。`，并为 MinGW 兼容补充了 `#define printf_s printf` 与 `#define _WIN32_WINNT 0x0601`。

使用 TDM-GCC 5.1.0（x64）构建：

```powershell
C:\TDM-GCC-64\bin\g++.exe -Os -s -std=gnu++11 -static -static-libgcc -static-libstdc++ `
  -finput-charset=UTF-8 -fexec-charset=GBK src\main.cpp -o dist\unlockfps_7.3.exe
```

## 项目结构

```text
dist/unlockfps_7.3.exe   主程序（TDM-GCC x64 静态编译，控制台子系统）
src/main.cpp             主程序源码（已精简启动文案）
src/inireader.h          INI 解析头文件
LICENSE                  MIT License（Copyright (c) 2024 RiceCake）
CHANGELOG.md             版本更新日志与评测记录
```

## 免责声明与已知限制

- 本项目仅供学习、研究与个人使用；本应用封禁风险近乎于零，但任何第三方工具均无法保证绝对零风险，使用后果由使用者自行承担。
- 本项目与米哈游等官方无关，非官方工具。
- 仅支持 Windows x64；仅针对《原神》PC 端。
- 工具不含自动更新，游戏后续更新后特征码可能失效，需等待适配。
- 构建产物缺少 ASLR/NX 加固与数字签名；如在意安全性，可自行审计 `src/` 后重新编译。

## 许可

本项目基于 MIT License 开源，版权声明与完整条款见 [LICENSE](LICENSE)。
