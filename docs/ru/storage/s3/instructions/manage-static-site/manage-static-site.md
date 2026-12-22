# Хостинг статических сайтов {params[number=1;position=prefix;anchor=s3-instructions-manage-static-site]}

VK Object Storage позволяет использовать [бакет](../../concepts/about#s3-concepts-about-bucket) для [хостинга статического сайта](../../concepts/static-site-hosting#s3-concepts-static-site-hosting).

## Получить конфигурацию статического сайта {params[number=1.1;position=prefix;anchor=s3-instructions-manage-static-site-view]}

1. Установите и настройте [AWS CLI](../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. Получите конфигурацию с помощью команды:

   ```console
   aws s3api get-bucket-website --bucket <ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого необходимо получить конфигурацию статического сайта.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.
     

## Установка новой конфигурации статического сайта {params[number=1.2;position=prefix;anchor=s3-instructions-manage-static-site-setup]}

<warn>



Установка новой [конфигурации](../../concepts/static-site-hosting#s3-concepts-static-site-hosting-config) перезаписывает существующую. Чтобы изменить параметры уже существующей конфигурации, [отредактируйте](#s3-instructions-manage-static-site-edit) ее.

</warn>

1. Установите и настройте [AWS CLI](../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. [Создайте](../buckets/create-bucket#s3-instructions-create-bucket) новый бакет.
1. [Установите](../access-management/acl#s3-instructions-object-acl-add-preset) для бакета конфигурацию ACL `public-read`, если этого не было сделано ранее. Это необходимо для публичного доступа к объектам, иначе запросы будут завершаться ошибкой `403`.
1. Создайте новый файл конфигурации `<КОНФИГУРАЦИЯ>.json`.
1. В файле укажите [конфигурацию](../../concepts/static-site-hosting#s3-concepts-static-site-hosting-config) статического сайта.
1. Загрузите новую конфигурацию с помощью команды:

   ```console
   aws s3api put-bucket-website --bucket <ИМЯ_БАКЕТА> --website-configuration file://<КОНФИГУРАЦИЯ>.json --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого необходимо установить конфигурацию статического сайта.
   - `<КОНФИГУРАЦИЯ>` — имя файла конфигурации статического сайта в формате JSON.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.
     

1. Перейдите на страницу статического сайта:

   ```text
   https://<ИМЯ_БАКЕТА>.hb-website.<ENDPOINT_HOSTNAME>/<PREFIX>
   ```


   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого была установлена конфигурация статического сайта;


   - `<ENDPOINT_HOSTNAME>` — имя хоста сервиса VK Object Storage, должно соответствовать [региону](/ru/tools-for-using-services/account/concepts/regions) аккаунта:

     - `hb.vkcloud-storage.ru` или `hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
     - `hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.
     
   - `<PREFIX>` — префикс ключа объекта индексной страницы. Может быть пустым.

## Редактирование конфигурации статического сайта {params[number=1.3;position=prefix;anchor=s3-instructions-manage-static-site-edit]}

1. Установите и настройте [AWS CLI](../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. Сохраните конфигурацию локально в файл `<КОНФИГУРАЦИЯ>.json` с помощью команды:

   ```console
   aws s3api get-bucket-website --bucket <ИМЯ_БАКЕТА> --output json --endpoint-url <ENDPOINT_URL> > <КОНФИГУРАЦИЯ>.json
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого необходимо отредактировать конфигурацию статического сайта.
   - `<КОНФИГУРАЦИЯ>` — имя файла конфигурации статического сайта в формате JSON.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.
     

1. Внесите необходимые изменения в файл `<КОНФИГУРАЦИЯ>.json`. При необходимости задайте другие параметры [конфигурации](../../concepts/static-site-hosting#s3-concepts-static-site-hosting-config).
1. Установите новую конфигурацию:

   ```shell
   aws s3api put-bucket-website --bucket <ИМЯ_БАКЕТА> --website-configuration file://<КОНФИГУРАЦИЯ>.json --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого необходимо установить конфигурацию статического сайта.
   - `<КОНФИГУРАЦИЯ>` — имя файла конфигурации статического сайта в формате JSON.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.
     


## Удаление конфигурации статического сайта {params[number=1.4;position=prefix;anchor=s3-instructions-manage-static-site-delete]}

1. Установите и настройте [AWS CLI](../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. Удалите конфигурацию с помощью команды:

   ```shell
   aws s3api delete-bucket-website --bucket <ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого необходимо удалить конфигурацию статического сайта.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.
     
