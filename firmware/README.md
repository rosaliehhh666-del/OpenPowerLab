# 电源拓展板固件 (Firmware)

电源拓展板的固件源码，基于 APM32F030C8T6（ARM Cortex-M0）开发。

## 概述

本固件实现 4 路电流与 2 路电压的实时采集、OLED 显示、串口输出，并预留校准与告警功能。

> [!NOTE]
> 当前为骨架版本：采集链路、显示、按键已跑通，**校准系数与告警阈值仍为默认值**，测量精度未经过标准仪器比对。

## 硬件支持

| 外设 | 驱动状态 | 说明 |
| --- | --- | --- |
| GPIO | ✅ | 按键、控制引脚 |
| ADC | ✅ | 8 通道扫描采集（4 电压 + 4 电流）+ 滑动平均滤波 |
| SPI | ✅ | OLED 显示屏（SPI1，软件片选） |
| UART | ✅ | 串口数据输出（USART1，115200） |
| INA4181 | ✅ | 电流检测（模拟输出 + ADC 采样） |
| SSD1306 OLED | ✅ | 0.96" OLED 显示，双页面 |
| 按键交互 | ✅ | 20 ms 消抖，页面切换 |
| 校准系统 | 🚧 | 增益/偏移校准，参数待写入 Flash |
| 告警功能 | 🚧 | 过压/过流告警 |

## 目录结构

```
firmware/
├── README.md              # 本文件
├── Src/                   # 源代码
│   ├── main.c             # 主程序与显示页面
│   ├── board.c            # 板级初始化、时基、按键
│   ├── adc.c              # ADC 多通道采集 + 滑动平均滤波
│   ├── ina4181.c          # INA4181 电流采集
│   ├── ssd1306.c          # SSD1306 OLED 驱动（SPI）
│   └── uart.c             # 串口通信
└── Inc/                   # 头文件
    ├── main.h
    ├── board.h
    ├── adc.h
    ├── ina4181.h
    ├── ssd1306.h
    └── uart.h
```

> Keil MDK 工程（`MDK-ARM/OpenPowerLab.uvprojx`）尚未提交，见根目录 README 的「已知问题与限制」。

## 功能说明

### 电压电流采集
- 2 路电压采集：39 kΩ / 10 kΩ（4.9:1）与 68 kΩ / 10 kΩ（7.8:1）分压 + ADC（PA4–PA5）
- 4 路电流采集：INA4181 差分放大 + ADC（PA0–PA3）
- 采样率：约 100 Hz（可配置）
- 数据滤波：滑动平均滤波

### OLED 显示
- 页面 0：四路电流与电压总览（电压通道当前为 2 路）
- 页面 1：合计功率与详细参数
- 按键切换页面

### 串口输出
- 输出格式：CSV 文本
- 波特率：115200 bps
- 可通过串口发送命令配置参数（计划中）

### 告警功能（计划中）
- 过压保护（OVP）/ 过流保护（OCP）/ 过功率保护（OPP）
- 告警阈值可配置

## 构建方式

### 使用 Keil MDK（推荐）
1. 安装 Keil MDK-ARM
2. 安装 APM32F0xx 器件支持包
3. 打开 `MDK-ARM/OpenPowerLab.uvprojx`（待提交）
4. 编译并下载

### 使用 GCC + OpenOCD（备选）
```bash
# 待补充
arm-none-eabi-gcc ...
```

## 烧录方式

### SWD 接口
1. 连接 SWD 调试器（J-Link / DAP-Link / ST-Link）
2. 引脚对应：
   - SWDIO → PB12
   - SWCLK → PB13
   - GND → GND
   - VCC → +3.3V（或 5V，视调试器而定）
3. 使用 Keil 或 OpenOCD 烧录

## 引脚分配

| MCU 引脚 | 功能 | 说明 |
| --- | --- | --- |
| PA0 | ADC_IN0 | 电流通道 1（INA4181 OUT1） |
| PA1 | ADC_IN1 | 电流通道 2（INA4181 OUT2） |
| PA2 | ADC_IN2 | 电流通道 3（INA4181 OUT3） |
| PA3 | ADC_IN3 | 电流通道 4（INA4181 OUT4） |
| PA4 | ADC_IN4 | 电压通道 1：VCCBUCK（分压 4.9:1） |
| PA5 | ADC_IN5 | 电压通道 2：ADJ（分压 7.8:1） |
| PA6 | SPI1_SCK | OLED 时钟 |
| PA7 | SPI1_MOSI | OLED 数据 |
| PB0 | GPIO_Output | OLED CS（片选） |
| PB1 | GPIO_Output | OLED DC（数据/命令选择） |
| PB2 | GPIO_Output | OLED RES（复位） |
| PA9 | USART1_TX | 串口发送 |
| PA10 | USART1_RX | 串口接收 |
| PC13 | GPIO_Input | 用户按键（低电平有效） |
| PA13 | SWDIO | SWD 数据 |
| PA14 | SWCLK | SWD 时钟 |

> [!NOTE]
> ADC 仅使用 IN0–IN5 六个通道；IN6 / IN7 位于 PA6 / PA7，该两脚用作 SPI1，不作模拟输入。电压监测当前为 2 路；rev B（方案 B）改为 4 路电压 + 4 路电流、测量移至电源板，方案见 [rev B 规划](../docs/rev-b.md)。

## 串口协议

### 输出格式
```
CH1_V,CH1_I,CH2_V,CH2_I,CH3_V,CH3_I,CH4_V,CH4_I\n
```
- 电压单位：V（伏特）
- 电流单位：A（安培）
- 示例：`5.012,0.123,3.301,0.056,12.345,0.500,9.876,0.200`

### 命令（计划中）
| 命令 | 说明 |
| --- | --- |
| `*IDN?` | 查询设备信息 |
| `MEAS:VOLT? <ch>` | 查询指定通道电压 |
| `MEAS:CURR? <ch>` | 查询指定通道电流 |
| `CAL:VOLT <ch> <gain> <offset>` | 电压校准 |
| `CAL:CURR <ch> <gain> <offset>` | 电流校准 |
| `SAVE` | 保存配置到 Flash |

## 校准

### 电压校准系数
每路电压通道有两个校准参数：
- `gain`：增益系数（默认根据分压比计算）
- `offset`：偏移电压（默认 0）

计算公式：`V_actual = (ADC_val * V_ref / 4096) * gain + offset`

### 电流校准系数
每路电流通道有两个校准参数：
- `gain`：增益系数（默认 = 1 / (INA4181增益 × 采样电阻) = 1 A/V）
- `offset`：偏移电流（默认 0）

计算公式：`I_actual = (ADC_val * V_ref / 4096 - offset_v) * gain`

### 校准步骤
1. 连接标准电压表和电流表
2. 通过串口发送校准命令
3. 执行 `SAVE` 命令保存校准参数

## 开发计划

- [x] 基础驱动框架
- [x] ADC 多通道采集 + 滑动平均滤波
- [x] INA4181 电流采样（模拟输出模式）
- [x] SSD1306 OLED 驱动（SPI）
- [x] UART 数据输出
- [x] 多页面显示与按键交互
- [ ] 数据滤波与校准系统
- [ ] OLED UI 界面优化
- [ ] 告警功能
- [ ] 低功耗模式
- [ ] 数据记录（Flash 存储）

## 许可证

GNU General Public License v3.0 — 见项目根目录 [LICENSE](../LICENSE)。
