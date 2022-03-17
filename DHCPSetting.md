# Настройка DHCP сервера.

option zabbix-server-ip code 224 = ip-address;

host gate-reader001{
        hardware ethernet 00:AA:BB:CC:DE:0A;
        fixed-address 192.168.1.25;
        option zabbix-server-ip 10.1.14.113;
}
