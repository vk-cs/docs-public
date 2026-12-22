# Эндпоинты API {params[number=1;position=prefix;anchor=rest-api-endpoints]}

В личном кабинете вы можете посмотреть адреса доступных эндпоинтов API. Список и адреса эндпоинтов различаются между [регионами](../../../account/concepts/regions#tools-account-concepts-regions).

Для работы с VK Cloud через API [активируйте доступ по API](../enable-api#rest-api-enable). Подробнее о работе с сервисами читайте в разделе [Спецификация API](../../api-spec#tools-api-spec).

## Просмотр списка эндпоинтов {params[number=1.1;position=prefix;anchor=rest-api-endpoints-list]}

Список доступен всем пользователям, вне зависимости от их [роли](../../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions).

Чтобы увидеть список эндпоинтов для вашего региона:

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Нажмите на имя пользователя в шапке страницы и выберите **Настройки проекта**.
1. Перейдите на вкладку **API endpoints**.

</tabpanel>
</tabs>


## Эндпоинты региона Москва {params[number=1.2;position=prefix;anchor=rest-api-endpoints-msk]}

### Cloud Servers {params[number=1.2.1;position=prefix;anchor=rest-api-endpoints-iaas]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Эндпоинт</th>
<th class="tableblock halign-left valign-top">Адрес</th>
<th class="tableblock halign-left valign-top">Назначение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Nova</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://infra.mail.ru:8774/v2.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Управление [виртуальными машинами](../../../../computing/iaas/instructions/vm#iaas-vm)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Cinder</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://public.infra.mail.ru:8776/v3/<project_id></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Управление [дисками](../../../../computing/iaas/instructions/volumes#iaas-volumes) и их снимками</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Glance</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://infra.mail.ru:9292</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Управление [образами ВМ](../../../../computing/iaas/instructions/images#iaas-images)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Karboii</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://mcs.mail.ru/infra/karboii/v1
 Управление [резервным копированием](../../api-spec/backup-api#api-spec-karboii) ВМ и инстансов баз данных</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Manila</p></td>
</tr>
</tbody>
</table>

<info>


В личном кабинете не отражен эндпоинт Cloud Logging (https://mcs.mail.ru/cloudlogs/v1/logs) — он позволяет [собирать логи ВМ](../../api-spec/logging#api-spec-logging).

</info>

<details>
<summary>Остальные эндпоинты</summary>


### Managed Containers {params[number=1.2.2;position=prefix;anchor=rest-api-endpoints-k8s]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Эндпоинт</th>
<th class="tableblock halign-left valign-top">Адрес</th>
<th class="tableblock halign-left valign-top">Назначение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Magnum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://msk.cloud.vk.ru/infra/kubernetes/v1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Управление кластерами Kubernetes [первого поколения](../../../../kubernetes/k8s#k8s-k8s) в сервисе Managed Containers</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Kubernetes</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://msk.cloud.vk.ru/infra/container/managed-kubernetes/v1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Управление кластерами Kubernetes [второго поколения](../../../../kubernetes/mk8s#mk8s-k8s) в сервисе Managed Containers</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Magnum-addons</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://mcs.mail.ru/infra/container/addons</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Управление [аддонами](../../../../kubernetes/k8s/instructions/addons#k8s-addons) сервиса Managed Containers</p></td>
</tr>
</tbody>
</table>

### Cloud Networks {params[number=1.2.3;position=prefix;anchor=rest-api-endpoints-network]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Эндпоинт</th>
<th class="tableblock halign-left valign-top">Адрес</th>
<th class="tableblock halign-left valign-top">Назначение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Neutron</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://infra.mail.ru:9696</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Управление всеми объектами [сетевой инфраструктуры](../../../../networks/vnet#vnet), кроме публичных DNS-зон и балансировщиков нагрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Octavia</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://public.infra.mail.ru:9876</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Управление [балансировщиками нагрузки](../../../../networks/balancing/instructions/manage-lb#balancing-manage-lb)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Publicdns</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://mcs.mail.ru/public-dns</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Управление публичными [DNS-зонами](../../../../networks/dns/instructions/publicdns#dns-publicdns)</p></td>
</tr>
</tbody>
</table>

### Cloud Databases {params[number=1.2.4;position=prefix;anchor=rest-api-endpoints-dbaas]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Эндпоинт</th>
<th class="tableblock halign-left valign-top">Адрес</th>
<th class="tableblock halign-left valign-top">Назначение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Trove</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://msk.cloud.vk.ru/infra/database/v1.0/<project_id></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Управление [базами данных](../../../../dbs/dbaas#dbaas-dbaas)</p></td>
</tr>
</tbody>
</table>

### VK Object Storage {params[number=1.2.5;position=prefix;anchor=rest-api-endpoints-s3]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Эндпоинт</th>
<th class="tableblock halign-left valign-top">Адрес</th>
<th class="tableblock halign-left valign-top">Назначение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Домен VK Object Storage</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://hb.ru-msk.vkcloud-storage.ru/</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Управление [VK Object Storage](../../api-spec/s3-rest-api#api-spec-s3)</p></td>
</tr>
</tbody>
</table>

### Cloud ML Platform {params[number=1.2.6;position=prefix;anchor=rest-api-endpoints-ml]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Эндпоинт</th>
<th class="tableblock halign-left valign-top">Адрес</th>
<th class="tableblock halign-left valign-top">Назначение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Mlplatform</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://msk.cloud.vk.ru/infra/mlplatform</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Управление [Cloud ML Platform](../../../../ml/mlplatform#mlplatform)</p></td>
</tr>
</tbody>
</table>

### Эндпоинты, не привязанные к сервисам {params[number=1.2.7;position=prefix;anchor=rest-api-endpoints-other]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Эндпоинт</th>
<th class="tableblock halign-left valign-top">Адрес</th>
<th class="tableblock halign-left valign-top">Назначение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Audit</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://mcs.mail.ru/auditlogs/v1/<project_id></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сбор статистики действий пользователей в проекте</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Barbican</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://public.infra.mail.ru:9311</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Защищенное хранение секретов (SSH-ключей, токенов Keystone, сертификатов TLS)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Keystone</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://infra.mail.ru/infra/identity/v3/</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Управление пользователями проекта, авторизация пользователей на основе [токенов](../case-keystone-token#rest-api-keystone-token)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Quota-manager</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://mcs.mail.ru/quota-manager</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Просмотр [квот](../../../account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) проекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Heat</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://infra.mail.ru:8004/v1/<project_id></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Оркестрация облачных сервисов (эндпоинт устарел)</p></td>
</tr>
</tbody>
</table>

<info>


В личном кабинете не отражен эндпоинт Service Users (https://msk.cloud.vk.ru/service-users/) — он позволяет управлять [сервисными учетными записями](../../../../access/iam/concepts/service-accounts#iam-concepts-service-accounts).

</info>
</details>

## Получение Project ID {params[number=1.3;position=prefix;anchor=rest-api-endpoints-get-project-id]}

Адреса некоторых эндпоинтов содержат переменную `<project_id>`. При создании запроса замените эту переменную на Project ID текущего проекта.

Project ID не совпадает с [идентификатором проекта](../../../account/instructions/project-settings/manage#project-pid-view) в личном кабинете. Это еще один идентификатор, который используется в конфигурационных файлах:

- В `openrc.sh`, как значение переменной `OS_PROJECT_ID`. Этот файл необходим для работы при помощи дополнительных инструментов, таких OpenStack CLI или cURL.
- В `vkcs_provider.tf`, как значение параметра `project_id`. Этот файл необходим для работы через Terraform.

Чтобы получить значение Project ID для проекта:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Откройте нужный проект, выбрав его из списка в шапке страницы личного кабинета.
1. Нажмите на имя пользователя в шапке страницы и выберите **Настройки проекта**.
1. Откройте вкладку **Доступ по API** или вкладку **Terraform**.

   Значение доступно на обеих вкладках, под заголовками **Project ID** и **Project ID / tenant_id**, соответственно.
   
   <info>

   
   На вкладке **Доступ по API** значение **Project ID** отображается, если доступ по API активирован.
   

   </info>
   
   