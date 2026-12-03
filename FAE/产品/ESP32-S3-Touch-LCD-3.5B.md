---
产品: ESP32-S3-Touch-LCD-3.5B
tags: [FAE, ESP32-S3, HMI, 选型]
商品链接: https://docs.waveshare.com/ESP32-S3-Touch-LCD-3.5B
---

# ESP32-S3-Touch-LCD-3.5B

> [!important] ⚠️ 产品参数 / 规格优先
> 按准确型号、板次及软件版本使用。资料判断、开发建议与实机验证分别记录。

## ⚠️ 产品参数 / 规格（优先查看）

### 做家电HMI样机如何选屏、旋钮以及UART或RS232接口
- **客户问题/现象**：客户希望家电主板配触摸屏和实体旋钮，并询问Modulino Knob是什么。
- **涉及产品/型号**：ESP32-S3-Touch-LCD-3.5B，搭配外部I2C旋钮或RS232转接模块。
- **根因**：3.5B为微雪ESP32-S3+320×480电容触屏板，可作HMI原型；Modulino Knob是Arduino系列配件，微雪销售并提供资料，不因此认定是微雪自研产品。
- **回复内容（解决方法）**：原方案首选3.5B：UART接主板、I2C接独立旋钮，先做菜单/参数/按压确认。Modulino Knob内置STM32读取增量编码器旋转与按压，经Qwiic/I2C上报，具体电平/地址按模块资料核对。主板为RS232时要匹配SP3232等电平转换，不能把TTL UART直接接RS232。4寸可另评估S3-Touch-LCD-4/LCD-4；一体旋钮可参考1.8寸Knob-Touch-LCD-1.8，但尺寸不同。先确认主板接口、协议及旋钮是否必须一体；硬件推荐不代表协议/界面已适配或即插即用。
- **相关报错/日志**：🔍 已确认3.5B为微雪产品；此组合未实物联调。Modulino和其他候选不单独新建未验证产品条目。 来源：2026-12-03《查找适合的产品》。
- **来源与资料**：[3.5B资料](https://docs.waveshare.com/ESP32-S3-Touch-LCD-3.5B)；[Modulino官方资料分类及功能](https://docs.waveshare.com/Modulino-Knob)；[RS232 Board](https://www.waveshare.com/product/rs232-board.htm)。
