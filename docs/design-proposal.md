# JLinkWiFi 首板方案

有线模式由 PC 通过 USB‑C 直接访问调试探针。无线模式由 NanoPi Duo2 通过板间 USB Host 访问同一个探针，PC 在局域网内连接 Duo2 上的 J-Link Remote Server。Duo2 运行 OLED 菜单和网络服务，探针负责外部目标的 SWD。首板按 3.3 V、自带电源的 Cortex‑M 目标设计。

## 主控、USB 和烧录接口

- 探针选 ST STM32F072CBU6，128 KB Flash，UFQFPN‑48。按 SEGGER UM08029 的固件引脚和 ST 的该封装图画符号、焊盘和供电。USB 时钟、去耦、复位和可选功能按 SEGGER 参考电路核对。
- `PA1/PA2/PA3/PA4` 分别为目标 `nRESET/SWCLK/SWO/SWDIO`。目标接口使用防呆五针座，定义 `GND/SWDIO/SWCLK/nRESET/SWO`，丝印标明 `3.3 V SWD`。目标板自行供电并与探针共地。SWO 可留空。`PA9/PA10` 是可选的 OB VCOM，首板可预留测试点。
- `PA13/PA14` 是探针芯片自身的 SWD。留 `SWDIO_OB/SWCLK_OB/NRST_OB/GND/VTref` 弹针触点，用另一个调试器或 SEGGER 配套设备首烧。`VTref` 从本板向外部调试器提供电平参考。供电从本板正常电源路径进入。留 `BOOT0` 下拉及可触及测试点，供 STM32 系统 Bootloader 验证使用。
- `PA11/PA12` 接 TS3USB221A 的公共 D−/D+。两路分别到外部 USB‑C 和 Duo2 排针 USB2。在外部 USB‑C 上将正反面的 D+/D− 各自合并，CC1、CC2 分别用 5.1 kΩ 下拉，ESD 靠近接口放置。USB 差分对按板厂叠层计算 90 Ω，保持连续地参考并缩短支线。
- MODE 用双刀两档拨动开关。一刀选择 USB mux 的 `S`，另一刀选择哪个 Host 的就绪信号允许 `/OE` 拉低。`/OE` 上拉到探针 3.3 V，默认断开。两个 BSS138 开漏支路分别由 PC VBUS、Duo2 自身的 3.3 V 驱动，被选 Host 上电后才接通。选择线默认有线档，拨杆在空档时 `/OE` 保持高。以示波器验证拨动时序和重复枚举，操作约定是在停止烧录后切换。

SEGGER 当前公开的 STM32F072 OB 手册适用于 128 KB 型号，并注明该 OB 型号限定在评估板用途。独立多目标调试需要确认 SEGGER 对应的授权方案和空片编程工具。官方软件可更新已可枚举的探针，首烧仍取决于能否取得适用于此用途的固件和编程方式。

[SEGGER UM08029](https://www.segger.com/downloads/jlink/UM08029_JLinkOBSTM32F072_128KB.pdf) · [SEGGER OB 型号及授权](https://www.segger.com/products/debug-probes/j-link/models/j-link-ob/) · [ST 芯片资料](https://www.st.com/resource/en/datasheet/stm32f072cb.pdf) · [TI USB mux](https://www.ti.com/product/TS3USB221A) · [ST USB 布局指南](https://www.st.com/content/st_com/en/technical-documents/an4879-introduction-to-usb-hardware-and-pcb-guidelines-using-stm32-mcus-stmicroelectronics.html)

## 电源分配

```text
5 V 电池输出 ─ 弹簧端子 ─ AO4407A ─ TPS25940A ─ SYS_5V ─ Duo2 的 5 V 针
                                                   │
PC USB-C VBUS ─────────── TPS2116 输入 1             └─ TPS2116 输入 2
                         TPS2116 输出 ─ TLV75533 ─ PROBE_3V3 ─ F072、USB mux
Duo2 SYS_3V3 ─ OLED、按键上拉及关机指示
```

- 电池假定是带保护且提供稳压 5 V 的成品。先用 5 V 限流电源带载验证，再接你的电池。按 Duo2 官方 5 V/2 A 供电规格留探针和线损余量，优先验证 5 V/2.5 A 级电源，以及启动、Wi‑Fi 发射和低电量时 Duo2 插针端的最低电压。友善之臂给出的输入范围是 4.7–5.5 V。现有电池的持续电流、线径和保护行为待实测。
- WAGO 弹簧端子用于免焊夹持电池裸线，按厂商导线范围 18–24 AWG 核对实物。AO4407A 做输入反接保护。TPS25940A 提供限流、软启动和输出向电池侧的反灌保护。POWER 开关只控 eFuse 的 `EN/UVLO`，限流和软启动按电池、线束及冷启动实测定值。电池使用自身配套充电方式。
- TPS2116 优先取 PC VBUS，拔掉 PC 后可以从已开启的 `SYS_5V` 给探针供电。Duo2 的 `SYS_5V` 与 PC 调试口 VBUS 分开，两侧共地。PC 单线模式的 USB 取电预算只涵盖探针侧。Duo2 自带 OTG 供电路径随硬件版本而异，首板用 UART0 做维护，OTG gadget 按实物板修订版验证供电共存后再启用。

[Duo2 电气规格](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_Duo2) · [Duo2 V1.1 原理图](https://wiki.friendlyelec.com/wiki/images/6/66/NanoPi_Duo2_V1_1_2405_SCH.PDF) · [TPS25940](https://www.ti.com/product/TPS25940) · [TPS2116](https://www.ti.com/lit/ds/symlink/tps2116.pdf) · [WAGO 端子](https://www.wago.com/2060-452/998-404)

## Duo2 外设、面板和操作

| 功能 | Duo2 官方物理针号 | 用法 |
|---|---|---|
| 电源 | 1、3 为 5 V，6、7 为 GND | 两个 5 V 针并用，按封装实际方向核对排母编号 |
| 探针 Host | 17=DM2，19=DP2 | 经过 USB mux 接 F072，USB3 预留 |
| OLED | 8=SCL，10=SDA，5=SYS_3.3V，GND | 现有四针模块，确认供电、控制器、分辨率、地址和上拉后接入 |
| 四键 | 12=PA13，14=PA14，16=PA16，18=PA15 | 上、下、确认、返回。外部上拉至 Duo2 3.3 V，按下接地，软件消抖约 30 ms。实际镜像关闭这四脚的 SPI1/UART3 复用 |
| 维护串口 | 2=UART0 RX，4=UART0 TX，6=GND | 板边留可接触焊盘，接 3.3 V USB‑TTL，交叉接 TX/RX |
| 扩展串口 | 20=UART1 RX，22=UART1 TX | 预留焊盘 |
| 可断电指示 | 11=PG11 | 候选分配。验证该 GPIO 和镜像的 `gpio-poweroff`，在内核最终关机阶段点亮 `SAFE OFF` LED。另用探针电源 LED 表示 OB 上电 |

OLED 固定在面板背面。主板用 JST GH 四针卧贴座接 `3V3/GND/SCL/SDA`，用针数区分 OLED 和五针目标 SWD。短线一端用 GH 端子，另一端接屏上原有的四针排针。先核实 OLED 可以在 3.3 V 下工作，I²C 上拉也接 Duo2 的 3.3 V。排母选 3.55 mm 的 C721884 时，叠板区按 3.0 mm 装配高度布置，实测 NanoPi 排针的有效插合深度。OLED、端子、拨杆和需要手操作的插座放在叠板投影外。Duo2 的天线、TF 卡及自带 USB 口周围留空间。

- **有线**。把 MODE 切到 `USB`，接 PC 调试口。Duo2 可以断电，探针电源灯亮，PC 通过 J-Link 工具直连。
- **无线**。把 MODE 切到 `WIFI`，打开 POWER。Duo2 开机后恢复上次 Wi‑Fi 配置，检测本地 USB 探针并启动 Remote Server。OLED 分开显示联网、探针枚举、服务在线三种状态。PC 端用屏上地址直连 Remote Server。
- **OLED 首页**。第一行显示 Wi‑Fi/SSID，第二行显示 IP，第三行显示 `Probe: OK / Missing`，第四行显示 `Remote: Ready / Starting / Error`。屏上 Ready 取自本地实际状态，显示最新状态时不额外打开探针调试会话。屏可超时熄灭，任意键唤醒。
- **菜单**。上下选择，确认进入，返回退一级。页面包含 `Wi‑Fi`、`远程服务`、`诊断`、`关机`。Wi‑Fi 页支持扫描和选择已保存网络，首次可从 UART0 配网，也可在屏上用上下切换字符、确认追加、返回退格、长按确认提交。输入时遮住密码。远程服务页显示地址并提供重启服务操作。诊断页显示 USB 枚举情况和最近错误，例如 `切到 WIFI` 或 `远程服务启动失败`。
- **关机**。菜单二次确认后执行系统关机，`SAFE OFF` 亮后关 POWER。首版先验证实际镜像的 `gpio-poweroff`，调试阶段可用 UART0 核对系统是否已停机。Remote Server 和菜单做独立 systemd 服务，切回有线模式后允许探针 USB 断开恢复，写 Flash 时避免切模式或断电。

[Duo2 引脚表](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_Duo2) · [J-Link Remote Server](https://kb.segger.com/J-Link_Remote_Server) · [Linux gpio-poweroff 说明](https://www.kernel.org/doc/Documentation/devicetree/bindings/power/reset/gpio-poweroff.txt)

## 关键采购件

下表是立创 EDA「立创商城」查询快照。`待配单`表示有商城现货，当前界面未给出可核实的贴装数量。现有 NanoPi Duo2、电池和 OLED 模块按自备件处理。

| 用途 | 型号与商城链接 | 商城库存 | 贴装库存 |
|---|---|---:|---:|
| OB MCU | [STM32F072CBU6 · C92504](https://item.szlcsc.com/93697.html) | 43 | 43 |
| USB mux | [TS3USB221ARSER · C128396](https://item.szlcsc.com/139681.html) | 19,661 | 99,746 |
| PC USB‑C | [HX USB3.1TYPE-C-16P FS · C41427498](https://item.szlcsc.com/43275710.html) | 2,195 | 2,217 |
| USB ESD | [USBLC6-2SC6 · C7519](https://item.szlcsc.com/7996.html) | 7,111 | 待配单 |
| 电池端子 | [WAGO 2060-452/998-404 · C2765055](https://item.szlcsc.com/2901156.html) | 1,090 | 1,417 |
| 电池防反接 | [AO4407A · C16072](https://item.szlcsc.com/16754.html) | 2,457 | 12,476 |
| 电池 eFuse | [TPS25940ARVCR · C2653873](https://item.szlcsc.com/2745782.html) | 468 | 待配单 |
| 探针电源 mux | [TPS2116DRLR · C3235557](https://item.szlcsc.com/3798578.html) | 61,032 | 63,091 |
| 探针 3.3 V | [TLV75533PDBVR · C404027](https://item.szlcsc.com/391018.html) | 13,877 | 71,714 |
| USB 使能及指示驱动 | [BSS138 · C52895](https://item.szlcsc.com/53910.html) | 2,645 | 38,977 |
| MODE 双刀 | [MST-22D18G2-WT · C7507446](https://item.szlcsc.com/8598468.html) | 122 | 614 |
| POWER 单刀 | [MSK12C02-HB · C431541](https://item.szlcsc.com/427898.html) | 6,177 | 64,266 |
| 四个按键 | [TS-1088-AR02016 · C720477](https://item.szlcsc.com/763484.html) | 60,172 | 882,591 |
| OLED 板端座 | [JST SM04B-GHS-TB · C189895](https://item.szlcsc.com/207060.html) | 4,583 | 待配单 |
| 目标 SWD 板端座 | [JST BM05B-GHS-TBT · C189891](https://item.szlcsc.com/207056.html) | 6,938 | 35,460 |
| Duo2 两条排母 | [Wcon 2135-116MG0CUNR2 · C721884](https://item.szlcsc.com/765789.html) | 20 | 20 |
| 两个面板状态灯 | [KT-0603R · C2286](https://item.szlcsc.com/2659.html) | 61,013 | 待配单 |

WAGO 在公开装配页标记为标准贴装订单。JST 线端与屏端需配预压端子线或代做线束，配单时按连接器实物针序制作。

[WAGO 装配工艺](https://jlcpcb.com/partdetail/WAGO-2060_452_998404/C2765055)

## 首板验证顺序

1. 确认 SEGGER 空片首烧和授权适用，先在支持的 128 KB 芯片上验证探针能枚举、能访问真实目标板。
2. 用限流 5 V 电源分别验证 PC 取电、无线电源和两路同时存在时的电压、反灌和 USB 切换。用实际电池再测冷启动和 Wi‑Fi 负载。
3. Duo2 先跑 USB Host 枚举和局域网 Remote Server，再接入 OLED、按键和关机信号。测试有线到无线切换、断网重连和断电重新启动。
4. 定屏和按键位置、连接器插拔方向、排母插合、端子线径和外壳净空。BOM 配单确认嘉立创供料后锁板框和装配工艺。
