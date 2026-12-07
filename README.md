# UAV Flight Controller · STM32H743VIT6 · 550mm

基于 STM32H743VIT6 的自制四轴飞控主控板，550 轴距、6S 电池、PX4 固件，模拟图传 + 板载 AT7456E OSD。

> **状态：原理图绘制中（Work in Progress）。** 已完成传感器、GPIO、MCU、OSD 四个模块；电源与存储接口模块仍在绘制，PCB 布局尚未开始。请不要把当前文件直接投产。

## 规格

| 项 | 参数 |
|---|---|
| 主控 | STM32H743VIT6（LQFP-100，480MHz，2MB Flash / 1MB RAM） |
| 固件 | PX4 |
| 传感器 | ICM-42688-P + ICM-45686 双 IMU；BMP388（兼容 BMP390）；外置 GPS+罗盘 |
| 光流/测距 | PMW3901（SPI3）+ VL53L1X（I2C4），外置模块 |
| 图传/拍摄 | 模拟 VTX（TRAMP 协议）+ 单摄双输出（CVBS + 本机录制） |
| OSD | 板载 AT7456E（TSSOP-28），PX4 自定义驱动 |
| 存储 | microSD（SDMMC1 4-bit） |
| 电源 | 6S；TPS5450 5V/5A；TLV62569 3.3V/2A；两路负载开关 |
| 电流检测 | INA226 + 0.5mΩ 分流 |
| 机架 | 550 轴距，碳板 + 3D 打印件 |
| 制板 | 嘉立创，6 层，双面贴片 |

## 当前进度

| 模块 | 内容 | 状态 |
|---|---|---|
| 01 电源 | 电池输入、INA226、5V/3.3V、负载开关、USB | 未开始 |
| 02 MCU | H743、晶振、复位、SWD、去耦 | 原理图完成 |
| 03 传感器 | 双 IMU、气压计、上拉 | 原理图完成 |
| 04 OSD/视频 | AT7456E、27MHz、视频链路、摄像头/VTX 接口 | 原理图完成 |
| 05 存储/接口 | TF 卡、GPS/ELRS/光流/激光/数传/UART 连接器 | 绘制中 |
| 06 GPIO/辅助 | 蜂鸣器、LED、安全开关、电机串阻 | 原理图完成 |

## 目录

```text
hardware/飞控/          嘉立创 EDA 专业版工程（.eprj3 文件夹）
docs/schematics/        各模块原理图（PNG/SVG，生成自网表）
docs/module_connections/ 每模块引脚↔网络连接表
docs/02_mcu_pinmap.md   U1 全部 100 脚引脚-网络总表
docs/netlist.csv        整板网表（106 网络）
docs/bom.csv            物料清单
```

## 打开工程

1. 安装 **嘉立创 EDA 专业版**（建议 v4.1.126 或更新）。
2. 打开 `hardware/飞控/飞控.eprj3` 文件夹。
3. 原理图在 `sch/Schematic1`。

> 说明：工程按模块手绘，网表与 `docs/` 中的连接表由同一份 Python 模型生成，二者可互相核对。

## 预览

| 模块 | 预览 |
|---|---|
| 电源 | ![](docs/schematics/01_power.png) |
| MCU | ![](docs/schematics/02_mcu.png) |
| 传感器 | ![](docs/schematics/03_sensors.png) |
| OSD/视频 | ![](docs/schematics/04_osd_video.png) |
| 存储/接口 | ![](docs/schematics/05_storage_io.png) |
| GPIO | ![](docs/schematics/06_gpio_aux.png) |

## 器件替代说明

- **BMP390 缺货时使用 BMP388**：两者 LGA-10 封装与引脚完全兼容，PX4 的 bmp388 驱动同时支持两者，PCB 无需改动。
- 上拉电阻 R17/R18 的 SCL/SDA 对应关系以工程内实际连接为准，两者均为 4.7k，电气等价。

## 安全声明

本项目为爱好者自制硬件，**未经过任何适航或安全认证**。装配、飞行请自行评估风险；首次上电务必限流、逐步验证电源轨，螺旋桨只在确认电机方向与失控保护后安装。

## License

本项目采用 **CERN Open Hardware Licence Version 2 – Strongly Reciprocal (CERN-OHL-S-2.0)**，详见 [LICENSE](LICENSE)。

这是一份**强互惠**许可证：任何人修改、衍生或基于本设计制作硬件，都必须以同样的 CERN-OHL-S 许可证公开其设计文件，不能闭源复制。选择它是因为本项目将用于比赛，需要保证设计始终保持开源、防止被他人闭源套用。

---

*English: A work-in-progress STM32H743VIT6 flight controller for a 550mm quadcopter, designed in JLCEDA Pro with PX4 firmware, analog VTX and onboard AT7456E OSD. Schematics are being drawn module by module; PCB layout has not started. Licensed under CERN-OHL-S-2.0 (strongly reciprocal).*
