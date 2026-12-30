# Блокировка объектов {params[number=1;position=prefix;anchor=s3-instructions-object-lock]}

## Временная блокировка по умолчанию {params[number=1.1;position=prefix;anchor=s3-instructions-object-lock-default-retention]}

Временная блокировка по умолчанию (`DefaultRetention`) устанавливается на уровне бакета. Она применяется ко всем новым объектам, загружаемым в бакет, и не распространяется на уже загруженные объекты.
Устанавливать блокировку по умолчанию необязательно.

<warn>


Временная блокировка по умолчанию менее приоритетна, чем блокировка, настроенная для объекта.

</warn>

Чтобы управлять временной блокировкой по умолчанию:

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Включите](../../buckets/manage-bucket#s3-instructions-manage-bucket-versioning) версионирование, если этого не было сделано ранее.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Перейдите в настройки бакета одним из способов:

   - Нажмите ![ ](../../../assets/more-icon.svg "inline") для нужного бакета и выберите пункт **Настройки**.
   - Нажмите на имя нужного бакета, затем на странице бакета нажмите кнопку **Настройки бакета**.

1. Перейдите на вкладку **Блокировка**.
1. Включите блокировку объектов, если этого не было сделано ранее.
1. Включите опцию **Блокировать объекты по умолчанию**.
1. Выберите режим защиты:

    - `Governance` — [управляемый режим](../../../concepts/objects-lock#s3-concepts-object-lock-governance) с возможностью обхода блокировки;
    - `Compliance` — [строгий режим](../../../concepts/objects-lock#s3-concepts-object-lock-compliance) без возможности снятия блокировки до истечения установленного срока.

1. Выберите срок хранения в днях.
1. Нажмите кнопку **Сохранить**.

</tabpanel>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. [Включите](../../buckets/manage-bucket#s3-instructions-manage-bucket-versioning) версионирование, если этого не было сделано ранее.
1. Откройте консоль и выполните нужное действие с блокировкой:

   <tabs>
   <tablist>
   <tab>Установить</tab>
   <tab>Снять</tab>
   <tab>Узнать статус</tab>
   </tablist>
   <tabpanel>
   
   

   Чтобы установить временную блокировку по умолчанию, выполните команду:

   ```console
   aws s3api put-object-lock-configuration \
     --bucket <ИМЯ_БАКЕТА> \
     --object-lock-configuration '{
       "ObjectLockEnabled": "Enabled",
       "Rule": {
         "DefaultRetention": {
           "Mode": "<РЕЖИМ_БЛОКИРОВКИ>",
           "Days": <СРОК_БЛОКИРОВКИ>
         }
       }
     }' \
     --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета.
   - `<РЕЖИМ_БЛОКИРОВКИ>` — режим блокировки:

     - `GOVERNANCE` — [управляемый режим блокировки](../../../concepts/objects-lock#s3-concepts-object-lock-governance) с возможностью ее обхода;
     - `COMPLIANCE` — [строгий режим блокировки](../../../concepts/objects-lock#s3-concepts-object-lock-compliance) без возможности ее снятия до истечения установленного срока.
   
   - `<СРОК_БЛОКИРОВКИ>` — срок блокировки в днях (`Days`) или годах (`Years`) от момента загрузки объекта. Нельзя указать `Days` и `Years` одновременно. Пример: `1825` дней (5 лет).

   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

     <details>
     <summary>Пример команды</summary>


     ```console
     aws s3api put-object-lock-configuration \
      --bucket my_bucket \
      --object-lock-configuration '{
          "ObjectLockEnabled": "Enabled",
          "Rule": {
              "DefaultRetention": {
                  "Mode": "COMPLIANCE",
                  "Days": 30
              }
          }
      }' \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
     ```
     

     Команда не выводит ответа. Для всех новых объектов, загружаемых в `my_bucket`, будет устанавливаться строгий режим блокировки на срок в 30 дней. Для уже загруженных в `my_bucket` объектов режим блокировки не изменится.
     </details>
   
   </tabpanel>
   <tabpanel>
   
   

   Чтобы снять временную блокировку по умолчанию, выполните команду:

   ```console
   aws s3api put-object-lock-configuration \
      --bucket <ИМЯ_БАКЕТА> \
      --object-lock-configuration '{
          "ObjectLockEnabled": "Enabled"
          }' \
     --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого снимается блокировка по умолчанию.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.

     
   
   </tabpanel>
   <tabpanel>
   
   
    
   Чтобы получить текущую конфигурацию блокировки по умолчанию для бакета, выполните команду:

   ```console
   aws s3api get-object-lock-configuration \
     --bucket <ИМЯ_БАКЕТА> \
     --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого запрашивается конфигурация блокировки по умолчанию.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.

     

   <details>
   <summary>Пример команды</summary>


   ```console
   aws s3api get-object-lock-configuration \
     --bucket my-bucket \
     --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```
   

   Пример вывода:

   ```json
   { "ObjectLockConfiguration": {
   "ObjectLockEnabled": "Enabled",
   "Rule": {
      "DefaultRetention": {
      "Mode": "COMPLIANCE",
      "Days": 30 }}}}
   ```

   
   </details>

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Бессрочная блокировка {params[number=1.2;position=prefix;anchor=s3-instructions-object-lock-legal-hold]}

Бессрочная блокировка (legal hold) может устанавливаться как при загрузке объекта в бакет, так и для объекта, уже находящегося в бакете. Устанавливать и снимать такую блокировку может только пользователь, обладающий [правами на запись WRITE](../../../concepts/access/s3-acl#s3-concepts-acl-permissions).

<warn>


Если для объекта установлены одновременно и временная, и бессрочная блокировки, бессрочная имеет приоритет над временной.

</warn>

Чтобы управлять бессрочной блокировкой:

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Включите](../../buckets/manage-bucket#s3-instructions-manage-bucket-versioning) версионирование, если этого не было сделано ранее.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите на имя бакета.
1. Нажмите на имя объекта.
1. Перейдите на вкладку **Версионирование**. Убедитесь, что оно [включено](../../buckets/manage-bucket#s3-instructions-manage-bucket-versioning).
1. Перейдите на вкладку **Блокировка**.
1. Включите блокировку объектов, если этого не было сделано ранее.
1. Нажмите на значок ![ ](../../../assets/settings-sliders.svg "inline").
1. Включите или выключите опцию **Бессрочная блокировка**.
1. Нажмите кнопку **Применить**.

</tabpanel>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. [Включите](../../buckets/manage-bucket#s3-instructions-manage-bucket-versioning) версионирование, если этого не было сделано ранее.
1. Откройте консоль и выполните нужное действие с блокировкой.

   <tabs>
   <tablist>
   <tab>Установить при загрузке объекта</tab>
   <tab>Установить после загрузки объекта</tab>
   <tab>Снять</tab>
   <tab>Узнать статус</tab>
   </tablist>
   <tabpanel>
   
   
      
   Чтобы установить бессрочную блокировку для нового объекта, загружаемого в бакет, выполните команду:

    ```console
    aws s3api put-object \
      --body <ПУТЬ_К_ФАЙЛУ> \
      --bucket <ИМЯ_БАКЕТА> \
      --key <КЛЮЧ_ОБЪЕКТА> \
      --object-lock-legal-hold-status ON \
      --endpoint-url <ENDPOINT_URL>
    ```

    Здесь:

    - `<ПУТЬ_К_ФАЙЛУ>` — путь к локальному файлу.
    - `<ИМЯ_БАКЕТА>` — имя бакета, в который будет загружен новый объект.
    - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, включая путь до него.

    - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

      - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
      - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.

      

   <details>
   <summary>Пример команды</summary>


    ```console
    aws s3api put-object \
      --body image.png \
      --bucket my-bucket-with-lock \
      --key images/image.png \
      --object-lock-legal-hold-status ON \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru 
    ```
    

   Пример ответа:

   ```json
   {
     "ETag": "\"746066bba59ef00362b139a89a0b0363\""
   }
   ```

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   
    
   Чтобы установить бессрочную блокировку для объекта, находящегося в бакете, выполните команду:

   ```console
   aws s3api put-object-legal-hold \
     --bucket <ИМЯ_БАКЕТА> \
     --key <КЛЮЧ_ОБЪЕКТА> \
     --legal-hold Status=ON \
     --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, в котором находится нужный объект.
   - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, включая путь до него.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   <details>
   <summary>Пример команды</summary>


    ```console
    aws s3api put-object-legal-hold \
      --bucket my-bucket-with-lock \
      --key images/image1.png \
      --legal-hold Status=ON \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```
    

   Команда не выводит ответа.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   
    
   Чтобы снять бессрочную блокировку для объекта, находящегося в бакете, выполните команду:

    ```console
    aws s3api put-object-legal-hold \
      --bucket <ИМЯ_БАКЕТА> \
      --key <КЛЮЧ_ОБЪЕКТА> \
      --legal-hold Status=OFF \
      --endpoint-url <ENDPOINT_URL>
    ```

    Здесь:

    - `<ИМЯ_БАКЕТА>` — имя бакета, в котором находится нужный объект.
    - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, включая путь до него.
    - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

      - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
      - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.

      

   <details>
   <summary>Пример команды</summary>


    ```console
    aws s3api put-object-legal-hold \
      --bucket my-bucket-with-lock \
      --key images/image1.png \
      --legal-hold Status=OFF \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```
    

   Команда не выводит ответа.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   
    
   Чтобы узнать статус бессрочной блокировки объекта, выполните команду:

   ```console
   aws s3api get-object-legal-hold \
     --bucket <ИМЯ_БАКЕТА> \
     --key <КЛЮЧ_ОБЪЕКТА> \
     --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета.
   - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, включая путь до него.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   <details>
   <summary>Пример команды</summary>


    ```console
    aws s3api get-object-legal-hold \
      --bucket my-bucket-with-lock \
      --key images/image.png \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```
    

   Пример ответа:

   ```json
   {
     "LegalHold": {
         "Status": "ON"
     }
   }
   ```

   
   </details>

   <info>

   
   Статус блокировки объекта также можно посмотреть в ответах команд `s3api get-object` и `s3api head-object`. Подробнее — в [официальной документации AWS CLI](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3api/index.html).
   

   </info>

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Временная блокировка {params[number=1.3;position=prefix;anchor=s3-instructions-object-lock-retention-period]}

Временная блокировка (retention period) может устанавливаться как при загрузке объекта в бакет, так и для объекта, уже находящегося в бакете.

Чтобы управлять временной блокировкой:

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Включите](../../buckets/manage-bucket#s3-instructions-manage-bucket-versioning) версионирование, если этого не было сделано ранее.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите на имя бакета.
1. Нажмите на имя объекта.
1. Перейдите на вкладку **Версионирование**. Убедитесь, что оно [включено](../../buckets/manage-bucket#s3-instructions-manage-bucket-versioning).
1. Перейдите на вкладку **Блокировка**.
1. Включите блокировку объектов, если этого не было сделано ранее.
1. Нажмите на значок ![ ](../../../assets/settings-sliders.svg "inline").
1. Включите или выключите опцию **Временная блокировка**.
1. Если вы включили опцию **Временная блокировка**, выберите режим защиты:

    - `Governance` — [управляемый режим](../../../concepts/objects-lock#s3-concepts-object-lock-governance) с возможностью обхода блокировки;
    - `Compliance` — [строгий режим](../../../concepts/objects-lock#s3-concepts-object-lock-compliance) без возможности снятия блокировки до истечения установленного срока.

1. Если вы включили опцию **Временная блокировка**, укажите дату и время окончания блокировки. Минимальное значение — 24 часа с момента установки блокировки.
1. Нажмите кнопку **Применить**.

</tabpanel>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. [Включите](../../buckets/manage-bucket#s3-instructions-manage-bucket-versioning) версионирование, если этого не было сделано ранее.
1. Откройте консоль и выполните нужное действие с блокировкой.

   <tabs>
   <tablist>
   <tab>Установить при загрузке объекта</tab>
   <tab>Установить после загрузки объекта</tab>
   <tab>Продлить</tab>
   <tab>Узнать статус</tab>
   </tablist>
   <tabpanel>
   
   
      
   Чтобы установить временную блокировку для нового объекта, загружаемого в бакет, выполните команду:

    ```console
    aws s3api put-object \
      --body <ПУТЬ_К_ФАЙЛУ> \
      --bucket <ИМЯ_БАКЕТА> \
      --key <КЛЮЧ_ОБЪЕКТА> \
      --object-lock-mode <РЕЖИМ_БЛОКИРОВКИ> \
      --object-lock-retain-until-date '<YYYY-MM-DD HH:MM:SS>' \
      --endpoint-url <ENDPOINT_URL>
    ```

    Здесь:

    - `<ПУТЬ_К_ФАЙЛУ>` — путь к локальному файлу.
    - `<ИМЯ_БАКЕТА>` — имя бакета, в который будет загружен новый объект.
    - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, включая путь до него.
    - `<РЕЖИМ_БЛОКИРОВКИ>` — режим блокировки:

      - `GOVERNANCE` — [управляемый режим](../../../concepts/objects-lock#s3-concepts-object-lock-governance) с возможностью обхода блокировки;
      - `COMPLIANCE` — [строгий режим](../../../concepts/objects-lock#s3-concepts-object-lock-compliance) без возможности снятия блокировки до истечения установленного срока.
  
    - `<YYYY-MM-DD HH:MM:SS>` — дата и время окончания блокировки.

    - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

      - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
      - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.

      

   <details>
   <summary>Пример команды</summary>


    ```console
    aws s3api put-object \
      --body image.png \
      --bucket my-bucket-with-lock \ 
      --key images/image2.png \
      --object-lock-mode GOVERNANCE \
      --object-lock-retain-until-date '2025-05-15 12:00:00' \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru 
    ```
    

   Пример ответа:

   ```json
   {
     "ETag": "\"746066bba59ef00362b139a89a0b0363\""
   }
   ```

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   
    
   Чтобы установить временную блокировку для объекта, находящегося в бакете, выполните команду:

    ```console
    aws s3api put-object-retention \
      --bucket <ИМЯ_БАКЕТА> \
      --key <КЛЮЧ_ОБЪЕКТА> \
      --retention '{
        "Mode": "<РЕЖИМ_БЛОКИРОВКИ>",
        "RetainUntilDate": "<YYYY-MM-DD HH:MM:SS>"
        }' \
      --endpoint-url <ENDPOINT_URL>
    ```

    Здесь:

    - `<ИМЯ_БАКЕТА>` — имя бакета, в котором находится нужный объект.
    - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, включая путь до него.
    - `<РЕЖИМ_БЛОКИРОВКИ>` — режим блокировки:

      - `GOVERNANCE` — [управляемый режим](../../../concepts/objects-lock#s3-concepts-object-lock-governance) с возможностью обхода блокировки;
      - `COMPLIANCE` — [строгий режим](../../../concepts/objects-lock#s3-concepts-object-lock-compliance) без возможности снятия блокировки до истечения установленного срока.

    - `<YYYY-MM-DD HH:MM:SS>` — дата и время окончания блокировки.

    - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

      - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
      - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.

      

   <details>
   <summary>Пример команды</summary>


    ```console
    aws s3api put-object-retention \
      --bucket my-bucket-with-lock \
      --key images/image1.png \
      --retention '{
        "Mode": "COMPLIANCE",
        "RetainUntilDate": "2025-05-15 12:00:00"
        }' \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```
    

   Команда не выводит ответа.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   
    
    Чтобы продлить временную блокировку для объекта, находящегося в бакете, выполните команду:

    ```console
    aws s3api put-object-retention \
      --bucket <ИМЯ_БАКЕТА> \
      --key <КЛЮЧ_ОБЪЕКТА> \
      --retention '{
        "Mode": "<РЕЖИМ_БЛОКИРОВКИ>",
        "RetainUntilDate": "<YYYY-MM-DD HH:MM:SS>"
        }' \
      --endpoint-url <ENDPOINT_URL>
    ```

    Здесь:

    - `<ИМЯ_БАКЕТА>` — имя бакета, в котором находится нужный объект.
    - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, включая путь до него.
    - `<РЕЖИМ_БЛОКИРОВКИ>` — режим блокировки:

      - `GOVERNANCE` — [управляемый режим](../../../concepts/objects-lock#s3-concepts-object-lock-governance) с возможностью обхода блокировки;
      - `COMPLIANCE` — [строгий режим](../../../concepts/objects-lock#s3-concepts-object-lock-compliance) без возможности снятия блокировки до истечения установленного срока.

    - `<YYYY-MM-DD HH:MM:SS>` — новая более поздняя дата и время окончания блокировки.

    - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

      - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
      - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.

      

   <details>
   <summary>Пример команды</summary>


    ```console
    aws s3api put-object-retention \
      --bucket my-bucket-with-lock \
      --key images/image1.png \
      --retention '{
        "Mode": "COMPLIANCE",
        "RetainUntilDate": "2025-08-15 21:00:00"
        }' \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```
    

   Команда не выводит ответа.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   Чтобы узнать статус временной блокировки объекта, выполните команду:

   ```console
   aws s3api get-object-retention \
     --bucket <ИМЯ_БАКЕТА> \
     --key <КЛЮЧ_ОБЪЕКТА> \
     --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, в котором находится нужный объект.
   - `<КЛЮЧ_ОБЪЕКТА>` — имя объекта и путь до него, включая директории, если они есть.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   <details>
   <summary>Пример команды</summary>


    ```console
    aws s3api get-object-retention \
      --bucket my-bucket-with-lock \
      --key images/image1.png \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```
    

   Пример ответа:

   ```json
   {
     "Retention": {
         "Mode": "COMPLIANCE",
         "RetainUntilDate": "2025-03-15T12:00:00+00:00"
     }
   }
   ```

   
   </details>

   <info>

   
   Статус блокировки объекта также можно посмотреть в ответах команд `s3api get-object` и `s3api head-object`. Подробнее — в [официальной документации AWS CLI](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3api/index.html).
   

   </info>

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Обход временной блокировки {params[number=1.4;position=prefix;anchor=s3-instructions-object-lock-bypass-governance-retention]}

<warn>


Временную блокировку можно обойти только с помощью AWS CLI или [API](../../../api#s3-api) и только для объектов с блокировкой в [управляемом режиме](../../../concepts/objects-lock#s3-concepts-object-lock-governance) (`GOVERNANCE`).

Обойти блокировку со [строгим режимом](../../../concepts/objects-lock#s3-concepts-object-lock-compliance) (`COMPLIANCE`) нельзя.

</warn>

Пользователь, обладающий [правами на запись WRITE](../../../concepts/access/s3-acl#s3-concepts-acl-permissions), может обойти временную блокировку с режимом `GOVERNANCE`, используя в командах флаг `--bypass-governance-retention`. Обходя блокировку, он может:

- удалить объект до окончания срока блокировки;
- снять временную блокировку;
- сократить срок блокировки;
- изменить режим на `COMPLIANCE`.

Чтобы выполнить действие в обход блокировки:

<tabs>
<tablist>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. Откройте консоль и выполните нужное действие.

   <tabs>
   <tablist>
   <tab>Удалить объект</tab>
   <tab>Снять блокировку</tab>
   <tab>Сократить срок</tab>
   <tab>Изменить режим</tab>
   </tablist>
   <tabpanel>
   
   
      
   Чтобы удалить объект, для которого установлена управляемая временная блокировка, выполните команду:

    ```console
    aws s3api delete-object \
      --bucket <ИМЯ_БАКЕТА> \
      --key <КЛЮЧ_ОБЪЕКТА> \
      --version-id <ID_ВЕРСИИ> \
      --bypass-governance-retention \
      --endpoint-url <ENDPOINT_URL>
    ```

    Здесь:

    - `<ИМЯ_БАКЕТА>` — имя бакета, в котором находится нужный объект.
    - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, включая путь до него.
    - (Опционально) `<ID_ВЕРСИИ>` — [идентификатор](../../../concepts/versioning#s3-concepts-versioning-version-id) заблокированной версии объекта, которую нужно удалить. Если параметр `--version-id` не указан, вместо удаления будет создан [маркер удаления](../../../concepts/versioning#s3-concepts-versioning-delete-marker), который станет текущей версией. Предыдущая версия останется в бакете. Подробнее — в разделе [Удаление объекта или его версии](../../../concepts/versioning#s3-concepts-versioning-objects-delete).

      <warn>

      
      Если указанная версия — единственная, объект будет удален безвозвратно и без возможности восстановления. Подробнее — в разделе [Удаление объекта или его версии](../../../concepts/versioning#s3-concepts-versioning-objects-delete).
      

      </warn>

      Если указать версию объекта, которая является [маркером удаления](../../../concepts/versioning#s3-concepts-versioning-delete-marker), текущей версией становится предыдущая версия.

    - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

      - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
      - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.

      

   <details>
   <summary>Пример команды</summary>


    ```console
    aws s3api delete-object \
      --bucket my-bucket-with-lock \
      --key images/image2.png \
      --version-id e6JxeTPO0MDl2VZOaWDHmveXbxxIkGic \
      --bypass-governance-retention \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```
    

   Команда не выводит ответа.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   
    
   Чтобы снять с объекта управляемую временную блокировку, выполните команду:

    ```console
    aws s3api put-object-retention \
      --bucket <ИМЯ_БАКЕТА> \
      --key <КЛЮЧ_ОБЪЕКТА> \
      --retention '{}' \
      --bypass-governance-retention \
      --endpoint-url <ENDPOINT_URL>
    ```

    Здесь:

    - `<ИМЯ_БАКЕТА>` — имя бакета, в котором находится нужный объект.
    - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, включая путь до него.

    - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

      - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
      - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.

      

   <details>
   <summary>Пример команды</summary>


    ```console
    aws s3api put-object-retention \
      --bucket my-bucket-with-lock \
      --key images/image2.png \
      --retention '{}' \
      --bypass-governance-retention \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru 
    ```
    

   Команда не выводит ответа.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   
    
   Чтобы сократить для объекта срок управляемой временной блокировки, выполните команду:

    ```console
    aws s3api put-object-retention \
      --bucket <ИМЯ_БАКЕТА> \
      --key <КЛЮЧ_ОБЪЕКТА> \
      --retention '{
        "Mode": "GOVERNANCE",
        "RetainUntilDate": "<YYYY-MM-DD HH:MM:SS>"
        }' \
      --bypass-governance-retention \
      --endpoint-url <ENDPOINT_URL>
    ```

    Здесь:

    - `<ИМЯ_БАКЕТА>` — имя бакета, в котором находится нужный объект.
    - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, включая путь до него.
    - `<YYYY-MM-DD HH:MM:SS>` — новая более ранняя дата и время окончания блокировки.

    - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

      - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
      - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.

      

   <details>
   <summary>Пример команды</summary>


    ```console
    aws s3api put-object-retention \
      --bucket my-bucket-with-lock \
      --key images/image2.png \
      --retention '{
        "Mode": "GOVERNANCE",
        "RetainUntilDate": "2025-04-10 10:00:00"
        }' \
      --bypass-governance-retention \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru 
    ```
    

   Команда не выводит ответа.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   
    
   Чтобы изменить для объекта режим временной блокировки на `COMPLIANCE`, выполните команду:

    ```console
    aws s3api put-object-retention \
      --bucket <ИМЯ_БАКЕТА> \
      --key <КЛЮЧ_ОБЪЕКТА> \
      --retention '{
        "Mode": "COMPLIANCE",
        "RetainUntilDate": "<YYYY-MM-DD HH:MM:SS>"
        }' \
      --bypass-governance-retention \
      --endpoint-url <ENDPOINT_URL>
    ```

    Здесь:

    - `<ИМЯ_БАКЕТА>` — имя бакета, в котором находится нужный объект.
    - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, включая путь до него.
    - `<YYYY-MM-DD HH:MM:SS>` — дата и время окончания блокировки.
    - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

      - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
      - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.

      

   <details>
   <summary>Пример команды</summary>


    ```console
    aws s3api put-object-retention \
      --bucket my-bucket-with-lock \
      --key images/image2.png \
      --retention '{
        "Mode": "COMPLIANCE",
        "RetainUntilDate": "2025-05-15 12:00:00"
        }' \
      --bypass-governance-retention \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru 
    ```
    

   Команда не выводит ответа.

   
   </details>

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>
