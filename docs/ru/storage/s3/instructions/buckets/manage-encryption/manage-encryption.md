# {heading(Управление шифрованием бакета)[id=s3-instructions-manage-encryption]}

Для бакета можно включить шифрование {linkto(../../../concepts/encryption#s3-concepts-encryption-process-sse-s3)[text=SSE-S3]} по умолчанию. После включения для каждого загруженного или скопированного в бакет объекта будут применяться заданные параметры шифрования SSE-S3. Для ранее добавленных в этот бакет объектов шифрование не применяется.

{tabs}

{tab(Личный кабинет{ifdef(s3,s3-pdf)} IAM Only{/ifdef})}

{ifdef(public)}

1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет {var(cloud)}.

{/ifdef}

{ifdef(s3,s3-pdf)}

1. {linkto(../../iamo/iamo-auth#s3-instructions-iamo-auth)[text=Войдите]} в личный кабинет IAM Only.

{/ifdef}

1. {linkto(../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select)[text=Выберите проект]}, в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Перейдите в настройки бакета одним из способов:

   - Нажмите ![ ](../../../assets/more-icon.svg "inline") для нужного бакета и выберите пункт **Настройки**.
   - Нажмите на имя нужного бакета, затем на странице бакета нажмите кнопку **Настройки бакета**.

1. Перейдите на вкладку **Шифрование**.
1. Включите или выключите шифрование с помощью переключателя. В зависимости от действия будет один из следующих результатов:

   - При включенном шифровании новые объекты будут загружаться с шифрованием, а ранее незашифрованные объекты останутся незашифрованными.
   - При отключенном шифровании новые объекты будут загружаться без шифрования, а ранее зашифрованные объекты останутся зашифрованными.

1. Нажмите кнопку **Сохранить**.

{/tab}

{tab(AWS CLI)}

1. Установите и настройте {linkto(../../../connect/s3-cli#s3-connect-cli)[text=AWS CLI]}, если он еще не установлен.
1. Откройте консоль и выполните нужное действие с шифрованием бакета по умолчанию:

   {tabs}

   {tab(Узнать статус)}

   ```console
   aws s3api get-bucket-encryption \
      --bucket <ИМЯ_БАКЕТА> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, настройки шифрования которого нужно посмотреть.
     {ifdef(public)}
   - `<ENDPOINT_URL>` — адрес эндпоинта {var(s3)}. Должен соответствовать {linkto(../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=региону]} аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     {/ifdef}
     {ifdef(s3,s3-pdf)}
   - `<ENDPOINT_URL>` — адрес эндпоинта с доменным именем, которое используется в вашей инсталляции {var(s3)}. Формат имени может отличаться. Чтобы узнать точный формат ссылки, обратитесь к вашему администратору.
     {/ifdef}

   {cut(Пример команды просмотра настроек шифрования)}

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

   {/cut}

   {/tab}

   {tab(Включить)}

   При включенном шифровании новые объекты будут загружаться с шифрованием, а ранее незашифрованные объекты останутся незашифрованными.

   ```console
   aws s3api put-bucket-encryption \
      --bucket <ИМЯ_БАКЕТА> \
      --server-side-encryption-configuration '{"Rules": [{"ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "AES256"}}]}' \
      --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого нужно включить шифрование.
     {ifdef(public)}
   - `<ENDPOINT_URL>` — адрес эндпоинта {var(s3)}. Должен соответствовать {linkto(../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=региону]} аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     {/ifdef}
     {ifdef(s3,s3-pdf)}
   - `<ENDPOINT_URL>` — адрес эндпоинта с доменным именем, которое используется в вашей инсталляции {var(s3)}. Формат имени может отличаться. Чтобы узнать точный формат ссылки, обратитесь к вашему администратору.
     {/ifdef}

   {cut(Пример команды включения шифрования)}

   ```console
   aws s3api put-bucket-encryption \
      --bucket my-bucket \
      --server-side-encryption-configuration '{"Rules": [{"ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "AES256"}}]}' \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Команда не выводит ответа.

   {/cut}

   {/tab}

   {tab(Отключить)}

   При отключенном шифровании новые объекты будут загружаться без шифрования, а ранее зашифрованные объекты останутся зашифрованными.

   ```console
   aws s3api delete-bucket-encryption \
      --bucket <ИМЯ_БАКЕТА> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого нужно отключить шифрование.
     {ifdef(public)}
   - `<ENDPOINT_URL>` — адрес эндпоинта {var(s3)}. Должен соответствовать {linkto(../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=региону]} аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     {/ifdef}
     {ifdef(s3,s3-pdf)}
   - `<ENDPOINT_URL>` — адрес эндпоинта с доменным именем, которое используется в вашей инсталляции {var(s3)}. Формат имени может отличаться. Чтобы узнать точный формат ссылки, обратитесь к вашему администратору.
     {/ifdef}

   {cut(Пример команды отключения шифрования)}

   ```console
   aws s3api delete-bucket-encryption \
      --bucket my-bucket \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```

   Команда не выводит ответа.

   {/cut}

   {/tab}

   {/tabs}

{/tab}

{/tabs}
