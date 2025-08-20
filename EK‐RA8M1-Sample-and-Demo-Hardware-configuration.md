Followings are hardware connection and test samples for EK-RA8M1, for more detail on 1st setup hardware connection, please visit [EK-RA8M1 - Quick Start Guide](https://www.renesas.com/en/document/qsg/ek-ra8m1-quick-start-guide) and [EK-RA8M1 v1 - User's Manual](https://www.renesas.com/en/document/mat/ek-ra8m1-v1-users-manual)

**Default HW configuration**

Use Debug On-Board mode: EK-RA8M1 board require to configure the jumpers for serial communication with host.

Jumper configuration:

 Jumper | Configurations |
| ------ | ------ |
| J6 | Open |
| J8 | Jumper on pins 1-2 |
| J9 | Open |
| J29 | Jumpers on pins 1-2, 3-4, 5-6, 7-8 |

<img width="845" alt="EK_RA8M1_Debug_connection" src="https://github.com/renesas/zephyr/assets/128015361/d6a88a20-21fb-44a0-971f-7ee102d09cba">

## **Hardware connection for UART samples**

* **echo_bot** (`samples/drivers/uart/echo_bot`):

   * Hardware configuration: No additional connection.
   * Build command:

         west build -p always -b ek_ra8m1 samples/drivers/uart/echo_bot/

* **zTest uart_basic_api** (`tests/drivers/uart/uart_basic_api`):

   * Hardware configuration: No additional connection.
   * Build command:

         west build -p always -b ek_ra8m1 tests/drivers/uart/uart_basic_api/

* **zTest uart_async_api** (`tests/drivers/uart/uart_async_api`):
   * Hardware configuration: Loopback for TXD and RXD
	 | Board    | Channel | Pin function | Pin | Connect to |
	 | -------- | ------  | ------ | ------ | ----- |
	 | EK-RA8M1 | SCI2    | TXD2_C | PA03 | Loopback to RXD2_C pin |
	 |          |         | RXD2_C | PA02 | Loopback to RXD2_C pin |
   * Build command:

         west build -p always -b ek_ra8m1 tests/drivers/uart/uart_async_api/

## **Hardware connection for SPI samples**

* **spi_bitbang** (`samples/drivers/spi_bitbang`): Loopback for MISO and MOSI

* Note: The purpose of testing sample `spi_bitbang` on RA boards is to provide users with an understanding of the RA SPI driver. To test this sample using the SPI hardware IP, you can configure it by adding the overlay and configuration files with the following content:

  samples/drivers/spi_bitbang/boards/ek_ra8m1.conf

      CONFIG_STDOUT_CONSOLE=y
      CONFIG_SPI=y
      CONFIG_SPI_B_INTERRUPT=y
      CONFIG_SPI_B_RA_DTC=y
      CONFIG_LOG=y
      CONFIG_SPI_BITBANG=n

   * Note: We have to disable the `CONFIG_SPI_BITBANG` since we use SPI hardware IP to test `spi_bitbang`.

  	 samples/drivers/spi_bitbang/boards/ek_ra8m1.overlay
	```
	spibb0: &spi1 {
      		rx-dtc;
      		tx-dtc;
      		pinctrl-0 = <&spi1_default>;
      		pinctrl-names = "default";
      		cs-gpios = <&ioport4 13 GPIO_ACTIVE_LOW>; // dummy config
      		status = "okay";
      	};

	&ioport4 {
      		status = "okay";
	};
	```

   * Hardware configuration:

	 | Board    | Channel | Pin function | Pin    | Connect to        |
	 | -------- | ------  | ------------ | ------ | ----------------- |
	 | EK-RA8M1 | SPI1    | MISOB_B        | P410   | Loopback to MOSIB_B |
	 |          |         | MOSIB_B       | P411   | Loopback to MISOB_B |
   * Build command:

         west build -p always -b ek_ra8m1 samples/drivers/spi_bitbang

* **zTest spi_loopback** (`tests/drivers/spi/spi_loopback`)

   * Hardware configuration:  Loopback for MISO and MOSI

	 | Board    | Channel | Pin function | Pin    | Connect to        |
	 | -------- | ------  | ------------ | ------ | ----------------- |
	 | EK-RA8M1 | SPI0    | MISOA_B        | P609   | Loopback to MOSIA_B |
	 |          |         | MOSIA_B        | P611   | Loopback to MISOA_B |
   * Build command:

         west build -p always -b ek_ra8m1 tests/drivers/spi/spi_loopback

## **Hardware connection for I2C sample**

* **zTest i2c_api** (`tests/drivers/i2c/i2c_api`): Require [GY-271 QMC5883L module](https://www.amazon.in/GY-271-QMC5883L-Electronic-Compass-Magnetic-Field/dp/B09PC55BY9)

   * Hardware configuration:
        | GY271 | EK-RA8M1 |
        | ------ | ------ |
        | VCC | P3V3 |
        | GND |	GND |
        | SCL | P512 (SCL1_A) |
        | SDA |	P511 (SDA1_A) |
        | DDBY | - |
   * Build command:

         west build -p always -b ek_ra8m1 tests/drivers/i2c/i2c_api
       
## **Hardware connection for Flash samples**

* **zTest flash common** (`tests/drivers/flash/common`): No additional connection.

   * Hardware configuration: No additional connection.
   * Build command:

         west build -p always -b ek_ra8m1 tests/drivers/flash/common

## **Hardware connection for ADC samples**

* **zTest adc_api** (`tests/drivers/adc/adc_api`): No additional connection.

   * Hardware configuration: No additional connection.
   * Build command:

         west build -p always -b ek_ra8m1 tests/drivers/adc/adc_api

* **zTest adc_accuracy_test** (`tests/drivers/adc/adc_accuracy_test`):

   * Hardware configuration: Loopback 3V3 and AN000 (P004).

     ![ADC_HW_Connection](https://github.com/user-attachments/assets/555c9e6f-c4fb-4a71-885f-73130617a3b0)

   * Build command:

         west build -p always -b ek_ra8m1 tests/drivers/adc/adc_accuracy_test

## **Hardware connection for PWM (GPT) samples**

* **zTest pwm_api** (`tests/drivers/pwm/pwm_api`): No additional connection.

   * Hardware configuration: No additional connection.
   * Build command:

         west build -p always -b ek_ra8m1 tests/drivers/pwm/pwm_api

* **zTest pwm_loopback** (`tests/drivers/pwm/pwm_loopback`):

   * Hardware configuration: Loopback 2 channels (1 PWM output, 1 PMW capture)
	 | Board    | Channel | Pin    |  Pin function | Remark      |
	 | -------- | ------- | ------ | ------------- | ----------- |
	 | EK-RA8M1 | PWM7    | P603   | GTIOC7A       | PWM output, loopback to PWM capture pin  |
	 |          | PWM9    | PB06   | GTIOC9A       | PWM capture, loopback to PWM output pin  |
   * Build command:

         west build -p always -b ek_ra8m1 tests/drivers/pwm/pwm_loopback

## **Hardware connection for Counter (AGT) samples**

* **Counter Alarm sample** (`samples/drivers/counter/alarm`):

   * Hardware configuration: No additional connection.
   * Build command:

         west build -p always -b ek_ra8m1 samples/drivers/counter/alarm`

## **Hardware connection for DAC samples**

* **ztest dac_api** (`tests/drivers/dac/dac_api`):
   * Hardware configuration: No additional connection.
   * Build command:
         west build -p always -b ek_ra8m1 tests/drivers/dac/dac_api

* **DAC sample** (`samples/drivers/dac`):
   * Hardware configuration: No additional connection.
   * Build command:
         west build -p always -b ek_ra8m1 samples/drivers/dac

## **Hardware connection for DHCPv4 client samples**

* **DHCPv4 client** (`samples/net/dhcpv4_client`)

  **Remove** jumper J61 to enable Ethernet B
  | Jumper | Configurations |
  | ------ | ------ |
  | J61 | Open |

![Screenshot 2024-07-09 194254](https://github.com/renesas/zephyr/assets/152472968/e87b36e0-7ac6-4561-b958-481a1b85c92c)

