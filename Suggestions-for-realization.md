This page sums up the discussed realization options. We focus on a 320 m prototype track and not the full ~ 9 km length. LINK TO MAP

# Uplink

We suggest to use a mobile network IoT-tariff. In best case with 5G. [More details](https://github.com/martlemoree/netzwerkis/wiki/Mobile-Network-tariffs)

Options with [public Wifi](https://github.com/martlemoree/netzwerkis/wiki/Alternative-Uplinks#public-wifi) or [LoRaWAN](https://github.com/martlemoree/netzwerkis/wiki/Alternative-Uplinks#lorawan) doesn´t fit the requirements.

# Connection between devices

For this decision the question about the power source is most important. If the Radbahn installs lights for the whole track, this power grid can be used to power the devices. In this case a [radio relay (wifi based) connection](https://github.com/martlemoree/netzwerkis/wiki/Network) is the best and cheapest option. The track hasn´t road bends.

## Solution without full-lenght power grid

If there is no power source for each device available, we suggest a patch cable based infrastructure. This has the benefit that only one cable is necessary for data and power supply.

LINK

# Power source

The most stable option is a grid power source. If this cannot be realized at all hardware locations, we suggest to use outdoor patch cables to transfer the power via PoE to the devices.

## Renewable energy

If there is no grid power access within the range (100 m) of a PoE cable possible, the use of a alternative power source is necessary. Because of aspects of costs, reliablitiy, vandalism protection and monument protection, we prefer the [solar based option](https://github.com/martlemoree/netzwerkis/wiki/Power-supply) with a high capacity battery.

# Open questions and next steps

* Is a power source for all devices on the test track available?
* How much data volume per month can be expected?
* Which mobile network provider offers the best availability on the desired position of the uplink?