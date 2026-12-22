# IP Source Guard {params[number=1;position=prefix;anchor=vnet-source-guard]}

Использование [IP Source Guard](../../../../networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-source-guard) защищает от атак с подменой IP-адреса с помощью списка разрешенных IP-адресов `allowed-address`. Через порт будет проходить только трафик с IP-адресов, указанных в списке.

Примеры использования IP Source Guard приведены в практических руководствах по организации [виртуального IP-адреса](../../../../networks/vnet/how-to-guides/vip-keepalived#vnet-vip-keepalived) и [VPN-туннеля](../../../../networks/vnet/how-to-guides/onpremise-connect/vpn-tunnel#vnet-vpn-tunnel).

## Добавление IP-адреса в список разрешенных адресов {params[number=1.1;position=prefix;anchor=vnet-source-guard-allowed-ip-add]}

<warn>


 С осторожностью применяйте список разрешенных IP-адресов на портах с [группой безопасности](../../../../networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-secgroups), которая ссылается сама на себя (пример: группа `default`).  Если вы создадите список разрешенных IP-адресов для порта с такой группой безопасности, трафик с этих IP-адресов окажется разрешен на всех портах сети, которым назначена эта же группа.

<details>
<summary>Как это работает?</summary>


Предположим, в сети `network` создан порт `port-vm-1`, которому назначена группа `default`. Для этого порта в список разрешенных IP-адресов добавлен `192.168.0.3`.

Тогда если в сети `network` создать порт `port-vm-2` и назначить ему группу `default`, то этот порт будет пропускать трафик с IP-адреса `192.168.0.3`, даже если для `port-vm-2` список разрешенных адресов пуст.
</details>

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. [Получите имя или идентификатор](../../../../networks/vnet/instructions/ports#vnet-ports-view) нужного порта.
1. Выполните команду:

   ```console
   openstack port set <ИМЯ_ИЛИ_ID_ПОРТА> --allowed-address ip-address=<IP-АДРЕС>
   ```

1. (Опционально) Повторите команду для других IP-адресов.

   Если необходимо разрешить выход с порта всего трафика, проходящего через виртуальную машину, используйте значение IP-адреса `0.0.0.0/0`. Опция полезна для промежуточных узлов сети, например для маршрутизатора, файервола или VPN-шлюза. Используйте опцию с осторожностью — она может сделать сеть уязвимой для атак.

</tabpanel>
</tabs>

## Удаление IP-адреса из списка разрешенных адресов {params[number=1.2;position=prefix;anchor=vnet-source-guard-allowed-ip-delete]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. [Получите имя или идентификатор](../../../../networks/vnet/instructions/ports#vnet-ports-view) нужного порта.
1. Выполните команду:

   ```console
   openstack port unset <ИМЯ_ИЛИ_ID_ПОРТА> --allowed-address ip-address=<IP-АДРЕС>,mac-address=<MAC-АДРЕС>
   ```

</tabpanel>
</tabs>

## Очистка списка разрешенных адресов для порта {params[number=1.3;position=prefix;anchor=vnet-source-guard-port-no-allowed]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. [Получите имя или идентификатор](../../../../networks/vnet/instructions/ports#vnet-ports-view) нужного порта.
1. Выполните команду:

   ```console
   openstack port set --no-allowed-address <ИМЯ_ИЛИ_ID_ПОРТА>
   ```

</tabpanel>
</tabs>

## Получение информации о поддерживаемых параметрах {params[number=1.4;position=prefix;anchor=vnet-source-guard-port-set-help]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что клиент OpenStack [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install), и [пройдите аутентификацию](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в проекте.
1. Узнайте, как изменять настройки порта, выполнив команду:

   ```console
   openstack port set --help
   ```

1. Узнайте, как сбросить настройки порта, выполнив команду:

   ```console
   openstack port unset --help
   ```

</tabpanel>
</tabs>
