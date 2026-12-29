# Настройка DHCPv4.
## Топология:

![](topology.png)



## Таблица адресации.

| Устройство   | Интерфейс   | IP-адрес              | Маска подсети         | Шлюз по умолчанию |
|-------------:|:------------|----------------------:|----------------------:|------------------:|
| R1           | e0/0        | 10.0.0.1              | 255.255.255.252       |                   | 
|              | e0/1        |                       |                       |                   | 
|              | e0/1.100    | 10.0.100.1            | 255.255.255.192       |                   | 
|              | e0/1.200    | 10.0.200.1            | 255.255.255.224       |                   | 
|              | e0/1.1000   |                       |                       |                   |
| R2           | e0/0        | 10.0.0.2              | 255.255.255.252       |                   | 
|              | e0/1        | 10.0.1.1              | 255.255.255.240       |                   |
| S1           | VLAN 200    | 10.0.200.2            | 255.255.255.224       | 10.0.200.1        |
| S2           | VLAN 1      |                       |                       |                   |
| PC-A         | NIC         | DHCP                  | DHCP                  | DHCP              | 
| PC-B         | NIC         | DHCP                  | DHCP                  | DHCP              |

## Таблица VLAN.

| VLAN         | Имя                  | Назначенный интерфейс    |
|-------------:|:---------------------|-------------------------:|
| 1            | Нет                  | S2: e0/2                 |
| 100          | Клиенты              | S1: e0/3                 |
| 200          | Управление           | S1: VLAN 200             |
| 999          | Parking_Lot          | S1: e0/1-2               |
| 1000         | Собственная          |                          |

##  	Задачи:

   1. [Создание сети и настройка основных параметров устройства;](readme.md#создание-сети-и-настройка-основных-параметров-устройства)
   2. [Настройка и проверка двух серверов DHCPv4 на R1;](readme.md#ПНастройка-и-проверка-двух-серверов-DHCPv4-на-R1)
   3. [Настройка и проверка DHCP-ретрансляции на R2;](readme.md#Настройка-и-проверка-DHCP-ретрансляции-на-R2)


###  Создание сети и настройка основных параметров устройства
#### Произведите базовую настройку маршрутизаторов
##### R1
~~~
Router>
Router>en
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#no ip dom
Router(config)#no ip domain-l
Router(config)#no ip domain-lok
Router(config)#no ip domain-loc
Router(config)#no ip domain-lo?
domain-lookup  

Router(config)#no ip domain-loo
Router(config)#no ip domain-lookup 
Router(config)#host R1
R1(config)#en sec class
R1(config)#lin con 0
R1(config-line)#
R1(config-line)#
R1(config-line)#logg s
R1(config-line)#
R1(config-line)#
R1(config-line)#pass cisco 
R1(config-line)#
R1(config-line)#logi
R1(config-line)#li vt 0 4
% Ambiguous command:  "li vt 0 4"
R1(config)#lin vt 0 4
R1(config-line)#
R1(config-line)#
R1(config-line)#pass cisco
R1(config-line)#
R1(config-line)#log
% Ambiguous command:  "log"
R1(config-line)#logi
R1(config-line)#
R1(config-line)#
R1(config-line)#ex
% Ambiguous command:  "ex"
R1(config-line)#exi
R1(config)#
R1(config)#
R1(config)#
R1(config)#ser pass
R1(config)#banner motd # WARNING: Unauthorized access is prohibited! #
R1(config)#
R1(config)#
R1(config)#cl
R1(config)#cl?
class-map  clns  clock  

R1(config)#clo
R1(config)#clock ?
  calendar-valid  Calendar time is authoritative
  summer-time     Configure summer (daylight savings) time
  timezone        Configure time zone

R1(config)#clock t
R1(config)#clock timezone ?
  WORD  name of time zone

R1(config)#clock timezone MSK
% Incomplete command.

R1(config)#clock timezone ?  
  WORD  name of time zone

R1(config)#clock timezone msk
% Incomplete command.

R1(config)#clock timezone moscow
% Incomplete command.

R1(config)#clock timezone moscow?
WORD  

R1(config)#clock timezone moscow ?
  <-23 - 23>  Hours offset from UTC

R1(config)#clock timezone +3     
% Incomplete command.

R1(config)#clock timezone moscow +3
R1(config)#
*Dec 29 17:59:08.856: %SYS-6-CLOCKUPDATE: System clock has been updated from 17:59:08 UTC Tue Dec 29 2026 to 20:59:08 moscow Tue Dec 29 20
26, configured from console by console.
R1(config)#
R1(config)#end
R1#co
*Dec 29 17:59:23.487: %SYS-5-CONFIG_I: Configured from console by console
R1#cop ru st
Destination filename [startup-config]? 
Building configuration...
[OK]
R1#
~~~

##### R2
~~~
Router>
Router>
Router>en
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#
Router(config)#
Router(config)#
Router(config)#ip doma
Router(config)#ip domain-loo
Router(config)#no ip domain-loo
Router(config)#
Router(config)#
Router(config)#host R2
R2(config)#en sec class
R2(config)#lin con 0
R2(config-line)#logg s
R2(config-line)#
R2(config-line)#
R2(config-line)#pass cisco
R2(config-line)#login
R2(config-line)#lin v 0 4
R2(config-line)#pass cisco 
R2(config-line)#
R2(config-line)#
R2(config-line)#logi
R2(config-line)#
R2(config-line)#
R2(config-line)#exit
R2(config)#
R2(config)#
R2(config)#
R2(config)#ser pass
R2(config)#
R2(config)#
R2(config)#banner motd # WARNING: Unauthorized access is prohibited! #
R2(config)#clo
R2(config)#clock ?
  calendar-valid  Calendar time is authoritative
  summer-time     Configure summer (daylight savings) time
  timezone        Configure time zone

R2(config)#clock t
R2(config)#clock timezone msk +3
R2(config)#
*Dec 29 18:03:39.708: %SYS-6-CLOCKUPDATE: System clock has been updated from 18:03:39 UTC Tue Dec 29 2026 to 21:03:39 msk Tue Dec 29 2026,
 configured from console by console.
R2(config)#
R2(config)#
R2(config)#end
R2#
R2#cop
*Dec 29 18:03:47.441: %SYS-5-CONFIG_I: Configured from console by console
R2#cop ru st
Destination filename [startup-config]? 
Building configuration...
[OK]
R2#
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

