# Управление объектами в бакете {params[number=1;position=prefix;anchor=s3-instructions-manage-object]}

## Просмотр списка объектов {params[number=1.1;position=prefix;anchor=s3-instructions-manage-object-list]}

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>AWS CLI</tab>
<tab>Golang SDK</tab>
<tab>Python SDK</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите на имя бакета. Откроется список объектов в бакете.
1. (Опционально) Отсортируйте список по имени объекта, используя стрелки в заголовке соответствующего столбца.

   - Порядок при сортировке по возрастанию:  `A`–`Z` / `a`–`z` / `A`–`Я` / `а`–`я` / спецсимволы по возрастанию ASCII-значений / `0`–`9`.
   - Порядок при сортировке по убыванию:  `9`–`0` / спецсимволы по убыванию ASCII-значений / `я`–`а` / `Я`–`А` / `z`–`a` / `Z`–`A`.

   <warn>

   
   Сортировка действует не на весь список целиком, а только на ту его часть, которая выведена на экран.
   

   </warn>

</tabpanel>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. В консоли выполните команду:

   ```console
   aws s3 ls s3://<ИМЯ_БАКЕТА>/<ПУТЬ>/ --recursive --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя целевого бакета.
   - `<ПУТЬ>` — путь до директории. Укажите путь, чтобы вывести список объектов, расположенных в определенной директории. Пример: если у вас есть доступ только к объектам, расположенным в определенной директории.
   - `--recursive` — параметр, при использовании которого команда выполнится для всех объектов, расположенных в бакете или в указанной директории.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   <details>
   <summary>Пример команды просмотра списка объектов</summary>


   Пример команды:
 
   ```console
   aws s3 ls s3://my-bucket --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```
   

   Пример ответа:

   ```console
                                PRE folder/
   2023-09-27 11:45:05     421326 picture-1.jpg
   2023-09-27 11:47:37       2713 picture-2.png
   2023-09-27 11:48:37       2662 picture-3.png
   2023-09-27 10:31:02      48314 picture-4.png
   2023-09-27 11:48:56        361 delete-picture.png
   ```

   
   </details>

Описание доступных параметров для команды просмотра списка объектов — в [официальной документации AWS CLI](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3/ls.html).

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

   const vkCloudHotboxEndpoint = "https://hb.ru-msk.vkcloud-storage.ru"

   const defaultRegion = "ru-msk"

   func main() {
	   // Создание сессии
	   sess, _ := session.NewSession()

	   // Подключение к сервису VK Object Storage
	   svc := s3.New(sess, aws.NewConfig().WithEndpoint(vkCloudHotboxEndpoint).WithRegion(defaultRegion))

	   bucket := "gobucket"
	   // получение списка объектов в бакете
	   result, err := svc.ListObjectsV2(&s3.ListObjectsV2Input{
		   Bucket: aws.String(bucket),
	   })
	   if err != nil {
		   log.Fatalf("Unable to list items in bucket %q, %v", bucket, err)
	   } else {
         // итерирование по объектам
		   for _, item := range result.Contents {
			log.Printf("Object: %s, size: %d\n", aws.StringValue(item.Key), aws.Int64Value(item.Size))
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
   

   Команда `ListObjectsV2` подробно описана в [официальной документации к библиотеке aws-sdk-go](https://docs.aws.amazon.com/sdk-for-go/api/service/s3/#S3.ListObjectsV2).

</tabpanel>
<tabpanel>



1. Установите и настройте [SDK](../../../connect/s3-sdk#s3-connect-sdk) для Python, если он еще не установлен.
1. Добавьте [реквизиты подключения](../../../connect/s3-sdk#s3-connect-sdk) к VK Object Storage в переменные окружения или конфигурационный файл, если этого не было сделано ранее.
1. Добавьте код в свой проект:

   ```python
   import boto3
   session = boto3.session.Session()
   s3_client = session.client(service_name='s3',endpoint_url='https://hb.ru-msk.vkcloud-storage.ru')

   test_bucket_name = 'boto3-test-bucket-name'

   for key in s3_client.list_objects(Bucket=test_bucket_name) ['Contents']:
   print(key['Key'])
   ```
   

   Значение переменной `endpoint_url` должно соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

   - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
   - `https://hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.
   

   Команда `list_object` подробно описана в [официальной документации к библиотеке boto3](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3.html?highlight=delete_objects#S3.Client.list_objects).

</tabpanel>
</tabs>

## Просмотр версий объектов {params[number=1.2;position=prefix;anchor=s3-instructions-manage-object-list-versions]}

Если для бакета включено [версионирование](../../../concepts/versioning#s3-concepts-versioning), вы можете просмотреть все версии объектов, включая [маркеры удаления](../../../concepts/versioning#s3-concepts-versioning-delete-marker).

<tabs>
<tablist>
<tab>Личный кабинет</tab>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите на имя бакета.
1. Включите опцию **Показать версии объектов**.

   В списке объектов появятся все версии объектов, а в столбце **ID версии** будет указан ее [идентификатор](../../../concepts/versioning#s3-concepts-versioning-version-id).

</tabpanel>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. В консоли выполните команду:

   ```console
   aws s3api list-object-versions \
      --bucket <ИМЯ_БАКЕТА> \
      --prefix <ПУТЬ> \
      --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, версии объектов которого нужно просмотреть.
   - (Опционально) `--prefix` — префикс ключа, по которому нужно отфильтровать объекты. Например: `image/`, `pre/`, `image/photo`.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   <details>
   <summary>Пример команды и ответа</summary>


   Пример команды:

   ```console
   aws s3api list-object-versions \
      --bucket my-bucket \
      --prefix folder/ \
      --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```
   

   Пример ответа:

   ```json
   {
       "Versions": [
           {
               "ETag": "\"ab5083fd8cd77246da821f42f90a5761\"",
               "Size": 13204976,
               "StorageClass": "STANDARD",
               "Key": "folder/my-object.exe",
               "VersionId": "e6JxeTPO0MDl2VZOaWDHmveXbxxIkGic",
               "IsLatest": true,
               "LastModified": "2023-10-05T14:38:16+00:00"
           },
           {
               "ETag": "\"1efbf0a935e6f74ba1ca884a53194b46\"",
               "Size": 12984512,
               "StorageClass": "STANDARD",
               "Key": "folder/my-object.exe",
               "VersionId": "QUpfdndhfd8438MNFDNvssklpaTBGxxE",
               "IsLatest": false,
               "LastModified": "2023-09-27T11:48:56+00:00"
           }
       ],
       "DeleteMarkers": []
   }
   ```

   
   </details>

Описание всех параметров команды `list-object-versions` доступно в [официальной документации AWS CLI](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/s3api/list-object-versions.html).

</tabpanel>
</tabs>

## Просмотр свойств объекта {params[number=1.3;position=prefix;anchor=s3-instructions-manage-object-view]}
