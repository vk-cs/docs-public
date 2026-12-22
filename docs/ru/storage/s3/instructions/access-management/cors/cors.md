# Кросс-доменные запросы {params[number=1;position=prefix;anchor=s3-instructions-cors]}

VK Object Storage поддерживает технологию кросс-доменных запросов ([CORS](../../../concepts/access/s3-cors#s3-concepts-cors)).

В личном кабинете можно задать каждое правило по отдельности, а с помощью [API](../../../api/cors#s3-api-cors) — настроить конфигурацию правил CORS. Под настройкой конфигурации правил подразумевается, что все правила CORS для бакета передаются в VK Object Storage в формате XML в одном запросе.

## Просмотр конфигурации правил CORS {params[number=1.1;position=prefix;anchor=s3-instructions-cors-view]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>API</tab>
</tablist>
<tabpanel>




1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет VK Cloud.


1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите ![more-icon](../../../assets/more-icon.svg "inline") для нужного бакета и выберите пункт **Настройки**.
1. Перейдите на вкладку **CORS**.

</tabpanel>
<tabpanel>



Воспользуйтесь методом `GET /?cors` [REST API сервиса](../../../api/cors#api-spec-s3-get-bucket-cors).

</tabpanel>
</tabs>

## Добавление правил CORS {params[number=1.2;position=prefix;anchor=s3-instructions-cors-add]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>API</tab>
</tablist>
<tabpanel>




1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет VK Cloud.


1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите ![more-icon](../../../assets/more-icon.svg "inline") для нужного бакета и выберите пункт **Настройки**.
1. Перейдите на вкладку **CORS**.
1. Нажмите кнопку **Добавить правило** или ![plus-icon](../../../assets/plus-icon.svg "inline") **Добавить новое правило**, если в бакете уже есть добавленные правила CORS.


1. Задайте значения основных параметров на вкладке **Основные**:

   - **AllowedOrigins** — список URL, с которых разрешен доступ к бакету. Можно использовать символ `*` для определения шаблона.
   - **AllowedMethods** — список разрешенных методов в запросе к объектам бакета. Доступные значения: `GET`, `PUT`, `HEAD`, `POST`, `DELETE`.
   - (Опционально) **MaxAgeSeconds** — время в секундах, в течение которого браузер кеширует ответ для указанного URL.

1. (Опционально) Задайте значения заголовков на вкладке **Заголовки**:

   - **AllowedHeaders** — список разрешенных заголовков в запросе к объектам бакета. Можно использовать символ `*` для определения шаблона.
   - **ExposeHeaders** — список заголовков в ответе, к которому пользователи смогут получить доступ из своих приложений.


1. Нажмите кнопку **Добавить правило**.

</tabpanel>
<tabpanel>



<warn>


Добавление новой конфигурации правил удаляет текущую конфигурацию, в том числе правила, заданные в личном кабинете.

</warn>

Воспользуйтесь методом `PUT /?cors` [REST API сервиса](../../../api/cors#api-spec-s3-put-bucket-cors).

</tabpanel>
</tabs>

## Редактирование правил CORS {params[number=1.3;position=prefix;anchor=s3-instructions-cors-edit]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>




1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет VK Cloud.


1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите ![more-icon](../../../assets/more-icon.svg "inline") для нужного бакета и выберите пункт **Настройки**.
1. Перейдите на вкладку **CORS**.
1. Нажмите на значок ![pencil-icon](../../../assets/pencil-icon.svg "inline"), чтобы отредактировать правило.


1. Задайте значения основных параметров на вкладке **Основные**:

   - **AllowedOrigins** — список URL, с которых разрешен доступ к бакету. Можно использовать символ `*` для определения шаблона.
   - **AllowedMethods** — список разрешенных методов в запросе к объектам бакета. Доступные значения: `GET`, `PUT`, `HEAD`, `POST`, `DELETE`.
   - (Опционально) **MaxAgeSeconds** — время в секундах, в течение которого браузер кеширует ответ для указанного URL.

1. (Опционально) Задайте значения заголовков на вкладке **Заголовки**:

   - **AllowedHeaders** — список разрешенных заголовков в запросе к объектам бакета. Можно использовать символ `*` для определения шаблона.
   - **ExposeHeaders** — список заголовков в ответе, к которому пользователи смогут получить доступ из своих приложений.


1. Нажмите кнопку **Сохранить**.

</tabpanel>
</tabs>

## Удаление правил CORS {params[number=1.4;position=prefix;anchor=s3-instructions-cors-delete]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>API</tab>
</tablist>
<tabpanel>




1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет VK Cloud.


1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите ![more-icon](../../../assets/more-icon.svg "inline") для нужного бакета и выберите пункт **Настройки**.
1. Перейдите на вкладку **CORS**.
1. Нажмите на значок ![trash-icon](../../../assets/trash-icon.svg "inline"), чтобы удалить правило.
1. Подтвердите удаление.

</tabpanel>
<tabpanel>



<warn>


Операция полностью удаляет текущую конфигурацию правил CORS, в том числе правила, заданные в личном кабинете.

</warn>

Воспользуйтесь методом `DELETE /?cors` [REST API сервиса](../../../api/cors#api-spec-s3-delete-bucket-cors).

</tabpanel>
</tabs>