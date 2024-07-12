- **Hardware connection**

**Remove** jumper J61 to enable Ethernet B

| Jumper | Configurations |
| ------ | ------ |
| J61 | Open |

<img width="845" src="https://github.com/user-attachments/assets/16eb784a-f273-4ea5-943c-20c0aeb1f91b">


- **AWS IoT Core setup**

1. To run this sample, you need to create an account on Amazon Web Services: https://aws.amazon.com/

2. Once your account is created, sign in to AWS console as root user: https://aws.amazon.com/

<img width="845" src="https://github.com/renesas/zephyr/assets/152472968/db8c208a-0482-464a-a08c-12ae952017ca">

<img width="845" src="https://github.com/renesas/zephyr/assets/152472968/f45b7137-97f1-4897-a57c-19dd6e502171">

<img width="845" src="https://github.com/renesas/zephyr/assets/152472968/0f412692-01d8-4883-a57e-b9704d2f221b">

3. After signing in to AWS console, in the search bar, search for "**IoT core**" and open it

<img width="845" src="https://github.com/renesas/zephyr/assets/152472968/f705cf1e-e77f-4b04-8846-eb613054b063">

4. Create a thing name "zephyr_sample", add certificate and policy for it.

<img width="845" src="https://github.com/renesas/zephyr/assets/152472968/1d574cd9-4808-4eea-8a85-c05d99a08aa9">

<img width="845" src="https://github.com/renesas/zephyr/assets/152472968/3524c634-042e-4ef0-906a-c4a7a6a99b12">

<img width="845" src="https://github.com/renesas/zephyr/assets/152472968/baec8ebb-96ca-4060-8c1b-79b730b719f0">

<img width="845" src="https://github.com/renesas/zephyr/assets/152472968/228e3186-bdc1-4379-9579-098a39b1f47d">

<img width="845" src="https://github.com/renesas/zephyr/assets/152472968/16feedc0-5103-4272-88b7-0467c037f5bd">

<img width="845" src="https://github.com/renesas/zephyr/assets/152472968/17fa20ff-16fc-4e34-abed-21f4479527d7">

<img width="845" src="https://github.com/renesas/zephyr/assets/152472968/38fb0dac-cda3-4885-af67-50e4d2cb5c77">

**Important:** After press "Create thing" you will be asked to download the Certificates and Keys, check and download Device Cerificate, Public key and Private key.

<img width="845" src="https://github.com/renesas/zephyr/assets/152472968/c669d3c2-88e1-47d5-a101-699f1cc8f985">

- **Setup, Build and Verify sanmple application**
1. Copy the downloaded the certificates and keys file in step 4 to "zephyr/samples/net/cloud/aws_iot_mqtt/src/creds" and execute "zephyr/samples/net/cloud/aws_iot_mqtt/src/creds/convert_keys.py", it will help to generate the key in form of C code for the sample.

2. Modify "CONFIG_AWS_ENDPOINT" config in "zephyr/samples/net/cloud/aws_iot_mqtt/src/prj.conf" to your AWS account End point (it can be check in IoT Core console -> Settings)

<img width="845" src="https://github.com/renesas/zephyr/assets/152472968/beaf5853-0c92-4c16-a9f0-73b897fa0242">

<img width="845" src="https://github.com/renesas/zephyr/assets/152472968/dab02c6f-6650-4618-b2d9-2c3654bf1929">

3. Build and Flash application to board.

    `cd ~/zephyrproject/zephyr`

    `west build -b ek_ra8m1 -p always samples/net/cloud/aws_iot_mqtt/`

    `west flash`

4. Verify result using "MQTT test client" on AWS IoT console.

- The sample is created to Publish a message to topic "zephyr_sample/data" and Subscribe to topic "zephyr_sample/downlink". On AWS IoT console "MQTT test client" we can Subcribe to topic "zephyr_sample/data" to verify message sent from board and publish a message to topic "zephyr_sample/downlink" to send a message to the board

<img width="845" src="https://github.com/user-attachments/assets/a60b7241-8054-4789-a53b-b2170d3b0217">

<img width="845" src="https://github.com/user-attachments/assets/232a620c-d0e9-45da-a3e3-e5fb094eabf0">


**Result:**
- For each message MQTT test client send to top "zephyr_sample/downlink" board will response with a message to "zephyr_sample/data":

<img width="845" src="https://github.com/user-attachments/assets/a464cb1b-67d3-402e-9749-4f9e2fbece88">

- Log show on board console:

<img width="845" src="https://github.com/user-attachments/assets/d16f60bc-f571-49c3-81b5-bf1a56a49f8f">

