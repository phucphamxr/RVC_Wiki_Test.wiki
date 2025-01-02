Followings are hardware connection for MCK_RA8T1, for more detail, please visit [MCK-RA8T1 Quick Start Guide](https://www.renesas.com/us/en/document/qsg/mck-ra8t1-quick-start-guide) and [MCK-RA8T1 - User's Manual](https://www.renesas.com/us/en/document/mat/mck-ra8t1-users-manual)

**Use Debug On-Board**

| Jumper | Configurations |
| ------ | ------ |
| JP6 | Open |

<img width="854" alt="MCK_RA8T1_Debug_connection" src="https://github.com/renesas/zephyr/assets/128015361/bcf29188-7e4d-4196-b549-c47f9f94227b">


- **Hardware connection for UART samples**

echo_bot: No additional connection.

zTest (tests/drivers/uart/uart_basic_api): No additional connection.

zTest (tests/drivers/uart/uart_async_api): Loopback for TXD and RXD

Loopback for TXD and RXD

| Board | Channel | Pin function | Pin |
| ------ | ------ | ------ | ------ |
| MCK-RA8T1 | SCI9 | TXD4 | P714 |
|        |        | RXD4 | P715 |

- **Hardware connection for SPI samples**

SPI bitbang: Loopback for MISO and MOSI

* Note: SPI bitbang doesn't support as default. It requires to add overlay and conf files:

  samples/drivers/spi_bitbang/boards/mck_ra8t1.conf

      CONFIG_STDOUT_CONSOLE=y
      CONFIG_SPI=y
      CONFIG_SPI_B_INTERRUPT=y
      CONFIG_SPI_B_RA_DTC=y
      CONFIG_LOG=y

  samples/drivers/spi_bitbang/boards/mck_ra8t1.overlay

       spibb0: &spi0 {
      	rx-dtc;
      	tx-dtc;
      	compatible = "renesas,ra-spi-b";
      	pinctrl-0 = <&spi0_default>;
      	pinctrl-names = "default";
      	cs-gpios = <&gpio2 4 GPIO_ACTIVE_LOW>;
      	status = "okay";
      };
      
      &ioport2 {
      	status = "okay";
      };

zTest (tests/drivers/spi/spi_loopback): Loopback for MISO and MOSI

Loopback for MISO and MOSI

| Board | Channel | Pin function | Pin |
| ------ | ------ | ------ | ------ |
| MCK-RA8T1 | SPI0 | MISO0 | P313 |
|        |        | MOSI0 | P202 |

- **Hardware connection for I2C sample**

zTest (tests/drivers/i2c/i2c_api): Require [GY-271 QMC5883L module](https://www.amazon.in/GY-271-QMC5883L-Electronic-Compass-Magnetic-Field/dp/B09PC55BY9).

Connections:
| GY271 | MCK-RA8T1 |
|-------|----------|
| VCC | P3V3 |
| GND | GND |
| SCL | P205 (SCL1) |
| SDA | P206 (SDA1) |
| DDBY | \- |
