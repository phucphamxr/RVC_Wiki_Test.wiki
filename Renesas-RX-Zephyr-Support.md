The following content in this page describe current Zephyr support status for Renesas RX MCU family, for detail about RX MCU, please visit [RX 32-Bit Performance / Efficiency MCUs](https://www.renesas.com/en/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus)

## Table of contents

* [List of supported RX devices on Zephyr](#List-of-supported-RX-devices-on-Zephyr)
* [HWIP support status](#HWIP-support-status)
* [Build and Flash guideline](#Build-and-Flash-guideline)
* [WIP integration branch information](#WIP-integration-branch-information)

## List of supported RX devices on Zephyr

| Device name | Status | Samples and demo Hardware connection|
| ----------- | ------ | ---------------- |
| [EK-RX261](https://www.renesas.com/en/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/ek-rx261-evaluation-kit-rx261-mcu-group) | Available on Zephyr main repository <br> [EK-RX261 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/ek_rx261/doc/index.html) | [EK-RX261 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/EK%E2%80%90RX261-Sample-Configuration) |
| [FPB-RX261](https://www.renesas.com/en/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/fpb-rx261-fast-prototyping-board-rx261-mcu-group) | Available on Zephyr main repository <br> [FPB-RX261 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/fpb_rx261/doc/index.html) | [FPB-RX261 Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/FPB%E2%80%90RX261-Sample-Configuration) |
| [MCB-RX26T](https://www.renesas.com/en/design-resources/boards-kits/mcb-rx26t-type-b) | Available on Zephyr main repository <br> [MCB-RX26T Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/mcb_rx26t/doc/index.html) | [MCB-RX26T Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/MCB%E2%80%90RX26T-Sample-Configuration) |
| [RSK-RX130](https://www.renesas.com/en/products/microcontrollers-microprocessors/rx-32-bit-performance-efficiency-mcus/rx130-512kb-starter-kit-renesas-starter-kit-rx130-512kb)   | Available on Zephyr main repository <br> [RSK-RX130 Zephyr documentation](https://docs.zephyrproject.org/latest/boards/renesas/rsk_rx130/doc/index.html) | [RSK-RX130-512KB Sample and Demo hardware configuration](https://github.com/renesas/zephyr/wiki/RSKRX130-Sample-configuration) |
| QEMU RX     | Available on Zephyr main repository <br> [QEMU Zephyr documentation](https://docs.zephyrproject.org/latest/boards/qemu/rx/doc/index.html) | |


## HWIP support status

Renesas HW IP| Mapping to Zephyr | Status | Board |
| ----------- | --------- | ------------| ------ |
| I/O Ports | [GPIO](https://docs.zephyrproject.org/latest/hardware/peripherals/gpio.html)| *Available*| RSK-RX130, EK-RX261, FPB-RX261, MCB-RX26T |
| SCI (UART) | [UART](https://docs.zephyrproject.org/latest/hardware/peripherals/uart.html)| *Available*| All available devices |
| CGC | [Clock control](https://docs.zephyrproject.org/latest/hardware/peripherals/clock_control.html)| *Available* | All available devices |
| CMT | [System Timer](https://docs.zephyrproject.org/latest/doxygen/html/group__timer__apis.html)| *Available* | All available devices |
| MTU | [PWM](https://docs.zephyrproject.org/latest/hardware/peripherals/pwm.html)| *Available* | RSK-RX130 |
| RI2C | [I2C](https://docs.zephyrproject.org/latest/hardware/peripherals/i2c.html) | *Available* | RSK-RX130 |
| RSPI | [SPI](https://docs.zephyrproject.org/latest/hardware/peripherals/spi.html) | *Available* | RSK-RX130 |
| ADC | [ADC](https://docs.zephyrproject.org/latest/hardware/peripherals/adc.html) | *Available* | RSK-RX130 |
| Flash controller | [Flash](https://docs.zephyrproject.org/latest/hardware/peripherals/flash.html) | *Available*  | RSK-RX130 |
| WDT | [Watchdog](https://docs.zephyrproject.org/latest/hardware/peripherals/watchdog.html) | *Available*  | RSK-RX130 |
| DTC | - | *Available* | RSK-RX130, EK-RX261, FPB-RX261 |
| LVD | [Comparator](https://docs.zephyrproject.org/latest/hardware/peripherals/comparator.html) | *Available* | RSK-RX130 |
| LPC | [PM](https://docs.zephyrproject.org/latest/services/pm/index.html) | *Available* | RSK-RX130 |
| CTSU | [Input](https://docs.zephyrproject.org/latest/services/input/index.html) | *Available* | RSK-RX130 |
| External interrupt| - | *Available* | RSK-RX130 |

## Build and Flash guideline

For required tool and environment setup to develop Zephyr, please check: [Getting started guide](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)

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
| [wip_rx](https://github.com/renesas/zephyr/tree/wip_rx) | Summarize of feature added in this milestone for RX Zephyr: <br> + Update base to Zephyr v4.2.0-rc1 <br> + EK-RX261, FPB-RX261 and MCB-RX26T boards support (included SCI, Pinctrl, GPIO, CGC) <br> Added the below drivers support (for EK-RX261, FPB-RX261 only) <br> + I2C <br> + SPI <br> + Flash <br> + ADC <br> + LVD <br> + WDT |