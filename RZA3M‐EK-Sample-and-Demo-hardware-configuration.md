Followings are hardware connection and test samples for RZ/A3M-EK, for more detail on 1st setup hardware connection, please visit [EK-RZ/A3M v1 User's Manual](https://www.renesas.com/en/document/mat/ek-rza3m-v1-users-manual) and [RZ/A Getting Started with Flexible Software Package](https://www.renesas.com/en/document/apn/rza-getting-started-flexible-software-package)

**Default HW configuration**

| HW | Configurations | Remark |
| -- | -------------- | ------ |
| SW5[1:5] | OFF, OFF, OFF, OFF, OFF | Boot from 3.3V QSPI NOR flash
| SW4-5| OFF | NOR Flash Selected

## **Board set-up**
EK-RZ/A3M uses Initial Program Loader (IPL) to perform initial settings and copy the Zephyr image from flash to DDR SRAM for execution.
It only needs to be written to flash at least once before running Zephyr. Follow "3. Set Up a Target Board" and "4. Tutorial: Your First RZ MPU Project - Blinky" of [RZ/A Getting Started with Flexible Software Package](https://www.renesas.com/en/document/apn/rza-getting-started-flexible-software-package) to set up the board and write the first blinky project, the IPL **rza3ul_smarc_qspi_ipl.srec** will be downloaded at debug step.

## **Hardware connection for LVGL samples**

* [LVGL basic sample](https://docs.zephyrproject.org/latest/samples/modules/lvgl/demos/README.html) (samples/modules/lvgl/demos)
    * HW configuration: Connect the MIPI Graphics Expansion Board 2 with the board RZ/A3M-EK
    * Build command: `$ west build -p always -b rza3m_ek --shield rtkapplcdms02001be samples/modules/lvgl/demos/ -DCONFIG_LV_Z_DEMO_BENCHMARK=y`

## **Hardware connection for UART samples**

* [echo_bot](https://docs.zephyrproject.org/latest/samples/drivers/uart/echo_bot/README.html) (samples/drivers/uart/echo_bot):

   * Hardware configuration: No additional connection.
   * Build command: `west build -p always -b rza3m_ek samples/drivers/uart/echo_bot`

* **zTest uart_basic_api** (tests/drivers/uart/uart_basic_api):

   * Hardware configuration: No additional connection.
   * Build command: `west build -p always -b rza3m_ek tests/drivers/uart/uart_basic_api`

## **Hardware connection for GPIO samples**

* [Blinky](https://docs.zephyrproject.org/latest/samples/basic/blinky/README.html) (samples/basic/blinky): Simple LED blinky
    * HW configuration: No additional connection.
    * Build command: `$ west build -p always -b rza3m_ek samples/basic/blinky`

* [Button](https://docs.zephyrproject.org/latest/samples/basic/button/README.html) (samples/basic/button): Simple button test
    * HW configuration: No additional connection.
    * Build command: `$ west build -p always -b rza3m_ek samples/basic/button`

* **zTest gpio_api_1pin** (tests/drivers/gpio/gpio_api_1pin):

   * Hardware configuration: No additional connection
   * Build command: `west build -p always -b rza3m_ek tests/drivers/gpio/gpio_api_1pin`

* **zTest gpio_basic_api** (tests/drivers/gpio/gpio_basic_api):

   * Hardware configuration: wire pin P01_3 (Pmod0-9) to pin P01_4 (Pmod0-10)
   * Build command: `west build -p always -b rza3m_ek tests/drivers/gpio/gpio_basic_api`
