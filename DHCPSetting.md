# Настройка DHCP сервера.

<pre>
option zabbix-server-ip code 224 = ip-address;
</pre>

<pre>
host anemometer {
      hardware ethernet 00:11:22:33:44:ea;
      fixed-address 192.168.1.25;
      option zabbix-server-ip 192.168.1.6;
}
</pre>