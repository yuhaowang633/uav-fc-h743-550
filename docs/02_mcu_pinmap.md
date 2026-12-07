# U1 STM32H743VIT6 引脚-网络总表（权威版，2026-12-06）

> 以本表为准；之前口误的脚号作废。共 100 脚。

## 1 电源与地
| 脚 | 引脚 | 网络 |
|---|---|---|
| 100 | VDD1 | V3 |
| 75 | VDD2 | V3 |
| 50 | VDD3 | V3 |
| 27 | VDD4 | V3 |
| 11 | VDD5 | V3 |
| 6 | VBAT | V3 |
| 99 | VSS1 | GND |
| 74 | VSS2 | GND |
| 49 | VSS3 | GND |
| 26 | VSS4 | GND |
| 10 | VSS5 | GND |
| 19 | VSSA | GND |
| 20 | VREF+ | V3A |
| 21 | VDDA | V3A |
| 73 | VCAP1 | VCAP1 |
| 48 | VCAP2 | VCAP2 |

## 2 时钟/复位/启动
| 脚 | 引脚 | 网络 |
|---|---|---|
| 12 | PH0 | HSE_IN |
| 13 | PH1 | HSE_OUT |
| 8 | PC14 | LSE_XIN |
| 9 | PC15 | LSE_XOUT |
| 14 | NRST | NRST |
| 94 | BOOT0 | BOOT0 |

## 3 调试
72 PA13→SWDIO；76 PA14→SWCLK

## 4 传感器与 OSD（SPI1/SPI2/SPI4）
| 脚 | 引脚 | 网络 |
|---|---|---|
| 29 | PA5 | SPI1_SCK |
| 30 | PA6 | SPI1_MISO |
| 31 | PA7 | SPI1_MOSI |
| 28 | PA4 | IMU1_CS |
| 51 | PB12 | IMU1_DRDY |
| 84 | PD3 | SPI2_SCK |
| 17 | PC2 | SPI2_MISO |
| 18 | PC3 | SPI2_MOSI |
| 32 | PC4 | IMU2_CS |
| 52 | PB13 | IMU2_DRDY |
| 1 | PE2 | SPI4_SCK |
| 4 | PE5 | SPI4_MISO |
| 5 | PE6 | SPI4_MOSI |
| 3 | PE4 | OSD_CS |

## 5 光流（SPI3）
89 PB3→SPI3_SCK；90 PB4→SPI3_MISO；91 PB5→SPI3_MOSI；54 PB15→FLOW_CS

## 6 I2C
| 脚 | 引脚 | 网络 |
|---|---|---|
| 95 | PB8 | I2C1_SCL |
| 93 | PB7 | I2C1_SDA |
| 46 | PB10 | I2C2_SCL |
| 47 | PB11 | I2C2_SDA |
| 59 | PD12 | I2C4_SCL |
| 60 | PD13 | I2C4_SDA |

## 7 串口
| 脚 | 引脚 | 网络 |
|---|---|---|
| 92 | PB6 | USART1_TX |
| 69 | PA10 | USART1_RX |
| 86 | PD5 | USART2_TX |
| 25 | PA3 | USART2_RX |
| 55 | PD8 | USART3_TX |
| 56 | PD9 | USART3_RX |
| 63 | PC6 | USART6_TX |
| 64 | PC7 | USART6_RX |
| 38 | PE8 | UART7_TX |
| 37 | PE7 | UART7_RX |
| 98 | PE1 | UART8_TX |
| 97 | PE0 | UART8_RX |

## 8 TF 卡
80 PC12→SDMMC1_CK；83 PD2→SDMMC1_CMD；65 PC8→SDMMC1_D0；66 PC9→SDMMC1_D1；78 PC10→SDMMC1_D2；79 PC11→SDMMC1_D3；45 PE15→SD_CD

## 9 USB
70 PA11→USB_DM；71 PA12→USB_DP；68 PA9→USB_VBUS_SENSE

## 10 电机
39 PE9→MOTOR1；41 PE11→MOTOR2；43 PE13→MOTOR3；44 PE14→MOTOR4

## 11 指示与辅助
57 PD10→LED_RED；58 PD11→LED_BLUE；34 PB0→BUZZER；42 PE12→SAFETY_SW；96 PB9→HEATER

## 12 电源控制与 ADC
| 脚 | 引脚 | 网络 |
|---|---|---|
| 2 | PE3 | PWR_5V_EN |
| 62 | PD15 | PWR_5V_OC |
| 36 | PB2 | SENS_3V3_EN |
| 15 | PC0 | VBAT_SENSE |
| 24 | PA2 | ADC_SPARE1 |
| 33 | PC5 | ADC_SPARE2 |
| 35 | PB1 | ADC_SPARE3 |
| 16 | PC1 | ADC_SPARE4 |

## 13 不接（打非连接标识）
7 PC13；22 PA0；23 PA1；40 PE10；53 PB14；61 PD14；67 PA8；77 PA15；81 PD0；82 PD1；85 PD4；87 PD6；88 PD7

合计 100 脚。
