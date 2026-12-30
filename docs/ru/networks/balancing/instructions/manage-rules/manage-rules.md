# Управление правилами балансировки {params[number=1;position=prefix;anchor=balancing-manage-rules]}

Вы можете управлять правилами балансировки выбранного балансировщика нагрузки: просматривать, добавлять, редактировать и удалять их.

## Добавление правила {params[number=1.1;position=prefix;anchor=balancing-manage-rules-add]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Балансировщики нагрузки**.
1. Нажмите на имя балансировщика.
1. В секции **Правила балансировки** нажмите кнопку **Добавить правило**.
1. Задайте параметры правила:

   - **Протоколы и порты**:

     - Протокол балансировки и порт, который будет использоваться балансировщиком.
     - Протокол и порт назначения.

     При выборе протокола балансировки `TCP` доступны два протокола назначения: `TCP` или `PROXY`. Proxy-протокол можно использовать, если он поддерживается серверами, которые находятся за балансировщиком.

   - **Метод балансировки**:

     - `LEAST_CONNECTIONS`: использовать бэкенд, к которому установлено наименьшее число соединений.
     - `ROUND_ROBIN`: перебирать последовательно все бэкенды.
     - `SOURCE_IP`: закреплять бэкенд для обработки трафика за конкретным IP-адресом клиента.

   - **Разрешенные CIDR**: IP-адреса или адреса подсетей, с которых разрешены подключения к балансировщику. Этот параметр может использоваться для ограничения доступа к балансировщику только с доверенных адресов.

     Если параметр не задан, то разрешено подключение с любых IP-адресов (что эквивалентно CIDR `0.0.0.0/0`).

   - **Timeout параметры**:

     - `Client data`: тайм-аут неактивности клиента.
     - `Member connect`: тайм-аут установки соединения с бэкендом.
     - `Member data`: тайм-аут неактивности бэкенда.
     - `TCP inspect`: тайм-аут ожидания дополнительных TCP-сегментов при инспекции контента.

     Значения тайм-аутов задаются в миллисекундах. Минимальное значение — `0`, максимальное — `2073600000` (576 часов).

   - **Отправлять заголовок X-Forwarded-For** (только для протоколов балансировки HTTP и TERMINATED_HTTPS): опция, позволяющая включить отправку на бэкенд соответствующего HTTP-заголовка. По умолчанию опция выключена.
   - **Sticky sessions**: опция обеспечивает длительные сессии соединения с сервером c сохранением данных на протяжении всей сессии.

     Если опция включена, запросы распределяются между серверами по выбранному методу балансировки, но после соединения сессия закрепляется за выбранным сервером. Все последующие запросы этой сессии будут направляться на тот же сервер без учета метода балансировки. Сессия не прекращается, пока пользователь сам не завершит ее или пока сервер не станет недоступным. В таком случае запросы будут отправляться к другому серверу по правилам балансировки.

     Поле **Тип** позволяет настроить определение сессии:

     - **по APP-cookie**: сессия определяется по cookie, заданной в коде приложения. Если выбран этот параметр, в поле **Cookie name** укажите cookie, по которой определяется сессия.
     - **по HTTP-cookie**: сессия определяется по cookie, которую балансировщик нагрузки создает во время соединения с сервером и прикрепляет к сессии.
     - **по Source IP**: для привязки сессии к серверу используется IP-адрес клиента. Используйте этот тип, только если IP-адрес клиента не изменяется за время сессии.

   - **Применить для следующих инстансов**: инструменты для выбора инстансов виртуальных машин, которые будут выступать бэкендами для балансировщика. Можно добавить инстанс либо выбрав его из списка, либо выбрав тег, назначенный инстансу.

     <info>

     
     Группы безопасности для выбранных виртуальных машин должны быть настроены так, чтобы разрешать трафик на порт и протокол назначения.
     

     </info>

   - **Сертификат** (только для протокола TERMINATED_HTTPS): сертификат, который будет использоваться балансировщиком для терминирования SSL-соединения.

     Можно загрузить новый SSL-сертификат или выбрать загруженный ранее.

     <tabs>
     <tablist>
     <tab>Загрузить новый сертификат</tab>
     <tab>Выбрать из существующих</tab>
     </tablist>
     <tabpanel>
     
     

     1. Выберите **Загрузить новый сертификат** из выпадающего списка.
     1. Заполните поля:
      
        - **Название сертификата**: введите имя. Пример: `example-com-2024`.
        - **Сертификат или цепочка сертификатов**: загрузите файл сертификата.
        - **Приватный ключ**: загрузите файл приватного ключа.
        - **Пароль**: загрузите файл с паролем приватного ключа, если он зашифрован.
         
     
     
     </tabpanel>
     <tabpanel>
     
     

     Если сертификат был загружен ранее, выберите его из выпадающего списка.

     
     
     </tabpanel>
     </tabs>

1. Нажмите кнопку **Следующий шаг**.
1. Заполните параметры проверки доступности бэкендов (healthcheck):

   - **Тип проверки**: `TCP` или `HTTP`.
   - **Интервал**: интервал проверки в секундах.
   - **Кол-во попыток**: сколько раз попытаться провести проверку, прежде чем признавать бэкенд недоступным.
   - **Таймаут**: тайм-аут в секундах, после истечения которого считается, что бэкенд не отвечает на проверку.

   Следующие параметры доступны только для типа проверки `HTTP`:

   - **HTTP-метод**: метод, который надо использовать для проверки доступности.
   - **Статус ответа**: [HTTP-статус](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status), при получении которого проверка доступности будет считаться успешной.
   - **Путь запроса**: путь, по которому надо обратиться для проверки доступности.

1. Нажмите кнопку **Добавить**.

</tabpanel>
<tabpanel>



<info>


Здесь приведены только основные аргументы команд. Подробнее о командах и их аргументах читайте в справке OpenStack CLI:

```console
openstack loadbalancer --help
openstack loadbalancer <КОМАНДА> --help
```

</info>

1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Чтобы создать правило балансировки:

   1. [Получите идентификатор балансировщика нагрузки](../../../../networks/balancing/instructions/manage-lb#balancing-manage-lb-list), для которого нужно создать правило.
   1. Создайте пул, в котором будут размещены потребители трафика:

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer pool create \
          --loadbalancer <ID_БАЛАНСИРОВЩИКА> \
          --name <ИМЯ_ПУЛА> \
          --protocol <ПРОТОКОЛ_НАЗНАЧЕНИЯ> \
          --lb-algorithm <АЛГОРИТМ_БАЛАНСИРОВКИ>
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer pool create `
          --loadbalancer <ID_БАЛАНСИРОВЩИКА> `
          --name <ИМЯ_ПУЛА> `
          --protocol <ПРОТОКОЛ_НАЗНАЧЕНИЯ> `
          --lb-algorithm <АЛГОРИТМ_БАЛАНСИРОВКИ>
      ```

      
      
      </tabpanel>
      </tabs>

      Запишите идентификатор созданного пула (`id`).

   1. Определите IP-адреса виртуальных машин, которые будут участниками пула. Также [определите идентификатор](../../../../networks/vnet/instructions/net#vnet-net-view) подсети, в которой находятся виртуальные машины.

      Эти виртуальные машины должны быть либо размещены в подсети, где находится балансировщик, для которого создается правило балансировки, либо доступны из этой подсети.

   1. Для каждой такой виртуальной машины создайте бэкенд, который будет участником созданного пула:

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
          <ID_ПУЛА> 
      ```

      
      
      </tabpanel>
      </tabs>

      <warn>

      
      Все бэкенды в рамках одного пула должны использовать один и тот же порт.
      

      </warn>

   1. Создайте для пула healthmonitor-объект. Он будет проверять состояние и доступность бэкендов:

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer healthmonitor create \
          --name <ИМЯ_HEALTHMONITOR-ОБЪЕКТА> \
          --delay <ЗАДЕРЖКА_В_СЕКУНДАХ> \
          --timeout <ТАЙМ-АУТ_В_СЕКУНДАХ> \
          --max-retries <КОЛИЧЕСТВО_УСПЕШНЫХ_ПРОВЕРОК> \
          --max-retries-down <КОЛИЧЕСТВО_НЕУСПЕШНЫХ_ПРОВЕРОК> \
          --type <ТИП_ПРОВЕРКИ> \
          <ID_ПУЛА>
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer healthmonitor create `
          --name <ИМЯ_HEALTHMONITOR-ОБЪЕКТА> `
          --delay <ЗАДЕРЖКА_В_СЕКУНДАХ> `
          --timeout <ТАЙМ-АУТ_В_СЕКУНДАХ> `
          --max-retries <КОЛИЧЕСТВО_УСПЕШНЫХ_ПРОВЕРОК> `
          --max-retries-down <КОЛИЧЕСТВО_НЕУСПЕШНЫХ_ПРОВЕРОК> `
          --type <ТИП_ПРОВЕРКИ> `
          <ID_ПУЛА>
      ```

      
      
      </tabpanel>
      </tabs>

   1. Создайте прослушиватель, который будет обрабатывать входящие соединения:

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
          --default-pool <ID_ПУЛА> \
          --default-tls-container-ref <СЕРТИФИКАТ> \
          --protocol-port <НОМЕР_ПОРТА> \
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
          --default-pool <ID_ПУЛА> `
          --default-tls-container-ref <СЕРТИФИКАТ> `
          --protocol-port <НОМЕР_ПОРТА> `
          --timeout-member-data <ТАЙМ-АУТ_1> `
          --timeout-member-connect <ТАЙМ-АУТ_2> `
          --timeout-client-data <ТАЙМ-АУТ_3> `
          --timeout-tcp-inspect <ТАЙМ-АУТ_4> `
          <ID_БАЛАНСИРОВЩИКА>
      ```
      
      
      </tabpanel>
      </tabs>

      Здесь:

      - `<ID_БАЛАНСИРОВЩИКА>` — идентификатор балансировщика нагрузки.
      - `<ИМЯ_ПРОСЛУШИВАТЕЛЯ>` — название прослушивателя.
      - `<ПРОТОКОЛ>` — протокол балансировки. Возможные значения: `TCP`, `HTTP`, `HTTPS`, `TERMINATED_HTTPS`, `UDP`.
      - `<ID_ПУЛА>` — идентификатор пула.
      - `<СЕРТИФИКАТ>` — ссылка на сертификат, который балансировщик использует для терминирования SSL-соединения. Аргумент указывается только для протокола `TERMINATED_HTTPS`, для остальных протоколов его нужно убрать из команды.
      - `<НОМЕР_ПОРТА>` — порт протокола балансировки.
      - `<ТАЙМ-АУТ_1>` — тайм-аут бездействия сервера. По умолчанию — `50000`.
      - `<ТАЙМ-АУТ_2>` — тайм-аут установки соединения балансировщика с сервером. По умолчанию — `5000`.
      - `<ТАЙМ-АУТ_3>` — тайм-аут бездействия клиента. По умолчанию — `50000`.
      - `<ТАЙМ-АУТ_4>` — ожидание дополнительных TCP-пакетов для проверки содержимого. По умолчанию — `0`.

1. Чтобы применить (`set`) нужные настройки к объектам, которые входят в правило балансировки, или отменить настройки (`unset`), используйте соответствующие команды (например, `openstack loadbalancer pool set`).

</tabpanel>
</tabs>

## Редактирование правила {params[number=1.2;position=prefix;anchor=balancing-manage-rules-edit]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Балансировщики нагрузки**.
1. Нажмите на имя балансировщика.
1. В секции **Правила балансировки** в строке с нужным правилом нажмите на значок карандаша.
1. Внесите изменения и нажмите **Редактировать**.

</tabpanel>
<tabpanel>



<info>


Здесь приведены только основные аргументы команд. Подробнее о командах и их аргументах читайте в справке OpenStack CLI:

```console
openstack loadbalancer --help
openstack loadbalancer <КОМАНДА> --help
```

</info>

<warn>


Протокол и порт прослушивателя, балансировщик и протокол пула, а также адрес, подсеть и порт бэкенда, тип проверки доступности изменить нельзя. Чтобы изменить эти параметры, удалите соответствующий объект и создайте его заново.

</warn>

1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.

1. Определите идентификатор балансировщика нагрузки. Для этого выведите список балансировщиков:

   ```console
   openstack loadbalancer list
   ```
1. Получите информацию о балансировщике нагрузки:

   ```console
   openstack loadbalancer show <ИМЯ_ИЛИ_ID_БАЛАНСИРОВЩИКА>
   ```
   Запишите идентификаторы пулов и прослушивателей, связанных с балансировщиком.
1. Измените параметры прослушивателя, который обрабатывает входящие соединения:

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
          --timeout-member-data <ТАЙМ-АУТ_1> \
          --timeout-member-connect <ТАЙМ-АУТ_2> \
          --timeout-client-data <ТАЙМ-АУТ_3> \
          --timeout-tcp-inspect <ТАЙМ-АУТ_4> \
          <ИМЯ_ИЛИ_ID_ПРОСЛУШИВАТЕЛЯ>
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer listener set `
          --name <ИМЯ_ПРОСЛУШИВАТЕЛЯ> `
          --default-pool <ID_ПУЛА> `
          --default-tls-container-ref <СЕРТИФИКАТ> `
          --timeout-member-data <ТАЙМ-АУТ_1> `
          --timeout-member-connect <ТАЙМ-АУТ_2> `
          --timeout-client-data <ТАЙМ-АУТ_3> `
          --timeout-tcp-inspect <ТАЙМ-АУТ_4> `
          <ИМЯ_ИЛИ_ID_ПРОСЛУШИВАТЕЛЯ>
      ```

      
      
      </tabpanel>
      </tabs>

      Здесь:

      - `<ИМЯ_ПРОСЛУШИВАТЕЛЯ>` — название прослушивателя.
      - `<ID_ПУЛА>` — идентификатор пула.
      - `<СЕРТИФИКАТ>` — ссылка на сертификат, который балансировщик использует для терминирования SSL-соединения. Аргумент указывается только для протокола `TERMINATED_HTTPS`, для остальных протоколов его нужно убрать из команды.
      - `<ТАЙМ-АУТ_1>` — тайм-аут бездействия сервера. По умолчанию — `50000`.
      - `<ТАЙМ-АУТ_2>` — тайм-аут установки соединения балансировщика с сервером. По умолчанию — `5000`.
      - `<ТАЙМ-АУТ_3>` — тайм-аут бездействия клиента. По умолчанию — `50000`.
      - `<ТАЙМ-АУТ_4>` — ожидание дополнительных TCP-пакетов для проверки содержимого. По умолчанию — `0`.
      - `<ИМЯ_ИЛИ_ID_ПРОСЛУШИВАТЕЛЯ>` — название или идентификатор прослушивателя.

1. Получите информацию о пуле балансировки:

   ```console
   openstack loadbalancer pool show <ID_ПУЛА>
   ```
   Запишите идентификатор объекта, проверяющего доступность бэкендов (`healthmonitor_id`).
1. Измените параметры пула, в котором будут размещены потребители трафика:

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer pool set \
          --name <ИМЯ_ПУЛА> \
          --lb-algorithm <АЛГОРИТМ_БАЛАНСИРОВКИ> \
          <ID_ПУЛА>

      ```

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer pool set `
          --name <ИМЯ_ПУЛА> `
          --lb-algorithm <АЛГОРИТМ_БАЛАНСИРОВКИ> `
          <ID_ПУЛА>
      ```

      
      
      </tabpanel>
      </tabs>
1. Получите идентификаторы участников пула (бэкендов):

   ```console
   openstack loadbalancer member list <ID_ПУЛА>
   ```

1. Измените параметры участников пула (бэкендов):

      <tabs>
      <tablist>
      <tab>Linux/macOS (bash, zsh)</tab>
      <tab>Windows (PowerShell)</tab>
      </tablist>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer member set \
          --name <ИМЯ_БЭКЕНДА> \
          <ID_ПУЛА> <ID_БЭКЕНДА>
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      openstack loadbalancer member set `
          --name <ИМЯ_БЭКЕНДА> `
          <ID_ПУЛА> <ID_БЭКЕНДА>
      ```

      
      
      </tabpanel>
      </tabs>

      <warn>

      
      Все бэкенды в рамках одного пула должны использовать один и тот же порт.
      

      </warn>

1. Измените параметры проверки доступности:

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

</tabpanel>
</tabs>

## Удаление правила {params[number=1.3;position=prefix;anchor=balancing-manage-rules-delete]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Виртуальные сети** → **Балансировщики нагрузки**.
1. Нажмите на имя балансировщика.
1. В секции **Правила балансировки** в строке с нужным правилом нажмите на значок корзины и подтвердите удаление.

</tabpanel>
<tabpanel>



<info>


Здесь приведены только основные аргументы команд. Подробнее о командах и их аргументах читайте в справке OpenStack CLI:

```console
openstack loadbalancer --help
openstack loadbalancer <КОМАНДА> --help
```

</info>

1. Убедитесь, что:

   1. OpenStack CLI [установлен](../../../../tools-for-using-services/cli/openstack-cli#openstack-install) вместе с [дополнительным пакетом](../../../../tools-for-using-services/cli/openstack-cli#openstack-install-package) `python-octaviaclient`.
   1. Вы можете [авторизоваться](../../../../tools-for-using-services/cli/openstack-cli#openstack-authorize) в OpenStack CLI.
   
1. Определите идентификатор балансировщика нагрузки. Для этого выведите список балансировщиков:

   ```console
   openstack loadbalancer list
   ```

1. Определите идентификатор прослушивателя. Для этого выведите список прослушивателей балансировщика нагрузки:

   ```console
   openstack loadbalancer listener list --loadbalancer <ID_БАЛАНСИРОВЩИКА>
   ```

1. Определите идентификатор пула, используемого этим прослушивателем:

   ```console
   openstack loadbalancer listener show <ID_ПРОСЛУШИВАТЕЛЯ>
   ```

   Идентификатор пула будет содержаться в поле `default_pool_id`.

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
