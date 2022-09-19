In general, we think that for our usecase a stable network with a low ping is more important than a high bandwith or uplink speed.

For our test we have used a [LIDL Connect Data S tariff](https://www.lidl.de/de/asset/other/2021-02-25_LIDL_Connect_Data_S.pdf) (suggestions [here](https://github.com/martlemoree/netzwerkis/wiki/Mobile-Network-tariffs-for-IoT-in-Germany)). The max. available speed is the following:

<img src="https://user-images.githubusercontent.com/26109315/191023221-f66937e6-e11e-4b7a-b855-2e6afca20aea.png" width="550">   

(Source: https://www.lidl.de/de/asset/other/2021-02-25_LIDL_Connect_Data_S.pdf, access 19.09.2022)

# Speedtest inhouse

To simulate a szenario with bad network access, we have checked the network speed inhouse at the [HTW campus Treskowallee](https://www.htw-berlin.de/campus/campus-treskowallee/).

<img src="https://user-images.githubusercontent.com/26109315/191024017-8bc68e88-e84d-45a6-964d-86d2a280be1b.png" width="450">   

We have made two checks at the same day (15.09.2022). The results show, that the speed is changing (maybe due to different usage of the cell).

# Speedtest at Radbahn

We have made four speed tests on 16.09.2022 at different locations and with different proximity to the router. We used a Motorola Edge Plus to do the speedtests with the google speedtest tool (servers in Hamburg). The phone has changed automatically between 2,4 and 5 Ghz wifi. We always had no objects between the router and the phone.

The first test at [Skalitzerstr. 28](https://www.openstreetmap.org/#map=19/52.4990955/13.4233561) shows that we get nearly the maximum possible speed and a good ping.

![image](https://user-images.githubusercontent.com/26109315/191028092-bfb75b10-5265-4d84-9283-fdeaca25af99.png)

~10 meters away we have still a good network speed:

<img src="https://user-images.githubusercontent.com/26109315/191029194-36196398-58b5-4cd6-ae58-7f4f7ab9cf4b.png" width="350">   

But in a distance of 40 m away from the router, we have experienced a weaker speed:

<img src="https://user-images.githubusercontent.com/26109315/191029627-0a71c389-82bd-49b3-bc6d-416b264e68e3.png" width="350">   

After 43 m, the wifi was very unstable and with bad connection speed:

![image](https://user-images.githubusercontent.com/26109315/191030087-31699454-b2b8-4403-bf6e-0f6f8b65aba3.png)

The phone disconnected automatically because the wifi was slower and unstable compared to the available LTE+ network.

To sum up, we have measured that the router sends in a range of ~35 m when nothing is between.

## Wifi networks in range

Below the train, we have measured a lot of other wifi networks:

![image](https://user-images.githubusercontent.com/26109315/191025193-8dcb5b63-b4d8-41dc-9786-759aa4c9b145.png)
![image](https://user-images.githubusercontent.com/26109315/191025243-81c91422-596c-436b-a4b6-2d74b17790d5.png)  
(Wifi signals [Mariannenstr./Skalitzerstr.](https://www.openstreetmap.org/search?whereami=1&query=52.49915%2C13.42240#map=19/52.49915/13.42240), measured on 16.09.2022)

But the think that is not a problem, because the networks don´t have a high signal strenght compared to the wifi of our router (our network is not visible on the screenshot). The 6 Ghz spectrum was nearly empty.