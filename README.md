# unlockfps 7.3 · 原神帧率解锁（已适配 7.3 / 实测可用）

> Windows 命令行小工具：通过特征码扫描定位游戏内的 FPS 变量，并向游戏进程注入一段 shellcode，绕过原神默认的 60 帧上限（默认目标 120 帧）。**已适配《原神》7.3，实机验证可用。**

本仓库是 [xiaonian233/genshin-fps-unlock](https://github.com/xiaonian233/genshin-fps-unlock)（MIT）的 7.3 重编译版本：采用 TDM-GCC 静态编译，**不依赖 VC++ 运行库**，单文件即可运行；启动文案已精简，只保留游戏路径并提示“开启后不要关闭本应用”。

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

## 功能特性

- **解锁帧率上限**：目标帧率默认 120，写入同目录 `fps_config.ini` 的 `FPS=` 项，下次启动继续生效。
- **热键实时调节**（按一次触发一次，无需长按）：

  | 热键 | 作用 |
  | --- | --- |
  | `F9` | 开 / 关解锁（在 60 与上一次帧率之间切换） |
  | `右 Ctrl + ↑` | 目标帧率 +20 |
  | `右 Ctrl + ↓` | 目标帧率 -20 |
  | `右 Ctrl + →` | 目标帧率 +2 |
  | `右 Ctrl + ←` | 目标帧率 -2 |

  帧率下限锁定为 60。
- **精简启动文案**：已删除原版开头的“FPS解锁 好用的话点个star吧 / GitHub 链接 / 致谢”三行，只输出游戏路径，并新增专门提示：`开启后不要关闭本应用。`
- **隐藏控制台**：`fps_config.ini` 中 `hide=1` 时启动后自动隐藏窗口；缺少 `hide` 项时首次启动会自动补写 `hide=0`。
- **自动配置游戏路径**：首次运行且没有配置文件时，等待手动启动游戏（`YuanShen.exe` 或 `GenshinImpact.exe`），记录路径并生成配置；配置里的路径失效时自动重新配置。
- **防重复启动**：检测到游戏已在运行时提示先关闭游戏，避免手动启动导致解锁失效。
- **进程优先级**：启动游戏后将其优先级设为 `HIGH_PRIORITY_CLASS`。
- **参数透传**：快捷方式里附加的命令行参数会原样传给游戏（例如 `-popupwindow`）。
- **零运行库依赖**：仅导入 `KERNEL32.dll`、`USER32.dll`、`msvcrt.dll`，干净系统可直接运行。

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

## 版本对比评测：7.3（本仓库）vs 6.7（桌面版）

对比对象：本仓库 `dist/unlockfps_7.3.exe` 与桌面的 `unlockfps_6.7.exe`（其 SHA256 与上游 6.7 发行版一致）。

| 项目 | 6.7（桌面版） | 7.3（本仓库，重编译+文案精简） |
| --- | --- | --- |
| 文件大小 | 54,784 字节 | 804,864 字节 |
| SHA256 | `2a56cc34869457c692b5c98bf1464204d9b1f9815c3bb83c0077e273545e02af` | `3c85de93e8ea465a09c3dfd7ac011e40bb7eb353db7aebe8f0abc79fc5b18641` |
| 编译工具链 | MSVC v143（上游 Release 6.7） | TDM-GCC 5.1.0（MinGW-w64 x64，静态链接 libstdc++ / libgcc / winpthreads） |
| PE 编译时间 | 2026-07-02 09:45:24 UTC | 2026-12-21 14:11:17 UTC |
| 运行库依赖 | `MSVCP140.dll`、`VCRUNTIME140.dll`、`VCRUNTIME140_1.dll`、`api-ms-win-crt-*` | 无（仅 `KERNEL32.dll`、`USER32.dll`、`msvcrt.dll`） |
| ASLR / DEP 标志 | 有（DllCharacteristics `0x8160`：ASLR、高熵 ASLR、NX、Terminal Server Aware） | 无（DllCharacteristics `0x0`：未标记 ASLR/NX/高熵；64 位系统默认强制 DEP，但未启用 ASLR） |
| 启动文案 | 版本横幅 + GitHub 链接 + 致谢 + 游戏路径 | 仅 `游戏路径: ...` + `开启后不要关闭本应用。` |
| 内嵌特征码（AOB） | `8B 0D ?? ?? ?? ?? EB ?? 33 C0` | `8B 0D ?? ?? ?? ?? EB ?? 33 C0`（在原神 7.3 实测命中） |
| 数字签名 | 无 | 无 |

**结论**

- 7.3 相对 6.7 的核心变化：**换 TDM-GCC 静态编译（免 VC++ 运行库）+ 精简启动文案 + 重新编译适配 7.3 环境**；热键、配置项、优先级、参数透传等功能保持一致。
- 实测收益：干净系统无需装 VC++ 2015-2022 运行库即可运行；启动后只看到游戏路径与“开启后不要关闭本应用”的提示，界面更干净。
- 两者都没有版本资源信息和数字签名，杀毒软件/SmartScreen 可能提示未知发布者；本构建未标记 ASLR/NX（PE 头加固弱于 MSVC 构建）。

## 工作原理（简述）

1. `CreateProcessA` 启动游戏并等待其主模块加载。
2. 读取游戏进程 `.text` 节到本地，用 AOB 特征码 `8B 0D ?? ?? ?? ?? EB ?? 33 C0` 定位 FPS 相关函数，再计算 FPS 变量的实际地址；原神 7.3 实测命中在 `.text` 偏移 `0x121a40a`。
3. 通过 `VirtualAllocEx` + `WriteProcessMemory` + `CreateRemoteThread` 向游戏进程注入 shellcode；shellcode 在游戏进程内每 500 ms 读取解锁器的目标帧率并同步写入。
4. 独立热键线程轮询按键，调整目标帧率并写回 `fps_config.ini`。

## 从源码构建

`src/main.cpp` 与 `src/inireader.h` 基于上游 6.7 时期源码，仅做以下改动：删除开头三行文案打印、在游戏路径后新增 `开启后不要关闭本应用。`，并为 MinGW 兼容补充了 `#define printf_s printf` 与 `#define _WIN32_WINNT 0x0601`。

使用 [TDM-GCC 5.1.0](https://jmeubank.github.io/tdm-gcc/)（x64）构建：

```powershell
C:\TDM-GCC-64\bin\g++.exe -Os -s -std=gnu++11 -static -static-libgcc -static-libstdc++ `
  -finput-charset=UTF-8 -fexec-charset=GBK src\main.cpp -o dist\unlockfps_7.3.exe
```

## 项目结构

```text
dist/unlockfps_7.3.exe   主程序（TDM-GCC x64 静态编译，控制台子系统）
src/main.cpp             主程序源码（已精简启动文案）
src/inireader.h          INI 解析头文件（上游）
LICENSE                  MIT License（Copyright (c) 2024 RiceCake，沿用上游许可）
CHANGELOG.md             版本更新日志与评测记录
```

## 免责声明与已知限制

- 本项目仅供学习、研究与个人使用；修改游戏进程可能违反游戏用户协议并带来账号风险，使用后果由使用者自行承担。
- 本项目与米哈游 / MCHOSE 等官方无关，非官方工具。
- 仅支持 Windows x64；仅针对《原神》PC 端。
- 工具不含自动更新，游戏后续更新后特征码可能失效，需等待适配。
- 构建产物缺少 ASLR/NX 加固与数字签名；如在意安全性，建议自行审计源码后重新编译。

## 致谢与许可

- 上游项目：[xiaonian233/genshin-fps-unlock](https://github.com/xiaonian233/genshin-fps-unlock)（MIT）
- 原作者与致谢：RiceCake、winTEuser、34736384、Euphony_Facetious
- 本项目基于 MIT License 开源，详见 [LICENSE](LICENSE)。
