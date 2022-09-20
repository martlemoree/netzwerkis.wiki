The following page compares different options to realize a mobile network connection in Germany.

# Requirements

First you have to decide if the project should use tariffs for private or business consumers. In Germany a personal identification for every private contract is mandatory. So remember that the contract partner must be adapted when there is a change of personnel in the project.

The latency of the connection depends on the network standard (see image below) and the used hardware. For our setup (see details [https://github.com/martlemoree/netzwerkis/wiki/Hardware-list](here)), we have measured a ping between 41 and 72 ms (4G/LTE).

## Latency of networks standards

![image](https://user-images.githubusercontent.com/26109315/190599853-e8e0314f-d590-4469-bae7-e623dd8f33e5.png)   
Source: https://www.5g-anbieter.info/speed/5g-ping.html (access 15.09.2022)

# General checklist for tariff selection criteria

Before you research for tariffs, we suggest that you answer the following questions:

* Will you use private or commercial tariffs?
* Which network provider offers best network quality in the region of usage?
* How much data usage can be expected?
* Are there requirements regarding the latency?
* When should it be possible to end the contract? After a month or some years?

# Conventional Tariffs

This category includes tariffs for use in normal smartphones. We can differ between smartphone tariffs (with telephone, SMS and data) and data tariffs (just data usage, intended for surfsticks and mobile routers).
 
For our use case we suggest data tariffs, because there you do not pay for an included SMS or telephone flatrate. You can decide between a monthly fee and a payment per usage. Furthermore there are contract and prepaid tariffs. Some tariffs limit the data usage after the included amount is used within a month.

If the monthly data usage is known, a contract based tariff is normally the cheapest option.

It is important that you select a tariff that allows machine-to-machine (M2M) communication. Some providers exclude this in the terms and conditions. 

## Find a conventional contract

There are a lot of websites that compare mobile tariffs. For example:

* https://www.prepaid-wiki.de/
* https://handytarife.check24.de/
* https://www.verivox.de/handytarife-vergleich/
* https://www.finanztip.de/handytarife/

You have to manually check the terms and conditions, because a filter criteria is normally not offered for the requirement of M2M communication.

# IoT-tariffs

All network providers in Germany offer special IoT-tariffs. You can also get IoT-tariffs from resellers. IoT-Tariffs allow M2M communication. They normally offer less data volume compared to conventional tariffs.

Most IoT-tariffs are available for business consumers. But some providers also offer tariffs for private use.

## Find an IoT contract

In the german IoT-Market comparison websites do not exist. Because of this, here is a selection of companies.

Resellers

* https://www.thingsmobile.com/de/
* https://www.iot-sim.tech/
* https://www.m2m-mobil.de/
* https://whereversim.de/
* https://www.fusion-iot.de/
* https://www.freenet-mobilfunk.de/lps/iot-sim-karte-smart-control/
* https://www.oliviawireless.de/
* https://1nce.com/
* https://www.emnify.com/de/m2m-iot-sim-karte

German Network providers

* https://iot.telefonica.de/
* https://iot.telekom.com/de/netze-tarife/iot-tarife
* https://www.vodafone.de/business/loesungen/internet-of-things/

# Realisation for Reallabor Radbahn Prototype
For our prototype we choose a _Lidl Connect_ 750MB pre-paid data tariff with a one month contract period.
In this chapter we want to give an insight on why we chose this tariff and which network we suggest for a longterm solution.

For our choice of network provider we used the checklist mentioned above.

1. **Will you use private or commercial tariffs?**
As we only worked on this project for a short period of time, we chose a private pre-paid tariff with a one month contract period.
For a professional and longtime solution though we would suggest a commercial IoT-tariff.

2. **Which network provider offers best network quality in the region of usage?**
To answer this question we checked the network quality in the area of the testing route of Reallabor Radbahn between the subway stations _Kottbusser Tor_ and _Görlitzer Bahnhof_. Since we did not trust the information on the providers own websites, we used an independent [comparison website](https://www.nperf.com/de/map/DE/2950159.Berlin/-/signal/) to check the network quality in this area.
In the following three illustrations you can see the network quality of _O2 Mobile_, _Telekom_ and _Vodafone Mobile_:
<img width="1202" alt="image" src="https://user-images.githubusercontent.com/77891007/191258416-e1236302-5c69-482d-ba5f-f9ed0e020632.png">
O2 Mobile (access 16.09.2022)

<img width="1202" alt="image" src="https://user-images.githubusercontent.com/77891007/191258561-844d46c4-7e54-41bc-a0a6-e700a6fb3147.png">
Telekom (access 16.09.2022)

<img width="1201" alt="image" src="https://user-images.githubusercontent.com/77891007/191258688-dbe66b57-3ffc-498a-875b-e1ca8f792db2.png">
Vodafone Mobile (access 16.09.2022)

As explained in the agenda the red color means 4G network. Our surfstick only provides up to 4G so in our case we could have chosen any of the providers listed above. If a 5G compatible hardware is used and 5G is asked for, in this example _Vodafone Mobile_ would be the best option.

3. **How much data usage can be expected?**
In our prototype case we do not need a lot of data volume so we decided to go for the cheapest version with 750MB per month.
Depending on how many sensors are connected to the network and how much data will be exchanged, you may consider a contract with more data volume.

4. **Are there requirements regarding the latency?**
For this project there should not be too much of latency since we don't want to show wrong information on the led-speed-lights. We want to have a quick network so that our led-speed-lights always show realtime information on how to fast one has to cycle to get the next green light.
As already mentioned our hardware does not support 5G, otherwise it would be a great option to prevent latency.

5. **When should it be possible to end the contract? After a month or some years?**
For our prototype we chose a short-term contract. But for a long-term solution an IoT-tariff with a longer contract period is a good and cheap choice.
