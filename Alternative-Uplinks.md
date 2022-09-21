# Surfstick - 5G Options
Since the surfstick [HUAWEI E8372 WiFi/WLAN LTE Modem](https://www.amazon.de/HUAWEI-E8372-WiFi-WLAN-Modem/dp/B014WMEJ2Q/ref=sr_1_3?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=1HYSA72A1K9VK&keywords=huawei+e8372+lte+wingle&qid=1663230194&s=ce-de&sprefix=huawei+e8372+lte+wingle%2Celectronics%2C65&sr=1-3) we used is only capable to provide up to 4G, we did some research on other 5G options. A 5G solution would be helpful to prevent latency and therefore be faster and more reliable. 
Unfortunately surfsticks aren't produced and developed frequently anymore, since the demand stagnated during the last years. Therefore we could not find any manufacturer that produces a 5G surfstick by now (September 2022). 

If a 5G is needed, there are other [options](https://maxwireless.de/2021/warum-kein-5g-usb-modem-surfstick/), though these are a lot more expensive.
One solution is a mobile router with 5G, for example the [Nighthawk M5 5G WiFi 6 Mobiler Router](https://www.netgear.com/de/home/mobile-wifi/hotspots/mr5200/?cid=de-mobile-shopping-cpc&utm_source=shopping&utm_medium=cpc&utm_campaign=de-mobile-shopping-cpc&gclid=Cj0KCQjwvZCZBhCiARIsAPXbajuvwbQQ1u37km-AWmRUAKESWgCYTmfLeIzB7fdm-0ec-chPZPLD_2kaAjXdEALw_wcB). This router can be used in the same manner as our surfstick by inserting a sim-card. 
Since the mobile 5G router is very expensive with 799.99€ (September 2022) another option would be to buy a smartphone that provides a 5G network. The most affordable models start from 200€ and are a cheaper option to the mobile router.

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

# Open Wifi networks

It is possible to get a free internet connection via wifi through the following projects:

## Freifunk

Freifunk is a community based project to realize a decentral wifi network.

According to the [map](https://berlin.freifunk.net/network/map/) there is no full coverage within the prototype track available. Furthermore, the network can be seen as unstable, because most accesspoints are provided by private people. They can limit or remove the access at any time.

## Public Wifi Berlin

Based on a initiative of the berlin governement, there are several free wifi hotspots in Berlin. Unfortunately, on our test track there are no accesspoints (checked on 21.09.2022 via [mabb map](https://www.publicwifi.de/)).

Furthermore, the project operator is currenty changing and because of this there can be connection interruptions ([source](https://www.tagesspiegel.de/berlin/free-wifi-berlin-soll-dauerhaft-angeboten-werden-4301992.html), access 21.09.2022).

## BVG WiFi

The BVG offers free wifi at all train stations. It is unclear, if a usage for the purpose of this project is allowed.

To use the wifi, the [acceptance of the terms and conditons](http://www.hotsplots.de/auth/login.php?res=notyet&nasid=BVG-Bahnhoefe) via a captive portal is necessary. Automating this step can be a technical challenge.

## Summary

Currently we don´t suggest to use one of the three named options as main uplink for the project. 

If a public WiFi is offered within the test track, that can be a option (usage must be allowed by ITDZ, the operator of the network). 

If the BVG allows a usage, this can also be a possiblity. But then it is necessary to think about a additional connection from the station to the test track, because no BVG station is directly there.