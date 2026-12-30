# Управление бакетом {params[number=1;position=prefix;anchor=s3-instructions-manage-bucket]}

## Просмотр списка бакетов {params[number=1.1;position=prefix;anchor=s3-instructions-manage-bucket-view]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>AWS CLI</tab>
<tab>Golang SDK</tab>
<tab>Python SDK</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Перейдите в раздел **Object Storage** → **Бакеты**. Откроется список бакетов в проекте.
1. (Опционально) Отсортируйте список по имени бакета, используя стрелки в заголовке соответствующего столбца.

   - Порядок при сортировке по возрастанию:  `a`–`z` / `-` / `.` / `0`–`9`.
   - Порядок при сортировке по убыванию:  `9`–`0` / `.` / `-` / `z`–`a`.

   <warn>

   
   Сортировка действует не на весь список целиком, а только на ту его часть, которая выведена на экран.
   

   </warn>

</tabpanel>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. В консоли выполните команду:

   ```console
   aws s3 ls --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   <details>
   <summary>Пример команды просмотра списка бакетов</summary>


   Пример команды:

   ```console
   aws s3 ls --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```
   

   Пример ответа:

   ```console
   2022-12-27 13:55:01 bucket-1
   2024-04-17 12:44:31 bucket-2
   2024-03-11 13:38:27 bucket-3
   2024-03-18 16:00:57 bucket-4
   ```

   
   </details>

Описание всех параметров для команды вывода списка бакетов доступно в [официальной документации AWS CLI](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/ls.html).

</tabpanel>
<tabpanel>



1. Установите и настройте [SDK](../../../connect/s3-sdk#s3-connect-sdk) для Go, если он еще не установлен.
1. Добавьте [реквизиты подключения](../../../connect/s3-sdk#s3-connect-sdk) к VK Object Storage в переменные окружения или конфигурационный файл, если этого не было сделано ранее.
1. Добавьте код в свой проект:

   ```go
   package main

   import (
	   "github.com/aws/aws-sdk-go/aws"
	   "github.com/aws/aws-sdk-go/aws/session"
	   "github.com/aws/aws-sdk-go/service/s3"
	   "log"
   )

   const (
	   vkCloudHotboxEndpoint = "https://hb.ru-msk.vkcloud-storage.ru"
	   defaultRegion = "ru-msk"
   )

   func main() {
	   // Создание сессии
	   sess, _ := session.NewSession()

	   // Подключение к сервису VK Object Storage
	   svc := s3.New(sess, aws.NewConfig().WithEndpoint(vkCloudHotboxEndpoint).WithRegion(defaultRegion))

	   if res, err := svc.ListBuckets(nil); err != nil {
           log.Fatalf("Unable to list buckets, %v", err)
	   } else {
	       for _, b := range res.Buckets {
		       log.Printf("* %s created on %s \n", aws.StringValue(b.Name), aws.TimeValue(b.CreationDate))
		   }
	   }
   }
   ```
   
 
   Значения переменных `vkCloudHotboxEndpoint` и `defaultRegion` должны соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions) аккаунта:

   - `vkCloudHotboxEndpoint`:

      - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
      - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.

   - `defaultRegion`:

      - `ru-msk` — для региона Москва;
      - `kz-ast` — для региона Казахстан.
    
  
Команда `ListBuckets` подробно описана в [официальной документации к библиотеке aws-sdk-go](https://docs.aws.amazon.com/sdk-for-go/api/service/s3/#S3.ListBuckets).

</tabpanel>
<tabpanel>



1. Установите и настройте [SDK](../../../connect/s3-sdk#s3-connect-sdk) для Python, если он еще не установлен.
1. Добавьте [реквизиты подключения](../../../connect/s3-sdk#s3-connect-sdk) к VK Object Storage в переменные окружения или конфигурационный файл, если этого не было сделано ранее.
1. Добавьте код в свой проект:

   ```python
   import boto3
   session = boto3.session.Session()
   s3_client = session.client(service_name='s3', endpoint_url='https://hb.ru-msk.vkcloud-storage.ru')

   response = s3_client.list_buckets()
   print(response)

   for key in response['Buckets']:
     print(key['Name'])
   ```
   

   Значение переменной `endpoint_url` должно соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

   - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
   - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
      

Команда `list_buckets` подробно описана в [официальной документации к библиотеке boto3](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3/client/list_buckets.html).

</tabpanel>
</tabs>

## Управление версионированием бакета {params[number=1.2;position=prefix;anchor=s3-instructions-manage-bucket-versioning]}

VK Object Storage позволяет включить [версионирование](../../../concepts/versioning#s3-concepts-versioning) объектов бакета, чтобы хранить историю их изменений и защититься от случайного удаления или перезаписи.

<warn>


После включения версионирования отключить его невозможно, только приостановить.

</warn>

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

1. Перейдите на вкладку **Версионирование**.
1. Включите или приостановите версионирование с помощью переключателя.

   Версионирование бакета нельзя приостановить, если включена блокировка объектов.

</tabpanel>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. Откройте консоль и выполните нужное действие:

   <tabs>
   <tablist>
   <tab>Включить</tab>
   <tab>Приостановить</tab>
   <tab>Узнать статус</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   aws s3api put-bucket-versioning \
      --bucket <ИМЯ_БАКЕТА> \
      --versioning-configuration Status=Enabled \
      --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого нужно изменить статус версионирования.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   <details>
   <summary>Пример команды включения версионирования</summary>


   Пример команды:

   ```console
   aws s3api put-bucket-versioning \
      --bucket my-bucket \
      --versioning-configuration Status=Enabled \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```
   

   Команда не выводит ответа.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   aws s3api put-bucket-versioning \
      --bucket <ИМЯ_БАКЕТА> \
      --versioning-configuration Status=Suspended \
      --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого нужно изменить статус версионирования.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   <details>
   <summary>Пример команды приостановки версионирования</summary>


   Пример команды:

   ```console
   aws s3api put-bucket-versioning \
      --bucket my-bucket \
      --versioning-configuration Status=Suspended \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```
   

   Команда не выводит ответа.

   
   </details>

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   aws s3api get-bucket-versioning \
      --bucket <ИМЯ_БАКЕТА> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, статус версионирования которого нужно узнать.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
          

   <details>
   <summary>Пример команды и ответа</summary>


   Пример команды:

   ```console
   aws s3api get-bucket-versioning \
      --bucket my-bucket \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```
   
   
   Пример ответа:

   ```json
   {
       "Status": "Enabled"
   }
   ```

   Если версионирование бакета не включалось, ответ не содержит поля `Status`.

   
   </details>

   
   
   </tabpanel>
   </tabs>

</tabpanel>
</tabs>

## Привязка домена {params[number=1.3;position=prefix;anchor=s3-instructions-manage-bucket-domain]}

Привязка домена к бакету позволит получить доступ к объектам бакета через ваш домен, а также использовать бакет в качестве репозитория вашего сайта.

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. Зарегистрируйте домен у любого регистратора доменных имен, если этого не было сделано ранее. Привязать можно только домен третьего уровня и выше, например: `mysite.mycompany.ru`, `my.site.mycompany.ru`.

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Перейдите в настройки бакета одним из способов:

   - Нажмите ![ ](../../../assets/more-icon.svg "inline") для нужного бакета и выберите пункт **Настройки**.
   - Нажмите на имя нужного бакета, затем на странице бакета нажмите кнопку **Настройки бакета**.

1. Перейдите на вкладку **Домен** и нажмите кнопку ![plus-icon](../../../assets/plus-icon.svg "inline") **Привязать домен**.
1. В открывшемся окне скопируйте значение для CNAME-записи вида `<ИМЯ_БАКЕТА>.<ENDPOINT_ДОМЕН>`. Пример записи: `mybucket.hb.ru-msk.vkcloud-storage.ru`.
1. Перейдите в личный кабинет провайдера вашего домена. Добавьте для вашего домена любую CNAME-запись, в качестве значения записи добавьте скопированный текст.
1. Подождите, пока изменения вступят в силу. Обычно это занимает 15–20 минут.
1. Вернитесь в личный кабинет VK Cloud. В поле **Домен** укажите имя вашего домена.

После привязки бакет будет доступен по ссылке вида `http://<ИМЯ_БАКЕТА>.<ИМЯ_ДОМЕНА>`, например `http://mybucket.mysite.mycompany.ru`.

</tabpanel>
</tabs>

<warn>


Если имя бакета содержит точку, он будет доступен только при использовании протокола HTTP. Чтобы использовать HTTPS-протокол, установите SSL-сертификат.

</warn>


## Использование CDN {params[number=1.4;position=prefix;anchor=s3-instructions-manage-bucket-cdn]}



<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет. Если у вас еще нет бакета, [создайте его](../../../../../storage/s3/instructions/buckets/create-bucket#s3-instructions-create-bucket).
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Перейдите в настройки бакета одним из способов:

   - Нажмите ![ ](../../../../../assets/more-icon.svg "inline") для нужного бакета и выберите пункт **Настройки**.
   - Нажмите на имя нужного бакета, затем на странице бакета нажмите кнопку **Настройки бакета**.


1. Перейдите на вкладку **CDN**.
1. Выберите опцию **Использовать CDN для данного бакета**.

   Чтобы бакет мог выступать в качестве источника для CDN-ресурса, выбирайте ACL `public-read` при [добавлении объектов в этот бакет](../../../../../storage/s3/instructions/objects/upload-object#s3-instructions-upload-object).


1. Настройте один или несколько персональных доменов.

   1. Укажите домены, которые будут использоваться для CDN. При обращении к этим доменам за контентом контент будет доставлен с помощью CDN.

      В поле **Персональный домен** можно указать один домен. Используйте полное квалифицированное имя домена (FQDN). Не добавляйте к нему корневое доменное имя: допустима запись вида `cdn.example.com`, но не `cdn.example.com.`.

      Чтобы указать несколько доменов, нажмите ![plus-icon](../../../../../assets/plus-icon.svg "inline") **Добавить домен**. Ненужные домены можно удалить, нажав на значок ![trash-icon](../../../../../assets/trash-icon.svg "inline") рядом с ними.



      <warn>

      
      После создания CDN-ресурса изменить эти персональные домены невозможно.
      

      </warn>

   1. Сохраните имя служебного домена, которое нужно задать в CNAME-записи для указанных доменов.

      Подсказка с этой информацией приведена ниже.

   1. Добавьте для каждого персонального домена CNAME-запись в настройках DNS-зоны. Используйте имя служебного домена в качестве псевдонима.

      Если вы используете сервис DNS от VK Cloud, следуйте [инструкции](../../../../../networks/dns/instructions/publicdns/records#dns-records-add).


      Добавить CNAME-записи можно и после создания CDN-ресурса.

1. Выберите нужное время жизни кеша из выпадающего списка.

   Этот параметр позволяет в течение заданного времени кешировать ответы со следующими статусами HTTP: [200](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200), [201](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/201), [204](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/204), [206](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/206), [301](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/301), [302](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/302), [303](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/303), [304](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/304), [307](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/307), [308](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/308).

   Ответы с другими статусами не кешируются.

   (Опционально) Можно полностью выключить кеширование, выбрав пункт **Не кешировать**.

1. Нажмите кнопку **Сохранить изменения**.
1. Дождитесь создания группы источников и CDN-ресурса для бакета. Созданные объекты будут доступны в разделе **CDN** личного кабинета.
1. [Установите](../../../../../networks/cdn/instructions/manage-cdn/origin-settings#cdn-origin-settings-host-header) заголовок Host в формате `<ИМЯ_БАКЕТА>.<ДОМЕН_СЕРВИСА>`.

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета VK Object Storage, содержащего нужный контент.
   - `<ДОМЕН_СЕРВИСА>` — домен сервиса VK Object Storage, должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:
     - `hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     
     - `hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.

</tabpanel>
</tabs>

## Синхронизация локальной директории с бакетом {params[number=1.5;position=prefix;anchor=s3-instructions-manage-bucket-sync]}

VK Object Storage позволяет синхронизировать объекты бакета и файлы локальной директории. При синхронизации VK Object Storage проверяет наличие файла или объекта, их размер и дату последнего изменения. Сравнение происходит в момент выполнения команды или запроса. В зависимости от команды или запроса обновляется содержимое либо бакета, либо локальной директории.

### Обновление локальной директории в соответствии с бакетом {params[number=1.5.1;position=prefix;anchor=s3-instructions-manage-bucket-sync-local]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. В консоли перейдите в локальную директорию, которую нужно синхронизировать с бакетом.
1. В консоли выполните команду в зависимости от [режима шифрования](../../../concepts/encryption#s3-concepts-encryption):

   <tabs>
   <tablist>
   <tab>Без шифрования или SSE-S3</tab>
   <tab>SSE-C</tab>
   </tablist>
   <tabpanel>
   
   

   Используйте команду, если объекты в бакете не зашифрованы или зашифрованы в режиме [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3). Ключ в запросе указывать не нужно.

   ```console
   aws s3 sync s3://<ИМЯ_БАКЕТА> . --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, с которым нужно синхронизировать локальную директорию.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   
   
   </tabpanel>
   <tabpanel>
   
   

   Используйте команду, если объекты в бакете зашифрованы в режиме [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c). В запросе нужно указать ключ, которым они были зашифрованы.

   ```console
   aws s3 sync s3://<ИМЯ_БАКЕТА> . --endpoint-url <ENDPOINT_URL> --sse-c AES256 --sse-c-key fileb://<ФАЙЛ_КЛЮЧА>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, с которым нужно синхронизировать локальную директорию.
   - `<ENDPOINT_URL>` — должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     
   - `--sse-c AES256` — указывает режим шифрования [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) скачиваемых объектов. Нужно указывать вместе с `--sse-c-key`. Запросы с SSE-C выполняются только по HTTPS, поэтому используйте эндпоинт с протоколом `https://`.

     <warn>

     
     Ключ шифрования не хранится в сервисе VK Object Storage. При потере ключа восстановить данные невозможно.
     

     </warn>

   - `--sse-c-key fileb://<ФАЙЛ_КЛЮЧА>` — ключ шифрования, которым были зашифрованы объекты. `<ФАЙЛ_КЛЮЧА>` — путь к файлу с ключом длиной 256 бит.

   
   
   </tabpanel>
   </tabs>

   <details>
   <summary>Пример команды обновления локальной директории в соответствии с бакетом</summary>


   Пример команды:

   ```console
   aws s3 sync s3://example-bucket . --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```
   

   Пример ответа:

   ```console
   download: s3://example-bucket/my-object.pdf to .\my-object.pdf
   ```

   
   </details>

</tabpanel>
</tabs>

### Обновление бакета в соответствии с локальной директорией {params[number=1.5.2;position=prefix;anchor=s3-instructions-manage-bucket-sync-bucket]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. В консоли перейдите в локальную директорию, которую нужно синхронизировать с бакетом.
1. В консоли выполните команду в зависимости от [режима шифрования](../../../concepts/encryption#s3-concepts-encryption):

   <tabs>
   <tablist>
   <tab>Без шифрования</tab>
   <tab>SSE-S3</tab>
   <tab>SSE-C</tab>
   </tablist>
   <tabpanel>
   
   

   Используйте команду, если загружаемые объекты шифровать не нужно. Объекты будут зашифрованы, только если для бакета [включено](../../buckets/manage-encryption#s3-instructions-manage-encryption) шифрование SSE-S3 по умолчанию.

   ```console
   aws s3 sync . s3://<ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, с которым нужно синхронизировать локальную директорию.
   - `<ENDPOINT_URL>` — должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   
   
   </tabpanel>
   <tabpanel>
   
   

   Используйте команду, чтобы зашифровать загружаемые объекты в режиме [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3). Ключами шифрования управляет VK Object Storage, поэтому ключ указывать не нужно.

   ```console
   aws s3 sync . s3://<ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL> --sse AES256
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, с которым нужно синхронизировать локальную директорию.
   - `<ENDPOINT_URL>` — должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     
   - `--sse AES256` — указывает режим шифрования [SSE-S3](../../../concepts/encryption#s3-concepts-encryption-process-sse-s3) загружаемых объектов: объекты шифруются ключами, которыми управляет VK Object Storage. Параметр не нужен, если для бакета [включено](../../buckets/manage-encryption#s3-instructions-manage-encryption) шифрование по умолчанию.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Используйте команду, чтобы зашифровать загружаемые объекты в режиме [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c). Создать ключ шифрования и хранить его нужно самостоятельно.

   ```console
   aws s3 sync . s3://<ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL> --sse-c AES256 --sse-c-key fileb://<ФАЙЛ_КЛЮЧА>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, с которым нужно синхронизировать локальную директорию.
   - `<ENDPOINT_URL>` — должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     
   - `--sse-c AES256` — указывает режим шифрования [SSE-C](../../../concepts/encryption#s3-concepts-encryption-process-sse-c) загружаемых объектов: объекты шифруются ключом, который вы передаете в запросе. Нужно указывать вместе с `--sse-c-key`. Запросы с SSE-C выполняются только по HTTPS, поэтому используйте эндпоинт с протоколом `https://`.

     <warn>

     
     Ключ шифрования не хранится в сервисе VK Object Storage. При потере ключа восстановить данные невозможно.
     

     </warn>

   - `--sse-c-key fileb://<ФАЙЛ_КЛЮЧА>` — ключ шифрования для SSE-C. `<ФАЙЛ_КЛЮЧА>` — путь к файлу с ключом длиной 256 бит. AWS CLI самостоятельно закодирует ключ в Base64 и передаст его хеш MD5.

   
   
   </tabpanel>
   </tabs>

   <details>
   <summary>Пример команды обновления бакета в соответствии с локальной директорией</summary>


   Пример команды:

   ```console
   aws s3 sync . s3://example-bucket --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```
   

   Пример ответа:

   ```console
   upload: .\my-file.svg to s3://example-bucket/my-file.svg
   ```

   
   </details>

</tabpanel>
</tabs>

## Удаление бакета {params[number=1.6;position=prefix;anchor=s3-instructions-manage-bucket-delete]}


<warn>


Бакет с классом хранения Backup удалить нельзя. Удалить содержащиеся в нем объекты можно через сервис резервного копирования.

</warn>

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



Это групповая операция: при необходимости можно удалить сразу несколько бакетов, выбрав их с помощью флажков.

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. [Удалите объекты](../../objects/manage-object#s3-instructions-manage-object-delete) из бакета, который нужно удалить, если этого не было сделано ранее.
1. Удалите бакет одним из способов:

   - Нажмите ![ ](../../../assets/more-icon.svg "inline") для нужного бакета и выберите пункт **Удалить**.
   - Выберите бакет с помощью флажка, затем нажмите кнопку ![trash-icon](../../../assets/trash-icon.svg "inline") **Удалить**.

1. Подтвердите удаление.

</tabpanel>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. В консоли выполните команду:

   ```console
   aws s3 rb s3://<ИМЯ_БАКЕТА> --force --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - (Опционально) `force` — удаляет бакет и все объекты в нем. Без этого параметра бакет будет удален, только если не содержит объектов.
   - `<ENDPOINT_URL>` — домен сервиса VK Object Storage, должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.

     

   <details>
   <summary>Пример команды удаления бакета и всех объектов в нем</summary>


   Пример команды:

   ```console
   aws s3 rb s3://example-bucket --force --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```
   

   Пример ответа:

   ```console
   delete: s3://example-bucket/images/picture-1.jpg
   delete: s3://example-bucket/images/picture-2.jpg
   delete: s3://example-bucket/input/
   remove_bucket: example-bucket
   ```

   
   </details>

Описание всех параметров команды удаления бакета доступно в [официальной документации AWS CLI](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/rb.html).

</tabpanel>
</tabs>
