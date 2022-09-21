# Surfstick - 5G Options
Since the surfstick [HUAWEI E8372 WiFi/WLAN LTE Modem](https://www.amazon.de/HUAWEI-E8372-WiFi-WLAN-Modem/dp/B014WMEJ2Q/ref=sr_1_3?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=1HYSA72A1K9VK&keywords=huawei+e8372+lte+wingle&qid=1663230194&s=ce-de&sprefix=huawei+e8372+lte+wingle%2Celectronics%2C65&sr=1-3) we used is only capable to provide up to 4G, we did some research on other 5G options. A 5G solution would be helpful to prevent latency and therefore be faster and more reliable. 
Unfortunately surfsticks aren't produced and developed frequently anymore, since the demand stagnated during the last years. Therefore we could not find any manufacturer that produces a 5G surfstick by now (September 2022). 

If a 5G is needed, there are other [options](https://maxwireless.de/2021/warum-kein-5g-usb-modem-surfstick/), though these are a lot more expensive.
One solution is a mobile router with 5G, for example the [Nighthawk M5 5G WiFi 6 Mobiler Router](https://www.netgear.com/de/home/mobile-wifi/hotspots/mr5200/?cid=de-mobile-shopping-cpc&utm_source=shopping&utm_medium=cpc&utm_campaign=de-mobile-shopping-cpc&gclid=Cj0KCQjwvZCZBhCiARIsAPXbajuvwbQQ1u37km-AWmRUAKESWgCYTmfLeIzB7fdm-0ec-chPZPLD_2kaAjXdEALw_wcB). This router can be used in the same manner as our surfstick by inserting a sim-card. 
Since the mobile 5G router is very expensive with 799.99€ (September 2022) another option would be to buy a smartphone that provides a 5G network. The most affordable models start from 200€ and are a cheaper option to the mobile router.

# WiFi connection

<img width="1127" alt="Bildschirmfoto 2022-09-16 um 12 09 24" src="https://user-images.githubusercontent.com/71133462/190616756-be4f4eb2-12c3-4643-b18c-8324c92dd096.png">

Instead of laying patch cables from device to device it's also possible to change the mode of an ESP32 to work as an Access Point. Explained [here](https://www.elektormagazine.de/news/mein-weg-in-das-iot-20-ein-eigenes-wlan-netzwerk-mit-dem-esp32). Therefore you can waive the switches and the long patch cables. But maybe as in the drawing repeaters are necessary. Depends on the distance between the ESP32's. Another thing you have to obtain are powerbanks for every device.

<img width="916" alt="Screenshot 2022-09-21 at 11 09 18" src="https://user-images.githubusercontent.com/71133462/191465732-2c457f79-5e19-48ac-9807-b8b967a6bfd2.png">

Even better would be a WiFi connection with a directional radio device. So the repeaters can be spared. It is necessary that the testing lane is straight like in our case. Otherwise it would not point in the right direction.

# LoRaWAN

LoRaWAN (Long Range Wide Area Network) is a network standard which allows connections for long distances. It is very energy efficient, but doesn´t offer a high bandwith.

| Aspect   | LoRaWAN |
|------------------------------------------------------------------------------------------|-------------------------------------------|
| Range:   | 200 to 500 meters (with elements between) |
| Package size (one transmission)                                          |max. 16 kb 
| Packet Error Rates (PER):                                       |  50 % or more                                         
| Send and receive:                                               | not simultaneously       |                                  

Source: https://www.emnify.com/de/iot-glossar/was-ist-lorawan (access 16.09.2022)

There are a lot of Open Source LoRaWAN Projects that can be used to realize a connection. Also, there is a global open LoRaWAN network called [The Things Network](https://www.thethingsnetwork.org/). You can check the coverage [here](https://ttnmapper.org/heatmap/).