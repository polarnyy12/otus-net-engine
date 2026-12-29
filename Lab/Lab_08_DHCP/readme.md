# Настройка DHCPv4.
## Топология:

![](topology.png)



## Таблица адресации.

| Устройство   | Интерфейс            | IPv6-адрес                           |
|-------------:|:---------------------|-------------------------------------:|
| R1           | G0/0                 | 2001:db8:acad:2::1/64                | 
|              |                      | fe80::1                              | 
|              | G0/1                 | 2001:db8:acad:1::1/64                | 
|              |                      | fe80::1               	    		     | 
| R2           | G0/0                 | 2001:db8:acad:2::2/64   	     		 | 
|              |                      | fe80::2                 		   	 | 
|              | G0/1                 | 2001:db8:acad:3::1/64  				 | 
|              |                      | fe80::1                				 | 
| PC-A         | NIC                  | DHCP                   				 | 
| PC-B         | NIC                  | DHCP                  			     | 


##  	Задачи:

   1. [Создание сети и настройка основных параметров устройства;](readme.md#создание-сети-и-настройка-основных-параметров-устройства)
   2. [Проверка назначения адреса SLAAC от R1;](readme.md#Проверка-назначения-адреса-SLAAC-от-R1)
   3. [Настройка и проверка сервера DHCPv6 без сохранения на R1;](readme.md#Настройка-и-проверка-сервера-DHCPv6-без-сохранения-на-R1)
   4. [Настройка и проверка состояния DHCPv6 сервера на R1;](readme.md#Настройка-и-проверка-состояния-DHCPv6-сервера-на-R1)
   5. [Настройка и проверка DHCPv6 Relay на R2;](readme.md#Настройка-и-проверка-DHCPv6-Relay-на-R2)


###  Создание сети и настройка основных параметров устройства
#### S1

~~~
Switch>
Switch>en
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#no ip d
Switch(config)#no ip do
Switch(config)#no ip domain-n
Switch(config)#host S1
S1(config)#en sec class
S1(config)#li con 0
% Ambiguous command:  "li con 0"
S1(config)#lin con 0
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#logg s
S1(config-line)#
S1(config-line)#
S1(config-line)#pass cisco
S1(config-line)#
S1(config-line)#
S1(config-line)#logi
S1(config-line)#
S1(config-line)#lin v 0 4
S1(config-line)#
S1(config-line)#
S1(config-line)#pass cisco
S1(config-line)#
S1(config-line)#log
% Ambiguous command:  "log"
S1(config-line)#logi
S1(config-line)#
S1(config-line)#
S1(config-line)#exit
S1(config)#serv pas
S1(config)#banner motd # WARNING: Unauthorized access is prohibited! #
S2(config)#int r e0/0-1
S2(config-if-range)#shut
S2(config-if-range)#end
S1#
S1#
S1#
S1#
*Dec 28 16:08:30.239: %SYS-5-CONFIG_I: Configured from console by console
S1#cop ru st
Destination filename [startup-config]? 
Building configuration...
Compressed configuration from 873 bytes to 634 bytes[OK]
S1#
~~~

#### R1
~~~
Router>
Router>
Router>en
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#
Router(config)#
Router(config)#host R1
R1(config)#no ip d
R1(config)#no ip do
R1(config)#no ip domain-n
R1(config)#no ip domain-name 
R1(config)#en sec class
R1(config)#lin con 0
R1(config-line)#logg s
R1(config-line)#logg synchronous 
R1(config-line)#
R1(config-line)#
R1(config-line)#pass cisco
R1(config-line)#
R1(config-line)#
R1(config-line)#logi
R1(config-line)#lin v 0 4
R1(config-line)#pass cisco
R1(config-line)#
R1(config-line)#
R1(config-line)#
R1(config-line)#logi
R1(config-line)#
R1(config-line)#exit
R1(config)#
R1(config)#ser pass
R1(config)#ser password-encryption 
R1(config)#banner motd # WARNING: Unauthorized access is prohibited! #
R1(config)#ipv
R1(config)#ipv6 u
R1(config)#ipv6 unicast-routing 
R1(config)#int r e0/2-3
R1(config-if-range)#shut
R1(config-if-range)#end
R1#cop r 
*Dec 28 16:01:51.611: %SYS-5-CONFIG_I: Configured from console by console
R1#cop r st
Destination filename [startup-config]? 
Building configuration...
[OK]
R1#
~~~


### Настройка интерфейсов и маршрутизации для обоих маршрутизаторов

#### R1
~~~
WARNING: Unauthorized access is prohibited! 

User Access Verification

Password: 
Password: 
R1>en
Password: 
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#
R1(config)#
R1(config)#int e0/0
R1(config-if)#ipv
R1(config-if)#ipv6 ad
R1(config-if)#ipv6 address 2001:db8:acad:2::1/64
R1(config-if)#
R1(config-if)#
R1(config-if)#ipv6 address fe80::1 l            
R1(config-if)#ipv6 address fe80::1 l
R1(config-if)#int e0/1                          
R1(config-if)#ipv6 address 2001:db8:acad:1::1/64
R1(config-if)#ipv6 address fe80::1 l            
R1(config-if)#end
R1#cop r
*Dec 28 16:20:38.407: %SYS-5-CONFIG_I: Configured from console by console
R1#cop ru st
Destination filename [startup-config]? 
Building configuration...
[OK]
R1#
~~~
#### R2
~~~
WARNING: Unauthorized access is prohibited! 

User Access Verification

Password: 
R2>en
Password: 
R2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R2(config)#int e0/0
R2(config-if)#ipv add 2001:db8:acad:2::2/64
R2(config-if)#ipv add fe80::2              
% Incomplete command.

R2(config-if)#ipv add fe80::2 l
R2(config-if)#int e0/1                     
R2(config-if)#ipv add 2001:db8:acad:3::1/64
R2(config-if)#ipv add fe80::1 l            
R2(config-if)#
R2(config-if)#
R2(config-if)#end
R2#
R2#
R2#cop 
*Dec 28 16:22:38.277: %SYS-5-CONFIG_I: Configured from console by console
R2#cop ru st
Destination filename [startup-config]? 
Building configuration...
[OK]
R2#
~~~
### Проверка пинг
#### R2	
~~~
R2#ping 2001:db8:acad:2::1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:DB8:ACAD:2::1, timeout is 2 seconds:

% No valid route for destination
Success rate is 0 percent (0/1)
R2#ping 2001:db8:acad:2::1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:DB8:ACAD:2::1, timeout is 2 seconds:

% No valid route for destination
Success rate is 0 percent (0/1)
R2#ping 2001:db8:acad:2::2
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:DB8:ACAD:2::2, timeout is 2 seconds:

% No valid route for destination
Success rate is 0 percent (0/1)
R2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R2(config)#ipv6 u
R2(config)#ipv6 unicast-routing 
R2(config)#ipv6 ?               
  access-list        Configure access lists
  cef                Cisco Express Forwarding for IPv6
  cga                Configure IPv6 certified generated address
  dhcp               Configure IPv6 DHCP
  dhcp-relay         Configure IPv6 DHCP relay agent
  flowset            Set flow label random for originated packets
  general-prefix     Configure a general IPv6 prefix
  hop-limit          Configure hop count limit
  icmp               Configure ICMP parameters
  inspect            Context-based Access Control Engine
  local              Specify local options
  mfib               Multicast Forwarding
  mld                Global mld commands
  mobile             Mobile IPv6
  mobile             Mobile IPv6
  multicast          Configure multicast related commands
  multicast-routing  Enable IPv6 multicast
  mux                IP multiplex configuration commands
  nat                NAT-PT Configuration commands
  nd                 Configure IPv6 ND
  neighbor           Neighbor
  ospf               OSPF
  pim                Configure Protocol Independent Multicast
  port-map           Port to application mapping (PAM) configuration commands
  prefix-list        Build a prefix list
  radius             RADIUS configuration commands
  rip                Configure ipv6 RIP settings
  route              Configure static routes
  router             Enable an IPV6 routing process
  rsvp               Configure static RSVP information
  source-route       Process packets with source routing header options
  spd                Selective Packet Discard (SPD)
  tacacs             TACACS configuration commands
  traffic            Configure traffic parameters
  unicast-routing    Enable unicast routing
  wccp               Web-Cache Coordination Protocol IPv6 Commands

R2(config)#int r e0/0-1
R2(config-if-range)#so shut
                       ^
% Invalid input detected at '^' marker.

R2(config-if-range)#~nso shut
                    ^
% Invalid input detected at '^' marker.

R2(config-if-range)#no shut  
R2(config-if-range)#end
R2#
R2#
*Dec 28 16:25:36.842: %LINK-3-UPDOWN: Interface Ethernet0/0, changed state to up
*Dec 28 16:25:36.842: %LINK-3-UPDOWN: Interface Ethernet0/1, changed state to up
R2#
*Dec 28 16:25:36.843: %SYS-5-CONFIG_I: Configured from console by console
*Dec 28 16:25:37.846: %LINEPROTO-5-UPDOWN: Line protocol on Interface Ethernet0/0, changed state to up
*Dec 28 16:25:37.846: %LINEPROTO-5-UPDOWN: Line protocol on Interface Ethernet0/1, changed state to up
R2#ping 2001:db8:acad:2::2
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 2001:DB8:ACAD:2::2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 4/4/4 ms
~~~

### Проверка назначения адреса SLAAC от R1

![](PC-A.png)

### Настройка и проверка сервера DHCPv6 без сохранения на R1
![](PC-A-1.png)
#### Настройте R1 для предоставления DHCPv6 без состояния для PC-A
~~~
1(config)#
R1(config)#ipv dh
R1(config)#ipv dhcp poo R1-STATELESS
R1(config-dhcpv6)#dns
R1(config-dhcpv6)#dns-server 2001:db8:acad::254
R1(config-dhcpv6)#dom
R1(config-dhcpv6)#domain-name STATELESS.com
R1(config-dhcpv6)#int e0/1
R1(config-if)#opv nd ot
R1(config-if)#opv nd ot?
% Unrecognized command
R1(config-if)#ipv nd o 
R1(config-if)#ipv nd other-config-flag 
R1(config-if)#ipv dh
R1(config-if)#ipv dhcp se
R1(config-if)#ipv dhcp server R1-STATELESS
R1(config-if)#end
R1#
R1#c
*Dec 28 16:36:00.995: %SYS-5-CONFIG_I: Configured from console by console
R1#cop ru st
Destination filename [startup-config]? 
Building configuration...
[OK]
~~~


### Настройка и проверка состояния DHCPv6 сервера на R1

#### R1
~~~
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#
R1(config)#
R1(config)#
R1(config)#
R1(config)#ipv dh poo R2-STATEFUL
R1(config-dhcpv6)#add
R1(config-dhcpv6)#address pr
R1(config-dhcpv6)#address prefix 2001:db8:acad:3:aaa::/80
R1(config-dhcpv6)#dns 
R1(config-dhcpv6)#dns-server 2001:db8:acad::254
R1(config-dhcpv6)#dom
R1(config-dhcpv6)#domain-name STATEFUL.com
R1(config-dhcpv6)#int e0/0
R1(config-if)#ipv dh
R1(config-if)#ipv dhcp ser
R1(config-if)#ipv dhcp server R2-STATEFUL
R1(config-if)#end
R1#
*Dec 28 17:06:38.378: %SYS-5-CONFIG_I: Configured from console by console
R1#cop ru st
Destination filename [startup-config]? 
Building configuration...
[OK]
~~~

### Настройка и проверка DHCPv6 Relay на R2

![](PC-B.png)

#### Настройте R2 в качестве агента DHCP-ретрансляции для локальной сети на G0/1.
#### R2
~~~
R2#
R2#
R2#
R2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R2(config)#
R2(config)#
R2(config)#
R2(config)#
R2(config)#
R2(config)#int e0/1
R2(config-if)#ipv nd mana
R2(config-if)#ipv nd managed-config-flag 
R2(config-if)#ipv dh
R2(config-if)#ipv dhcp re
R2(config-if)#ipv dhcp relay de
R2(config-if)#ipv dhcp relay destination 2001:db8:acad:2::1 e0/0
R2(config-if)#end
*Dec 28 19:33:32.434: %SYS-5-CONFIG_I: Configured from console by console
R2#cop ru st
Destination filename [startup-config]? 
Building configuration...
[OK]
R2#

~~~
### Попытка получить адрес IPv6 из DHCPv6 на PC-B
![](PC-B-1.png)   

