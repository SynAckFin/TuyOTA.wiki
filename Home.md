[Identifying the type of Tuya Wi-Fi Module](http://en.hysiry.com/products.aspx?TypeId=10)

[Tuya Data Sheets](https://developer.tuya.com/en/docs/iot/wifie1smodule?id=K9605thnvg3e7) - _original dead link https://docs.tuya.com/en/hardware/WiFi-module/wifi-e1s-module.html_

# Known Working Configurations

| Device | Reported By |
|-------|----------|
|[SP-201](https://www.amazon.com/gp/product/B07L63S731) Orange Tech 2 in 1 Smart Energy Monitoring Socket Wifi Mini Outlet<BR> Use new feature 'template' in Sonoff-Tasmota-6.4.1.16 - Using device web GUI, on console enter<BR>`otaurl http://thehackbox.org/tasmota/sonoff.bin` <BR> `upgrade 1` <BR> after restart enter <BR>`template {"NAME":"SP201","GPIO":[56,0,0,131,17,134,0,0,21,18,132,22,0],"FLAG":0,"BASE":18}` <BR> from configuration-module select `SP201(0)` - Done! | balvant813 | 
| [Hyleton-311 / XP61065](https://www.amazon.com/dp/B078NC4F4D) <br>- set as Hilton-313 in tasmota | AndyRph |
| [Teckin SP23](https://www.amazon.co.uk/TECKIN-Outlet-Wireless-Control-Required/dp/B07CVJYV3G) <br>- set as BlitzWolf SHP2 config in Tasmota | Aterfax |
| [Teckin SP22 v1.4](https://www.amazon.de/gp/product/B07CDCYLQ6)<br> - set as Module (Teckin (52) in Tasmota config after update | Servidge |
| [Teckin SP10](https://www.amazon.com/Compatible-Assistant-TECKIN-Function-Required/dp/B07FQJ8KC4)<br>[Configuration](https://user-images.githubusercontent.com/46800436/51421268-feb06580-1b69-11e9-9623-a1e854b2b388.png) | axiom00 |
| [OUKITEL X6P](https://www.amazon.com/OUKITEL-X6P-Control-Required-Listed-4/dp/B07JK5MJBK)<br>- same configuration as Tecking SP10 | amitubale |
| [Gosund WP3](https://www.amazon.com/Assistant-Required-Enabled-Control-Gosund/dp/B072ZX8RTZ) US Round Socket - identical to [TanTan WP3](https://amazon.com/gp/product/B079KYVRN8/)<br>- Script worked on 1 of 2<br><br>- Script worked on all four of mine. I just had to repeat executing the script over and over until it succeeded. [This may now be corrected](https://github.com/SynAckFin/TuyOTA/issues/2#issuecomment-455770030).<br>[Template](https://blakadder.github.io/templates/gosund_wp3.html) |dhami220<br><br>meingraham<br><br>|
| [TanTan WP3](https://amazon.com/gp/product/B079KYVRN8/) US Round Socket<br>Plugs come with a variety of `FlashChipId`s, and may be wired differently. The following configuration is listed by FlashChipId. Blue LED indicates off, red indicates on.<br>- `144051`: `GPIO4=Button1`, `GPIO12=Led1i`, `GPIO13=Led2`, `GPIO14=Relay1`<br>- `1440a1`: `GPIO0=Led2i`, `GPIO2=Led1`, `GPIO13=Button1`, `GPIO15=Relay1` | byxorna |
| [TanTan US Double Outlet](https://www.amazon.com/gp/product/B07CPT91M9)<br>- LEDs aren't quite right (everything else works as expected) <br>- see [here](tantandouble.md) for sonoff_template.h<br>`1440a1`: `GPIO0=Led1i` `GPIO2=Led2i` `GPIO4=Relay1` `GPIO13=Button1` `GPIO15=Relay2` `GPIO16=Button2` | loph917 |
[iClever IC-BS06](https://amazon.com/gp/product/B078TW292H/) "Smart Outdoor Outlet"<br>- GPIO4 blue LEDi, 5 green, 12 relay1, 14 relay2, 13 button| sylvandb |
| [ZooZee Outlet](https://www.amazon.com/gp/product/B07J2LR5KN)<br>- set as Teckin US in tasmota | loph917 |
| [ZooZee Smart Plug (round)](https://www.amazon.com/Compatible-Assistant-ZOOZEE-Function-Required/dp/B07J2MQHFH)<br>- set as Teckin US (no reporting) | bkpsu |
| [Teckin Outlet](https://www.amazon.com/gp/product/B079Q5W22B)<br>- set as Teckin US in tasmota | loph917 |
| [CE Wifi Plug - Costco](https://github.com/arendst/Sonoff-Tasmota/wiki/CE-Smart-Home---LA-WF3-Wifi-Plug-(TYWE2S)) | Zebble |
| [CE Dimmer - Costco](https://github.com/arendst/Sonoff-Tasmota/wiki/Tuya-Dimmer) | Zebble |
| [Feit WiFi Bulb - Costco](https://fccid.io/SYW-A19RGBWAGT1/Internal-Photos/Internal-Photos-4018527)<br> Fully supported by tasmota [Template](https://blakadder.github.io/templates/feit-a19.html) <br>- Requires full build <br> | kiram9 |
| [Esicoo Round Plug](https://www.amazon.com/gp/product/B07DYMS1L3)<br>- GPIO1 - Switch1, GPIO13 - Led1i, GPIO14 - Relay1<br> | digiblur |
| [eMylo Smart Switch](https://www.amazon.com/dp/B07FPCJ1L4/ref=twister_B07GZFLJR6?_encoding=UTF8&psc=1) | damondins |
| [Merkury Wifi Bulb - Walmart](https://www.walmart.com/search/?query=Merkury)<br>- Not fully supported by Tasmota yet.<br>- Must Set module to Magic Home (34). White and Dim Only No RGB | damondins |
|[ZEOOTA Wifi Smart Power Strip 4 EU outlets with 4 USB ports (TYWE2S)](https://es.aliexpress.com/item/Wifi-de-potencia-inteligente-de-4-EU-de-enchufe-con-USB-4-de-carga-de-puerto/32864686078.html)<br>[Module Configuration](https://groups.google.com/group/sonoffusers/attach/15acafab934de8/Zeoota%20Sonoff%20config.png?part=0.1&view=1)|DAVIZINH0|
| [Lonsonho Smart Plug](https://es.aliexpress.com/item/Lonsonho-Smart-Plug-Wifi-Smart-Socket-Monitor-de-alimentaci-n-EU-Francia-US-AU-UK-Corea/32901221191.html) | Flipsoo |
| [Avatar Control AWP07L](https://www.amazon.de/gp/product/B07D73S72W)<br>- after Update LED & Button not working, webfrontend OK, <br>- OTA Update to 6.1.4 OK, set as Module Generic in Tasmota config, D3=57, D4=56, D7=17, D8=21, other=00 <br>- Button & LED OK, at the moment no power meter  <br> or as Tasmota profile #45 (Blitzwolf SHP) with power meter | Servidge |
| [Amysen YX-WS01](https://www.amazon.com/gp/product/B078K432TK) smart plug<br>- Flashed following the script, set Module Type Generic<br>- GPIO1 = Button1, GPIO12 = Led2i, GPIO13 = Led1i, GPIO14 = Relay1 | prndlrm |
# Failures

| Device | Reported By |Tuya FW Version|ESP Module|
|-------|----------|----------|----------|
| Bestek MRJ1011 (brick)| thecrazymonkey|
|[SM-PW702 Single Outlet (brick)](https://amazon.com/gp/product/B071CJNRHR)| eWill2 |1.0.6|tywe3s
|[AWP04L Single Outlet(brick)](https://amazon.com/gp/product/B0786KDZNX)| eWill2 |1.0.5|[ESP8266-S3](http://en.hysiry.com/prod_view.aspx?TypeId=10&Id=169&FId=t3:10:3)
|[XS-SSA06 RGB](https://amazon.com/gp/product/B07HH29XNS/) "Round Mini Socket" (brick)| sylvandb| wifi/mcu 1.0.2|
|[TikLok RGBWW Bulb](https://tinyurl.com/ybnf539v) (wont flash)| willngton |1.3.1|

