# О сервисе {params[number=1;position=prefix;anchor=marketplace-about]}

Marketplace — подсистема VK Cloud, которая предоставляет клиентам доступ к сторонним сервисам разного рода:

- предоставляемые вендором;
- OpenSource-решения;
- сервисы собственной разработки.

Все детали по развертыванию инфраструктуры и ПО или созданию тенанта (аккаунта) остаются на стороне VK Cloud. Пользователь получает подготовленный экземпляр сервиса (инстанс сервиса), который при необходимости может донастроить под свои нужды. Все развернутые инстансы сервиса [тарифицируются](../../../../applications-and-services/marketplace/tariffication#marketplace-tariffication) и [управляются](../../../../applications-and-services/marketplace/instructions/pr-instance-manage#marketplace-pr-instance-manage) в рамках проекта VK Cloud. Магазин приложений помогает быстрее запускать сервисы и упрощает их поддержку.

<warn>


Используя сервисы из магазина приложений, вы соглашаетесь с [пользовательским соглашением](../../../../start/legal/offer/private-special-conditions/policy-marketplace).

</warn>

## Типы сервисов {params[number=1.1;position=prefix;anchor=marketplace-about-type-service]}

VK Cloud поддерживает два типа сервисов:

- SaaS сервисы — централизованно установленные [мультитенантные](https://habr.com/ru/companies/microsoft/articles/145027) продукты. Вендор развертывает сервис либо на собственной инфраструктуре, либо на инфраструктуре в своем проекте в VK Cloud. Пользователю предоставляется доступ к сервису через отдельный аккаунт (тенант). Управление сервисом и его инстансами выполняется на стороне VK Cloud.
- Image-based сервисы — продукт, который разворачивается на основе образов виртуальных машин в проекте VK Cloud. Для поддержания продукта может использоваться дополнительная инфраструктура: виртуальные сети, балансировщики нагрузки, кластеры DBaaS, S3-объектное хранилище, резервное копирование. Управление сервисом, его инстансами, а также инфраструктурой выполняется на стороне VK Cloud.

Каждый тип сервиса инициализируется в VK Cloud по-разному:

<tabs>
<tablist>
<tab>SaaS</tab>
<tab>Image-based</tab>
</tablist>
<tabpanel>



1. Пользователь [подключает](../../../../applications-and-services/marketplace/instructions/pr-instance-add#marketplace-pr-instance-add) сервис в проект.
1. VK Cloud направляет поставщику запрос на создание аккаунта-тенанта в его продукте.
1. Поставщик регистрирует новый аккаунт, отправляет реквизиты VK Cloud.
1. VK Cloud создает инстанс сервиса для [управления](../../../../applications-and-services/marketplace/instructions/pr-instance-manage#marketplace-pr-instance-manage) и отправляет реквизиты доступа пользователю.

</tabpanel>
<tabpanel>



1. Пользователь [подключает](../../../../applications-and-services/marketplace/instructions/pr-instance-add#marketplace-pr-instance-add) сервис в проект.
1. VK Cloud создает нужную инфраструктуру в проекте пользователя.
1. VK Cloud устанавливает сервис на созданную инфраструктуру.
1. VK Cloud создает инстанс сервиса для [управления](../../../../applications-and-services/marketplace/instructions/pr-instance-manage#marketplace-pr-instance-manage) и отправляет реквизиты доступа пользователю.

</tabpanel>
</tabs>

Ключевые различия для SaaS и image-based сервисов:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Особенность / Тип</th>
<th class="tableblock halign-left valign-top"> SaaS</th>
<th class="tableblock halign-left valign-top"> Image-based</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Расположение инфраструктуры</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Отдельный аккаунт (тенант) на стороне компании-поставщика</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Проект в VK Cloud</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Управление развернутой инфраструктурой через ЛК VK Cloud</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Мониторинг инстанса сервиса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Интеграция с сервисами VK Cloud</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Тарификация](../../../../applications-and-services/marketplace/tariffication#marketplace-tariffication)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Использование продукта</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Использование продукта + развернутая инфраструктура в проекте</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Изменение тарифного плана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Настройка опций тарифного плана</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table> 

## Информация для поставщиков {params[number=1.2;position=prefix;anchor=marketplace-about-info]}
Поставщики могут добавить свой софт в облако VK Cloud, написав по адресу `marketplace@cloud.vk.com`.

