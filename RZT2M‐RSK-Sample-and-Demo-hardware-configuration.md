Followings are hardware connection and test samples for RZ/T2M-RSK, for more detail on 1st setup hardware connection, please visit [Renesas Starter Kit+ for RZ/T2M User's Manual](https://www.renesas.com/en/document/mat/renesas-starter-kit-rzt2m-rzt2me-users-manual) and [RZ/T2, RZ/N2 Getting Started with Flexible Software Package](https://www.renesas.com/en/document/qsg/rzt2-rzn2-getting-started-flexible-software-package)

**Default HW configuration**

| HW | Configurations | Remark |
| -- | -------------- | ------ |
| SW4[1:3] | ON, ON, ON | xSPI0 boot mode (x1 boot Serial flash)
| CN17 | Jumper on pins 2-3 | VCC1833_3 is 1.8V
| CN8 | Jumper on pins 2-3 | On-board QSPI Serial Flash (IC21)
| J9 | Open | J-Link OB

The UART port is accessed by USB-Serial port (CN16).

## **Hardware connection for UART samples**

* [echo_bot](https://docs.zephyrproject.org/latest/samples/drivers/uart/echo_bot/README.html) (samples/drivers/uart/echo_bot):

   * Hardware configuration: No additional connection.
   * Build command: `west build -p always -b rzt2m_rsk/r9a07g075m24gbg/cr520 samples/drivers/uart/echo_bot`

* **zTest uart_basic_api** (tests/drivers/uart/uart_basic_api):

   * Hardware configuration: No additional connection.
   * Build command: `west build -p always -b rzt2m_rsk/r9a07g075m24gbg/cr520 tests/drivers/uart/uart_basic_api`

## **Hardware connection for GPIO samples**

* [Blinky](https://docs.zephyrproject.org/latest/samples/basic/blinky/README.html) (samples/basic/blinky): Simple LED blinky
    * HW configuration: No additional connection.
    * Build command: `$ west build -p always -b rzt2m_rsk/r9a07g075m24gbg/cr520 samples/basic/blinky`

* [Button](https://docs.zephyrproject.org/latest/samples/basic/button/README.html) (samples/basic/button): Simple button test
    * HW configuration: No additional connection.
    * Build command: `$ west build -p always -b rzt2m_rsk/r9a07g075m24gbg/cr520 samples/basic/button`

* **zTest gpio_api_1pin** (tests/drivers/gpio/gpio_api_1pin):

   * Hardware configuration: No additional connection
   * Build command: `west build -p always -b rzt2m_rsk/r9a07g075m24gbg/cr520 tests/drivers/gpio/gpio_api_1pin`

* **zTest gpio_basic_api** (tests/drivers/gpio/gpio_basic_api):

   * Hardware configuration:

       * Wire P02_0 (CN1-3) to pin P02_2 (CN1-4)
       * SW6-1 = OFF

   * Build command: `west build -p always -b rzt2m_rsk/r9a07g075m24gbg/cr520 tests/drivers/gpio/gpio_basic_api`