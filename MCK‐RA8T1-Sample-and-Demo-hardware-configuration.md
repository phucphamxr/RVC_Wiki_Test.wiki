Followings are hardware connection and test samples for MCK-RA8T1, for more detail on 1st setup hardware connection, please visit [MCK-RA8T1 - Quick Start Guide](https://www.renesas.com/us/en/document/qsg/mck-ra8t1-quick-start-guide) and [MCK-RA8T1 - User's Manual](https://www.renesas.com/us/en/document/mat/mck-ra8t1-users-manual)

**Default HW configuration**

Use Debug On-Board mode: MCK-RA8T1 board require to configure the jumper for serial communication with host.

Jumper configuration:

| Jumper | Configurations |
| ------ | ------ |
| JP6 | Open |

<img width="854" alt="MCK_RA8T1_Debug_connection" src="https://github.com/renesas/zephyr/assets/128015361/bcf29188-7e4d-4196-b549-c47f9f94227b">

## **Hardware connection for UART samples**

* **echo_bot** (`samples/drivers/uart/echo_bot`):

   * Hardware configuration: No additional connection.
   * Build command:

         west build -p always -b mck_ra8t1 samples/drivers/uart/echo_bot/

* **zTest uart_basic_api** (`tests/drivers/uart/uart_basic_api`):

   * Hardware configuration: No additional connection.
   * Build command:

         west build -p always -b mck_ra8t1 tests/drivers/uart/uart_basic_api/

* **zTest uart_async_api** (`tests/drivers/uart/uart_async_api`):

   * Hardware configuration: Loopback for TXD and RXD

	 | Board    | Channel | Pin function | Pin | Connect to |
	 | -------- | ------  | ------ | ------ | ----- |
	 | MCK-RA8T1 | SCI4    | TXD4_C | P714 | Loopback to RXD4_C pin |
	 |          |         | RXD4_C | P715 | Loopback to RXD4_C pin |
   * Build command:

         west build -p always -b mck_ra8t1 tests/drivers/uart/uart_async_api/

## **Hardware connection for SPI samples**

* **spi_bitbang** (`samples/drivers/spi_bitbang`): Loopback for MISO and MOSI

* Note: The purpose of testing sample `spi_bitbang` on RA boards is to provide users with an understanding of the RA SPI driver. To test this sample using the SPI hardware IP, you can configure it by adding the overlay and configuration files with the following content:

  samples/drivers/spi_bitbang/boards/mck_ra8t1.conf

      CONFIG_STDOUT_CONSOLE=y
      CONFIG_SPI=y
      CONFIG_SPI_B_INTERRUPT=y
      CONFIG_SPI_B_RA_DTC=y
      CONFIG_LOG=y
      CONFIG_SPI_BITBANG=n

   * Note: We have to disable the `CONFIG_SPI_BITBANG` since we use SPI hardware IP to test `spi_bitbang`.

  	 samples/drivers/spi_bitbang/boards/mck_ra8t1.overlay
	```
	spibb0: &spi0 {
      		rx-dtc;
      		tx-dtc;
      		pinctrl-0 = <&spi0_default>;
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
	 | MCK-RA8T1 | SPI0    | MISOA_A        | P313   | Loopback to MOSIA_A |
	 |          |         | MOSIA_A       | P202   | Loopback to MISOA_A |
   * Build command:

         west build -p always -b mck_ra8t1 samples/drivers/spi_bitbang

* **zTest spi_loopback** (`tests/drivers/spi/spi_loopback`)

   * Hardware configuration:  Loopback for MISO and MOSI

	 | Board    | Channel | Pin function | Pin    | Connect to        |
	 | -------- | ------  | ------------ | ------ | ----------------- |
	 | MCK-RA8T1 | SPI0    | MISOA_A        | P313   | Loopback to MOSIA_A |
	 |          |         | MOSIA_A        | P202   | Loopback to MISOA_A |
   * Build command:

         west build -p always -b mck_ra8t1 tests/drivers/spi/spi_loopback

## **Hardware connection for I2C sample**

* **zTest i2c_api** (`tests/drivers/i2c/i2c_api`): Require [GY-271 QMC5883L module](https://www.amazon.in/GY-271-QMC5883L-Electronic-Compass-Magnetic-Field/dp/B09PC55BY9)

   * Hardware configuration:

        | GY271 | MCK-RA8T1 |
        | ------ | ------ |
        | VCC | P3V3 |
        | GND |	GND |
        | SCL | P205 (SCL1_B) |
        | SDA |	P206 (SDA1_B) |
        | DDBY | - |
   * Build command:

         west build -p always -b mck_ra8t1 tests/drivers/i2c/i2c_api
       
## **Hardware connection for Flash samples**

* **zTest flash common** (`tests/drivers/flash/common`): No additional connection.

   * Hardware configuration: No additional connection.
   * Build command:

         west build -p always -b mck_ra8t1 tests/drivers/flash/common

## **Hardware connection for ADC samples**

* **zTest adc_api** (`tests/drivers/adc/adc_api`): No additional connection.

   * Hardware configuration: No additional connection.
   * Build command:

         west build -p always -b mck_ra8t1 tests/drivers/adc/adc_api

* **zTest adc_accuracy_test** (`tests/drivers/adc/adc_accuracy_test`):

   * Hardware configuration: Loopback 3V3 and AN000 (P004).

     ![ADC_HW_Connection](https://github.com/user-attachments/assets/555c9e6f-c4fb-4a71-885f-73130617a3b0)

   * Build command:

         west build -p always -b mck_ra8t1 tests/drivers/adc/adc_accuracy_test

## **Hardware connection for PWM (GPT) samples**

* **zTest pwm_api** (`tests/drivers/pwm/pwm_api`): No additional connection.

   * Hardware configuration: No additional connection.
   * Build command:

         west build -p always -b mck_ra8t1 tests/drivers/pwm/pwm_api

* **zTest pwm_loopback** (`tests/drivers/pwm/pwm_loopback`):

   * Hardware configuration: Loopback 2 channels (1 PWM output, 1 PMW capture)
	 | Board    | Channel | Pin    |  Pin function | Remark      |
	 | -------- | ------- | ------ | ------------- | ----------- |
	 | MCK-RA8T1 | PWM2    | P113   | GTIOC2A       | PWM output, loopback to PWM capture pin  |
	 |          | PWM5    | P115   | GTIOC5A       | PWM capture, loopback to PWM output pin  |
   * Build command:

         west build -p always -b mck_ra8t1 tests/drivers/pwm/pwm_loopback

## **Hardware connection for Counter (AGT) samples**

* **Counter Alarm sample** (`samples/drivers/counter/alarm`):

   * Hardware configuration: No additional connection.
   * Build command:

         west build -p always -b mck_ra8t1 samples/drivers/counter/alarm`

## **Hardware connection for DAC samples**

* **ztest dac_api** (`tests/drivers/dac/dac_api`):
   * Hardware configuration: No additional connection.
   * Build command:
         west build -p always -b mck_ra8t1 tests/drivers/dac/dac_api

* **DAC sample** (`samples/drivers/dac`):
   * Hardware configuration: No additional connection.
   * Build command:
         west build -p always -b mck_ra8t1 samples/drivers/dac