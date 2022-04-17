# Настройка DHCP сервера isc-dhcp-server.

<pre>
option zabbix-server-ip code 224 = ip-address;
option zabix-host-name code 225 = string;
</pre>

<pre>
host anemometer {
      hardware ethernet 00:11:22:33:44:ea;
      fixed-address 192.168.1.25;
      option zabbix-server-ip 192.168.1.6;
      option zabix-host-name "Anemometr";
}
</pre>