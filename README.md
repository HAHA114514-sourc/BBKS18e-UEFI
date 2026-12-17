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
| 显示 | ✅ | 正常，Windows和Linux下无GPU加速。 |
| 按键 | ✅ | SPMI 读取正常，按键状态未通 |
| 触控 | ✅ | 十点触控可用 |
| USB 主机 | ✅ | Windows和UEFI正常工作 |
| 内部存储 UFS | ✅ | UFS 2.2 正常在Windows 识别，支持高速模式 |
| Windows | ✅ | 正常 |
| WiFi BT | ❌ | WiFi能搜索到信号但无法连接，BT无驱动，本人已不再维护这个项目，停止开发 |
**当前版本能做什么**：能进入 Windows，能使用触摸，能外接USB网卡当电脑()。
**当前版本不能做什么**：因为没有WiFi蓝牙和 声音、也没有GPU驱动，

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
