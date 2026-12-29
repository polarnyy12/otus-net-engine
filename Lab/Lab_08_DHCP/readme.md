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
R2(config)#int e0/1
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

~~~


#### S2:
~~~

~~~

