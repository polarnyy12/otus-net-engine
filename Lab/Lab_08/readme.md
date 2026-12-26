# Настройка DHCPv6.
## Топология:

![](topology.png)



## Таблица адресации.

| Устройство   | Интерфейс   | IPv6-адрес              |
|-------------:|:------------|------------------------:|
| R1           | G0/0        | 2001:db8:acad:2::1/64   | 
|              |             | fe80::1                 | 
|              | G0/1        | 2001:db8:acad:1::1/64   | 
|              |             | fe80::1                 | 
| R2           | G0/0        | 2001:db8:acad:2::2/64   | 
|              |             | fe80::2                 | 
|              | G0/1        | 2001:db8:acad:3::1/64   | 
|              |             | fe80::1                 | 
| PC-A         | NIC         | DHCP                    | 
| PC-B         | NIC         | DHCP                    | 


##  	Задачи:

   1. [Создание сети и настройка основных параметров устройства;](readme.md#создание-сети-и-настройка-основных-параметров-устройства)
   2. [Проверка назначения адреса SLAAC от R1;](readme.md#Проверка-назначения-адреса-SLAAC-от-R1)
   3. [Настройка и проверка сервера DHCPv6 без гражданства на R1;](readme.md#Настройка-и-проверка-сервера-DHCPv6-без-гражданства-на-R1)
   4. [Настройка и проверка состояния DHCPv6 сервера на R1;](readme.md#Настройка-и-проверка-состояния-DHCPv6-сервера-на-R1)
   5. [Настройка и проверка DHCPv6 Relay на R2;](readme.md#Настройка-и-проверка-DHCPv6-Relay-на-R2)


###  Создание сети и настройка основных параметров устройства
#### S1

~~~
Switch>
Switch>
Switch>en
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#
Switch(config)#
Switch(config)#
Switch(config)#no ip domain-l
Switch(config)#hostn S1
S1(config)#ip domain-n s1.dom.local
S1(config)#cr key gen r
The name for the keys will be: S1.s1.dom.local
Choose the size of the key modulus in the range of 360 to 4096 for your
  General Purpose Keys. Choosing a key modulus greater than 512 may take
  a few minutes.

How many bits in the modulus [512]: 2048
% Generating 2048 bit RSA keys, keys will be non-exportable...[OK]

S1(config)#ip ssh v 2
*Mar 1 0:6:38.25: %SSH-5-ENABLED: SSH 1.99 has been enabled
S1(config)#ip s t 60
% Ambiguous command: "ip s t 60"
S1(config)#ip ss
S1(config)#ip ssh t
S1(config)#ip ssh time-out 60
S1(config)#
S1(config)#
S1(config)#
S1(config)#ip ss au
% Incomplete command.
S1(config)#ip ss au
S1(config)#ip ss authentication-retries 
% Incomplete command.
S1(config)#ip ss authentication-retries 
S1(config)#ip ssh authentication-retries 
% Incomplete command.
S1(config)#ip ssh authentication-retries  2
S1(config)#
S1(config)#
S1(config)#
S1(config)#user
S1(config)#username admin pri 15 sec Adm1nP@55
S1(config)#en sec class
% Ambiguous command: "en sec class"
S1(config)#en se
S1(config)#en
S1(config)#en?
enable  end  
S1(config)#ena
S1(config)#enable se class
S1(config)#
S1(config)#
S1(config)#
S1(config)#
S1(config)#
S1(config)#in con 0
              ^
% Invalid input detected at '^' marker.
	
S1(config)#lin con 0
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#logg
S1(config-line)#logging 
S1(config-line)#logging synchronous 
S1(config-line)#pass cisco
S1(config-line)#login
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#li vty 0 4
S1(config-line)#pass cisco
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#login loc
S1(config-line)#tr
S1(config-line)#transport in ssh
S1(config-line)#edn
                 ^
% Invalid input detected at '^' marker.
	
S1(config-line)#end
S1#
*Mar 01 00:08:54.004: %SYS-5-CONFIG_I: Configured from console by console
S1#
S1#
S1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
S1(config)#
S1(config)#
S1(config)#
S1(config)#se pass en
                   ^
% Invalid input detected at '^' marker.
	
S1(config)#se pass en
S1(config)#se pas
S1(config)#se password-encryption 
S1(config)#
S1(config)#
S1(config)#banner motd #WARNING: Unauthorized access is prohibited! #
S1(config)#
S1(config)#
S1(config)#
S1(config)#int ra fa0/0-4
interface range not validated - command rejected
S1(config)#int ra
S1(config)#int range fa0/1-4
S1(config-if-range)#shut
S1(config-if-range)#
*Mar 01 00:10:44.191: %LINK-5-CHANGED: Interface FastEthernet0/1, changed state to administratively down
*Mar 01 00:10:44.191: %LINK-5-CHANGED: Interface FastEthernet0/2, changed state to administratively down
*Mar 01 00:10:44.191: %LINK-5-CHANGED: Interface FastEthernet0/3, changed state to administratively down
*Mar 01 00:10:44.191: %LINK-5-CHANGED: Interface FastEthernet0/4, changed state to administratively down
S1(config-if-range)#int range fa0/7-24
S1(config-if-range)#shu
S1(config-if-range)#
*Mar 01 00:11:00.672: %LINK-5-CHANGED: Interface FastEthernet0/7, changed state to administratively down
*Mar 01 00:11:00.672: %LINK-5-CHANGED: Interface FastEthernet0/8, changed state to administratively down
*Mar 01 00:11:00.672: %LINK-5-CHANGED: Interface FastEthernet0/9, changed state to administratively down
*Mar 01 00:11:00.672: %LINK-5-CHANGED: Interface FastEthernet0/10, changed state to administratively down
*Mar 01 00:11:00.672: %LINK-5-CHANGED: Interface FastEthernet0/11, changed state to administratively down
*Mar 01 00:11:00.672: %LINK-5-CHANGED: Interface FastEthernet0/12, changed state to administratively down
*Mar 01 00:11:00.672: %LINK-5-CHANGED: Interface FastEthernet0/13, changed state to administratively down
*Mar 01 00:11:00.672: %LINK-5-CHANGED: Interface FastEthernet0/14, changed state to administratively down
*Mar 01 00:11:00.672: %LINK-5-CHANGED: Interface FastEthernet0/15, changed state to administratively down
*Mar 01 00:11:00.672: %LINK-5-CHANGED: Interface FastEthernet0/16, changed state to administratively down
*Mar 01 00:11:00.672: %LINK-5-CHANGED: Interface FastEthernet0/17, changed state to administratively down
*Mar 01 00:11:00.672: %LINK-5-CHANGED: Interface FastEthernet0/18, changed state to administratively down
*Mar 01 00:11:00.672: %LINK-5-CHANGED: Interface FastEthernet0/19, changed state to administratively down
*Mar 01 00:11:00.672: %LINK-5-CHANGED: Interface FastEthernet0/20, changed state to administratively down
*Mar 01 00:11:00.672: %LINK-5-CHANGED: Interface FastEthernet0/21, changed state to administratively down
*Mar 01 00:11:00.672: %LINK-5-CHANGED: Interface FastEthernet0/22, changed state to administratively down
*Mar 01 00:11:00.672: %LINK-5-CHANGED: Interface FastEthernet0/23, changed state to administratively down
*Mar 01 00:11:00.672: %LINK-5-CHANGED: Interface FastEthernet0/24, changed state to administratively down
S1(config-if-range)#int range gi0/1-2
S1(config-if-range)#shut
S1(config-if-range)#
*Mar 01 00:11:14.803: %LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to administratively down
*Mar 01 00:11:14.803: %LINK-5-CHANGED: Interface GigabitEthernet0/2, changed state to administratively down
S1(config-if-range)#end
S1#
*Mar 01 00:11:16.909: %SYS-5-CONFIG_I: Configured from console by console
S1#
S1#
S1#co ru star
% Ambiguous command: "co ru star"
S1#co
S1#cop
S1#cop ru sta
Destination filename [startup-config]? 
Building configuration...
[OK]
S1#
~~~

#### R1
~~~
Router>en
Router# conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#
Router(config)#ip domain-l
Router(config)#sdas
                ^
% Invalid input detected at '^' marker.
	
Router(config)#dz
                ^
% Invalid input detected at '^' marker.
	
Router(config)#xz
               ^
% Invalid input detected at '^' marker.
	
Router(config)#z
               ^
% Invalid input detected at '^' marker.
	
Router(config)# 
Router(config)#end
Router#
*Mar 01 00:25:37.427: %SYS-5-CONFIG_I: Configured from console by console
Router#asd
Translating "asd"...domain server (255.255.255.255)
% Unknown command or computer name, or unable to find computer address

Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#
Router(config)#
Router(config)#no ip domain-l
Router(config)#
Router(config)#
Router(config)#host R1
R1(config)#ip domain-n r1.dom.local
R1(config)#cr k g r
The name for the keys will be: R1.r1.dom.local
Choose the size of the key modulus in the range of 360 to 4096 for your
  General Purpose Keys. Choosing a key modulus greater than 512 may take
  a few minutes.

How many bits in the modulus [512]: 2048
% Generating 2048 bit RSA keys, keys will be non-exportable...[OK]

R1(config)#
*Mar 1 0:29:27.384: %SSH-5-ENABLED: SSH 1.99 has been enabled
R1(config)#
R1(config)#
R1(config)#ip ss v2
                  ^
% Invalid input detected at '^' marker.
	
R1(config)#ip ss v 2
R1(config)#
R1(config)#
R1(config)#
R1(config)#ip ss t 60
R1(config)#
R1(config)#
R1(config)#ip ss a 2
R1(config)#use
R1(config)#username admin pri 15 sec Adm1nP@55
R1(config)#
R1(config)#
R1(config)#
R1(config)#
R1(config)#ena sec class
R1(config)#
R1(config)#
R1(config)#
R1(config)#lin con 0
R1(config-line)#logg
R1(config-line)#logging s
R1(config-line)#logging synchronous 
R1(config-line)#
R1(config-line)#
R1(config-line)#pass cisco
R1(config-line)#
R1(config-line)#
R1(config-line)#login
R1(config-line)#
R1(config-line)#
R1(config-line)#lin vty 0 5
R1(config-line)#pass cisco
R1(config-line)#
R1(config-line)#login loc
R1(config-line)#
R1(config-line)#
R1(config-line)#
R1(config-line)#
R1(config-line)#tra in ssh
R1(config-line)#
R1(config-line)#
R1(config-line)#
R1(config-line)#
R1(config-line)#exit
R1(config)#
R1(config)#
R1(config)#
R1(config)#ser pass
R1(config)#
R1(config)#
R1(config)#
R1(config)#banner motd #WARNING: Unauthorized access is prohibited! #
R1(config)#
R1(config)#
R1(config)#ipv6 ?
  access-list      Configure access lists
  cef              Cisco Express Forwarding
  dhcp             Configure Ipv6 DHCP
  general-prefix   Configure a general IPv6 prefix
  host             Configure static hostnames
  local            Specify local options
  nat              NAT-PT Configuration commands
  neighbor         Neighbor
  route            Configure static routes
  router           Enable an IPV6 routing process
  unicast-routing  Enable unicast routing
R1(config)#ipv6 u
R1(config)#ipv6 unicast-routing 
R1(config)#end
R1#
*Mar 01 00:31:17.019: %SYS-5-CONFIG_I: Configured from console by console
R1#cop ru st
Destination filename [startup-config]? 
Building configuration...
[OK]
~~~



#### R2
~~~
R2(config)#
R2(config)#ip domain-l
R2(config)#
R2(config)#
R2(config)#no ip domain-n r2.dom.local
R2(config)#cryp k g r
The name for the keys will be: R2.r2.dom.local
Choose the size of the key modulus in the range of 360 to 4096 for your
  General Purpose Keys. Choosing a key modulus greater than 512 may take
  a few minutes.

How many bits in the modulus [512]: 2048
% Generating 2048 bit RSA keys, keys will be non-exportable...[OK]

R2(config)#
*Mar 1 0:15:30.408: %SSH-5-ENABLED: SSH 1.99 has been enabled
R2(config)#
R2(config)#
R2(config)#
R2(config)#
R2(config)#ip ssh v2
                   ^
% Invalid input detected at '^' marker.
	
R2(config)#ip ssh v 2
R2(config)#
R2(config)#
R2(config)#ip ss t 60
R2(config)#ip ss au 2
R2(config)#user
R2(config)#username admin pri 15 sec Adm1nP@55
R2(config)#
R2(config)#
R2(config)#en sec class
% Ambiguous command: "en sec class"
R2(config)#ena sec class
R2(config)#
R2(config)#
R2(config)#
R2(config)#
R2(config)#lin con 0
R2(config-line)#
R2(config-line)#
R2(config-line)#
R2(config-line)#
R2(config-line)#
R2(config-line)#logg s
R2(config-line)#pass cisco
R2(config-line)#
R2(config-line)#
R2(config-line)#
R2(config-line)#login
R2(config-line)#
R2(config-line)#
R2(config-line)#
R2(config-line)#lin vty 0 4
R2(config-line)#pass cisco
R2(config-line)#
R2(config-line)#
R2(config-line)#
R2(config-line)#login lov
                        ^
% Invalid input detected at '^' marker.
	
R2(config-line)#login loc
R2(config-line)#
R2(config-line)#
R2(config-line)#tra in ssh
R2(config-line)#end
R2#
*Mar 01 00:16:59.598: %SYS-5-CONFIG_I: Configured from console by console
R2#
R2#
R2#
R2#conf 
Configuring from terminal, memory, or network [terminal]? 
Enter configuration commands, one per line.  End with CNTL/Z.
R2(config)#
R2(config)#
R2(config)#
R2(config)#se pass
% Ambiguous command: "se pass"
R2(config)#ser pass
R2(config)#
R2(config)#
R2(config)#
R2(config)#banner motd #WARNING: Unauthorized access is prohibited! #
R2(config)#
R2(config)#
R2(config)#
R2(config)#
R2(config)#?
Configure commands:
  aaa                Authentication, Authorization and Accounting.
  access-list        Add an access list entry
  banner             Define a login banner
  bba-group          Configure BBA Group
  boot               Modify system boot parameters
  cdp                Global CDP configuration subcommands
  class-map          Configure Class Map
  clock              Configure time-of-day clock
  config-register    Define the configuration register
  crypto             Encryption module
  default            Set a command to its defaults
  do                 To run exec commands in config mode
  dot11              IEEE 802.11 config commands
  enable             Modify enable password parameters
  end                Exit from configure mode
  exit               Exit from configure mode
  flow               Global Flow configuration subcommands
  hostname           Set system's network name
  interface          Select an interface to configure
  ip                 Global IP configuration subcommands
  ipv6               Global IPv6 configuration commands
  key                Key management
  license            Configure license features
  line               Configure a terminal line
  lldp               Global LLDP configuration subcommands
  logging            Modify message logging facilities
  login              Enable secure login checking
  mac-address-table  Configure the MAC address table
  no                 Negate a command or set its defaults
  ntp                Configure NTP
  parser             Configure parser
  policy-map         Configure QoS Policy Map
  port-channel       EtherChannel configuration
  priority-list      Build a priority list
  privilege          Command privilege parameters
  queue-list         Build a custom queue list
  router             Enable a routing process
  secure             Secure image and configuration archival commands
  security           Infra Security CLIs
  service            Modify use of network based services
  snmp-server        Modify SNMP engine parameters
  spanning-tree      Spanning Tree Subsystem
  tacacs-server      Modify TACACS query parameters
  username           Establish User Name Authentication
  vpdn               Virtual Private Dialup Network
  vpdn-group         VPDN group configuration
R2(config)#cdp ?
  run  Enable CDP
R2(config)#sd
R2(config)#sd?
% Unrecognized command
R2(config)#ipv6
R2(config)#ipv6 ?
  access-list      Configure access lists
  cef              Cisco Express Forwarding
  dhcp             Configure Ipv6 DHCP
  general-prefix   Configure a general IPv6 prefix
  host             Configure static hostnames
  local            Specify local options
  nat              NAT-PT Configuration commands
  neighbor         Neighbor
  route            Configure static routes
  router           Enable an IPV6 routing process
  unicast-routing  Enable unicast routing
R2(config)#ipv6?
ipv6  
R2(config)#ipv6 ro
R2(config)#ipv6 rou
R2(config)#ipv6 rou?
route  router  
R2(config)#ipv6 router
% Incomplete command.
R2(config)#ipv6 router
R2(config)#ipv6 router ?
  eigrp  Enhanced Interior Gateway Routing Protocol (EIGRP)
  ospf   Open Shortest Path First (OSPF)
  rip    IPv6 Routing Information Protocol (RIPv6)
R2(config)#ipv6 route ?
  X:X:X:X::X/<0-128>  IPv6 prefix
R2(config)#
R2(config)#
R2(config)#
R2(config)#ipv6 unicast-routing
R2(config)#
R2(config)#
R2(config)#
R2(config)#end
R2#
*Mar 01 00:23:40.280: %SYS-5-CONFIG_I: Configured from console by console
R2#
R2#cop r s
% Ambiguous command: "cop r s"
R2#cop ra
R2#cop ra?
% Unrecognized command
R2#cop?
copy  
R2#cop
R2#copy r
R2#copy running-config s?
scp:  startup-config  
R2#copy running-config s
R2#copy running-config st
R2#copy running-config startup-config 
Destination filename [startup-config]? 
Building configuration...
~~~
