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
Switch(config)#ip domain-l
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

####R1
~~~

~~~
