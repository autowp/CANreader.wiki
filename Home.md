CANreader - приложение для взаимодействия с сетью CAN. Аналог CanHacker.
Для работы требуется CAN-адаптер.

Обмен данными происходит по протоколу lawicel/CanHacker.

# Поддерживаемые адаптеры

## 1. CanHacker

![](http://can.web-box.ru/_mod_files/ce_images/obschij.jpg)

[![](http://www.vscom.de/images/420_larger.jpg)](http://www.vscom.de/vscom-usb-can.html)

![](http://bmwtools.info/forum/uploads/monthly_07_2014/post-1623-0-57195500-1404411863.jpg)

Требуется USB-host, бывают версии с UART-интерфейсом. Highspeed CAN

Большой спектр похожих устройств.

[Оригинальное устройство: Схемы, прошивки и др.](http://www.mictronics.de/projects/usb-can-bus/)

## 2. ELM327 (запланировано)

![](http://www.pichoststone.com/pic/nikingstore/EA/EA00026/n5/0.jpg)

![](http://www.pichoststone.com/pic/nikingstore/EA/EA00025/n5/0.jpg)

Highspeed CAN

Требуется USB-host и [ELM327 USB](http://www.ebay.com/sch/i.html?&_nkw=ELM327+USB) 
или Bluetooth и [ELM327 Bluetooth](http://www.ebay.com/sch/i.html?&_nkw=ELM327+bluetooth)

## 3. [Arduino UNO / Genuino UNO](https://www.arduino.cc/en/Main/ArduinoBoardUno) + [Seeed studio CAN-shield](http://www.seeedstudio.com/wiki/CAN-BUS_Shield)

![](https://www.arduino.cc/en/uploads/Main/ArdGen_UNO.jpg)

![](http://www.seeedstudio.com/wiki/images/d/de/Can_bus_shield_all.jpg)

Highspeed CAN

Прошивка для Arduino [Arduino CAN hacker firmware](https://github.com/autowp/can-usb)

Возможно подключение по

1. USB (требуется USB-host)
2. Bluetooth (требуется Bluetooth и [HC-05 bluetooth receiver](http://www.ebay.com/sch/i.html?_nkw=HC-05%20bluetooth)) (запланировано)
3. Ethernet (требуется Ethernet и [ethernet shield W5100](http://www.ebay.com/sch/i.html?_nkw=arduino+uno+ethernet+shield+W5100)) (запланировано)

## 4. [Arduino Nano](https://www.arduino.cc/en/Main/ArduinoBoardNano) + наш CAN-shield (запланировано)

![](https://www.arduino.cc/en/uploads/Main/ArduinoNanoFront_3_sm.jpg)

[Highspeed CAN](/autowp/CANreader/wiki/CANreader-HS), [Fault Tolerant CAN](/autowp/CANreader/wiki/CANreader-FT)

Прошивка для Arduino [Arduino CAN hacker firmware](https://github.com/autowp/can-usb)

Возможно подключение по

1. USB (требуется USB-host)
2. Bluetooth (требуется Bluetooth и [HC-05 bluetooth receiver](http://www.ebay.com/sch/i.html?_nkw=HC-05%20bluetooth)) (запланировано)
3. Ethernet (требуется Ethernet и [arduino nano ethernet shield ENC28J60](http://www.ebay.com/sch/i.html?_nkw=arduino+nano+ENC28J60)) (запланировано)