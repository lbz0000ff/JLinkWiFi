# JLinkWiFi 装配料号核查（2026-11-17）

依据先前从 EDA 导出的 Board1 / P1 器件数据，覆盖 41 个位号。国内贴装库存以文末的 EDA 商城复查为准，订单供料方式和所选工艺以最终配单为准。候选料号尚未写入设计。

| 位号 | 数量/板 | 现有料号或待选候选 | 封装与公开查询结果 |
|---|---:|---|---|
| U1 | 1 | [C80488](https://jlcpcb.com/partdetail/Stmicroelectronics-STM32F072C8T6/C80488) | STM32F072C8T6，LQFP-48 7×7，扩展料。保留芯片型号，固件兼容性另查。 |
| U2 | 1 | [C235314](https://jlcpcb.com/partdetail/235031-ME6208A33M3G/C235314) | ME6208A33M3G，SOT-23-3，扩展料，刊载有SMT装配。 |
| F1 | 1 | [C70055](https://jlcpcb.com/partdetail/SMD0805-010-24V/C70055) | TECHFUSE SMD0805-010-24V，0805。EDA制造商型号字段却是6V500MA，定电流规格后统一属性。 |
| U3/U4/U8 | 3 | [C5200096](https://jlcpcb.com/partdetail/SS54/C5200096) | HXY MOSFET SS54，SMB。公开页面快照显示有库存，电源设计改动后再定是否沿用。 |
| SW1/SW2 | 2 | [C692487](https://jlcpcb.com/partdetail/XKBConnection-XKB5858_Z_TP75/C692487) | XKB5858-Z-TP-75，SMD六脚自锁开关，扩展料。公开页面快照显示有库存。SW1修接线，SW2是否保留取决于供电方案。 |
| SW3/SW4/SW5/SW6 | 4 | [C720477](https://jlcpcb.com/partdetail/XUNPU-TS_1088AR02016/C720477) | TS-1088-AR02016，SMD 3.9×3mm，商城公开页标基础库。 |
| USB1 | 1 | C9900026770 | TYPE-CF-16P-RAT-LW，专用16P封装。未查到可核实的公开供料页。配单若不可用，可评估 [C709357](https://jlcpcb.com/partdetail/C709357) 或 [C393939](https://jlcpcb.com/partdetail/TYPE-C16PIN/C393939)，须逐项重核焊盘、固定脚、板边位置和针号。 |
| U6/U7 | 2 | [C7499334](https://item.szlcsc.com/8573995.html) | ZX-PM2.54-1-16PY，1×16、2.54mm直插排母，商城标扩展库。需订单确认该料号可做插件焊接，并核对NanoPi排针高度。 |
| H2 | 1 | [C22368234](https://jlcpcb.com/partdetail/Xinyangze-YZT1070_06104_0402501/C22368234) | YZT1070-06104-04025-01，1×4、2.54mm弯插排针，公开装配页标波峰焊。 |
| H4 | 1 | [C492401](https://jlcpcb.com/partdetail/PZ254V-11-02P/C492401) | PZ254V-11-02P，1×2、2.54mm直插排针，公开装配页标波峰焊。是否保留看电源方案。 |
| H5/H6 | 2 | [C2691448](https://jlcpcb.com/partdetail/PZ254V-11-04P/C2691448) | PZ254V-11-04P，1×4、2.54mm直插排针，公开装配页标波峰焊。同型号存在不同料号，配单按本项目准确料号。 |
| CN2 | 1 | [C7429671](https://item.szlcsc.com/8427588.html) | ZX-XH2.54-2PWT，卧贴两针，商城标扩展库。商城和器件图标2.50mm，EDA封装名含2.54，需按厂家焊盘图核对实际尺寸。 |
| C1/C2/C3/C4/C5/C7/C9 | 7 | 未绑定 → [C14663](https://jlcpcb.com/partdetail/C14663) | 0603，100nF。 |
| C6 | 1 | 未绑定 → [C19666](https://jlcpcb.com/partdetail/CL10A475KO8NNNC/C19666) | 0603，按现图4.7µF的候选。若按LDO典型应用改标称10µF，可与C8合并，核对DC偏压下实际容量。 |
| C8 | 1 | 未绑定 → [C19702](https://jlcpcb.com/partdetail/C19702) | 0603，10µF。 |
| R1/R5 | 2 | 未绑定 → [C25804](https://jlcpcb.com/partdetail/C25804) | 0603，10kΩ。 |
| R2 | 1 | 未绑定 → [C21190](https://jlcpcb.com/partdetail/C21190) | 0603，1kΩ。 |
| R3/R4/R6/R7/R8 | 5 | 未绑定 → [C23345](https://jlcpcb.com/partdetail/C23345) | 0603，22Ω。 |
| R9/R10 | 2 | 原 C20138101 → [C23186](https://jlcpcb.com/partdetail/0603WAF5101T5E/C23186) | 原料号对应10kΩ，图上显示5.1kΩ，候选为实际5.1kΩ的0603。 |
| LED1 | 1 | 未绑定 → [C2286](https://item.szlcsc.com/2659.html) | 红色0603 KT-0603R，替换时核对焊盘编号和极性。 |
| RST1 | 1 | 无需料号 | 1.5×1.5mm测试焊盘。保留PCB裸焊盘并从采购及装配数据排除。 |

配单最先查 USB1 和六个直插件位号 H2、H4、H5、H6、U6、U7（共四种料号）。用 [国内嘉立创SMT元件商城](https://www.jlc-smt.com/lcsc/catalog) 及最终国内订单BOM配单，核实实际所需数量、是否由嘉立创供料、插焊工艺是否支持，以及所有位号都在装配清单里。确定替代料之后再把原理图料号、PCB封装和装配数据一起更新。

## 非供电部分的替代料复查

以下料号的封装已通过立创 EDA 专业版器件库查到。库存来自 EDA「器件/复用模块 → 立创商城」搜索结果。界面分别显示商城库存和贴装库存，未单列共享余料数量。

| 位号 | 候选 | EDA 封装 | 公开供料与换型检查 |
|---|---|---|---|
| R9/R10 | [C23186](https://item.szlcsc.com/23913.html)，0603WAF5101T5E | `R0603` | 5.1 kΩ，基础库，商城库存 135,718，贴装库存 19,091,661。更正料号即可沿用 0603 焊盘规格。 |
| USB1 | [C41427498](https://item.szlcsc.com/43275710.html)，HX USB3.1TYPE-C-16P FS | `USB-C-SMD_HX-USB3.1TYPE-C-16P-FS` | 16 针卧式，扩展库，商城库存 2,195，贴装库存 2,217。核对 D+/D−、CC1/CC2、VBUS、GND 和外壳固定脚的焊盘映射、板边伸出距离。 |
| H2 | [C3338306](https://item.szlcsc.com/3902904.html)，TSM-104-01-L-SH | `HDR-SMD_4P-P2.54_TSM-104-01-L-SH-P-TR` | 1×4、2.54 mm 卧贴，保持侧向插拔。扩展库，商城库存 91，贴装库存 119。 |
| H5/H6 | [C6095811](https://item.szlcsc.com/7037407.html)，61000418221 | `HDR-SMD_4P-P2.54-V-M-LS5.0` | 1×4、2.54 mm 立式贴片，扩展库，商城和贴装库存均为 47。配单时确认是否需要夹具，并核对插拔方向和空间。 |
| U6/U7 | [C721884](https://item.szlcsc.com/765789.html)，Wcon 2135-116MG0CUNR2 | `CONN-SMD_2135-116MG0CUNR2` | 1×16、2.54 mm 立式交错贴片脚，扩展库，商城和贴装库存均为 20。排母本体仅 3.55 mm，原型号约 8.5 mm。先量 NanoPi 底面间隙和配合针长，再决定换型。 |

国内配单时先查 C23186、C41427498，再查三组排针排母。每块板需 2 个 C23186、1 个 C41427498、1 个 H2、2 个 H5/H6 和 2 个 U6/U7，另以订单要求的备料损耗为准。供电部分及 SW1/SW2 本轮暂缓选型。
