# 全新 Windows 安装 ME-80 USB 接入环境

[通信基础](README.md) · [接入、独占和释放](windows-usb-access.md) · [录音启动](../audio/audio-stream-analysis.md#windows-采集的启动与停止)

本页仅适用于 Windows 11 x64 上直接访问 USB 的自研程序。使用官方驱动经 WASAPI 录放时，跳过本页和临时重定向，见[选择接入方式](../audio/audio-stream-analysis.md#选择一种调度方式)。以下步骤只需要本目录、Windows 自带工具和两份可下载的软件包。无需已有项目源码、固定盘符、Android Studio、AVD、Android 系统镜像或运行模拟器。这里不提供 Roland ASIO 或系统通用声卡。Windows on ARM、32 位进程和其他 UsbAssist 版本未验。

## 先认清三个组件

| 组件 | 用途 | 留存时间 |
|---|---|---|
| Google 的 Android_USB_Assistant.inf 与同名 .cat | 给代理 `USB\VID_18D1&PID_D400` 选择 Windows 自带的 WinUSB，接口 GUID 为 `{9f543223-cede-4fa3-b376-a25ce9a30e74}` | 安装包留在 Driver Store，代理节点只在会话中出现 |
| UsbAssist.inf、usbassist.cat、UsbAssist.sys | 注册系统启动的内核驱动 UsbAssist，提供 [控制句柄](windows-usb-access.md#临时会话) | 安装后常驻，关闭控制句柄只结束本次重定向 |
| libusb-1.0.dll | 64 位应用通过 WinUSB 操作真实 ME-80 的端点 | 随程序放置，不注册为服务 |

这两份 Google INF 都来自 **Android Emulator 的 Windows 包**。SDK Manager 中的 Google USB Driver（手机 ADB 驱动）用途不同。不要把代理 INF 指派给 Roland 的 `0582:0178`。若已有原生 WinUSB 能访问所需端点，可跳过代理安装，直接配 libusb 并验证。

## 1 获取固定版本

在 [Google Emulator 存档](https://developer.android.com/studio/emulator_archive)查看[许可](https://developer.android.com/studio/terms)，选择 Windows 64-bit 的 [37.3.10 Stable](https://developer.android.com/studio/releases/emulator)，Build 16970787。另取 [libusb 1.0.30 的 Windows 二进制](https://github.com/libusb/libusb/releases/tag/v1.0.30)。下方直链和散列可用于手工下载或环境复建。Google ZIP 为 456,613,348 B，libusb 7z 为 7,484,182 B。

在一台新机器上，确认许可后以 **64 位管理员 PowerShell** 运行。各段沿用同一窗口。以下命令在 Program Files 新建一个专用目录。若目录已存在，先检查是否是上次已验证的文件，避免覆盖。安装阶段断开效果器并退出占用 USB 的程序。

```powershell
$ErrorActionPreference = 'Stop'
if (-not [Environment]::Is64BitProcess -or $env:PROCESSOR_ARCHITECTURE -ne 'AMD64') { throw 'Use x64 PowerShell' }
$admin = [Security.Principal.WindowsPrincipal]::new([Security.Principal.WindowsIdentity]::GetCurrent())
if (-not $admin.IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)) { throw 'Administrator required' }
$root = Join-Path $env:ProgramFiles 'ME80-USB-16970787'
if (Test-Path -LiteralPath $root) { throw 'Inspect existing directory before proceeding' }
New-Item -ItemType Directory -Path $root | Out-Null
$zip = Join-Path $root 'emulator-windows_x64-16970787.zip'
$lib = Join-Path $root 'libusb-1.0.30.7z'
curl.exe -fL --retry 2 -o $zip 'https://dl.google.com/android/repository/emulator-windows_x64-16970787.zip'
if ($LASTEXITCODE -ne 0) { throw 'Emulator download failed' }
curl.exe -fL --retry 2 -o $lib 'https://github.com/libusb/libusb/releases/download/v1.0.30/libusb-1.0.30.7z'
if ($LASTEXITCODE -ne 0) { throw 'libusb download failed' }
```

如直链变化，按版本、文件名和下方 SHA-256 从官方存档找同一包。已有 SDK 时通常在 `%LOCALAPPDATA%\Android\Sdk\emulator\drivers`，也可从 [SDK Manager](https://developer.android.com/studio/intro/update) 查询实际 SDK Location。命令行 [sdkmanager](https://developer.android.com/tools/sdkmanager) 的包名是 `emulator`，它可能安装不同版本。以 `emulator\source.properties` 中 Pkg.Revision 和 Pkg.BuildId 为准。新版缺驱动或散列不同时，不要沿用本页的版本结论。

## 2 校验和解包

离线配置时可携带上面两个原始包，跳过下载，重新指定 `$root`、`$zip`、`$lib`。安装需要二进制文件，本目录只提供获取和校验方法。

```powershell
function Confirm-Me80File([string]$Path, [string]$Expected) {
    if ((Get-FileHash -LiteralPath $Path -Algorithm SHA256).Hash -ne $Expected) { throw "SHA-256 mismatch: $Path" }
}
Confirm-Me80File $zip 'd069eab462ea1da4a18e21b0887c4f95ea240ffba26a1760db056a6f1b0c0338'
Confirm-Me80File $lib '7fb1dfec805b97983763d7d0ae244320da12add1003d4249c96cc4d586398c79'
$drv = Join-Path $root 'emulator\drivers'
$usb = Join-Path $root 'libusb'
New-Item -ItemType Directory -Path $usb | Out-Null
tar.exe -xf $zip -C $root emulator/drivers emulator/source.properties emulator/LICENSE emulator/NOTICE.txt
if ($LASTEXITCODE -ne 0) { throw 'Cannot extract Emulator files' }
tar.exe -xf $lib -C $usb
if ($LASTEXITCODE -ne 0) { throw 'Cannot extract libusb' }
Get-Content -LiteralPath (Join-Path $root 'emulator\source.properties')
$files = 'Install_Drivers.bat','Android_USB_Assistant_Install.bat','UsbAssist_Install.bat',
         'Android_USB_Assistant.inf','Android_USB_Assistant.cat','UsbAssist.inf','usbassist.cat','UsbAssist.sys'
foreach ($name in $files) {
    if (-not (Test-Path -LiteralPath (Join-Path $drv $name) -PathType Leaf)) { throw "Missing $name" }
}
foreach ($name in 'Android_USB_Assistant.cat','usbassist.cat','UsbAssist.sys') {
    $sig = Get-AuthenticodeSignature -LiteralPath (Join-Path $drv $name)
    $sig | Select-Object Path,Status,@{Name='Publisher';Expression={$_.SignerCertificate.Subject}}
    if ($sig.Status -ne 'Valid') { throw "Signature check failed: $name" }
}
$sysHash = '15FBD6822CDCA1F43BDDAF1D04A900D9C6BB47131F645F24FC1F53DF83F06D93'
Confirm-Me80File (Join-Path $drv 'UsbAssist.sys') $sysHash
$dll = Join-Path $usb 'MinGW64\dll\libusb-1.0.dll'
Confirm-Me80File $dll '5BD409849825009B6FE25861A6147F76D256AAB248F07049D78387E3BFF12D94'
```

该版本两个 CAT 的预期签名依次为 Google LLC、Microsoft Windows Hardware Compatibility Publisher，SYS 为 Google LLC。[CAT 文件](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/catalog-files)用于校验驱动包，保留原始相对位置。若系统 tar 不支持 7z，可用 [7-Zip](https://www.7-zip.org/) 将已校验包解到 $usb，继续检查目录和 DLL。不要在签名或散列失败时继续安装。

## 3 首次安装

先执行下面两条只读命令。新机无服务时 sc.exe 报 1060 属预期。若已存在任一组件，先按第 4 节核验，不要重复执行总安装脚本。

```powershell
sc.exe query UsbAssist
pnputil.exe /enum-drivers | Select-String 'android_usb_assistant\.inf' -Context 1,6
```

确认两项均不存在时才执行。批处理调用相对路径，工作目录必须是 drivers。Android_USB_Assistant_Install.bat 先调用 PnPUtil 安装代理 INF。UsbAssist_Install.bat 再用 SetupAPI 安装 UsbAssist.inf 的 DefaultInstall 节并启动服务。后者若发现旧服务会尝试停止并删除它。前者可能吞掉错误码，必须分开验收。

```powershell
Push-Location -LiteralPath $drv
try {
    cmd.exe /d /c .\Install_Drivers.bat
    if ($LASTEXITCODE -ne 0) { throw 'Driver installation returned an error' }
} finally {
    Pop-Location
}
```

若 Windows 要求重启，重启后再验证。仅代理 INF 缺失时可用管理员命令 `pnputil.exe /add-driver "$drv\Android_USB_Assistant.inf" /install`。仅服务缺失时在已校验的 drivers 目录运行 `.\UsbAssist_Install.bat`。已存在但停止时先核对版本与路径，再用 `sc.exe start UsbAssist`。遇到加载失败时先排查原因。

## 4 验收环境

```powershell
sc.exe qc UsbAssist
sc.exe query UsbAssist
pnputil.exe /enum-drivers | Select-String 'android_usb_assistant\.inf' -Context 1,6
Get-FileHash -LiteralPath "$env:SystemRoot\System32\drivers\UsbAssist.sys" -Algorithm SHA256
pnputil.exe /enum-devices /connected /deviceid 'USB\VID_18D1&PID_D400'
```

- **服务**　TYPE = 1 KERNEL_DRIVER，START_TYPE = 1 SYSTEM_START，STATE = 4 RUNNING。已安装 SYS 与第 2 节散列一致。指定包的 UsbAssist.inf 版本 10.14.26.721。
- **代理包**　原始名称 android_usb_assistant.inf，Google，USBDevice，版本 13.54.20.543。记录这一台机器分配的 oem 编号。尚未接管时代理设备应不存在。
- **进程**　用 x64 应用。把已校验的 DLL 放到应用自己的 EXE 旁，或用绝对路径加载。无需全局 PATH、JAVA_HOME、ANDROID_HOME、注册 DLL 或向 System32 复制 libusb。使用 C + MinGW64 时头文件为 `libusb\include\libusb.h`，导入库为 `libusb\MinGW64\static\libusb-1.0.dll.a`。动态加载可调用 libusb_get_version，前三个 uint16 应依次为 1、0、30。

## 5 首次连接与退回

1. ME-80 独立供电，接直连数据线。用 `pnputil.exe /enum-devices /connected /deviceid 'USB\VID_0582&PID_0178' /services` 记录实例 ID、驱动名、服务和问题码。不要求原服务为 RDID1142。无绑定时记录实际状态，无需预装 Roland 驱动。
2. 按[唯一设备核对与接管](windows-usb-access.md#选择唯一设备)实现客户端。在代理会话中核对 WinUSB 和真实 USB 描述符。完成[首次只读查询](windows-usb-access.md#首次只读查询)后再允许编辑。
3. 按[会话退出顺序](windows-usb-access.md#临时会话)关闭，在相同端口复查代理消失、原设备回归。与本次启动前比对。若驱动状态有变化，检查 Windows 自动安装记录。随后才做[音频启动](../audio/audio-stream-analysis.md#windows-采集的启动与停止)。

## 失败与回退

| 现象 | 处理 |
|---|---|
| 找不到服务，或服务虽在却没有代理包 | 按第 3 节区分缺项。用 sc.exe，避免 PowerShell 将 sc 解释成其他命令 |
| 服务启动被拒或签名异常 | 检查管理员权限、系统事件、CodeIntegrity 和 `%SystemRoot%\inf\setupapi.dev.log`。保留系统安全设置，不强制加载 |
| 代理未出现、出现多个设备、端口不一致 | 关闭本次控制句柄，等原设备重新枚举。确认端口、代理包、占用和原绑定后再试。不要用总线 1 猜测多 Hub 电脑的目标 |
| 代理出现但应用找不到 ME-80 | 检查进程位数、DLL、WinUSB 服务和真实描述符。代理 VID/PID 不用于 libusb 打开真实设备 |
| 退出后原实例未回归 | 停止重试，先关闭所有相关应用。确认没有未保存操作后再重新插接，核对 PnP 记录 |

正常退出无需卸载。整机回退只处理本次新增、且没有其他程序依赖的组件。断开代理并关闭使用者后，在驱动原目录以管理员运行 `.\UsbAssist_Install.bat -u`。此版本只请求停止和删除服务，不清除代理 INF，也不保证删除 SYS。若确需撤销代理包，先按 [PnPUtil 语法](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax)核对 Google、原始 INF 和实际发布名，再用 `pnputil.exe /delete-driver oemNN.inf`（替换 NN），不要用 /force 或误删 Roland 包。按系统提示重启，再复查服务与包。

⚪ 空白系统、无原驱动或多根 Hub 环境下的完整安装路径未验证。多根 Hub 不适用本规格的自动接管条件。
