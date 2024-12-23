### Brief
The USB host cannot run with USB high-speed device. When capture with Beagle USB Analyze Tool, after the host send the reset signal, these is no response from USB device to establish the USB enumeration flow.

### Impacted boards
- EK-RA8M1
- EK-RA8D1
- EK-RA6M5

### Hardware connection
- A Renesas RA board running as USB host on USBHS port
- A USB high-speed device or another Renesas RA board running as high-speed USB device
<p align="center">
  <img src="https://github.com/user-attachments/assets/f4372194-62cc-4e9b-b2fa-b2c9b0c5a540" alt="Hardware connection">
</p>

### How to reproduce:
- Revision to test: [pull/82730/head](https://github.com/zephyrproject-rtos/zephyr/pull/82730) or [00f6cce0f82ede68a082e7f355ab95a7a3be97b8](https://github.com/renesas/zephyr/commit/00f6cce0f82ede68a082e7f355ab95a7a3be97b8)
- Application to flash on the USB host: `samples/subsys/usb/shell`: https://docs.zephyrproject.org/latest/samples/subsys/usb/shell/README.html
```bash
$ west build -b ek_ra8m1 samples/subsys/usb/shell -T sample.usbh.shell.host_only -p auto
```
- Application to flash on the USB device: `samples/subsys/usb/cdc_acm`
```bash
west build -b ek_ra8m1 samples/subsys/usb/cdc_acm -T sample.usb_device_next.cdc-acm -p auto
```
- Expected outputs: 
[usb_shell_hs_expected.log](https://github.com/user-attachments/files/18228403/usb_shell_hs_expected.log)
- Actually outputs: 
[usb_shell_hs_fail.log](https://github.com/user-attachments/files/18228412/usb_shell_hs_fail.log)

### Workaround:
- Remove or short the R83 and R84 on EK-RA8M1, EK-RA8D1 or EK-RA6M5 board
- Use an external voltage input for the board: 5v3 -> Vin
- Refer to [EK-RA8M1 v1 - Design Package](https://www.renesas.com/en/document/sch/ek-ra8m1-v1-design-package?r=25448206), [EK-RA8D1 v1 - Design Package](https://www.renesas.com/en/document/sch/ek-ra8d1-v1-design-package?r=25452351) or [EK-RA6M5 v1 - Design Package](https://www.renesas.com/en/document/sch/ek-ra6m5-v1-design-package?r=1494266) for schematic and detailed design packages
