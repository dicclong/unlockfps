# unlockfps 7.3 · 原神帧率解锁（TDM-GCC 重编译版）

> Windows 命令行小工具：通过特征码扫描定位游戏内的 FPS 变量，并向游戏进程注入一段 shellcode，绕过原神默认的 60 帧上限（默认目标 120 帧）。

本仓库是 [xiaonian233/genshin-fps-unlock](https://github.com/xiaonian233/genshin-fps-unlock)（MIT）的 7.3 重编译版本：版本横幅更新为 7.3，改用 TDM-GCC 静态编译，**不再依赖 VC++ 运行库**，单文件即可运行。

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
- **隐藏控制台**：`fps_config.ini` 中 `hide=1` 时启动后自动隐藏窗口；缺少 `hide` 项时首次启动会自动补写 `hide=0`。
- **自动配置游戏路径**：首次运行且没有配置文件时，等待手动启动游戏（`YuanShen.exe` 或 `GenshinImpact.exe`），记录路径并生成配置；配置里的路径失效时自动重新进入配置流程。
- **防重复启动**：检测到游戏已在运行时会提示先关闭游戏，避免手动启动导致解锁失效。
- **进程优先级**：启动游戏后将其优先级设为 `HIGH_PRIORITY_CLASS`。
- **参数透传**：快捷方式里附加的命令行参数会原样传给游戏（例如 `-popupwindow`）。
- **零运行库依赖**：仅导入 `KERNEL32.dll`、`USER32.dll`、`msvcrt.dll`，干净系统可直接运行。

## 快速开始

1. 下载 [`dist/unlockfps_7.3.exe`](dist/unlockfps_7.3.exe)（或 Release 附件），放到任意目录（不必放进游戏目录）。
2. 确保游戏已完全退出，以**管理员身份**运行 `unlockfps_7.3.exe`。
3. 首次运行：程序提示等待游戏启动，此时手动打开一次游戏；程序会记录游戏路径并接管启动。游戏关闭后配置写入同目录 `fps_config.ini`。
4. 之后每次只需先关游戏 → 管理员运行解锁器，由解锁器启动游戏；**解锁器运行期间不要关闭**。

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

## 版本对比评测：7.3 vs 6.7

对比对象：本仓库 `unlockfps_7.3.exe`（`D:\DeepBao\unlockfps_7.3.exe`）与桌面的 `unlockfps_6.7.exe`（SHA256 与上游 6.7 发行版一致）。

| 项目 | 6.7（桌面版） | 7.3（本仓库） |
| --- | --- | --- |
| 文件大小 | 54,784 字节 | 817,664 字节 |
| SHA256 | `2a56cc34869457c692b5c98bf1464204d9b1f9815c3bb83c0077e273545e02af` | `6f260c627139b76346b4b6768fe10add74b0dc5cc9fa48301631374e2331a765` |
| 编译工具链 | MSVC v143（上游 Release 6.7） | TDM-GCC 4.9.2 / 5.1.0（MinGW-w64，静态链接 libstdc++ / libgcc / winpthreads） |
| PE 编译时间 | 2026-07-02 09:45:24 UTC | 2026-12-16 09:21:52 UTC |
| 运行库依赖 | `MSVCP140.dll`、`VCRUNTIME140.dll`、`VCRUNTIME140_1.dll`、`api-ms-win-crt-*` | 无（仅 `KERNEL32.dll`、`USER32.dll`、`msvcrt.dll`） |
| ASLR / DEP 标志 | 有（DllCharacteristics `0x8160`：ASLR、高熵 ASLR、NX、Terminal Server Aware） | 无（DllCharacteristics `0x0`：未标记 ASLR/NX/高熵；64 位系统默认强制 DEP，但未启用 ASLR） |
| 版本横幅 | `FPS解锁 好用的话点个star吧 6.7` | `FPS解锁 好用的话点个star吧 7.3` |
| 内嵌特征码（AOB） | `8B 0D ?? ?? ?? ?? EB ?? 33 C0` | `8B 0D ?? ?? ?? ?? EB ?? 33 C0`（同 6.7） |
| 数字签名 | 无 | 无 |

**结论**

- 7.3 相对 6.7 是**换工具链重编译 + 版本横幅更新**：功能文案、配置项、热键逻辑与 6.7 一致，未发现新增功能或删减功能。
- 实际收益是**去掉 VC++ 运行库依赖**，在没有装 VC++ 2015-2022 运行库的机器上也能直接跑；代价是体积从 54 KB 涨到 800 KB，并且 PE 头缺少 ASLR/NX 标志（安全加固弱于 MSVC 构建）。
- 两者都没有版本资源信息和数字签名，杀毒软件/SmartScreen 可能提示未知发布者。

## 与上游 7.3 的关系（重要）

上游在 2026-12-16 发布 7.3 的唯一代码改动，是把特征码从

```text
8B 0D ?? ?? ?? ?? EB ?? 33 C0
```

替换为适配新版游戏 `.text` 节的新特征码

```text
8B 05 ?? ?? ?? ?? C3 CC CC CC CC CC CC CC CC CC 89 0D ?? ?? ?? ?? C3
```

而本仓库的 `unlockfps_7.3.exe` 内嵌的特征码**仍然是 6.7 的旧特征码**，未包含上游 7.3 的签名更新：在需要新特征码的游戏版本上可能扫描失败并提示“过期了，去github催更”，此时请改用 [上游 7.3 发行版](https://github.com/xiaonian233/genshin-fps-unlock/releases/tag/7.3)。

> 说明：制作本版本时提到的改动说明文件未在 DeepSeek 相关目录中找到，以上结论来自对 7.3 与 6.7 两个 exe 的静态对比（PE 头、导入表、字符串、内嵌特征码）以及上游 7.3 的提交 diff，未运行游戏做实测。

## 工作原理（简述）

1. `CreateProcessA` 启动游戏并等待其主模块加载。
2. 读取游戏进程 `.text` 节到本地，用 AOB 特征码定位 FPS 相关函数，再计算 FPS 变量的实际地址。
3. 通过 `VirtualAllocEx` + `WriteProcessMemory` + `CreateRemoteThread` 向游戏进程注入 shellcode；shellcode 在游戏进程内每 500 ms 读取解锁器的目标帧率并同步写入。
4. 独立热键线程轮询按键，调整目标帧率并写回 `fps_config.ini`。

## 项目结构

```text
dist/unlockfps_7.3.exe   主程序（TDM-GCC x64 静态编译，控制台子系统）
LICENSE                   MIT License（Copyright (c) 2024 RiceCake，沿用上游许可）
CHANGELOG.md              7.3 重编译版改动与评测记录
```

## 免责声明与已知限制

- 本项目仅供学习、研究与个人使用；修改游戏进程可能违反游戏用户协议并带来账号风险，使用后果由使用者自行承担。
- 本项目与米哈游 / MCHOSE 等官方无关，非官方工具。
- 仅支持 Windows x64；仅针对《原神》PC 端。
- 工具不含自动更新，游戏更新后特征码可能失效，需等待上游适配。
- 构建产物缺少 ASLR/NX 加固与数字签名；如在意安全性，建议使用上游 MSVC 构建或自行审计源码后编译。

## 致谢与许可

- 上游项目：[xiaonian233/genshin-fps-unlock](https://github.com/xiaonian233/genshin-fps-unlock)（MIT）
- 原作者与致谢：RiceCake、winTEuser、34736384、Euphony_Facetious
- 本项目基于 MIT License 开源，详见 [LICENSE](LICENSE)。
