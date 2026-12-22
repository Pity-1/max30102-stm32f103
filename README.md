# MAX30102 STM32F103 标准库驱动

[English](README.en.md) · [License: MITNC-1.0 (custom)](LICENSE)

面向 **STM32F103C8T6 + STM32F10x 标准外设库** 的 MAX30102 驱动与参考算法。
硬件层、MAX30102 驱动和算法彼此解耦，便于移植到其他 MCU。

> **状态 v0.1.0：主机端测试和编译检查通过；尚未在真实 MAX30102 / 电路板上验证。**
> 这不是医疗器械或临床级血氧仪。请勿用于诊断、治疗或安全关键用途。

## 特性

- 纯 C99，无动态内存，核心驱动不依赖 STM32 库或全局状态。
- 通过 `max30102_hal_t` 注入 I2C 读写与延时回调，可移植到任意 MCU。
- 自带 STM32F103C8T6 的 **I2C1 硬件端口**（PB6=SCL、PB7=SDA、100 kHz）。
- 读 ID、配置、软件复位、FIFO 读写、FIFO 溢出/满状态处理、LED 电流与关断控制。
- 独立的 `max30102_algorithm`：用**真实毫秒时间戳**计算心率的轻量参考算法。
- 104 条主机端断言测试，含合成 PPG 在 10/20/30/50 ms 采样周期下的心率结果。
- 两个 STM32F103 示例：基础读 FIFO、心率/血氧演示。

## 硬件接线（默认端口）

| MAX30102 模块 | STM32F103C8T6 | 说明 |
|---|---|---|
| VIN / VCC | 3.3 V | **不要给信号脚接 5V**；3.3V 供电能力不足时请独立 3.3V 供电并共地 |
| GND | GND | 必须共地 |
| SCL | PB6 | I2C1 SCL，复用开漏输出 |
| SDA | PB7 | I2C1 SDA，复用开漏输出 |
| INT | 可不接 | 库使用轮询；若接可接 PB5，由应用自行用中断 |
| ADDR | 0x57 | 7 位地址固定为 `0x57` |

I2C 总线需要上拉电阻。常见 MAX30102 红色模块已经自带；如果是裸芯片或没有上拉，
请在 SCL/SDA 各接一个 4.7 kΩ 到 3.3 V。详细接线、电源和安全注意见
[`docs/wiring.md`](docs/wiring.md)。

## 最小用法

把 `include/`、`src/`，以及 `port/stm32f103/` 下的文件加入 Keil 工程，并确认
C99 模式。项目还需要你们自己的 STM32F10x 标准外设库 / CMSIS 工程。

```c
#include "max30102.h"
#include "max30102_hal_stm32f103.h"

max30102_hal_t hal;
max30102_t dev;
uint8_t part_id = 0;
max30102_sample_t sample;

max30102_stm32f103_port_init(&hal);      /* 初始化 I2C1 PB6/PB7 */
if (max30102_init(&dev, &hal, NULL) != MAX30102_OK) {
    /* 检查供电、上拉、接线、地址 */
}
if (max30102_read_part_id(&dev, &part_id) == MAX30102_OK) {
    /* 正常芯片 PART_ID = 0x15 */
}
if (max30102_read_fifo(&dev, &sample) == MAX30102_OK) {
    /* sample.red, sample.ir 为 18 位原始值 */
}
```

`max30102_read_fifo()` 在没有可读样本时返回 `MAX30102_ERR_EMPTY`。初始化后设备按默认配置
运行在 SpO2 模式、100 Hz，两个 LED 电流为 `0x24`（7.2 mA）；配置字段见
[`include/max30102.h`](include/max30102.h)。

## 心率 / 血氧参考算法

```c
max30102_algorithm_t alg;
max30102_measurement_t m;

max30102_algorithm_init(&alg);
max30102_algorithm_process(&alg, &sample, now_ms, &m);
if (m.hr_valid) { /* m.heart_rate_bpm */ }
if (m.spo2_valid) { /* m.spo2_percent, m.spo2_ratio */ }
```

- 输入是 `max30102_sample_t` 和**单调递增的毫秒时间戳**（`uint32_t` 回绕安全）。
- 推荐每 10 ms 读一次 FIFO 并喂一个样本；采样周期 10、20、30、50 ms 均通过主机测试。
- 算法做 EMA 去直流、3 点平滑、上升过零检测和心率平滑；有效区间 40~200 BPM。
- SpO2 只是未校准的比值法近似，**不能当作医学结果**；原理、参数与限制见
  [`docs/algorithm.md`](docs/algorithm.md)。

## 主机测试

需要 GCC 或 Clang（Linux/macOS/Windows 均可）：

```sh
make check          # 编译端口/示例检查 + 104 条主机断言测试
```

Windows 也可以直接运行：

```powershell
powershell -ExecutionPolicy Bypass -File scripts/test.ps1
```

预期输出：`PASS: 104 checks`。测试使用 [`tests/fake_hal.c`](tests/fake_hal.c) 模拟
I2C 设备，不需要硬件。CI 在 [`.github/workflows/ci.yml`](.github/workflows/ci.yml)
对 GCC/Clang 运行主机测试，并在 Linux 上尝试 AddressSanitizer/UBSan。

## 仓库结构

```
include/             公共头文件：max30102.h、max30102_algorithm.h
src/                 驱动核心与算法（无 STM32 依赖）
port/stm32f103/      STM32F1 标准库 I2C1 端口和 SysTick 延时
examples/            basic_read（读 ID/FIFO）与 heart_rate_monitor 示例
tests/               fake HAL、104 条主机断言测试、编译用 STM32 mock
docs/                接线、移植、算法、验证状态、来源说明
.github/             CI、Issue/PR 模板
```

## 状态与限制

| 项目 | 状态 |
|---|---|
| GCC 主机单元测试 | 通过，104 条断言 |
| 端口与示例的 `-fsyntax-only` 主机编译 | 通过（使用 `tests/mocks/stm32f10x.h`） |
| 真实 Max 硬件 / 真实 I2C | **未验证** |
| Keil ARMCC 完整工程编译 | **未验证**（没有可用的 Keil 工程） |
| 血氧精度、运动伪影、临床用途 | **未验证 / 不适用** |

**需要外部工程补齐**：STM32F10x 标准外设库、CMSIS、启动文件和链接脚本。它们不在本
仓库分发。芯片/库配置请使用你原工程的配置（`STM32F10X_MD`、`USE_STDPERIPH_DRIVER` 等）。
详见 [`docs/validation.md`](docs/validation.md)。

## 来源与许可

代码是根据项目所有者提供的 2026 年 STM32 开发对话整理并重新组织、修复的；不是 Maxim
厂商参考算法的逐字复制。旧版厂商算法、早期快照与对话原文**不在本仓库内**。
本仓库采用 [MITNC-1.0 自定义许可](LICENSE)（SPDX：`LicenseRef-MITNC-1.0`），仅覆盖本仓库中的代码。
它是 source-available 许可，不是 OSI 定义的开源许可。使用前请阅读 [`NOTICE.md`](NOTICE.md)
与 [`docs/provenance.md`](docs/provenance.md)。

> MAX30102、STM32 等名称是其各自所有者的商标。本项目与 Analog Devices / Maxim、
> STMicroelectronics 没有关联或背书。
