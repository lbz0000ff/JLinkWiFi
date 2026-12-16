# JLinkWiFi

基于 NanoPi Duo2 和 STM32F072 的有线 / Wi-Fi 调试器。有线模式通过 USB-C 连接电脑，无线模式由目标板提供 5 V，NanoPi 通过 USB 连接调试器并运行 J-Link Remote Server。

## 2026-12-16 送厂版

使用嘉立创 EDA 专业版打开 [JLinkWiFi.eprj2](hardware/JLinkWiFi.eprj2)，选择 **Board1_1 / PCB1_1**。Board1 是早期双面装配方案。

- [物料清单](hardware/BOM_Board1_1_PCB1_1_2026-12-16.xlsx)
- [贴片坐标](hardware/PickAndPlace_PCB1_1_2026_12_16.xlsx)

两份导出文件对应 58 个位号，均在顶面装配。已下单，整板尚未上电验证。仓库未包含本次订单的 Gerber、第三方固件二进制和单独下载的 J9 三维模型。

## 功耗测试

测试对象为 NanoPi Duo2 和手头的 OLED 模块，通过 USB 电流表读数。成品板的电源路径、STM32 和最终屏幕仍需实测。

| 工况 | 约计电流 |
| --- | ---: |
| 启动 | ≤400 mA |
| 联网空闲 | 100 mA |
| Wi-Fi 持续发送 | 250 mA |
| 四核负载 | 330–350 mA |
| OLED 全亮 | 150 mA |
| 四核负载、Wi-Fi 发送、OLED 全亮 | 稳态 480 mA，表显峰值 500 mA |

## 其他资料

- [software](software/) 包含 OLED 测试和 Wi-Fi 扫描代码。
- [docs](docs/) 保存早期设计、选料和走线复核记录。部分供电方案、位号及库存信息已过期，复投请以送厂版工程和对应导出文件为准。
- [jlc-pcb-review](skills/jlc-pcb-review/) 收录嘉立创 EDA 设计复核和小批量装配经验。
