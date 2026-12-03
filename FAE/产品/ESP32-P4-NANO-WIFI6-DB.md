---
产品: ESP32-P4-NANO-WIFI6-DB
tags: [FAE, ESP32-P4, 以太网, 结构尺寸]
商品链接: https://www.waveshare.net/shop/ESP32-P4-NANO-WIFI6-DB.htm
---

# ESP32-P4-NANO-WIFI6-DB

开发框架说明：[[ESP32-通用问题#ESP-IDF 示例没有创建任务也算基于 FreeRTOS 吗]]。

> [!important] ⚠️ 产品参数 / 规格优先
> 本页已将刷新率、供电/电流/电压、接口数量与类型、芯片/存储、尺寸结构及外设能力等**产品参数类问题集中置顶**。参数可能随硬件版本或批次变化；对外回复前请核对准确型号、PCB/芯片版本及条目中的 ⚠️/🔍 标记。

## ⚠️ 产品参数 / 规格（优先查看）

### P4 与板载 C5 如何连接和通信，是否需要另接串口
- **客户问题/现象**：询问本产品P4和无线芯片之间的连接、通信方式，以及是否需要外接串口/AT固件。
- **涉及产品/型号**：ESP32-P4-NANO-WIFI6-DB、ESP32-C5、ESP-Hosted。
- **根因**：P4本身不带Wi-Fi/Bluetooth射频；本产品的板载ESP32-C5作为无线协处理器，通过SDIO连接P4，软件使用ESP-Hosted；SDIO物理总线与其上的RPC/网络数据不是同一概念。
- **回复内容（解决方法）**：正常架构为 `P4 应用 → esp_wifi_remote / ESP-Hosted Host ⇄ 板内 SDIO ⇄ ESP32-C5 ESP-Hosted Slave → 无线网络`。SDIO 的 CLK、CMD、DAT 信号已由板内走线连接，使用对应官方固件不需要再用杜邦线把 P4 UART 与 C5 UART 相连。P4 编写业务并经适配层使用 `esp_wifi_init()`、`esp_wifi_set_config()`、`esp_wifi_start()`、`esp_wifi_connect()` 等 API；C5 负责无线射频和从机业务。若启用 BLE，P4 的 Host 与 C5 Controller 还需匹配的 Hosted HCI/VHCI 支持，不能由 Wi-Fi 正常推断 BLE 已开启。若板上引出 C5 UART，通常用于独立烧录/日志维护，并非该产品默认的 Wi-Fi AT 主通道。保持本型号 P4 端依赖、SDIO 配置与 C5 从机固件配套，主从版本号数值不必相同；不要改刷普通 ESP-AT，也不要把 P4 镜像写给 C5。已有兼容从机固件时，日常只更新 P4 应用；仅烧 P4 不会自动更新从机。 本型号文档列出的P4侧信号为CLK=GPIO18、CMD=GPIO19、D0～D3=GPIO14～17、从机RESET=GPIO54；GPIO号属于P4，不是C5同号引脚，按实板版本复核。 支持2.4 GHz / 5 GHz 双频 Wi-Fi 6与BLE，不把Wi-Fi 6等同5 GHz，也不把BLE等同经典蓝牙音频。
- **相关报错/日志**：🔍 本次为产品资料/软件架构核对，未逐板实测；SDIO具体引脚及下载接口按本型号实板/原理图，不套用其他P4板。[本型号官方资料](https://docs.waveshare.net/ESP32-P4-NANO-WIFI6-DB/)，本次板内连接依据本地 Docs_zh 的 `ESP32-P4-NANO-WIFI6-DB/Product-Overview.md`。核对日期：2026-10-31。

### 能否不启 AP 热点用 SmartConfig 配网
- **客户问题/现象**：希望手机ESPTouch配网而不打开设备AP。
- **涉及产品/型号**：ESP32-P4-NANO-WIFI6-DB、ESP32-C5。
- **根因**：C5支持SmartConfig不等于P4 Hosted现成工程已集成对应API和事件。
- **回复内容（解决方法）**：可开发ESPTouch/ESPTouch v2，需核对主从固件、Hosted支持和手机/网络条件。按当时配套示例未列专门例程，不承诺出厂直接可用。
- **相关报错/日志**：⚠️ 2026-10-26资料核对，未实板配网测试。

### 板载 Type-C 能否直接 JTAG，USB 转接线如何选
- **客户问题/现象**：希望用USB-A到Type-C线直接调试，追问转接线外观。
- **涉及产品/型号**：ESP32-P4-NANO-WIFI6-DB。
- **根因**：板载Type-C走USB-UART，内置JTAG的GPIO24/25需另外引出。
- **回复内容（解决方法）**：用无转换芯片的USB信号转接板/短线：D−→24、D+→25、GND共地，板载Type-C供电时转接VBUS不接；不能用TX/RX USB-TTL线，不能只按线色接。安装驱动，运行openocd -f board/esp32p4-builtin.cfg，观察内核识别/3333端口；退出手动OpenOCD后用VS Code F5，同一固件ELF。优先避免外部四线JTAG所需的eFuse及GPIO34复用变更。
- **相关报错/日志**：🔍 2026-10-27图纸核对，未实板调试。

### RJ45 是否为最高器件，结构高度是多少
- **客户问题/现象**：为外壳限高设计确认板上最高器件和 RJ45 网口高度。
- **涉及产品/型号**：ESP32-P4-NANO-WIFI6-DB、HBJ-6117ANL。
- **根因**：板上最高器件应为 RJ45 网口；官方尺寸图中的 7.01mm 是排针方向的横向尺寸，不是网口高度。原理图标注的网口型号为 HBJ-6117ANL。
- **回复内容（解决方法）**：按连接器规格估算，RJ45 本体从 PCB 上表面到金属壳顶部约 13.5mm；若按常见 1.6mm PCB 计算，板底到顶部约 15.1mm，外壳内部建议至少预留 16mm。用于开模或严格限高时，应实测样板或向微雪索取完整 2D 结构图与高度公差。
- **相关报错/日志**：🔍 13.5mm 为器件规格估算值，不是当前产品页面给出的整板公差保证值。

### 能否同时处理一路 CSI 和一路 USB 摄像头
- **客户问题/现象**：希望同时连接一个MIPI-CSI摄像头和一个USB摄像头，并同时采集、处理两路画面。
- **涉及产品/型号**：ESP32-P4-NANO-WIFI6-DB、OV5647、USB UVC摄像头、ESP-Video。
- **根因**：板卡的一路2-lane MIPI-CSI与USB 2.0 High-Speed Host是独立链路，硬件具备同时采集条件；但官方没有现成双摄整合例程，双路缓冲、ISP、解码、编码、AI和Wi-Fi会共同占用PSRAM带宽与处理资源。
- **回复内容（解决方法）**：CSI优先用官方适配OV5647；USB选择支持MJPEG输出的UVC摄像头，从640×480@15fps开始。在同一ESP-IDF工程中分别建立CSI与UVC采集设备，使用独立任务和帧缓冲，避免直接拼接两个示例，并通过降低分辨率/帧率或错峰处理控制资源。USB摄像头耗电较大时使用自供电Hub。双路预览、拍照或低帧率识别通常可评估实现，但两路1080P@30fps同时解码、AI、编码和Wi-Fi输出不能直接保证。
- **相关报错/日志**：⚠️ 暂无微雪针对本板的CSI+USB UVC双摄完整官方例程，最终能力需按目标算法和输出链路实机压力测试。

### 03_wifistation 有无显式5GHz设置，硬件双频是否等于默认连5GHz
- **客户问题/现象**：客户先贴DB的06_wifi后改贴NANO-WIFI6-DB的03_wifistation要求检查。
- **涉及产品/型号**：ESP32-P4-NANO-WIFI6-DB、ESP32-C5、03_wifistation；不要与普通DB工程混同。
- **根因**：硬件支持双频与示例显式频段策略、C5固件能力/配置是不同层次。
- **回复内容（解决方法）**：2026-11-03原检查[03_wifistation](https://github.com/waveshareteam/ESP32-P4-NANO-WIFI6-DB/tree/main/examples/esp_idf/03_wifistation)：STA仅设SSID/密码/认证，无显式esp_wifi_set_band_mode等；SoftAP菜单信道1～13默认1，为2.4GHz配置；defaults未明确开启5GHz。C5硬件具备2.4/5GHz能力，但上述缺少显式配置既不能证明默认已连5GHz，也不能反推绝不支持自动选择。需核对P4 Hosted与C5从机、地区/信道和实际关联频段后测试。
- **相关报错/日志**：🔍 源码检查，无5GHz连接/吞吐实测；普通DB的06_wifi未形成独立最终答复，不照搬本工程结论。来源：2026-11-03《调整 I2SCodec 音量》，本次逐条读取原聊天；资料/源码分析与实机结果分开记录。

### 05_I2SCodec 中喇叭使能、音量和播放代码在哪里
- **客户问题/现象**：客户寻找扬声器发声相关配置代码。
- **涉及产品/型号**：ESP32-P4-NANO-WIFI6-DB、examples/esp_idf/05_I2SCodec、BSP_POWER_AMP_IO。
- **根因**：原核查显示发声需功放使能、Codec/I2S初始化、音量以及实际音频写入配合，单有音量变量不能证明整条链路正常。
- **回复内容（解决方法）**：原问答定位[main/i2s_es8311_example.c](https://github.com/waveshareteam/ESP32-P4-NANO-WIFI6-DB/blob/main/examples/esp_idf/05_I2SCodec/main/i2s_es8311_example.c)：gpio_init将BSP_POWER_AMP_IO拉高，所检BSP宏为GPIO53；es8311_codec_init配置采样/格式并调用bsp_extra_codec_volume_set；i2s_music循环把内置canon.pcm交给bsp_extra_i2s_write。menuconfig→Example Configuration选music，Voice volume为0～100、默认60。BSP宏与格式按所用版本核对，勿套用普通NANO/XC的功放引脚或函数。
- **相关报错/日志**：🔍 原问答源码核查，未进行实板播放与音量测试。来源：2026-11-05《Locate speaker output configuration》，本次读取完整原问答；除另注外无本板实测。

### 摄像头1080p能跑多少帧，30fps指哪一段链路
- **客户问题/现象**：客户询问本板摄像头1080p帧率。
- **涉及产品/型号**：ESP32-P4-NANO-WIFI6-DB、2-lane MIPI-CSI、官方适配OV5647。
- **根因**：H.264编码器能力、传感器输出模式、显示刷新和网络推流端到端帧率是不同指标。
- **回复内容（解决方法）**：原问答以P4 H.264硬编1080p30作为参考，并明确未找到本板完整链路1080p实测。复用时先明确是采集、屏预览、编码录像还是Wi-Fi推流，再核对传感器模式、格式/ISP、缓冲和传输链路；不能把硬编30fps或摄像头标称值当作稳定端到端保证。客户尚未明确使用路径，亦未实际测得30fps。
- **相关报错/日志**：状态：已解释指标边界，待确认用途和测量条件；无完整链路帧率日志。来源：2026-11-05《查询摄像头1080p帧率》，本次读取完整原问答；除另注外无本板实测。

### GPIO45 为何不能直接做 I2C，它在 TF 卡中控制什么
- **客户问题/现象**：GPIO45复用I2C测试不通，客户问TF卡用途并提供NANO-WIFI6-DB (8).pdf和截图。
- **涉及产品/型号**：ESP32-P4-NANO-WIFI6-DB，GPIO45、Q1 AO3401、TF供电、VO4；不套普通P4-WIFI6阻号。
- **根因**：芯片普通I2C可经Matrix映射45，但本板该脚连TF高边P-MOS栅极和10k下拉；45是卡电源开关，不是数据/时钟/检测线。开漏上拉受下拉及栅极负载影响，VO4域供电也需核对。
- **回复内容（解决方法）**：原图45低导通供卡、高接近电源时关断；I2C跳变会干扰卡供电，拔卡不去掉MOS/下拉。优先选真正空闲GPIO；必须用45时先按板次处理栅极/下拉连接，再核对上拉、IO域和波形，不给未验证的通用拆阻指令。截图下拉标R7，PDF对应R27，不能混号；若3.3V经4.7k上拉与10k下拉并存，静态约2.24V仅为算例、非实测。此组IO接VO4，不能只改I2C编号就认为电平正确。[I2C说明](https://docs.espressif.com/projects/esp-idf/zh_CN/stable/esp32p4/api-reference/peripherals/i2c.html)。
- **相关报错/日志**：⚠️ 来源：2026-11-17《排查 GPIO45 的 I2C 与 TF 卡功能》所附PDF第3页/截图分析，缺空闲电压/波形，未确认哪项主导或改线后恢复。

### C5版与C6版相比，哪款视频推流更稳定
- **客户问题/现象**：客户怀疑NANO C6比NANO-WIFI6-DB C5更稳。
- **涉及产品/型号**：ESP32-P4-NANO、ESP32-P4-NANO-WIFI6-DB。
- **根因**：无同条件长时间对照，不能按无线芯片代际判断整机稳定性；采集/编码在P4，无线链路才涉及C5/C6。
- **回复内容（解决方法）**：固定点位先用两板百兆以太网跑采集/编码/发送基准；无线场景C6为2.4GHz，C5另有5GHz选择，按现场覆盖、拥塞和目标码率测掉帧/重连。HTTP/MJPEG示例可做起点，H.264/RTSP按最终分辨率、帧率和码率验收；已有C5板可先用它开发。过去普通WIFI6-DB的Wi-Fi+SD自定义工程0x107，不是NANO-DB同型号，也不证明C5视频不稳。
- **相关报错/日志**：🔍 2026-11-30《比较两款 P4 Nano 视频流稳定性》；无同条件推流/可靠性实测。
- **来源与资料**：[NANO资料](https://docs.waveshare.net/ESP32-P4-NANO/)；[NANO-DB资料](https://docs.waveshare.net/ESP32-P4-NANO-WIFI6-DB/)；[C6视频示例](https://github.com/waveshareteam/ESP32-P4-Platform/tree/main/examples/esp-idf/17_simple_video_server)；[C5视频示例](https://github.com/waveshareteam/ESP32-P4-NANO-WIFI6-DB/tree/main/examples/esp_idf/09_simple_video_server)。

### 单麦方案是否支持软件AEC，能否边播边说打断
- **客户问题/现象**：客户认为板子不支持AEC/语音打断，并问AEC实现条件。
- **涉及产品/型号**：ESP32-P4-NANO-WIFI6-DB，ES8311、NS4150B，ESP-SR。
- **根因**：板载单麦接ES8311，图中没有独立扬声器模拟回采；软件可用P4播放PCM作参考，AEC能力与固件已实现插话是两回事。
- **回复内容（解决方法）**：最低信号条件是持续麦克风PCM+对应播放参考，同时录放且稳定对齐；参考宜在混音/数字音量后取，处理时延和时钟漂移并避免削顶/功放失真。使用所查ESP-SR AFE时按16kHz、16-bit有符号PCM与MR等通道布局、实际帧长送入，不把该AFE格式外推所有独立AEC接口。语音打断还需播报时持续录音、VAD/唤醒词及停止播报/服务端逻辑。05_I2SCodec只有录放/回环演示，不证明当前小智版本已支持；先索取固件名和版本，目标音量下测回声及双讲效果。
- **相关报错/日志**：🔍 本次确认图纸音频链路与GPIO11录音输出；没有实现AEC、打断或音质实测。 来源：2026-12-02《确认 P4-NANO-DB 的 AEC 支持》；2026-12-02《梳理 AEC 实现条件》。
- **来源与资料**：[乐鑫P4 AEC](https://docs.espressif.com/projects/esp-sr/en/latest/esp32p4/acoustic_echo_cancellation/README.html)；[AFE格式](https://docs.espressif.com/projects/esp-sr/en/latest/esp32p4/audio_front_end/README.html)；[官方音频示例](https://github.com/waveshareteam/ESP32-P4-NANO-WIFI6-DB#-esp-idf-examples)；[[FAE/资源/资料/ESP32-P4-NANO-WIFI6-DB/ESP32-P4-NANO-WIFI6-DB-原理图快照-2026-12-03.pdf|客户所给官方图纸第3页]]。

### 外置音频模块是否要拆板载MIC，I2S与I2C怎样避免冲突
- **客户问题/现象**：客户要接外置音频，追问物理隔离、功放关断及I2C地址。
- **涉及产品/型号**：ESP32-P4-NANO-WIFI6-DB，U10 ES8311、U12 NS4150B。
- **根因**：停用驱动不会让仍焊在板上的I2C器件失去地址，也不会将输出脚变成可安全并接；ES8311是Codec，实际功放为NS4150B。
- **回复内容（解决方法）**：外接I2S模块优先用空闲GPIO和匹配固件，板载可保留；模块DOUT不要并到板载ES8311输出GPIO11。若需共用GPIO7/8的I2C，核对全部7位地址、电平和上拉；板载ES8311为0x18，同地址改地址或用另一控制器/空闲GPIO20/21，不能只停用软件。仅换模拟麦时原图可拆L5隔离MIC信号，从Codec侧接入并匹配幅度/偏置；差分方案还需核对L6及负端原有接地网络，不能默认拆两电阻即可完整适配任意模块。关闭板载功放可GPIO53置低；硬件持久关断可评估拆R71，由R74下拉CTRL，外置功放独立接喇叭，H4是BTL功率输出不是普通音频输入。先给外置模块型号再决定电路。
- **相关报错/日志**：🔍 本次查看第3页Codec/MIC/PA连接，L6与MIC_N接地等仍需按具体改装评审；无飞线/拆件或外置模块实测。 来源：2026-12-02《确认 P4-NANO-DB 的 AEC 支持》。
- **来源与资料**：[本板引脚/地址资料](https://docs.waveshare.net/ESP32-P4-NANO-WIFI6-DB/)；[[FAE/资源/资料/ESP32-P4-NANO-WIFI6-DB/ESP32-P4-NANO-WIFI6-DB-原理图快照-2026-12-03.pdf|第3页图纸]]；![[FAE/资源/图片/ESP32-P4-NANO-WIFI6-DB/ESP32-P4-NANO-WIFI6-DB-音频链路-2026-12-03.png]]；[I2C驱动](https://docs.espressif.com/projects/esp-idf/en/stable/esp32p4/api-reference/peripherals/i2c.html)。
