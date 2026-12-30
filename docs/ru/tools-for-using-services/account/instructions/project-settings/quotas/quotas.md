# Управление квотами проекта {params[number=1;position=prefix;anchor=tools-account-project-quotas]}

## Просмотр квот проекта {params[number=1.1;position=prefix;anchor=project-view-quotas]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



Квоты на наиболее часто используемые [ресурсы](../../../concepts/resources#tools-account-concepts-resources) отображаются на главной странице [личного кабинета](https://msk.cloud.vk.ru/app/).


Чтобы увидеть более полный список квот и узнать подробную информацию о каждой квоте из списка:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.


1. Нажмите на имя пользователя в шапке страницы личного кабинета, из выпадающего списка выберите пункт **Управление квотами**. Откроется страница квот.

   Эта же страница доступна, если выбрать пункт **Настройки проекта** и перейти на вкладку **Квоты**.

1. Нажмите на значок ![Информация](../../../../../assets/info-icon.svg "inline") справа от нужной квоты. Отобразится информация о том, какими объектами и в каких сервисах расходуется квота.

Расширенный список квот для проекта можно получить через OpenStack CLI. Информация обо всех квотах и возможностях их увеличения в разделе [Квоты и лимиты](../../../concepts/quotasandlimits#tools-account-concepts-quotasandlimits).

</tabpanel>
<tabpanel>



Чтобы получить расширенный список квот для проекта:

1. Убедитесь, что клиент OpenStack [установлен](../../../../cli/openstack-cli#openstack-install) и что [установлены нужные пакеты](../../../../cli/openstack-cli#openstack-install-package) для работы с ним.
1. [Пройдите аутентификацию](../../../../cli/openstack-cli#openstack-authorize) в проекте.
1. Введите в консоли команду:

   ```console
   openstack quota show
   ```

   <details>
   <summary>Пример вывода команды для региона Москва</summary>


   ```console
   +----------------------------+--------------------------------------------------+
   | Field                      | Value                                            |
   +----------------------------+--------------------------------------------------+
   | backup-gigabytes           | -1                                               |
   | backups                    | 400                                              |
   | cores                      | 9                                                |
   | fixed-ips                  | -1                                               |
   | floating-ips               | 6                                                |
   | gigabytes                  | 200                                              |
   | gigabytes_ceph             | -1                                               |
   | gigabytes_ceph-hdd         | -1                                               |
   | gigabytes_ceph-ssd         | -1                                               |
   | gigabytes_dev-ceph         | -1                                               |
   | gigabytes_dp1              | -1                                               |
   | gigabytes_dp1-high-iops    | 200                                              |
   | gigabytes_dp1-local-ssd    | -1                                               |
   | gigabytes_dp1-ssd          | -1                                               |
   | gigabytes_ef-nvme          | -1                                               |
   | gigabytes_high-iops        | 200                                              |
   | gigabytes_ko1-high-iops    | 200                                              |
   | gigabytes_ko1-local-ssd    | -1                                               |
   | gigabytes_ko1-local-ssd-g2 | -1                                               |
   | gigabytes_ko1-ssd          | -1                                               |
   | gigabytes_local-ssd        | -1                                               |
   | gigabytes_manila           | -1                                               |
   | gigabytes_ms1              | -1                                               |
   | gigabytes_octavia-hdd      | -1                                               |
   | gigabytes_octavia-ssd      | -1                                               |
   | gigabytes_perf-test        | -1                                               |
   | gigabytes_ssd              | -1                                               |
   | health_monitors            | -1                                               |
   | injected-file-size         | 10240                                            |
   | injected-files             | 5                                                |
   | injected-path-size         | 255                                              |
   | instances                  | 6                                                |
   | key-pairs                  | 100                                              |
   | l7_policies                | -1                                               |
   | listeners                  | -1                                               |
   | load_balancers             | 12                                               |
   | location                   | ...                                              |
   | networks                   | 10                                               |
   | per-volume-gigabytes       | -1                                               |
   | pools                      | 30                                               |
   | ports                      | 120                                              |
   | project                    | b5b7ffd4ef0547e5b222f44555dfXXXX                 |
   | project_name               | mcsXXXXXXXXXX                                    |
   | properties                 | 128                                              |
   | ram                        | 10240                                            |
   | rbac_policies              | 10                                               |
   | routers                    | 12                                               |
   | secgroup-rules             | 200                                              |
   | secgroups                  | 12                                               |
   | server-group-members       | 100                                              |
   | server-groups              | 50                                               |
   | snapshots                  | 200                                              |
   | snapshots_ceph             | -1                                               |
   | snapshots_ceph-hdd         | -1                                               |
   | snapshots_ceph-ssd         | -1                                               |
   | snapshots_dev-ceph         | -1                                               |
   | snapshots_dp1              | -1                                               |
   | snapshots_dp1-high-iops    | -1                                               |
   | snapshots_dp1-local-ssd    | -1                                               |
   | snapshots_dp1-ssd          | -1                                               |
   | snapshots_ef-nvme          | -1                                               |
   | snapshots_high-iops        | -1                                               |
   | snapshots_ko1-high-iops    | -1                                               |
   | snapshots_ko1-local-ssd    | -1                                               |
   | snapshots_ko1-local-ssd-g2 | -1                                               |
   | snapshots_ko1-ssd          | -1                                               |
   | snapshots_local-ssd        | -1                                               |
   | snapshots_manila           | -1                                               |
   | snapshots_ms1              | -1                                               |
   | snapshots_octavia-hdd      | -1                                               |
   | snapshots_octavia-ssd      | -1                                               |
   | snapshots_perf-test        | -1                                               |
   | snapshots_ssd              | -1                                               |
   | subnet_pools               | -1                                               |
   | subnets                    | 10                                               |
   | volumes                    | 10                                               |
   | volumes_ceph               | -1                                               |
   | volumes_ceph-hdd           | -1                                               |
   | volumes_ceph-ssd           | -1                                               |
   | volumes_dev-ceph           | -1                                               |
   | volumes_dp1                | -1                                               |
   | volumes_dp1-high-iops      | 10                                               |
   | volumes_dp1-local-ssd      | -1                                               |
   | volumes_dp1-ssd            | -1                                               |
   | volumes_ef-nvme            | -1                                               |
   | volumes_high-iops          | 10                                               |
   | volumes_ko1-high-iops      | 10                                               |
   | volumes_ko1-local-ssd      | -1                                               |
   | volumes_ko1-local-ssd-g2   | -1                                               |
   | volumes_ko1-ssd            | -1                                               |
   | volumes_local-ssd          | -1                                               |
   | volumes_manila             | -1                                               |
   | volumes_ms1                | -1                                               |
   | volumes_octavia-hdd        | -1                                               |
   | volumes_octavia-ssd        | -1                                               |
   | volumes_perf-test          | -1                                               |
   | volumes_ssd                | -1                                               |
   +----------------------------+--------------------------------------------------+
   ```
   
   </details>
   

   Значение `-1` для квоты означает «не ограничено». О том, каким ресурсам соответствуют квоты из списка, читайте в разделе [Квоты и лимиты](../../../concepts/quotasandlimits#tools-account-concepts-quotasandlimits).

1. Просмотрите квоты по нужным компонентам OpenStack, установленным ранее. Например, чтобы вывести квоты отдельно для компонентов `nova` и `cinder`, выполните команды:

   ```console
   nova quota-show
   ```

   ```console
   cinder quota-show <ID_ПРОЕКТА>
   ```

   Здесь `<ID_ПРОЕКТА>` — [идентификатор проекта](../manage#project-pid-view).

   Квоты других компонентов OpenStack (`manila`, `octavia`, `trove` и других) можно посмотреть командами соответствующих пакетов. Синтаксис этих команд зависит от компонента и версии клиента. Если в пакете есть команда `quota-show`, ее синтаксис можно узнать с помощью команды `<КОМПОНЕНТ> help quota-show`, например `manila help quota-show`. Подробнее в [официальной документации OpenStack](https://docs.openstack.org/python-openstackclient/latest/).

</tabpanel>
</tabs>


## Увеличение квот проекта {params[number=1.2;position=prefix;anchor=project-increase-quota]}

Увеличение квот выполняется через специальную форму от имени пользователя с [ролью](../../../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions) владельца проекта:

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. В шапке личного кабинета нажмите на имя проекта и выберите пункт **Управление квотами**.
1. Нажмите кнопку **Добавить квоты**. Откроется форма для увеличения квот.
1. Если для проекта разрешено быстрое или автоматическое увеличение квот, будет доступен выбор типа запроса. Выберите один из них:

   - **Быстрое увеличение квот** — увеличение квот в один клик, без согласования с менеджером. Доступно, если выполняются все условия:

     - Объем платежей по проекту превышает 5000 рублей в [регионе](/ru/tools-for-using-services/account/concepts/regions) Москва или 10000 тенге в регионе Казахстан.
     - Проект находится на базовом уровне с минимальными квотами.
     
     
   - **Автоматическое увеличение квот** — квоты будут расширены автоматически, без согласования с менеджером. Значение каждой квоты можно увеличить не более чем на 30% от текущего значения. Доступно, если выполняются все условия:

     - Выполняется одно из условий по финансовому потреблению: сумма потраченных средств за последние 3 месяца превышает 10000 рублей в регионе Москва или 65000 тенге в регионе Казахстан, либо остаток на балансе составляет от 8000 рублей в регионе Москва или от 52000 тенге в регионе Казахстан.
     - Выполняется одно из условий по количеству заказанных в проекте ресурсов: от 4 [виртуальных машин](/ru/computing/iaas/concepts/vm) или от 2 [балансировщиков нагрузки](/ru/networks/balancing/concepts/about).
     - Для проекта выделено менее 50 [Floating IP-адресов](/ru/networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip).
     
   - **Дополнительные ресурсы** — запрос согласовывается с менеджером. Используйте, если других вариантов увеличения квот недостаточно.

   Если выбор типа запроса отсутствует, запрос на увеличение квот будет согласован с менеджером.

1. Выберите ресурс, для которого необходимо увеличить квоты. Для увеличения квот на несколько типов ресурсов нажмите кнопку **Добавить еще**.

   Чтобы удалить ресурс из запроса увеличения квот, нажмите на значок ![delete-icon](../../../../../assets/delete-icon.svg "inline").

1. Подтвердите выбор одним из доступных способов:

   - Нажмите кнопку **Отправить**. Сформируется запрос менеджеру.
   - Нажмите кнопку **Увеличить**. Квоты будут увеличены автоматически. Доступно только для проектов с разрешенным быстрым или автоматическим увеличением квот.

</tabpanel>
</tabs>

<info>


Участники программы GeekBrains могут запросить увеличение квот через своего куратора.

</info>
