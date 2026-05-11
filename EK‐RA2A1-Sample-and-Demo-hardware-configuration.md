Followings are hardware connection and test samples for EK-RA2A1, for more detail on 1st setup hardware connection, please visit [EK-RA2A1 - Quick Start Guide](https://www.renesas.com/en/document/qsg/ek-ra2a1-quick-start-guide) and [EK-RA2A1 v1 - User's Manual](https://www.renesas.com/en/document/mat/ek-ra2a1-v1-users-manual)

**Default HW configuration**

Use Debug On-Board mode: EK-RA2A1 board require to configure the jumper for serial communication with host.

Jumper configuration:

| Jumper | Configurations |
| ------ | ------ |
| E35 | Closed |

![image](https://github.com/user-attachments/assets/80808d34-d7bd-4b4b-9f0f-59a60b995b8d)

## **Hardware connection for UART samples**

* **echo_bot** (`samples/drivers/uart/echo_bot`):

   * Hardware configuration: No additional connection.
   * Build command:

         west build -p always -b ek_ra2a1 samples/drivers/uart/echo_bot/

* **zTest uart_basic_api** (`tests/drivers/uart/uart_basic_api`):

   * Hardware configuration: No additional connection.
   * Build command:

         west build -p always -b ek_ra2a1 tests/drivers/uart/uart_basic_api/

* **zTest uart_async_api** (`tests/drivers/uart/uart_async_api`):
* Hardware configuration: Loopback for TXD and RXD
	 | Board    | Channel | Pin function | Pin | Connect to |
	 | -------- | ------  | ------ | ------ | ----- |
	 | EK-RA2A1 | SCI1    | TXD1_B | P410 | Loopback to RXD1_B pin |
	 |          |         | RXD1_B| P411 | Loopback to RXD1_B pin |
   * Build command:

         west build -p always -b ek_ra2a1 tests/drivers/uart/uart_async_api/

## **Hardware connection for SPI samples**

* **spi_bitbang** (`samples/drivers/spi_bitbang`): Loopback for MISO and MOSI

* Note: The purpose of testing sample `spi_bitbang` on RA boards is to provide users with an understanding of the RA SPI driver. To test this sample using the SPI hardware IP, you can configure it by adding the overlay and configuration files with the following content:

  samples/drivers/spi_bitbang/boards/ek_ra2a1.conf

      CONFIG_STDOUT_CONSOLE=y
      CONFIG_SPI=y
      CONFIG_SPI_B_INTERRUPT=y
      CONFIG_SPI_B_RA_DTC=y
      CONFIG_LOG=y
      CONFIG_SPI_BITBANG=n

   * Note: We have to disable the `CONFIG_SPI_BITBANG` since we use SPI hardware IP to test `spi_bitbang`.

  	 samples/drivers/spi_bitbang/boards/ek_ra2a1.overlay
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
	 | EK-RA2A1 | SPI1   | MISOB_C       | P104   | Loopback to MOSIB_C |
	 |          |         | MOSIB_C       | P105  | Loopback to MISOB_C |
   * Build command:

         west build -p always -b ek_ra2a1 samples/drivers/spi_bitbang

* **zTest spi_loopback** (`tests/drivers/spi/spi_loopback`)

   * Hardware configuration:  Loopback for MISO and MOSI
	 | Board    | Channel | Pin function | Pin    | Connect to        |
	 | -------- | ------  | ------------ | ------ | ----------------- |
	 | EK-RA2A1 | SPI1   | MISOB_C       | P104   | Loopback to MOSIB_C |
	 |          |         | MOSIB_C       | P105  | Loopback to MISOB_C |
   * Build command:

         west build -p always -b ek_ra2a1 tests/drivers/spi/spi_loopback

## **Hardware connection for PWM (GPT) samples**

* **zTest pwm_api** (`tests/drivers/pwm/pwm_api`): No additional connection.

   * Hardware configuration: No additional connection.
   * Build command:

         west build -p always -b ek_ra2a1 tests/drivers/pwm/pwm_api

* **zTest pwm_loopback** (`tests/drivers/pwm/pwm_loopback`):

   * Hardware configuration: Loopback 2 channels (1 PWM output, 1 PMW capture)
	 | Board    | Channel | Pin    |  Pin function | Remark      |
	 | -------- | ------- | ------ | ------------- | ----------- |
	 | EK-RA2a1 | PWM0    | P408   | GTIOC0A_A       | PWM output, loopback to PWM capture pin  |
	 |          | PWM6    | P304   | GTIOC6A_A       | PWM capture, loopback to PWM output pin  |
   * Build command:

         west build -p always -b ek_ra2a1 tests/drivers/pwm/pwm_loopback

## **Hardware connection for Counter (AGT) samples**

* **Counter Alarm sample** (`samples/drivers/counter/alarm`):

   * Hardware configuration: No additional connection.
   * Build command:

         west build -p always -b ek_ra2a1 samples/drivers/counter/alarm`

## **Hardware connection for DAC samples**

* **ztest dac_api** (`tests/drivers/dac/dac_api`):
   * Hardware configuration: No additional connection.
   * Build command:
         west build -p always -b ek_ra2a1 tests/drivers/dac/dac_api

* **DAC sample** (`samples/drivers/dac`):
   * Hardware configuration: No additional connection.
   * Build command:
         west build -p always -b ek_ra2a1 samples/drivers/dac

## **Hardware connection for I2C sample**

* **zTest i2c_api** (`tests/drivers/i2c/i2c_api`): Require [GY-271 QMC5883L module](https://www.amazon.in/GY-271-QMC5883L-Electronic-Compass-Magnetic-Field/dp/B09PC55BY9)

  * Hardware configuration:
  
    | GY271 | EK-RA2A1 |
    | ------ | ------ |
    | VCC | P3V3 |
    | GND |	GND |
    | SCL | P000 (SCL0_C) |
    | SDA |	P401 (SDA0_C) |
    | DDBY | - |
   * Build command:

         west build -p always -b ek_ra2a1 tests/drivers/i2c/i2c_api
