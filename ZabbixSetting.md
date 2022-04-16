# Настройка Zabbix сервера.

Элемент данных: "Zabbix trapper"<br>
Ключ: ALTIM_DIRECT -- напрвления ветра в градусах. От 0 до 359.<br>
Ключ: ALTIM_SPEED -- скорость ветра в м/с.<br>
Ключ: ALTIM_MAXSPEED -- максимальная скорость ветра в м/с.<br>
Ключ: ALTIM_TEMPERATURE -- Температура в градусах цельсия. Доступно при использовании TMP117 или BME280<br>
Ключ: ALTIM_PRESSURE -- Давление в мм Hg. Доступно при использовании BME280.<br>
Ключ: ALTIM_HUMIDITY -- Относительная влажность в %. Доступно при использовании BME280.<br>
Все значения -- float.<br>
У меня используется HOST -- Ed, вы можете настроить любой другой hostname. Этот параметер прописан в исходнике программы для stm32f103.<br>
IP адрес сервера zabbix [настраивается](https://github.com/Maniak003/Anemometer/wiki/DHCPSetting) в DHCP сервере.

[[https://github.com/Maniak003/Anemometer/blob/main/Documents/zabbix.png]]