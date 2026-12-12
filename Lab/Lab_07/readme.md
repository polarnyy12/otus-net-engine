# Развертывание коммутируемой сети с резервными каналами.
## Топология:

![](topology.png)



## Таблица адресации.

| Устройство   | Интерфейс   | IP-адрес              | Маска подсети         |
|-------------:|:------------|----------------------:|----------------------:|
| S1           | VLAN 1      | 192.168.1.1           | 255.255.255.0         |
| S2           | VLAN 1      | 192.168.1.2           | 255.255.255.0         |
| S3           | VLAN 1      | 192.168.1.3           | 255.255.255.0         |


##  	Задачи:

   1. [Создание сети и настройка основных параметров устройства;](readme.md#создание-сети-и-настройка-основных-параметров-устройства)
   2. [Выбор корневого мостаа;](readme.md#выбор-корневого-моста)
   3. [Наблюдение за процессом выбора протоколом STP порта, исходя из стоимости портов;](readme.md#наблюдение-за-процессом-выбора-протоколом-STP-порта,исходя-из-стоимости-портов)
   4. [Наблюдение за процессом выбора протоколом STP порта, исходя из приоритета портов;](readme.md#наблюдение-за-процессом-выбора-протоколом-STP-порта,исходя-из-приоритета-портов)

###  Создание сети и настройка основных параметров устройства

#### SW1:
~~~
Switch>en
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#
Switch(config)#
Switch(config)#host SW1
SW1(config)#no ip domain-loo
SW1(config)#no ip domain-lookup 
SW1(config)#en
SW1(config)#ena
SW1(config)#enable se class
SW1(config)#li
SW1(config)#line con 0
SW1(config-line)#logg s
SW1(config-line)#logg synchronous 
SW1(config-line)#pass cisco
SW1(config-line)#log
% Ambiguous command: "log"
SW1(config-line)#logi
SW1(config-line)#ser pa e
                  ^
% Invalid input detected at '^' marker.
	
SW1(config-line)#ser
SW1(config-line)#ser?
% Unrecognized command
SW1(config-line)#end
SW1#
%SYS-5-CONFIG_I: Configured from console by console

SW1#
SW1#
SW1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#en sec en
% Ambiguous command: "en sec en"
SW1(config)#en?
enable  end  
SW1(config)#ena s e
SW1(config)#banner motd # WARNING: Unauthorized access is prohibited! #
SW1(config)#int vlan 1
SW1(config-if)#ip add 192.168.1.1 255.255.255.0
SW1(config-if)#no shu

SW1(config-if)#
%LINK-3-UPDOWN: Interface Vlan1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed s

SW1(config-if)#end
SW1#
%SYS-5-CONFIG_I: Configured from console by console

SW1#
SW1#
SW1#wr mem
Building configuration...
[OK]
SW1#
~~~

#### SW2:
~~~
Switch>
Switch>
Switch>en
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#no ip domain-loo
Switch(config)#host SW2
SW2(config)#ena sec class
SW2(config)#li con 0
SW2(config-line)#loggi
SW2(config-line)#logging s
SW2(config-line)#pass cisco
SW2(config-line)#logi
SW2(config-line)#end
SW2#
%SYS-5-CONFIG_I: Configured from console by console

SW2#conf
Configuring from terminal, memory, or network [terminal]? 
Enter configuration commands, one per line.  End with CNTL/Z.
SW2(config)#serv pas e
                     ^
% Invalid input detected at '^' marker.
	
SW2(config)#serv pas e?
% Unrecognized command
SW2(config)#serv pas?
password-encryption  
SW2(config)#serv pas
SW2(config)#banner motd # WARNING: Unauthorized access is prohibited! #
SW2(config)#
SW2(config)#
SW2(config)#
SW2(config)#
SW2(config)#
SW2(config)#
SW2(config)#int vla 1
SW2(config-if)#ip add 192.168.1.2 255.255.255.0
SW2(config-if)#
SW1(config-if)#no shu

SW1(config-if)#
%LINK-3-UPDOWN: Interface Vlan1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed s

SW2(config-if)#
SW2(config-if)#
SW2(config-if)#end
SW2#
%SYS-5-CONFIG_I: Configured from console by console

SW2#
SW2#
SW2#
SW2#
SW2#wr mem
Building configuration...
[OK]
SW2#
~~~

#### SW3:
~~~
Switch>
Switch>en
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#
Switch(config)#
Switch(config)#
Switch(config)#
Switch(config)#no ip domai
Switch(config)#no ip domain-loo
Switch(config)#host SW3
SW3(config)#ena secr class
SW3(config)#lin con 0
SW3(config-line)#loggi s
SW3(config-line)#pass cisco
SW3(config-line)#logi
SW3(config-line)#end
SW3#
%SYS-5-CONFIG_I: Configured from console by console

SW3#
SW3#
SW3#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW3(config)#
SW3(config)#
SW3(config)#
SW3(config)#servi
SW3(config)#service pass
SW3(config)#banner motd # WARNING: Unauthorized access is prohibited! #
SW3(config)#int vla 1
SW3(config-if)#ip add 192.168.1.3 255.255.255.0
SW1(config-if)#no shu

SW1(config-if)#
%LINK-3-UPDOWN: Interface Vlan1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed s

SW3(config-if)#
SW3(config-if)#
SW3(config-if)#end
SW3#
%SYS-5-CONFIG_I: Configured from console by console

SW3#
SW3#
SW3#cop
SW3#copy ru
SW3#copy running-config st
SW3#copy running-config startup-config 
Destination filename [startup-config]? 
Building configuration...
[OK]
SW3#
SW3#
SW3#
SW3#
~~~
### Проверьте связь:
Успешно ли выполняется эхо-запрос от коммутатора S1 на коммутатор S2?	
~~~
SW1#ping 192.168.1.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.1.2, timeout is 2 seconds:
..!!!
Success rate is 60 percent (3/5), round-trip min/avg/max = 0/0/0 ms

SW1#ping 192.168.1.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.1.2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/0/0 ms

~~~
Успешно ли выполняется эхо-запрос от коммутатора S1 на коммутатор S3?
~~~
SW1#ping 192.168.1.3

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.1.3, timeout is 2 seconds:
..!!!
Success rate is 60 percent (3/5), round-trip min/avg/max = 0/0/0 ms
~~~
Успешно ли выполняется эхо-запрос от коммутатора S2 на коммутатор S3?
~~~
SW2#ping 192.168.1.3

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.1.3, timeout is 2 seconds:
..!!!
Success rate is 60 percent (3/5), round-trip min/avg/max = 0/0/0 ms

SW2#ping 192.168.1.3

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.1.3, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 0/1/5 ms

~~~


## Выбор корневого мостаа:

### Отключите все порты на коммутаторах:

~~~
SW1#
SW1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#int ran f0/1-24, g0/1-2
SW1(config-if-range)#shu





%LINK-5-CHANGED: Interface FastEthernet0/5, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/6, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/7, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/8, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/9, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/10, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/11, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/12, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/13, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/14, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/15, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/16, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/17, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/18, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/19, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/20, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/21, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/22, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/23, changed state to administratively down

%LINK-5-CHANGED: Interface FastEthernet0/24, changed state to administratively down

%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to administratively down

%LINK-5-CHANGED: Interface GigabitEthernet0/2, changed state to administratively down
SW1(config-if-range)#
%LINK-5-CHANGED: Interface FastEthernet0/1, changed state to administratively down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/2, changed state to administratively down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/2, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/3, changed state to administratively down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/3, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/4, changed state to administratively down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/4, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to down

SW1(config-if-range)#
~~~

### Настройте подключенные порты в качестве транковых:
#### SW1:
~~~
SW1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#
SW1(config)#
SW1(config)#
SW1(config)#int ra f0/1-4
SW1(config-if-range)#?
  authentication    Auth Manager Interface Configuration Commands
  cdp               Global CDP configuration subcommands
  channel-group     Etherchannel/port bundling configuration
  channel-protocol  Select the channel protocol (LACP, PAgP)
  delay             Specify interface throughput delay
  description       Interface specific description
  dot1x             Interface Config Commands for IEEE 802.1X
  duplex            Configure duplex operation.
  exit              Exit from interface configuration mode
  ip                Interface Internet Protocol config commands
  lldp              LLDP interface subcommands
  mdix              Set Media Dependent Interface with Crossover
  mls               mls interface commands
  no                Negate a command or set its defaults
  shutdown          Shutdown the selected interface
  spanning-tree     Spanning Tree Subsystem
  speed             Configure speed operation.
  storm-control     storm configuration
  switchport        Set switching mode characteristics
  tx-ring-limit     Configure PA level transmit ring limit
SW1(config-if-range)#sw
SW1(config-if-range)#switchport ?
  access         Set access mode characteristics of the interface
  mode           Set trunking mode of the interface
  nonegotiate    Device will not engage in negotiation protocol on this
                 interface
  port-security  Security related command
  priority       Set appliance 802.1p priority
  protected      Configure an interface to be a protected port
  trunk          Set trunking characteristics of the interface
  voice          Voice appliance attributes
SW1(config-if-range)#switchport m
SW1(config-if-range)#switchport mode ?
  access   Set trunking mode to ACCESS unconditionally
  dynamic  Set trunking mode to dynamically negotiate access or trunk mode
  trunk    Set trunking mode to TRUNK unconditionally
SW1(config-if-range)#switchport mode tr
SW1(config-if-range)#switchport mode trunk 
SW1(config-if-range)#sw tr
SW1(config-if-range)#sw trunk ?
  allowed  Set allowed VLAN characteristics when interface is in trunking mode
  native   Set trunking native characteristics when interface is in trunking
           mode
SW1(config-if-range)#sw trunk a
% Incomplete command.
SW1(config-if-range)#sw trunk a
SW1(config-if-range)#sw trunk allowed V
SW1(config-if-range)#sw trunk allowed Vlan 1
SW1(config-if-range)#
~~~
#### SW2:
~~~
SW2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW2(config)#
SW2(config)#
SW2(config)#
SW2(config)#
SW2(config)#
SW2(config)#int ra f0/1-4
SW2(config-if-range)#sw a t
                          ^
% Invalid input detected at '^' marker.
	
SW2(config-if-range)#sw a
SW2(config-if-range)#sw access ?
  vlan  Set VLAN when interface is in access mode
SW2(config-if-range)#sw t a
% Incomplete command.
SW2(config-if-range)#sw m t
SW2(config-if-range)#sw t a?
allowed  
SW2(config-if-range)#sw t a v1
                             ^
% Invalid input detected at '^' marker.
	
SW2(config-if-range)#sw t a v
SW2(config-if-range)#sw t a vlan 1
SW2(config-if-range)#
SW2(config-if-range)#
SW2(config-if-range)#end
SW2#
%SYS-5-CONFIG_I: Configured from console by console

SW2#
~~~

#### SW3:
~~~
SW3#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW3(config)#int ran f0/1-4
SW3(config-if-range)#
SW3(config-if-range)#
SW3(config-if-range)#sw m t
SW3(config-if-range)#sw t a v 1
SW3(config-if-range)#
SW3(config-if-range)#
SW3(config-if-range)#end
SW3#
%SYS-5-CONFIG_I: Configured from console by console

SW3#
~~~

### Включите порты F0/2 и F0/4 на всех коммутаторах:
#### SW1:
~~~
SW1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#int ra f0/2, f0/4
SW1(config-if-range)#no sh

%LINK-5-CHANGED: Interface FastEthernet0/2, changed state to down

%LINK-5-CHANGED: Interface FastEthernet0/4, changed state to down
SW1(config-if-range)#
SW1(config-if-range)#
SW1(config-if-range)#end
SW1#
~~~
#### SW2:
~~~
SW2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW2(config)#
SW2(config)#
SW2(config)#
SW2(config)#in r f0/2, f0/4
SW2(config-if-range)#no shu


%LINK-5-CHANGED: Interface FastEthernet0/4, changed state to down
SW2(config-if-range)#
%LINK-5-CHANGED: Interface FastEthernet0/2, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/2, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to up

SW2(config-if-range)#
SW2(config-if-range)#
SW2(config-if-range)#
SW2(config-if-range)#end
SW2#
~~~
#### SW3:
~~~
SW3#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW3(config)#
SW3(config)#
SW3(config)#
SW3(config)#in r f0/2, f0/4
SW3(config-if-range)#no sh

SW3(config-if-range)#
%LINK-5-CHANGED: Interface FastEthernet0/2, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/2, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to up

%LINK-5-CHANGED: Interface FastEthernet0/4, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/4, changed state to up

SW3(config-if-range)#
SW3(config-if-range)#
SW3(config-if-range)#
SW3(config-if-range)#end
SW3#
%SYS-5-CONFIG_I: Configured from console by console

SW3#
SW3#
~~~
###	Отобразите данные протокола spanning-tree:
#### SW1:
~~~
SW1#
SW1#sh sp
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.C920.8411
             Cost        19
             Port        2(FastEthernet0/2)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0090.2127.5AEA
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Root FWD 19        128.2    P2p
Fa0/4            Altn BLK 19        128.4    P2p

~~~
#### SW2:
~~~
SW2#sh sp
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.C920.8411
             This bridge is the root
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0001.C920.8411
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Desg FWD 19        128.2    P2p
Fa0/4            Desg FWD 19        128.4    P2p
~~~
#### SW3:
~~~
SW3#sh sp
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.C920.8411
             Cost        19
             Port        2(FastEthernet0/2)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0009.7C31.2770
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Root FWD 19        128.2    P2p
Fa0/4            Desg FWD 19        128.4    P2p
~~~

## Наблюдение за процессом выбора протоколом STP порта, исходя из стоимости портов:

#### SW1:
~~~
Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0090.2127.5AEA
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Root FWD 19        128.2    P2p
Fa0/4            Altn BLK 19        128.4    P2p
~~~
#### SW3:
~~~
Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0009.7C31.2770
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Root FWD 19        128.2    P2p
Fa0/4            Desg FWD 19        128.4    P2p
~~~

### Измените стоимость порта:
#### SW1:
~~~
SW1#
SW1#conf 
Configuring from terminal, memory, or network [terminal]? t
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#
SW1(config)#
SW1(config)#
SW1(config)#
SW1(config)#
SW1(config)#int f0/2
SW1(config-if)#sp
SW1(config-if)#sp?
spanning-tree  speed  
SW1(config-if)#spa
SW1(config-if)#spanning-tree v
SW1(config-if)#spanning-tree vlan 1 c
SW1(config-if)#spanning-tree vlan 1 cost 18
SW1(config-if)#
SW1(config-if)#
SW1(config-if)#
SW1(config-if)#
SW1(config-if)#end
SW1#
%SYS-5-CONFIG_I: Configured from console by console

SW1#
SW1#
SW1#
SW1#
SW1#sh sp
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.C920.8411
             Cost        18
             Port        2(FastEthernet0/2)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0090.2127.5AEA
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Root FWD 18        128.2    P2p
Fa0/4            Desg LIS 19        128.4    P2p
~~~

#### SW3:
~~~
SW3#
SW3#sh sp
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.C920.8411
             Cost        19
             Port        2(FastEthernet0/2)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0009.7C31.2770
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Root FWD 19        128.2    P2p
Fa0/4            Altn BLK 19        128.4    P2p
~~~

### Удалите стоимость порта:

#### SW1:
~~~
SW1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#
SW1(config)#
SW1(config)#
SW1(config)#int f0/2
SW1(config-if)#
SW1(config-if)#
SW1(config-if)#
SW1(config-if)#
SW1(config-if)#no spa v 1 c 18
SW1(config-if)#
SW1(config-if)#
SW1(config-if)#
SW1(config-if)#end
SW1#
%SYS-5-CONFIG_I: Configured from console by console

SW1#
SW1#
SW1#sh sp
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.C920.8411
             Cost        19
             Port        2(FastEthernet0/2)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0090.2127.5AEA
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/2            Root FWD 19        128.2    P2p
Fa0/4            Desg FWD 19        128.4    P2p

SW1#
SW1#
SW1#
~~~


## Наблюдение за процессом выбора протоколом STP порта, исходя из приоритета портов
~~~
 WARNING: Unauthorized access is prohibited! 

User Access Verification

Password: 
Password: 

SW2>en
Password: 
SW2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW2(config)#int ra f0/1, f0/3
SW2(config-if-range)#no sh


%LINK-5-CHANGED: Interface FastEthernet0/3, changed state to down
SW2(config-if-range)#
%LINK-5-CHANGED: Interface FastEthernet0/1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed state to up

SW2(config-if-range)#end
SW2#
%SYS-5-CONFIG_I: Configured from console by console

SW2#
SW2#
~~~

#### SW1:
~~~
SW1#sh sp
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.C920.8411
             Cost        19
             Port        1(FastEthernet0/1)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0090.2127.5AEA
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/1            Root FWD 19        128.1    P2p
Fa0/2            Altn BLK 19        128.2    P2p
Fa0/3            Altn BLK 19        128.3    P2p
Fa0/4            Altn BLK 19        128.4    P2p

SW1#
~~~

#### SW2:
~~~
SW2#sh sp
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.C920.8411
             This bridge is the root
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0001.C920.8411
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/1            Desg FWD 19        128.1    P2p
Fa0/3            Desg FWD 19        128.3    P2p
Fa0/2            Desg FWD 19        128.2    P2p
Fa0/4            Desg FWD 19        128.4    P2p

~~~

#### SW3:
~~~
SW3#sh sp
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.C920.8411
             Cost        19
             Port        1(FastEthernet0/1)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0009.7C31.2770
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/3            Desg FWD 19        128.3    P2p
Fa0/2            Altn BLK 19        128.2    P2p
Fa0/1            Root FWD 19        128.1    P2p
Fa0/4            Desg FWD 19        128.4    P2p
~~~
