# Zigbee датчик CO2/VOC V2.1

![RFS_CO2](https://github.com/DIYZi/RFS_CC2652_CO2/blob/main/images/RFS_CC2652_CO2.jpg)

После долгих экспериментов с разными устройствами для измерения и контроля СО2 и нескольких своих релизов я пришел к выводу, что есть ряд желаний/требований, которые хотели бы видеть почти все пользователи подобных устройств.

* использовать современный сенсор углекислого газа СО2 [***SCD40/41***](https://sensirion.com/products/catalog/SCD40), чтобы не требовалась постоянная калибровка
* наличие сенсора летучих органических веществ VOC [***SGP40***](https://sensirion.com/products/catalog/SGP40), это полезно особенно в детской комнате и после применения химических моющих средств
* для создания автоматизаций с отключением RGY led полезен сенсор освещенности
* нужна возможность подключения внешнего проводного сенсора 1Wire типа [***DS18B20***](https://cdn.sparkfun.com/datasheets/Sensors/Temp/DS18B20.pdf)
* как альтернатива сенсорам 1Wire реализовать подключение внешнего сенсора i2c типа [***SHT30/40***](https://sensirion.com/products/catalog/SHT40-BD1B)
* нужен встроенный USB порт для возможности менять/корректировать прошивку устройства через него
* иметь такую платформу для разных сенсоров, которая даст пользователю свободу принимать решение, какие именно использовать
* самое главное условие, это устройство должно стабильно работать без конвертеров/квирков и т.п. на основных платформах умного дома (Home Assistant/ZHA, Zigbee2mqtt, HOMEd, SLS и даже Yandex)    

Данный проект я сам использую в своем умном доме во всех спальнях. И на протяжении 2 лет он себя зарекомендовал только с положительной стороны. По мимолетному взгляду на датчик очень легко понять - требуется проветривать помещение или нет. 

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_CO2/blob/main/images/RFS_CC2652_CO2_RGY.jpg"/>
<br><br>
</div>

Вот так выглядит автоматическая сигнализация цветом о превышении установленных в прошивке [***PTVO***](https://ptvo.info/zigbee-configurable-firmware-features/) пределов показаний сенсоров.

## Что у нас в итоге поместилось на новой плате.

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_CO2/blob/main/images/RFS_CC2652_CO2_PCB.jpg"/>
<br><br>
</div>

**Описание элементов платы датчика:**
1. разъем питания и программирования USB Type-C
2. 5х контактный разъем для подключения внешних проводных сенсоров 1Wire/I2C
3. разъем для подключения платы сенсора CO2 [***SCD40/41***](https://sensirion.com/products/catalog/SCD40)
4. площадка под плату сенсора CO2 SCD40/41
5. 4х контактный разъем программирования Zigbee модуля с помощью программатора cJTAG
6. JOIN системная кнопка - инициализация спаривания или принудительный репорт
7. SBL системная кнопка - инициализация режима загрузчика прошивки
8. RST системная кнопка - перезагрузка/переподключение Zigbee модуля
9. зеленый, желтый, красный led индикаторы - для для сигнализации максимального значения выбранного сенсора
10. синий led - для для сигнализации подключения и ошибки Zigbee сети
11. цифровой сенсор освещенности [***BH1750***](https://www.lcsc.com/datasheet/lcsc_datasheet_1811081611_ROHM-Semicon-BH1750FVI-TR_C78960.pdf)
12. цифровой  сенсор летучих органических веществ VOC [***SGP40***](https://sensirion.com/products/catalog/SGP40)
13. цифровой сенсор температуры и влажности [***SHTC3***](https://sensirion.com/products/catalog/SHTC3), он нужен обязательно для вычислений [***SGP40***](https://sensirion.com/products/catalog/SGP40)

Если требуется подключить внешний проводной сенсор, например [***DS18B20***](https://cdn.sparkfun.com/datasheets/Sensors/Temp/DS18B20.pdf), в корпусе предусмотрены отверстия под кабель, а на плате предусмотрен 5х контактный разъем.

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_CO2/blob/main/images/RFS_CC2652_CO2_ds18b20.jpg"/>
<br><br>
</div>

Я сделал две версии корпуса, они отличаются друг от друга только толщиной. Тот который больше предназначен для платы с установленным 5х контактным разъёмом для внешних сенсоров.

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_CO2/blob/main/images/RFS_CC2652_CO2_case_B_S.jpg"/>
<br><br>
</div>

## Питание и подключение датчика к системам умного дома.

> [!WARNING]
> Сначала отключить питание датчика, потом разрешено подключение внешних сенсоров i2c или 1Wire!
---
**Устройство рассчитано на питание через USB Type-C напряжением 5 вольт и ток потребления составляет не более 0.6А!** 
* Не 9-20 вольт, а именно 5 вольт!
* подойдет любая стандартная зарядка для телефона с выходом 5 вольт и током до 2 ампер
* пожалуйста, не используйте ново-модные скоростные автоматические зарядки
* при необходимости на плате предусмотрены 2 контакта под пайку для внешнего питания от 5 вольт

**Перед спариванием устройства:**
1. расположите датчик температуры как можно ближе к координатору
2. включите режим сопряжение (join) на координаторе
3. подключите кабель питания к разъёму USB Type-C

**Для инициализации режима спаривания устройства требуется сделать следующее:**
* подайте питание и если устройство само сразу не начало интервью, то зажмите кнопку JOIN на 10+ секунд, как только интервью закончится перестанет моргать синий индикатор.

***Если устройство не передает информацию или в last seen Вы видите что оно долго не откликается, произведите повторное спаривание.***

**Датчик полностью поддерживается в:** 

* [***ZIGBEE2MQTT***](https://www.zigbee2mqtt.io/devices/ptvo.switch.html)(стандартный конвертер PTVO)
* [***ZHA***](https://www.home-assistant.io/integrations/zha/)(стандартные кластеры)
* [***HOMEd***](https://wiki.homed.dev/page/HOMEd)
* [***SLS HUB***](https://slsys.io/ru/action/supported_devices?device=228) (228 конвертер PTVO)
* [***Yandex Zigbee HUB***](https://alice.yandex.ru/smart-home/hub)(поддерживается только температура и влажность)

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_CO2/blob/main/images/RFS_CC2652_CO2_Z2M1.jpg"/>
<br>
<img src="https://github.com/DIYZi/RFS_CC2652_CO2/blob/main/images/RFS_CC2652_CO2_Z2M2.jpg"/>
<br>
<img src="https://github.com/DIYZi/RFS_CC2652_CO2/blob/main/images/RFS_CC2652_CO2_HOMED_ZHA.jpg"/>
<br>
<img src="https://github.com/DIYZi/RFS_CC2652_CO2/blob/main/images/RFS_CC2652_CO2_SLS.jpg"/>
<br>
</div>

## PREMIUM Прошивка для данного датчика, как собрать ее и прошить.

Прошивка для данного датчика собрана в конфигураторе [***PTVO***](https://ptvo.info/zigbee-configurable-firmware-features/), а актуальный релиз программы PTVO тут [***LaRFS_CC2652_CO2 download***](https://ptvo.info/download/ptvo-firmware-laRFS_CC2652_CO2.zip)

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_CO2/blob/main/images/RFS_CC2652_CO2_PTVO1.jpg"/>
<br>
<img src="https://github.com/DIYZi/RFS_CC2652_CO2/blob/main/images/RFS_CC2652_CO2_PTVO2.jpg"/>
<br><br>
</div>

***ВНИМАНИЕ!*** не забудьте при сборке новой прошивки проверить, что включен SBL, и активировать его на пин **P15**, иначе прошивка через USB не будет больше доступна! и исправить это можно будет только с помощью специального программатора.

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_CO2/blob/main/images/RFS_CC2652_CO2_PTVO3.jpg"/>
<br><br>
</div>

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/RFS_CC2652_CO2/tree/main/files/FW_CO2_080925.rar) <sup>**- здесь можно скачать прошивку и конфиг файл для PTVO**</sup>

> [!WARNING]
> Внимание: так как прошивка Premium версия, прошивать именно этот файл в устройство бесполезно - РАБОТАТЬ НЕ БУДЕТ!

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_CO2/blob/main/images/RFS_CC2652_CO2_PTVO4.jpg"/>
<br>
</div>

И вот тут надо начать рассказывать, что такое PREMIUM и зачем он нужен в этом датчике. 

Конфигуратор прошивок PTVO условно бесплатный, но при использовании расширенного функционала и сенсоров, которые доступны только в PREMIUM, придется покупать эти возможности. Как это сделать и что именно дает [***PTVO PREMIUM***](https://ptvo.info/zigbee-configurable-firmware-features/premium/) описано на сайте разработчика. В моем проекте через премиум стали доступны 16 каналов для выходов и датчик VOC SGP40. Но если не использовать логику управления LED индикаторами и не подключать SGP40, то PREMIUM не нужен.

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_CO2/blob/main/images/RFS_CC2652_CO2_PTVO_RGY.jpg"/>
<br>
</div>

А вот так в прошивке PTVO устроена логика управления LED индикацией и указаны пределы, ниже 999ppm , от 1000 до 1499ppm и от 1500ppm и выше. Первая группа это GPIO включения самих LED индикаторов G/Y/R, вторая группа это виртуальные групповые переключатели с логическим управлением и каждый управляет отдельным LED.

Если вам хочется/потребуется создать свое именное устройство, то PTVO позволяет это сделать. Но при этом потребуется сделать внешний конвертер для вашей системы умного дома. 

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_CO2/blob/main/images/RFS_CC2652_CO2_PTVO_CONV.jpg"/>
<br>
</div>

Первый способ прошивки через встроенный USB-UART CH340 [***драйвер тут***](https://www.wch-ic.com/downloads/CH341SER_EXE.html), с помощью программы [***GW Multi tool***](https://github.com/xyzroe/ZigStarGW-MT/releases).<br>
Второй способ прошивки через DEBUG JTAG контакты на плате.<br>
Как прошивать с помощью программатора [***J-link V9-V11***](https://aliexpress.ru/item/1005004471916630.html) описано в статье на сайте проекта [***МОДКАМ***](https://modkam.ru/2019/08/08/proshivaem-ss2538-s-pomoshhju-j-link/).<br>
</div>

Для заливки своей прошивки в реле через USB требуется:

1. отключить устройство от сетевого питания! (обязательно)
2. зажать и не отпуская кнопку SBL подключить к USB, и далее залить прошивку с помощью программы [***GW Multi tool***](https://github.com/xyzroe/ZigStarGW-MT/releases)

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_CO2/blob/main/images/RFS_CC2652_CO2_ZGW.jpg"/>
<br>
после удачной прошивки Вы увидите вот такой результат
<br><br>
</div>

## Незаданные вопросы и ответы на них

1. можно ли подключить другие 1Wire сенсоры?
 - да можно из списка поддерживаемых в конфигураторе [***PTVO***](https://ptvo.info/zigbee-configurable-firmware-features/)
2. можно ли подключать сенсоры I2C и какие?
 - да можно из списка поддерживаемых в конфигураторе [***PTVO***](https://ptvo.info/zigbee-configurable-firmware-features/), но для этого понадобится использовать по 2 выхода на каждый отдельный сенсор
3. сколько максимально можно подключить сенсоров?
 - ограничение максимальное при использовании [***PTVO PREMIUM***](https://ptvo.info/zigbee-configurable-firmware-features/premium/) версии прошивки 16 каналов входов или выходов
4. куда подсоединять внешние сенсоры?
    1. 1WIRE
    2. GND
    3. VCC 3,3v
    4. SCL  i2c
    5. SDA  i2c

<div align="center">
<img src="https://github.com/DIYZi/RFS_CC2652_CO2/blob/main/images/RFS_CC2652_CO2_i2c&1W.jpg"/>
<br>
</div>

## Видео гайд про этот датчик, а также вся документация

[![RFS_DS8x](https://img.shields.io/badge/YouTube-4A4A4A?logo=YouTube&logoColor=FF0000&labelColor=white&color=4A4A4A)](https://www.youtube.com/watch?v=uWZnalHkBwo)  <sup>**- подробное видео о моем предыдущем релизе датчика CO2 от известного блогера Павла**</sup>

[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=GitHub&logoColor=black&labelColor=white)](https://github.com/DIYZi/RFS_CC2652_CO2/tree/main/files) <sup>**- Gerber/BOM/схема/Firmware/3D-case для всех кто желает самостоятельно изготовить этот датчик**</sup>

[![EasyEDA](https://img.shields.io/badge/EasyEDA-white?logo=EasyEDA&logoColor=white&labelColor=1765F6)](https://oshwlab.com/novgorod73/rfs_cc2652_co2) <sup>**- полный открытый проект на EasyEDA**</sup>

## Где можно обсудить и купить Zigbee DIY устройства

[![DIY&Zi](https://img.shields.io/badge/Telegram-2CA5E0?logo=Telegram&logoColor=2CA5E0&labelColor=white&color=2CA5E0)](https://t.me/Novgorod_DIYZi) <sup>**- Купить сделанные мной DIY Zigbee устройства**</sup>

[![ZigБазар](https://img.shields.io/badge/Zigбазар-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/zigbazar) <sup>**- Купить другие DIY Zigbee устройства**</sup>

[![ZigБазарим](https://img.shields.io/badge/Болталка-FF0000?logo=zigbee&logoColor=FF0000&labelColor=white&color=FF0000)](https://t.me/ZigBazarim) <sup>**- Обсудить любые DIY Zigbee устройства**</sup>

[**Вернуться в начало**](https://github.com/DIYZi/RFS_CC2652_CO2/wiki)

> [!NOTE]
> Большая просьба, если Вы увидели ошибку или неточность в этом описании, сообщите [***мне***](https://t.me/Novgorod_DIYZi) о ней!