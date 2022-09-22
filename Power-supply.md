The following page contains our thoughts regarding the power supply for all components.

# General

The power consumption differs regarding the amount of data used. Another factor is the necessary transmitting power of the wifi. The router adapts the transmitting power regarding to the quality of connection (distance) of the client.

Because WiFi [doesn´t work](https://github.com/martlemoree/netzwerkis/wiki/Network-speed#wifi-networks-in-range) in a distance of 9 km (full length of the Radbahn), we have to use a wifi mesh network or a cable based connection (PoE, Power over Ethernet) connection.

# Hardware usage

|Device|Connection|Consumption|Note|
|--|--|--|--|
|Router|Micro USB input to USB for powerbank|5V/2A|The Switch comes with a micro USB to USB cable. It also has an USB output which can load other devices with up to 5V/2A.|
|Surfstick|USB|---|Unfortunately there is no information about the power consumption of the surfstick from the manufacturer. But it runs when being connected to the USB output of the router, so it must have a power consumption of up to 5V/2A. It is also possible to use an adapter for the surfstick to power it via a normal power outlet (more information [here](https://cdn-reichelt.de/documents/datenblatt/E910/HUAWEI_E8372H-320_BDA-EN.pdf)).|
|Switch|DC input to USB for powerbank|5V/0.6A|The Switch comes with a 230 V power adapter. But we have found out, that the Switch works as well with USB-Power. We used an [adapter](https://www.amazon.de/Aukru-Konverter-Multi-Adapterkabel-Verschiedene-elektronische/dp/B08PP7H7KP/ref=asc_df_B08PP7H7KP/) to connect it to a power bank (see next chapter).|

For more details see [hardware list](https://github.com/martlemoree/netzwerkis/wiki/Hardware-list).

# Powerbank (decentral solution)
For our prototype we choose the power supply via powerbanks, since there is no electricity cables available to use at the test-route at the moment.

An important thing to note is that a lot of powerbanks have a security function build in that turns the powerbank off, when the power consumption of the connected device is too low over a certain period of time. To avoid this make sure the power consumption is high enough or the powerbank does not have the described security feature.

## Pros and Cons
The main advantage of a powerbank solution is the availability of power at any location. For our use case this is a good solution, since there is no other power source at the Radbahn at the moment (September 2022).

On the other hand there are a lot of things to consider when using powerbanks as the only power source. Depending on how much capacity a powerbank has, it needs to be loaded frequently. With regard to our security solution by hanging the hardware really high, so it does not get stolen, this is not a good option. Also depending on how many powerbanks are being used, switching/loading them all takes a lot of time and effort.

## Tested powerbanks
For our prototype we tested two powerbanks, which are listed below. Both of them did not turn themselves off because of low consumption.
|Device|Capacity|Test Result|
|--|--|--|
|[INIU Power Bank](https://www.amazon.de/INIU-10000mAh-Ladeger%C3%A4t-Powerbank-kompatibel/dp/B07PNL5STG/ref=sr_1_4?keywords=iniu+powerbank&qid=1663230460&sr=8-4)|10000 mAh|In our test-lab this powerbank performed good and did not unload too fast. At the test-route though where more WiFi data usage was necessary, the powerbank unloaded really fast, so that it would not be usable for a real scenario.|
|[LogiLink Powerbank Solar](https://www.amazon.de/dp/B01HOCNDSM?tag=testberichte_sub1-21&ascsubtag=12853_515144_632a0a72_632a0a72&th=1)|5000 mAh|This powerbank also unloaded too fast at the test-route. The solar panel is too small, so that it recharges slower than it unloads by providing power to the network. So this would also not be usable for a real scenario.|

For more information about these powerbanks, take a look at our [hardware](https://github.com/martlemoree/netzwerkis/wiki/Hardware-list) page.
# PoE Network

Instead of using standard grid power, it is possible to transfer the necessary power over the network (patch) cable. This is called PoE (Power over Ethernet) and a IEEE Standard ([Specification](https://www.ieee802.org/3/)).

It is possible to transfer up to 54 V with max. 71 watts ([source](https://de.wikipedia.org/wiki/Power_over_Ethernet#Leistungseinspeisung), access 20.09.2022). That is enough for our use case.

## Pros and Cons

The benefit is that just one cable is necessary. That is cheaper and requires less effort in planning.

On the other hand, PoE networks have a smaller range (because of electric effects, see [Wikipedia](https://en.wikipedia.org/wiki/Power_over_Ethernet#Power_capacity_limits) (access 20.09.2022)). The cables can be between 3 and 5 times warmer than cables without PoE. The max. length is (just) 100 meters ([source](https://helpcenter.engeniustech.com/hc/en-us/articles/234752768-Is-there-a-length-limit-to-PoE-cable-runs-), access 20.09.2022).

## Requirements

* Cables with CAT Standard 5 or better. We recommend the industry standard CAT 7, because of the higher diameter (see [Wikipedia](https://de.wikipedia.org/wiki/Power_over_Ethernet#Herausforderungen), access 20.09.2022).
* PoE power source (injector or PoE switch). There are some solutions with batteries available. The most reliable solution is a power source of standard 230 V.
* PoE to USB adapter. Because our [hardware](https://github.com/martlemoree/netzwerkis/wiki/Hardware-list) works with USB power (5 V), we need a converter from PoE to USB. This devices cost about 10 to 15 €. We haven't found an adapter that is certified for outdoor use.

## Final thoughts

If we want to use a cable based connection and the length is below 100 m, PoE is the best option.
With connection to a central power network the setup for the Radbahn test-route would look like this:
<img width="1059" alt="image" src="https://user-images.githubusercontent.com/77891007/191734131-5cf6c15e-6f34-407f-8393-273f167f811d.png">


# Alternative power sources
In this chapter we would like to give some inspiration on alternative and sustainable power source solutions.
## Solar
One alternative power supply could be solar panels. Since it is not always sunny in Berlin the solar panels should be combined with a powerbank (e.g. [this](https://www.amazon.de/Tragbares-Polysilizium-Solarpanel-Energienbank-Kampierendes/dp/B09ZHWK4NP/ref=asc_df_B09ZHWK4NP/?tag=googshopde-21&linkCode=df0&hvadid=600803456814&hvpos=&hvnetw=g&hvrand=8564726145207924639&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9061136&hvtargid=pla-1662795399542&psc=1&th=1&psc=1) one) or a battery (e.g. [this](https://www.amazon.de/-/en/revolt-12V-Solar-Panel-Battery/dp/B00MPJPCQQ) one).

Another important aspect are the high buildings around the test-route. Not at all positions along the cycling route there is access to sunlight, so the positioning of the solar panels must be planned wisely.

<img width="500" alt="image" src="https://user-images.githubusercontent.com/77891007/191337905-75adb433-794d-40a1-890f-00753bad55b4.png">

(Source: https://www.loomsolar.com/products/loom-solar-1-panel-stand-180-watts) (access 20.09.22))

## Wind
Another idea is to power the network with wind energy. To not only rely on the weather being windy the wind turbines could be placed on top of the subway bridge, close to where the subways pass. This way not only the natural wind but also the fast passing subways produce an airflow which turbines could turn into electricity. Especially vertical wind turbines like [this](https://de.aliexpress.com/item/4001034052696.html?_randl_currency=EUR&_randl_shipto=DE&src=google&src=google&albch=rmkt&acnt=576-373-4425&albcp=16259539900&albag=&slnk=&trgt=&plac=&crea=&netw=x&device=c&mtctp=&albbt=Google_7_rmkt&gclid=CjwKCAjwyaWZBhBGEiwACslQo9Jnaa3o97imBN1K8XbWq9sNU0rlCAY5rAJ5Wazoz4JyETjbLppaMxoCpycQAvD_BwE&aff_fcid=77c687c10bd341c79dfc267e5380287e-1663698406756-04413-UneMJZVf&aff_fsk=UneMJZVf&aff_platform=aaf&sk=UneMJZVf&aff_trace_key=77c687c10bd341c79dfc267e5380287e-1663698406756-04413-UneMJZVf&terminal_id=615009dc5eac47019ccecaa194ac6ea9&afSmartRedirect=y) one would be a good idea since the subways pass in opposite directions.

![image](https://user-images.githubusercontent.com/77891007/191336128-434d2ef6-6c64-41c6-bc71-e1a3742f6029.png)

(Source: https://www.amazon.de/Windturbine-Windkraftanlage-Magnetschweben-Aufrechter-Windgenerator/dp/B09FHM8PG8) (access 20.09.22))

## Kinetic Energy
A quite new sustainable solution to generate electricity is the usage of kinetic energy. There are already solutions where footsteps from pedestrians are being used to generate power through panels on the floor which turn the kinetic energy into electricity (e.g. from [pavegen](https://www.pavegen.com/)). These panels could be placed at the pedestrian crosswalks to generate power for our network. This would be a bigger investment with complex construction work.

<img width="978" alt="image" src="https://user-images.githubusercontent.com/77891007/191338728-cff321da-f192-4c0a-b381-a74e06d3ce24.png">

(Source: https://www.youtube.com/watch?v=VD15-2Uriyc&t=62s&ab_channel=TechCrunch) (access 20.09.22))