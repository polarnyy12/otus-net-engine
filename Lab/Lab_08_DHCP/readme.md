# Настройка DHCPv4.
## Топология:

![](topology.png)



## Таблица адресации.

| Устройство   | Интерфейс   | IP-адрес              | Маска подсети         | Шлюз по умолчанию |
|-------------:|:------------|----------------------:|----------------------:|------------------:|
| R1           | e0/0        | 10.0.0.1              | 255.255.255.252       | 10.0.0.2          | 
|              | e0/1        |                       |                       |                   | 
|              | e0/1.100    | 10.0.100.1            | 255.255.255.192       |                   | 
|              | e0/1.200    | 10.0.200.1            | 255.255.255.224       |                   | 
|              | e0/1.1000   |                       |                       |                   |
| R2           | e0/0        | 10.0.0.2              | 255.255.255.252       | 10.0.0.1          | 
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


##  Создание сети и настройка основных параметров устройства


### Произведите базовую настройку маршрутизаторов


#### R1:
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

#### R2:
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


### Настройка маршрутизации между сетями VLAN на маршрутизаторе R1

#### R1:
~~~
R1>en
Password: 
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#
R1(config)#
R1(config)#int e0/1
R1(config-if)#no sh
R1(config-if)#int e0/1
*Dec 29 18:11:58.606: %LINK-3-UPDOWN: Interface Ethernet0/1, changed state to up
*Dec 29 18:11:59.610: %LINEPROTO-5-UPDOWN: Line protocol on Interface Ethernet0/1, changed state to up
R1(config-if)#int e0/1.100
R1(config-subif)#ip add
R1(config-subif)#ip address 10.0.100.1 255.255.255.192

% Configuring IP routing on a LAN subinterface is only allowed if that 
subinterface is already configured as part of an IEEE 802.10, IEEE 802.1Q, 
or ISL vLAN.

R1(config-subif)#?                                    
Interface configuration commands:
  aaa              Authentication, Authorization and Accounting.
  arp              Set arp type (arpa, probe, snap), timeout, log options or
                   packet priority
  backup           Modify backup parameters
  bandwidth        Set bandwidth informational parameter
  bfd              BFD interface configuration commands
  bgp-policy       Apply policy propagated by bgp community string
  bridge-group     Transparent bridging interface parameters
  cdp              CDP interface subcommands
  clns             CLNS interface subcommands
  crypto           Encryption/Decryption commands
  cts              Configure Cisco Trusted Security
  cws              Configure Cloud Web Security
  decnet           Interface DECnet config commands
  default          Set a command to its defaults
  delay            Specify interface throughput delay
  description      Interface specific description
  dlsw             DLSw interface subcommands
  dspu             Down Stream PU
  encapsulation    Set encapsulation type for an interface
  eou              EAPoUDP Interface Configuration Commands
  ethernet         Ethernet interface parameters
  exit             Exit from interface configuration mode
  fhrp             Configure FHRP
  flow-sampler     Attach flow sampler to the interface
  fras             DLC Switch Interface Command
  glbp             Gateway Load Balancing Protocol interface commands
  h323-gateway     Configure H323 Gateway
  ip               Interface Internet Protocol config commands
  ipv6             IPv6 interface subcommands
  isis             IS-IS commands
  iso-igrp         ISO-IGRP interface subcommands
  keepalive        Enable keepalive
  lat              LAT commands
  lisp             Locator/ID Separation Protocol
  llc2             LLC2 Interface Subcommands
  lldp             LLDP interface subcommands
  logging          Configure logging for interface
  mace             Measurement Aggregation and Correlation Engine
  mpls             Configure MPLS interface parameters
  mtu              Set the interface Maximum Transmission Unit (MTU)
  nat64            NAT64 interface commands
  netbios          Use a defined NETBIOS access list or enable name-caching
  no               Negate a command or set its defaults
  ntp              Configure NTP
  onep             Configure onep settings
  ospfv3           OSPFv3 interface commands
  performance      Global performance monitor configuration
  pppoe            pppoe interface subcommands
  pppoe-client     pppoe client
  rate-limit       Rate Limit
  redundancy       RG redundancy interface config
  routing          Per-interface routing configuration
  service-policy   Configure CPL Service Policy
  service-routing  Service Routing in Interface Mode
  shutdown         Shutdown the selected interface
  sna              SNA pu configuration
  snapshot         Configure snapshot support on the interface
  snmp             Modify SNMP interface parameters
  source           Get config from another source
  srlg             Interface Shared Risk Link Group config commands
  standby          HSRP interface configuration commands
  tarp             TARP interface subcommands
  timeout          Define timeout values for this interface
  topology         Configure routing topology on the interface
  user-group       Interface-User-group Association
  vrf              VPN Routing/Forwarding parameters on the interface
          
R1(config-subif)#en
R1(config-subif)#encapsulation ?
  dot1Q  IEEE 802.1Q Virtual LAN

R1(config-subif)#encapsulation d
R1(config-subif)#encapsulation dot1Q ?
  <1-4094>  IEEE 802.1Q VLAN ID

R1(config-subif)#encapsulation dot1Q 100
R1(config-subif)#encapsulation dot1Q ?  
  <1-4094>  IEEE 802.1Q VLAN ID

R1(config-subif)#encapsulation dot1Q 100     
R1(config-subif)#ip address 10.0.100.1 255.255.255.192
R1(config-subif)#int e0/1.200                         
R1(config-subif)#encapsulation dot1Q 200              
R1(config-subif)#ip address 10.0.200.1 255.255.255.224
R1(config-subif)#int e0/1.1000                        
R1(config-subif)#encapsulation dot1Q 1000             
R1(config-subif)#int e0/1.100                         
R1(config-subif)#?
Interface configuration commands:
  aaa              Authentication, Authorization and Accounting.
  arp              Set arp type (arpa, probe, snap), timeout, log options or
                   packet priority
  backup           Modify backup parameters
  bandwidth        Set bandwidth informational parameter
  bfd              BFD interface configuration commands
  bgp-policy       Apply policy propagated by bgp community string
  bridge-group     Transparent bridging interface parameters
  cdp              CDP interface subcommands
  clns             CLNS interface subcommands
  crypto           Encryption/Decryption commands
  cts              Configure Cisco Trusted Security
  cws              Configure Cloud Web Security
  decnet           Interface DECnet config commands
  default          Set a command to its defaults
  delay            Specify interface throughput delay
  description      Interface specific description
  dlsw             DLSw interface subcommands
  dspu             Down Stream PU
  encapsulation    Set encapsulation type for an interface
  eou              EAPoUDP Interface Configuration Commands
  ethernet         Ethernet interface parameters
  exit             Exit from interface configuration mode
  fhrp             Configure FHRP
  flow-sampler     Attach flow sampler to the interface
  fras             DLC Switch Interface Command
  glbp             Gateway Load Balancing Protocol interface commands
  h323-gateway     Configure H323 Gateway
  ip               Interface Internet Protocol config commands
  ipv6             IPv6 interface subcommands
  isis             IS-IS commands
  iso-igrp         ISO-IGRP interface subcommands
  keepalive        Enable keepalive
  lat              LAT commands
  lisp             Locator/ID Separation Protocol
  llc2             LLC2 Interface Subcommands
  lldp             LLDP interface subcommands
  logging          Configure logging for interface
  mace             Measurement Aggregation and Correlation Engine
  mpls             Configure MPLS interface parameters
  mtu              Set the interface Maximum Transmission Unit (MTU)
  nat64            NAT64 interface commands
  netbios          Use a defined NETBIOS access list or enable name-caching
  no               Negate a command or set its defaults
          
*Dec 29 18:16:09.535: %SYS-5-CONFIG_I: Configured from console by console
R1#en          
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#int e0/1.100 
R1(config-subif)#description clients
R1(config-subif)#int e0/1.200                         
R1(config-subif)#description managers
R1(config-subif)#int e0/1.1000           
R1(config-subif)#description native  
R1(config-subif)#int e0/1.1000     
R1(config-subif)#no sh
R1(config-subif)#int e0/1.200        
R1(config-subif)#no shu
R1(config-subif)#int e0/1.100        
R1(config-subif)#no shu
R1(config-subif)#
R1(config-subif)#
R1(config-subif)#end
R1#sh 
*Dec 29 18:17:53.596: %SYS-5-CONFIG_I: Configured from console by console
R1#sh int
R1#sh interfaces ?
  Async              Async interface
  Auto-Template      Auto-Template interface
  BVI                Bridge-Group Virtual Interface
  CDMA-Ix            CDMA Ix interface
  CTunnel            CTunnel interface
  Dialer             Dialer interface
  Ethernet           IEEE 802.3
  GMPLS              MPLS interface
  LISP               Locator/ID Separation Protocol Virtual Interface
  LongReachEthernet  Long-Reach Ethernet interface
  Loopback           Loopback interface
  Lspvif             LSP virtual interface
  MFR                Multilink Frame Relay bundle interface
  Multilink          Multilink-group interface
  Null               Null interface
  Tunnel             Tunnel interface
  Vif                PGM Multicast Host interface
  Virtual-PPP        Virtual PPP interface
  Virtual-Template   Virtual Template interface
  Virtual-TokenRing  Virtual TokenRing
  accounting         Show interface accounting
  counters           Show interface counters
  crb                Show interface routing/bridging info
  dampening          Show interface dampening info
  description        Show interface description
  history            Show interface history
  irb                Show interface routing/bridging info
  mac-accounting     Show interface MAC accounting info
  mpls-exp           Show interface MPLS experimental accounting info
  precedence         Show interface precedence accounting info
  rate-limit         Show interface rate-limit info
  stats              Show interface packets & octets, in & out, by switching
                     path
  summary            Show interface summary
  switching          Show interface switching
  vmi                Virtual Multipoint Interface
  |                  Output modifiers
  <cr>

R1#sh interfaces sum

 *: interface is up
 IHQ: pkts in input hold queue     IQD: pkts dropped from input queue
 OHQ: pkts in output hold queue    OQD: pkts dropped from output queue
 RXBS: rx rate (bits/sec)          RXPS: rx rate (pkts/sec)
 TXBS: tx rate (bits/sec)          TXPS: tx rate (pkts/sec)
 TRTL: throttle count

  Interface                   IHQ       IQD       OHQ       OQD      RXBS      RXPS      TXBS      TXPS      TRTL
-----------------------------------------------------------------------------------------------------------------
  Ethernet0/0                   0         0         0         0         0         0         0         0         0
* Ethernet0/1                   0         0         0         0         0         0         0         0         0
* Ethernet0/1.100               -         -         -         -         -         -         -         -         -
* Ethernet0/1.200               -         -         -         -         -         -         -         -         -
* Ethernet0/1.1000              -         -         -         -         -         -         -         -         -
  Ethernet0/2                   0         0         0         0         0         0         0         0         0
          
  Interface                   IHQ       IQD       OHQ       OQD      RXBS      RXPS      TXBS      TXPS      TRTL
-----------------------------------------------------------------------------------------------------------------
  Ethernet0/3                   0         0         0         0         0         0         0         0         0
NOTE:No separate counters are maintained for subinterfaces
     Hence Details of subinterface are not shown
R1#
R1#sh ip   
R1#sh ip inte
R1#sh ip interface ?
  Async              Async interface
  Auto-Template      Auto-Template interface
  BVI                Bridge-Group Virtual Interface
  CDMA-Ix            CDMA Ix interface
  CTunnel            CTunnel interface
  Dialer             Dialer interface
  Ethernet           IEEE 802.3
  GMPLS              MPLS interface
  LISP               Locator/ID Separation Protocol Virtual Interface
  LongReachEthernet  Long-Reach Ethernet interface
  Loopback           Loopback interface
  Lspvif             LSP virtual interface
  MFR                Multilink Frame Relay bundle interface
  Multilink          Multilink-group interface
  Null               Null interface
  Tunnel             Tunnel interface
  Vif                PGM Multicast Host interface
  Virtual-PPP        Virtual PPP interface
  Virtual-Template   Virtual Template interface
  Virtual-TokenRing  Virtual TokenRing
  brief              Brief summary of IP status and configuration
  vmi                Virtual Multipoint Interface

R1#sh ip interface brie
Interface                  IP-Address      OK? Method Status                Protocol
Ethernet0/0                unassigned      YES unset  administratively down down    
Ethernet0/1                unassigned      YES unset  up                    up      
Ethernet0/1.100            10.0.100.1      YES manual up                    up      
Ethernet0/1.200            10.0.200.1      YES manual up                    up      
Ethernet0/1.1000           unassigned      YES unset  up                    up      
Ethernet0/2                unassigned      YES unset  administratively down down    
Ethernet0/3                unassigned      YES unset  administratively down down    
R1#
*Dec 29 18:20:43.276: %SYS-5-CONFIG_I: Configured from console by console
R1#
R1#
R1#
R1#cop ru st
Destination filename [startup-config]? 
Building configuration...
[OK]
R1#
~~~
### Настройте G0/1 на R2, затем G0/0/0 и статическую маршрутизацию для обоих маршрутизаторов

#### R1:
~~~
R1#ping 10.0.0.2
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.0.0.2, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/1/1 ms
R1#ping 10.0.0.1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.0.0.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 4/4/4 ms
R1#ping 10.0.1.1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.0.1.1, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)
R1#conf t       
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#ip ro
R1(config)#ip rout?
route  routing  
R1(config)#ip route 0.0.0.0 0.0.0.0  10.0.0.2        
R1(config)#end
R1#
R1#ping 10.0.0.1
*Dec 29 18:47:45.076: %SYS-5-CONFIG_I: Configured from console by console
R1#ping 10.0.0.2
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.0.0.2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/1 ms
R1#ping 10.0.0.2
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.0.0.2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/1 ms
R1#                                  
R1#
R1#end
Translating "end"

Translating "end"

% Bad IP address or host name
% Unknown command or computer name, or unable to find computer address
R1#cop run st
Destination filename [startup-config]? 
Building configuration...
[OK]
R1#
R1#
R1#ping 10.0.1.1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.0.1.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/1 ms
R1#

~~~

#### R2:
~~~
R2>
R2>
R2>en
Password: 
R2#
R2#
R2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R2(config)#int e0/3
R2(config-if)#ip add 10.0.1.1 255.255.255.240
R2(config-if)#
R2(config-if)#int e0/0                       
R2(config-if)#ip add 10.0.0.2 255.255.255.252
R2(config)#ip route 0.0.0.0 0.0.0.0 10.0.0.1
R2(config)#
~~~

### Настройте базовые параметры каждого коммутатора
#### S1:

~~~
Press RETURN to get started!


*Dec 30 16:38:11.341: %SPANTREE-5-EXTENDED_SYSID: Extended SysId enabled for type vlan
*Dec 30 16:38:11.519: %SYS-5-RESTART: System restarted --
Cisco IOS Software, Linux Software (I86BI_LINUXL2-ADVENTERPRISEK9-M), Version 15.2(CML_NIGHTLY_20150703)FLO_DSGS7, EARLY DEPLOYMENT DEVELOPMENT BUILD, synce
d to  DSGS_PI5_POSTCOLLAPSE_TEAM_TRACK_CLONE
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2015 by Cisco Systems, Inc.
Compiled Sat 04-Jul-15 01:30 by mmen
*Dec 30 16:38:13.056: %LINK-3-UPDOWN: Interface Ethernet0/0, changed state to up
*Dec 30 16:38:13.068: %LINK-3-UPDOWN: Interface Ethernet0/1, changed state to up
*Dec 30 16:38:13.078: %LINK-3-UPDOWN: Interface Ethernet0/2, changed state to up
*Dec 30 16:38:13.090: %LINK-3-UPDOWN: Interface Ethernet0/3, changed state to up
*Dec 30 16:38:14.056: %LINEPROTO-5-UPDOWN: Line protocol on Interface Ethernet0/0, changed state to up
*Dec 30 16:38:14.072: %LINEPROTO-5-UPDOWN: Line protocol on Interface Ethernet0/1, changed state to up
*Dec 30 16:38:14.082: %LINEPROTO-5-UPDOWN: Line protocol on Interface Ethernet0/2, changed state to up
*Dec 30 16:38:14.094: %LINEPROTO-5-UPDOWN: Line protocol on Interface Ethernet0/3, changed state to up
Switch>
Switch>en
Switch#conf 
Configuring from terminal, memory, or network [terminal]? 
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#
Switch(config)#no ip dom
Switch(config)#no ip domain-loo
Switch(config)#en sec class
Switch(config)#lin con 0
Switch(config-line)#log s
% Ambiguous command:  "log s"
Switch(config-line)#logg s
Switch(config-line)#
Switch(config-line)#
Switch(config-line)#pass cisco
Switch(config-line)#logi
Switch(config-line)#
Switch(config-line)#
Switch(config-line)#lin v 0 4
Switch(config-line)#
Switch(config-line)#
Switch(config-line)#pass cisco
Switch(config-line)#
Switch(config-line)#
Switch(config-line)#logi
Switch(config-line)#exit
Switch(config)#ser pass e
                        ^
% Invalid input detected at '^' marker.

Switch(config)#ser pass  
Switch(config)#banner motd # WARNING: Unauthorized access is prohibited! #
Switch(config)#clo
Switch(config)#clock ?
  calendar-valid  Calendar time is authoritative
  summer-time     Configure summer (daylight savings) time
  timezone        Configure time zone

Switch(config)#clock tim
Switch(config)#clock timezone ?
  WORD  name of time zone

Switch(config)#clock timezone msk +3
Switch(config)#
*Dec 30 16:40:42.593: %SYS-6-CLOCKUPDATE: System clock has been updated from 16:40:42 UTC Wed Dec 30 2026 to 19:40:42 msk Wed Dec 30 2026, configured from c
onsole by console.
Switch(config)#
Switch(config)#
Switch(config)#end
Switch#w
*Dec 30 16:40:48.810: %SYS-5-CONFIG_I: Configured from console by console
Switch#cop ru st
Destination filename [startup-config]? 
Building configuration...
Compressed configuration from 920 bytes to 671 bytes[OK]
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#
Switch(config)#
Switch(config)#hostn S1
S1(config)#end
S1#
*Dec 30 16:41:10.461: %SYS-5-CONFIG_I: Configured from console by console
S1#cop ru st
Destination filename [startup-config]? 
Building configuration...
Compressed configuration from 916 bytes to 666 bytes[OK]
S1#
~~~

#### S2:

~~~
Switch>
Switch>en
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#
Switch(config)#
Switch(config)#no ip do
Switch(config)#no ip domain-l
% Ambiguous command:  "no ip domain-l"
Switch(config)#no ip domain-lo
Switch(config)#
Switch(config)#
Switch(config)#
Switch(config)#host S2
S2(config)#en sec class
S2(config)#lin con 0
S2(config-line)#
S2(config-line)#
S2(config-line)#logg s
S2(config-line)#pass cisco
S2(config-line)#logi
S2(config-line)#lin v 0 4 
S2(config-line)#
S2(config-line)#
S2(config-line)#pass cisc
S2(config-line)#pass cisco
S2(config-line)#
S2(config-line)#
S2(config-line)#logi
S2(config-line)#exit
S2(config)#
S2(config)#
S2(config)#ser pas
S2(config)#banner motd # WARNING: Unauthorized access is prohibited! #
S2(config)#
S2(config)#
S2(config)#clock timezone ?
  WORD  name of time zone

S2(config)#clock timezone MSK
S2(config)#clock timezone MSK 
S2(config)#clock timezone Moscow ?
  <-23 - 23>  Hours offset from UTC

S2(config)#clock timezone Moscow +3
S2(config)#
Dec 30 16:50:42.214: %SYS-6-CLOCKUPDATE: System clock has been updated from 16:50:42 UTC Wed Dec 30 2026 to 19:50:42 Moscow Wed Dec 30 2026, configured from
 console by console.
S2(config)#
S2(config)#
S2(config)#end
S2#
S2#cop
Dec 30 16:51:01.436: %SYS-5-CONFIG_I: Configured from console by console
S2#cop ru st
Destination filename [startup-config]? 
Building configuration...
Compressed configuration from 1006 bytes to 730 bytes[OK]
S2#
~~~

### Создайте сети VLAN на коммутаторе S1
~~~
Password: 
Password: 
S1>en
Password: 
S1#
S1#
S1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
S1(config-if)#int vlan 200
S1(config-if)#
S1(config-if)#
S1(config-if)#ip add 10.0.200.2 255.255.255.224
S1(config-if)#no shut
S1(config-if)#exit
S1(config)#
S1(config)#
S1(config)#i
*Dec 30 17:00:01.528: %LINK-3-UPDOWN: Interface Vlan200, changed state to down
S1(config)#ip de
S1(config)#ip de?
default-gateway  default-network  device  

S1(config)#ip defa
S1(config)#ip default-g
S1(config)#ip default-gateway 10.0.200.1
S1(config)#end
S1#
S1#cop r
*Dec 30 17:00:29.753: %SYS-5-CONFIG_I: Configured from console by console
S1#cop ru st
Destination filename [startup-config]? 
Building configuration...
Compressed configuration from 1048 bytes to 754 bytes[OK]
S1#
~~~
#### S2:
~~~

 WARNING: Unauthorized access is prohibited! 

User Access Verification

Password: 
S2>
S2>en
Password: 
S2#
S2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
S2(config)#
S2(config)#
S2(config)#int vl 1
S2(config-if)#?
Interface configuration commands:
  aaa                Authentication, Authorization and Accounting.
  access-expression  Build a bridge boolean access expression
  apollo             Apollo interface subcommands
  appletalk          Appletalk interface subcommands
  arp                Set arp type (arpa, probe, snap) or timeout or log options
  backup             Modify backup parameters
  bandwidth          Set bandwidth informational parameter
  bgp-policy         Apply policy propagated by bgp community string
  bridge-group       Transparent bridging interface parameters
  carrier-delay      Specify delay for interface transitions
  cdp                CDP interface subcommands
  clns               CLNS interface subcommands
  cmns               OSI CMNS
  crypto             Encryption/Decryption commands
  custom-queue-list  Assign a custom queue list to an interface
  dampening          Enable event dampening
  decnet             Interface DECnet config commands
  default            Set a command to its defaults
  delay              Specify interface throughput delay
  description        Interface specific description
  dlsw               DLSw interface subcommands
 --More-- 
Dec 30 17:02:39.111: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to down
  dot1q              dot1q interface configuration commands
  dspu               Down Stream PU
  ethernet           Ethernet interface parameters
  exit               Exit from interface configuration mode
  fair-queue         Enable Fair Queuing on an Interface
  fhrp               Configure FHRP
  flow-sampler       Attach flow sampler to the interface
  fras               DLC Switch Interface Command
  glbp               Gateway Load Balancing Protocol interface commands
  help               Description of the interactive help system
  history            Interface history histograms - 60 second, 60 minute and 72
                     hour
  hold-queue         Set hold queue depth
  ip                 Interface Internet Protocol config commands
  ipv6               IPv6 interface subcommands
  isis               IS-IS commands
  iso-igrp           ISO-IGRP interface subcommands
  l2protocol         Configure l2 control protocol processing
  lan-name           LAN Name command
  lat                LAT commands
  link               Interface link related commands
  llc2               LLC2 Interface Subcommands
  load-interval      Specify interval for load calculation for an interface
  locaddr-priority   Assign a priority group
  logging            Configure logging for interface
  loopback           Configure internal loopback on an interface
  mac-address        Manually set interface MAC address
  macro              Command macro
  metadata           Metadata Application
  mop                DEC MOP server commands
  mpls               Configure MPLS interface parameters
  mtu                Set the interface Maximum Transmission Unit (MTU)
  netbios            Use a defined NETBIOS access list or enable name-caching
  nmsp               NMSP interface configuration
  no                 Negate a command or set its defaults
  ntp                Configure NTP
  onep               Configure onep settings
  ospfv3             OSPFv3 interface commands
  priority-group     Assign a priority group to an interface
  random-detect      Enable Weighted Random Early Detection (WRED) on an
                     Interface
  rate-limit         Rate Limit
  routing            Per-interface routing configuration
  sap-priority       Assign a priority group
  service            Configure Ether Service
  service-policy     Configure CPL Service Policy
  service-routing    Service Routing in Interface Mode
  shutdown           Shutdown the selected interface
  smrp               Simple Multicast Routing Protocol interface subcommands
  sna                SNA pu configuration
  snapshot           Configure snapshot support on the interface
  snmp               Modify SNMP interface parameters
  source             Get config from another source
  spanning-tree      Spanning Tree Subsystem
  standby            HSRP interface configuration commands
  subscriber         Subscriber inactivity timeout value.
  tarp               TARP interface subcommands
  timeout            Define timeout values for this interface
  topology           Configure routing topology on the interface
  traffic-shape      Enable Traffic Shaping on an Interface or Sub-Interface
  vines              VINES interface subcommands
  vnet               Configure VNET interface options
  vrf                VPN Routing/Forwarding parameters on the interface
  vrrp               VRRP Interface configuration commands
  vtp                Enable VTP on this interface
  xconnect           Xconnect commands

S2(config-if)#ip add 10.0.1.2 255.255.255.240
S2(config-if)#no shut
S2(config-if)#exit
S2(config)#i
Dec 30 17:03:29.233: %LINK-3-UPDOWN: Interface Vlan1, changed state to up
Dec 30 17:03:30.236: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to up
S2(config)#ip def
S2(config)#ip default-g
S2(config)#ip default-gateway 10.0.1.1
S2(config)#end
S2#
S2#
Dec 30 17:03:58.225: %SYS-5-CONFIG_I: Configured from console by console
S2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
S2(config)#
S2(config)#int e0/1
S2(config-if)#shut
S2(config-if)#int e0/3
S2(config-if)#shut
Dec 30 17:04:17.127: %LINK-5-CHANGED: Interface Ethernet0/1, changed state to administratively down
Dec 30 17:04:18.131: %LINEPROTO-5-UPDOWN: Line protocol on Interface Ethernet0/1, changed state to down
S2(config-if)#shut
S2(config-if)#
S2(config-if)#
Dec 30 17:04:21.062: %LINK-5-CHANGED: Interface Ethernet0/3, changed state to administratively down
Dec 30 17:04:22.066: %LINEPROTO-5-UPDOWN: Line protocol on Interface Ethernet0/3, changed state to down
S2(config-if)#end
S2#c
Dec 30 17:04:27.781: %SYS-5-CONFIG_I: Configured from console by console
S2#cop ru st
Destination filename [startup-config]? 
Building configuration...
Compressed configuration from 1109 bytes to 804 bytes[OK]
S2#
~~~
#### Назначьте все неиспользуемые порты S1 VLAN Parking_Lot, настройте их для статического режима доступа и административно деактивируйте их
~~~
Press RETURN to get started.









 WARNING: Unauthorized access is prohibited! 

User Access Verification

Password: 
S1>en
Password: 
S1#sh v
S1#sh v?
version    vfi   vines  vlan
vlans      vnet  vrf    vrrp
vtemplate  vtp   

S1#sh vla
S1#sh vlan ?
  access-log    VACL Logging
  access-map    Vlan access-map
  brief         VTP all VLAN status in brief
  dot1q         Display dot1q parameters
  filter        VLAN filter information
  group         VLAN group(s) information
  id            VTP VLAN status by VLAN id
  ifindex       SNMP ifIndex
  internal      VLAN internal usage
  mtu           VLAN MTU information
  name          VTP VLAN status by VLAN name
  private-vlan  Private VLAN information
  summary       VLAN summary information
  |             Output modifiers
  <cr>

S1#sh vlan bri

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Et0/0, Et0/1, Et0/2, Et0/3
100  clients                          active    
200  managers                         active    
999  parking_lot                      active    
1000 native                           active    
1002 fddi-default                     act/unsup 
1003 token-ring-default               act/unsup 
1004 fddinet-default                  act/unsup 
1005 trnet-default                    act/unsup 
S1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
S1(config)#
S1(config)#
S1(config)#int ra e0/1-2
S1(config-if-range)#sw m a 
S1(config-if-range)#sw ?
  access         Set access mode characteristics of the interface
  autostate      Include or exclude this port from vlan link up calculation
  dot1q          Set interface dot1q properties
  host           Set port host
  mode           Set trunking mode of the interface
  nonegotiate    Device will not engage in negotiation protocol on this
                 interface
  port-security  Security related command 
  private-vlan   Set the private VLAN configuration
  protected      Configure an interface to be a protected port
  trunk          Set trunking characteristics of the interface
  voice          Voice appliance attributes
  <cr>

S1(config-if-range)#sw a ?
% Ambiguous command:  "sw a "
S1(config-if-range)#sw ac?
access  

S1(config-if-range)#sw ac ?
  vlan  Set VLAN when interface is in access mode

S1(config-if-range)#sw ac vla
S1(config-if-range)#sw ac vlan 999
S1(config-if-range)#shut
S1(config-if-range)#
S1(config-if-range)#
S1(config-if-range)#
S1(config-if-range)#end
S1#
*Dec 30 17:07:33.676: %LINK-5-CHANGED: Interface Ethernet0/1, changed state to administratively down
*Dec 30 17:07:33.676: %LINK-5-CHANGED: Interface Ethernet0/2, changed state to administratively down
*Dec 30 17:07:34.383: %SYS-5-CONFIG_I: Configured from console by console
*Dec 30 17:07:34.678: %LINEPROTO-5-UPDOWN: Line protocol on Interface Ethernet0/1, changed state to down
*Dec 30 17:07:34.678: %LINEPROTO-5-UPDOWN: Line protocol on Interface Ethernet0/2, changed state to down
S1#sh vlan bri

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Et0/0, Et0/3
100  clients                          active    
200  managers                         active    
999  parking_lot                      active    Et0/1, Et0/2
1000 native                           active    
1002 fddi-default                     act/unsup 
1003 token-ring-default               act/unsup 
1004 fddinet-default                  act/unsup 
1005 trnet-default                    act/unsup 
S1#
~~~

### Назначьте сети VLAN соответствующим интерфейсам коммутатора
#### S1:
~~~
S1#conf t 
Enter configuration commands, one per line.  End with CNTL/Z.
S1(config)#int e0/0
S1(config-if)#sw m t
Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.
S1(config-if)#?
Interface configuration commands:
  aaa                 Authentication, Authorization and Accounting.
  access-expression   Build a bridge boolean access expression
  access-session      Access Session specific Interface Configuration Commands
  apollo              Apollo interface subcommands
  arp                 Set arp type (arpa, probe, snap) or timeout or log
                      options
  backup              Modify backup parameters
  bandwidth           Set bandwidth informational parameter
  bfd                 BFD interface configuration commands
  bgp-policy          Apply policy propagated by bgp community string
  carrier-delay       Specify delay for interface transitions
  cdp                 CDP interface subcommands
  channel-group       Etherchannel/port bundling configuration
  channel-protocol    Select the channel protocol (LACP, PAgP)
  cmns                OSI CMNS
  crypto              Encryption/Decryption commands
  custom-queue-list   Assign a custom queue list to an interface
  dampening           Enable event dampening
  decnet              Interface DECnet config commands
  default             Set a command to its defaults
  delay               Specify interface throughput delay
  description         Interface specific description
  dlsw                DLSw interface subcommands
  dot1q               dot1q interface configuration commands
  dspu                Down Stream PU
  duplex              Configure duplex operation.
  ethernet            Ethernet interface parameters
  exit                Exit from interface configuration mode
  fair-queue          Enable Fair Queuing on an Interface
  flow-sampler        Attach flow sampler to the interface
  flowcontrol         Configure flow operation.
  fras                DLC Switch Interface Command
  help                Description of the interactive help system
  history             Interface history histograms - 60 second, 60 minute and
                      72 hour
  hold-queue          Set hold queue depth
  ip                  Interface Internet Protocol config commands
  ipv6                IPv6 interface subcommands
  isis                IS-IS commands
  iso-igrp            ISO-IGRP interface subcommands
  keepalive           Enable keepalive
  l2protocol          Configure l2 control protocol processing
  l2protocol-tunnel   Tunnel Layer2 protocols
  lacp                LACP interface subcommands
  lan-name            LAN Name command
  lat                 LAT commands
  link                Interface link related commands
  llc2                LLC2 Interface Subcommands
  lldp                LLDP interface subcommands
  load-interval       Specify interval for load calculation for an interface
  locaddr-priority    Assign a priority group
  location            Interface location information
  logging             Configure logging for interface
  loopback            Configure internal loopback on an interface
  mac                 MAC interface commands
  mac-address         Manually set interface MAC address
  macro               Command macro
  metadata            Metadata Application
  mop                 DEC MOP server commands
  mpls                Configure MPLS interface parameters
  mtu                 Set the interface Maximum Transmission Unit (MTU)
  netbios             Use a defined NETBIOS access list or enable name-caching
  nmsp                NMSP interface configuration
  no                  Negate a command or set its defaults
  onep                Configure onep settings
  ospfv3              OSPFv3 interface commands
  pagp                PAgP interface subcommands
          
S1(config-if)#sw ?
  access         Set access mode characteristics of the interface
  autostate      Include or exclude this port from vlan link up calculation
  dot1q          Set interface dot1q properties
  host           Set port host
  mode           Set trunking mode of the interface
  nonegotiate    Device will not engage in negotiation protocol on this
                 interface
  port-security  Security related command 
  private-vlan   Set the private VLAN configuration
  protected      Configure an interface to be a protected port
  trunk          Set trunking characteristics of the interface
  voice          Voice appliance attributes
  <cr>

S1(config-if)#sw d
S1(config-if)#sw dot1q ?
  ethertype  Set dot1q ethertype value

S1(config-if)#sw dot1q e
S1(config-if)#sw dot1q ethertype ?
  <600-FFFF>  Ethertype value in hex

S1(config-if)#sw dot1q ethertype 
% Incomplete command.

S1(config-if)#sw dot1q ethertype ?
  <600-FFFF>  Ethertype value in hex

S1(config-if)#sw m t ?           
  <cr>

S1(config-if)#sw m t 
Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.
S1(config-if)#sw m t ?
  <cr>

S1(config-if)#sw t ? 
  allowed        Set allowed VLAN characteristics when interface is in trunking
                 mode
  encapsulation  Set trunking encapsulation when interface is in trunking mode
  native         Set trunking native characteristics when interface is in
                 trunking mode
  pruning        Set pruning VLAN characteristics when interface is in trunking
                 mode

S1(config-if)#sw t e
S1(config-if)#sw t encapsulation ?
  dot1q      Interface uses only 802.1q trunking encapsulation when trunking
  isl        Interface uses only ISL trunking encapsulation when trunking
  negotiate  Device will negotiate trunking encapsulation with peer on
             interface

S1(config-if)#sw t encapsulation d
S1(config-if)#sw t encapsulation dot1q ?
  <cr>

S1(config-if)#sw t encapsulation dot1q 
S1(config-if)#sw m t                   
S1(config-if)#sw m t
*Dec 30 17:18:58.431: %LINEPROTO-5-UPDOWN: Line protocol on Interface Ethernet0/0, changed state to down
S1(config-if)#sw t                     
*Dec 30 17:19:01.429: %LINEPROTO-5-UPDOWN: Line protocol on Interface Ethernet0/0, changed state to up
S1(config-if)#sw t ?
  allowed        Set allowed VLAN characteristics when interface is in trunking
                 mode
  encapsulation  Set trunking encapsulation when interface is in trunking mode
  native         Set trunking native characteristics when interface is in
                 trunking mode
  pruning        Set pruning VLAN characteristics when interface is in trunking
                 mode

S1(config-if)#sw t na vl 1000
S1(config-if)#sw t all       
S1(config-if)#sw t allowed vl
S1(config-if)#sw t allowed vlan 100,200,1000
S1(config-if)#no shut
S1(config-if)#end
S1#
*Dec 30 17:19:32.435: %LINK-3-UPDOWN: Interface Vlan200, changed state to up
*Dec 30 17:19:33.439: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan200, changed state to up
S1#
S1#
S1#
*Dec 30 17:19:33.701: %SYS-5-CONFIG_I: Configured from console by console
S1#cop ru st
Destination filename [startup-config]? 
Building configuration...
Compressed configuration from 1364 bytes to 905 bytes[OK]
S1#sho vl br

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    
100  clients                          active    Et0/3
200  managers                         active    
999  parking_lot                      active    Et0/1, Et0/2
1000 native                           active    
1002 fddi-default                     act/unsup 
1003 token-ring-default               act/unsup 
1004 fddinet-default                  act/unsup 
1005 trnet-default                    act/unsup 
S1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
S1(config)#no int vla 1
S1(config)#end         
S1#sho vl br
*Dec 30 17:20:04.817: %SYS-5-CONFIG_I: Configured from console by console
S1#sho vl br

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    
100  clients                          active    Et0/3
200  managers                         active    
999  parking_lot                      active    Et0/1, Et0/2
1000 native                           active    
1002 fddi-default                     act/unsup 
1003 token-ring-default               act/unsup 
1004 fddinet-default                  act/unsup 
1005 trnet-default                    act/unsup 
S1#sho vl br

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    
100  clients                          active    Et0/3
200  managers                         active    
999  parking_lot                      active    Et0/1, Et0/2
1000 native                           active    
1002 fddi-default                     act/unsup 
1003 token-ring-default               act/unsup 
1004 fddinet-default                  act/unsup 
1005 trnet-default                    act/unsup 
S1#conf t   
Enter configuration commands, one per line.  End with CNTL/Z.
S1(config)#no int vla 1
S1(config)#no int      
S1(config)#no interface v
S1(config)#no interface vl
S1(config)#no interface vlan 1
                             ^
% Invalid input detected at '^' marker.

S1(config)#no interface vlan 1?
.  <1-4095>  

S1(config)#no interface vlan 1 ?
% Unrecognized command
S1(config)#end                 
S1#sho vl br
*Dec 30 17:20:34.562: %SYS-5-CONFIG_I: Configured from console by console
S1#sho vl br

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    
100  clients                          active    Et0/3
200  managers                         active    
999  parking_lot                      active    Et0/1, Et0/2
1000 native                           active    
1002 fddi-default                     act/unsup 
1003 token-ring-default               act/unsup 
1004 fddinet-default                  act/unsup 
1005 trnet-default                    act/unsup 
S1#
~~~

## Настройка и проверка двух серверов DHCPv4 на R1

~~~
R1#
R1(config)#
R1(config)#
R1(config)#ip dh
R1(config)#ip dhcp ex
R1(config)#ip dhcp excluded-address 10.0.100.1 10.0.100.5
R1(config)#ip d
R1(config)#ip dh
R1(config)#ip dhcp poo 
R1(config)#ip dhcp pool r1-clients
R1(dhcp-config)#net
R1(dhcp-config)#net?
netbios-name-server  netbios-node-type  network  

R1(dhcp-config)#netw
R1(dhcp-config)#network 10.0.100.0 255.255.255.192
R1(dhcp-config)#def
R1(dhcp-config)#default-router 10.0.100.1
R1(dhcp-config)#dom
R1(dhcp-config)#domain-name CCNA-lab.com
R1(dhcp-config)#le
R1(dhcp-config)#lease 2 12 30
R1(dhcp-config)#end
R1#c
*Dec 30 18:10:29.640: %SYS-5-CONFIG_I: Configured from console by console
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#ip dhcp pool r1-manager           
R1(dhcp-config)#no ip dhcp pool r1-clients                     
R1(config)#ip dhcp excluded-address 10.0.200.1 10.0.200.5
R1(config)#ip dhcp pool r1-manager                       
R1(dhcp-config)#network 10.0.200.0 255.255.255.224            
R1(dhcp-config)#default-router 10.0.200.1                     
R1(dhcp-config)#dom
R1(dhcp-config)#domain-name CCNA-lab.com
R1(dhcp-config)#end
R1#
*Dec 30 18:13:51.893: %SYS-5-CONFIG_I: Configured from console by console
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#ip dhcp pool r1-manager           
R1(dhcp-config)#lease 2 12 30                                 
R1(dhcp-config)#end
R1#
R1#
*Dec 30 18:14:18.135: %SYS-5-CONFIG_I: Configured from console by console
R1#cop ru st
Destination filename [startup-config]? 
Building configuration...
[OK]
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#ip dhcp excluded-address 10.0.1.1 10.0.1.5    
R1(config)#ip dh
R1(config)#ip dhcp poo
R1(config)#ip dhcp pool R2-clients-lan
R1(dhcp-config)#net
R1(dhcp-config)#netw
R1(dhcp-config)#network 10.0.1.0 255.255.255.240
R1(dhcp-config)#default-router 10.0.1.1                   
R1(dhcp-config)#dom
R1(dhcp-config)#domain-name CCNA-lab.com
R1(dhcp-config)#l
R1(dhcp-config)#lease 2 12 30
R1(dhcp-config)#end
R1#
R1#
R1#wr 
*Dec 30 18:17:06.881: %SYS-5-CONFIG_I: Configured from console by console
R1#wr mem
Building configuration...
[OK]
R1#
R1#
R1#
R1#sh ip dh 
R1#sh ip dhcp po

Pool r1-manager :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0 
 Total addresses                : 30
 Leased addresses               : 0
 Pending event                  : none
 1 subnet is currently in the pool :
 Current index        IP address range                    Leased addresses
 10.0.200.1           10.0.200.1       - 10.0.200.30       0

Pool R2-clients-lan :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0 
 Total addresses                : 14
 Leased addresses               : 0
 Pending event                  : none
 1 subnet is currently in the pool :
 Current index        IP address range                    Leased addresses
 10.0.1.1             10.0.1.1         - 10.0.1.14         0
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#noip dhcp pool r1-manager                 
             ^
% Invalid input detected at '^' marker.

R1(config)#no ip dhcp pool r1-manager
R1(config)#end
R1#
R1#sh ip dhcp po
*Dec 30 18:19:28.671: %SYS-5-CONFIG_I: Configured from console by console
R1#sh ip dhcp po

Pool R2-clients-lan :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0 
 Total addresses                : 14
 Leased addresses               : 0
 Pending event                  : none
 1 subnet is currently in the pool :
 Current index        IP address range                    Leased addresses
 10.0.1.1             10.0.1.1         - 10.0.1.14         0
R1#
R1#
R1#
R1#
R1#
R1#
R1#
R1#
R1#
R1#
R1#
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#
R1(config)#
R1(config)#
R1(config)#ip d
R1(config)#ip dh
R1(config)#ip dhcp e
R1(config)#ip dhcp excluded-address 10.0.100.1 10.0.100.5
R1(config)#ip dh
R1(config)#ip dhcp poo R1-clients
R1(dhcp-config)#net
R1(dhcp-config)#netw
R1(dhcp-config)#network 10.0.100.0 255.255.255.192
R1(dhcp-config)#de
R1(dhcp-config)#default-router 10.0.100.1
R1(dhcp-config)#dom
R1(dhcp-config)#domain-name CCNA-lab.com
R1(dhcp-config)#end
R1#
R1#wr me
*Dec 30 18:21:28.217: %SYS-5-CONFIG_I: Configured from console by console
R1#wr mem
Building configuration...
[OK]
R1#
R1#
R1#sh ip dhcp po

Pool R2-clients-lan :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0 
 Total addresses                : 14
 Leased addresses               : 0
 Pending event                  : none
 1 subnet is currently in the pool :
 Current index        IP address range                    Leased addresses
 10.0.1.1             10.0.1.1         - 10.0.1.14         0

Pool R1-clients :
 Utilization mark (high/low)    : 100 / 0
 Subnet size (first/next)       : 0 / 0 
 Total addresses                : 62
 Leased addresses               : 0
 Pending event                  : none
 1 subnet is currently in the pool :
 Current index        IP address range                    Leased addresses
 10.0.100.1           10.0.100.1       - 10.0.100.62       0
R1#
~~~

![](PC-A.png)

## Настройка и проверка DHCP-ретрансляции на R2
### R2
~~~
 WARNING: Unauthorized access is prohibited! 

User Access Verification

Password: 
R2>en
Password: 
R2#
R2#
R2#
R2#
R2#ip he
R2#ip he?
% Unrecognized command
R2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R2(config)#
R2(config)#
R2(config)#ip he
R2(config)#ip he?
% Unrecognized command
R2(config)#int e0/1
R2(config-if)#int e0/3
R2(config-if)#
R2(config-if)#
R2(config-if)#ip he
R2(config-if)#ip helpe
R2(config-if)#ip helper-address ?
  A.B.C.D  IP destination address
  global   Helper-address is global
  vrf      VRF name for helper-address (if different from interface VRF)

R2(config-if)#ip helper-address 10.0.0.1
R2(config-if)#end
R2#
R2#
R2#wr 
*Dec 30 18:28:43.376: %SYS-5-CONFIG_I: Configured from console by console
R2#wr mem
Building configuration...
[OK]
R2#
~~~

![](PC-B.png)


### R1

~~~
 WARNING: Unauthorized access is prohibited! 

User Access Verification

Password: 
R1>en
Password: 
R1#sh ip dh
R1#sh ip dhcp bi
R1#sh ip dhcp binding 
Bindings from all pools not associated with VRF:
IP address          Client-ID/     Lease expiration        Type
    Hardware address/
    User name
10.0.1.6            0100.5000.0006.00       Jan 02 2027 10:21 AM    Automatic
10.0.100.6          0050.0000.0500          Dec 31 2026 09:24 PM    Automatic
R1#
R1#
R1#
~~~

