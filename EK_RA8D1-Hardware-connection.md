Followings are hardware connection for EK_RA8D1, for more detail, please visit [EK-RA8D1 - Quick Start Guide](https://www.renesas.com/us/en/document/qsg/ek-ra8d1-quick-start-guide) and [EK-RA8D1 v1 - User's Manual](https://www.renesas.com/us/en/document/mat/ek-ra8d1-v1-user-manual)

**Use Debug On-Board**

| Jumper | Configurations |
| ------ | ------ |
| J6 | Closed |
| J8 | Jumper on pins 1-2 |
| J9 | Open |
| J29 | Jumpers on pins 1-2,3-4, 5-6, 7-8 |

<img width="845" alt="EK_RA8D1_Debug_connection" src="https://github.com/renesas/zephyr/assets/128015361/8da389a2-9dcc-4cd5-893a-2f5b086904a3">


- **Hardware connection for UART samples**

echo_bot: No additional connection.

zTest (tests/drivers/uart/uart_basic_api): No additional connection.

zTest (tests/drivers/uart/uart_async_api): Loopback for TXD and RXD

Loopback for TXD and RXD

| Board | Channel | Pin function | Pin |
| ------ | ------ | ------ | ------ |
| EK-RA8D1 | SCI2 | TXD2 | PA03 |
|        |        | RXD2 | PA02 |

- **Hardware connection for SPI samples**

SPI bitbang: Loopback for MISO and MOSI

zTest (tests/drivers/spi/spi_loopback): Loopback for MISO and MOSI

Loopback for MISO and MOSI

| Board | Channel | Pin function | Pin |
| ------ | ------ | ------ | ------ |
| EK-RA8D1 | SPI0 | MISO0 | P700 |
|        |        | MOSI0 | P701 |