# {heading(Управление пулами балансировки и бэкендами)[id=balancing-manage-pools]}

Вы можете управлять {linkto(../../concepts/about#balancing-load-balancer-objects)[text=пулами балансировки, бэкендами и проверками их доступности]}: просматривать, добавлять, редактировать, отключать и удалять.

## {heading(Управление пулами)[id=balancing-manage-balancer-pools]}

### {heading(Просмотр информации о пуле)[id=balancing-manage-pools-list]}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Выведите список пулов:

   ```console
   openstack loadbalancer pool list
   ```

1. Получите информацию о пуле:

   ```console
   openstack loadbalancer pool show <ID_ПУЛА>
   ```

   В выводе команды:

   - `operating_status` — {linkto(../../concepts/lb-statuses#balancing-lb-statuses-operating)[text=статус состояния]} пула.
   - `healthmonitor_id` — идентификатор объекта, проверяющего доступность бэкендов.
   - `members` — идентификаторы бэкендов пула.

{/tab}
{/tabs}

### {heading(Создание пула)[id=balancing-manage-pools-add]}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Определите идентификатор балансировщика, для которого создается пул:

   ```console
   openstack loadbalancer list
   ```

1. Определите идентификатор прослушивателя, для которого создается пул:

   ```console
   openstack loadbalancer listener list
   ```

1. Создайте пул:

   {tabs}
   {tab(Linux/macOS (bash, zsh))}

   ```console
   openstack loadbalancer pool create \
       --name <ИМЯ_ПУЛА> \
       --loadbalancer <ID_БАЛАНСИРОВЩИКА> \
       --listener <ID_ПРОСЛУШИВАТЕЛЯ> \
       --protocol <ПРОТОКОЛ_НАЗНАЧЕНИЯ> \
       --session-persistence=<СОХРАНЕНИЕ_СЕССИИ> \
       --lb-algorithm <АЛГОРИТМ_БАЛАНСИРОВКИ>
   ```

   {/tab}
   {tab(Windows (PowerShell))}

   ```console
   openstack loadbalancer pool create `
       --name <ИМЯ_ПУЛА> `
       --listener <ID_ПРОСЛУШИВАТЕЛЯ> `
       --loadbalancer <ID_БАЛАНСИРОВЩИКА> `
       --protocol <ПРОТОКОЛ_НАЗНАЧЕНИЯ> `
       --session-persistence=<СОХРАНЕНИЕ_СЕССИИ> `
       --lb-algorithm <АЛГОРИТМ_БАЛАНСИРОВКИ>
   ```

   {/tab}
   {/tabs}

   Здесь:

   - `<ИМЯ_ПУЛА>` — название пула.
   - `<ID_ПРОСЛУШИВАТЕЛЯ>` — идентификатор прослушивателя, для которого пул будет пулом по умолчанию.
   - `<ID_БАЛАНСИРОВЩИКА>` — идентификатор балансировщика, для которого создается пул.
   - `<ПРОТОКОЛ_НАЗНАЧЕНИЯ>` — протокол, по которому балансировщик обращается к бэкендам. Возможные значения: `HTTP`, `HTTPS`, `TCP`, `PROXY`, `UDP`. Протокол назначения должен быть совместим с протоколом балансировки, заданным для прослушивателя.
   - `<СОХРАНЕНИЕ_СЕССИИ>`  — включает сохранение сессии (sticky sessions). Задается в формате `ключ=значение`, например: `type=APP_COOKIE,cookie_name=PHPSESSIONID`.
   - `<АЛГОРИТМ_БАЛАНСИРОВКИ>` — {linkto(../../concepts/about#balancing-load-balancer-methods)[text=метод балансировки]}. Возможные значения: `ROUND_ROBIN`, `LEAST_CONNECTIONS`, `SOURCE_IP`.

{/tab}
{/tabs}

### {heading(Редактирование пула)[id=balancing-manage-pools-edit]}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Измените параметры пула. Укажите только те аргументы, которые нужно изменить:

   {tabs}
   {tab(Linux/macOS (bash, zsh))}

   ```console
   openstack loadbalancer pool set \
       --name <ИМЯ_ПУЛА> \
       --session-persistence=<СОХРАНЕНИЕ_СЕССИИ> \
       --lb-algorithm <АЛГОРИТМ_БАЛАНСИРОВКИ> \
       <ID_ПУЛА>
   ```
   {/tab}
   {tab(Windows (PowerShell))}

   ```console
   openstack loadbalancer pool set `
       --name <ИМЯ_ПУЛА> `
       --session-persistence=<СОХРАНЕНИЕ_СЕССИИ> `
       --lb-algorithm <АЛГОРИТМ_БАЛАНСИРОВКИ> `
       <ID_ПУЛА>
   ```
   {/tab}
   {/tabs}

   Здесь:

   - `<ИМЯ_ПУЛА>` — новое название пула.
   - `<СОХРАНЕНИЕ_СЕССИИ>` — настройки сохранения сессии (sticky sessions) в формате `ключ=значение`, например: `type=APP_COOKIE,cookie_name=PHPSESSIONID`.
   - `<АЛГОРИТМ_БАЛАНСИРОВКИ>` — {linkto(../../concepts/about#balancing-load-balancer-methods)[text=метод балансировки]}. Возможные значения: `ROUND_ROBIN`, `LEAST_CONNECTIONS`, `SOURCE_IP`.
   - `<ID_ПУЛА>` — идентификатор пула.

1. (Опционально) Чтобы отключить закрепление сессий, выполните команду:

   ```console
   openstack loadbalancer pool unset --session-persistence <ID_ПУЛА>
   ```

{/tab}
{/tabs}

### {heading(Отключение и включение пула)[id=balancing-manage-pools-state]}

{note:warn}
После отключения пула трафик на его бэкенды не передается. Убедитесь, что это не приведет к недоступности вашего сервиса.
{/note}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Отключите пул:

   ```console
   openstack loadbalancer pool set --disable <ID_ПУЛА>
   ```

   Пул перейдет в состояние `OFFLINE`. {linkto(../../concepts/lb-statuses#balancing-lb-statuses-operating)[text=Статус состояния]} балансировщика при этом не изменится на `ERROR`.

1. Чтобы включить пул, выполните команду:

   ```console
   openstack loadbalancer pool set --enable <ID_ПУЛА>
   ```

{/tab}
{/tabs}

### {heading(Удаление пула)[id=balancing-manage-pools-delete]}

{note:warn}
Пул нельзя удалить, пока он используется прослушивателем в качестве пула по умолчанию. Вместе с пулом удаляются его бэкенды и healthmonitor-объект.
{/note}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Определите {linkto(../manage-listeners#balancing-manage-listeners)[text=прослушиватель]}, который использует пул. Для этого выведите список прослушивателей и найдите тот, у которого в поле `default_pool_id` указан идентификатор пула:

   ```console
   openstack loadbalancer listener list
   openstack loadbalancer listener show <ID_ПРОСЛУШИВАТЕЛЯ>
   ```

1. Удалите прослушиватель:

   ```console
   openstack loadbalancer listener delete <ID_ПРОСЛУШИВАТЕЛЯ>
   ```

1. Удалите пул:

   ```console
   openstack loadbalancer pool delete <ID_ПУЛА>
   ```

{/tab}
{/tabs}

## {heading(Управление бэкендами)[id=balancing-manage-members]}

### {heading(Просмотр бэкендов)[id=balancing-manage-pools-members-list]}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Выведите список участников пула (бэкендов):

   ```console
   openstack loadbalancer member list <ID_ПУЛА>
   ```

   В выводе команды:

   - `id` — идентификатор бэкенда.
   - `address` и `protocol_port` — IP-адрес и порт бэкенда.
   - `operating_status` — {linkto(../../concepts/lb-statuses#balancing-lb-statuses-operating)[text=статус состояния]} бэкенда.
   - `weight` — весовой коэффициент бэкенда.

1. Чтобы получить подробную информацию о бэкенде, выполните команду:

   ```console
   openstack loadbalancer member show <ID_ПУЛА> <ID_БЭКЕНДА>
   ```

{/tab}
{/tabs}

### {heading(Добавление бэкенда)[id=balancing-manage-pools-members-add]}

{note:warn}
Все бэкенды в рамках одного пула должны использовать один и тот же порт.

Группы безопасности виртуальной машины должны разрешать трафик на порт и протокол назначения, а также трафик проверок доступности.
{/note}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Определите IP-адрес виртуальной машины, которая будет участником пула, и {linkto(../../../../networks/vnet/instructions/net#vnet-net-view)[text=идентификатор]} подсети, в которой она находится. Виртуальная машина должна находиться в подсети балансировщика или быть доступна из нее.
1. Добавьте бэкенд в пул:

   {tabs}
   {tab(Linux/macOS (bash, zsh))}

   ```console
   openstack loadbalancer member create \
       --name <ИМЯ_БЭКЕНДА> \
       --address <IP-АДРЕС_ВМ> \
       --subnet-id <ID_ПОДСЕТИ> \
       --protocol-port <НОМЕР_ПОРТА_НАЗНАЧЕНИЯ> \
       --weight <ВЕС> \
       <ID_ПУЛА>
   ```

   {/tab}
   {tab(Windows (PowerShell))}

   ```console
   openstack loadbalancer member create `
       --name <ИМЯ_БЭКЕНДА> `
       --address <IP-АДРЕС_ВМ> `
       --subnet-id <ID_ПОДСЕТИ> `
       --protocol-port <НОМЕР_ПОРТА_НАЗНАЧЕНИЯ> `
       --weight <ВЕС> `
       <ID_ПУЛА>
   ```

   {/tab}
   {/tabs}

1. (Опционально) Добавьте следующий бэкенд.

{/tab}
{/tabs}

### {heading(Редактирование бэкенда)[id=balancing-manage-pools-members-edit]}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Определите идентификатор участника пула (бэкенда):

   ```console
   openstack loadbalancer member list <ID_ПУЛА>
   ```

1. Измените параметры бэкенда. Укажите только те аргументы, которые нужно изменить:

   {tabs}
   {tab(Linux/macOS (bash, zsh))}

   ```console
   openstack loadbalancer member set \
       --name <ИМЯ_БЭКЕНДА> \
       --weight <ВЕС> \
       --monitor-port <ПОРТ_ПРОВЕРКИ> \
       --enable-backup \
       <ID_ПУЛА> <ID_БЭКЕНДА>
   ```
   {/tab}
   {tab(Windows (PowerShell))}

   ```console
   openstack loadbalancer member set `
       --name <ИМЯ_БЭКЕНДА> `
       --weight <ВЕС> `
       --monitor-port <ПОРТ_ПРОВЕРКИ> `
       --enable-backup `
       <ID_ПУЛА> <ID_БЭКЕНДА>
   ```
   {/tab}
   {/tabs}

   Здесь:

   - `<ИМЯ_БЭКЕНДА>` — новое название бэкенда.
   - `<ВЕС>` — весовой коэффициент бэкенда. Чем он больше, тем больше трафика получает бэкенд.
   - `<ПОРТ_ПРОВЕРКИ>` — порт, на который healthmonitor-объект отправляет проверки, если он отличается от порта бэкенда.
   - `--enable-backup` — сделать бэкенд резервным: он получает трафик, только когда недоступны все основные бэкенды. Чтобы вернуть бэкенд в основные, замените аргумент на `--disable-backup`.
   - `<ID_ПУЛА>` — идентификатор пула.
   - `<ID_БЭКЕНДА>` — идентификатор бэкенда.

   IP-адрес и порт бэкенда изменить нельзя. Чтобы их изменить, удалите бэкенд и добавьте его заново.

{/tab}
{/tabs}

### {heading(Вывод бэкенда из обслуживания (DRAINING))[id=balancing-manage-pools-members-drain]}

Бэкенд в состоянии `DRAINING` не принимает новые соединения, но завершает уже установленные.

{note:warn}
Если перевести в состояние `DRAINING` все бэкенды пула, то {linkto(../../concepts/lb-statuses#balancing-lb-statuses-operating)[text=статус состояния]} балансировщика изменится на `ERROR`.
{/note}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Определите идентификатор участника пула (бэкенда):

   ```console
   openstack loadbalancer member list <ID_ПУЛА>
   ```

1. Установите для бэкенда весовой коэффициент `0`:

   ```console
   openstack loadbalancer member set --weight 0 <ID_ПУЛА> <ID_БЭКЕНДА>
   ```

   Статус состояния бэкенда изменится на `DRAINING`.

Чтобы вернуть бэкенд в работу, установите для него весовой коэффициент больше `0`. Пример:

   ```console
   openstack loadbalancer member set --weight 10 <ID_ПУЛА> <ID_БЭКЕНДА>
   ```

   Статус состояния бэкенда изменится на `ONLINE`.

{/tab}
{/tabs}

### {heading(Отключение и включение бэкенда)[id=balancing-manage-pools-members-state]}

{note:warn}
Если отключить все бэкенды пула, то {linkto(../../concepts/lb-statuses#balancing-lb-statuses-operating)[text=статус состояния]} балансировщика изменится на `ERROR`.
{/note}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Определите идентификатор участника пула (бэкенда):

   ```console
   openstack loadbalancer member list <ID_ПУЛА>
   ```

1. Отключите бэкенд:

   ```console
   openstack loadbalancer member set --disable <ID_ПУЛА> <ID_БЭКЕНДА>
   ```

   Бэкенд перейдет в состояние `OFFLINE`.

1. Чтобы включить бэкенд, выполните команду:

   ```console
   openstack loadbalancer member set --enable <ID_ПУЛА> <ID_БЭКЕНДА>
   ```

{/tab}
{/tabs}

### {heading(Удаление бэкенда)[id=balancing-manage-pools-members-delete]}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Определите идентификатор участника пула (бэкенда):

   ```console
   openstack loadbalancer member list <ID_ПУЛА>
   ```

1. (Опционально) Чтобы не прерывать активные соединения, {linkto(#balancing-manage-pools-members-drain)[text=переведите бэкенд в состояние DRAINING]} и дождитесь их завершения.
1. Удалите бэкенд:

   ```console
   openstack loadbalancer member delete --wait <ID_ПУЛА> <ID_БЭКЕНДА>
   ```

{/tab}
{/tabs}

## {heading(Управление проверками доступности)[id=balancing-manage-healthmonitor]}

### {heading(Добавление проверки доступности)[id=balancing-manage-pools-healthmonitor-add]}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Создайте healthmonitor-объект:

   {tabs}
   {tab(Linux/macOS (bash, zsh))}

   ```console
   openstack loadbalancer healthmonitor create \
       --name <ИМЯ_HEALTHMONITOR-ОБЪЕКТА> \
       --type <ТИП_ПРОВЕРКИ> \
       --delay <ЗАДЕРЖКА_В_СЕКУНДАХ> \
       --timeout <ТАЙМ-АУТ_В_СЕКУНДАХ> \
       --max-retries <КОЛИЧЕСТВО_УСПЕШНЫХ_ПРОВЕРОК> \
       --max-retries-down <КОЛИЧЕСТВО_НЕУСПЕШНЫХ_ПРОВЕРОК> \
       <ID_ПУЛА>
   ```

   {/tab}
   {tab(Windows (PowerShell))}

   ```console
   openstack loadbalancer healthmonitor create `
       --name <ИМЯ_HEALTHMONITOR-ОБЪЕКТА> `
       --type <ТИП_ПРОВЕРКИ> `
       --delay <ЗАДЕРЖКА_В_СЕКУНДАХ> `
       --timeout <ТАЙМ-АУТ_В_СЕКУНДАХ> `
       --max-retries <КОЛИЧЕСТВО_УСПЕШНЫХ_ПРОВЕРОК> `
       --max-retries-down <КОЛИЧЕСТВО_НЕУСПЕШНЫХ_ПРОВЕРОК> `
       <ID_ПУЛА>
   ```

   {/tab}
   {/tabs}

   Здесь:

   - `<ИМЯ_HEALTHMONITOR-ОБЪЕКТА>` — имя проверки доступности.
   - `<ТИП_ПРОВЕРКИ>` — тип проверки. Возможные значения: `TCP`, `HTTP`.
   - `<ЗАДЕРЖКА_В_СЕКУНДАХ>` — интервал между проверками.
   - `<ТАЙМ-АУТ_В_СЕКУНДАХ>` — время ожидания ответа на проверку. Должно быть меньше интервала.
   - `<КОЛИЧЕСТВО_УСПЕШНЫХ_ПРОВЕРОК>` — сколько проверок подряд должно пройти успешно, чтобы бэкенд получил статус `ONLINE`.
   - `<КОЛИЧЕСТВО_НЕУСПЕШНЫХ_ПРОВЕРОК>` — сколько проверок подряд может завершиться неудачей, прежде чем бэкенд получит статус `ERROR`.
   - `<ID_ПУЛА>` — идентификатор пула балансировки.

{/tab}
{/tabs}

### {heading(Просмотр конфигурации проверки доступности)[id=balancing-manage-pools-healthmonitor-info]}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Определите идентификатор healthmonitor-объекта. Он указан в поле `healthmonitor_id`:

   ```console
   openstack loadbalancer pool show <ID_ПУЛА>
   ```

1. Получите подробную информацию о конфигурации проверки:

   ```console
   openstack loadbalancer healthmonitor show <ID_HEALTHMONITOR-ОБЪЕКТА>
   ```

{/tab}
{/tabs}

### {heading(Редактирование проверки доступности)[id=balancing-manage-pools-healthmonitor-edit]}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Определите идентификатор healthmonitor-объекта. Он указан в поле `healthmonitor_id`:

   ```console
   openstack loadbalancer pool show <ID_ПУЛА>
   ```

1. Измените параметры проверки. Укажите только те аргументы, которые нужно изменить:

   {tabs}
   {tab(Linux/macOS (bash, zsh))}

   ```console
   openstack loadbalancer healthmonitor set \
       --name <ИМЯ_HEALTHMONITOR-ОБЪЕКТА> \
       --delay <ЗАДЕРЖКА_В_СЕКУНДАХ> \
       --timeout <ТАЙМ-АУТ_В_СЕКУНДАХ> \
       --max-retries <КОЛИЧЕСТВО_УСПЕШНЫХ_ПРОВЕРОК> \
       --max-retries-down <КОЛИЧЕСТВО_НЕУСПЕШНЫХ_ПРОВЕРОК> \
       <ID_HEALTHMONITOR-ОБЪЕКТА>
   ```
   {/tab}
   {tab(Windows (PowerShell))}

   ```console
   openstack loadbalancer healthmonitor set `
       --name <ИМЯ_HEALTHMONITOR-ОБЪЕКТА> `
       --delay <ЗАДЕРЖКА_В_СЕКУНДАХ> `
       --timeout <ТАЙМ-АУТ_В_СЕКУНДАХ> `
       --max-retries <КОЛИЧЕСТВО_УСПЕШНЫХ_ПРОВЕРОК> `
       --max-retries-down <КОЛИЧЕСТВО_НЕУСПЕШНЫХ_ПРОВЕРОК> `
       <ID_HEALTHMONITOR-ОБЪЕКТА>
   ```
   {/tab}
   {/tabs}

   Здесь:

   - `<ИМЯ_HEALTHMONITOR-ОБЪЕКТА>` — новое имя проверки доступности.
   - `<ЗАДЕРЖКА_В_СЕКУНДАХ>` — интервал между проверками.
   - `<ТАЙМ-АУТ_В_СЕКУНДАХ>` — время ожидания ответа на проверку. Должно быть меньше интервала.
   - `<КОЛИЧЕСТВО_УСПЕШНЫХ_ПРОВЕРОК>` — сколько проверок подряд должно пройти успешно, чтобы бэкенд получил статус `ONLINE`.
   - `<КОЛИЧЕСТВО_НЕУСПЕШНЫХ_ПРОВЕРОК>` — сколько проверок подряд может завершиться неудачей, прежде чем бэкенд получит статус `ERROR`.
   - `<ID_HEALTHMONITOR-ОБЪЕКТА>` — идентификатор проверки доступности.

{/tab}
{/tabs}

### {heading(Отключение и включение проверки доступности)[id=balancing-manage-pools-healthmonitor-state]}

{note:warn}
Пока проверка доступности отключена, состояние бэкендов не отслеживается. Трафик может передаваться на недоступные бэкенды.
{/note}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Определите идентификатор healthmonitor-объекта. Он указан в поле `healthmonitor_id`:

   ```console
   openstack loadbalancer pool show <ID_ПУЛА>
   ```

1. Отключите проверку:

   ```console
   openstack loadbalancer healthmonitor set --disable <ID_HEALTHMONITOR-ОБЪЕКТА>
   ```

1. Чтобы включить проверку, выполните команду:

   ```console
   openstack loadbalancer healthmonitor set --enable <ID_HEALTHMONITOR-ОБЪЕКТА>
   ```

{/tab}
{/tabs}

### {heading(Удаление проверки доступности)[id=balancing-manage-pools-healthmonitor-delete]}

{tabs}

{tab(OpenStack CLI)}

1. Убедитесь, что:

   1. OpenStack CLI {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install)[text=установлен]} вместе с {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package)[text=дополнительным пакетом]} `python-octaviaclient`.
   1. Вы можете {linkto(../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize)[text=авторизоваться]} в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Определите идентификатор healthmonitor-объекта. Он указан в поле `healthmonitor_id`:

   ```console
   openstack loadbalancer pool show <ID_ПУЛА>
   ```

1. Удалите healthmonitor-объект:

   ```console
   openstack loadbalancer healthmonitor delete --wait <ID_HEALTHMONITOR-ОБЪЕКТА>
   ```

   После удаления бэкенды пула получат статус `NO_MONITOR`.

{/tab}
{/tabs}
