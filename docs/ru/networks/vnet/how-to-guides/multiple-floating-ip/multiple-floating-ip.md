# Привязка нескольких Floating IP-адресов к одной ВМ {params[number=1;position=prefix;anchor=vnet-multiple-floating-ip]}

По умолчанию при создании ВМ ей назначается один внутренний IP-адрес. К нему можно привязать один Floating IP-адрес. Чтобы привязать несколько Floating IP-адресов к одной ВМ, нужно создать дополнительные порты в подсети, подключить их к ВМ и привязать к каждому порту свой Floating IP-адрес.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=vnet-multiple-floating-ip-prep]}

1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Выберите или [создайте](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create) виртуальную машину в вашем проекте VK Cloud.
1. [Подключите](../../../../computing/iaas/instructions/vm/vm-add-net#iaas-vm-add-net-connect) виртуальную машину к сети. Запишите идентификаторы сети и подсети.
1. [Добавьте](../../instructions/ip/floating-ip#vnet-floating-ip-add) в проект нужное количество Floating IP-адресов.

## 1. Создайте дополнительные порты {params[number=1.2;position=prefix;anchor=vnet-multiple-floating-ip-add-port]}

1. Для каждого дополнительного Floating IP-адреса [добавьте порт](../../instructions/ports#vnet-ports-add) в подсеть виртуальной машины.

1. Убедитесь, что порты созданы:

   ```console
   openstack port list --network <ИМЯ_ИЛИ_ID_СЕТИ>
   ```

## 2. Подключите порты к ВМ {params[number=1.3;position=prefix;anchor=vnet-multiple-floating-ip-connect-port]}

1. Присоедините созданные порты к ВМ:

   ```console
   openstack server add port <ID_ВМ> <ID_ПОРТА>
   ```

1. Убедитесь, что порты успешно подключены к ВМ:

   ```console
   openstack port list --server <ID_ВМ>
   ```

## 3. Привяжите Floating IP-адреса к портам ВМ {params[number=1.4;position=prefix;anchor=vnet-multiple-floating-ip-connect-fip]}

1. [Привяжите](../../instructions/ip/floating-ip#vnet-floating-ip-associate) каждый свободный Floating IP-адрес к соответствующему порту ВМ.

1. Убедитесь, что Floating IP-адреса успешно привязаны к портам:

   ```console
   openstack floating ip list
   ```

## 4. Настройте сетевые интерфейсы на ВМ {params[number=1.5;position=prefix;anchor=vnet-multiple-floating-ip-interface]}

После добавления портов на ВМ появятся дополнительные сетевые интерфейсы.

Для каждого нового порта [проверьте и настройте сетевой интерфейс](../../../../computing/iaas/how-to-guides/interface-settings-check#iaas-interface-settings-check) внутри операционной системы ВМ.

## 5. Настройте маршрутизацию {params[number=1.6;position=prefix;anchor=vnet-multiple-floating-ip-routing]}

По умолчанию все исходящие пакеты отправляются через основной интерфейс ВМ. Из-за этого ответы на запросы, пришедшие через дополнительные интерфейсы, уходят через основной интерфейс, и привязанные к ним Floating IP-адреса не работают.

Чтобы каждый интерфейс использовал свой маршрут, настройте правила маршрутизации (policy routing). Для каждого интерфейса создайте таблицу маршрутизации и правило, которое направляет пакеты с IP-адреса этого интерфейса через его шлюз.

Далее приведены примеры для интерфейса `eth1` с внутренним IP-адресом `10.0.1.97/24` и шлюзом `10.0.1.1`.

<tabs>
<tablist>
<tab>Ubuntu/Debian</tab>
<tab>RHEL</tab>
<tab>Windows</tab>
</tablist>
<tabpanel>



1. Добавьте в файл `/etc/netplan/50-cloud-init.yaml` для каждого дополнительного интерфейса параметры `routes` и `routing-policy`. 

   Пример: 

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

   Для каждого следующего интерфейса используйте следующий номер таблицы (102, 103 и т. д.) и укажите соответствующие IP-адрес и шлюз.

1. Примените настройки:

   ```console
   sudo netplan apply
   ```

</tabpanel>
<tabpanel>



1. Создайте файл `/etc/sysconfig/network-scripts/route-<ИМЯ_ИНТЕРФЕЙСА>` для каждого дополнительного интерфейса. 

   Пример:

   ```ini
   0.0.0.0/0 via 10.0.1.1 dev eth1 table 101
   ```

1. Создайте файл `/etc/sysconfig/network-scripts/rule-<ИМЯ_ИНТЕРФЕЙСА>` для каждого дополнительного интерфейса:

   Пример:

   ```ini
   from 10.0.1.97/32 table 101
   ```

1. Перезапустите сеть:

   ```console
   sudo systemctl restart network
   ```

</tabpanel>
<tabpanel>



1. Получите номера интерфейсов:

   ```powershell
   Get-NetAdapter | Format-Table Name, InterfaceIndex
   ```
   
1. Для каждого дополнительного адаптера добавьте маршрут с указанием шлюза и номера интерфейса:

   Пример:

   ```powershell
   route add 0.0.0.0 mask 0.0.0.0 10.0.1.1 metric 101 if <НОМЕР_ИНТЕРФЕЙСА>
   ```

</tabpanel>
</tabs>

## 6. Проверьте доступность Floating IP-адресов {params[number=1.7;position=prefix;anchor=vnet-multiple-floating-ip-verify]}

1. Убедитесь, что каждый Floating IP-адрес доступен извне. Выполните проверку с вашего компьютера:

   ```console
   ping <FLOATING_IP_1>
   ping <FLOATING_IP_2>
   ```

1. [Подключитесь к ВМ](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect). 

1. Убедитесь, что каждый интерфейс имеет внутренний IP-адрес из подсети:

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

1. Проверьте связность между Floating IP-адресом и внутренним IP-адресом:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   curl --interface <ИМЯ_ИНТЕРФЕЙСА> ifconfig.me
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```powershell
   curl.exe --interface <ИМЯ_ИНТЕРФЕЙСА> ifconfig.me
   ```
   
   
   </tabpanel>
   </tabs>

   Команда вернет Floating IP-адрес, привязанный к этому интерфейсу.

1. Убедитесь, что правила маршрутизации применены:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   ip rule list
   ip route show table <НОМЕР_ТАБЛИЦЫ>
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```powershell
   route print
   ```
   
   
   </tabpanel>
   </tabs>