# STM32F1-IAP-MultiTarget-Template
一个基于STM32F1系列的通用keil工程模板，内含三个 Keil Target：Bootloader（裸机）、主应用（FreeRTOS + LVGL）、辅助节点（可用于裸机转发等）。时基分离、中断向量表偏移、Flash 分区均已配置，可作为 IAP 或复杂项目的基础框架。

------

### 快速开始🚀

1.克隆仓库，用 Keil 打开 `Project.uvprojx`。

2.在Keil顶部选择对应的 `Target` :

	- `Bootloader`：➡ 编译，烧录到 主设备 (ZET6) . 地址： 0x08000000  Size:  0x8000
	- `STM32F103ZET6`：➡ 编译，烧录到 主设备(ZET6). 地址： 0x08008000    Size: 0x38000  (注意，你可以修改配置来决定各自烧录位置，但请注意相互之间烧录时不要发生覆盖)
	- `STM32F103C8T6`：➡ 编译，烧录到 从设备(C8T6).  地址:   0x08000000    Ps：从设备 C8T6 独立于各个模块，若不使用可忽略。

3.上电复位，`Bootloader` 自动跳转到 ZET6_APP，串口打印 "New Project Test OK!" "Running" 信息。

------

### 工程特点

- **多`Target`融合**：该Keil工程中，通过一个 `.uvprojx` 工程管理三个`Target`，便于切换与维护，以及多个`Target`之间的模块共享.
- **Bootloader**： 工程中内置`Bootloader`模块，独立于应用，支持在线升级（IAP）。默认烧录在Flash基址:0x08000000. 大小为 0x8000(32kb)。可通过`Bootloader`的分散加载文件(.sct)自定义程序烧录位置。（注：`Bootloader`烧录与运行依附于主设备）
- **主设备(STM32F103ZET6)**：FreeRTOS + LVGL 环境已预置。并已启用时基分离（默认配置基本定时器 **TIM6** 为HAL库Tick基准。**SysTick** 交由 FreeRTOS 接管并用于 FreeRTOS 的时钟基准）。主设备默认烧录在 0x08008000 ，区域大小为 0x38000(224kb)。可通过配置文件 `BootloaderConf.h`对相关地址进行自定义配置。工程烧录上电后，通过`Bootloader`跳转到主设备APP区进行执行。
- **从设备(STM32F103C8T6)**：轻量级裸机工程。独立于 `Bootloader` 与 主设备，可用于自定义逻辑辅助主设备（例如 CANTP 等通信信息转发）。

​							整个工程中，3个Target的Flash分区已经全部给出默认配置。

------

### 工程结构概览

```
STM32F1-IAP-MultiTarget-Template/
├── Bootloader/           					    # Bootloader 源码.
├── bin/ 									  # 三个Target编译后的二进制源码统一存放处.
├── Core/									   # CMSIS Cortex-M3 内核层源码. 
	  ├── Device/
	  		├── STM32F103ZET6				    # ZET6专用(启动文件、system_stm32f1xx、stm32f103xe.h).
	  		├── STM32F103C8T6				    # C8T6专用(启动文件、system_stm32f1xx、stm32f103xb.h).
├── deviceselect/							   # 设备选择辅助头文件，通过手动切换宏来开启对应设备代码. （注：见下）
├── Driver/               						# 驱动及挂载模块源码（FreeRTOS+LVGL）.
	  ├── BSP/           					    # 板级支持包(提供基础硬件初始化等).
	  ├── FreeRTOS/							   # FreeRTOS 源码.
	  ├── LVGL/			                         # LVGL 源码.
	  ├── HAL/ 			                         # HAL 源码(非F1系列设备从此开始替换整个HAL抽象层).
├── HardWare/                                     # 硬件驱动层.
├── sct/                                          # 三 Target 各自的分散加载文件(.sct).
├── Usr/ 									   # 用户代码逻辑.(主设备 main. 中断处理模块等).
├── Project.uvprojx								# Keil工程.
└── README.md
```

