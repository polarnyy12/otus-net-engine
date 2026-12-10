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
Router(config)#host R1
R1(config)#no ip domain-l
R1(config)#no ip domain-lookup 
R1(config)#
R1(config)#
R1(config)#en
R1(config)#ena se
R1(config)#ena secret class
R1(config)#li con 0
% Ambiguous command: "li con 0"
R1(config)#lin con 0
R1(config-line)#loggi s
R1(config-line)#loggi synchronous 
R1(config-line)#pass cisco
R1(config-line)#en
% Ambiguous command: "en"
R1(config)#end
R1#
%SYS-5-CONFIG_I: Configured from console by console

R1#logim
Translating "logim"
% Unknown command or computer name, or unable to find computer address

R1#login
Translating "login"
% Unknown command or computer name, or unable to find computer address

R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#log
R1(config)#logi
R1(config)#login 
% Incomplete command.
R1(config)#lin con 0
R1(config-line)#login
R1(config-line)#exit
R1(config)#ser pas
R1(config)#banner motd # WARNING: Unauthorized access is prohibited! #
R1(config)#cl tim MSK 3
% Ambiguous command: "cl tim MSK 3"
R1(config)#cl tim MSK 3
R1(config)#clo tim MSK 3
R1(config)#wr mem
           ^
% Invalid input detected at '^' marker.
	
R1(config)#end
R1#
%SYS-5-CONFIG_I: Configured from console by console

R1#wr mem
Building configuration...
[OK]
R1#
~~~


### Настройте базовые параметры каждого коммутатора
#### S1:
~~~
Switch>
Switch>en
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#
Switch(config)#
Switch(config)#
Switch(config)#host S1
S1(config)#no ip do
S1(config)#no ip dom
S1(config)#no ip domain-lo
S1(config)#no ip domain-lookup 
S1(config)#
S1(config)#
S1(config)#ens
S1(config)#ena
S1(config)#enable secre
S1(config)#enable secret class
S1(config)#lin
S1(config)#line con
S1(config)#line console 0
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#logg
S1(config-line)#logging s
S1(config-line)#logging synchronous 
S1(config-line)#pass cisco
S1(config-line)#logi
S1(config-line)#se
S1(config-line)#exit
S1(config)#ser
S1(config)#service pa en
                      ^
% Invalid input detected at '^' marker.
	
S1(config)#service pa en
S1(config)#service pa en?
% Unrecognized command
S1(config)#service pa
S1(config)#service password-encryption 
S1(config)#
S1(config)#
S1(config)#banner motd # WARNING: Unauthorized access is prohibited! #
S1(config)#clo
S1(config)#clock timn
S1(config)#clock tim
S1(config)#clock timezone MSK 3
S1(config)#
~~~
#### S2:
~~~
Switch>en 
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#host S2
S2(config)#no ip domain-l
S2(config)#en sec class
% Ambiguous command: "en sec class"
S2(config)#ena sec class
S2(config)#line cons 0
S2(config-line)#logg
S2(config-line)#logging s
S2(config-line)#logging synchronous 
S2(config-line)#pass cisco
S2(config-line)#login
S2(config-line)#exit
S2(config)#ser pass
S2(config)#banner motd # WARNING: Unauthorized access is prohibited! #
S2(config)#cloc time MSK 3
S2(config)#end
S2#
%SYS-5-CONFIG_I: Configured from console by console

S2#wr mem
Building configuration...
[OK]
S2#
~~~

## Создание сетей VLAN и назначение портов коммутатора
### Создайте сети VLAN на коммутаторах
#### S1
~~~


~~~
#### S2
~~~

~~~
## Настройка транка 802.1Q между коммутаторами
~~~

~~~
~~~

~~~

~~~

~~~
### Вручную настройте магистральный интерфейс e0/2 на коммутаторе S1.

