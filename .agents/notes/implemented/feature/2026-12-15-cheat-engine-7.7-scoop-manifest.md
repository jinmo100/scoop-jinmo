# Agent Note: 将 Cheat Engine 7.7 手工打包加入个人 Scoop Bucket

Status: implemented

## Problem

需要把 Cheat Engine 7.7 加入 `jinmo100/scoop-jinmo`，而官方下游 Bucket 当时的 7.7 实际不可用：

- `apps/cheat-engine`（kkzzhizhou/scoop-apps）清单显示 7.7，但 URL 指向官网在线下载器，`hash` 是固定值而官网每次请求下载出的 7.7.0 安装包大小/哈希都不同（实测 6,881,504 与 6,882,688 字节、多个 SHA256）。正常更新先报 hash mismatch；`--skip-hash-check` 虽走完安装，但 `apps\cheat-engine\current` 只有 `scoop-install.json` 与 `scoop-manifest.json`，三个快捷方式都因找不到 `Cheat Engine.exe` 等报错。用 `innounp` 解该包只有 `{tmp}` 下的图片、`zbShieldUtils.dll`、`shell32.dll`、`7z.dll` 与 `install_script.iss`，没有主程序，清单的 `innosetup: true` 假设不成立。
- 官方 `extras/cheat-engine` 与 `ScoopInstaller/Binary/cheat-engine/` 只打包到 7.6（`CheatEngine74.7z`、`CheatEngine76.7z`）。
- 官网 `downloads.php` 的 Windows 下载链接每次下载换一个随机 CloudFront 文件名，文件签名 Subject 是 `Plooto Inc`，内含“Downloading your products”等推荐软件文案。手工运行安装器并选择英文后，下一步就是 RAV、VPN by RAV、Safer Web 的 Accept/Decline 页面；点 **Skip All** 拒绝全部推荐后，它把真正安装器下载到 `%LOCALAPPDATA%\Temp\is-...\CheatEngine77.exe`（34,690,856 字节），再以 `/VERYSILENT /ZBDIST` 静默安装到 `C:\Program Files\Cheat Engine`。官方页面写明无额外推荐的干净安装器只在 Patreon 提供。
- 该 `CheatEngine77.exe` 用 `innounp` 解包报 “The setup files are corrupted”，因此没有走解包，而是从官方静默安装后的 `C:\Program Files\Cheat Engine` 取文件（360 个文件，主程序 FileVersion `7.7.0.10621`，无 RAV 等推荐软件卸载项）。
- 官方 7.7 安装产物里的 `languages` 只有 `.po` 模板与 `language.ini`，没有 `zh_CN` 目录，界面默认英文。官网下载页 Translations 区另有 “Chinese translation files 7.7 (zh_CN)”（`/download/zh_CN3.zip`），解出 12 个文件，`name.txt` 为「简体中文」。
- 第一次内置中文包后通过 Scoop 快捷方式启动仍是英文：官方 `languages\language.ini` 写的是 `PreferedLanguage=*`，而本机 `Get-WinSystemLocale` 为 zh-CN、`Get-Culture`/`Get-UICulture` 为 en-US，CE 的自动选择没有落到 zh_CN；把该值显式改为 `zh_CN` 后无需任何参数即可显示中文。

## Decision

新增 `bucket/cheat-engine.json` 与 README 小节，把官方 7.7 安装产物重新打包为便携 7z 并托管在 `jinmo100/scoop-jinmo` 的 GitHub Release：

- 从 `C:\Program Files\Cheat Engine` 复制全部文件，剔除 `unins000.*`，共 357 个文件；用 7-Zip 26.06 生成 `CheatEngine77.7z`（17,598,167 字节，SHA-256 `92cf8d6239fd2165370223d83290eeb5962fe07065ceb57ea61c68d29cecf3df`）。
- Release tag 与资产：`cheat-engine-7.7` / `CheatEngine77.7z`；manifest 的 `url` 指向该资产，`hash` 使用上面的 SHA-256。
- 包名沿用 `cheat-engine`，version 取官方展示版本 `7.7`；快捷方式与 `extras` 7.6 清单一致（`Cheat Engine.exe`、`windowsrepair.exe`）。
- 不写 `checkver`/`autoupdate`：上游没有可自动跟踪的干净便携资产，官方下载 URL 还是轮换的在线安装器；后续版本需要重跑安装器、拒绝推荐软件、重新打包并手动更新 release 与 hash。
- 应用户要求，把官网 7.7 中文翻译包 `zh_CN3.zip`（SHA-256 `6c1928adc6e6bdc40b4842bb58c9bc7d1d84d0ef42a7d9c956ae3f86d3a6b9af`）解出的 `zh_CN` 目录并入归档的 `languages\zh_CN\`（12 个文件），并把 `languages\language.ini` 的 `PreferedLanguage` 从 `*` 改为 `zh_CN`，使快捷方式和直接启动都默认中文；最终重新生成 `CheatEngine77.7z`（369 文件、17,679,280 字节、SHA-256 `56a1cd8a4fc91b95f80bfb680f7aeaa46471d95d4cd70dbeaeb0f418fa10243c`），同名覆盖 Release 资产，并同步更新 manifest `hash`/notes 与 README。
- 需要其他语言时改 `language.ini` 的 `PreferedLanguage` 或用 `--LANG <locale>` 覆盖；不再依赖 `*` 自动检测。
- 安装前若同名包来自其他 Bucket，按 README 提示先 `scoop uninstall cheat-engine` 再 `scoop install jinmo/cheat-engine`，避免 source 含糊。

## Alternatives considered

### 等 `apps` 或 `extras` 上游修复

最强理由：不用自建分发，用户直接 `scoop update` 即可，也不需要在个人仓库放二进制。

不采用原因：`apps` 的 7.7 从 hash 到解包结构都坏，且这类自动更新清单未必很快修复；`extras` 当时只到 7.6。用户明确要求不再等，直接放进个人 Bucket。

### 直接复用 `apps` 的 7.7 清单（或把它抄进本仓库）

最强理由：零打包成本，版本号和 URL 立即可用，仓库不增加二进制。

不采用原因：实测装出来是空目录，快捷方式全部失败。必须换成包含真实主程序的归档。

### 在 manifest 里用 `installer` + `innosetup` 让 Scoop 跑官方在线安装器

最强理由：直接复现官方安装流程，用户拿到官方组件。

不采用原因：该安装器是带推荐软件页面的在线下载器，需要交互拒绝；`innounp` 也解不开真实安装器，Scoop 的安装器模式既无法无人值守，也可能把推荐软件带进系统，违背便携包边界。

### 从官网取“干净的”直接下载

最强理由：最接近官方认可的分发，免去自建 Release。

不采用原因：官网 Windows 入口只有轮换 CloudFront 的在线捆绑安装器，干净安装器是 Patreon 会员内容；官网 `/download/` 下常见直链均 404。

### 把归档提交进 git 仓库

最强理由：不新增 GitHub Release 这种仓库外产物，URL 简单。

不采用原因：约 17.6 MB 二进制进 git 会永久膨胀仓库历史；Release asset 同样能固定 URL 与 hash，且 manifest 更新只需改一行 URL/hash。

### 只在快捷方式追加 `--LANG zh_CN`，不改 language.ini

最强理由：不改官方语言配置文件，只影响快捷方式入口。

不采用原因：`Cheat Engine.exe` 启动器对参数透传尚未验证，直接运行 exe、Windows 修复工具等入口仍可能英文；问题根因是官方 `language.ini` 的 `PreferedLanguage=*` 在本机没有选到 zh_CN，显式设置语言配置是官方支持的机制，能覆盖所有启动入口。

### 不内置中文，让用户自行下载并放进 languages 目录

最强理由：与官方安装器落盘的文件完全一致，翻译文件由官网单独维护和分发，归档不必承担语言包版本。

不采用原因：用户明确要求把官网中文包内置；而且手工放进 Scoop 应用目录的文件下一次重装/升级就会消失，打进归档才能随包可复现。

## Consequences

- `jinmo/cheat-engine` 7.7 需要手工维护；CI 会校验 manifest，但 Excavator 不会自动升级它（无 `checkver`/autoupdate）。
- 其他 Bucket 仍会有同名 `cheat-engine` 清单；必须用 `jinmo/cheat-engine` 显式安装，并先卸载其他来源的同名包。
- 重新打包时务必拒绝所有推荐软件，只复制官方 `C:\Program Files\Cheat Engine` 中的程序文件并剔除 `unins000.*`；官网更新后需重新下载、安装、打包、重下对应版本的 zh_CN 翻译包并改 release 与 hash。
- 内置中文并修改 `language.ini` 后 version 仍是 `7.7`，但归档 hash 已变；安装旧归档的机器需要重装一次才会带上 `languages\zh_CN` 与默认中文配置（Scoop 的版本号没变，升级不会自动替换同版本归档）。

## Verification

- 最终归档内置官网 7.7 中文翻译包并把 `languages\language.ini` 设为 `PreferedLanguage=zh_CN`：`7z t CheatEngine77.7z` 通过（Files 369，Compressed 17,679,280）；SHA-256 `56a1cd8a4fc91b95f80bfb680f7aeaa46471d95d4cd70dbeaeb0f418fa10243c` 与 manifest `hash` 一致；归档内 `languages\zh_CN\` 有 12 个文件，`name.txt` 为「简体中文」。
- 官方安装目录里 `cheatengine-x86_64.exe` 等三个主程序 FileVersion 为 `7.7.0.10621`，系统卸载项只有 `Cheat Engine 7.7`（无 RAV/VPN/Safer Web）。
- manifest 通过 `python3 -m json.tool` 语法检查。
- 本地 Scoop 实测（2026-12-15）：卸载 `extras` 的 7.6 后执行 `scoop install jinmo/cheat-engine`，下载资产 hash OK、7z 解压成功、两个快捷方式创建成功；`scoop list cheat-engine` 显示 `7.7 / jinmo`，主程序 FileVersion `7.7.0.10621`。
- GitHub Actions：CI success（run 49403458237，commit `304921b`）；Excavator success（run 49404179124），未产生新提交。
- 打包后已卸载并清理官方安装器写入的 `C:\Program Files\Cheat Engine`，系统无 Cheat Engine/推荐软件卸载项或残留进程。
- 最终 Release 资产重新下载校验 SHA-256 与 manifest 一致（`56a1cd8a4fc91b95f80bfb680f7aeaa46471d95d4cd70dbeaeb0f418fa10243c`）。
- 通过 Scoop 快捷方式无参数启动（UIA 检查窗口读到「内存视图」「手动添加地址」「首次扫描」「文件(F)」等中文）验证默认中文；直接启动 64 位 exe 同样中文；关闭进程。
- 内置中文包后本地复测（2026-12-15）：同步 bucket、清缓存并卸载重装 `jinmo/cheat-engine`，hash OK；安装目录 `languages\zh_CN` 有 12 个文件、`name.txt` 为「简体中文」；用 `cheatengine-x86_64.exe --LANG zh_CN` 启动后 UIA 读到中文菜单/按钮（如「首次扫描」「内存扫描选项」「文件(F)」），随后已关闭进程。
- 内置中文包提交的 GitHub Actions：CI success（run 49407345469，commit `c031573`）；Excavator success（run 49407578789）。
- 默认中文修复后的最终本地复测（2026-12-15）：同步 bucket、清缓存并重装，下载的归档 hash OK；安装目录 `languages\language.ini` 为 `PreferedLanguage=zh_CN`、`languages\zh_CN` 有 12 个文件；无参数通过 Scoop 快捷方式启动，UIA 读到中文界面（「内存视图」「手动添加地址」「首次扫描」「文件(F)」等），随后关闭进程。
- 默认中文修复提交的 GitHub Actions：CI success（run 49411412585，commit `f723a86`）；Excavator success（run 49411633710）。
