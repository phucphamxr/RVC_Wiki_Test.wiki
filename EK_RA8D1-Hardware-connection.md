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

* Note: SPI bitbang doesn't support as default. It requires to add overlay and conf files:

  samples/drivers/spi_bitbang/boards/ek_ra8d1.conf

      CONFIG_STDOUT_CONSOLE=y
      CONFIG_SPI=y
      CONFIG_SPI_B_INTERRUPT=y
      CONFIG_SPI_B_RA_DTC=y
      CONFIG_LOG=y

  samples/drivers/spi_bitbang/boards/ek_ra8d1.overlay

       spibb0: &spi0 {
      	rx-dtc;
      	tx-dtc;
      	compatible = "renesas,ra-spi-b";
      	pinctrl-0 = <&spi0_default>;
      	pinctrl-names = "default";
      	cs-gpios = <&gpio7 3 GPIO_ACTIVE_LOW>;
      	status = "okay";
      };
      
      &ioport7 {
      	status = "okay";
      };

zTest (tests/drivers/spi/spi_loopback): Loopback for MISO and MOSI

Loopback for MISO and MOSI

| Board | Channel | Pin function | Pin |
| ------ | ------ | ------ | ------ |
| EK-RA8D1 | SPI0 | MISO0 | P700 |
|        |        | MOSI0 | P701 |

- **Hardware connection for I2C sample**

zTest (tests/drivers/i2c/i2c_api): Require [GY-271 QMC5883L module](https://www.amazon.in/GY-271-QMC5883L-Electronic-Compass-Magnetic-Field/dp/B09PC55BY9)

Connections:
| GY271 | EK-RA8D1 |
|-------|----------|
| VCC | P3V3 |
| GND | GND |
| SCL | P512 (SCL1) |
| SDA | P511 (SDA1) |
| DDBY | \- |