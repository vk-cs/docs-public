# Общая информация {params[number=1;position=prefix;anchor=index]}

Полное наименование системы, на которой размещаются сервисы: магазин приложений Marketplace (XaaS).

Краткие наименования системы: Marketplace, магазин приложений, магазин.

Marketplace интегрирован с облачной платформой VK Cloud. Marketplace обеспечивает доступ пользователей облачной платформы к сервисам, размещенным в нем.

<info>



Сервисы, добавленные в магазин, отображаются в разделе **Магазин приложений** в ЛК облачной платформы.

</info>

Роли пользователей, взаимодействующих с магазином:

* Поставщик — добавляет сервис в магазин. Доступны тестовые и открытые пространства имен магазина.
* Потребитель — использует сервис, размещенный в магазине. Доступны только открытые пространства имен магазина.

Настоящий документ предназначен для поставщиков.

Настоящий документ описывает порядок добавления сервисов в магазин.

## Типы сервисов {params[number=1.1;position=prefix;anchor=xaas_vendor_index_type_services]}

Магазин позволяет размещать следующие типы сервисов:

* SaaS-приложение — централизованно установленный мультитенантный продукт. Инфраструктура для работы сервиса предоставляется поставщиком. Поставщик развертывает сервис либо на сторонней инфраструктуре, либо на инфраструктуре облачной платформы в своем проекте. Пользователю предоставляется доступ к инстансу сервиса через отдельный тенант/аккаунт.
* Image-based приложение — продукт, который развертывается на основе образов виртуальных машин в облачном проекте пользователя. Для работы сервиса может использоваться дополнительная инфраструктура облачной платформы: виртуальные сети, балансировщики нагрузки, кластеры DBaaS, VK Object Storage, резервное копирование. Инфраструктура для работы сервиса предоставляется облачной платформой. Инстансы сервиса развертываются в проекте пользователя.

   Marketplace позволяет размещать image-based приложения, которые развертываются как на одной ВМ, так и в кластере.

Услуги, предоставляемые сервисом, описываются с помощью тарифных планов и опций. Тарифная опция — это конкретный параметр плана.

Взаимодействие магазина с сервисами осуществляется по протоколу VK OSB с помощью брокеров ([рисунок 1](#pic_xaas)). Брокер обеспечивает доставку конфигурации сервиса в магазин: магазин периодически опрашивает брокера о текущей конфигурации сервиса.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_xaas" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../assets/XaaS.png" alt="pic1" class="pp-img--align-left pp-img-noBorder" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 1 — Взаимодействие магазина с сервисами</div>
</div>

SaaS-брокер обеспечивает взаимодействие конкретного SaaS-приложения с магазином. Image-based брокер обеспечивает взаимодействие image-based приложений с магазином. Image-based брокер внутри себя имеет тенанты, объединяющие image-based приложения одного поставщика.

<warn>



Поставщик SaaS-приложения разрабатывает SaaS-брокер.

Поставщик image-based приложения разрабатывает сервисный пакет для image-based брокера.

Брокер для image-based приложений разработан VK.

</warn>

Магазин включает в себя:

* Тестовые пространства имен (`NameSpace_test`), в которых проверяется конфигурация сервиса перед публикацией. Доступны все ревизии сервиса.
* Открытые пространства имен (`NameSpace_public`), в которых сервис публикуется. Доступна только последняя опубликованная ревизия сервиса.

Доступ к тестовым пространствам имен выдается только поставщикам. Если у пользователя есть доступ к нескольким пространствам имен, то в каталоге магазина он будет видеть все сервисы и их ревизии, размещенные хотя бы в одном пространстве имен, к которому у пользователя есть доступ.

Тестовые и открытые пространства имен для image-based приложения задаются в сервисном ключе и image-based брокере, для SaaS-приложения — в SaaS-брокере при регистрации брокера в Marketplace.

Сущности, связанные с сервисом и используемые при интеграции с магазином, приведены в [таблице 1](#tab_entities).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_entities" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Сущности, связанные с сервисом</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстанс сервиса (Service instance)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Экземпляр сервиса, развернутый у пользователя</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервисная привязка (Service binding)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сущность, которая создается после развертывания инстанса сервиса на основании запроса от облачной платформы к брокеру и связывается с инстансом сервиса.

Наиболее часто сервисная привязка используется, чтобы передать пользователю чувствительную информацию для доступа к сервису. Если сервис умеет отправлять данные для доступа без участия магазина, то для этой задачи использовать сервисную привязку не требуется. Задачи, для которых используются сервисные привязки, зависят от конкретного сервиса</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<info>



Инстанс сервиса SaaS-приложения — это тенант/аккаунт SaaS-приложения. Например, инстанс SaaS-приложения VK Testers соответствует одной компании в VK Testers.

</info>

## Типы тарифных опций {params[number=1.2;position=prefix;anchor=xaas_option_types]}

Поддерживаются типы тарифных опций, приведенные в [таблице 2](#tab_tariff_options_types).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_tariff_options_types" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 2 — Типы тарифных опций</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Тип тарифной опции</th>
<th class="tableblock halign-left valign-top">SaaS-приложение</th>
<th class="tableblock halign-left valign-top">Image-based приложение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Числовой (integer, number)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Строковый (string)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Логический (boolean)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Datasource</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Тип опции `datasource` используется для описания опций, связанных с сущностями облачной платформы. Такой тип позволяет использовать данные облачной платформы в режиме реального времени. На основании этих данных формируются возможные значения опции во время подключения сервиса или обновления тарифного плана.

Поддерживаемые типы `datasource`:

* Типы ВМ, доступные в проекте пользователя облачной платформы.
* Зоны доступности облачной платформы.
* Виртуальные сети, доступные в проекте облачной платформы.
* Тип диска.

## Тарификация {params[number=1.3;position=prefix;anchor=xaas_billing]}

Тарифные планы могут быть платными или бесплатными.

Тарифные планы могут иметь платные тарифные опции. Поддерживаются платные опции следующих типов:

* Числовой.
* Логический.

Стоимость тарифных планов и опций описывается в конфигурации сервиса.

Описание типов тарификации (способов оплаты) приведено в [таблице 3](#tab_tariff_types).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_tariff_types" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 3 — Типы тарификации</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бесплатный (Free)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Оплаты за использование сервиса нет.

Для image-based приложения оплачивается инфраструктура облачной платформы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Предоплатный (Upfront Commitment)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Оплата за сервис списывается раз в отчетный период в дату подключения сервиса или дату смены тарифного плана. Длительность отчетного периода и дата списания настраиваются в конфигурации сервиса (подробнее — в разделах [Файл plan.yaml](/ru/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/ibplan#ibplan), [Параметры тарифного плана](/ru/tools-for-using-services/vendor-account/manage-apps/saas_add/saas_configure/saas_plan#saas_plan_param)).

Стоимость фиксированная.

Если в момент списания на счете проекта недостаточно средств, то пользователь будет принудительно переведен на бесплатный тарифный план.

Если у сервиса нет бесплатного тарифного плана, то инстанс сервиса будет деактивирован, пользователь потеряет доступ к нему</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Постоплатный (Usage Based)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Оплата за сервис рассчитывается исходя из фактически использованного количества ресурсов сервиса за отчетный период (например, используемого объема хранилища).

Оплата использованных ресурсов сервиса (тарифных опций) производится по факту использования на основании метрик, полученных магазином. Способы получения метрик:

* Pull-модель.
* Push-модель.

Тарифные опции, по которым магазин получает метрики, должны быть описаны в конфигурации сервиса.

Периодичность списаний зависит от периодичности получения метрик. Например, если магазин получает метрики раз в месяц, оплата будет списываться раз в месяц.

Если в момент списания на счете проекта недостаточно денежных средств, то начинается soft-период:

* Пользователю высылается email-уведомление о необходимости пополнить счет, иначе после окончания soft-периода инстанс сервиса будет деактивирован (приостановлен).
* В течение soft-периода ежедневно проверяется баланс счета проекта. При достаточном количестве денежных средств будет произведено списание.

Если до окончания soft-периода счет не был пополнен на необходимую сумму, то начинается hard-период:

* Денежные средства принудительно списываются со счета проекта, проект замораживается.
* Инстанс сервиса деактивируется, пользователь потеряет доступ к нему.
* Пользователю высылается email-уведомление о необходимости пополнить счет, иначе после окончания hard-периода инстанс сервиса будет удален.

<err>



Если до окончания hard-периода баланс счета проекта не будет пополнен до положительного значения, то инстанс сервиса будет удален.

</err>

<warn>



Постоплатный способ списания применяется только для тарифных опций в бесплатном тарифном плане.

</warn></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">BYOL (Bring Your Own License)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Использование сторонних лицензий для сервисов. Инстанс сервиса развертывается без лицензии</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<warn>



В проектах, где сервисы облачной платформы предоставляются на условиях постоплаты, деактивация инстансов сервисов не применяется.

</warn>

### Pull-модель постоплатной тарификации {params[number=1.3.1;position=prefix;anchor=billing_pull]}

<warn>



Pull-модель постоплатной тарификации поддерживается только для SaaS-приложений.

</warn>

Pull-модель — способ получения метрик по фактически использованным ресурсам на основании отчета, полученного от сервиса. Со стороны магазина с установленной периодичностью направляется запрос брокеру о наличии необработанных отчетов ([рисунок 2](#pic_xaas_saas_broker_resource_usage)):

1. Если в брокере есть необработанные отчеты, брокер передает их магазину.
1. Если в брокере нет необработанных отчетов, выполняются следующие действия:

   1. Брокер запрашивает отчет у сервиса.
   1. По запросу брокера сервис передает ему отчет по всем существующим инстансам сервиса.
   1. Брокер присваивает отчету идентификатор `batch_id`.
   1. Брокер в ответ на запрос магазина передает ему необработанный отчет.

1. Магазин рассчитывает стоимость использованных ресурсов на основании полученного отчета.
1. После обработки отчета (списание денежных средств по этому отчету произошло или запланировано) магазин сообщает брокеру `batch_id` этого отчета. В дальнейшем обработанные отчеты брокер не будет передавать магазину.

Периодичность, с которой запросы от магазина направляются брокеру, настраивается в параметре `billing_cycle_step` в конфигурации сервиса (подробнее — в разделе [Параметры тарифного плана](/ru/tools-for-using-services/vendor-account/manage-apps/saas_add/saas_configure/saas_plan#saas_plan_param)).

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_xaas_saas_broker_resource_usage" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../assets/SaaS_broker_resource_usage.png" alt="pic1" class="pp-img--align-left pp-img-noBorder" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 2 — Передача отчета между магазином и брокером</div>
</div>

В SaaS-брокере должны быть реализованы методы, передающие отчет магазину. Формат отчета приведен в разделе [2. Разработайте SaaS-брокер](/ru/tools-for-using-services/vendor-account/manage-apps/saas_add/saas_broker#saas_broker).

### Push-модель постоплатной тарификации {params[number=1.3.2;position=prefix;anchor=billing_push]}

Push-модель — способ получения метрик по фактически использованным ресурсам с помощью API-запроса, отправляемого сервисом. Параметры API-запроса приведены в [таблице 4](#tab_metrics_request).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_metrics_request" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 4 — Параметры запроса на передачу метрик магазину</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Значение</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Метод запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`POST`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Путь запроса</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/usages`

Здесь `<CLOUD_HOST>` — доменное имя облачной платформы `https://cloud.vk.ru`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`Content-Type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`application/json`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тело запроса (`--data`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
В теле запроса передаются метрики по инстансам сервиса. Укажите следующие параметры:

* `base_date` — дата отправки метрик в формате RFC3339.

   Если дата не указана, будут применены текущие дата и время выполнения API-запроса.
* `broker_id` — ID брокера, с которым он зарегистрирован в магазине. Чтобы получить ID брокера, отправьте письмо на [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) со следующей информацией:

   * Имя компании.
   * Имя сервиса.

   Не указывайте этот параметр, если у компании есть только один SaaS-брокер или только один тенант в image-based брокере.
* `usages` — метрики по использованным ресурсам сервиса.

   * `usages.instance_uuid` — ID инстанса сервиса.
   * `usages.param` — имя тарифной опции. Для SaaS-приложения имя должно соответствовать имени, указанному в JSON-файле, для image-based приложения — имени YAML-файла опции.
   * `usages.value` — потребленное количество тарифной опции</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-service-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<SERVICE_TOKEN_USAGES>` — сервисный ключ для отправки метрик. Чтобы получить сервисный ключ для метрик, отправьте письмо на [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) со следующей информацией:

* Имя компании.
* Email пользователя, который будет назначен владельцем сервисного ключа для отправки метрик.

По умолчанию срок действия сервисного ключа для метрик — 1 год.

<warn>



С помощью сервисного ключа, использующегося при загрузке сервисного пакета image-based приложения, нельзя передать метрики магазину.

</warn></p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Пример запроса на передачу метрик магазину</div>
<div class="pp-caption-block__content">

```console
$ curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/usages \
-H "Content-Type: application/json" \
-H 'x-service-token: <SERVICE_TOKEN_USAGES>' \
--data '{
      "broker_id": "7",
      "usages: [
        {
        "instance_uuid": "078621f1-ebe3-4f16-b998-503c487e4bfc",
        "param": "storage", // Имя опции в JSON-файле или имя YAML-файла
        "value": 2.55786
        }
      ]
}'
```

</div>
</div>

HTTP-коды ответа приведены в [таблице 5](#tab_http_response_codes).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_response_codes" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 5 — HTTP-коды ответа</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Метрики переданы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">400, 500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка выполнения запроса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка авторизации</p></td>
</tr>
</tbody>
</table>

</div>
</div>

## Матрица тарифных планов {params[number=1.4;position=prefix;anchor=xaas_tariff_matrix]}

Матрица тарифных планов ([рисунок 3](#pic_preview)) отображается на странице тарифов при просмотре информации о сервисе. На основании матрицы пользователь может сравнить тарифы сервиса между собой: какие опции в какой тарифный план входят.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_preview" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../assets/Preview.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 3 — Матрица тарифных планов</div>
</div>

Матрица тарифных планов описывается в конфигурации сервиса. В ней указываются тарифные опции сервиса, на основании которых пользователь будет выбирать тарифный план.

## Мастер конфигурации тарифного плана {params[number=1.5;position=prefix;anchor=xaas_wizard]}

При подключении сервиса и при обновлении тарифного плана пользователю отображается мастер конфигурации тарифного плана.

Мастер конфигурации тарифного плана позволяет пользователю настроить тарифные опции для конкретного тарифного плана.

В интерфейсе магазина мастер конфигурации тарифного плана разбит на отдельные страницы ([рисунок 4](#pic_xaas_wizard)). Каждая страница описывает конкретный этап настройки тарифного плана. На странице отображаются тарифные опции, настраиваемые на этом этапе. Опции объединены в группы.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_xaas_wizard" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../assets/Wizard.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 4 — Мастер конфигурации тарифного плана</div>
</div>

Первая и последняя страницы мастера конфигурации тарифного плана добавляются автоматически. Остальные страницы описываются в конфигурации сервиса.

В мастере конфигурации тарифного плана отображается стоимость тарифного плана и платных тарифных опций. Для image-based приложений дополнительно отображается стоимость инфраструктуры облачной платформы, которая рассчитывается автоматически в соответствии с тарифами облачной платформы. Параметры для расчета описываются в конфигурации image-based приложения.
