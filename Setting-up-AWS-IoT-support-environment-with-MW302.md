Welcome to the aws_iot_starter_kit wiki!

# Setting up AWS IoT support environment with MW302

As per our observations we found that MAC OS and Linux platform are suitable for developing IoT applications over Windows platform.
First step to start development and testing with IoT starter kit is to setup development host. Follow the link https://github.com/prafullawadaskar/aws_starter_sdk/wiki/Development-Host-Setup for development host setup.
Download or clone aws_starter_sdk by git command: git clone https://github.com/prafullawadaskar/aws_starter_sdk.git
Connect marvel kit to USB port of your system and you can see two green LED's glowing and an yellow LED blinking slowly.
Setup serial console.
Create AWS account and go to AWS IoT in management console after successfu signin to AWS.
Now follow the link https://github.com/marvell-iot/aws_starter_sdk/wiki/Getting%20Started%20Guide to start with simple board LED control demo.
To test the sensors demo follow the link https://github.com/prafullawadaskar/aws_starter_sdk/wiki/Marvell's-AWS-IoT-Starter-Kit-to-Interface-Grove-Sensors.

# Marvell AWS IoT Starter kit Troubleshoot

# Using VMware

For provisioning and configuring the marvell IoT starter kit browser of the home OS must be used. i.e., if You are running VMware on an Windows machine then browser of Windows machine must be used for provisioning of the IoT starter board.

Clone the latest version of AWS SDK to work with.

Make sure that development host setup has been done and required environments are installed on your Linux system (Ex: Python, JDK, arm-gcc-non-eabi).

Check internet connections.

# Using Marvell IoT Starter Kit

Connect your Marvel kit only after virtual machine (Linux) boots up.

Then configure serial port using command sudo minicom –s then reset the kit by pressing RESETn button.

Make sure that the kit is connected to home wi-fi successfully by checking the message in minicom window.

Make sure all wiring connections are proper and sensors are connected to specified ports of the base shield.

Make sure that green LED on the base shield is turned ON which indicates the power connection to the base shield.

# Program execution

Flashing blob file on to the board erases all previous programs running on the board and also the configuration details therefore after flashing the blob file press reset button of the kit and provisioning has to be done again to start.

To build an application make command is used with the filename of the application.

After building application it must be loaded on to the IoT starter board using the command ./wmsdk/tools/OpenOCD/flash.py --mcufw ./bin/mw302_rd/filename.bin and press reset button on the starter kit.
