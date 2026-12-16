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
   6. [Исправление ДЗ;](readme.md#Исправление-ДЗ)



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
------- --------- ----------------- ------------------------------------------
S1(config-vlan)#vlan 20
S1(config-vlan)#na Sales
S1(config-vlan)#vlan 999
S1(config-vlan)#na Parking_Lot
S1(config-vlan)#do sh vl

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/5, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, Fa0/10, Fa0/11, Fa0/12
                                                Fa0/13, Fa0/14, Fa0/15, Fa0/16
                                                Fa0/17, Fa0/18, Fa0/19, Fa0/20
                                                Fa0/21, Fa0/22, Fa0/23, Fa0/24
                                                Gig0/1, Gig0/2
10   Manager                          active    
20   Sales                            active    
999  Parking_Lot                      active    
1002 fddi-default                     active    
1003 token-ring-default               active    
1004 fddinet-default                  active    
1005 trnet-default                    active    

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------
1    enet  100001     1500  -      -      -        -    -        0      0
10   enet  100010     1500  -      -      -        -    -        0      0
20   enet  100020     1500  -      -      -        -    -        0      0
999  enet  100999     1500  -      -      -        -    -        0      0
1002 fddi  101002     1500  -      -      -        -    -        0      0   
1003 tr    101003     1500  -      -      -        -    -        0      0   
1004 fdnet 101004     1500  -      -      -        ieee -        0      0   
1005 trnet 101005     1500  -      -      -        ibm  -        0      0   

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------

Remote SPAN VLANs
------------------------------------------------------------------------------

Primary Secondary Type              Ports
------- --------- ----------------- ------------------------------------------
S1(config-vlan)#

~~~
#### S2
~~~
S2(config-if)#ip add
S2(config-if)#ip address ?
  A.B.C.D  IP address
  dhcp     IP Address negotiated via DHCP
S2(config-if)#ip address 192.168.10.1 ?
  A.B.C.D  IP subnet mask
S2(config-if)#ip address 192.168.10.1 255.255.255.0 ?
  <cr>
S2(config-if)#exit
S2(config)#vla 30 
S2(config-vlan)#na Operations
S2(config-vlan)#vla 999
S2(config-vlan)#na Parking_Lot
S2(config-vlan)#do sh vl

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/5, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, Fa0/10, Fa0/11, Fa0/12
                                                Fa0/13, Fa0/14, Fa0/15, Fa0/16
                                                Fa0/17, Fa0/18, Fa0/19, Fa0/20
                                                Fa0/21, Fa0/22, Fa0/23, Fa0/24
                                                Gig0/1, Gig0/2
10   Manager                          active    
30   Operations                       active    
999  Parking_Lot                      active    
1002 fddi-default                     active    
1003 token-ring-default               active    
1004 fddinet-default                  active    
1005 trnet-default                    active    

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------
1    enet  100001     1500  -      -      -        -    -        0      0
10   enet  100010     1500  -      -      -        -    -        0      0
30   enet  100030     1500  -      -      -        -    -        0      0
999  enet  100999     1500  -      -      -        -    -        0      0
1002 fddi  101002     1500  -      -      -        -    -        0      0   
1003 tr    101003     1500  -      -      -        -    -        0      0   
1004 fdnet 101004     1500  -      -      -        ieee -        0      0   
1005 trnet 101005     1500  -      -      -        ibm  -        0      0   

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------

Remote SPAN VLANs
------------------------------------------------------------------------------

Primary Secondary Type              Ports
------- --------- ----------------- ------------------------------------------
S2(config-vlan)#
~~~
~~~
S1#sho v
S1#sho vl
S1#sho vlan 

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/5, Gig0/1
10   Manager                          active    
20   Sales                            active    Fa0/6
999  Parking_Lot                      active    Fa0/2, Fa0/3, Fa0/4, Fa0/7
                                                Fa0/8, Fa0/9, Fa0/10, Fa0/11
                                                Fa0/12, Fa0/13, Fa0/14, Fa0/15
                                                Fa0/16, Fa0/17, Fa0/18, Fa0/19
                                                Fa0/20, Fa0/21, Fa0/22, Fa0/23
                                                Fa0/24, Gig0/2
1002 fddi-default                     active    
1003 token-ring-default               active    
1004 fddinet-default                  active    
1005 trnet-default                    active    

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------
1    enet  100001     1500  -      -      -        -    -        0      0
10   enet  100010     1500  -      -      -        -    -        0      0
20   enet  100020     1500  -      -      -        -    -        0      0
999  enet  100999     1500  -      -      -        -    -        0      0
1002 fddi  101002     1500  -      -      -        -    -        0      0   
1003 tr    101003     1500  -      -      -        -    -        0      0   
1004 fdnet 101004     1500  -      -      -        ieee -        0      0   
1005 trnet 101005     1500  -      -      -        ibm  -        0      0   

VLAN Type  SAID       MTU   Parent RingNo BridgeNo Stp  BrdgMode Trans1 Trans2
---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------

Remote SPAN VLANs
------------------------------------------------------------------------------

Primary Secondary Type              Ports
------- --------- ----------------- ------------------------------------------
S1#
S1#
~~~

~~~
S2(config-if)#do show int vlan 999 
Vlan999 is administratively down, line protocol is down
  Hardware is CPU Interface, address is 000b.be13.0802 (bia 000b.be13.0802)
  MTU 1500 bytes, BW 100000 Kbit, DLY 1000000 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  ARP type: ARPA, ARP Timeout 04:00:00
  Last input 21:40:21, output never, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue: 0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     1682 packets input, 530955 bytes, 0 no buffer
     Received 0 broadcasts (0 IP multicast)
     0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored
     563859 packets output, 0 bytes, 0 underruns
     0 output errors, 23 interface resets
     0 output buffer failures, 0 output buffers swapped out

~~~
## Настройка транка 802.1Q между коммутаторами
~~~
S2(config-if)#switchport m t
S2(config-if)#sw t?
trunk  
S2(config-if)#sw t ?
  allowed  Set allowed VLAN characteristics when interface is in trunking mode
  native   Set trunking native characteristics when interface is in trunking
           mode
S2(config-if)#sw t a
S2(config-if)#sw t allowed vl 10,20,30,999,1000
S2(config-if)#sw t n
S2(config-if)#sw t native vlan 1000
S2(config-if)#end
S2#
%SYS-5-CONFIG_I: Configured from console by console

S2#wr mem
Building configuration...
[OK]
S2#sho int f0/1 sw
Name: Fa0/1
Switchport: Enabled
Administrative Mode: trunk
Operational Mode: trunk
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: dot1q
Negotiation of Trunking: On
Access Mode VLAN: 1 (default)
Trunking Native Mode VLAN: 1000 (Inactive)
Voice VLAN: none
Administrative private-vlan host-association: none
Administrative private-vlan mapping: none
Administrative private-vlan trunk native VLAN: none
Administrative private-vlan trunk encapsulation: dot1q
Administrative private-vlan trunk normal VLANs: none
Administrative private-vlan trunk private VLANs: none
Operational private-vlan: none
Trunking VLANs Enabled: 10,20,30,999-1000
Pruning VLANs Enabled: 2-1001
Capture Mode Disabled
Capture VLANs Allowed: ALL
Protected: false
Unknown unicast blocked: disabled
Unknown multicast blocked: disabled
Appliance trust: none
~~~



### Вручную настройте магистральный интерфейс F0/1 на коммутаторе S1.
~~~
S1(config)#interface f0/1
S1(config-if)#sw m t
S1(config-if)#sw t native vlan 1000
S1(config-if)#
S1(config-if)#switchport trunk alliwed vlan 10,20,30,1000
~~~
~~~
S2(config)#interface f0/1
S2(config-if)#sw m t
S2(config-if)#sw t native vlan 1000
S2(config-if)#
S2(config-if)#switchport trunk alliwed vlan 10,20,30,1000
~~~

### Вручную настройте магистральный интерфейс g0/1 на коммутаторе S1
~~~
S1(config-if)#
S1(config-if)#
S1(config-if)#int g0/1
S1(config-if)#sw m t
S1(config-if)#sw t n v 1000
S1(config-if)#no shu
S1(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to up
~~~

## Настройка маршрутизации между сетями VLAN

~~~
R1#conf t 
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#interface g0/0.10
R1(config-subif)#ip add
R1(config-subif)#ip address 192.168.10.1 255.255.255.0
R1(config-subif)#no sh
R1(config-subif)#interface g0/0.20
R1(config-subif)#ip address 192.168.20.1 255.255.255.0
R1(config-subif)#no sh
R1(config-subif)#interface g0/0.30
R1(config-subif)#ip address 192.168.30.1 255.255.255.0
R1(config-subif)#interface g0/0.999
R1(config-subif)#end
route  routing  
R1(config)#ip rout
R1(config)#ip routi
R1(config)#ip routing 
R1(config)#
~~~

##  Проверьте, работает ли маршрутизация между VLAN
![](pc-a-s.png)
![](pcb-all.png)


## Исправление ДЗ

### Удаление интерфейса gi0/0.999
~~~
Press RETURN to get started!

 WARNING: Unauthorized access is prohibited! 

User Access Verification

Password: 

R1>en
Password: 
R1#sh ip int bri
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     unassigned      YES NVRAM  up                    up 
GigabitEthernet0/0.10  192.168.10.1    YES manual up                    up 
GigabitEthernet0/0.20  192.168.20.1    YES manual up                    up 
GigabitEthernet0/0.30  192.168.30.1    YES manual up                    up 
GigabitEthernet0/0.999 unassigned      YES unset  up                    up 
GigabitEthernet0/0.1000unassigned      YES unset  up                    up 
GigabitEthernet0/1     unassigned      YES NVRAM  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
R1#
R1#
R1#
R1#
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#no in
R1(config)#no interface g
R1(config)#no interface gigabitEthernet 0/0.999
R1(config)#
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.999, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.999, changed state to down

R1(config)#end
R1#
%SYS-5-CONFIG_I: Configured from console by console

R1#sh ip int bri
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     unassigned      YES NVRAM  up                    up 
GigabitEthernet0/0.10  192.168.10.1    YES manual up                    up 
GigabitEthernet0/0.20  192.168.20.1    YES manual up                    up 
GigabitEthernet0/0.30  192.168.30.1    YES manual up                    up 
GigabitEthernet0/0.1000unassigned      YES unset  up                    up 
GigabitEthernet0/1     unassigned      YES NVRAM  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
R1#
~~~

### Изменение нативного vlan 1000 надо было организовать свой сабинтерфейс с правильной настройкой инкапсуляции:

~~~
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#int gi0/0.1000
R1(config-subif)#sw
R1(config-subif)#sw
R1(config-subif)#sw?
% Unrecognized command
R1(config-subif)#?
  arp            Set arp type (arpa, probe, snap) or timeout
  bandwidth      Set bandwidth informational parameter
  delay          Specify interface throughput delay
  description    Interface specific description
  encapsulation  Set encapsulation type for an interface
  exit           Exit from interface configuration mode
  ip             Interface Internet Protocol config commands
  ipv6           IPv6 interface subcommands
  mtu            Set the interface Maximum Transmission Unit (MTU)
  no             Negate a command or set its defaults
  shutdown       Shutdown the selected interface
  standby        HSRP interface configuration commands
R1(config-subif)#e
R1(config-subif)#en
R1(config-subif)#encapsulation ?
  dot1Q  IEEE 802.1Q Virtual LAN
R1(config-subif)#encapsulation d
R1(config-subif)#encapsulation dot1Q ?
  <1-4094>  IEEE 802.1Q VLAN ID
R1(config-subif)#encapsulation dot1Q 1000
R1(config-subif)#?
  arp            Set arp type (arpa, probe, snap) or timeout
  bandwidth      Set bandwidth informational parameter
  delay          Specify interface throughput delay
  description    Interface specific description
  encapsulation  Set encapsulation type for an interface
  exit           Exit from interface configuration mode
  ip             Interface Internet Protocol config commands
  ipv6           IPv6 interface subcommands
  mtu            Set the interface Maximum Transmission Unit (MTU)
  no             Negate a command or set its defaults
  shutdown       Shutdown the selected interface
  standby        HSRP interface configuration commands
R1(config-subif)#no sh
R1(config-subif)#end
R1#
%SYS-5-CONFIG_I: Configured from console by console

R1#sh ip int bri
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     unassigned      YES NVRAM  up                    up 
GigabitEthernet0/0.10  192.168.10.1    YES manual up                    up 
GigabitEthernet0/0.20  192.168.20.1    YES manual up                    up 
GigabitEthernet0/0.30  192.168.30.1    YES manual up                    up 
GigabitEthernet0/0.1000192.168.100.1   YES manual up                    up 
GigabitEthernet0/1     unassigned      YES NVRAM  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
R1#sh ip int bri
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     unassigned      YES NVRAM  up                    up 
GigabitEthernet0/0.10  192.168.10.1    YES manual up                    up 
GigabitEthernet0/0.20  192.168.20.1    YES manual up                    up 
GigabitEthernet0/0.30  192.168.30.1    YES manual up                    up 
GigabitEthernet0/0.1000192.168.100.1   YES manual up                    up 
GigabitEthernet0/1     unassigned      YES NVRAM  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
R1#
~~~
