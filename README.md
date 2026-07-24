# Lenovo XiaoXin 14 2019 IWL (81QM) - Hackintosh OpenCore EFI

## 配置概览

| 项目 | 规格 |
|------|------|
| 型号 | Lenovo XiaoXin 14 2019 IWL (81QM) |
| BIOS | LENOVO ALCN33WW(V2.10) |
| CPU | Intel Core i5-8265U (Whiskey Lake, 4C/8T, 1.6GHz~3.9GHz) |
| iGPU | Intel UHD Graphics 620 |
| dGPU | NVIDIA GeForce MX230 (已禁用) |
| RAM | Micron 4GB DDR4 2400MHz (板载) + Kingston 16GB DDR4 2400MH |
| 声卡 | Realtek ALC257 (alcid=11) |
| 无线网卡 | Intel Wireless-AC 9462 |
| 蓝牙 | Intel 蓝牙 |
| 触控板 | I2C HID |
| 键盘 | PS/2 |

## 当前状态

### 正常工作

- [x] CPU 变频/电源管理
- [x] Intel UHD Graphics 620 (显存 2048MB, 正确 framebuffer 注入)
- [x] 声卡 (AppleALC, layout-id=11)
- [x] Intel 无线网卡 (AirportItlwm, Sonoma 14.4)
- [x] Intel 蓝牙
- [x] USB 端口
- [x] 键盘 (VoodooPS2)
- [x] 触控板 (VoodooI2C)
- [x] 屏幕背光调节 (BrightnessKeys + SSDT-PNLF)
- [x] 亮度快捷键
- [x] 睡眠/唤醒
- [x] 合盖/开盖检测
- [x] NVRAM (原生支持, SSDT-PMC)
- [x] SATA / NVMe 硬盘
- [x] 有线网卡 USB (ASIX/Realtek USB FE)

### 不正常工作

- [ ] **电池电量显示** (已加载 SMCBatteryManager + ECEnabler, 但无法正常读取电池信息, 需要进一步定制 SSDT-EC 或使用 YogaSMC 替代)

### 已知问题

- NVIDIA MX230 独显已通过 SSDT-GPU-DISABLE-OFF 禁用 (黑苹果不支持)
- Intel 无线网卡在 macOS 下需要 AirportItlwm 特定版本, 建议对应系统版本选择正确的 kext

## 软件版本

| 组件 | 版本 |
|------|------|
| OpenCore | 基于 RapidEFI Pro v5.2.0 |
| SMBIOS | MacBookPro15,4 |
| 目标系统 | macOS Sonoma 14.4+ |
| Lilu | 最新版 |
| VirtualSMC | 最新版 |
| WhateverGreen | 最新版 |
| AppleALC | 最新版 |
| AirportItlwm | Sonoma 14.4 专用版 |

## kexts 说明

| Kext | 用途 |
|------|------|
| Lilu.kext | 内核扩展框架 (必备) |
| VirtualSMC.kext | 系统管理控制器 (必备) |
| SMCProcessor.kext | CPU 传感器 |
| SMCSuperIO.kext | 风扇/温度传感器 |
| SMCBatteryManager.kext | 电池管理 **(需修复)** |
| ECEnabler.kext | EC 读取辅助 |
| YogaSMC.kext | Yoga 专用 SMC 扩展 |
| WhateverGreen.kext | 显卡修复 |
| AppleALC.kext | 声卡注入 |
| VoodooPS2Controller.kext | PS/2 键盘 |
| VoodooI2C.kext / VoodooI2CHID.kext | I2C 触控板 |
| AirportItlwm_Sonoma_14_4.kext | Intel 无线网卡 |
| IntelBluetoothFirmware.kext / IntelBTPatcher.kext / BlueToolFixup.kext | Intel 蓝牙 |
| USBInjectAll.kext | USB 端口注入 |
| XHCI-unsupported.kext | XHCI 控制器兼容 |
| BrightnessKeys.kext | 亮度快捷键 |
| CtlnaAHCIPort.kext | SATA 控制器 |
| HoRNDIS.kext | Android USB 网络共享 |

## SSDTs 说明

| SSDT | 用途 |
|------|------|
| SSDT-EC-USBX-LAPTOP.aml | EC + USB 电源属性 |
| SSDT-EC-LAPTOP.aml | 嵌入式控制器 |
| SSDT-PLUG.aml | CPU 电源管理 |
| SSDT-AWAC.aml | AWAC 时钟修复 |
| SSDT-PMC.aml | 300 系原生 NVRAM |
| SSDT-HPET.aml | HPET IRQ 修复 |
| SSDT-DMAR.aml | DMAR 表修正 |
| SSDT-ALS0.aml | 环境光传感器 |
| SSDT-PNLF.aml | 屏幕背光控制 |
| SSDT-LID.aml | 合盖修复 |
| SSDT-SleepHook.aml / SSDT-WakeScreen.aml | 睡眠/唤醒修复 |
| SSDT-XOSI.aml | OSI 欺骗 |
| SSDT-GPI0.aml | GPIO 触控板 |
| SSDT-I2CxConf.aml / SSDT-I2C3Conf.aml | I2C 总线频率配置 |
| SSDT-GPU-DISABLE-OFF.aml | 关闭独显 |

## BIOS 设置

在 BIOS 中需要关闭以下选项:

- Intel Platform Trust (PTT) / Security Chip
- Secure Boot
- Fast Boot

## 安装指引

1. 使用 ProperTree/OCAT 生成并替换 SMBIOS (MacBookPro15,4) 的 Serial/MLB/ROM
2. 在 BIOS 中关闭 Secure Boot 和 Intel PTT
3. 将 EFI 复制到 ESP 分区
4. 使用 macOS 安装器进行安装

## 电池修复说明

当前电池无法正常显示电量, 可尝试以下方向:

1. **SSDT-EC 定制** - 确认电池 EC 路径是否正确 (PNP0C09)
2. **SMCBatteryManager + ECEnabler** - 检查 EC 字段是否被 I/O 操作拦截
3. **YogaSMC** - 部分联想机型使用 YogaSMC 替代 SMCBatteryManager 可正常工作
4. 重命名 BAT1/BAT2 等 ACPI 电池设备以匹配 macOS 规范

## 致谢

- [Acidanthera](https://github.com/acidanthera) 团队 - OpenCore、Lilu、VirtualSMC 等
- [OpenIntelWireless](https://github.com/OpenIntelWireless) 团队 - AirportItlwm、IntelBluetoothFirmware
- [VoodooI2C](https://github.com/VoodooI2C) 团队 - 触控板驱动
- RapidEFI - EFI 配置工具
