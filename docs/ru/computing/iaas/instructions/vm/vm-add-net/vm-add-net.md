# Подключение сети к ВМ {params[number=1;position=prefix;anchor=iaas-vm-add-net]}

Виртуальную машину можно подключить к сети с помощью порта. Порт — виртуальная сетевая карта ВМ, для которой настраиваются сущности:

- группы безопасности;
- подключенная сеть;
- DNS-имя.

Подробнее про сети и порты в разделах [Управление сетями и подсетями](../../../../../networks/vnet/instructions/net#vnet-net) и [Управление портами](../../../../../networks/vnet/instructions/ports#vnet-ports).

## Подключение сети к ВМ {params[number=1.1;position=prefix;anchor=iaas-vm-add-net-connect]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **Облачные вычисления** → **Виртуальные машины**.
1. Выберите нужную ВМ и перейдите на вкладку **Сети**.
1. Нажмите кнопку **Добавить подключение**.
1. В появившемся окне:

   1. **Имя**: задайте имя сети.
   1. **Сеть для подключения**: выберите значение из списка:

      - `Создать новую сеть`: подробнее о создании новой сети в разделе [Управление сетями и подсетями](../../../../../networks/vnet/instructions/net#vnet-net).
      - `Внешняя сеть (<ИМЯ_СЕТИ>)`: виртуальной машине будет автоматически назначен IP-адрес.
      - Существующая сеть.

      При выборе уже существующей сети задайте следующие параметры:

      - **Назначить внешний IP**: включите, если нужен доступ к ВМ через интернет.
      - **DNS-имя**: имя, по которому можно обратиться к ВМ через [приватный DNS](../../../../../networks/dns/instructions/private-dns#dns-private-dns).
      - **Задать IP-адрес**: включите, чтобы задать конкретный IP-адрес из пула адресов подсети.

   1. **Настройки Firewall**: укажите нужные группы безопасности. Подробнее в разделе [Группы безопасности](../../../../../networks/vnet/instructions/secgroups#vnet-secgroups).

1. Нажмите кнопку **Сохранить**.

</tabpanel>
<tabpanel>



Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.

### Подключение к существующему порту {params[number=1.1.1;position=prefix;anchor=iaas-vm-add-net-connect-port]}

1. Получите идентификатор виртуальной машины, которую планируется подключить к сети:

   ```console
   openstack server list
   ```

1. Получите список сетей и входящих в них подсетей:

   ```console
   openstack network list
   ```

1. Получите список доступных портов в нужной сети:

   ```console
   openstack port list --network <ИМЯ_ИЛИ_ID_СЕТИ>
   ```

1. Присоедините выбранный порт к ВМ:

   ```console
   openstack server add port <ID_ВМ> <ID_ПОРТА>
   ```

1. Убедитесь, что порт успешно подключен к ВМ:

   ```console
   openstack port list --server <ID_ВМ>
   ```

### Создание нового порта {params[number=1.1.2;position=prefix;anchor=iaas-vm-add-net-create-port]}

1. Получите список сетей и входящих в них подсетей:

   ```console
   openstack network list
   ```

1. Получите список IP-адресов для подсети, к которой планируется выполнить подключение:

   ```console
   openstack subnet list --network <ИМЯ_ИЛИ_ID_СЕТИ>
   ```

1. Получите список групп безопасности:

   ```console
   openstack security group list
   ```

1. Создайте порт одним из способов:

   - В нужной сети и с группой безопасности `default`:

     ```console
     openstack port create <ИМЯ_ПОРТА> --network <ИМЯ_ИЛИ_ID_СЕТИ>
     ```

   - С указанием параметров:

     ```console
     openstack port create <ИМЯ_ПОРТА> \
                           --network <ИМЯ_ИЛИ_ID_СЕТИ> \
                           --mac-address <MAC-АДРЕС> \
                           --fixed-ip subnet=<ИМЯ_ИЛИ_ID_ПОДСЕТИ>,ip-address=<IP-АДРЕС_ПОРТА> \
                           --security-group <ID_ГРУППЫ_БЕЗОПАСНОСТИ>
     ```

     Чтобы посмотреть полный перечень поддерживаемых параметров, выполните команду:

     ```console
     openstack port create --help
     ```

     Также возможно создать порт с [опциями DHCP](https://github.com/Juniper/contrail-controller/wiki/Extra-DHCP-Options).

     При необходимости [установите порту Floating IP-адрес](../../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-add).

   В результате будет выведен идентификатор созданного порта и другая информация о нем.

1. Получите идентификатор виртуальной машины, которую планируется подключить к сети:

   ```console
   openstack server list
   ```

1. Присоедините созданный порт к ВМ:

   ```console
   openstack server add port <ID_ВМ> <ID_ПОРТА>
   ```

1. Убедитесь, что порт успешно подключен к ВМ:

   ```console
   openstack port list --server <ID_ВМ>
   ```

</tabpanel>
</tabs>

## Удаление сети ВМ {params[number=1.2;position=prefix;anchor=iaas-vm-add-net-delete]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **Облачные вычисления** → **Виртуальные машины**.
1. Выберите нужную ВМ и перейдите на вкладку **Сети**.
1. Выполните одно из действий для нужной сети:

   - Выберите с помощью флажка сеть, затем нажмите кнопку **Удалить**.
   - Нажмите ![ ](../../../../../assets/more-icon.svg "inline") для подключенной сети и выберите пункт **Удалить подключение**.

1. В появившемся окне нажмите кнопку **Подтвердить**.

Подключение сети к ВМ будет удалено, но созданный ранее порт останется в статусе **Не подключен**. Подробнее об удалении портов в разделе [Управление портами](../../../../../networks/vnet/instructions/ports#vnet-ports).

</tabpanel>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Получите ID виртуальной машины:

   ```console
   openstack server list
   ```

1. Получите список портов у ВМ:

   ```console
   openstack port list --server <ID_ВМ>
   ```

1. Удалите ненужный порт:

   ```console
   openstack port delete <ИМЯ_ИЛИ_ID_ПОРТА>
   ```

</tabpanel>
</tabs>