Followings are hardware connection and test samples for RZ/V2L-SMARC, for more detail on 1st setup hardware connection, please visit [RZ/V2L Group User's Manual: Hardware](https://www.renesas.com/en/document/mah/rzv2l-group-users-manual-hardware) and [RZ/V Getting Started with Flexible Software Package](https://www.renesas.com/en/document/apn/rzv-getting-started-flexible-software-package)

**Default HW configuration**

| HW        | Configurations    | Remark                             |
| --------- | ----------------- | ---------------------------------- |
| SW11[1:4] | OFF, OFF, OFF, ON | Boot mode 3(QSPI Boot (1.8V) Mode) |
| SW1-1     | OFF               | JTAG Debug mode                    |

The UART port is accessed by connecting [Pmod USBUART](https://store.digilentinc.com/pmod-usbuart-usb-to-uart-interface/) to the upper side of PMOD 1.

## **Hardware connection for UART samples**

* [echo_bot](https://docs.zephyrproject.org/latest/samples/drivers/uart/echo_bot/README.html) (samples/drivers/uart/echo_bot):

   * Hardware configuration: No additional connection.
   * Build command: `west build -p always -b rzv2l_smarc/r9a07g054l23gbg/cm33 samples/drivers/uart/echo_bot`

* **zTest uart_basic_api** (tests/drivers/uart/uart_basic_api):

   * Hardware configuration: No additional connection.
   * Build command: `west build -p always -b rzv2l_smarc/r9a07g054l23gbg/cm33 tests/drivers/uart/uart_basic_api`

## **Hardware connection for GPIO samples**

* **zTest gpio_api_1pin** (tests/drivers/gpio/gpio_api_1pin):

   * Hardware configuration: No additional connection
   * Build command: `west build -p always -b rzv2l_smarc/r9a07g054l23gbg/cm33 tests/drivers/gpio/gpio_api_1pin`

* **zTest gpio_basic_api** (tests/drivers/gpio/gpio_basic_api):

   * Hardware configuration:

       * Wire P43_1 (Pmod0 - 10) to pin P43_2 (Pmod0 - 8)

   * Build command: `west build -p always -b rzv2l_smarc/r9a07g054l23gbg/cm33 tests/drivers/gpio/gpio_basic_api`
