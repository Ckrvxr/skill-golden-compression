---
name: golden-compression
description: "黄金比例压缩。用于精简项目文档。"
metadata:
  version: "0.0.1"
---

# 黄金比例压缩

黄金比例压缩是一个同时服务人类和 AI 的文档压缩技能。它的作用是把项目文档整体提纯和压缩，保留核心信息的同时，增加人类可读性和 AI 可读性，让项目的整体维护难度降低。

## 1. 约束

以下是默认行为，允许由用户的主动指令覆盖。

### 1.1 修改范围

**要修改和纳入整体参考范围的：**

- `README.md`
- `AGENTS.md`
- `xxx.md` 各类文档
- `docs`、`api` 等目录下的各种文档
- 代码目录下的各种独立文档
- 代码文件中的代码格式和注释

**不需要修改的：**

- `SKILL`
- `LICENSE`
- 各种代码和脚本文件中的代码逻辑

## 2. 准则

### 2.1 KISS（Keep It Simple, Stupid）原则、短句优先

在保证信息准确、完整且无歧义的前提下，尽可能采用简洁、直接、易于理解的表达方式。避免冗余修饰、重复论述、过度抽象和不必要的专业术语，以降低读者的认知负担，提高信息传递效率，而不是通过复杂的措辞体现专业性。

有多短？每段话 48 个 token 里交代完。

**正例**：系统以 1 Hz 进行传感器数据采集，数据经过滤波处理后通过蓝牙发送至客户端。通信断开时，传感器数据将暂存于本地，连接恢复后将自动同步至客户端。

**反例 1**（假专业）：系统按照预先设定的时间周期，以每秒一次的频率执行传感器数据采集操作，并对所获取的原始数据进行数字滤波处理，随后利用蓝牙无线通信机制将处理后的数据传输至客户端。当通信连接处于断开状态时，系统将数据临时存储于本地存储介质中，并在通信链路重新建立后自动执行数据同步操作。

**反例 2**（过度简化，过度耦合）：系统以 1 Hz 完成传感器数据的采集、滤波、蓝牙传输及断连缓存，并在连接恢复后完成数据同步。

### 2.2 Less is More 原则

在保证核心信息完整的前提下，减少非必要内容、视觉元素和结构层级，使读者的注意力集中于真正重要的信息。避免堆砌无关背景、显而易见的结论和缺乏实际价值的解释。每一项内容都应具有明确的信息价值，而非单纯增加文档篇幅。文档要承载的是特殊的属性、特征和行为，而不是显而易见的事实或理论。
说的话越多，破绽越多。

**正例**：设备搭载 500 mAh 锂电池，典型运行电流为 5 mA，理论续航约为 100 小时。

**反例**（信息冗余）：设备搭载 500 mAh 锂电池，典型运行电流为 5 mA，理论续航约为 100 小时，即 4 天零 4 小时。实际续航与设备功耗密切相关，功耗越高，续航越短；功耗越低，续航越长。在电池容量不变的情况下，降低运行电流有助于延长设备的使用时间。

### 2.3 SSOT（Single Source of Truth）原则

同一事实只应存在一个权威信息源，其他位置按需引用，而非重复维护。

信息的归属应由其性质决定：实现细节归属于代码，配置参数归属于配置文件，行为约束归属于测试，设计决策归属于技术文档。

重复的信息不仅增加维护成本，还会因更新不同步产生冲突，使人类和 AI 无法判断哪个版本可信。

**正例**：BLE 设备的通信参数统一定义于配置文件，`README.md` 和 `AGENTS.md` 不再重复记录具体参数。

**反例**：在代码、`README.md`、`AGENTS.md` 和 API 文档中分别维护 BLE MTU、连接间隔和广播周期，修改参数时需要同步更新四处内容。

### 2.4 渐进式披露

信息应按照重要程度和使用场景分层组织，优先呈现读者最需要了解的内容，其余细节按需查阅。避免将不同用途、不同抽象层级的信息集中堆放在同一文档中。

**正例**：

````markdown
# L-Focus Firmware

光谱传感器的固件。

## 快速开始

依赖：Go、CMake、Go Task、WCH RISC-V GCC。

```bash
task build
task flash
task test
```

运行 `task --list` 查看可用任务。

## 文档

- [硬件设计](docs/hardware.md)
- [通信协议](docs/protocol.md)
````

**反例**：

````markdown
# spectrum_led_and_ble_first_look

基于 CH584F 的 BLE Peripheral 固件，包含自定义 GATT 服务、
Ascon 密码库和 WS2812 彩虹灯。

## 目录结构

（逐个罗列所有源文件、配置文件及其实现功能）

## 彩虹灯实现

- 7 个基色，350 帧，每帧 20 ms，帧间线性插值。
- TMOS 重载任务驱动，32 × 625 µs = 20 ms。
- 62.4 MHz 时钟下采用周期精确位翻转：
  T0H 20 / T0L 58，T1H 40 / T1L 38。
- 发送期间关闭全局中断约 30 µs。

## 构建与任务

```bash
task check
task build
task test
task format
task flash:isp
task isp:uid
```

支持通过 CMAKE、HOST_CC、CLANG_FORMAT、WCH_ISP_EXE
覆盖工具路径。clang-format 采用 Microsoft 风格，
clangd 移除 WCH 工具链专有编译参数……

亦可直接使用 CMake：

```bash
cmake --preset default && cmake --build --preset default
cmake --preset debug && cmake --build --preset debug
```

当前 FLASH 占用 26.72%，RAM 占用 24.30%。

## 广播名称推导

```text
input = UID[8] || MAC[6] || "L-Focus"
digest = Ascon-Hash256(input)
name = "LFocus-" + HEX(digest[0..7])
```

（继续介绍芯片内部 API、字节顺序、测试向量和异常处理）

## BLE 行为

- 广播间隔：100 ms。
- 连接间隔：7.5–125 ms。
- 广播数据：Flags + Complete Local Name。

（继续罗列 GATT UUID、属性、权限、缓冲区和回调行为）

## Ascon 库

（复制头文件中的函数声明、算法参数和返回值定义）

## 主机自测

Hash256 9/9，AEAD128 14/14，ALL TESTS PASSED。

（继续罗列测试向量、边界条件和测试执行过程）

## 烧录与验证

（详细介绍 USB ISP 工具实现、MCP 调用参数、轮询机制、
芯片配置文件解析、GUI 烧录流程和手机端验证步骤）

## 官方资料

（罗列 SDK 版本、提交哈希、数据手册和测试向量路径）
````

### 2.5 代码即文档，代码即记忆

代码永远是项目的主体，文档和记忆只是辅助工具。

能从代码、配置或测试直接核实的实现细节，不在文档里逐条复述。

大多数记忆、文档、代码都是等价的，但记忆和文档会不可避免的失真和过时，代码才是唯一的真理。信息等价的文档就不应该存在，应该删掉。

LLM 不会以人类的工作方式而工作，不要想着人类怎样，LLM 就会怎样。比如记忆，记忆就不在 LLM 的工作范围内，LLM 没有人脑那样的记忆和时间处理结构，因此记忆对于 LLM 来说是反作用的。所以项目记忆就删掉吧。另外 git 记录本身就是项目的记忆，靠它就行。

对于代码本身而言，最好的编写方式是让代码本身就能表达清楚它的意图和逻辑，而不是依赖于注释，依赖于外部文档。文档应当作为补充，提供必要的背景信息和使用指南，但不应重复代码中已经明确表达的内容。这叫做——代码的自我描述性。

**正例**：

```text
spectrum_led_and_ble_first_look/
├── Taskfile.yml                        # 开发工具链统一入口，Look First
├── tools/                              # 开发工具目录
│   └── firmware/                       # 固件编译、测试、烧录工具
├── config/                             # 所以配置文件的存放目录
├── app/                                # 实际代码的主体目录
├── tests/                              # 主机端自测代码库
├── sdk                                 # 外部 SDK（未修改）
└── others                              # 其他文件
```

**反例**（我一个 ls 一个 fd 就找到了为啥要看你个老登文档）：

```text
spectrum_led_and_ble_first_look/
├── Taskfile.yml                        # go-task 统一入口：check / build / test / format / flash:isp
├── .clang-format / .clangd / .clang-format-ignore  # clangd 格式化（Microsoft 风格）
├── tools/firmware/                     # Go 工具（check / build / test / flash-isp / isp-uid）
├── CMakeLists.txt / CMakePresets.json
├── cmake/toolchain-wch-riscv.cmake     # MRS 自带 WCH RISC-V GCC12 工具链
├── config/ch584f.ld                    # CH584F: FLASH 448K / RAM 96K
├── app/
│   ├── main.c                          # 时钟 → 名称 → BLE → 彩虹灯 → TMOS 主循环
│   ├── ws2812.h                        # GRB 编码 + 62.4 MHz 时序常量（主机可测）
│   ├── ws2812_ch584f.S                 # PB8 位翻转时序（.highcode）
│   ├── spectrum_led.h/.c               # 7 色渐变 + TMOS 20 ms 重载任务 + PB8 输出
│   ├── lfocus_name.c/.h                # UID+MAC+"L-Focus" → Ascon-Hash256 → 名称（纯 C）
│   ├── lfocus_identity.c/.h            # 读取芯片 UID / MAC（FLASH_EEPROM_CMD / GetMACAddress）
│   ├── ascon/ascon.c/.h                # Ascon-Hash256 + Ascon-AEAD128
│   └── ble/
│       ├── ble_periph.c/.h             # BLE Peripheral：广播名、连接/断开、GATT 事件、Notify
│       └── lfocus_gatt.c/.h            # 自定义 128-bit UUID 服务 + 2 个特征 + CCCD
├── tests/
│   ├── test_ascon.c                    # 主机端自测（NIST KAT + 名称派生）
│   ├── test_spectrum_led.c             # 主机端自测（颜色序列 + WS2812 编码/时序）
│   └── ascon_kat.h                     # 从 ascon-c NIST KAT 文件生成的测试向量子集
└── sdk/ch585/                          # 官方 openwch/ch585 EVT v1.9 子集（未修改）
```

**正例**：

```c
if (battery_voltage_mv <= BATTERY_CUTOFF_MV) {
    enter_shutdown();
}
```

**反例 1**：

```c
// 电池电压低于 3000 mV 时关机。
if (v <= 3000) {
    shutdown();
}
```

**反例 2**：

```c
// 根据 xxx 文档设置的。
if (v <= 3000) {
    shutdown();
}
```

### 2.6 项目组织结构比“在哪在哪”重要

与其告诉读者某个东西在哪在哪，要读者找这找那，不如把项目目录结构整理的紧紧有条。

因为项目结构本身就是导航系统。优秀的组织结构应具有可预测性，让读者能够根据职责推断文件的位置，而不必依赖额外的文档指引。

**正例**：

```text
src/
├── application/
│   ├── uvb.c
│   └── as7341.c
├── drivers/
│   ├── adc.c
│   └── i2c.c
└── ble/
    ├── peripheral.c
    └── gatt.c
```

**反例**：

```text
app/
├── adc.c
├── uvb.c
├── peripheral.c
├── i2c.c
├── gatt.c
└── as7341.c
```

同时在文档中解释 ADC 驱动在哪、UVB 传感器在哪、蓝牙服务在哪。

**正例**：

```text
Taskfile.yml
config/
├── board.h
└── ch584f.ld
tools/
├── build/
└── flash/
docs/
├── hardware.md
└── protocol.md
```

**反例**：将配置、构建工具、烧录脚本和技术文档散落在各级目录中，再通过 `AGENTS.md` 和 `README.md` 各维护一份详细的文件位置索引。

## 3. 执行流程

1. **全局扫描**：阅读项目文档、代码、配置和测试，建立对项目的整体认知。
2. **信息溯源**：识别每项信息的权威来源，检查重复、冲突和过时内容。
3. **结构优化**：调整文档职责、组织层级和信息归属。
4. **内容压缩**：删除冗余内容，简化表达，优化代码注释。
5. **一致性验证**：检查信息完整性、文档引用和代码行为是否发生意外变化。

先处理项目级冗余，再处理文档级冗余，最后处理语言级冗余。

## 4. 信息处理策略

| 信息类型               | 处理方式      |
| ---------------------- | ------------- |
| 重复信息               | 合并或删除    |
| 过时信息               | 修正或删除    |
| 可从代码直接获取的信息 | 删除          |
| 设计动机与技术取舍     | 保留          |
| 硬件约束与外部依赖     | 保留          |
| 对外接口与使用契约     | 保留          |
| 项目变更历史           | 交由 Git 管理 |
| 可自动派生的信息       | 优先自动生成  |

## 5. 压缩程度

不强制固定压缩比例，也不以字数减少作为唯一目标。允许文档缩短、合并、拆分或删除，必要时补充原有文档缺失的关键信息。

压缩应以信息价值为依据，而不是为了压缩而压缩。

## 6. 验收标准

- 核心信息没有丢失。
- 代码逻辑和对外行为没有改变。
- 同一事实不存在多个独立维护的来源。
- 文档职责清晰，不存在无意义的文档。
- 人类和 AI 均能快速定位所需信息。
- 项目的长期维护成本得到降低。

## 7. 执行报告

完成压缩后，简要报告修改、合并和删除的文档，压缩前后的字符数或 Token 数，以及需要用户确认的事项。避免在项目中额外生成压缩报告文档。
