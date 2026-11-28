# 🌡️ STM32 多功能环境监测系统（OneNet MQTT + 手机 App + PCB）

**STM32 Multi-Sensor Environment Monitor (OneNet MQTT + Mobile App + PCB)**

![MCU](https://img.shields.io/badge/MCU-STM32F103-blue)
![Cloud](https://img.shields.io/badge/Cloud-OneNet%20MQTT-green)
![App](https://img.shields.io/badge/App-uni--app-orange)
![PCB](https://img.shields.io/badge/PCB-Altium-red)

基于 STM32F103 的多功能环境监测终端：采集温度、湿度、光照、CO₂、甲醛、PM2.5，通过 ESP8266 以 MQTT 上报 OneNet，手机 uni-app 实时查看数据、设置阈值、保存历史记录。仓库同时包含下位机固件、上位机源码和 Altium PCB 工程。

```mermaid
flowchart LR
    S[传感器<br/>DHT11 / 光照 / MQ-4 / HCHO / PM2.5] --> M[STM32F103]
    M --> O[OLED 本地显示]
    M --> E[ESP8266]
    E -->|MQTT| N[OneNet 云平台]
    N --> A[uni-app 手机端]
    A -->|阈值下发| N
```

## 功能

- **六项环境数据**：温度、湿度、光照、CO₂、甲醛（HCHO）、PM2.5
- **本地显示**：OLED 同时显示 T/H/L/C/P/O 六项数据
- **云端上报**：ESP8266 + OneNet MQTT，数据流 `t1/h1/c1/l1/o1/p1`
- **阈值管理**：手机端设置上下限，云端下发 `t2/t3` 等阈值
- **历史记录**：uni-app 使用 SQLite 保存历史数据，支持曲线查看
- **扩展板载资源**：继电器、步进电机、TB6612、蜂鸣器、RC522、DS18B20、DS1302、HX711、MPU6050、MAX30102、红外

## 硬件清单

| 模块 | 型号 | 说明 |
|---|---|---|
| 主控 | STM32F103 | 标准库工程 |
| 温湿度 | DHT11 | 单总线 |
| 光照 | 光敏电阻 + ADC | 百分比换算 |
| CO₂ | MQ-4 类模拟传感器 | ADC 采集 |
| 甲醛 | HCHO 模拟传感器 | ADC 采集 |
| PM2.5 | 激光/红外粉尘传感器 | 串口或 ADC |
| 显示 | 0.96" OLED | I²C |
| 联网 | ESP8266 | AT 固件，115200 |
| 扩展 | 继电器/步进/TB6612/RC522/DS18B20/DS1302/HX711/MPU6050/MAX30102 | PCB 板载 |

## 目录结构

```
stm32-environment-monitor/
├── firmware/              # STM32 下位机（Keil）
│   ├── USER/PWM.uvprojx
│   ├── HARDWARE/          # 传感器与外设驱动
│   └── NET/               # ESP8266 + OneNet MQTT
├── app/                   # uni-app 手机端（HBuilderX）
├── hardware/
│   ├── altium/            # Altium 原理图 + PCB 工程
│   └── schematic/         # 原理图 PDF/图片
└── media/
```

## 快速开始

### 1. 下位机

1. Keil MDK 5 打开 `firmware/USER/PWM.uvprojx`。
2. 修改 `firmware/NET/device/src/esp8266.c`：
   ```c
   #define ESP8266_WIFI_INFO "AT+CWJAP=\"YOUR_WIFI_SSID\",\"YOUR_WIFI_PASSWORD\"\r\n"
   ```
3. 修改 `firmware/NET/onenet/src/onenet.c`：
   ```c
   #define PROID       "YOUR_ONENET_PRODUCT_ID"
   #define ACCESS_KEY  "YOUR_ONENET_ACCESS_KEY"
   #define DEVICE_NAME "YOUR_DEVICE_NAME"
   ```
4. 编译烧录；ESP8266 波特率 115200，上电后 OLED 显示 `WIFI...` → `WIFI suc`。

### 2. 手机端

1. HBuilderX 导入 `app/`。
2. 修改 `app/pages/index/index.vue` 中的 OneNet 配置：
   ```js
   token: 'YOUR_ONENET_TOKEN',
   productId: 'YOUR_ONENET_PRODUCT_ID',
   deviceName: 'YOUR_DEVICE_NAME'
   ```
3. 运行到 Android 真机或打包 APK。

### 3. PCB

Altium Designer 打开 `hardware/altium/环境监测系统工程.PrjPcb`；原理图预览见 `hardware/schematic/` 与 `media/schematic.png`。

## OneNet 数据流

| 数据流 | 含义 | 单位 |
|---|---|---|
| `t1` / `t2` / `t3` | 当前温度 / 上限 / 下限 | °C |
| `h1` / `h2` / `h3` | 当前湿度 / 上限 / 下限 | % |
| `c1` / `c2` / `c3` | 当前 CO₂ / 上限 / 下限 | ppm |
| `l1` / `l2` / `l3` | 当前光照 / 上限 / 下限 | lux |
| `o1` / `o2` / `o3` | 当前甲醛 / 上限 / 下限 | mg/m³ |
| `p1` / `p2` / `p3` | 当前 PM2.5 / 上限 / 下限 | μg/m³ |

## 常见问题

- **连不上 OneNet**：检查产品 ID、设备名、AccessKey 是否正确，设备是否已创建。
- **ESP8266 无响应**：确认 AT 固件、115200 波特率、PA9/PA10 交叉连接。
- **数据不更新**：OneNet 数据流名称必须与代码一致（`t1`、`h1`…）。
- **App 空白**：检查 token 是否过期，OneNet 产品是否启用 MQTT。

## English Summary

A multi-sensor STM32F103 environment monitor that reads temperature, humidity, light, CO₂, formaldehyde and PM2.5, publishes them to OneNet over MQTT via ESP8266, and displays them in a uni-app mobile client with threshold settings and SQLite history. Includes firmware, app source, and Altium PCB project.

## 版权说明

本仓库为学习交流归档，包含第三方参考设计与课程资料；**不提供 MIT 许可**。详见 [NOTICE.md](NOTICE.md)。商家打包文件（`WYN 客服2 ...zip`）已剔除。

## License

仅供学习交流，第三方内容版权归原作者所有。
