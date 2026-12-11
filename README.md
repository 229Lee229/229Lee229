Here are some practical things I've built since I started vibe coding:

这些是我开始 vibe coding 以来做的实用东西：

| | Project / 项目 | Description / 说明 |
| --- | --- | --- |
| 🛠️ | [Embedded Async Error Log](https://github.com/229Lee229/embedded-async-error-log)<br>嵌入式异步错误日志 | Queues error events in RAM for background output over UART DMA. Includes porting guides for STM32, GD32, and other MCUs.<br>把错误事件快速写入 RAM 队列，后台再通过 UART DMA 输出。附 STM32、GD32 和其他 MCU 的移植说明。<br>[Porting Guide / 移植指南](https://github.com/229Lee229/embedded-async-error-log/blob/main/docs/porting.md) |
| 🔌 | [Non-blocking UART DMA Debug Print](https://github.com/229Lee229/embedded-async-error-log/blob/main/docs/uart-dma-debug-print.md)<br>UART DMA 非阻塞调试打印 | Queues complete debug messages in a RAM ring buffer and sends them in the background using UART DMA.<br>将整条调试信息放入 RAM 环形队列，由 UART DMA 在后台分段发送。 |
| 🧰 | [Modbus Workbench](https://github.com/229Lee229/modbus-workbench)<br>Modbus 调试工作台 | Windows tool for Modbus TCP/RTU polling, packet inspection, and Excel exports, with English and Simplified Chinese UI.<br>Windows 平台的 Modbus TCP / RTU 调试工具，支持轮询、报文解析、Excel 导出和中英文切换。<br>[Windows Download / Windows 下载](https://github.com/229Lee229/modbus-workbench/releases/latest) |
| 🖥️ | [Serial Assistant](https://github.com/229Lee229/Devkit/tree/main/serial-assistant)<br>串口助手 | Windows serial-port debugging tool with text and HEX I/O, timestamped logs, and reusable TX presets.<br>Windows 串口调试工具，支持文本和 HEX 收发、带时间戳的日志及常用发送指令预设。<br>[Windows Download / Windows 下载](https://github.com/229Lee229/Devkit/raw/refs/heads/serial-assistant-downloads/SerialAssistant-Portable.zip) |
| 🚗 | [STM32F103 CAN Bench](https://github.com/229Lee229/Devkit/tree/main/stm32f103-can-bench)<br>STM32F103 车身灯光 CAN 台架 | Learn classic CAN with a simulated lighting controller, RT-Thread firmware examples, and a runnable C state machine demo.<br>用模拟车灯控制器学习经典 CAN，附 RT-Thread 接入源码和可在电脑运行的 C 状态机示例。 |
