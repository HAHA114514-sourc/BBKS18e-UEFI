因个人原因，该项目已停止开发！不再维护！

# BBKS18e-UEFI

**vivo S18E（MT6886 / 天玑 7200）UEFI 固件移植**

一个能让 vivo S18e 启动标准 ARM64 UEFI 和 Windows Linux 环境的实验性固件项目。

---

## 快速上手

1. 下载 `ed2k-mt6886.zip` 并解压
2. 按下面 [构建](#构建) 一节编译出 `boot.img`
3. `fastboot flash boot_a` 刷入
4. 开机进 UEFI

> ⚠️ **刷机前务必备份原厂 boot 分区**，见 [备份与回滚](#备份与回滚)。

---

## 当前可用状态

| 子系统 | 状态 | 说明 |
|:---|:---:|---|
| 启动链 | ✅ | LK → BootShim → PrePi → DXE → BDS → Shell |
| UEFI Shell | ✅ | 可进入，命令可执行 |
| UEFI 设置界面 | ✅ | 可进入，菜单正常显示 |
| 打包 & AVB 签名 | ✅ | header v4 + LZ4 legacy + SHA256_RSA2048 |
| 显示 | ✅ | 正常，WDDM GPU加速有但不稳定。 |
| 按键 | ✅ | SPMI 读取正常，按键状态未通 |
| 触控 | ✅ | 十点触控可用 |
| USB 主机 | ✅ | Windows和UEFI正常工作 |
| 内部存储 UFS | ✅ | UFS 2.2 正常在Windows 识别，支持高速模式 |
| Windows | ✅ | 正常 |
| WiFi 按键 电量显示 声音 | ✅ | WiFi 扬声器 麦克风 能正常使用，BT无驱动，按键电量显示均为可用。本人已不再维护这个项目，停止开发 |
**当前版本能做什么**：能进入 Windows，能使用触摸，可以当无GPU电脑使用。
**当前版本不能做什么**：虽然GPU能工作了，但是GPU不稳定 需要重启多次才能进入系统，而且容易蓝屏，因为一堆等驱动，

---

## 硬件规格

| 项目 | 参数 |
|---|---|
| 设备 | vivo S18e（PD2334） |
| SoC | MediaTek MT6886 / 天玑 7200 |
| CPU | 2× Cortex-A715 + 6× Cortex-A510 |
| 架构 | ARMv8.2-A/ARMv9, arm64 |
| 屏幕 | 1080 × 2400 AMOLED |
| 内存 | 12GB LPDDR4X |
| 存储 | 512GB UFS 2.2 |
| PMIC | MT6363（SPMI, USID 4） |
说实话这种搞WOA没意义......
---

## 构建

### 环境要求

- Linux（推荐 WSL2 Ubuntu 22.04+）
- `aarch64-linux-gnu-gcc` 交叉工具链
- Python 3.8+
- 磁盘空间 ≥ 1 GB

```bash
sudo apt update
sudo apt install -y gcc-aarch64-linux-gnu python3 python3-pip
```

### 获取上游 EDK2

本项目**不包含**上游 EDK2（约 94 MB 标准代码），需要单独克隆：

```bash
cd BBKS18e-UEFI
git clone https://github.com/tianocore/edk2.git Common/edk2
cd Common/edk2 && git checkout edk2-stable202311 && cd ../..
```

### 编译

```bash
bash build-s18e.sh
```

耗时约 5–10 分钟（首次全量编译），产物：

```
Build/boot-vivoS18E-s18e-avb.img      100,663,296 字节
```

构建脚本会自动完成并自检：

```
[1/5] EDK2 编译（GCC5 / AArch64 / RELEASE）
[2/5] BootShim（288 字节）
[3/5] FD pad 到 0x800000 + 拼接 shim
[4/5] boot.img v4 头 + LZ4 legacy 压缩 → round-trip 校验
[5/5] AVB SHA256_RSA2048 签名 → avb verify
```

**任何一步失败都不会产出镜像。**

---

## 刷入

```bash
adb reboot bootloader
fastboot flash boot_a Build/boot-vivoS18E-s18e-avb.img
fastboot reboot
```

**只刷 `boot_a`。** 不要动 `dtbo` / `lk` / `preloader` / `vbmeta`。

---

## 备份与回滚

刷之前先备份原厂 boot：

```bash
adb shell su -c "dd if=/dev/block/by-name/boot_a of=/sdcard/boot_a.img"
adb pull /sdcard/boot_a.img
```

回滚：

```bash
fastboot flash boot_a boot_a.img
```

---

## 项目结构

```
Platform/Vivo/vivoS18EPkg/        平台包
    vivoS18E.dsc / .fdf           构建描述
    AcpiTables/                   ACPI 表（移植自其他 MTK 平台）
    Drivers/                      平台专用驱动

Silicon/MediaTek/MT6886Pkg/       SoC 包
    Drivers/Mt6886XhciDxe/        USB xHCI（IPPC 上电 + 主机模式切换）
    Library/KeypadDeviceImplLib/  按键（PMIC 状态寄存器读取）
    Library/PlatformPrePiLib/     早期初始化、MDP 探测、framebuffer
    Library/MtkGpioImplLib/       GPIO
    MT6886.dsc                    SoC 描述

Silicon/MediaTek/MediaTekPkg/     MTK 通用驱动与库
    Drivers/SimpleFbDxe/          帧缓冲（多层支持）
    Drivers/WatchDogDxe/          看门狗
    Drivers/KeypadDxe/            按键驱动框架
    Library/MtkSpmiLib/           SPMI 主机控制器
    Library/MtkPstoreLib/         pstore / ramoops 日志
    Library/PlatformBootManagerLib/  BDS 引导策略
    PrePi/                        早期阶段入口

BootShim/                         ARM64 UEFI BootShim
Tools/                            boot.img 打包脚本
Conf/                             编译模板
configs/                          其他设备的配置参考
docs/                             技术报告
```

---

## 致谢

- [TianoCore EDK2](https://github.com/tianocore/edk2) — UEFI 固件框架
- [edk2-msm](https://github.com/edk2-porting/edk2-msm) — 高通/联发科设备的
  EDK2 移植工程，本项目的构建体系与部分驱动参考自这里
- Renegade Project — MTK 平台支持

---

## 免责声明

本项目仅供**学习、研究与互操作性目的**。

- 刷机可能导致**设备变砖、数据丢失、保修失效** —— 风险自负
- 本项目**不包含**任何厂商专有代码或二进制文件
- 与 vivo、MediaTek 无隶属或授权关系
- 相关商标归各自所有者所有

在**你自己的设备**上测试前，请确保已备份原厂 boot 分区。

---

## 许可

- 本项目自研代码：[MIT](LICENSE)
- 基于 TianoCore EDK2 的部分：[BSD-2-Clause-Patent](https://github.com/tianocore/edk2/blob/master/License.txt)

以上说的指旧版UEFI源代码，UEFI-pre-Windows-charger-driver-20261226.tar.gz

下面是新版的

# vivo S18e Windows on ARM64 项目归档

本仓库归档 S18e 的 UEFI 与 Windows ARM64 驱动开发材料，版本冻结于 2026-12-26。内容用于项目留档、代码审阅和受控实机测试，不代表所有功能均已完成或验证通过。

## 目录内容

- `UEFI/boot-vivoS18E-charger-watchdog-avb.img`：当前保存的 AVB 签名 UEFI 镜像。
- `UEFI/UEFI-pre-Windows-charger-driver-20261226.tar.gz`：开始 Windows 充电驱动工作前的完整 UEFI 源码快照。
- `UEFI/UEFI-source-post-charger-watchdog.tar.gz`：充电看门狗工作后的完整 UEFI 源码快照，包含从 `PowerSsdt.asl` 重新生成 AML 头文件的构建修正。
- `Drivers/`：UFS、触摸、USB、Wi-Fi、音频及充电驱动包。
- `Driver-Sources/`：对应驱动源码归档。音频源码包含 0.1.0 至 0.1.4 的完整版本快照。
- `WHY.md`：归档原因、改动背景及当前限制。
- `SHA256SUMS.txt`：发布目录文件的 SHA-256 校验值，不包括该校验文件本身。

## Windows ARM64 驱动包

### UFS

- `Drivers/S18e-UFS-ARM64-0.12.0.zip`
- 源码：`Driver-Sources/S18e-UFS-Source.zip`

### 触摸屏

- `Drivers/S18e-Touch-ARM64-0.5.0.1.zip`
- 源码：`Driver-Sources/S18e-Touch-Source.zip`

### USB

- `Drivers/S18e-USB-ARM64-0.1.6.zip`
- 源码：`Driver-Sources/S18e-USB-Source.zip`

### Wi-Fi

归档包含 `0.2.33-FullLog` 和签名版 `0.2.43` 两个现存驱动包。现有 Wi-Fi 源码包对应 0.2.33 工作树，并非 0.2.43 的完整源码。

已知问题是设备可能显示正常，但无法扫描到附近热点。Wi-Fi 扫描问题尚未解决，不能将这些包视为该问题的修复版。

### 音频

归档包含 0.1.0 至 0.1.4 的测试签名 ARM64 驱动包和完整源码版本快照。源码 ZIP 与解压后的对应目录均已保留，另含 0.1.3 变更说明。

0.1.3正常使用

### 充电

- `Drivers/S18e-Charger-ARM64-v0.1.0-test-signed.zip`
- 源码：`Driver-Sources/S18e-Charger-source-v0.1.0.zip`

该驱动使用测试签名，需要测试机信任对应测试证书并启用测试签名模式。当前实现用于刷新 MT6375 看门狗并调用已有 ACPI 路径，不是完整的 SubPMIC 充电控制驱动，也没有证明设备能够按目标电流稳定充电。

### 蓝牙

归档保存了包含蓝牙代码的无线源码快照：`Driver-Sources/Bluetooth/S18e-Wireless-Source-snapshot-pre-0.2.45.zip`。保存材料中未找到可单独安装的蓝牙驱动包。蓝牙驱动尚未完成，不能当作可用驱动安装。

## UEFI 源码快照说明

两个完整源码包用于保留充电驱动工作前后的项目状态，便于检查差异或恢复参考基线。后置快照包含构建脚本先由 `PowerSsdt.asl` 生成 AML 头文件的修正，避免使用过期的静态头文件。

当前 UEFI 镜像和各驱动包没有作为一个整体在所有 S18e 配置上完成兼容性验证。刷写前请自行确认设备、分区和启动基线，并核对文件校验值。

## 已知未完成事项

- Wi-Fi 热点扫描问题未解决。
- 蓝牙没有可交付的独立安装包，驱动未完成。
- 音频仍存在听筒和麦克风问题。
- 充电测试驱动不是完整充电实现，不能据此确认充电电流或电池状态行为。
- GPU 不作为已完成驱动提供。

## 校验与许可

下载后可按 `SHA256SUMS.txt` 核验发布文件。两个 UEFI 源码快照均为完整归档，建议同时保存改动前快照作为比对和恢复参考。

本归档不授予任何代码或二进制文件的再分发许可。公开发布前请检查各源码及其第三方组件的许可条款。设备固件、证书和签名相关材料可能受单独条款约束。归档内不包含私钥。


我也不知道那个是那个？

源代码备用下载
我向你分享了：S18e-UEFI-vivoS18E-BNKB-SC-power-source-20270102.zip
分享链接：https://pan.huang1111.cn/s/RDDPVTB
我向你分享了：S18e-GPU-UEFI-artifacts-20270102.zip
分享链接：https://pan.huang1111.cn/s/1BBMjHv
