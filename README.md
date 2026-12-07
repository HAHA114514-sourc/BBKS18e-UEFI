# BBKS18e-UEFI

**vivo S18E（MT6886 / 天玑 7200）UEFI 固件移植**

一个能让 vivo S18E 启动标准 ARM64 UEFI 环境的实验性固件移植项目。
最终目标是运行 **Windows on ARM PE**。

---

## 快速上手

1. 下载 `BBKS18e-UEFI-source.zip` 并解压
2. 按下面 [构建](#构建) 一节编译出 `boot.img`
3. `fastboot flash boot_a` 刷入
4. 开机进 UEFI Shell / UEFI 设置

> ⚠️ **刷机前务必备份原厂 boot 分区**，见 [备份与回滚](#备份与回滚)。

---

## 当前进度

| 子系统 | 状态 | 说明 |
|:---|:---:|---|
| 启动链 | ✅ | LK → BootShim → PrePi → DXE → BDS → Shell |
| UEFI Shell | ✅ | 可进入，命令可执行 |
| UEFI 设置界面 | ✅ | 可进入，菜单正常显示 |
| 打包 & AVB 签名 | ✅ | header v4 + LZ4 legacy + SHA256_RSA2048 |
| 显示 | ⚠️ | 文字清晰，整体水平偏移约 108 px |
| 按键 | ❌ | SPMI 读取正常，按键状态未通 |
| USB 主机 | ❌ | 控制器已上电，未枚举到设备 |
| 内部存储 UFS | ❌ | 未实现 |
| Windows PE | ⏸ | 未开始 |

**当前版本能做什么**：进入 UEFI 环境、看到 Shell 和设置界面。
**当前版本不能做什么**：因为没有按键和 USB 输入、也没有内部存储驱动，
还无法安装或启动操作系统。

---

## 硬件规格

| 项目 | 参数 |
|---|---|
| 设备 | vivo S18E（PD2334） |
| SoC | MediaTek MT6886 / 天玑 7200 |
| CPU | 2× Cortex-A715 + 6× Cortex-A510 |
| 架构 | ARMv8.2-A, AArch64 |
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

## 技术要点

项目里有三个问题值得记录，因为它们都是**症状极具误导性**的：

### 1. 「卡死」其实是画面写在了看不见的层

MTK 显示控制器（MDP）支持多层合成，而 EDK2 的
`EFI_GRAPHICS_OUTPUT_PROTOCOL` 只描述单层缓冲区：

```
GOP->Mode.FrameBufferSize = 0x9F6000    ← 只描述 1 层
LK 实际分配的窗口         = 0x1DF0000    ← 3 层
```

`FrameBufferBltLib` 只写 layer 0。如果 MDP 正在扫描 layer 1 或 2，
**固件正常运行、logo 和 Shell 文字全部画在看不见的地方**，
屏幕停在最后一次直接写帧缓冲的画面上 —— 完全是死机的样子。

**解决**：`SimpleFbDxe` 在每次 `Blt` 后把**脏矩形**复制到其余各层。
注意只能复制脏矩形：整层复制会让 Shell 每画一个字符搬运 20 MB，
表现为"文字加载极慢"。

### 2. 几十秒后重启，是看门狗被重新使能

```c
if (WorkingTimer) WatchdogPing ();
else              WatchdogEnable ();   /* ← 是 Enable，不是 Disable */
```

这个回调注册在 `EVT_SIGNAL_EXIT_BOOT_SERVICES` 上。
Shell 一启动就触发 ExitBootServices → 看门狗被重新打开 → 30 秒后复位。
和"启动后几十秒重启"的现象完全对上。

**解决**：改为 `WatchdogDisable()`，并加 1 秒周期定时器重复关闭。

### 3. SPMI 基址是 `0x1C804000`

MT6886 的 PMIF 基址不同于其他 MTK 平台常见的 `0x1C01A000`。
这个值是从 LK 二进制里搜常量确认的（`0x1C804000` 出现 2 次，
`0x1C01A000` 出现 0 次）。

```
PMIF 基址            0x1C804000
SWINF 通道 2 偏移    0x800 + 0x40×2 = 0x880
  ACC      +0x00      WDATA    +0x04
  RDATA    +0x14      VLD_CLR  +0x24     STA +0x28

命令字 = (3 << 30) | (usid << 24) | addr
写命令 = 上面 | BIT29
```

MT6363 的 SPMI USID = **4**。

### 4. 帧缓冲参数

| 参数 | 值 |
|---|---|
| 基址 | `0xFE20F000` |
| 分辨率 | 1080 × 2400 |
| 层数 | 3 |
| stride | 1080 px（每层 `0x9E3400`） |

---

## 已知问题与下一步

### 显示水平偏移 108 px

文字清晰但整体右移。**这不是 stride 问题** —— stride 错会逐行斜切，
而当前是整体平移。

`108 px × 4 B/px = 432 B = 0x1B0`，最可能是 MDP 扫描起点与写入基址
之间差了这些字节。

**下一步**：把标定卡按 `base` / `base+0x1B0` / `base-0x1B0`
画三段不同颜色，哪一段居中就能定案。零风险，一次刷机可验证。

### 按键未通

通过反汇编厂商内核模块，已确认按键的定义：

| 键 | 状态寄存器 | 位 | 中断使能 | 使能位 |
|---|---|---|---|---|
| 电源 | `0x001E` | bit0 | `0x090F` | 常开 |
| Home / 音量下 | `0x001E` | bit1 | `0x090F` | bit0 |

SPMI **读**已验证可用（多个不同寄存器返回不同值）。
但按键仍无反应，剩余可能：

- SPMI **写**从未验证成功（`0x090F` 解屏蔽可能实际没写进去）
- 厂商 `regmap` 层可能对地址做了转换
- 需要更完整的中断初始化序列

**下一步**：先验证 SPMI 写 —— 选一个安全寄存器写入后读回比对。
读已经通了，写是最大的未知。

### USB 主机未枚举

xHCI 控制器上电成功（`CAPLEN 0x20 / VER 0x0110`），但枚举不到设备。

两个必须注意的点：

1. **必须用 OTG 转接线**
   普通数据线连电脑时设备处于 **device 模式**，此时物理上不可能
   枚举键盘或 U 盘。这和驱动无关。

2. **需要 PMIC 提供 VUSB 3.3 V**
   MTK xHCI 的端口供电由 PMIC 控制，当前驱动只做了 IPPC 上电和
   主机模式切换，还没实现 VBUS 供电。

### UFS 未实现

Windows PE 的安装程序看不到内部存储：ACPI DSDT 里没有 UFS 控制器节点，
`storufs.inf` 没有可绑定的对象。

需要添加类似：

```asl
Device (UFSH) {
    Name (_HID, "ACPI\CC_010901")
    /* 地址需从本机设备树确认，不能照抄其他平台 */
}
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
