# Nightreign PhotoKit · English guide

[简体中文](README.md) · **English**　|　[Downloads](#downloads) · [Setup and build](#build) · [First shot](#shoot) · [Troubleshooting](#help)

Use this Chinese-language Windows launcher to practice a boss fight, frame a still, or record a moving shot in **ELDEN RING NIGHTREIGN**. It brings together Boss Arena, ME3 and crittercam. For practice without the camera or the camera’s fight picker, skip the camera steps.

> **Before you download**　GitHub’s **Code → Download ZIP** gives you the source for launcher 1.0.8, a build script and these guides. To get `启动工具包.exe`, download the components separately and build it below. This repository contains no ready-to-run bundle, game files, translations of game assets or third-party installers.

![PhotoKit 1.0.8 showing the game picker, runtime check, Sandbox, Boss Rush and camera buttons](docs/launcher.png)

*Rendered by the launcher. If the path is blank as shown, click **选择游戏…** on the right.*

| Goal | Button in the screenshot | Next step |
| --- | --- | --- |
| Choose a boss, practice or take photos | **② Boss 练习场（推荐拍摄）** (Sandbox) | Reach Roundtable Hold. Use **③** for the free camera or fight picker |
| Fight bosses in sequence for rewards | **奖励闯关（Boss Rush）** (Progression) | Follow the progression route. Switch back to Sandbox for the camera’s fight picker |

**Offline only.** Back up your regular saves and check mod compatibility with your game version. The launcher requests offline play through ME3. If you cannot confirm that the game is offline and anti-cheat is inactive, exit without attaching the camera. Never use it online. Check compatibility again after every game update.

<a id="downloads"></a>
## 1. Get the source and components

You need 64-bit Windows, a Steam account that owns the game and a PowerShell environment that permits local scripts. [Download the source ZIP](https://github.com/Aurora-Nox/nightreign-photokit-source/archive/refs/heads/main.zip), extract it fully and open the folder containing both **`PhotoKit.cs` and `build.ps1`**.

These reference versions identify the files to look for. The full combination has not been playtested.

| Original source | What to download | Where it goes |
| --- | --- | --- |
| [Nightreign Boss Arena · PositronCannon](https://www.nexusmods.com/eldenringnightreign/mods/449?tab=files) | Pick a main package compatible with your game. The crittercam 0.3.0 [Fight instructions](https://github.com/gaknippel/crittercam/blob/v0.3.0/README.md#boss-fights) specify **3.1.13** | Find the folder containing both `.me3` profiles. Copy **everything inside it** into `components\bossarena`, keeping subfolders intact |
| [ME3 · v0.14.0](https://github.com/garyttierney/me3/releases/tag/v0.14.0) | Under **Assets**, choose `me3-windows-amd64.zip` | Extract the whole ZIP into `components\me3`. You should see `bin` directly inside it |
| [crittercam · v0.3.0](https://github.com/gaknippel/crittercam/releases/tag/v0.3.0) | **Assets →** `crittercam_0.3.0_x64-setup.exe` | Follow the author’s installation steps. Copy the installed application and its companion files into `components\crittercam`. Renaming the installer to `crittercam.exe` will not work |
| [Microsoft Visual C++ x64](https://aka.ms/vs/17/release/vc_redist.x64.exe) | `vc_redist.x64.exe` | Install directly or put the installer in `runtimes` before building so button **①** can run it if missing |
| [Microsoft WebView2](https://developer.microsoft.com/microsoft-edge/webview2/#download) | **Evergreen Standalone Installer → x64** | Same as above, with the filename below. If both runtimes are already installed, skip the entire `runtimes` folder |

<a id="build"></a>
## 2. Arrange the files and build

The simplest layout uses the source folder as the package root. Create `components` next to `build.ps1` and add the subfolders below. This map highlights the files used by the launcher and their main dependencies. Keep the rest of each upstream package too.

```text
PhotoKit/
├── PhotoKit.cs
├── build.ps1
├── components/
│   ├── bossarena/
│   │   ├── Launch NR Boss Arena (Sandbox).me3
│   │   ├── Launch NR Boss Arena (Progression).me3
│   │   └── … other mod files and folders referenced by the profiles
│   ├── me3/
│   │   ├── bin/
│   │   │   ├── me3.exe
│   │   │   ├── me3-launcher.exe
│   │   │   └── me3_mod_host.dll
│   │   └── … rest of the ZIP
│   └── crittercam/
│       ├── crittercam.exe
│       ├── crittercam.dll
│       └── … other application files
├── runtimes/                           optional
│   ├── vc_redist.x64.exe
│   └── MicrosoftEdgeWebView2RuntimeInstallerX64.exe
├── 说明/使用说明.txt                    optional local help file
└── 启动工具包.exe                       created by the build
```

1. In File Explorer, open the folder containing `build.ps1`. Type `pwsh` in the address bar and press Enter for PowerShell 7. Windows PowerShell can also be used if local scripts are allowed.
2. Paste this path check. No output means the listed files exist. If a path appears, check for an extra folder introduced during extraction.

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

3. Run the following command in the same window. Look for `Built launcher and embedded … component checksums.` Double-click **`启动工具包.exe`** in that folder. If you move the launcher, move its components with it.

```powershell
.\build.ps1
```

<details>
<summary>Separate source and package folders, or run a preflight test without starting the game</summary>

From the source directory, run `.\build.ps1 -PackageRoot 'D:\PhotoKit'`. Replace the example path with an existing folder **containing** `components`. The executable will appear in that folder. Run the following from the executable’s folder. The report includes local paths, so redact it before sharing.

```powershell
$test = Start-Process -FilePath '.\启动工具包.exe' -WorkingDirectory (Get-Location).Path -ArgumentList '--self-test . .\self-test.txt' -Wait -PassThru
$test.ExitCode
Get-Content -LiteralPath .\self-test.txt -Encoding UTF8
```

Exit code `0` and a first line starting with `PASS` confirm that the recorded hashes match and launch arguments were generated for both modes. The test creates an empty `fixture-…` directory.

</details>

<a id="shoot"></a>
## 3. Take your first shot

1. **Choose the game.** Sign in to Steam and close any running instance of the game. Check that the path ends in `Game\nightreign.exe`. If blank, right-click the game in Steam → Manage → Browse local files. Use **选择游戏…** to select the executable.
2. **Check your setup.** Click **校验完整性** (verify files), then **① 检查 / 安装环境** (check or install runtimes). Look for **已安装** next to both VC++ x64 and WebView2. Restart and recheck if prompted.
3. **Enter Sandbox.** Click **② Boss 练习场（推荐拍摄）** and wait for your character to reach Roundtable Hold. **已提交 Sandbox 启动请求** only means the launcher sent the request.
4. **Connect the camera.** Once you have confirmed offline play, click **③ 打开中文相机**. In crittercam, click **Inject Camera** (注入相机) and keep the app open. The launcher button says “Chinese camera” but your copy of crittercam determines the interface language.
5. **Frame a shot.** Switch back to the game and press `Insert`. Try `W` and move the mouse to check free movement. Press `Delete` to hide the HUD, then capture the image with your usual screenshot tool. Press `Delete` and `Insert` again to restore normal play.
6. **Choose a boss.** In Sandbox at Roundtable Hold, open the **Fight** page in crittercam, search for a boss and click **Fight** beside its name. Your character should enter the arena. Exit the game before switching launch modes.

### Camera controls

These are the [crittercam 0.3.0 defaults](https://github.com/gaknippel/crittercam/blob/v0.3.0/README.md#use). Your custom bindings take precedence.

| Action | Keys |
| --- | --- |
| Toggle free camera / HUD | `Insert` / `Delete` |
| Move / rise and descend / rotate | `W A S D` / `R F` / mouse or arrow keys |
| Zoom / reset zoom | Mouse wheel / `Home` |
| Pause or resume / advance a few frames while paused | `Pause` / `End` |
| Add a dolly node / play or stop | `F5` / `F6` |
| Remove the last node / clear the path | `F7` / `F8` |

**Try a push-in.** Pause with `Pause`, enable the free camera and press `F5` on a wide shot. Move closer, adjust the angle and press `F5` again. Press `F6` to preview the move. Use borderless windowed or windowed mode to see the path overlay.

<a id="help"></a>
## 4. Troubleshooting, saves and updates

| What you see | What to check |
| --- | --- |
| `pwsh` missing or scripts disabled | [PowerShell 7](https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-windows) is an option. Check `Get-ExecutionPolicy -List` and follow your device policy for trusted scripts. Leave system security settings in place |
| `Missing .NET Framework compiler` | Check the `csc.exe` path in section 2 and the availability of .NET Framework 4.x on Windows x64 |
| `Component tree is incomplete` | Fewer than 10 candidate files were found. Check the root and extract full packages. Passing the count check does not establish completeness |
| **缺少文件** (missing), **文件校验不符** (changed) or **没有找到该功能的校验项目** (no matching entries) | Restore missing files using the map above. If you intentionally updated a trusted component or added an installer, close the launcher and rebuild. Investigate unexpected changes first |
| Request submitted but the game never opens | Check Steam sign-in, close any other instance and check both the profile and its referenced folders. Click **打开日志** (open logs) and read ME3 output and the exit code in the newest `launch-*.log` |
| Camera or boss picker unresponsive | Check Roundtable Hold, Sandbox, matching camera app and DLL versions, Fight compatibility, attachment status and bindings. Stop if you cannot confirm offline play |

**Saves.** PhotoKit requests `NRBossArenaSandbox.sl2` and `NRBossArenaProgression.sl2` from ME3 in the default game save directory. No extra save folders are needed in the package. Keep a separate backup. PhotoKit stores logs and the selected game path under `%LOCALAPPDATA%\AuroraNightreignPhotoKit`. Redact personal paths before sharing logs.

**What was checked.** The build records SHA-256 hashes of local files. Later checks can detect changes to those files, but cannot establish download authenticity or compatibility. The ME3 v0.14.0 Windows ZIP was used to test compilation, manifest verification, self-test and UI rendering. Game launch, camera behavior and combat with the full combination remain untested.

## License and credits

Launcher source is licensed under [MIT](LICENSE). Thanks to PositronCannon, garyttierney and ME3 contributors, and gaknippel. Each third-party component retains its original terms. Use the original download pages above and do not redistribute third-party files with this project. The source edition omits the `start_protected_game.exe` replacement feature.

This is an unofficial community project, unaffiliated with and not endorsed by FromSoftware or Bandai Namco. All game assets belong to their respective owners.
