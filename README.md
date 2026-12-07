# BBKS18e-UEFI
UEFI for vivo S18e(MT6886)
# vivoS18E-UEFI

在 **vivo S18E**（MediaTek MT6886 / 天玑 7200）上启动 UEFI 固件。

最终目标是让设备运行 **Windows on ARM PE**。

![状态](https://img.shields.io/badge/status-WIP-yellow)
![平台](https://img.shields.io/badge/SoC-MT6886-blue)
![架构](https://img.shields.io/badge/arch-AArch64-green)

---

## 这是什么

vivo S18E 出厂运行 Android，没有官方的 UEFI 固件。本项目的目标是用
[TianoCore EDK2](https://github.com/tianocore/edk2) 构建一个可以刷入
`boot` 分区的 UEFI 固件，让设备能够引导标准 ARM64 UEFI 应用 ——
包括 Windows PE、各种 Live 系统、以及 EFI Shell。

刷入方式与刷 Android 内核相同：`fastboot flash boot_a`。**不需要**解锁
bootloader 之外的任何改动，也不修改 `dtbo` / `lk` / `preloader` / `vbmeta`。

---

## 当前状态

| 子系统 | 状态 | 说明 |
|---|:---:|---|
| 启动链 | ✅ | LK → BootShim → PrePi → DXE → BDS → UiApp / Shell |
| UEFI Shell | ✅ | 可正常进入并执行命令 |
| UEFI Setup (UiApp) | ✅ | 可进入并显示菜单 |
| 打包签名 | ✅ | header v4 + LZ4 legacy + AVB SHA256_RSA2048 |
| 显示 | ⚠️ | 文字清晰，但整体水平偏移约 108 px |
| 按键 | ❌ | SPMI 读取可用，按键状态未通 |
| USB 主机 | ❌ | xHCI 控制器上电正常，未枚举到设备 |
| 内部存储 (UFS) | ❌ | 未实现 |
| WinPE | ⏸ | 未测试 |

> ⚠️ 这是一个**实验性**项目。当前版本可以进入 UEFI 环境，但按键与 USB
> 尚未完全可用，因此**还不能真正安装操作系统**。

---

## 硬件规格

| 项目 | 参数 |
|---|---|
| 设备 | vivo S18E（型号 PD2334） |
| SoC | MediaTek MT6886 / 天玑 7200 |
| CPU | 2× Cortex-A715 + 6× Cortex-A510（ARMv8.2-A, AArch64） |
| 屏幕 | 1080 × 2400 AMOLED |
| 内存 | LPDDR5 |
| 存储 | UFS 3.1 |

---

## 快速开始

### 前置要求

- Linux 构建环境（推荐 WSL2 Ubuntu 22.04+）
- `aarch64-linux-gnu-gcc` 交叉编译工具链
- Python 3.8+（打包脚本用）
- 已解锁 bootloader 的 vivo S18E
- Windows 上用 `fastboot` 刷入

### 1. 获取源码

本项目**不包含**上游 EDK2（体积约 94 MB，标准代码无改动），需要单独克隆：

```bash
git clone https://github.com/<your-username>/vivoS18E-UEFI.git
cd vivoS18E-UEFI

# 上游 EDK2
git clone https://github.com/tianocore/edk2.git Common/edk2
cd Common/edk2 && git checkout edk2-stable202311 && cd ../..
```

### 2. 安装工具链

```bash
sudo apt update
sudo apt install -y gcc-aarch64-linux-gnu python3 python3-pip
```

### 3. 构建

```bash
bash build-s18e.sh
```

产物：

```
Build/boot-vivoS18E-s18e-avb.img     # 可刷镜像，100,663,296 字节
```

构建过程会自动完成：

1. EDK2 编译（GCC5 / AArch64 / RELEASE）
2. FD 生成（基址 `0x49000000`，8 MiB）
3. 前置 BootShim（288 字节）
4. LZ4 legacy 压缩
5. AVB SHA256_RSA2048 签名（AOSP testkey）
6. **round-trip 自检** + **AVB 验证**

任何一步失败都不会产出镜像。

### 4. 刷入

```bash
adb reboot bootloader
fastboot flash boot_a Build/boot-vivoS18E-s18e-avb.img
fastboot reboot
```

**只刷 `boot_a`。** 不要刷 `dtbo` / `lk` / `preloader` / `vbmeta`。

### 5. 回滚

```bash
# 用你自己的原厂 boot 备份
fastboot flash boot_a <你的原厂boot备份>.img
```

> 刷机前**务必备份原厂 `boot_a`**：
> ```bash
> adb shell su -c "dd if=/dev/block/by-name/boot_a of=/sdcard/boot_a.img"
> adb pull /sdcard/boot_a.img
> ```

---

## 项目结构

```
Platform/Vivo/
  vivoS18EPkg/          平台包 - DSC/FDF/ACPI/引导策略
  vivoS18EPkg/AcpiTables/   ACPI 表（移植自其他 MTK 平台）
  RenegadePkg/          参考平台

Silicon/MediaTek/
  MT6886Pkg/            SoC 包 - MT6886 专用驱动
    Drivers/Mt6886XhciDxe/     USB xHCI（IPPC 上电 + 主机模式）
    Library/KeypadDeviceImplLib/  按键
    Library/PlatformPrePiLib/     早期初始化、MDP 探测、framebuffer
  MediaTekPkg/          通用 MTK 驱动与库
    Drivers/SimpleFbDxe/        帧缓冲（多层支持）
    Drivers/WatchDogDxe/        看门狗
    Library/MtkSpmiLib/         SPMI 主机控制器
    Library/MtkPstoreLib/       pstore/ramoops 日志
    Library/PlatformBootManagerLib/  BDS 引导策略

BootShim/               ARM64 UEFI BootShim
Tools/                  打包脚本（boot.img v4 + LZ4 + AVB）
docs/                   技术文档
```

---

## 技术文档

| 文档 | 内容 |
|---|---|
| [docs/REPORT-FINAL.md](docs/REPORT-FINAL.md) | **完整技术报告** — 现状、根因分析、硬件参数、剩余问题 |
| [docs/REPORT-ARCHIVE.md](docs/REPORT-ARCHIVE.md) | 早期技术全景报告 |
| [docs/REPORT-ADAPT.md](docs/REPORT-ADAPT.md) | 适配现状核对与执行计划 |

---

## 关键技术点

### 显示：GOP 只写第一层

MTK 的显示控制器（MDP）支持多层合成，而 EDK2 的
`EFI_GRAPHICS_OUTPUT_PROTOCOL` 只描述单层缓冲区。

```
GOP->Mode.FrameBufferBase = 0xFE20F000
GOP->Mode.FrameBufferSize = 0x9F6000   ← 只描述 1 层
LK 实际分配窗口            = 0x1DF0000   ← 3 层
```

如果 MDP 扫描的不是 layer 0，画面就完全不可见 —— 固件其实在正常运行，
但看起来像死机。

**解决**：`SimpleFbDxe` 在每次 `Blt` 之后，把**脏矩形**复制到其余各层。
必须只复制脏矩形，整层复制会导致 Shell 每画一个字符搬运 20 MB。

### 看门狗：ExitBootServices 时被重新使能

```c
if (WorkingTimer) WatchdogPing ();
else              WatchdogEnable ();   // ← bug
```

该回调挂在 `EVT_SIGNAL_EXIT_BOOT_SERVICES` 上，Shell 启动时触发，
看门狗被重新打开，30 秒后复位。表现为"启动后几十秒重启"。

**解决**：改为 `WatchdogDisable()`，并用 1 秒周期定时器重复关闭。

### SPMI：MTK PMIC 总线

MT6886 的 PMIF 基址是 **`0x1C804000`**（不是其他 MTK 平台常见的 `0x1C01A000`）。

```
SWINF 通道 2 偏移  0x800 + 0x40×2 = 0x880
ACC    +0x00      WDATA +0x04
RDATA  +0x14      VLD_CLR +0x24     STA +0x28

命令字 = (3 << 30) | (usid << 24) | addr
写命令  = 上述 | BIT29
```

MT6363 PMIC 的 SPMI USID = **4**。

### 帧缓冲参数

| 参数 | 值 |
|---|---|
| 基址 | `0xFE20F000` |
| 分辨率 | 1080 × 2400 |
| 层数 | 3 |
| 每层大小 | `0x9E3400`（1080 px stride） |

---

## 已知问题

### 1. 显示水平偏移约 108 px

文字清晰但整体右移。**这不是 pitch 问题** —— pitch 错误会表现为逐行斜切，
而当前是整体平移。

`108 px × 4 B/px = 432 B = 0x1B0`，最可能是 MDP 扫描起点与实际写入基址
之间相差这些字节。

**待验证方案**：把标定卡按 `base` / `base+0x1B0` / `base-0x1B0` 画三段不同颜色，
哪段居中即可定位。

### 2. 按键未通

已确认（通过反汇编厂商内核模块）：

| 键 | 状态寄存器 | 位 | 中断使能寄存器 | 使能位 |
|---|---|---|---|---|
| 电源 | `0x001E` | bit0 | `0x090F` | 常开 |
| Home / 音量下 | `0x001E` | bit1 | `0x090F` | bit0 |

SPMI **读**已验证可用（多个寄存器返回不同值）。但按键仍无反应，
剩余可能：

- SPMI **写**从未验证成功（`0x090F` 解屏蔽可能实际未写入）
- 厂商 `regmap` 层可能有地址转换
- 需要更完整的中断初始化序列

**下一步**：先验证 SPMI 写 —— 选一个安全寄存器写入后读回比对。

### 3. USB 主机模式未枚举

xHCI 控制器上电成功（`CAPLEN 0x20 / VER 0x0110 / ALIVE`），但枚举不到设备。

**注意**：用普通数据线连接电脑时，设备处于 **device 模式**，
物理上不可能枚举键盘或 U 盘。**必须使用 OTG 转接线**。

此外，MTK xHCI 主机模式需要 PMIC 提供 **VUSB 3.3 V**，
当前驱动尚未实现这部分供电控制。

### 4. UFS 未实现

Windows PE 安装程序看不到内部存储，因为 ACPI DSDT 中缺少 UFS 控制器节点，
`storufs.inf` 没有可绑定的对象。

需要添加：

```
Device (UFSH) {
    Name (_HID, "ACPI\CC_010901")
    ...
}
```

地址需从本机设备树确认，不能照抄其他平台的 `0x16800000`。

---

## 贡献

欢迎提交 Issue 和 PR，特别是以下方向：

- **显示偏移定位** —— 三色标定卡方案
- **SPMI 写验证** —— 最简单但最关键的一步
- **USB 供电** —— 从 PMIC 开启 VUSB 3.3V
- **UFS ACPI 节点** —— 让 WinPE 能识别内部存储
- **其他 MTK 平台适配** —— 本项目的 MTK 通用部分可复用到天玑 7000/8000 系列

---

## 免责声明

本项目仅供**学习、研究与互操作性目的**。

- 刷机可能导致设备变砖、数据丢失、保修失效 —— **风险自负**
- 本项目不包含任何厂商专有代码或二进制
- 与 vivo、MediaTek 无隶属或授权关系
- 相关商标归各自所有者所有

在**你自己的设备**上测试前，请确保已经备份原厂 `boot` 分区。

---

## 许可

- 本项目自研代码：[MIT](LICENSE)
- 基于 TianoCore EDK2 的部分：[BSD-2-Clause-Patent](https://github.com/tianocore/edk2/blob/master/License.txt)
