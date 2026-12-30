# Политика доступа {params[number=1;position=prefix;anchor=s3-instructions-bucket-policy]}

VK Object Storage позволяет настраивать доступ к [бакету](../../../concepts/about#s3-concepts-about-bucket) и [объектам](../../../concepts/about#s3-concepts-about-object) с помощью [политики доступа](../../../concepts/access/bucket-policy#s3-concepts-bucket-policy).

<info>


Чтобы управлять политиками доступа бакета с помощью Terraform, сначала [включите политики доступа](#s3-instructions-bucket-policy-enable-and-disable) в личном кабинете.

</info>

## Включение и отключение политики доступа {params[number=1.1;position=prefix;anchor=s3-instructions-bucket-policy-enable-and-disable]}


1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет VK Cloud.


1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите ![more-icon](../../../assets/more-icon.svg "inline") для нужного бакета и выберите пункт **Настройки**.
1. Перейдите во вкладку **Политики доступа**.
1. Нажмите кнопку **Редактировать Bucket Policy**.
1. Включите или отключите политики доступа.

## Включение и отключение ACL {params[number=1.2;position=prefix;anchor=s3-instructions-bucket-acl-enable-and-disable]}


1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет VK Cloud.


1. [Выберите проект](../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите ![more-icon](../../../assets/more-icon.svg "inline") для нужного бакета и выберите пункт **Настройки**.
1. Перейдите во вкладку **Политики доступа**.
1. Нажмите кнопку **Редактировать Ownership control ACL**.
1. Включите или выключите опцию **Списки управления доступом (ACL)**.

## Запрос текущей конфигурации политики доступа {params[number=1.3;position=prefix;anchor=s3-instructions-bucket-policy-view]}

1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. Получите конфигурацию с помощью команды:

   ```console
   aws s3api get-bucket-policy \
     --bucket <ИМЯ_БАКЕТА> \
     --query Policy \
     --output text \
     --endpoint <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого необходимо получить конфигурацию политики доступа.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](/ru/tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.
     

## Установка новой конфигурации политики доступа {params[number=1.4;position=prefix;anchor=s3-instructions-bucket-policy-setup]}

<warn>



Установка новой [конфигурации](../../../concepts/static-site-hosting#s3-concepts-static-site-hosting-config) перезаписывает существующую. Чтобы изменить параметры уже существующей конфигурации, [отредактируйте](#s3-instructions-bucket-policy-edit) ее.

</warn>

1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. Создайте новый файл конфигурации `<КОНФИГУРАЦИЯ>.json`.
1. В файле укажите [конфигурацию](../../../concepts/access/bucket-policy#s3-concepts-bucket-policy-config) политики доступа.
1. Загрузите новую конфигурацию с помощью команды:

   ```console
   aws s3api put-bucket-policy \
     --bucket <ИМЯ_БАКЕТА> \
     --policy=file://<КОНФИГУРАЦИЯ>.json
     --endpoint <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого необходимо установить конфигурацию политики доступа.
   - `<КОНФИГУРАЦИЯ>` — имя файла конфигурации политики доступа в формате JSON.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](/ru/tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.
     

## Редактирование конфигурации политики доступа {params[number=1.5;position=prefix;anchor=s3-instructions-bucket-policy-edit]}

1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. Сохраните конфигурацию локально в файл `<КОНФИГУРАЦИЯ>.json` с помощью команды:

   ```console
   aws s3api get-bucket-policy \
     --bucket <ИМЯ_БАКЕТА> \
     --query Policy \
     --output text \
     --endpoint <ENDPOINT_URL> \
     > <КОНФИГУРАЦИЯ>.json
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого необходимо отредактировать конфигурацию политики доступа.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](/ru/tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.
     
   - `<КОНФИГУРАЦИЯ>` — имя файла конфигурации политики доступа в формате JSON.

1. Внесите необходимые изменения в файл `<КОНФИГУРАЦИЯ>.json`. При необходимости задайте другие параметры [конфигурации](../../../concepts/access/bucket-policy#s3-concepts-bucket-policy-config).
1. Установите новую конфигурацию:

   ```shell
   aws s3api put-bucket-policy \
     --bucket <ИМЯ_БАКЕТА> \
     --policy=file://<КОНФИГУРАЦИЯ>.json
     --endpoint <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого необходимо установить конфигурацию политики доступа.
   - `<КОНФИГУРАЦИЯ>` — имя файла конфигурации политики доступа в формате JSON.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](/ru/tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.
     

## Удаление конфигурации политики доступа {params[number=1.6;position=prefix;anchor=s3-instructions-bucket-policy-delete]}

1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. Удалите конфигурацию с помощью команды:

   ```shell
   aws s3api delete-bucket-policy \
     --bucket <ИМЯ_БАКЕТА> \
     --endpoint <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого необходимо удалить конфигурацию политики доступа.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](/ru/tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.
     
