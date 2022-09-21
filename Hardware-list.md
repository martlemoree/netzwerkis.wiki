# Surfstick
To establish a WiFi connection for our prototype we used the
[HUAWEI E8372 WiFi/WLAN LTE Modem](https://www.amazon.de/HUAWEI-E8372-WiFi-WLAN-Modem/dp/B014WMEJ2Q/ref=sr_1_3?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=1HYSA72A1K9VK&keywords=huawei+e8372+lte+wingle&qid=1663230194&s=ce-de&sprefix=huawei+e8372+lte+wingle%2Celectronics%2C65&sr=1-3). This USB-surfstick can be used with a SIM-card from any mobile-provider to connect to a mobile network. With the correct contract downloads with up to 150 MBit/s and uploads with up to 50 Mbit/s are possible. It contains a GSM/UMTS/LTE modem and can provide WiFi by connecting a device either via USB as well as wireless for 10 devices. With a size of ‎1.4x3x9.4cm and 40g of weight it is compact and light.

For instructions on how to install this surfstick and connect it to the router, click [here](https://github.com/martlemoree/netzwerkis/wiki/Hardware-configuration).

Further technical information can be found on the official [Huawei website](https://consumer.huawei.com/en/routers/e8372/specs/).

# Router
[TP-Link TL-WR902AC AC750 WLAN Nano Router](https://www.amazon.de/dp/B01MY5JIJ0?ref_=cm_sw_r_cp_ud_dp_63QPTQZAZVNX6T0HXG5K)

It is important to check the compatibility of stick and router. The stick and router used in this project normally do not work together. But the firmware of the stick can be updated to make it possible. Read [more](https://github.com/martlemoree/netzwerkis/wiki/Hardware-configuration) in the hardware configuration segment.

### Optional: Outdoor Router
[Zyxel Cloud WiFi6 AX1800 Wireless Access Point](https://www.amazon.de/dp/B09925PHCZ/ref=cm_sw_r_api_i_H19D0D0Y5SMCGDTT1TW3_0)
Better connection for outdoor projects and good against bad weather conditions but more expensive. Example is the cheapest one starting at 80€.

# Switch
[TP-Link TL-SF1005D 5-Port Fast Ethernet-/Netzwerk-/Lan Switch](https://www.amazon.de/dp/B000FNFSPY?ref_=cm_sw_r_cp_ud_dp_2CKDGKCN80AXZ8C32GE9) 

# Powerbank
[INIU Power Bank](https://www.amazon.de/INIU-10000mAh-Ladeger%C3%A4t-Powerbank-kompatibel/dp/B07PNL5STG/ref=sr_1_4?keywords=iniu+powerbank&qid=1663230460&sr=8-4)

It is important that the powerbank does not switch off automatically. Alternatively check the minimum power consumption of the powerbank that it needs to stay on and calculate the consumption for the specific case. If it is too low you have to increase it artificially. Explained [here](https://apfelhirn.de/automatische-abschaltung-von-powerbanks-als-arduino-stromversorgung-bei-geringer-grundlast-verhindern/#:~:text=Um%20zu%20verhindern%2C%20dass%20die,Powerbank%20nicht%20zu%20schnell%20leerzulutschen.). Another way to prevent the automatix switch off is to use the USB-C port.

### Optional: Solar Powerbank
[Solar Powerbank](https://www.amazon.de/dp/B085W96732/ref=cm_sw_r_api_i_dl_YQJV9JR6S8Q4491X2QSW_0?_encoding=UTF8&psc=1) The solar powerbank is used to reload the powerbank while charging. Beware that reloading takes longer than charging the devices so the time until the bank is unloaded can be extended but not prevented. So keep in mind that a powerbank with way more mAh will take longer to unload than a solar powerbank with less mAh that reloads slowly in the sun.

# Cable
## From Powerbank USB to Router microUSB 
Included in the router delivery.

## From Powerbank USB to Switch connection
[Adapter cable](https://www.amazon.de/Aukru-Konverter-Multi-Adapterkabel-Verschiedene-elektronische/dp/B08PP7H7KP/)

## Patch cable
Best to order cat. 7 or above patch cable for a better connection.

[Patch cable, 0,25m](https://kurze-kabel.de/p/premium-lan-patch-kabel-schwarz-cat-7-25cm)

[Patch cable, 50m](https://www.amazon.de/Multi-Cables-CAT6-Au%C3%9Fen-Verwendung-wasserdicht/dp/B00EOTHDWQ/ref=sr_1_1_sspa?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=A7ZEZEWSPF3T&keywords=lan%2Bkabel%2B75m&qid=1663747561&s=ce-de&sprefix=lan%2Bkabel%2B75m%2Celectronics%2C90&sr=1-1-spons&th=1)

[Patch cable, 75m](https://www.amazon.de/Multi-Cables-CAT6-Au%C3%9Fen-Verwendung-wasserdicht/dp/B00EOTHEL6/ref=sr_1_1_sspa?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=A7ZEZEWSPF3T&keywords=lan%2Bkabel%2B75m&qid=1663747561&s=ce-de&sprefix=lan%2Bkabel%2B75m%2Celectronics%2C90&sr=1-1-spons&th=1)

### Optional: cut cable on length by your own
[raw patch cable](https://www.mindfactory.de/product_info.php/300-00m-InLine-Cat--7a-Rohkabel-Verlegekabel-S-FTP-PiMF-1200MHz-Schwarz_1045433.html)
[plugs](https://www.amazon.de/VCE-Crimpstecker-Netzwerkstecker-Verlegekabel-Einf%C3%A4delhilfe/dp/B07NZ41SLX/ref=sr_1_1_sspa?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&keywords=netzwerk+stecker&qid=1663235851&s=computers&sr=1-1-spons&psc=1)
To reduce the cost and avoid too short or too long cables it would be possible to order cable and cut it to the necessary lengths. The plugs have to be connected on your own. This is just for professionals that can connect patch cables well. Otherwise connection problems can occur.
