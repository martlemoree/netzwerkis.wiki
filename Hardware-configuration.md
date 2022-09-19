This tutorial shows, how you can setup the mobile Router TP-Link AC750AC with the Huawei E8372 LTE Wingle.

<img src="https://user-images.githubusercontent.com/26109315/190372370-a571cc39-49e2-41e8-bd5a-e74494e4b2ca.png" width="150">

For more Details regarding the Hardware see [Hardware list](https://github.com/martlemoree/netzwerkis/wiki/Hardware-list).

# Background

According to the [official TP-Link website](https://www.tp-link.com/de/support/3g-comp-list/tl-wr902ac/v3/), the router officially supports in germany only three Surfsticks. The Huawei E8372 doesn´t work with the default router firmware.

In the [TP-Link support forum](https://community.tp-link.com/en/home/forum/topic/245560?replyId=627034) a beta firmware from 2021 is mentioned. This firmware works.

> :warning: **Security-Risks**: We use an old beta firmware. This version could have security issues and will not be updated automatically.

# Preparation

## Download firmware

Download the BETA-Firmware from the official Website [here](https://static.tp-link.com/beta/2021/202103/20210317/TL-WR902ACv3_EU_0.9.1_0.4_up_boot%5B210316-rel69921%5D.zip).

You will get a .zip file. Extract the included .bin file:

<img src="https://user-images.githubusercontent.com/26109315/190355819-a0d657af-fe29-47c9-8bf8-fde4e920cd60.png" width="150">

We need the file later.

## Setup router

You power the router using the included micro USB-Cable. After some minutes, the startup is complete and a connection to the Router-WiFi is possible. Note, that the network name and password is printed on the back of the router (after the barcode).

Configuration interface: [http://192.168.0.1/](http://192.168.0.1/)

**Default login:**  
Username: `admin`   
Password: `admin`

## Router setup

It is recommended that you change the device and the WiFi credentials. 

<img src="https://user-images.githubusercontent.com/26109315/190378106-5958f46c-d47d-4be8-9b23-63df55f897f6.png" width="450">

You don´t need to do the quick setup now.

# Install Firmware

Then you login to the router. Connect to the webinterface is accessible via [tplinkwifi.net](tplinkwifi.net). 

Then update the firmware using the [official tutorial](https://www.tp-link.com/de/support/faq/1799/). Select the previously downloaded beta firmware (.bin file, see chapter "Download firmware" above).

# Surfstick setup

First insert the SIM card in the stick. It uses the big SIM size. If your SIM is smaller, there are adapters available.

Then plug the Stick directly in the computer/laptop. Normally it is recognized as a mass storage device, which contains some files. Click the setup file. After some seconds, a webpage with the URL [http://192.168.8.1/](http://192.168.8.1/) should open.

There you have to change the device password and insert the PIN of the simcard (if a PIN is set). If you don´t save the SIM PIN, every time the power connection is interrupted, someone has to plug in the stick and insert the SIM-PIN. We assume saving the PIN is the only possible option for our usecase.

Then it is recommended that you check for firmware updates. This is possible via the update icon in the header of the webinterface.

> 📹 Video Check for Updates: [![Check for Updates](https://img.youtube.com/vi/vcj8h-0Y9Lc/0.jpg)](https://youtu.be/vcj8h-0Y9Lc)

Then we recommend to deactivate WiFi. This saves energy and could improve the WiFi of the TP-Link Router.

> 📹 Video Deactivate WiFi: [![Deactivate WiFi](https://img.youtube.com/vi/zE4_W3tqon0/0.jpg)](https://youtu.be/zE4_W3tqon0)

# Configure Router to 3G/4G mode

Then connect again to the Router via WiFi and login to the configuration interface [tplinkwifi.net](tplinkwifi.net). Then connect the HUAWEI Stick and start the quick setup. 

<img src="https://user-images.githubusercontent.com/26109315/190378723-3169658b-b5b5-4124-accb-3b7bb343f4a5.png" width="450">

Select the 3G/4G mode. You don´t have to upload a modem configuration file for the Stick. After the quick setup is done, the connection should work.