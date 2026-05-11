# Table of contents

- [Overview](#overview)
  - [System Requirements](#system-requirements)
  - [Supported Devices List](#supported-devices-list)
  - [Supported Boards List](#supported-boards-list)
  - [HWIP and Driver List](#hwip-and-driver-list)
- [Build and Flash Guideline](#build-and-flash-guideline)
  - [1. Build Command](#1-build-command)
  - [2. Flash Command](#2-flash-command)

---

# Overview

This page describes the content of R-Car X5H Automotive System-on-Chip (SoC) Zephyr components, restrictions, and points for caution. <br>
This product is an Alpha version of a product under development. Please read the following notes carefully before using this product.

## System Requirements

The R-Car X5H SoC is currently supported on [Zephyr v4.3.0](https://docs.zephyrproject.org/4.3.0/). Support for newer versions will be added in future releases.

**Supported Host OS**
- Ubuntu version 24.04 LTS and later
- Windows 10 or 11

**Development Environments**

For development environment setup, please refer to the [Getting started](https://docs.zephyrproject.org/4.3.0/develop/getting_started/index.html) for Zephyr v4.3.0.

For getting the Zephyr source code step, please use the following command instead of the default west initialization command to get [wip_rcarsoc][wip_rcarsoc branch] repository:

- **Replace**: west init ~/zephyrproject,
- **by**: west init -m https://github.com/renesas/zephyr.git --mr wip_rcarsoc ~/zephyrproject

**Work In Progress (WIP) branch**

| Branch name | Information |
| ------ | ------ |
| [ZephyrOS:wip_rcarsoc][wip_rcarsoc branch] | Includes Zephyr OS, device drivers, board support, and related components.|

## Supported Devices List

| Group name    | Number of pins | Chip Part Number/SoC Name | Chip Version|
| ------------- | -------------- | ------------------------- | ----------- |
| R-Car X5H     | 55 x 55          | R8A7800                   | 1.0         |

## Supported Boards List

| Board name (Zephyr board name) | Status | Samples and Demo hardware connection |
| ------------------------------ | ------ | ----- |
| R-Car X5H Ironhide | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch | [R-Car X5H Ironhide Sample and Demo hardware configuration][R-Car X5H Ironhide HW connection link] |

## HWIP and Driver List

|Renesas HW IP| Mapping to Zephyr | Status | Board |
| ----------- | --------- | ------------| ------ |
| I/O Ports | [GPIO][GPIO] <br> [Pinctrl][Pinctrl] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch, *planning for Zephyr v4.5* | All available devices |
| SCIF0 (UART) | [UART][UART]| Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch, *planning for Zephyr v4.5* | All available devices |
| Generic Timer | [System Timer][System Timer] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch, *planning for Zephyr v4.5* | All available devices |
| Clock Controller | [Clock Control][Clock Control] | Available on Renesas [wip_rcarsoc][wip_rcarsoc branch] branch, *planning for Zephyr v4.5* | All available devices |

---

# Build and Flash Guideline

For required tool and environment setup to develop Zephyr, please check: [Getting started guide](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)

## 1. Build Command

```sh
west build -p always -b rcar_ironhide_x5h/r8a7800/r52 samples/hello_world
```

## 2. Flash Command

At this time, no direct flashing method is officially supported by this Zephyr port. However, it is possible to load the Zephyr binary via: [How to flash bootloaders to the Ironhide board ](https://rcar-env.pages.rcarenv.dgn.renesas.com/rcar-sdk-document/startup_guide/current/body.html#_silrfs2x_how_to_build_and_run_r_car_xos_sample_application) and replace `Test Bare metal RT` images with Zephyr images for corresponding cores.

[wip_rcarsoc branch]: <https://github.com/renesas/zephyr/tree/wip_rcarsoc>
[R-Car X5H Ironhide HW connection link]: <https://github.com/renesas/zephyr/wiki/R-Car-X5H-Ironhide-Sample-and-Demo-hardware-configuration>

[GPIO]: <https://docs.zephyrproject.org/latest/hardware/peripherals/gpio.html>
[UART]: <https://docs.zephyrproject.org/latest/hardware/peripherals/uart.html>
[SPI]: <https://docs.zephyrproject.org/latest/hardware/peripherals/uart.html>
[I2C]: <https://docs.zephyrproject.org/latest/hardware/peripherals/i2c.html>
[PWM]: <https://docs.zephyrproject.org/latest/hardware/peripherals/pwm.html>
[Counter]: <https://docs.zephyrproject.org/latest/hardware/peripherals/counter.html>
[ADC]: <https://docs.zephyrproject.org/latest/hardware/peripherals/adc.html>
[Flash]: <https://docs.zephyrproject.org/latest/hardware/peripherals/flash.html>
[System Timer]: <https://docs.zephyrproject.org/latest/doxygen/html/group__clock__apis.html>
[Clock Control]: <https://docs.zephyrproject.org/latest/hardware/peripherals/clock_control.html>
[DMA]: <https://docs.zephyrproject.org/latest/hardware/peripherals/dma.html>
[CAN]: <https://docs.zephyrproject.org/latest/hardware/peripherals/can/index.html>
[Pinctrl]: <https://docs.zephyrproject.org/latest/hardware/pinctrl/index.html>
[MBOX]: <https://docs.zephyrproject.org/latest/hardware/peripherals/mbox.html>
[Ethernet]: <https://docs.zephyrproject.org/latest/connectivity/networking/api/ethernet.html>
[USB]: <https://docs.zephyrproject.org/latest/connectivity/usb/index.html>
[I2S]: <https://docs.zephyrproject.org/latest/hardware/peripherals/audio/i2s.html>
[RTC]: <https://docs.zephyrproject.org/latest/hardware/peripherals/rtc.html>
[Watchdog]: <https://docs.zephyrproject.org/latest/hardware/peripherals/watchdog.html>