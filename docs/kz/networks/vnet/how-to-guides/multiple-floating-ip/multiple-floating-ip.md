# Бір ВМ-ге бірнеше Floating IP-адресті байланыстыру {params[number=1;position=prefix;anchor=vnet-multiple-floating-ip]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Әдепкі бойынша ВМ жасалғанда оған бір ішкі IP-адрес тағайындалады. Оған бір Floating IP-адресті байланыстыруға болады. Бір ВМ-ге бірнеше Floating IP-адрес байланыстыру үшін подсетьте қосымша порттар жасап, оларды ВМ-ге қосу және әр портқа өз Floating IP-адресін байланыстыру қажет.

## Дайындық қадамдар {params[number=1.1;position=prefix;anchor=vnet-multiple-floating-ip-prep]}

1. OpenStack клиенті [орнатылғанына көз жеткізіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) және жобада [аутентификациядан өтіңіз](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize).
1. VK Cloud жобаңызда виртуалды машинаңызды таңдаңыз немесе [жасаңыз](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create).
1. Виртуалды машинаны желіге [қосыңыз](../../../../computing/iaas/instructions/vm/vm-add-net#iaas-vm-add-net-connect). Желінің және subnet-тің идентификаторларын жазып алыңыз.
1. Жобаға қажетті санды Floating IP-адрестерді [қосыңыз](../../instructions/ip/floating-ip#vnet-floating-ip-add).

## 1. Қосымша порттарды жасаңыз {params[number=1.2;position=prefix;anchor=vnet-multiple-floating-ip-add-port]}

1. Әрбір қосымша Floating IP-адрес үшін виртуалды машинаның subnet-іне [порт қосыңыз](../../instructions/ports#vnet-ports-add).

1. Порттар жасалғанына көз жеткізіңіз:

   ```console
   openstack port list --network <ЖЕЛІ_АТЫ_НЕМЕСЕ_ID>
   ```

## 2. Порттарды ВМ-ге қосыңыз {params[number=1.3;position=prefix;anchor=vnet-multiple-floating-ip-connect-port]}

1. Жасалған порттарды ВМ-ге қосыңыз:

   ```console
   openstack server add port <ВМ_ID> <ПОРТ_ID>
   ```

1. Порттардың ВМ-ге сәтті қосылғанына көз жеткізіңіз:

   ```console
   openstack port list --server <ВМ_ID>
   ```

## 3. Floating IP-адрестерді ВМ порттарына байланыстырыңыз {params[number=1.4;position=prefix;anchor=vnet-multiple-floating-ip-connect-fip]}

1. Әрбір бос Floating IP-адресті ВМ-нің сәйкес портына [байланыстырыңыз](../../instructions/ip/floating-ip#vnet-floating-ip-associate).

1. Floating IP-адрестердің порттарға сәтті байланысқанына көз жеткізіңіз:

   ```console
   openstack floating ip list
   ```

## 4. ВМ-де желілік интерфейстерді баптаңыз {params[number=1.5;position=prefix;anchor=vnet-multiple-floating-ip-interface]}

ВМ-ге порттар қосылғаннан кейін қосымша желілік интерфейстер пайда болады.

Әрбір жаңа порт үшін ВМ операциялық жүйесінің ішінде желілік интерфейсті [тексеріп, баптаңыз](../../../../computing/iaas/how-to-guides/interface-settings-check#iaas-interface-settings-check).

## 5. Маршрутизацияны баптаңыз {params[number=1.6;position=prefix;anchor=vnet-multiple-floating-ip-routing]}

Әдепкі бойынша барлық шығатын пакеттер ВМ-нің негізгі интерфейсі арқылы жіберіледі. Осыған байланысты қосымша интерфейстер арқылы келген сұрауларға жауаптар негізгі интерфейс арқылы жіберіледі және оларға байланыстырылған Floating IP-адрестер жұмыс істемейді.

Әрбір интерфейс өз маршрутын қолдануы үшін маршрутизация ережелерін (policy routing) баптаңыз. Әрбір интерфейс үшін маршрутизация кестесін және осы интерфейстің IP-адресінен келетін пакеттерді оның gateway арқылы бағыттайтын ережені жасаңыз.

Төменде `10.0.1.97/24` ішкі IP-адресі және `10.0.1.1` gateway-і бар `eth1` интерфейсі үшін мысалдар келтірілген.

<tabs>
<tablist>
<tab>Ubuntu/Debian</tab>
<tab>RHEL</tab>
<tab>Windows</tab>
</tablist>
<tabpanel>



1. Әрбір қосымша интерфейс үшін `/etc/netplan/50-cloud-init.yaml` файлына `routes` және `routing-policy` параметрлерін қосыңыз. 

   Мысал: 

   ```yaml
   network:
     version: 2
     ethernets:
       eth0:
         dhcp4: true
       eth1:
         dhcp4: true
         routes:
           - to: 0.0.0.0/0
             via: 10.0.1.1
             table: 101
         routing-policy:
           - from: 10.0.1.97/32
             table: 101
   ```

   Әрбір келесі интерфейс үшін келесі кесте нөмірін (102, 103 және т. б.) қолданып, сәйкес IP-адрес пен gateway-ді көрсетіңіз.

1. Баптауларды қолданыңыз:

   ```console
   sudo netplan apply
   ```

</tabpanel>
<tabpanel>



1. Әрбір қосымша интерфейс үшін `/etc/sysconfig/network-scripts/route-<ИНТЕРФЕЙС_АТЫ>` файлын жасаңыз. 

   Мысал:

   ```ini
   0.0.0.0/0 via 10.0.1.1 dev eth1 table 101
   ```

1. Әрбір қосымша интерфейс үшін `/etc/sysconfig/network-scripts/rule-<ИНТЕРФЕЙС_АТЫ>` файлын жасаңыз:

   Мысал:

   ```ini
   from 10.0.1.97/32 table 101
   ```

1. Желіні қайта іске қосыңыз:

   ```console
   sudo systemctl restart network
   ```

</tabpanel>
<tabpanel>



1. Интерфейстердің нөмірлерін алыңыз:

   ```powershell
   Get-NetAdapter | Format-Table Name, InterfaceIndex
   ```

1. Әрбір қосымша адаптер үшін gateway мен интерфейс нөмірін көрсете отырып, маршрут қосыңыз:

   Мысал:

   ```powershell
   route add 0.0.0.0 mask 0.0.0.0 10.0.1.1 metric 101 if <ИНТЕРФЕЙС_НӨМІРІ>
   ```

</tabpanel>
</tabs>

## 6. Floating IP-адрестердің қолжетімділігін тексеріңіз {params[number=1.7;position=prefix;anchor=vnet-multiple-floating-ip-verify]}

1. Әрбір Floating IP-адрестің сырттан қолжетімді екенін тексеріңіз. Тексеруді өз компьютеріңізден орындаңыз:

   ```console
   ping <FLOATING_IP_1>
   ping <FLOATING_IP_2>
   ```

1. ВМ-ге [қосылыңыз](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect). 

1. Әрбір интерфейстің subnet-тен ішкі IP-адресі бар екеніне көз жеткізіңіз:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   ip addr show
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```powershell
   Get-NetIPAddress -AddressFamily IPv4 | Format-Table InterfaceAlias, IPAddress
   ```
   
   
   </tabpanel>
   </tabs>

1. Floating IP-адрес пен ішкі IP-адрес арасындағы байланысты тексеріңіз:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   curl --interface <ИНТЕРФЕЙС_АТЫ> ifconfig.me
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```powershell
   curl.exe --interface <ИНТЕРФЕЙС_АТЫ> ifconfig.me
   ```
   
   
   </tabpanel>
   </tabs>

   Команда осы интерфейске байланыстырылған Floating IP-адресті қайтарады.

1. Маршрутизация ережелері қолданылғанына көз жеткізіңіз:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   ip rule list
   ip route show table <КЕСТЕ_НӨМІРІ>
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```powershell
   route print
   ```
   
   
   </tabpanel>
   </tabs>