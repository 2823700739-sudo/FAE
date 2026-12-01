---
产品: ESP32-P4-Module
tags: [FAE, ESP32-P4, Module, UART, 认证, 天线, 量产]
商品链接: https://www.waveshare.net/shop/ESP32-P4-Module.htm
---

# ESP32-P4-Module

> [!important] ⚠️ 产品参数 / 规格优先
> 本页已将刷新率、供电/电流/电压、接口数量与类型、芯片/存储、尺寸结构及外设能力等**产品参数类问题集中置顶**。参数可能随硬件版本或批次变化；对外回复前请核对准确型号、PCB/芯片版本及条目中的 ⚠️/🔍 标记。

## ⚠️ 产品参数 / 规格（优先查看）

### FCC 2BNXN-P4M 属于哪类认证，客户能否直接沿用
- **客户问题/现象**：客户计划采购100～1000件，希望沿用公司无线认证，避免重复认证；称2026-09-15的FCC文件未标模块认证类型，询问是否属于47 CFR 15.212下的单一模块认证或限制性模块认证，以及后续申请计划。
- **涉及产品/型号**：ESP32-P4-Module；FCC ID：2BNXN-P4M。
- **根因**：公司在本次答复中确认认证类型为“限制性”；本记录依据公司答复，未核对原始FCC Grant及附属整合条件。
- **回复内容（解决方法）**：对外可说明：根据公司本次回复，该产品为限制性模块认证。此回复没有确认任意客户主机均可直接沿用、免除无线部分重新评估，也未提供其他模块认证申请计划或完成时间；相关主机适用范围需结合该证书与配套条件确认，不补造时间承诺。
  2026-11-04补充：本次读取2026-11-04《查询模块认证与天线要求》：该线程查阅RF报告CTB26042105601RF02及Grant，记录FCC ID2BNXN-P4M、Grant日期2026-09-15、DTS设备类别，但文件未明确Single/Limited模块类型；其“疑似Limited”仅为低置信度工程推测，不作证书分类依据，也不取代本聊天已有公司确认“限制性”的回复。正式范围仍缺Modular Approval Request/OEM整合说明，不能凭DTS类别、20cm条件或Module产品名判断完整模块批准。报告内容有15.249、GFSK和802.11b表述差异，原聊天建议实验室澄清，本次不补造合规结论。
- **相关报错/日志**：🔍 类型按公司答复记录；证书日期为客户问题转述，原始认证附件未提供。来源：2026-11-04用户在本聊天提供的客户问题及公司答复；采购意向100～1000件。

### 外置天线 U 版能否沿用 FCC 与 CE，支持哪些天线及增益
- **客户问题/现象**：询问FCC和CE是否可扩展至ESP32-P4-Module-32MB-U，以及支持天线型号和最大允许增益。
- **涉及产品/型号**：ESP32-P4-Module、ESP32-P4-Module-32MB-U。
- **根因**：公司原答为“限制性认证不带天线认证”，另有实测天线可配套；这是一条针对本产品的答复，不能概括为所有限制性认证均不涉及天线。
- **回复内容（解决方法）**：按公司答复，可提供部分已实测的配套天线，需要预定。该答复未明确FCC/CE能否直接扩展到U版，未列天线型号、规格或最大允许增益；这些参数保留待补充。实测可配套不等于天线已纳入证书范围，不宣称任意外置天线均获认证覆盖。
  2026-11-04补充：同日《查询模块认证与天线要求》的报告阅读记录：第6/27页写Internal/PCB Antenna、4.51dBi，未列厂家/型号/替换天线清单；它仅为受测组合的描述，不是任意外接天线的最大允许增益。报告通用条款出现6dBi也不能当本模组天线限值。原答后续纠正：模组RF默认可引至焊盘并可经预留电阻切至IPEX，报告中的PCB天线可能属于模组+底板受测组合，不能说裸模组自带PCB天线。准确路径/版次和证书覆盖仍待图纸/认证附件核实。
- **相关报错/日志**：🔍 待补天线清单、最大增益及对应认证覆盖说明；公司未提供预约交期。来源：2026-11-04用户在本聊天提供的客户问题及公司答复；采购意向100～1000件。

### 客户主机采用板载天线时，有无可直接照用的认证参考设计
- **客户问题/现象**：客户索要主机必须遵循的参考天线设计，包括PCB布局与匹配电路，以保持认证条件。
- **涉及产品/型号**：ESP32-P4-Module及客户主机的板载天线方案。
- **根因**：公司答复涉及重新进行天线设计与认证，但未提供可直接沿用的参考布局、匹配电路或整合指南。
- **回复内容（解决方法）**：保留公司回复：如采用板载天线方案，需要重新完成天线相关设计后再进行认证。该答复未细分是客户重新设计的主机天线还是沿用模组原天线，不能据此扩大为所有板载天线装配情况均有同一认证要求。应先明确实际天线方案，再由公司补充适用设计资料和认证条件；目前不宣称已有可直接照用的PCB/匹配参考设计。
  2026-11-04补充：同日报告/Grant阅读聊天记录补充：受测照片为模组与DEV-KIT组合，不能仅凭用底板测试就判定模块类型。原聊天读取Grant备注为天线与所有人员至少20cm，并需向用户说明RF暴露使用条件；该记录不证明贴身/佩戴使用已覆盖。材料未给天线净空、金属间距、板布局/匹配受控图、共存或外置馈线说明；仍索取OEM Integration、天线规格/清单及RF Exposure等配套资料。此次依据原聊天的文档阅读记录，并未独立复核完整认证申请包，未知条件不得补成已获批准。
- **相关报错/日志**：🔍 参考PCB布局、匹配电路及适用条件尚未给出。来源：2026-11-04用户在本聊天提供的客户问题及公司答复；采购意向100～1000件。

### P4 如何控制 C6 GPIO，ESP-Hosted 0.0.6 有远程 GPIO 命令吗
- **客户问题/现象**：询问GPIO调用及输入输出命令格式，随后提供esp_hosted-0.0.6(1).zip要求核对C6端接口。
- **涉及产品/型号**：ESP32-P4-Module、ESP-Hosted 2.12.12/所附0.0.6源码快照、GPIO Expander。
- **根因**：P4本地GPIO与远端C6 GPIO属于不同控制器。新版Hosted有GPIO Expander RPC API，但所附0.0.6压缩包处理表/协议未实现通用GPIO配置读写；源码出现gpio_config不等于支持远程命令。
- **回复内容（解决方法）**：P4本地使用ESP-IDF gpio_set_direction/set_level/get_level。远端功能需核对主从版本及GPIO Expander配置：2.12.12所核对API头为esp_hosted_cp_gpio.h，使用esp_hosted_cp_gpio_reset_pin、set_direction（H_CP_GPIO_MODE_INPUT/OUTPUT）、set_level及get_level(pin,&level)；pin是C6 GPIO号，不是模组焊盘号，读取值从指针返回，函数返回错误码。这是C API，不是可发送的串口文本。该能力自2.10.0引入，不适用于所附旧快照；若保留0.0.6，要同时补协议字段、C6请求处理/返回及P4封装，不能只改一端。C6自己控制GPIO则直接用本地GPIO API，不必RPC。避开SDIO/复位/启动等占用脚。[官方更新记录](https://github.com/espressif/esp-hosted-mcu/blob/main/docs/changelog.md)。
- **相关报错/日志**：🔍 压缩包静态检查未编译/实测；出厂二进制不能仅凭“0.0.6”名字判为精确对应源码，也未确认出厂已支持GPIO Expander。来源：2026-10-20“确认 ESP32-P4 GPIO 调用方式”及提供源码后的纠正。

### 模块有多少路硬件 UART
- **客户问题/现象**：商品页面只写支持 UART，没有说明具体数量，客户询问模块有几路串口。
- **涉及产品/型号**：ESP32-P4-Module、ESP32-P4。
- **根因**：Waveshare 商品页没有标数量；数量来自 ESP32-P4 数据手册。芯片包含 5 路 HP UART（UART0～UART4）和 1 路 LP UART。
- **回复内容（解决方法）**：主控共提供 6 路硬件 UART：UART0～UART4 五路高性能 UART，加一路低功耗 LP UART。UART0～UART4 可通过 GPIO Matrix 映射；“6 路控制器”不代表模块上有 6 个独立串口插座，实际可同时使用数量需结合模块引脚是否引出、GPIO 复用和板级外设占用判断。板载或外接 C6 的串口不计入这 6 路。
- **相关报错/日志**：无。

### 板载 C6 通过哪些引脚向 P4 传输 Wi-Fi 与蓝牙
- **客户问题/现象**：询问 C6 与 P4 的通信、蓝牙传输及 ESP-Hosted 作用，并追问六根 SDIO 是否已引出。
- **涉及产品/型号**：ESP32-P4-Module、ESP32-P4、ESP32-C6、ESP-Hosted。
- **根因**：C6 负责无线射频，P4 与 C6 之间以 SDIO 为主通信链路；ESP-Hosted 是在该链路上传送 Wi-Fi 控制/数据和蓝牙 HCI 数据的软件方案，不是独立硬件总线。C6 的 UART0 引到模组焊盘供烧录/日志，不是本模组的蓝牙主通道。
- **回复内容（解决方法）**：按 [ESP32-P4-Module V1.1 原理图](https://files.waveshare.com/wiki/ESP32-P4-Module/ESP32-P4-Module-datasheet.pdf)核对：C6 `GPIO19/SDIO_CLK→P4 GPIO18`、`GPIO18/SDIO_CMD→GPIO19`、`GPIO20～23/DATA0～3→GPIO14～17`，另有 `C6 GPIO2→P4 GPIO6` 和 `C6 CHIP_PU/EN←P4 GPIO54`。蓝牙可理解为“P4 NimBLE Host → ESP-Hosted/SDIO → C6 蓝牙 Controller → 天线”，不需找所谓“蓝牙 GPIO”或将 C6 UART 接 P4 UART；启用 BLE 还需两端版本匹配且 C6 固件支持 Hosted HCI。`C6_IO4～9`、`C6_IO13～15`、`C6_U0RXD/TXD` 只是另行引到焊盘，不应按数字误认作接到 P4 同号 GPIO。
  引出补充：P4 GPIO14～19 六根 SDIO 已在模组内部连接，未引到外部 88Pin，底板无需重连且不能从模组焊盘另用它们。GPIO6/54虽引出，仍连接C6控制/复位，使用无线时应保留。
  低功耗补充：C6 GPIO2→P4 GPIO6可用于C6唤醒休眠中的P4；GPIO54→C6 EN才是复位。需主从固件启用并正确配置唤醒功能，不是连线后自动生效，常规数据仍走SDIO。所给板图为R52=0Ω唤醒线、R54=0Ω复位线，位号不能跨板照搬。[Hosted 2.8.3低功耗示例](https://components.espressif.com/components/espressif/esp_hosted/versions/2.8.3/examples/host_network_split__power_save?language=en)。来源：2026-10-21“查明 GPIO6 与 C6 GPIO2 的用途”。
  增量补充（2026-10-31整理）：2026-10-28 Module-U软件入口：先用Platform examples/esp-idf/10_wifistation，目标esp32p4，配置2.4GHz凭据并保留Hosted/esp_wifi_remote和板级SDIO；P4应用使用esp_wifi接口。已有匹配C6固件时日常只更新P4，擦除/刷其他C6固件后需恢复；自制底板另核对供电/复位/天线，未客户底板联调。
  2026-11-02补充：《确认模块是否支持5.8G Wi-Fi》明确本Module/Module-U板载C6只能2.4GHz Wi-Fi，不能连接5GHz/5.8GHz热点；Wi-Fi6不等于双频。需要5GHz时按具体C5双频产品重新选型，不承诺直接替焊C6可用。[该模组商品页](https://www.waveshare.net/shop/ESP32-P4-Module.htm)。
  2026-12-01增量补充：2026-11-27客户为P4 v1.x，问C6出厂Hosted与Slot1@400kHz超时：按标准出厂配置有C6从机固件，不能由当前握手超时推断空Flash；客户C6现场内容未读。GPIO54低后高是复位启动，GPIO6为唤醒线，不混为同一功能。先用匹配v1.x的官方10_wifistation、独立构建目录只更新P4作对照，保留C6。原答的esp32p4_rev1_3.defaults是当时仓库快照；本次FAQ列config/esp32p4_rev_pre_v3.defaults等共享配置，实际以所用commit为准。400kHz是正常探测频率：CMD5无响应查GPIO、EN、IO9及C6冷启动日志；Card init success后等不到INIT再查Hosted数据通道和主从锁定依赖，通用SDMMC探测不等于Hosted初始化。仍无客户完整双端日志或复测。
- **相关报错/日志**：🔍 映射依据 V1.1 图纸，其他硬件版次应复核。相关软件配置见 [[ESP32-P4-Module-DEV-KIT#如何通过板载 C6 实现 BLE，需要哪些组件]]。
- **来源与资料**：[标准出厂固件说明](https://docs.waveshare.net/ESP32-P4-Module-DEV-KIT/FAQ/)；[版本构建说明](https://github.com/waveshareteam/ESP32-P4-Platform/blob/main/docs/ESP32P4_REVISION_CONFIG.md)；[Hosted初始化](https://github.com/espressif/esp-hosted-mcu/blob/main/docs/getting-started-mcu.md#1-sdio)；2026-11-27《核实 P4 模组 C6 固件》。

### 使用百兆网口会与板载 C6 Wi-Fi 的 SDIO 引脚冲突吗
- **客户问题/现象**：自制底板担心使用百兆网后无法使用Wi-Fi。
- **涉及产品/型号**：ESP32-P4-Module/Module-U、RMII、ESP-Hosted。
- **根因**：内部C6用P4 GPIO14～19的SDIO，不是把所有SDIO/RMII复用候选脚都占用。官方底板的RMII可避开该组信号。
- **回复内容（解决方法）**：可参考官方底板：TX_EN49、TXD0/1=34/35、CRS_DV28、RXD0/1=29/30、REF_CLK50，MDC31、MDIO52、PHY_RST51；保留GPIO6/54给C6控制。RMII数据信号需选芯片允许的候选脚，不能任意映射；软件分别初始化ETH及Hosted Wi-Fi。自制底板的设计审核、程序联调和整机验证由客户负责，可提供参考图纸。[底板图](https://files.waveshare.com/wiki/ESP32-P4-Module-DEV-KIT/ESP32-P4-Module-DEV-KIT.pdf)。
- **相关报错/日志**：⚠️ 图纸支持同时使用，不代表客户底板已经双网络实测；数字为P4 GPIO，不是模组焊盘。

### 同名 V1.1 图纸是否已完成 Rev3.2 硬件适配
- **客户问题/现象**：对比公开模组图与客户提供的新V1.1图，询问是否适用于P4 Rev3.2。
- **涉及产品/型号**：ESP32-P4-Module V1.1、ESP32-P4NRW32/NRW32X、R1、MP1605。
- **根因**：旧图U8-54的核心电源跳线R1标NC；新图改0Ω、芯片标NRW32X，C111改1pF，但两图DCDC仍标R32/R35=200kΩ、C27=NC。图纸名称/芯片后缀不足以确认实板revision。
- **回复内容（解决方法）**：新图已接通54脚到ESP_VDD_HP，不能接3.3V。Rev3.x供电设计还需结合MP1605确认反馈/补偿网络和稳定性，不要把乐鑫参考电路的499kΩ/22pF不加分析地照搬到另一DCDC。核对实装BOM、芯片识别和硬件验证记录；固件按Rev3.x成套重编。[乐鑫硬件指南](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32p4/schematic-checklist-esp32p4.html)。
- **相关报错/日志**：🔍 新旧图均名V1.1，不能据此宣布整体已通过Rev3.2验证。C111为C6射频匹配变更，不能证明P4供电已验证。

### SOM 模组是什么，自制底板如何连接和烧录
- **客户问题/现象**：客户准备为 ESP32-P4-Module 设计底板，询问 SOM 含义、最小系统接线，以及是否只能通过 USB 下载、能否保留 UART0 下载。
- **涉及产品/型号**：ESP32-P4-Module、ESP32-P4、ESP32-C6。
- **根因**：该产品属于 SOM（System on Module，系统级模组）：已集成 P4、C6、Flash、PSRAM、晶振、核心电源和内部 SDIO，但仍需底板提供 3.3V、地、接口、BOOT/RESET及应用外围。ESP32-P4 同时支持原生 USB Serial/JTAG 与 UART0 下载，并非只能使用 USB。
- **回复内容（解决方法）**：最小底板应将模组 85/86 的 `ESP_3V3` 都接稳定 3.3V，84 `VBAT` 无独立后备电源时接 3.3V，1/3/15/33/40/47/52/83 全部接地；87 `ESP_EN` 预留复位按键，63 `GPIO36/BOOT_EN` 在所查版本已由模组内 R46=10kΩ 上拉，底板无需默认重复添加并应避免拉低，62 `GPIO35/BOOT` 建议上拉并预留按键到 GND。原生 USB 下载使用模组 50 `GPIO24/D-`、51 `GPIO25/D+`；UART0 下载使用 64 `GPIO37/U0TXD`、65 `GPIO38/U0RXD`，连接 USB转串口或测试点，并保留 BOOT/RESET。USB VBUS 5V 必须先稳压到 3.3V，不能直接接 ESP_3V3。若需维护 C6，还应预留模组 4/5 的 C6 UART、9 `C6_IO9`、10 `C6_IO8`；GPIO54保留给C6复位。模组66 `ESP_LDO_VO4` 是内部 LDO 输出，不是普通3.3V输入。
  2026-11-24增量补充：所查板的原生USB Serial/JTAG为模组50/51脚（GPIO24 D−/GPIO25 D+），直接接USB数据线，不经USB-TTL；48/49脚USB_DM/DP属于另一组USB OTG/DFU，不能与50/51并到同一USB口。USB Serial/JTAG通常可自动进入下载；无枚举时先手动BOOT复位诊断，不能以反复按BOOT替代接线核对。85/86脚3.3V、87脚EN为高；复位采样62脚GPIO35为低、63脚GPIO36应为高，所给版本模组内R46已有10kΩ上拉，底板无需默认重复添加且勿拉低。按现象区分完全无设备、未知设备黄叹号和已有COM但插件不列出；再查数据线、USB线序/供电/strap与驱动。50/51的COM在VS Code用UART/esptool下载方式，名称不代表外置USB-TTL。48/49的DFU可手动BOOT进入，枚举/驱动及工具走DFU流程，不要求出现COM；ROM下载速度也不能等同USB HS运行速度。
  2026-11-25增量补充：新增飞线案例“能打印串口但烧不进去”应先分清单向日志与双向握手。P4 UART0用64脚GPIO37 TX→USB-TTL RX、65脚GPIO38 RX←USB-TTL TX；4/5脚属于C6 UART，不可混淆。3.3V逻辑且共地，62脚BOOT在复位采样为低、63脚高、87脚EN短暂拉低后释放。115200监视器先确认waiting for download，再关闭监视器，Flash Download Tool选ESP32-P4/UART/115200，先Chip Info只读握手。仍跑旧程序就量BOOT/EN实际电平；已经等待下载但超时，优先断电查USB-TTL TX→65脚通断/连锡。照片部分被飞线遮挡，不能仅凭能打印日志认定模组损坏。
- **相关报错/日志**：🔍 引脚号是 88Pin 模组焊盘号，不是 P4 裸芯片封装脚；量产前应按实际模组硬件版本复核原理图、封装和射频设计。
  🔍 原问答多轮图纸与接线分析；自制底板尚未枚举成功或完成烧录验证。 来源：2026-11-19《确认烧录口 GPIO 引脚》。
  ⚠️ 新案例尚缺复位后日志、完整烧录报错和焊盘测量；未确认恢复。
- **来源与资料**：2026-11-25《排查 ESP32-P4 模块烧录失败》；[模组焊盘图](https://www.waveshare.com/w/upload/8/8e/900px-ESP32-P4-Module-details-5.jpg)；[V1.1原理图](https://files.waveshare.com/wiki/ESP32-P4-Module/ESP32-P4-Module-datasheet.pdf)；[下载指南](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32p4/hardware-development-esp32p4.html#download-guidelines)。

### 32MB-U 的 C6 有 8MB Flash，为何固件按 4MB 配置
- **客户问题/现象**：客户截图称C6只有4MB，并问分区是否自行定义、能否改8MB。
- **涉及产品/型号**：ESP32-P4-Module-32MB-U，C6 ESP-Hosted0.0.6从机工程。
- **根因**：按原问答所查该版资料，C6H8对应C6FH8封装内8MB Flash；型号32MB指P4侧NOR Flash。硬件容量、工程Flash Size和分区布局是三件事。
- **回复内容（解决方法）**：所给0.0.6快照的slave/sdkconfig.defaults配置4MB，sdkconfig.defaults.esp32c6启用自定义partitions.esp32c6.csv；ota_0/ota_1各1536KiB，结束地址0x310000。可在C6工程改Flash Size为8MB并按需调整分区，再重编译配套C6固件；不是改P4工程。不能只改容量标签就扩展OTA分区，也不能把这份源码布局当客户当前出厂镜像；先按实物料号、Flash识别及只读导出的分区确认。保持主从协议和恢复方案兼容。
- **相关报错/日志**：🔍 2026-11-30截图问答（聊天01a22bc0-d3a2-7fe1-869e-f76b141b0bea）；本次静态复核三个配置文件，未读取客户C6或重刷。该8MB说明仅按所查32MB-U版资料，不外推所有C6模组。
- **来源与资料**：[模组原理图](https://files.waveshare.com/wiki/ESP32-P4-Module/ESP32-P4-Module-datasheet.pdf)；[C6数据手册](https://documentation.espressif.com/esp32-c6_datasheet_en.pdf)；[IDF分区表](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c6/api-guides/partition-tables.html)；[[FAE/资源/资料/ESP32-P4-Module/ESP32-P4-Module-C6-Hosted006分区配置-2026-12-01.txt|本地配置快照摘录]]。

## 其他问题

### 设置 20dBm 但 IPEX 实测 10dBm 如何定位
- **客户问题/现象**：客户同模组自制底板，功率设20dBm，IPEX读10dBm，追问天线报告能否证明功率。
- **涉及产品/型号**：ESP32-P4-Module-U、ESP32-C6、CA-C03匹配报告。
- **根因**：软件最大功率上限、实际速率功率及测量口径不同；差10dB需核查，不能直接认定正常或模组故障。
- **回复内容（解决方法）**：esp_wifi_set_max_tx_power单位0.25dBm，20dBm对应80，核对调用/返回/读取；不同速率实际功率有别。确认是模组自身还是底板IPEX，只有串入的馈线/匹配才纳入该测量路径。按固定信道/速率RF测试、包内平均功率、带宽总功率及线缆衰减补偿对比正常样品，并测发射时供电。20dBm包内、10%占空比时整段均值10dBm仅计算例子。天线报告VSWR/dBi增益/效率不等于dBm传导功率，不能用约30%效率解释该差异；报告没给20dBm设置下实测功率。
- **相关报错/日志**：🔍 2026-10-29问答，未给仪器/代码/波形，不判责任。[功率API](https://docs.espressif.com/projects/esp-idf/en/v5.5/esp32c6/api-reference/network/esp_wifi.html)。

### 怎样通过模组焊盘给 C6 烧录或恢复固件
- **客户问题/现象**：询问核心模组的 C6 可用哪些烧录方式。
- **涉及产品/型号**：ESP32-P4-Module、ESP32-C6、88Pin 焊盘。
- **根因**：C6 UART0 已引出；Slave OTA 则依赖 C6 正常运行及配套 Hosted/分区，不能救砖。
- **回复内容（解决方法）**：外接 3.3V TTL：模组4=C6 RX接适配器TX、5=C6 TX接RX，共地；9=C6 IO9在断电时接GND，10=C6 IO8保持上拉。P4也应停在下载模式，避免应用干扰C6 EN；自制底板按62/63的BOOT条件处理。先用115200、目标esp32c6，按固件包地址烧录；成功后断电拆IO9短接。保持P4/C6 Hosted成套，能正常通信时可评估SDIO Slave OTA。[模组资料](https://docs.waveshare.net/ESP32-P4-Module/)。
- **相关报错/日志**：🔍 焊盘号不是裸芯片脚号，未实板烧录。C6识别后切到460800失联时，先以115200读取flash-id，再用--no-stub对照，不能由C6 revision推断P4版本。

### 客户索要“32M 模组固件”时应先确认什么
- **客户问题/现象**：客户称使用图片中的32M内存模组，希望发送对应固件。
- **涉及产品/型号**：ESP32-P4模组，具体板次和固件用途未明确。
- **根因**：“32M”可能指PSRAM而非Flash；相同内存容量不代表适用同一底板/屏幕固件。
- **回复内容（解决方法）**：先确认完整型号、底板/屏幕、P4 revision、Flash与PSRAM容量，以及要出厂测试还是某功能例程。可回复“请确认需要出厂测试固件还是功能例程，32M是否指PSRAM”；信息齐全后按对应版本选包，不按口述容量直接发通用BIN。
- **相关报错/日志**：🔍 原问答只完成需求澄清，未确认应提供的固件或镜像。

### 能否寄送至 JLCPCB 元件仓库进行寄料组装
- **客户问题/现象**：客户希望将模组送到JLCPCB元件仓库，交由其完成贴片组装。
- **涉及产品/型号**：ESP32-P4-Module、JLCPCB寄料组装。
- **根因**：公司支持为客户委托JLCPCB贴片的需求配合寄料。
- **回复内容（解决方法）**：公司答复可以：如需由JLCPCB完成贴片，可将模组寄送至其元件仓库用于寄料组装。具体仓库收料要求、收货信息、包装与订单执行细节需随实际组装订单确认；本答复不是已发货记录。
- **相关报错/日志**：状态：公司已确认可配合，尚无具体寄料订单或收料结果。来源：2026-11-04用户在本聊天提供的客户问题及公司答复；采购意向100～1000件。

### 量产能否代烧录客户 P4 与 C6 固件，费用及后续升级如何安排
- **客户问题/现象**：客户询问量产时能否预烧录其提供的ESP32-P4/ESP32-C6固件。
- **涉及产品/型号**：ESP32-P4-Module、ESP32-P4、ESP32-C6；1000件代烧录报价。
- **根因**：代烧录属于额外收费服务；通过P4更新C6则依赖预装固件的通信和升级能力。
- **回复内容（解决方法）**：公司可代烧录客户提供的P4/C6固件，需要额外支付烧录费。本次提供的1000件烧录费用为750美元，折合0.75美元/件；按本次报价记录，其他数量和后续订单以实际确认为准。客户也可不委托代烧录，公司建议后续通过程序升级，由P4程序更新C6。结合已有知识库，若采用ESP-Hosted/SDIO Slave OTA，必须先有可启动、支持对应OTA RPC与分区的C6固件，并与P4端兼容；它不是在空白C6或损坏bootloader上自动完成首次烧录的方案。具体路径见[[ESP32-P4-通用问题#如何由 P4 通过 SDIO OTA 更新板载 C6 固件]]。
- **相关报错/日志**：状态：公司已确认服务可提供及本次报价；客户双端固件、交付包和量产升级流程尚未验证。来源：2026-11-04用户在本聊天提供的客户问题及公司答复；采购意向100～1000件。
