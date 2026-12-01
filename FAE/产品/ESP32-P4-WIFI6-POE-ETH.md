---
产品: ESP32-P4-WIFI6-POE-ETH
tags: [FAE, ESP32-P4, ESP32-C6, BLE, ESP-Hosted]
商品链接: https://www.waveshare.net/shop/ESP32-P4-WIFI6-POE-ETH.htm
---

# ESP32-P4-WIFI6-POE-ETH

> [!important] ⚠️ 产品参数 / 规格优先
> 本页已将刷新率、供电/电流/电压、接口数量与类型、芯片/存储、尺寸结构及外设能力等**产品参数类问题集中置顶**。参数可能随硬件版本或批次变化；对外回复前请核对准确型号、PCB/芯片版本及条目中的 ⚠️/🔍 标记。

## ⚠️ 产品参数 / 规格（优先查看）

### MP1658 与整板 5V 电源轨的电流上限
- **客户问题/现象**：询问 MP1658GTF-Z 的最大输入电流、整板 `VCC_5V` 电源轨上限，以及能否从 5V 端子或 USB-A 给 4G 模块供电。
- **涉及产品/型号**：ESP32-P4-WIFI6-POE-ETH、4G 蜂窝模块。
- **根因**：原理图中的 `3A MAX` 是 MP1658 将 5V 降为 3.3V 的输出能力，不是 MP1658 固定输入电流，也不是整板 5V 母线的统一限流值。5V 端子直接连接 `VCC_5V`，可用电流由 USB-C 或 PoE 上游能力、主板自身负载、走线和连接器共同决定；USB-A VBUS 另经过 DIO7003 限流开关。
- **回复内容（解决方法）**：不要把 MP1658 的 3A 标注解释为 5V 端子可向外稳定输出 3A。Type-C 使用 5V/3A 电源时，应将其视为整板总输入预算，再扣除主板、屏幕、音频和其他外设峰值功耗。USB-A VBUS 按不超过 2A 连续负载设计；DIO7003 的限流点典型约 2.5A，规格范围约 2.1～3.1A。PoE 供电时应以实际配套 PoE 模块的 5V 输出额定值为准。4G 模块最好独立使用 5V/3A 或更高余量电源并与开发板共地；若共用一个电源，应从电源端分别给开发板和 4G 模块分支，不让蜂窝发射峰值电流经过板上 5V 针脚和 PCB 走线。
  2026-11-06补充：2026-11-05《确认 PoE 同时供电能力》追问仅PoE供主板、扬声器、摄像头和10.1屏：当时D套餐列10.1-DSI-TOUCH-A/摄像头/8Ω2W喇叭；屏资料5V0.8A约4W且需单独电源线，不能只接DSI。以上为指定套餐/屏的参考，未附PoE模块持续额定输出或组合满载测试。按实际PoE模块及转换效率分配总预算，再在最高背光、采集、无线和目标音量下测启动峰值、板/屏端电压及温升，不承诺仅因有PoE与套餐就无需额外供电，也不套用Module-DEV-KIT的另一款PoE HAT额定值。
- **相关报错/日志**：⚠️ 官方未给出 5V 端子的对外持续输出电流额定值；PoE 模块的具体电流也需按实物料号确认。DIO7003 的 2A 连续值仅适用于 USB-A VBUS 通路。

### 搭配 OV5647 摄像头可达到多少帧率
- **客户问题/现象**：询问ESP32-P4-POE-ETH-KIT-A或ESP32-P4-WIFI6-POE-ETH搭配套装摄像头时的帧率。
- **涉及产品/型号**：ESP32-P4-POE-ETH-KIT-A、ESP32-P4-WIFI6-POE-ETH、OV5647、ESP32-P4。
- **根因**：ESP32-P4官方视频能力可达1080P@30FPS并支持H.264/JPEG硬件编码；当前微雪示例也可能把OV5647输入配置为RAW8 800×1280@50FPS，但传感器输入时序不等于经过ISP、编码、显示或网络传输后的端到端帧率。
- **回复内容（解决方法）**：对外可回复“套装OV5647配合ESP32-P4最高按1080P@30FPS采集与硬件编码理解；降低分辨率可配置更高摄像头输入帧率，实际输出取决于ISP、编码、显示和网络流程”。不要直接把OV5647在树莓派环境的720P@60FPS或VGA@90FPS承诺为本板实测结果。
- **相关报错/日志**：⚠️ 800×1280 RAW8 50FPS是示例输入配置，不代表PoE网络推流或LCD显示可稳定输出50FPS。

### 是否具备连续长视频录制的编码和存储能力
- **客户问题/现象**：希望录制数小时长视频，询问该硬件的编码和存储能力。
- **涉及产品/型号**：ESP32-P4-WIFI6-POE-ETH、MIPI-CSI、H.264、MicroSD/TF。
- **根因**：具备摄像头输入、P4 H.264 Baseline 硬件编码及 TF 卡存储条件；32MB PSRAM 为运行缓存，Flash 主要用于固件/资源，不能作为长录像主要空间。1080p@30fps 是平台编码指标，不是整板数小时连续录像验证结果。
- **回复内容（解决方法）**：开发“采集→编码→缓存→持续写 TF 卡”的流水线，并测试掉帧、供电、温升、写卡延迟和卡满处理；需要 MP4 时还需封装和正确关闭文件。FAT32 单文件上限约 4GB，应按时长/容量分段并支持异常断电恢复。仅计算视频负载时，2/4/8Mbps 约占 0.9/1.8/3.6GB 每小时，未含音频、封装和预留空间；这不证明具体容量 TF 卡已适配。先测单路 720p/30fps，再提高到 1080p/30fps。[本型号资料](https://docs.waveshare.net/ESP32-P4-WIFI6-POE-ETH/)、[乐鑫编码说明](https://docs.espressif.com/projects/esp-techpedia/en/latest/esp-friends/solution-introduction/multimedia/component-description/esp-h264.html)、[FatFs 限制](https://elm-chan.org/fsw/ff/doc/appnote.html)。
- **相关报错/日志**：⚠️ 未见本板数小时或 24 小时录像实测，不能承诺出厂固件已实现。2026-10-08 所查产品文档标注 32MB NOR Flash，实板容量按批次核对。来源：客户问答“确认长视频录制能力”。

### PoE 和 Type-C 能否同时连接
- **客户问题/现象**：询问 PoE 网线供电与 Type-C 供电/串口调试同时接入是否安全。
- **涉及产品/型号**：ESP32-P4-WIFI6-POE-ETH。
- **根因**：按该型号公开原理图分析，两路供电入口有板上电源路径处理；同系列 PoE 板的官方 FAQ 明示可同时接入，但该型号 FAQ 未单独给出双供电结论。
- **回复内容（解决方法）**：在原厂配套 PoE 模块、标准 PoE 供电设备和正常 5V Type-C 电源条件下，按原理图判断可同时连接，用 Type-C 查看串口日志；两路供电能力不会相加。若是早期批次、改板或更换 PoE 模块，应按实际版次复核电源路径和防反灌，再做带电测试。[本型号原理图](https://files.waveshare.com/wiki/ESP32-P4-WIFI6-POE-ETH/ESP32-P4-WIFI6-POE-ETH-Schematic.pdf)、[同系列 FAQ](https://docs.waveshare.net/ESP32-P4-ETH/FAQ/)。
- **相关报错/日志**：⚠️ “可同时接”是结合本型号图纸与同系列 FAQ 的判断，并非该型号 FAQ 的直接声明。

### 能否像树莓派一样通过 SSH 登录
- **客户问题/现象**：客户问连接网络后是否可SSH登录。
- **涉及产品/型号**：ESP32-P4-WIFI6-POE-ETH、ESP-IDF固件。
- **根因**：以太网或获得IP不等于运行SSH服务和Shell；本板常规ESP-IDF应用也不是预装Linux桌面系统。
- **回复内容（解决方法）**：原答默认不能按树莓派方式SSH登录。日志/调试通常用USB串口；远程业务可自行开发HTTP/MQTT等。确需SSH时需选型移植SSH服务并实现认证/命令处理，未找到本型号出厂成品SSH方案，不把网络可达当服务已存在。
- **相关报错/日志**：🔍 默认固件/开发范围说明，未移植SSH或做远程登录验证。来源：2026-11-06《确认 ESP32-P4 是否支持 SSH》，本次完整读取原问答；除另注外未实板复测。

### 网口 PoE 能否接 12V，802.3af 的电压范围如何理解
- **客户问题/现象**：客户询问802.3af电压及本板能否使用12V PoE。
- **涉及产品/型号**：ESP32-P4-WIFI6-POE-ETH，SKU32832。
- **根因**：标准PoE与被动12V注入不同；PSE输出与PD受电输入范围也不同。
- **回复内容（解决方法）**：本型号按标准48V PoE交换机/注入器使用，不把12V被动PoE接到网口期待正常受电。802.3af常见标称48V，PSE正常输出44～57V、PD为计入线损的37～57V；这是标准范围，不能替代板级各电源接口额定。只有12V电源时先用匹配降压模块输出稳定5V，再接本板5V端子，网口仍用于联网。
- **相关报错/日志**：🔍 2026-12-01《查询802.3af供电电压》两轮；无12V注入或5V带载测试。
- **来源与资料**：[本型号资料](https://docs.waveshare.net/ESP32-P4-WIFI6-POE-ETH/)；[TI PoE标准电压表](https://www.ti.com/document-viewer/lit/html/SSZT530/GUID-C380D019-4CB4-409D-8526-06DF8E0F00BF)。

### 与 WIFI6-DEV-KIT-C 套装有什么主要区别
- **客户问题/现象**：比较DEV-KIT-C与POE-ETH基础款的配置与选型。
- **涉及产品/型号**：ESP32-P4-WIFI6-DEV-KIT-C、ESP32-P4-WIFI6-POE-ETH基础款。
- **根因**：C后缀在此是具体套装，不代表所有C产品同硬件；板级差异与随附屏/相机需分开。
- **回复内容（解决方法）**：原问答所查DEV-KIT-C随10.1寸DSI触摸屏、OV5647和喇叭，PoE需另配扩展；POE-ETH基础款集成PoE，屏/相机另选。两者都有P4+C6、百兆网口及CSI/DSI。所查DEV-KIT为16MB Flash/32MB PSRAM、两个Type-C并有耳机口；POE-ETH为32MB/32MB、一个UART Type-C，原生USB在Type-A，配外置天线。大屏开发套装与现场单网线供电按需求选择；采购按当时SKU清单、板次核对，不当作永久装箱保证。
- **相关报错/日志**：🔍 2026-11-30《查找两款 ESP32-P4 开发板区别》；资料选型，无兼容互刷或性能实测。
- **来源与资料**：[DEV-KIT资料](https://docs.waveshare.net/ESP32-P4-WIFI6-DEV-KIT/)；[POE-ETH资料](https://docs.waveshare.net/ESP32-P4-WIFI6-POE-ETH/)；[DEV-KIT-C清单](https://www.waveshare.net/shop/ESP32-P4-WIFI6-DEV-KIT-C.htm)。

## 其他问题

### C6 Hosted 声明支持 BLE HCI，但蓝牙控制器初始化无确认
- **客户问题/现象**：Wi-Fi 可用且 C6 上报 HCI 能力，但 P4 启动蓝牙控制器失败；客户希望确认出厂 Hosted 版本并寻找更可靠的蓝牙实现方案。
- **涉及产品/型号**：ESP32-P4-WIFI6-POE-ETH、ESP32-C6。
- **根因**：ESP32-P4 本身没有 Wi-Fi/蓝牙射频；P4 运行蓝牙 Host，C6 运行 Controller 并负责射频，双方通过 ESP-Hosted/SDIO 传输 HCI。P4 与 C6 的 ESP-Hosted 版本、RPC 协议和蓝牙配置不匹配时，即使 C6 声明 HCI 能力也可能初始化失败。
- **回复内容（解决方法）**：优先使用经过该型号实机验证的成套 P4 示例与 C6 固件：P4 启用 Hosted Bluetooth 和 NimBLE、关闭本地 Controller；C6 使用同版本 ESP-Hosted Slave，启用 BLE Controller 与 Hosted HCI over SDIO。不要把面向 ESP32-S3 单芯片的蓝牙工程直接套到 P4，也不要只烧 P4 或随意打开两个宏。通过 C6 UART 启动日志查询 `ESP-Hosted-MCU Slave FW version :: X.Y.Z`，再与 P4 的 `dependencies.lock` 对照；用户历史实测过一块 C6 为 `0.0.6`，但版本号本身不能证明兼容。若不能修改 C6，只有外接独立蓝牙模块；另一方案是把完整蓝牙业务运行在 C6 上，由 P4 经 UART/自定义协议控制，但开发量更大。
  通信架构补充（2026-10-31）：正常架构为 `P4 应用 → esp_wifi_remote / ESP-Hosted Host ⇄ 板内 SDIO ⇄ ESP32-C6 ESP-Hosted Slave → 无线网络`。SDIO 的 CLK、CMD、DAT 信号已由板内走线连接，使用对应官方固件不需要再用杜邦线把 P4 UART 与 C6 UART 相连。P4 编写业务并经适配层使用 `esp_wifi_init()`、`esp_wifi_set_config()`、`esp_wifi_start()`、`esp_wifi_connect()` 等 API；C6 负责无线射频和从机业务。若启用 BLE，P4 的 Host 与 C6 Controller 还需匹配的 Hosted HCI/VHCI 支持，不能由 Wi-Fi 正常推断 BLE 已开启。若板上引出 C6 UART，通常用于独立烧录/日志维护，并非该产品默认的 Wi-Fi AT 主通道。保持本型号 P4 端依赖、SDIO 配置与 C6 从机固件配套，主从版本号数值不必相同；不要改刷普通 ESP-AT，也不要把 P4 镜像写给 C6。已有兼容从机固件时，日常只更新 P4 应用；仅烧 P4 不会自动更新从机。 支持2.4 GHz Wi-Fi 6与BLE，不把Wi-Fi 6等同5 GHz，也不把BLE等同经典蓝牙音频。 [本型号官方资料](https://docs.waveshare.net/ESP32-P4-WIFI6-POE-ETH/)，本次板内连接依据本地 Docs_zh 的 `ESP32-P4-WIFI6-POE-ETH/Product-Overview.md`。
- **相关报错/日志**：历史实测：`I (...) fg_mcu_slave: ESP-Hosted-MCU Slave FW version :: 0.0.6`；应关注 C6 能力列表是否包含 `HCI over SDIO` 和 `BLE only`。
