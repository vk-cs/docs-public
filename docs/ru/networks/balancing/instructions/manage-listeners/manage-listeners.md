# {heading(Управление прослушивателями)[id=balancing-manage-listeners]}

Вы можете управлять {linkto(../../concepts/about#balancing-load-balancer-objects)[text=прослушивателями]} балансировщика: просматривать, добавлять, редактировать, отключать и удалять.

## {heading(Просмотр информации о прослушивателе)[id=balancing-manage-listeners-list]}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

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
   - `operating_status` — {linkto(../../concepts/lb-statuses#balancing-lb-statuses-operating)[text=статус состояния]} прослушивателя.
   - `timeout_client_data` — тайм-аут бездействия клиента в миллисекундах.
   - `timeout_member_connect` — тайм-аут установки соединения балансировщика с бэкендом в миллисекундах.
   - `timeout_member_data` — тайм-аут бездействия бэкенда в миллисекундах.
   - `timeout_tcp_inspect` — время ожидания дополнительных TCP-пакетов для проверки содержимого в миллисекундах.

{/tab}
{/tabs}

## {heading(Создание прослушивателя)[id=balancing-manage-listeners-add]}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Определите идентификатор балансировщика, для которого создается прослушиватель:

   ```console
   openstack loadbalancer list
   ```

1. (Опционально) Определите идентификатор пула, который будет использоваться по умолчанию:

   ```console
   openstack loadbalancer pool list
   ```

1. Создайте прослушиватель:

   {tabs}
   {tab(Linux/macOS (bash, zsh))}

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

   {/tab}
   {tab(Windows (PowerShell))}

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

   {/tab}
   {/tabs}

   {note:info}
   Для протоколов `HTTP` и `TERMINATED_HTTPS` можно включить передачу на бэкенд заголовка `X-Forwarded-For`. Для этого добавьте аргумент `--insert-headers X-Forwarded-For=true`.
   {/note}

   Здесь:

   - `<ИМЯ_ПРОСЛУШИВАТЕЛЯ>` — название прослушивателя.
   - `<ПРОТОКОЛ>` — протокол балансировки. Возможные значения: `TCP`, `HTTP`, `HTTPS`, `TERMINATED_HTTPS`, `UDP`, `PROMETHEUS`. Прослушиватель с протоколом `PROMETHEUS` используется для {linkto(../../how-to-guides/lb-prometheus#balancing-lb-prometheus-listener)[text=мониторинга балансировщика]}, пул ему не назначается.
   - `<НОМЕР_ПОРТА>` — порт, на котором прослушиватель принимает соединения.
   - `<ID_ПУЛА>` — идентификатор пула по умолчанию. Аргумент можно не указывать и {linkto(#balancing-manage-listeners-edit)[text=назначить пул позже]}.
   - `<СЕРТИФИКАТ>` — ссылка на сертификат, который балансировщик использует для терминирования SSL-соединения. Аргумент указывается только для протокола `TERMINATED_HTTPS`, для остальных протоколов уберите его из команды.
   - `<CIDR>` — адреса подсетей, с которых разрешены подключения. Чтобы указать несколько значений, повторите аргумент `--allowed-cidr`. Если аргумент не указан, подключения разрешены с любых адресов.
   - `<ТАЙМ-АУТ_1>` — тайм-аут бездействия сервера. По умолчанию — `50000`.
   - `<ТАЙМ-АУТ_2>` — тайм-аут установки соединения балансировщика с сервером. По умолчанию — `5000`.
   - `<ТАЙМ-АУТ_3>` — тайм-аут бездействия клиента. По умолчанию — `50000`.
   - `<ТАЙМ-АУТ_4>` — ожидание дополнительных TCP-пакетов для проверки содержимого. По умолчанию — `0`.
   - `<ID_БАЛАНСИРОВЩИКА>` — идентификатор балансировщика, для которого создается прослушиватель.

   Значения тайм-аутов задаются в миллисекундах.

{/tab}
{/tabs}

## {heading(Редактирование прослушивателя)[id=balancing-manage-listeners-edit]}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Определите идентификатор прослушивателя:

   ```console
   openstack loadbalancer listener list
   ```

1. Измените параметры прослушивателя. Укажите только те аргументы, которые нужно изменить:

   {tabs}
   {tab(Linux/macOS (bash, zsh))}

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

   {/tab}
   {tab(Windows (PowerShell))}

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

   {/tab}
   {/tabs}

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

{/tab}
{/tabs}

## {heading(Отключение и включение прослушивателя)[id=balancing-manage-listeners-state]}

{note:warn}
После отключения прослушивателя балансировщик перестает принимать соединения на его порту. Убедитесь, что это не приведет к недоступности вашего сервиса.
{/note}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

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

{/tab}
{/tabs}

## {heading(Удаление прослушивателя)[id=balancing-manage-listeners-delete]}

{note:warn}
После удаления прослушивателя балансировщик перестает принимать соединения на его порту. Пул, который использовался прослушивателем по умолчанию, не удаляется.
{/note}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Определите идентификатор прослушивателя:

   ```console
   openstack loadbalancer listener list
   ```

1. Удалите прослушиватель:

   ```console
   openstack loadbalancer listener delete <ID_ПРОСЛУШИВАТЕЛЯ>
   ```

{/tab}
{/tabs}
