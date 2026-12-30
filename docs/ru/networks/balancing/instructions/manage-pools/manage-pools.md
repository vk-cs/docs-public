# Управление пулами балансировки и бэкендами {params[number=1;position=prefix;anchor=balancing-manage-pools]}

Вы можете управлять [пулами балансировки, бэкендами и проверками их доступности](../../concepts/about#balancing-load-balancer-objects): просматривать, добавлять, редактировать, отключать и удалять.

## Управление пулами {params[number=1.1;position=prefix;anchor=balancing-manage-balancer-pools]}

### Просмотр информации о пуле {params[number=1.1.1;position=prefix;anchor=balancing-manage-pools-list]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Выведите список пулов:

   ```console
   openstack loadbalancer pool list
   ```

1. Получите информацию о пуле:

   ```console
   openstack loadbalancer pool show <ID_ПУЛА>
   ```

   В выводе команды:

   - `operating_status` — [статус состояния](../../concepts/lb-statuses#balancing-lb-statuses-operating) пула.
   - `healthmonitor_id` — идентификатор объекта, проверяющего доступность бэкендов.
   - `members` — идентификаторы бэкендов пула.

</tabpanel>
</tabs>

### Создание пула {params[number=1.1.2;position=prefix;anchor=balancing-manage-pools-add]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Определите идентификатор балансировщика, для которого создается пул:

   ```console
   openstack loadbalancer list
   ```

1. Определите идентификатор прослушивателя, для которого создается пул:

   ```console
   openstack loadbalancer listener list
   ```

1. Создайте пул:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer pool create \
       --name <ИМЯ_ПУЛА> \
       --loadbalancer <ID_БАЛАНСИРОВЩИКА> \
       --listener <ID_ПРОСЛУШИВАТЕЛЯ> \
       --protocol <ПРОТОКОЛ_НАЗНАЧЕНИЯ> \
       --session-persistence=<СОХРАНЕНИЕ_СЕССИИ> \
       --lb-algorithm <АЛГОРИТМ_БАЛАНСИРОВКИ>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer pool create `
       --name <ИМЯ_ПУЛА> `
       --listener <ID_ПРОСЛУШИВАТЕЛЯ> `
       --loadbalancer <ID_БАЛАНСИРОВЩИКА> `
       --protocol <ПРОТОКОЛ_НАЗНАЧЕНИЯ> `
       --session-persistence=<СОХРАНЕНИЕ_СЕССИИ> `
       --lb-algorithm <АЛГОРИТМ_БАЛАНСИРОВКИ>
   ```

   
   
   </tabpanel>
   </tabs>

   Здесь:

   - `<ИМЯ_ПУЛА>` — название пула.
   - `<ID_ПРОСЛУШИВАТЕЛЯ>` — идентификатор прослушивателя, для которого пул будет пулом по умолчанию.
   - `<ID_БАЛАНСИРОВЩИКА>` — идентификатор балансировщика, для которого создается пул.
   - `<ПРОТОКОЛ_НАЗНАЧЕНИЯ>` — протокол, по которому балансировщик обращается к бэкендам. Возможные значения: `HTTP`, `HTTPS`, `TCP`, `PROXY`, `UDP`. Протокол назначения должен быть совместим с протоколом балансировки, заданным для прослушивателя.
   - `<СОХРАНЕНИЕ_СЕССИИ>`  — включает сохранение сессии (sticky sessions). Задается в формате `ключ=значение`, например: `type=APP_COOKIE,cookie_name=PHPSESSIONID`.
   - `<АЛГОРИТМ_БАЛАНСИРОВКИ>` — [метод балансировки](../../concepts/about#balancing-load-balancer-methods). Возможные значения: `ROUND_ROBIN`, `LEAST_CONNECTIONS`, `SOURCE_IP`.

</tabpanel>
</tabs>

### Редактирование пула {params[number=1.1.3;position=prefix;anchor=balancing-manage-pools-edit]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Измените параметры пула. Укажите только те аргументы, которые нужно изменить:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer pool set \
       --name <ИМЯ_ПУЛА> \
       --session-persistence=<СОХРАНЕНИЕ_СЕССИИ> \
       --lb-algorithm <АЛГОРИТМ_БАЛАНСИРОВКИ> \
       <ID_ПУЛА>
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer pool set `
       --name <ИМЯ_ПУЛА> `
       --session-persistence=<СОХРАНЕНИЕ_СЕССИИ> `
       --lb-algorithm <АЛГОРИТМ_БАЛАНСИРОВКИ> `
       <ID_ПУЛА>
   ```
   
   
   </tabpanel>
   </tabs>

   Здесь:

   - `<ИМЯ_ПУЛА>` — новое название пула.
   - `<СОХРАНЕНИЕ_СЕССИИ>` — настройки сохранения сессии (sticky sessions) в формате `ключ=значение`, например: `type=APP_COOKIE,cookie_name=PHPSESSIONID`.
   - `<АЛГОРИТМ_БАЛАНСИРОВКИ>` — [метод балансировки](../../concepts/about#balancing-load-balancer-methods). Возможные значения: `ROUND_ROBIN`, `LEAST_CONNECTIONS`, `SOURCE_IP`.
   - `<ID_ПУЛА>` — идентификатор пула.

1. (Опционально) Чтобы отключить закрепление сессий, выполните команду:

   ```console
   openstack loadbalancer pool unset --session-persistence <ID_ПУЛА>
   ```

</tabpanel>
</tabs>

### Отключение и включение пула {params[number=1.1.4;position=prefix;anchor=balancing-manage-pools-state]}

<warn>


После отключения пула трафик на его бэкенды не передается. Убедитесь, что это не приведет к недоступности вашего сервиса.

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Отключите пул:

   ```console
   openstack loadbalancer pool set --disable <ID_ПУЛА>
   ```

   Пул перейдет в состояние `OFFLINE`. [Статус состояния](../../concepts/lb-statuses#balancing-lb-statuses-operating) балансировщика при этом не изменится на `ERROR`.

1. Чтобы включить пул, выполните команду:

   ```console
   openstack loadbalancer pool set --enable <ID_ПУЛА>
   ```

</tabpanel>
</tabs>

### Удаление пула {params[number=1.1.5;position=prefix;anchor=balancing-manage-pools-delete]}

<warn>


Пул нельзя удалить, пока он используется прослушивателем в качестве пула по умолчанию. Вместе с пулом удаляются его бэкенды и healthmonitor-объект.

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Определите [прослушиватель](../manage-listeners#balancing-manage-listeners), который использует пул. Для этого выведите список прослушивателей и найдите тот, у которого в поле `default_pool_id` указан идентификатор пула:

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

</tabpanel>
</tabs>

## Управление бэкендами {params[number=1.2;position=prefix;anchor=balancing-manage-members]}

### Просмотр бэкендов {params[number=1.2.1;position=prefix;anchor=balancing-manage-pools-members-list]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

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
   - `operating_status` — [статус состояния](../../concepts/lb-statuses#balancing-lb-statuses-operating) бэкенда.
   - `weight` — весовой коэффициент бэкенда.

1. Чтобы получить подробную информацию о бэкенде, выполните команду:

   ```console
   openstack loadbalancer member show <ID_ПУЛА> <ID_БЭКЕНДА>
   ```

</tabpanel>
</tabs>

### Добавление бэкенда {params[number=1.2.2;position=prefix;anchor=balancing-manage-pools-members-add]}

<warn>


Все бэкенды в рамках одного пула должны использовать один и тот же порт.

Группы безопасности виртуальной машины должны разрешать трафик на порт и протокол назначения, а также трафик проверок доступности.

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Определите IP-адрес виртуальной машины, которая будет участником пула, и [идентификатор](../../../../networks/vnet/instructions/net#vnet-net-view) подсети, в которой она находится. Виртуальная машина должна находиться в подсети балансировщика или быть доступна из нее.
1. Добавьте бэкенд в пул:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer member create \
       --name <ИМЯ_БЭКЕНДА> \
       --address <IP-АДРЕС_ВМ> \
       --subnet-id <ID_ПОДСЕТИ> \
       --protocol-port <НОМЕР_ПОРТА_НАЗНАЧЕНИЯ> \
       --weight <ВЕС> \
       <ID_ПУЛА>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer member create `
       --name <ИМЯ_БЭКЕНДА> `
       --address <IP-АДРЕС_ВМ> `
       --subnet-id <ID_ПОДСЕТИ> `
       --protocol-port <НОМЕР_ПОРТА_НАЗНАЧЕНИЯ> `
       --weight <ВЕС> `
       <ID_ПУЛА>
   ```

   
   
   </tabpanel>
   </tabs>

1. (Опционально) Добавьте следующий бэкенд.

</tabpanel>
</tabs>

### Редактирование бэкенда {params[number=1.2.3;position=prefix;anchor=balancing-manage-pools-members-edit]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Определите идентификатор участника пула (бэкенда):

   ```console
   openstack loadbalancer member list <ID_ПУЛА>
   ```

1. Измените параметры бэкенда. Укажите только те аргументы, которые нужно изменить:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer member set \
       --name <ИМЯ_БЭКЕНДА> \
       --weight <ВЕС> \
       --monitor-port <ПОРТ_ПРОВЕРКИ> \
       --enable-backup \
       <ID_ПУЛА> <ID_БЭКЕНДА>
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer member set `
       --name <ИМЯ_БЭКЕНДА> `
       --weight <ВЕС> `
       --monitor-port <ПОРТ_ПРОВЕРКИ> `
       --enable-backup `
       <ID_ПУЛА> <ID_БЭКЕНДА>
   ```
   
   
   </tabpanel>
   </tabs>

   Здесь:

   - `<ИМЯ_БЭКЕНДА>` — новое название бэкенда.
   - `<ВЕС>` — весовой коэффициент бэкенда. Чем он больше, тем больше трафика получает бэкенд.
   - `<ПОРТ_ПРОВЕРКИ>` — порт, на который healthmonitor-объект отправляет проверки, если он отличается от порта бэкенда.
   - `--enable-backup` — сделать бэкенд резервным: он получает трафик, только когда недоступны все основные бэкенды. Чтобы вернуть бэкенд в основные, замените аргумент на `--disable-backup`.
   - `<ID_ПУЛА>` — идентификатор пула.
   - `<ID_БЭКЕНДА>` — идентификатор бэкенда.

   IP-адрес и порт бэкенда изменить нельзя. Чтобы их изменить, удалите бэкенд и добавьте его заново.

</tabpanel>
</tabs>

### Вывод бэкенда из обслуживания (DRAINING) {params[number=1.2.4;position=prefix;anchor=balancing-manage-pools-members-drain]}

Бэкенд в состоянии `DRAINING` не принимает новые соединения, но завершает уже установленные.

<warn>


Если перевести в состояние `DRAINING` все бэкенды пула, то [статус состояния](../../concepts/lb-statuses#balancing-lb-statuses-operating) балансировщика изменится на `ERROR`.

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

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

</tabpanel>
</tabs>

### Отключение и включение бэкенда {params[number=1.2.5;position=prefix;anchor=balancing-manage-pools-members-state]}

<warn>


Если отключить все бэкенды пула, то [статус состояния](../../concepts/lb-statuses#balancing-lb-statuses-operating) балансировщика изменится на `ERROR`.

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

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

</tabpanel>
</tabs>

### Удаление бэкенда {params[number=1.2.6;position=prefix;anchor=balancing-manage-pools-members-delete]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Определите идентификатор участника пула (бэкенда):

   ```console
   openstack loadbalancer member list <ID_ПУЛА>
   ```

1. (Опционально) Чтобы не прерывать активные соединения, [переведите бэкенд в состояние DRAINING](#balancing-manage-pools-members-drain) и дождитесь их завершения.
1. Удалите бэкенд:

   ```console
   openstack loadbalancer member delete --wait <ID_ПУЛА> <ID_БЭКЕНДА>
   ```

</tabpanel>
</tabs>

## Управление проверками доступности {params[number=1.3;position=prefix;anchor=balancing-manage-healthmonitor]}

### Добавление проверки доступности {params[number=1.3.1;position=prefix;anchor=balancing-manage-pools-healthmonitor-add]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Создайте healthmonitor-объект:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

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

   
   
   </tabpanel>
   <tabpanel>
   
   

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

   
   
   </tabpanel>
   </tabs>

   Здесь:

   - `<ИМЯ_HEALTHMONITOR-ОБЪЕКТА>` — имя проверки доступности.
   - `<ТИП_ПРОВЕРКИ>` — тип проверки. Возможные значения: `TCP`, `HTTP`.
   - `<ЗАДЕРЖКА_В_СЕКУНДАХ>` — интервал между проверками.
   - `<ТАЙМ-АУТ_В_СЕКУНДАХ>` — время ожидания ответа на проверку. Должно быть меньше интервала.
   - `<КОЛИЧЕСТВО_УСПЕШНЫХ_ПРОВЕРОК>` — сколько проверок подряд должно пройти успешно, чтобы бэкенд получил статус `ONLINE`.
   - `<КОЛИЧЕСТВО_НЕУСПЕШНЫХ_ПРОВЕРОК>` — сколько проверок подряд может завершиться неудачей, прежде чем бэкенд получит статус `ERROR`.
   - `<ID_ПУЛА>` — идентификатор пула балансировки.

</tabpanel>
</tabs>

### Просмотр конфигурации проверки доступности {params[number=1.3.2;position=prefix;anchor=balancing-manage-pools-healthmonitor-info]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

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

</tabpanel>
</tabs>

### Редактирование проверки доступности {params[number=1.3.3;position=prefix;anchor=balancing-manage-pools-healthmonitor-edit]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Определите идентификатор пула:

   ```console
   openstack loadbalancer pool list
   ```

1. Определите идентификатор healthmonitor-объекта. Он указан в поле `healthmonitor_id`:

   ```console
   openstack loadbalancer pool show <ID_ПУЛА>
   ```

1. Измените параметры проверки. Укажите только те аргументы, которые нужно изменить:

   <tabs>
   <tablist>
   <tab>Linux/macOS (bash, zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer healthmonitor set \
       --name <ИМЯ_HEALTHMONITOR-ОБЪЕКТА> \
       --delay <ЗАДЕРЖКА_В_СЕКУНДАХ> \
       --timeout <ТАЙМ-АУТ_В_СЕКУНДАХ> \
       --max-retries <КОЛИЧЕСТВО_УСПЕШНЫХ_ПРОВЕРОК> \
       --max-retries-down <КОЛИЧЕСТВО_НЕУСПЕШНЫХ_ПРОВЕРОК> \
       <ID_HEALTHMONITOR-ОБЪЕКТА>
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   openstack loadbalancer healthmonitor set `
       --name <ИМЯ_HEALTHMONITOR-ОБЪЕКТА> `
       --delay <ЗАДЕРЖКА_В_СЕКУНДАХ> `
       --timeout <ТАЙМ-АУТ_В_СЕКУНДАХ> `
       --max-retries <КОЛИЧЕСТВО_УСПЕШНЫХ_ПРОВЕРОК> `
       --max-retries-down <КОЛИЧЕСТВО_НЕУСПЕШНЫХ_ПРОВЕРОК> `
       <ID_HEALTHMONITOR-ОБЪЕКТА>
   ```
   
   
   </tabpanel>
   </tabs>

   Здесь:

   - `<ИМЯ_HEALTHMONITOR-ОБЪЕКТА>` — новое имя проверки доступности.
   - `<ЗАДЕРЖКА_В_СЕКУНДАХ>` — интервал между проверками.
   - `<ТАЙМ-АУТ_В_СЕКУНДАХ>` — время ожидания ответа на проверку. Должно быть меньше интервала.
   - `<КОЛИЧЕСТВО_УСПЕШНЫХ_ПРОВЕРОК>` — сколько проверок подряд должно пройти успешно, чтобы бэкенд получил статус `ONLINE`.
   - `<КОЛИЧЕСТВО_НЕУСПЕШНЫХ_ПРОВЕРОК>` — сколько проверок подряд может завершиться неудачей, прежде чем бэкенд получит статус `ERROR`.
   - `<ID_HEALTHMONITOR-ОБЪЕКТА>` — идентификатор проверки доступности.

</tabpanel>
</tabs>

### Отключение и включение проверки доступности {params[number=1.3.4;position=prefix;anchor=balancing-manage-pools-healthmonitor-state]}

<warn>


Пока проверка доступности отключена, состояние бэкендов не отслеживается. Трафик может передаваться на недоступные бэкенды.

</warn>

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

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

</tabpanel>
</tabs>

### Удаление проверки доступности {params[number=1.3.5;position=prefix;anchor=balancing-manage-pools-healthmonitor-delete]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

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

</tabpanel>
</tabs>
