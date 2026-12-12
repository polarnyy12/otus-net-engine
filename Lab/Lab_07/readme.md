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
SW1(config)#ip domain-loo
SW1(config)#ip domain-lookup 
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
Switch(config)#ip domain-loo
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
Switch(config)#ip domai
Switch(config)#ip domain-loo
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
###Проверьте связь:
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


