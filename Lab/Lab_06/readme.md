# Внедрение маршрутизации между виртуальными локальными сетями.
## Топология:

![](topology.png)



## Таблица адресации.

| Устройство   | Интерфейс   | IP-адрес              | Маска подсети         | Шлюз по умолчанию |
|-------------:|:------------|----------------------:|----------------------:|------------------:|
| R1           | e0/0.10     | 192.168.10.1          | 255.255.255.0         |                   | 
|              | e0/0.20     | 192.168.20.1          | 255.255.255.0         |                   | 
|              | e0/0.30     | 192.168.30.1          | 255.255.255.0         |                   | 
|              | e0/0.1000   | -                     | 255.255.255.0         |                   | 
| S1           | VLAN 10     | 192.168.10.11         | 255.255.255.0         | 192.168.10.1      | 
| S2           | VLAN 10     | 192.168.10.12         | 255.255.255.0         | 192.168.10.1      | 
| PC-A         | NIC         | 192.168.20.3          | 255.255.255.0         | 192.168.20.1      | 
| PC-B         | NIC         | 192.168.30.3          | 255.255.255.0         | 192.168.30.1      |

## Таблица VLAN.

| VLAN         | Имя                  | Назначенный интерфейс    |
|-------------:|:---------------------|-------------------------:|
| 10           | Manager              | S1: VLAN 10              |
| 10           | Manager              | S2: VLAN 10              |
| 20           | Sales                | S1: e0/0                 |
| 30           | Operations           | S2: e0/2                 |
| 999          | Parking_Lot          | S1: e0/3                 |
| 999          | Parking_Lot          | S2: e0/0, e0/3           |
| 1000         | Собственная          |                          |

###  	Задачи:

   1. [Создание сети и настройка основных параметров устройства;](README.md#создание-сети-и-настройка-основных-параметров-устройства)
   2. [Создание сетей VLAN и назначение портов коммутатора;](readme.md#создание-сетей-VLAN-и-назначение-портов-коммутатора)
   3. [Настройка транка 802.1Q между коммутаторами;](readme.md#настройка-транка-802.1Q-между-коммутаторами)
   4. [Настройка маршрутизации между сетями VLAN;](readme.md#настройка-маршрутизации-между-сетями-VLAN)
   5. [Проверка, что маршрутизация между VLAN работает;](readme.md#проверка,-что-маршрутизация-между-VLAN-работает)



##  Создание сети и настройка основных параметров устройства

### Создайте сеть согласно топологии
![](topology.png)

### Настройте базовые параметры для маршрутизатора

~~~
Router>
Router>en
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#hos
Router(config)#hostname R1
R1(config)#no ip dom
R1(config)#no ip domain-loo
R1(config)#no ip domain-lookup
R1(config)#en
R1(config)#ena
R1(config)#enable sec
R1(config)#enable secret class
R1(config)#
R1(config)#
R1(config)#
R1(config)#
R1(config)#
R1(config)#li
R1(config)#lin
R1(config)#line co
R1(config)#line console 0
R1(config-line)#
R1(config-line)#
R1(config-line)#loggi
R1(config-line)#logging s
R1(config-line)#logging synchronous
R1(config-line)#
R1(config-line)#
R1(config-line)#pas
R1(config-line)#password cisco
R1(config-line)#
R1(config-line)#
R1(config-line)#logi
R1(config-line)#login
R1(config-line)#
R1(config-line)#
R1(config-line)#
R1(config-line)#
R1(config-line)#se
R1(config-line)#ser
R1(config-line)#ser?
% Unrecognized command
R1(config-line)#exit
R1(config)#sr
R1(config)#se
R1(config)#set
R1(config)#ser
R1(config)#service pa
R1(config)#service pass
R1(config)#service password-encryption
R1(config)#banner motd # WARNING: Unauthorized access is prohibited! #
R1(config)#
R1(config)#
R1(config)#
R1(config)#do sh cloc
R1(config)#do sh clock
*10:14:53.339 UTC Thu Dec 10 2026
R1(config)#cl
R1(config)#clo
R1(config)#clock ti
R1(config)#clock timezone MSC 3
R1(config)#do sh clock
*Dec 10 10:15:05.376: %SYS-6-CLOCKUPDATE: System clock has been updated from 10:15:05 UTC Thu Dec 10 2026 to 13:15:05 MSC Thu Dec 10 2026, configured from console by console.
R1(config)#do sh clock
*13:15:07.101 MSC Thu Dec 10 2026
R1(config)#wr mem
            ^
% Invalid input detected at '^' marker.

R1(config)#end
R1#wr ,e
*Dec 10 10:15:26.421: %SYS-5-CONFIG_I: Configured from console by console
R1#wr mem
Building configuration...
[OK]
~~~


### Настройте базовые параметры каждого коммутатора
#### S1:
~~~
Switch>en
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#
Switch(config)#
Switch(config)#
Switch(config)#host
Switch(config)#hostname S1
S1(config)#no i
S1(config)#no ip
S1(config)#no ip do?
domain  domain-list  domain-lookup  domain-name

S1(config)#no ip domain0lo
S1(config)#no ip domain-l
S1(config)#no ip domain-lo
S1(config)#no ip domain-lookup
S1(config)#enable secret class
S1(config)#lin
S1(config)#line co
S1(config)#line console 0
S1(config-line)#logg
S1(config-line)#logging
S1(config-line)#logging ?
  synchronous  Synchronized message output

S1(config-line)#logging s
S1(config-line)#logging synchronous
S1(config-line)#pass
S1(config-line)#password cisco
S1(config-line)#login
S1(config-line)#ser
S1(config-line)#serv
S1(config-line)#serv?
% Unrecognized command
S1(config-line)#exit
S1(config)#se
S1(config)#service pas
S1(config)#service password-encryption
S1(config)#
S1(config)#
S1(config)#
S1(config)#
S1(config)#
S1(config)#banner motd # WARNING: Unauthorized access is prohibited! #
S1(config)#end
S1#wr
*Dec 10 10:03:55.795: %SYS-5-CONFIG_I: Configured from console by console
S1#wr mem
S1#show clock
*13:08:01.555 MSK Thu Dec 10 2026
~~~
#### S2:
~~~
Switch>en
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#
Switch(config)#
Switch(config)#
Switch(config)#
Switch(config)#hos
Switch(config)#hostname S2
S2(config)#no ip do
S2(config)#no ip domain_lo
S2(config)#no ip domain-loo
S2(config)#no ip domain-lookup
S2(config)#en
S2(config)#ena
S2(config)#enable se
S2(config)#enable secret class
S2(config)#line c
S2(config)#line console 0
S2(config-line)#logg
S2(config-line)#logging
% Incomplete command.

S2(config-line)#logging ?
  synchronous  Synchronized message output

S2(config-line)#logging s
S2(config-line)#logging synchronous
S2(config-line)#
S2(config-line)#
S2(config-line)#
S2(config-line)#pas
S2(config-line)#password cisco
S2(config-line)#
S2(config-line)#
S2(config-line)#log
S2(config-line)#logi
S2(config-line)#login
S2(config-line)#exit
S2(config)#se
S2(config)#service pa
S2(config)#service pas
S2(config)#service password-encryption
Enter configuration commands, one per line.  End with CNTL/Z.
S2(config)#
S2(config)#
S2(config)#
S2(config)#
*Dec 10 10:19:28.440: %SYS-5-CONFIG_I: Configured from console by console
S2#
S2#
S2#
S2#
S2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
S2(config)#banner motd # WARNING: Unauthorized access is prohibited! #
S2(config)#
S2(config)#
S2(config)#
S2(config)#sho
S2(config)#do sh clo
S2(config)#do sh clock
*10:19:52.049 UTC Thu Dec 10 2026
S2(config)#clo
S2(config)#clock tim
S2(config)#clock timezone MSK 3
S2(config)#do sh clock
*Dec 10 10:20:05.114: %SYS-6-CLOCKUPDATE: System clock has been updated from 10:20:05 UTC Thu Dec 10 2026 to 13:20:05 MSK Thu Dec 10 2026, configured from console by console.
S2(config)#do sh clock
*13:20:07.139 MSK Thu Dec 10 2026
S2(config)#end
S2#
S2#
S2#
*Dec 10 10:20:11.804: %SYS-5-CONFIG_I: Configured from console by console
S2#wr mem
Building configuration...
Compressed configuration from 884 bytes to 646 bytes[OK]
S2#cop
S2#copy ru
S2#copy running-config s
S2#copy running-config sh
S2#copy running-config st
S2#copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
Compressed configuration from 884 bytes to 646 bytes[OK]
S2#
~~~

## Создание сетей VLAN и назначение портов коммутатора
### Создайте сети VLAN на коммутаторах
#### S1
~~~
User Access Verification

Password:
S1>en
Password:
S1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
S1(config)#
S1(config)#
S1(config)#VLA
S1(config)#v
S1(config)#v?
vines  virtual-profile  virtual-template  vlan
vrf    vtp              vty-async

S1(config)#vl
S1(config)#vlan 10
S1(config-vlan)#na
S1(config-vlan)#name P#P?
LINE    <cr>

S1(config-vlan)#name P#PQ^@
S1(config-vlan)#na
S1(config-vlan)#name manager
S1(config-vlan)#vl
S1(config-vlan)#vla
S1(config-vlan)#vlan 20
S1(config-vlan)#na
S1(config-vlan)#name Sales
S1(config-vlan)#vlan 999
S1(config-vlan)#na
S1(config-vlan)#name Parking_Lot
S1(config-vlan)#
~~~
#### S2
~~~
 WARNING: Unauthorized access is prohibited!

User Access Verification

Password:
S2>en
Password:
S2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
S2(config)#vla
S2(config)#vlan 10
S2(config-vlan)#na
S2(config-vlan)#name Manager
S2(config-vlan)#vla 30
S2(config-vlan)#na Operations
S2(config-vlan)#vla 999
S2(config-vlan)#na Parking_Lot
S2(config-vlan)#
S2(config-vlan)#
S2(config-vlan)#
S2(config-vlan)#end
S2#wr
*Dec 10 10:34:42.755: %SYS-5-CONFIG_I: Configured from console by console
S2#wr mem
Building configuration...
Compressed configuration from 891 bytes to 651 bytes[OK]
S2#wr mem
Building configuration...
Compressed configuration from 891 bytes to 651 bytes[OK]
S2#
~~~
