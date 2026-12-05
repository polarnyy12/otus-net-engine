
# Доступ к сетевым устройствам по протоколу SSH.
## Топология:

![](topology.png)



## Таблица адресации.

| Устройство   | Интерфейс   | IP-адрес              | Маска подсети         | Шлюз по умолчанию |
|-------------:|:------------|----------------------:|----------------------:|---------------:|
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
rudpv1  running-config  

R1#show run
R1#show running-config 
Building configuration...

Current configuration : 1171 bytes
!
! Last configuration change at 16:01:17 UTC Sat Dec 5 2026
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
!
!
!
!
!


!
!
!
!
no ip domain lookup
ip domain name r1.dom.local
ip cef
no ipv6 cef
!
multilink bundle-name authenticated
!
!
!
!         
!
!
!
!
username admin privilege 15 secret 5 $1$E/Rf$yQRbAm79femPiG9XBn6uc0
!
redundancy
!
!
! 
!
!
!
!
!
!
!
!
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
!
!
!
!
!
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
 login local
 transport input ssh
!
!
end
~~~

#### Настройте коммутатор:

~~~
Switch#conf
Switch#configure t
Switch#configure terminal 
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#
Switch(config)#
Switch(config)#
Switch(config)#
Switch(config)#
Switch(config)#
Switch(config)#no ip
Switch(config)#no ip d
Switch(config)#no ip doma
Switch(config)#no ip domain?
domain  domain-list  domain-lookup  domain-name

Switch(config)#no ip domain-loo
Switch(config)#no ip domain-lookup 
Switch(config)#
Switch(config)#
Switch(config)#
Switch(config)#
Switch(config)#
Switch(config)#hos
Switch(config)#hostname S1
S1(config)#
S1(config)#
S1(config)#
S1(config)#ip doma
S1(config)#ip domain-na
S1(config)#ip domain-name s1.dom.local
S1(config)#
S1(config)#ccry
S1(config)#cry 
S1(config)#crypto ke
S1(config)#crypto key ge
S1(config)#crypto key generate rsa
S1(config)#crypto key generate rsa 
The name for the keys will be: S1.s1.dom.local
Choose the size of the key modulus in the range of 360 to 4096 for your
  General Purpose Keys. Choosing a key modulus greater than 512 may take
  a few minutes.

How many bits in the modulus [512]: 2043
% Generating 2043 bit RSA keys, keys will be non-exportable...
[OK] (elapsed time was 0 seconds)

S1(config)#
*Dec  5 16:59:39.817: %SSH-5-ENABLED: SSH 1.99 has been enabled
S1(config)#us
S1(config)#userna
S1(config)#username admi
S1(config)#username admin
S1(config)#username admin pr
S1(config)#username admin privilege 15 sec
S1(config)#username admin privilege 15 secret Adm1nP@55
S1(config)#logi
S1(config)#login
% Incomplete command.

S1(config)#log 
S1(config)#logi
S1(config)#login?
login  login-string  

S1(config)#login loc
S1(config)#login loc?
% Unrecognized command
S1(config)#         
S1(config)#
S1(config)#
S1(config)#ena
S1(config)#enable se
S1(config)#enable secret class
S1(config)#
S1(config)#
S1(config)#
S1(config)#li
S1(config)#lin
S1(config)#line co
S1(config)#line console 0
S1(config-line)#log
S1(config-line)#logi
S1(config-line)#logg  
S1(config-line)#logging syn
S1(config-line)#logging synchronous 
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#pas
S1(config-line)#password cisco
S1(config-line)#
S1(config-line)#
S1(config-line)#
S1(config-line)#log
S1(config-line)#logi
S1(config-line)#login 
S1(config-line)#lin
S1(config-line)#line vty 0 4 
S1(config-line)#pas
S1(config-line)#password cisco
S1(config-line)#log
S1(config-line)#logi
S1(config-line)#login lo
S1(config-line)#login local 
S1(config-line)#tr
S1(config-line)#transport in
S1(config-line)#transport input ss
S1(config-line)#transport input ssh t
S1(config-line)#transport input ssh telnet 
S1(config-line)#ex
S1(config-line)#exit
S1(config-line)#exit 
S1(config)#int
S1(config)#interface vl
S1(config)#interface vlan 1
S1(config)#interface vlan 1
S1(config-if)#ip a
*Dec  5 17:02:59.058: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to down
S1(config-if)#ip addr
S1(config-if)#ip address 192.168.1.11 255.255.255.0
S1(config-if)#no sh
S1(config-if)#no shutdown 
S1(config-if)#en
*Dec  5 17:03:30.254: %LINK-3-UPDOWN: Interface Vlan1, changed state to up
*Dec  5 17:03:31.258: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan1, changed state to up
S1(config-if)#end
S1#
*Dec  5 17:03:31.983: %SYS-5-CONFIG_I: Configured from console by console
S1#co
S1#cop
S1#copy ru
S1#copy running-config st
S1#copy running-config startup-config
Destination filename [startup-config]? 
Building configuration...
Compressed configuration from 1004 bytes to 725 bytes[OK]
S1#
S1#
S1#
S1#
~~~

#### Установите соединение с коммутатором по протоколу SSH

![](ssh-s1.png)



####Установите с коммутатора S1 соединение с маршрутизатором R1 по протоколу SSH.

![](ssh-s1-r1.png)
