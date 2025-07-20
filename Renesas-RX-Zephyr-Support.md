The following content in this page describe current Zephyr support status for Renesas RX MCU family, for detail about RX MCU, please visit [RX 32-Bit Performance / Efficiency MCUs](https://www.renesas.com/en/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus)

## Table of contents

* [List of supported RX devices on Zephyr](#List-of-supported-RX-devices-on-Zephyr)
* [HWIP support status](#HWIP-support-status)
* [Build and Flash guideline](#Build-and-Flash-guideline)
* [WIP integration branch information](#WIP-integration-branch-information)

## List of supported RX devices on Zephyr

| Device name | Status | Samples and demo Hardware connection|
| ----------- | ------ | ---------------- |
| [EK-RX261](https://www.renesas.com/en/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/ek-rx261-evaluation-kit-rx261-mcu-group) | **In-progress contribution** to Zephyr main repo <br> **WIP branch available**, detail information are described in the next part <br> | [EK-RX261 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RX261-Sample-Configuration) |
| [FPB-RX261](https://www.renesas.com/en/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/fpb-rx261-fast-prototyping-board-rx261-mcu-group) | **In-progress contribution** to Zephyr main repo <br> **WIP branch available**, detail information are described in the next part <br> | [FPB-RX261 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/FPB%E2%80%90RX261-Sample-Configuration) |
| [RSK-RX130](https://www.renesas.com/en/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/rx130-512kb-starter-kit-renesas-starter-kit-rx130-512kb)   | **In-progress contribution** to Zephyr main repo <br> **WIP branch available**, detail information are described in the next part <br> [RSK-RX130 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/rsk_rx130/doc/index.html) | [RSK-RX130-512KB Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/RSKRX130-Sample-configuration) |
| QEMU RX     | **In-progress contribution** to Zephyr main repo <br> **WIP branch available**, detail information are described in the next part <br> [QEMU RX Zephyr documentation](https://docs.zephyrproject.org/latest/boards/qemu/rx/doc/index.html) |


## HWIP support status

Renesas HW IP| Mapping to Zephyr | Status | Board |
| ----------- | --------- | ------------| ------ |
| I/O Ports | [GPIO](https://docs.zephyrproject.org/latest/hardware/peripherals/gpio.html)| *Available*| RSK-RX130 |
| SCI (UART) | [UART](https://docs.zephyrproject.org/latest/hardware/peripherals/uart.html)| *Available*| QEMU RX |
| CGC | [Clock control](https://docs.zephyrproject.org/latest/hardware/peripherals/clock_control.html)| *Available* | All available devices |
| CMT | [System Timer](https://docs.zephyrproject.org/latest/doxygen/html/group__clock__apis.html)| *Available* | RSK-RX130, QEMU RX |

## Build and Flash guideline

For required tool and environment setup to develop Zephyr, please check: https://github.com/duynguyenxa/Test/wiki/Getting-started-guide

Currently RX arch hasn't support on Zephyr SDK yet, so we need to setup GCC RX toolchain as "cross-compile" on Zephyr build system
For reference, please visit https://docs.zephyrproject.org/latest/develop/toolchains/other_x_compilers.html

Following step are required for build and flashing Zephyr binary image to RX board

**Software preparation:**
- Download and install GCC RX toolchain for https://llvm-gcc-renesas.com/rx-download-toolchains/
- Download and install SEGGER Jlink: https://www.segger.com/downloads/jlink/

**NOTE:** Please make sure that the installed software are added into environment PATH

**Build environment setup:**

- Set Zephyr toolchain variant to cross compile: `$ export ZEPHYR_TOOLCHAIN_VARIANT=cross-compile`

- Export toolchain PATH for Zephyr build system:   `$ export CROSS_COMPILE=<path/to/your/bin/rx-elf-`

  e.g

  `$ export CROSS_COMPILE=/opt/toolchains/gcc_8.3.0.202411_rx_elf/bin/rx-elf-`

**Build command:**
  `$ west build -b rsk_rx130@512kb -p always samples/basic/blinky`

**Flash command:**
  `$ west flash`

## WIP integration branch information

| Branch name | Information |
| ------ | ------ |
| [upstream/rx_zephyr_support_PR1.1](https://github.com/renesas/zephyr/tree/upstream/rx_zephyr_support_PR1.1) | Upstream branch, basic support for RX architecture: <br> + Support for Renesas RX architecture on Zephyr <br> + RX130 SoC and RSKRX130 board support for RX SoC <br> + Serial interface driver support (SCI UART) <br> + Pinctrl driver support for RX SoC <br> + GPIO driver support for RX SoC <br> + Clock control driver support for RX SoC |
| [wip/rx_support_alpha1.2](https://github.com/renesas/zephyr/tree/wip/rx_support_alpha1.2) | New feature update for RSKRX130 board: <br> + Add 64-bit system timer feature <br> + Add tickless capable system timer <br> + Support I2C driver (Master mode) for RX130  MCU <br> + Support SPI driver for RX130 MCU <br> + Support PWM driver for RX130 MCU <br> + Add support external interrupt configuration feature for GPIO for RX130 MCU |
| [wip/rx_support_1.3](https://github.com/renesas/zephyr/tree/wip/rx_support_1.3) | New feature update for RSKRX130 board: <br> + Change build system to use "cross-compile" <br> + Change board define for RSK-RX130 boards, now it's using board revision <br> + Add support for power management on RX130 <br> + Add driver support for DTC (Data transfer control) on UART, I2C, SPI driver on RX130 <br> + Add support for Device power management on UART, I2C, SPI driver <br> + Add driver support for 12-bit ADC on RX130 <br> + Add driver support for flash controller on RX130 <br> + Add driver support for IWDT (watchdog) on RX130 <br> + Add driver support for LVD on RX130 <br> + Add driver support for CTSU (captive touch) on RX130 |