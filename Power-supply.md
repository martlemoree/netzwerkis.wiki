The following page contains our thoughts regarding the power supply for all components.

# General

The power consumption differs regarding the amout of data used. Another factor is the necessary transmitting power of the wifi. The router adapts the transmitting power regarding to the quality of connection (distance) of the client.

Because WiFi doesn´t work in a distance of 9 km (full lenght of the Radbahn), we have to use a wifi mesh network or a cable based connection (PoE, Power over Ethernet) connection.

# Hardware usage

|Device|Connection|Consumption|Note|
|--|--|--|--|
|Switch tbd|tbd|tbd|The Switch comes with a 230 V power adapter. But we have found out, that the Switch works as well with USB-Power. We used a [adapter](https://www.amazon.de/Aukru-Konverter-Multi-Adapterkabel-Verschiedene-elektronische/dp/B08PP7H7KP/ref=asc_df_B08PP7H7KP/) to connect it to a power bank (see next chapter).|

For more details see [hardware list](https://github.com/martlemoree/netzwerkis/wiki/Hardware-list).

# Powerbank (decentral solution)

|Device|capacity|test result|
|--|--|--|
|tbd|tbd|tbd|

# Possible powerbanks

This chapter shows possible batteries for a power supply of all components.

# PoE Network

Instead of using standard grid power, it is possible to transfer the necessary power over the network (patch) cable. This is called PoE (Power over Ethernet) and a IEEE Standard ([Specificaton](https://www.ieee802.org/3/)).

It is possible to transfer up to 54 V with max. 71 watts ([source](https://de.wikipedia.org/wiki/Power_over_Ethernet#Leistungseinspeisung), access 20.09.2022). That is enough for our usecase.

## Pro and Cons

The benefit is that just one cable is necessary. That is cheaper and requires less effort in planning.

On the other hand, PoE networks have a smaller range (because of electric effects, see [Wikipedia](https://en.wikipedia.org/wiki/Power_over_Ethernet#Power_capacity_limits) (access 20.09.2022)). The cables can be between 3 and 5 times warmer than cables without PoE. The max. lengh is (just) 100 meters ([source](https://helpcenter.engeniustech.com/hc/en-us/articles/234752768-Is-there-a-length-limit-to-PoE-cable-runs-), access 20.09.2022).

## Requirements

* Cables with CAT Standard 5 or better. We recommend the industry standard CAT 7, because of the higher diameter (see [Wikipedia](https://de.wikipedia.org/wiki/Power_over_Ethernet#Herausforderungen), access 20.09.2022).
* PoE power source (injector or PoE switch). There are some solutions with battteries available. The most reliable solution is a power source of standard 230 V.
* PoE to USB adapter. Because our [hardware](https://github.com/martlemoree/netzwerkis/wiki/Hardware-list) works with USB power (5 V), we need a converter from PoE to USB. This devices cost about 10 to 15 €. We haven´t found a adapter that is certified for outdoor use.

## Final thoughts

If we want to use a cable based connection and the length is below 100 m, PoE is the best option.

# Alternative power sources

## Solar

## Wind

## kinetic Energy