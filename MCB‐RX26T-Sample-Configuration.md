Followings are hardware connection for MCB-RX26T, for more detail, please visit [MCB-RX26T - Quick Start Guide](https://www.renesas.com/en/document/qsg/mck-rx26t-quick-start-guide) and [MCB-RX26T - User's Manual](https://www.renesas.com/en/document/mat/mcb-rx26t-type-b-users-manual)

Default HW configuration:

## Hardware connection for GPIO samples

* **echo_bot** (`samples/drivers/uart/echo_bot`):

   * Hardware configuration: No additional connection.
   * Build command:

         west build -b mcb_rx26t@typeb samples/drivers/uart/echo_bot/

* **zTest uart_basic_api** (`tests/drivers/uart/uart_basic_api`):

   * Hardware configuration: No additional connection.
   * Build command:

         west build -b mcb_rx26t@typeb tests/drivers/uart/uart_basic_api/
