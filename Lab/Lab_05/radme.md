
# Доступ к сетевым устройствам по протоколу SSH.
## Топология:

![](topology.png)



## Таблица адресации.

| Устройство   | Интерфейс   | IP-адрес              | Маска подсети         | Шлюз по умолчанию |
|-------------:|:------------|----------------------:|----------------------:|---------------   :|
| R1           | e0/0        | 192.168.1.1           | 255.255.255.0         |                   | 
| S1           | VLAN 1      | 192.168.1.11          | 255.255.255.0         | 192.168.1.1       | 
| PC-A         | NIC         | 192.168.1.3           | 255.255.255.0         | 192.168.1.1       |  

###  	Задачи:

  1. [Настройка основных параметров устройства;](readme.mdНастройка-основных-параметров-устройства)
  2. [Настройка маршрутизатора для доступа по протоколу SSH;](readme.md#Настройка-маршрутизатора-для-доступа-по-протоколу-SSH)
  3. [Настройка коммутатора для доступа по протоколу SSH;](readme.md#Настройка-коммутатора-для-доступа-по-протоколу-SSH)
  4. [SSH через интерфейс командной строки (CLI) коммутатора;](readme.md#SSH-через-интерфейс-командной-строки-(CLI)-коммутатора)
 

###  Создание и настройка сети:

![](topology1.png)

##  Настройка топологии и конфигурация основных параметров маршрутизатора и коммутатора

### Настройте маршрутизатор:
~~~
R1#show run
R1#show running-config 
Building configuration...

Current configuration : 1069 bytes
!
! Last configuration change at 15:09:13 UTC Sat Dec 5 2026
!
version 15.4
service timestamps debug datetime msec
service timestamps log datetime msec
service password-encryption
!
hostname R1
!
boot-start-marker
boot-end-marker
!
!
enable secret 5 $1$Ycuc$lfuOxU2GTaE76vsHJGzXY.
!
no aaa new-model
mmi polling-interval 60
no mmi auto-configure
no mmi pvc
mmi snmp-timeout 180
!         
!
!
no ip domain lookup
ip cef
no ipv6 cef
!
multilink bundle-name authenticated
!
!
redundancy
!
!

!
!
interface Ethernet0/0
 ip address 192.168.1.1 255.255.255.0
!         
interface Ethernet0/1
 no ip address
 shutdown
!
interface Ethernet0/2
 no ip address
 shutdown
!
interface Ethernet0/3
 no ip address
 shutdown
!
ip forward-protocol nd
!
!
no ip http server
no ip http secure-server
!
!
!
!
control-plane
!         
banner motd ^C WARRNING: Unauthorized access is prohibited! ^C
!
line con 0
 password 7 05080F1C2243
 logging synchronous
 login
line aux 0
line vty 0 4
 password 7 121A0C041104
 login
 transport input ssh
!
!
end
~~~

#### Настройте коммутатор:

~~~
Switch#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#
Switch(config)#
Switch(config)#
Switch(config)#
Switch(config)#host
Switch(config)#hostname S1
S1(config)#
S1(config)#
S1(config)#
S1(config)#
S1(config)#no
S1(config)#no ip
S1(config)#no ip dom
S1(config)#no ip domain-l
S1(config)#no ip domain-loo
S1(config)#no ip domain-lookup 
S1(config)#
S1(config)#
S1(config)#
S1(config)#
S1(config)#en
S1(config)#ena
S1(config)#enable se
S1(config)#enable secret class
S1(config)#lin
S1(config)#line con
S1(config)#line console 0
S1(config-line)#pas
S1(config-line)#password cisco
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#log
S1(config-line)#log
% Ambiguous command:  "log"
S1(config-line)#logi
S1(config-line)#login 
S1(config-line)#
S1(config-line)#
S1(config-line)#lin
S1(config-line)#line
S1(config-line)#line vt
S1(config-line)#line vty 0 4
S1(config-line)#pas
S1(config-line)#password cisco
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#log
S1(config-line)#logi
S1(config-line)#login 
S1(config-line)#tra
S1(config-line)#transport in
S1(config-line)#transport input ssh
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#ex
S1(config-line)#exi
S1(config-line)#exit 
S1(config)#ser
S1(config)#service pa
S1(config)#service pass
S1(config)#service password-encryption 
S1(config)#
S1(config)#
S1(config)#
S1(config)#bu
S1(config)#bu?
buffers  bulkstat  busy-message  

S1(config)#ba
S1(config)#banner 
S1(config)#banner ?
  LINE            c banner-text c, where 'c' is a delimiting character
  config-save     Set message for saving configuration
  exec            Set EXEC process creation banner
  incoming        Set incoming terminal line banner
  login           Set login banner
  motd            Set Message of the Day banner
  prompt-timeout  Set Message for login authentication timeout
  slip-ppp        Set Message for SLIP/PPP

S1(config)#banner 
S1(config)#banner mo
S1(config)#banner motd #
Enter TEXT message.  End with the character '#'.
WARNING: Unauthorized access is prohibited! #
S1(config)#banner motd # #                              
S1(config)#WARNING: Unauthorized access is prohibited! #
            ^
% Invalid input detected at '^' marker.

S1(config)#
S1(config)#
S1(config)#
S1(config)#
S1(config)#banner motd # #                              
S1(config)#                                             
S1(config)#
S1(config)#
S1(config)#banner motd #
Enter TEXT message.  End with the character '#'.
banner motd # WARNING: Unauthorized access is prohibited! #    
S1(config)#
S1(config)#
S1(config)#
S1(config)#
S1(config)#
S1(config)#int
S1(config)#interface v
S1(config)#interface vl
S1(config)#interface vlan 1
S1(config-if)#ip ad
S1(config-if)#ip add
S1(config-if)#ip address 
*Dec  5 15:22:51.857: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to 
down
S1(config-if)#ip address 192.168.1.11 255.255.255.0
S1(config-if)#
S1(config-if)#
S1(config-if)#no 
S1(config-if)#no s
S1(config-if)#no sh
S1(config-if)#no shutdown 
S1(config-if)#ex
*Dec  5 15:23:32.332: %LINK-3-UPDOWN: Interface Vlan1, changed state to up
*Dec  5 15:23:33.336: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to 
up
S1(config-if)#end
S1#
S1#
S1#
S1#
*Dec  5 15:23:35.248: %SYS-5-CONFIG_I: Configured from console by console
S1#cop
S1#copy ru
S1#copy running-config sta
S1#copy running-config startup-config
Destination filename [startup-config]? 
Building configuration...
Compressed configuration from 938 bytes to 673 bytes[OK]
S1#
S1#
S1#
S1#
~~~



## Настройка маршрутизатора для доступа по протоколу SSH;



### Назначьте IPv6-адреса интерфейсам Ethernet на R1:

~~~

R1(config)#ip do
R1(config)#ip domain?
domain  domain-list  domain-lookup  domain-name

R1(config)#ip domain-na
R1(config)#ip domain-name r1.dom.local
R1(config)#
R1(config)#
R1(config)#
R1(config)#
R1(config)#cr?
credentials  crypto  

R1(config)#cr
R1(config)#cry
R1(config)#crypto ?
  call          Configure Crypto Call Admission Control
  ctcp          Configure cTCP encapsulation
  dynamic-map   Specify a dynamic crypto map template
  engine        Enter a crypto engine configurable menu
  gdoi          Configure GDOI policy
  identity      Enter a crypto identity list
  ikev2         Configure IKEv2 Options
  ipsec         Configure IPSEC policy
  isakmp        Configure ISAKMP policy
  key           Long term key operations
  keyring       Key ring commands
  logging       logging messages
  map           Enter a crypto map
  mib           Configure Crypto-related MIB Parameters
  pki           Public Key components
  provisioning  Secure Device Provisioning
  wui           Crypto HTTP configuration interfaces
  xauth         X-Auth parameters

R1(config)#crypto ke
R1(config)#crypto key
% Incomplete command.

R1(config)#crypto key?
key  keyring  

R1(config)#crypto key ?
  decrypt       Decrypt a keypair.
  encrypt       Encrypt a keypair.
  export        Export keys
  generate      Generate new keys
  import        Import keys
  move          Move keys
  pubkey-chain  Peer public key chain management
  storage       default storage location for keypairs
  zeroize       Remove keys

R1(config)#crypto key ge
R1(config)#crypto key generate 
% Incomplete command.

R1(config)#crypto key generate ?
  ec   Generate EC keys for ECDSA
  rsa  Generate RSA keys

R1(config)#crypto key generate r
R1(config)#crypto key generate rsa 
The name for the keys will be: R1.r1.dom.local
Choose the size of the key modulus in the range of 360 to 4096 for your
  General Purpose Keys. Choosing a key modulus greater than 512 may take
  a few minutes.

How many bits in the modulus [512]: 
% Generating 512 bit RSA keys, keys will be non-exportable...
[OK] (elapsed time was 0 seconds)

R1(config)#
*Dec  5 15:34:50.772:  RSA key size needs to be atleast 768 bits for ssh version 2
R1(config)#
*Dec  5 15:34:50.776: %SSH-5-ENABLED: SSH 1.5 has been enabled
R1(config)#
R1(config)#
R1(config)#
~~~

~~~
R1(config)#username admin privilege 15 secret Adm1nP@55
~~~
Создайте ключ шифрования
~~~
R1(config)#crypto key generate rsa                                          
% You already have RSA keys defined named R1.r1.dom.local.
% Do you really want to replace them? [yes/no]: yes
Choose the size of the key modulus in the range of 360 to 4096 for your
  General Purpose Keys. Choosing a key modulus greater than 512 may take
  a few minutes.

How many bits in the modulus [512]: 1234
*Dec  5 15:48:10.758: %SSH-5-DISABLED: SSH 1.99 has been disabled
1234
% Generating 1234 bit RSA keys, keys will be non-exportable...
[OK] (elapsed time was 0 seconds)

R1(config)#
*Dec  5 15:48:12.920: %SSH-5-ENABLED: SSH 1.99 has been enabled
R1(config)#
~~~
![](ssh-r1.png)



Настройка коммутатора для доступа по протоколу SSH

~~~
GigabitEthernet0/0/0       
    FE80::2D0:58FF:FE62:8601
    2001:DB8:ACAD:A::11
GigabitEthernet0/0/1       
    FE80::2D0:58FF:FE62:8602
    2001:DB8:ACAD:1::11
~~~
Не прописал локальный адрес 

~~~
R1(config)#interface gigabitEthernet 0/0/0
R1(config-if)#ipv
R1(config-if)#ipv6 fe80::1?
% Unrecognized command
R1(config-if)#ipv6 fe80::1 ?
% Unrecognized command
R1(config-if)#ipv6 ad
R1(config-if)#ipv6 address fe80::1?
WORD  X:X:X:X::X  X:X:X:X::X/<0-128>  
R1(config-if)#ipv6 address fe80::1 ?
  link-local  Use link-local address
R1(config-if)#ipv6 address fe80::1 li
R1(config-if)#ipv6 address fe80::1 link-local
R1(config-if)#exit
R1(config-if)#interface gigabitEthernet 0/0/1
R1(config-if)#ipv6 address fe80::1 link-local
R1(config-if)#end
~~~

~~~
R1#
R1#
R1#sh
R1#show ipv
R1#show ipv6 in
R1#show ipv6 int
R1#show ipv6 interface brie
GigabitEthernet0/0/0       [up/up]
    FE80::1
    2001:DB8:ACAD:A::11
GigabitEthernet0/0/1       [up/up]
    FE80::1
    2001:DB8:ACAD:1::11
~~~



####  Активируйте IPv6-маршрутизацию на R1

~~~
FastEthernet0 Connection:(default port)

   Connection-specific DNS Suffix..: 
   Link-local IPv6 Address.........: FE80::2D0:BAFF:FECA:8445
   IPv6 Address....................: ::
   IPv4 Address....................: 0.0.0.0
   Subnet Mask.....................: 0.0.0.0
   Default Gateway.................: FE80::2D0:58FF:FE62:8601
                                     0.0.0.0

~~~
#### Активация:
~~~
User Access Verification

Password: 

R1>en
Password: 
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#
R1(config)#ip
R1(config)#ipv
R1(config)#ipv6 u
R1(config)#ipv6 unicast-routing 
R1(config)#
~~~
~~~
FastEthernet0 Connection:(default port)

   Connection-specific DNS Suffix..: 
   Link-local IPv6 Address.........: FE80::2D0:BAFF:FECA:8445
   IPv6 Address....................: 2001:DB8:ACAD:A:2D0:BAFF:FECA:8445
   IPv4 Address....................: 0.0.0.0
   Subnet Mask.....................: 0.0.0.0
   Default Gateway.................: FE80::2D0:58FF:FE62:8601
                                     0.0.0.0
~~~



### Назначьте IPv6-адреса интерфейсу управления (SVI) на S1

~~~
S1(config)#int
S1(config)#interface vl
S1(config)#interface vlan 1
S1(config)#interface vlan 1
S1(config-if)#ipv
S1(config-if)#ipv6 ad
S1(config-if)#ipv6 address 2001:db8:acad:1::b
% Incomplete command.
S1(config-if)#ipv6 address 2001:db8:acad:1::b/64
S1(config-if)#ipv6 address fe80::b l
S1(config-if)#ipv6 address fe80::b link-local 
S1(config-if)#end
~~~

~~~
S1#show ipv6 interface vlan
S1#show ipv6 interface vlan 1
Vlan1 is administratively down, line protocol is down
  IPv6 is tentative, link-local address is FE80::B [TEN]
  No Virtual link-local address(es):
  Global unicast address(es):
    2001:DB8:ACAD:1::B, subnet is 2001:DB8:ACAD:1::/64 [TEN]
  Joined group address(es):
    FF02::1
  MTU is 1500 bytes
  ICMP error messages limited to one every 100 milliseconds
  ICMP redirects are enabled
  ICMP unreachables are sent
  Output features: Check hwidb
  ND DAD is enabled, number of DAD attempts: 1
  ND reachable time is 30000 milliseconds
~~~

### Назначьте компьютерам статические IPv6-адреса

![](Stat.png)

~~~
   Connection-specific DNS Suffix..: 
   Link-local IPv6 Address.........: FE80::2D0:BAFF:FECA:8445
   IPv6 Address....................: 2001:DB8:ACAD:A::3
   IPv4 Address....................: 0.0.0.0
   Subnet Mask.....................: 0.0.0.0
   Default Gateway.................: FE80::1
                                     0.0.0.0
~~~



##  Проверка сквозного подключения

#### С PC-A отправьте эхо-запрос на FE80::1. Это локальный адрес канала, назначенный G0/1 на R1.
~~~

C:\>ping FE80::1

Pinging FE80::1 with 32 bytes of data:

Reply from FE80::1: bytes=32 time<1ms TTL=255
Reply from FE80::1: bytes=32 time<1ms TTL=255
Reply from FE80::1: bytes=32 time<1ms TTL=255
Reply from FE80::1: bytes=32 time=2ms TTL=255

~~~
#### Отправьте эхо-запрос на интерфейс управления S1 с PC-A
~~~
C:\>ping 2001:db8:acad:1::b

Pinging 2001:db8:acad:1::b with 32 bytes of data:

Reply from 2001:DB8:ACAD:1::B: bytes=32 time<1ms TTL=255
Reply from 2001:DB8:ACAD:1::B: bytes=32 time<1ms TTL=255
Reply from 2001:DB8:ACAD:1::B: bytes=32 time<1ms TTL=255
Reply from 2001:DB8:ACAD:1::B: bytes=32 time<1ms TTL=255

Ping statistics for 2001:DB8:ACAD:1::B:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
~~~

#### Введите команду tracert на PC-A, чтобы проверить наличие сквозного подключения к PC-B.
~~~
C:\>tracert 2001:db8:acad:1::3

Tracing route to 2001:db8:acad:1::3 over a maximum of 30 hops: 

  1   1 ms      0 ms      0 ms      2001:DB8:ACAD:A::11
  2   0 ms      0 ms      0 ms      2001:DB8:ACAD:1::3

~~~

