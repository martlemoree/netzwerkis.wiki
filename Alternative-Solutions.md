In order to provide internet across the whole route, this project identifies three different possibilities to do so:
1. a [powergrid option](https://github.com/martlemoree/netzwerkis/wiki/Construction-plan) 
2. a [repeater](https://github.com/martlemoree/netzwerkis/wiki/Network#repeater-variant) and 
3. [directional radio](https://github.com/martlemoree/netzwerkis/wiki/Network#repeater-variant).

Since the *KottiFlow* used the powergrid option, this project will mainly realise this alternative.
However, the resulting suggestion of this project is  - under certain circumstances - the directional radio.

In the following the two not further pursued options will be explained shortly.


# WiFi connection

## Repeater variant

<img width="1127" alt="Bildschirmfoto 2022-09-16 um 12 09 24" src="https://user-images.githubusercontent.com/71133462/190616756-be4f4eb2-12c3-4643-b18c-8324c92dd096.png">

Instead of laying patch cables from device to device it's also possible to change the mode of an ESP32 to work as an Access Point. Explained [here](https://www.elektormagazine.de/news/mein-weg-in-das-iot-20-ein-eigenes-wlan-netzwerk-mit-dem-esp32). Therefore you can waive the switches and the long patch cables. But maybe as in the drawing repeaters are necessary. Depends on the distance between the ESP32's. Another thing you have to obtain are powerbanks for every device.

## Directional radio variant

<img width="916" alt="Screenshot 2022-09-21 at 11 09 18" src="https://user-images.githubusercontent.com/71133462/191465732-2c457f79-5e19-48ac-9807-b8b967a6bfd2.png">

Even better would be a WiFi connection with a directional radio device. So the repeaters can be spared. It is necessary that the testing lane is straight. Otherwise it would not point in the right direction.
