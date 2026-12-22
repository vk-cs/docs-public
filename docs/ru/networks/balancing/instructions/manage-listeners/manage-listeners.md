# Управление прослушивателями {params[number=1;position=prefix;anchor=balancing-manage-listeners]}

Вы можете управлять [прослушивателями](../../concepts/about#balancing-load-balancer-objects) балансировщика: просматривать, добавлять, редактировать, отключать и удалять.

## Просмотр информации о прослушивателе {params[number=1.1;position=prefix;anchor=balancing-manage-listeners-list]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Выведите список прослушивателей:

   ```console
   openstack loadbalancer listener list
   ```

   Чтобы вывести только прослушиватели одного балансировщика, добавьте аргумент `--loadbalancer <ID_БАЛАНСИРОВЩИКА>`.

1. Получите информацию о прослушивателе:

   ```console
   openstack loadbalancer listener show <ID_ПРОСЛУШИВАТЕЛЯ>
   ```

   В выводе команды:

   - `protocol` и `protocol_port` — протокол и порт, на которых прослушиватель принимает соединения.
   - `default_pool_id` — идентификатор пула по умолчанию.
   - `operating_status` — [статус состояния](../../concepts/lb-statuses#balancing-lb-statuses-operating) прослушивателя.
   - `timeout_client_data` — тайм-аут бездействия клиента в миллисекундах.
   - `timeout_member_connect` — тайм-аут установки соединения балансировщика с бэкендом в миллисекундах.
   - `timeout_member_data` — тайм-аут бездействия бэкенда в миллисекундах.
   - `timeout_tcp_inspect` — время ожидания дополнительных TCP-пакетов для проверки содержимого в миллисекундах.

</tabpanel>
</tabs>

## Создание прослушивателя {params[number=1.2;position=prefix;anchor=balancing-manage-listeners-add]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Определите идентификатор балансировщика, для которого создается прослушиватель:

   ```console
   openstack loadbalancer list
   ```

1. (Опционально) Определите идентификатор пула, который будет использоваться по умолчанию:

   ```console
   openstack loadbalancer pool list
   ```

1. Создайте прослушиватель:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer listener create \
       --name <ИМЯ_ПРОСЛУШИВАТЕЛЯ> \
       --protocol <ПРОТОКОЛ> \
       --protocol-port <НОМЕР_ПОРТА> \
       --default-pool <ID_ПУЛА> \
       --default-tls-container-ref <СЕРТИФИКАТ> \
       --allowed-cidr <CIDR> \
       --timeout-member-data <ТАЙМ-АУТ_1> \
       --timeout-member-connect <ТАЙМ-АУТ_2> \
       --timeout-client-data <ТАЙМ-АУТ_3> \
       --timeout-tcp-inspect <ТАЙМ-АУТ_4> \
       <ID_БАЛАНСИРОВЩИКА>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer listener create `
       --name <ИМЯ_ПРОСЛУШИВАТЕЛЯ> `
       --protocol <ПРОТОКОЛ> `
       --protocol-port <НОМЕР_ПОРТА> `
       --default-pool <ID_ПУЛА> `
       --default-tls-container-ref <СЕРТИФИКАТ> `
       --allowed-cidr <CIDR> `
       --timeout-member-data <ТАЙМ-АУТ_1> `
       --timeout-member-connect <ТАЙМ-АУТ_2> `
       --timeout-client-data <ТАЙМ-АУТ_3> `
       --timeout-tcp-inspect <ТАЙМ-АУТ_4> `
       <ID_БАЛАНСИРОВЩИКА>
   ```

   
   
   </tabpanel>
   </tabs>

   <info>

   
   Для протоколов `HTTP` и `TERMINATED_HTTPS` можно включить передачу на бэкенд заголовка `X-Forwarded-For`. Для этого добавьте аргумент `--insert-headers X-Forwarded-For=true`.
   

   </info>

   Здесь:

   - `<ИМЯ_ПРОСЛУШИВАТЕЛЯ>` — название прослушивателя.
   - `<ПРОТОКОЛ>` — протокол балансировки. Возможные значения: `TCP`, `HTTP`, `HTTPS`, `TERMINATED_HTTPS`, `UDP`, `PROMETHEUS`. Прослушиватель с протоколом `PROMETHEUS` используется для [мониторинга балансировщика](../../how-to-guides/lb-prometheus#balancing-lb-prometheus-listener), пул ему не назначается.
   - `<НОМЕР_ПОРТА>` — порт, на котором прослушиватель принимает соединения.
   - `<ID_ПУЛА>` — идентификатор пула по умолчанию. Аргумент можно не указывать и [назначить пул позже](#balancing-manage-listeners-edit).
   - `<СЕРТИФИКАТ>` — ссылка на сертификат, который балансировщик использует для терминирования SSL-соединения. Аргумент указывается только для протокола `TERMINATED_HTTPS`, для остальных протоколов уберите его из команды.
   - `<CIDR>` — адреса подсетей, с которых разрешены подключения. Чтобы указать несколько значений, повторите аргумент `--allowed-cidr`. Если аргумент не указан, подключения разрешены с любых адресов.
   - `<ТАЙМ-АУТ_1>` — тайм-аут бездействия сервера. По умолчанию — `50000`.
   - `<ТАЙМ-АУТ_2>` — тайм-аут установки соединения балансировщика с сервером. По умолчанию — `5000`.
   - `<ТАЙМ-АУТ_3>` — тайм-аут бездействия клиента. По умолчанию — `50000`.
   - `<ТАЙМ-АУТ_4>` — ожидание дополнительных TCP-пакетов для проверки содержимого. По умолчанию — `0`.
   - `<ID_БАЛАНСИРОВЩИКА>` — идентификатор балансировщика, для которого создается прослушиватель.

   Значения тайм-аутов задаются в миллисекундах.

</tabpanel>
</tabs>

## Редактирование прослушивателя {params[number=1.3;position=prefix;anchor=balancing-manage-listeners-edit]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Определите идентификатор прослушивателя:

   ```console
   openstack loadbalancer listener list
   ```

1. Измените параметры прослушивателя. Укажите только те аргументы, которые нужно изменить:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer listener set \
       --name <ИМЯ_ПРОСЛУШИВАТЕЛЯ> \
       --default-pool <ID_ПУЛА> \
       --default-tls-container-ref <СЕРТИФИКАТ> \
       --allowed-cidr <CIDR> \
       --timeout-member-data <ТАЙМ-АУТ_1> \
       --timeout-member-connect <ТАЙМ-АУТ_2> \
       --timeout-client-data <ТАЙМ-АУТ_3> \
       --timeout-tcp-inspect <ТАЙМ-АУТ_4> \
       <ID_ПРОСЛУШИВАТЕЛЯ>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer listener set `
       --name <ИМЯ_ПРОСЛУШИВАТЕЛЯ> `
       --default-pool <ID_ПУЛА> `
       --default-tls-container-ref <СЕРТИФИКАТ> `
       --allowed-cidr <CIDR> `
       --timeout-member-data <ТАЙМ-АУТ_1> `
       --timeout-member-connect <ТАЙМ-АУТ_2> `
       --timeout-client-data <ТАЙМ-АУТ_3> `
       --timeout-tcp-inspect <ТАЙМ-АУТ_4> `
       <ID_ПРОСЛУШИВАТЕЛЯ>
   ```

   
   
   </tabpanel>
   </tabs>

   Здесь:

   - `<ИМЯ_ПРОСЛУШИВАТЕЛЯ>` — новое название прослушивателя.
   - `<ID_ПУЛА>` — идентификатор пула по умолчанию.
   - `<СЕРТИФИКАТ>` — ссылка на сертификат, который балансировщик использует для терминирования SSL-соединения. Аргумент указывается только для протокола `TERMINATED_HTTPS`, для остальных протоколов уберите его из команды.
   - `<CIDR>` — адреса подсетей, с которых разрешены подключения. Чтобы указать несколько значений, повторите аргумент `--allowed-cidr`. Текущий список адресов заменяется новым, поэтому перечислите все нужные подсети.
   - `<ТАЙМ-АУТ_1>` — тайм-аут бездействия сервера в миллисекундах. По умолчанию — `50000`.
   - `<ТАЙМ-АУТ_2>` — тайм-аут установки соединения балансировщика с сервером в миллисекундах. По умолчанию — `5000`.
   - `<ТАЙМ-АУТ_3>` — тайм-аут бездействия клиента в миллисекундах. По умолчанию — `50000`.
   - `<ТАЙМ-АУТ_4>` — ожидание дополнительных TCP-пакетов для проверки содержимого в миллисекундах. По умолчанию — `0`.
   - `<ID_ПРОСЛУШИВАТЕЛЯ>` — идентификатор прослушивателя.

   Протокол и порт прослушивателя изменить нельзя. Чтобы их изменить, удалите прослушиватель и создайте его заново.

1. (Опционально) Чтобы отвязать от прослушивателя пул по умолчанию, выполните команду:

   ```console
   openstack loadbalancer listener unset --default-pool <ID_ПРОСЛУШИВАТЕЛЯ>
   ```

1. (Опционально) Чтобы снять ограничение по адресам и разрешить подключения с любых адресов, выполните команду:

   ```console
   openstack loadbalancer listener unset --allowed-cidrs <ID_ПРОСЛУШИВАТЕЛЯ>
   ```

</tabpanel>
</tabs>

## Отключение и включение прослушивателя {params[number=1.4;position=prefix;anchor=balancing-manage-listeners-state]}

<warn>


После отключения прослушивателя балансировщик перестает принимать соединения на его порту. Убедитесь, что это не приведет к недоступности вашего сервиса.

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Определите идентификатор прослушивателя:

   ```console
   openstack loadbalancer listener list
   ```

1. Отключите прослушиватель:

   ```console
   openstack loadbalancer listener set --disable <ID_ПРОСЛУШИВАТЕЛЯ>
   ```

   Прослушиватель перейдет в состояние `OFFLINE`.

1. Чтобы включить прослушиватель, выполните команду:

   ```console
   openstack loadbalancer listener set --enable <ID_ПРОСЛУШИВАТЕЛЯ>
   ```

</tabpanel>
</tabs>

## Удаление прослушивателя {params[number=1.5;position=prefix;anchor=balancing-manage-listeners-delete]}

<warn>


После удаления прослушивателя балансировщик перестает принимать соединения на его порту. Пул, который использовался прослушивателем по умолчанию, не удаляется.

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Определите идентификатор прослушивателя:

   ```console
   openstack loadbalancer listener list
   ```

1. Удалите прослушиватель:

   ```console
   openstack loadbalancer listener delete <ID_ПРОСЛУШИВАТЕЛЯ>
   ```

</tabpanel>
</tabs>
