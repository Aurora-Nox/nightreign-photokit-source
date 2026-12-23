# Nightreign PhotoKit · 黑夜君临摄影工具包

**简体中文** · [English guide](README.en.md)　|　[下载组件](#downloads) · [组装与编译](#build) · [第一次拍摄](#shoot) · [排错](#help)

想自由选 Boss、暂停战斗拍照，或录制一段移动镜头？这个 Windows 中文启动器把 **Boss Arena**、**ME3** 和 **crittercam** 放在一个操作流程里。只想练习 Boss 的玩家可以跳过相机步骤。

> **下载前先看**　这里提供 1.0.8 启动器的源码、编译脚本和教程。点击 GitHub 的 **Code → Download ZIP** 得到的是源码。要生成 `启动工具包.exe`，还需要从原作者处下载组件，再按下文编译。仓库没有整合包、游戏文件、汉化资源或第三方安装程序。

![PhotoKit 1.0.8 启动器，顶部选择游戏，中部依次为检查环境、Boss 练习场、奖励闯关和打开相机](docs/launcher.png)

*上图由启动器的内置渲染功能生成。游戏路径为空时，点击右侧「选择游戏…」。*

| 你想做什么 | 在上图中选择 | 下一步 |
| --- | --- | --- |
| 自由选 Boss、练习或摄影 | **② Boss 练习场（推荐拍摄）** | 进入圆桌厅堂。需要自由镜头或相机选 Boss 时，再点 **③** |
| 连续挑战、解锁奖励 | **奖励闯关（Boss Rush）** | 走 Progression 流程。相机的选 Boss 功能请切回 Sandbox |

**仅限离线使用。** 先备份原版存档，确认游戏版本与 Mod 兼容。启动器向 ME3 请求离线模式。若无法确认游戏已离线、反作弊未在运行，请退出，不要加载相机或进入联机模式。更新游戏后请重新检查兼容性。

<a id="downloads"></a>
## 1. 下载源码和组件

准备 Windows x64、拥有 Steam 版《艾尔登法环 黑夜君临》的账号，以及能运行本地脚本的 PowerShell。先从 [GitHub 下载源码 ZIP](https://github.com/Aurora-Nox/nightreign-photokit-source/archive/refs/heads/main.zip)，完整解压，找到 **`PhotoKit.cs` 与 `build.ps1` 同在的目录**。

下面列出方便核对文件名的参考版本。它们没有作为整套组合通过游戏实测。

| 下载入口 | 选哪个文件 | 怎么放 |
| --- | --- | --- |
| [Nightreign Boss Arena · PositronCannon](https://www.nexusmods.com/eldenringnightreign/mods/449?tab=files) | 选与游戏版本匹配的主包。crittercam 0.3.0 的 [Fight 说明](https://github.com/gaknippel/crittercam/blob/v0.3.0/README.md#boss-fights) 指定 **3.1.13** | 找到包含两个 `.me3` 配置的那一层，把这一层的**所有内容**放进 `components\bossarena`，保留内部目录 |
| [ME3 · v0.14.0](https://github.com/garyttierney/me3/releases/tag/v0.14.0) | 展开 **Assets**，选 `me3-windows-amd64.zip` | 把 ZIP 里的全部内容解压到 `components\me3`。打开它应当直接看到 `bin` |
| [crittercam · v0.3.0](https://github.com/gaknippel/crittercam/releases/tag/v0.3.0) | **Assets →** `crittercam_0.3.0_x64-setup.exe` | 按作者说明安装，找到安装目录，将程序及配套文件一起复制到 `components\crittercam`。不要把安装器改名为 `crittercam.exe` |
| [Microsoft Visual C++ x64](https://aka.ms/vs/17/release/vc_redist.x64.exe) | `vc_redist.x64.exe` | 可直接安装。若要让按钮 **①** 在缺失时调用安装器，编译前把它放进 `runtimes` |
| [Microsoft WebView2](https://developer.microsoft.com/microsoft-edge/webview2/#download) | **Evergreen Standalone Installer → x64** | 与上一行相同，文件名见下方。已装好两种运行库可省略整个 `runtimes` 目录 |

<a id="build"></a>
## 2. 按图摆放文件，再编译

最简单的做法是把源码目录当作工具包根目录。在 `build.ps1` 旁边新建 `components`，再建下图中的子目录。示意图列出了启动器定位的文件和主要配套文件，其他原包内容也要保留。

```text
PhotoKit/
├── PhotoKit.cs
├── build.ps1
├── components/
│   ├── bossarena/
│   │   ├── Launch NR Boss Arena (Sandbox).me3
│   │   ├── Launch NR Boss Arena (Progression).me3
│   │   └── … 其余 Mod 文件和配置引用的目录
│   ├── me3/
│   │   ├── bin/
│   │   │   ├── me3.exe
│   │   │   ├── me3-launcher.exe
│   │   │   └── me3_mod_host.dll
│   │   └── … ZIP 中的其他内容
│   └── crittercam/
│       ├── crittercam.exe
│       ├── crittercam.dll
│       └── … 其他配套文件
├── runtimes/                           可选
│   ├── vc_redist.x64.exe
│   └── MicrosoftEdgeWebView2RuntimeInstallerX64.exe
├── 说明/使用说明.txt                    可选，供「打开使用说明」读取
└── 启动工具包.exe                       编译后生成
```

1. 在资源管理器打开含 `build.ps1` 的文件夹，在地址栏输入 `pwsh` 并回车（PowerShell 7）。也可以使用允许执行本地脚本的 Windows PowerShell。
2. 先粘贴下面几行检查路径。没有输出表示这几项都存在。如果列出缺失项，先检查是否多套了一层解压目录。

```powershell
@(
  "$env:WINDIR\Microsoft.NET\Framework64\v4.0.30319\csc.exe"
  '.\PhotoKit.cs'
  '.\components\bossarena\Launch NR Boss Arena (Sandbox).me3'
  '.\components\bossarena\Launch NR Boss Arena (Progression).me3'
  '.\components\me3\bin\me3.exe'
  '.\components\me3\bin\me3-launcher.exe'
  '.\components\me3\bin\me3_mod_host.dll'
  '.\components\crittercam\crittercam.exe'
  '.\components\crittercam\crittercam.dll'
) | Where-Object { -not (Test-Path -LiteralPath $_ -PathType Leaf) }
```

3. 在同一个窗口运行以下命令，看到 `Built launcher and embedded … component checksums.` 后，双击同目录的 **`启动工具包.exe`**。移动工具包时请连同组件一起移动。

```powershell
.\build.ps1
```

<details>
<summary>源码和组件分开放，或只想做启动前自检？</summary>

在源码目录运行 `.\build.ps1 -PackageRoot 'D:\PhotoKit'`。将示例路径换成已有的、**包含** `components` 的目录。生成的程序也在该目录。下列命令在程序所在目录运行，不启动游戏。自检报告含本机路径，分享前请脱敏。

```powershell
$test = Start-Process -FilePath '.\启动工具包.exe' -WorkingDirectory (Get-Location).Path -ArgumentList '--self-test . .\self-test.txt' -Wait -PassThru
$test.ExitCode
Get-Content -LiteralPath .\self-test.txt -Encoding UTF8
```

退出码为 `0` 且首行显示 `PASS`，说明已记录文件的校验值一致，两种模式的启动参数生成正常。自检会创建一个空的 `fixture-…` 目录。

</details>

<a id="shoot"></a>
## 3. 第一次拍摄

1. **选游戏。** 先打开 Steam 并登录，退出正在运行的游戏。确认路径指向 `Game\nightreign.exe`。如果为空，在 Steam 库中右键游戏 → 管理 → 浏览本地文件，再用启动器的「选择游戏…」选中该文件。
2. **检查环境。** 点击「校验完整性」，再点 **① 检查 / 安装环境**。确认 VC++ x64 和 WebView2 都显示「已安装」。若安装器要求重启，重启后再检查。
3. **进练习场。** 点击 **② Boss 练习场（推荐拍摄）**，等角色进入圆桌厅堂。「已提交 Sandbox 启动请求」只表示启动命令已发出。
4. **接入相机。** 确认处于离线环境后点 **③ 打开中文相机**。在 crittercam 中点击 **Inject Camera**（注入相机），保持窗口开启。公开版的按钮叫「中文相机」，实际界面语言取决于你安装的版本。
5. **试拍。** 切回游戏，按 `Insert` 开启自由镜头。试着按 `W` 并移动鼠标，确认镜头可以自由移动。按 `Delete` 隐藏 HUD，用你常用的截图工具保存画面。再按一次 `Delete` 和 `Insert` 恢复。
6. **选 Boss。** 想拍战斗时，在 Sandbox 的圆桌厅堂打开 crittercam 的 **Fight** 页，搜索目标并点对应的 **Fight**。成功后角色会进入战斗场地。切换启动模式前请退出游戏。

### 相机常用按键

以下是 [crittercam 0.3.0 默认键位](https://github.com/gaknippel/crittercam/blob/v0.3.0/README.md#use)。如果你改过键位，以相机设置为准。

| 操作 | 按键 |
| --- | --- |
| 开关自由镜头 / 开关 HUD | `Insert` / `Delete` |
| 平移 / 上升、下降 / 旋转 | `W A S D` / `R F` / 鼠标或方向键 |
| 变焦 / 重置变焦 | 鼠标滚轮 / `Home` |
| 暂停或继续 / 暂停时前进几帧 | `Pause` / `End` |
| 加一个运镜节点 / 播放或停止 | `F5` / `F6` |
| 删除最后一个节点 / 清空路径 | `F7` / `F8` |

**试做一段推镜头。** 按 `Pause` 暂停，开启自由镜头，在远景按一次 `F5`。靠近 Boss，调整角度后再按一次 `F5`，按 `F6` 预览。要看到路径叠加层，请用无边框窗口或窗口模式。

<a id="help"></a>
## 4. 排错、存档和更新

| 现象 | 检查方法 |
| --- | --- |
| 找不到 `pwsh` 或提示脚本被禁止 | 可选用 [PowerShell 7](https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-windows)。检查 `Get-ExecutionPolicy -List`，按设备策略运行可信脚本，无需为本项目关闭系统安全设置 |
| `Missing .NET Framework compiler` | 检查第 2 节的 `csc.exe` 路径，确认 Windows x64 上的 .NET Framework 4.x 可用 |
| `Component tree is incomplete` | 脚本找到的候选文件不足 10 个。请解压完整组件，确认根目录和目录层级。超过这个数量也不能保证文件齐全 |
| 「缺少文件」「文件校验不符」或「没有找到该功能的校验项目」 | 对照上图恢复缺失文件。若主动更新了可信组件或补放了安装器，退出启动器并重新编译。遇到不明修改，先核实来源 |
| 已提交启动请求，却没进游戏 | 确认 Steam 已登录、游戏没有重复运行、配置文件及其引用目录都存在。点击「打开日志」，查看最新的 `launch-*.log` 中 ME3 的输出与退出码 |
| 相机没反应或找不到 Boss | 确认已到圆桌厅堂、使用 Sandbox、相机程序和 DLL 版本匹配。核对 Fight 兼容版本、注入状态和快捷键。无法确认离线状态时停止 |

**存档。** 启动器向 ME3 分别传入 `NRBossArenaSandbox.sl2` 和 `NRBossArenaProgression.sl2`，使用游戏默认存档目录。无需在工具包里手建两个存档目录。独立文件名不能替代备份。日志和上次选择的游戏路径位于 `%LOCALAPPDATA%\AuroraNightreignPhotoKit`，分享日志前请隐去个人路径。

**验证范围。** 编译时记录本地文件的 SHA-256，后续校验检查文件是否改变，无法证明下载来源可信或版本兼容。已用 ME3 v0.14.0 的 Windows 压缩包验证编译、清单、自检和界面渲染。未用完整组件组合实测游戏启动、相机或战斗。

## 许可与致谢

启动器源码采用 [MIT 许可](LICENSE)。感谢 PositronCannon、garyttierney 与 ME3 贡献者、gaknippel。第三方组件各自遵循原作者许可，请从上方原作者页面获取，勿将第三方文件随本项目再次分发。此源码版不提供 `start_protected_game.exe` 替换功能。

本工具为非官方社区项目，与 FromSoftware 和 Bandai Namco 无关联，未获其背书。游戏及相关素材归各自权利人所有。
