# Управление шифрованием бакета {params[number=1;position=prefix;anchor=s3-instructions-manage-encryption]}

Для бакета можно включить шифрование [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) по умолчанию. После включения для каждого загруженного или скопированного в бакет объекта будут применяться заданные параметры шифрования SSE-S3. Для ранее добавленных в этот бакет объектов шифрование не применяется.

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Перейдите в настройки бакета одним из способов:

   - Нажмите ![ ](../../../assets/more-icon.svg "inline") для нужного бакета и выберите пункт **Настройки**.
   - Нажмите на имя нужного бакета, затем на странице бакета нажмите кнопку **Настройки бакета**.

1. Перейдите на вкладку **Шифрование**.
1. Включите или выключите шифрование с помощью переключателя. В зависимости от действия будет один из следующих результатов:

   - При включенном шифровании новые объекты будут загружаться с шифрованием, а ранее незашифрованные объекты останутся незашифрованными.
   - При отключенном шифровании новые объекты будут загружаться без шифрования, а ранее зашифрованные объекты останутся зашифрованными.

1. Нажмите кнопку **Сохранить**.

</tabpanel>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. Откройте консоль и выполните нужное действие с шифрованием бакета по умолчанию:

   <tabs>
   <tablist>
   <tab>Узнать статус</tab>
   <tab>Включить</tab>
   <tab>Отключить</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   aws s3api get-bucket-encryption \
      --bucket <ИМЯ_БАКЕТА> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, настройки шифрования которого нужно посмотреть.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   <details>
   <summary>Пример команды просмотра настроек шифрования</summary>


   Пример команды:

   ```console
   aws s3api get-bucket-encryption \
      --bucket my-bucket \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```
   

   Пример ответа:

   ```console
   {
      "ServerSideEncryptionConfiguration": {
         "Rules": [
            {
               "ApplyServerSideEncryptionByDefault": {
                  "SSEAlgorithm": "AES256"
               }
            }
         ]
      }
   }
   ```

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   При включенном шифровании новые объекты будут загружаться с шифрованием, а ранее незашифрованные объекты останутся незашифрованными.

   ```console
   aws s3api put-bucket-encryption \
      --bucket <ИМЯ_БАКЕТА> \
      --server-side-encryption-configuration '{"Rules": [{"ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "AES256"}}]}' \
      --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого нужно включить шифрование.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   <details>
   <summary>Пример команды включения шифрования</summary>


   ```console
   aws s3api put-bucket-encryption \
      --bucket my-bucket \
      --server-side-encryption-configuration '{"Rules": [{"ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "AES256"}}]}' \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```
   

   Команда не выводит ответа.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   При отключенном шифровании новые объекты будут загружаться без шифрования, а ранее зашифрованные объекты останутся зашифрованными.

   ```console
   aws s3api delete-bucket-encryption \
      --bucket <ИМЯ_БАКЕТА> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого нужно отключить шифрование.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   <details>
   <summary>Пример команды отключения шифрования</summary>


   ```console
   aws s3api delete-bucket-encryption \
      --bucket my-bucket \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```
   

   Команда не выводит ответа.

   
   </details>

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>
