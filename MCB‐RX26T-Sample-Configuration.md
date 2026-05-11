Followings are hardware connection for MCB-RX26T, for more detail, please visit [MCB-RX26T - Quick Start Guide](https://www.renesas.com/en/document/qsg/mck-rx26t-quick-start-guide) and [MCB-RX26T - User's Manual](https://www.renesas.com/en/document/mat/mcb-rx26t-type-b-users-manual)

Default HW configuration:

Zephyr UART Console setting: MCB-RX26T board requires a USB-UART module to communicate with PC console

e.g. [CP2102 USB to TTL UART Serial Converter Module](https://www.phippselectronics.com/product/cp2102-usb-to-ttl-uart-serial-converter-module-with-jumper-wires/)

Pin configuration:

| Board     | Channel | Board Pin function | Board Pin       | Connect to USB-UART |
| --------- | ------- | ------------------ | --------------- | ------------------- |
| MCB-RX26T | SCI12   | TXD12              | PB5 (PMOD2 - 2) | USB UART RXD pin    |
|           |         | RXD12              | PB6 (PMOD2 - 3) | USB UART TXD pin    |

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/a7db2862-92e0-4796-a215-dafd94c79db5" />

## Hardware connection for GPIO samples

* **echo_bot** (`samples/drivers/uart/echo_bot`):

   * Hardware configuration: No additional connection.
   * Build command:

         west build -b mcb_rx26t@typeb samples/drivers/uart/echo_bot/

* **zTest uart_basic_api** (`tests/drivers/uart/uart_basic_api`):

   * Hardware configuration: No additional connection.
   * Build command:

         west build -b mcb_rx26t@typeb tests/drivers/uart/uart_basic_api/
