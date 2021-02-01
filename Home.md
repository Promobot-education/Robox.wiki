# Общие сведения

Для работы с устройствами Promobot используются библиотеки на **Python** и **С**.

Протокол взаимодействия c устройствами - **MODBUS RTU**.

Библиотеки основаны на существующих решениях для работы с протоколом MODBUS:
* [minimalmodbus](https://github.com/pyhys/minimalmodbus) ( Python )
* [libmodbus](https://github.com/stephane/libmodbus)( C )

Интерфейс работы с устройствами на шине - **RS485**.

Для удобства и безопасности вся работа с устройствами Promobot осуществляется в **Docker** контейнере.

**Структура работы с устройствами Promobot:**

![device_image](https://github.com/Promobot-education/robox/blob/master/docs/res/Edu.png "Struct") 