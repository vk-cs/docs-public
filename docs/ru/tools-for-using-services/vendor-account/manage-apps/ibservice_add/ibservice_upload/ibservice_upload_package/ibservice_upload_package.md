# Загрузка сервисного пакета в магазин {params[number=1;position=prefix;anchor=ibservice_upload_package]}

## Схема загрузки {params[number=1.1;position=prefix;anchor=upload_scheme]}

Загрузка сервисного пакета в магазин осуществляется с помощью системы развертывания через сервис Infra API. Схема загрузки приведена на [рисунке 1](#pic_ib_upload).

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_ib_upload" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/IB_upload.png" alt="pic1" class="pp-img--align-left pp-img-noBorder" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Рисунок 1 — Схема загрузки сервисного пакета</div>
</div>

Описание основных элементов схемы приведено в [таблице 1](#tab_scheme_elements).

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_scheme_elements" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Таблица 1 — Описание основных элементов схемы</div>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">
Infra API</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Является точкой интеграции магазина и облачной платформы для развертывания image-based приложений. Infra API проверяет данные пользователя, загружающего сервисный пакет или развертывающего инстанс сервиса. После успешной проверки Infra API получает доступ к межсервисному взаимодействию для создания ресурсов, описанных в манифесте Terraform. Infra API взаимодействует с системой развертывания и сервисом управления конфигурациями</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Система развертывания (Deployment system)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Обеспечивает развертывание image-based приложения на ВМ в облачной платформе. Управляет инфраструктурой и ПО сервиса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Image-based брокер</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Управляет жизненным циклом инстанса сервиса, включает в себя тенанты. Тенанты объединяют image-based приложения одного поставщика (`vendor`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервис управления конфигурациями (Configuration system)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервер, на котором хранится:

* Конфигурация, описанная в манифестах Terraform.
* Результаты выполнения скриптов.
* Текущая конфигурация инстанса сервиса.

Предоставляет доступ к актуальной версии агента, устанавливаемой на ВМ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Агент Marketplace (Agent)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Программное обеспечение, устанавливаемое на ВМ в процессе развертывания сервиса (подробнее — в разделе [Агент Marketplace](/ru/tools-for-using-services/vendor-account/manage-apps/concepts/vendor-preconditions/ib_image_agent))</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервисный пакет (VK Cloud product package)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Структурированный набор YAML-файлов и манифестов Terraform</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Тестовые (`NameSpace_test`) и открытые (`NameSpace_public`) пространства имен магазина для каждого сервиса заданы в сервисном ключе.

## Порядок загрузки сервисного пакета в магазин {params[number=1.2;position=prefix;anchor=upload_actions]}

1. Выполните [Подготовительные операции](../ibservice_upload_prepare#ibservice_upload_prepare).
1. Протестируйте манифесты Terraform локально (подробнее — в разделе [Локальное тестирование манифеста Terraform](../ibservice_upload_localtest#ibservice_upload_localtest)).
1. Протестируйте манифесты Terraform с системой развертывания (подробнее — в разделе [Тестирование манифестов с системой развертывания](../ibservice_upload_deploysystemtest#ibservice_upload_deploysystemtest)).
1. Убедитесь, что файлы сервисного пакета заполнены и их структура соответствует используемой версии генератора JSON-файла (подробнее — в разделе [Структура сервисного пакета](../../ib_structure#ib_structure)).
1. Убедитесь, что сочетания ID и ревизии каждого тарифного плана уникальны в рамках сервисного пакета.
1. Запакуйте сервисный пакет (директория `<SERVICE_NAME>` с конфигурационными файлами сервиса и манифестами Terraform) в zip-архив. Размер архива должен быть не более 30 МБ.
1. Загрузите архив в магазин одним из следующих способов:

   <tabs>
   <tablist>
   <tab>Кабинет поставщика</tab>
   <tab>Infra API</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. В разделе **Магазин приложений** нажмите кнопку **Перейти в кабинет поставщика**.
   1. На вкладке **Управление сервисами** нажмите кнопку **Добавить сервис**.
   1. Выберите zip-архив на своем устройстве для загрузки в систему.
   1. Нажмите кнопку **Добавить**.

   После этого добавленный сервис появляется в списке сервисов в статусе `Скрыто`. Файл загруженного архива отправляется на валидацию.

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   Выполните запрос к сервису Infra API со следующими параметрами:

   * Метод запроса: `POST`.
   * Путь запроса: `https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/product`

      Здесь `<CLOUD_HOST>` — доменное имя облачной платформы `https://cloud.vk.ru`.
   
   * Тело запроса: zip-архив.
   * `x-service-token`: `<SERVICE_TOKEN>` — сервисный ключ.

      <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
      <div class="pp-caption pp-caption--left pp-caption--above">Пример запроса на загрузку сервисного пакета в магазин</div>
      <div class="pp-caption-block__content">

      <tabs>
      <tablist>
      <tab>Linux (bash)</tab>
      <tab>Windows (cmd)</tab>
      </tablist>
      <tabpanel>
      
      
            
      ```console
      curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/product \
      -H 'x-service-token: <SERVICE_TOKEN>' \
      -F "upload=@/home/VKservice.zip"
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      
      
      ```console
      curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/product ^
      -H "x-service-token: <SERVICE_TOKEN>" ^
      -F "upload=@/home/VKservice.zip"
      ```

      
      
      </tabpanel>
      </tabs>
      
      </div>
      </div>

      HTTP-коды ответа:

       * 204 — сервисный пакет загружен.
       * 400, 404, 500 — ошибка выполнения запроса.
       * 401 — ошибка авторизации.

      Конфигурационные файлы, описывающие тарифные планы и опции сервиса, передаются image-based брокеру, манифесты Terraform — системе развертывания.

   
   
   </tabpanel>
   </tabs>

   Сервисный пакет, загружаемый в магазин, сначала попадает в тестовое пространство имен, после публикации — в открытое.

1. После окончания загрузки сервиса зайдите в ЛК облачной платформы и убедитесь, что сервис отображается в магазине. Загруженный сервис будет доступен только пользователям тестовых пространств имен магазина, указанных в сервисном ключе.

   <info>

   

   Если после загрузки сервис не отображается в магазине, то выйдите из ЛК и войдите заново.

   

   </info>

## Тестирование загруженного сервиса до публикации {params[number=1.3;position=prefix;anchor=upload_test]}

Чтобы проверить, как сервис будет функционировать в облачной платформе, после загрузки сервисного пакета протестируйте сервис в тестовом пространстве имен магазина:

<info>



Для тестирования сервиса выдаются бонусы. Чтобы получить бонусы, отправьте письмо на [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com). Бонусные средства будут зачислены на бонусный счет проекта облачной платформы.

</info>

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Убедитесь, что мастер конфигурации каждого тарифного плана отображается корректно.
1. Подключите сервис. Убедитесь, что развертывание инстанса сервиса выполнено успешно.

   Если при развертывании инстанса сервиса не удалось создать ресурс, описанный в манифесте, система развертывания запустит процесс развертывания сервиса повторно. Повторные попытки могут занимать до 1,5 ч и могут быть отключены в файле `settings.yaml` (подробнее — в разделе [Файл settings.yaml](../../tf_manifest/tf_manifest_settings#tf_manifest_settings)).

   <warn>

   

   При каждой новой попытке развернуть сервис все существующие ресурсы удаляются и создаются заново.

   

   </warn>

   <info>

   

   Если при подключении сервиса возникла ошибка, посмотрите логи (подробнее — в разделе [Просмотр логов инстанса сервиса](#ibservice_upload_package_log)).

   

   </info>
1. Обновите инстанс сервиса:

   1. Поменяйте значения тарифных опций текущего тарифного плана.
   1. Перейдите на новый тарифный план.

      Изменение параметров ресурсов, описанных в манифесте, запускает процесс переустановки инстанса сервиса, при котором обновляются только измененные ресурсы. Если система развертывания не смогла обновить ресурсы, она будет пробовать обновить их повторно. Процесс обновления конфигурации инстанса сервиса с учетом повторных попыток может занимать до 1,5 ч. Повторные попытки могут быть отключены в файле `settings.yaml` (подробнее — в разделе [Файл settings.yaml](../../tf_manifest/tf_manifest_settings#tf_manifest_settings)).

   <warn>

   

   При обновлении конфигурации инстанса сервиса система развертывания обновляет только измененные ресурсы.

   

   </warn>
1. Проверьте основные пользовательские сценарии сервиса.
1. Удалите инстанс сервиса.
1. При необходимости внесите изменения в конфигурацию сервиса (подробнее — в разделе [Обновление image-based приложения](../../../../instructions/manage-ib-apps/update-ib-app#ibservice_update)).

   <warn>

   

   Если в конфигурации сервиса на время тестирования и отладки были заданы тестовые значения для стоимости сервиса, отредактируйте их.

   

   </warn>
1. Если в сервисный пакет в процессе тестирования были внесены изменения, убедитесь, что ревизия сервиса обновлена.

## Просмотр логов инстанса сервиса {params[number=1.4;position=prefix;anchor=ibservice_upload_package_log]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **Магазин приложений**.
1. Откройте консоль и получите JWT-токен авторизации в магазине:

   <tabs>
   <tablist>
   <tab>Linux (bash)</tab>
   <tab>Windows (cmd)</tab>
   </tablist>
   <tabpanel>
   
   
      
   ```console
   curl -X POST https://cloud.vk.ru/marketplace/api/um/v1/tokens/sid \
   --cookie 'sid=<SID>'
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   ```console
   curl -X POST https://cloud.vk.ru/marketplace/api/um/v1/tokens/sid ^
   --cookie "sid=<SID>"
   ```

   
   
   </tabpanel>
   </tabs>

   Здесь `<SID>` — значение файла cookie `sid` в веб-браузере.

   В ответе на команду отобразится JWT-токен.
1. Получите лог инстанса сервиса:

   <tabs>
   <tablist>
   <tab>Linux (bash)</tab>
   <tab>Windows (cmd)</tab>
   </tablist>
   <tabpanel>
   
   
      
   ```console
   curl -v https://cloud.vk.ru/marketplace/api/notifications/api/v1/instance?uuid=<UUID> \
   -H 'Authorization: Bearer <JWT_TOKEN>'
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   ```console
   curl -v https://cloud.vk.ru/marketplace/api/notifications/api/v1/instance?uuid=<UUID> ^
   -H "Authorization: Bearer <JWT_TOKEN>"
   ```

   
   
   </tabpanel>
   </tabs>

   Здесь:

   * `<UUID>` — индентификатор инстанса сервиса. Значение отображается в ЛК облачной платформы на странице инстанса сервиса — параметр **ID**.
   * `<JWT_TOKEN>` — JWT-токен авторизации, полученный на предыдущем шаге.
