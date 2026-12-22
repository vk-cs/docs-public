# Списки управления доступом {params[number=1;position=prefix;anchor=s3-instructions-acl]}

## Получение ACL бакета {params[number=1.1;position=prefix;anchor=s3-instructions-bucket-acl-view]} 

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если этого не было сделано ранее.
1. В консоли выполните команду:

   ```console
   aws s3api get-bucket-acl --bucket <ИМЯ_БАКЕТА> --endpoint-url <ENDPOINT_URL>
   ```
   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, ACL которого нужно получить.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   <details>
   <summary>Пример команды</summary>


   Пример команды вывода ACL бакета `kuber_backup`:

   ```console
   aws s3api get-bucket-acl --output text --no-cli-pager --bucket kuber_backup --endpoint-url https://hb.vkcloud-storage.ru
   ```
   
   </details>

   Полная информация о команде `get-bucket-acl` доступна на [сайте разработчика](https://docs.aws.amazon.com/cli/latest/reference/s3api/get-bucket-acl.html).

</tabpanel>
<tabpanel>



Воспользуйтесь методом `GET /?acl` [REST API сервиса](../../../api/acl#api-spec-s3-get-bucket-acl).

</tabpanel>
</tabs>

## Получение ACL объекта {params[number=1.2;position=prefix;anchor=s3-instructions-object-acl-view]} 

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. В консоли выполните команду:

   ```console
   aws s3api get-object-acl --bucket <ИМЯ_БАКЕТА> --key <КЛЮЧ_ОБЪЕКТА> --version-id <ID_ВЕРСИИ> --endpoint-url <ENDPOINT_URL>
   ```
   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого нужно установить ACL.
   - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, включая путь до него.
   - (Опционально) `<ID_ВЕРСИИ>` — [идентификатор версии](../../../concepts/versioning#s3-concepts-versioning-version-id) объекта в бакете с [версионированием](../../../concepts/versioning#s3-concepts-versioning). Если параметр `--version-id` не указан, будет использована текущая версия.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   <details>
   <summary>Пример команды</summary>


   Пример команды вывода ACL для объекта `backups/keycloak/keycloak.tar.gz` в бакете `kuber_backup`:

   ```console
   aws s3api get-object-acl --output text --no-cli-pager --bucket kuber_backup --key backups/keycloak/keycloak.tar.gz --endpoint-url https://hb.vkcloud-storage.ru
   ```
   
   </details>

   Полная информация о команде `get-object-acl` доступна на [сайте разработчика](https://docs.aws.amazon.com/cli/latest/reference/s3api/get-object-acl.html).

</tabpanel>
<tabpanel>



Воспользуйтесь методом `GET /{object}?acl` [REST API сервиса](../../../api/acl#api-spec-s3-get-object-acl).

</tabpanel>
</tabs>

## Установка ACL для бакета {params[number=1.3;position=prefix;anchor=s3-instructions-bucket-acl-add]}

<info>



ACL для бакета не распространяются на ACL объекта.

</info>

### Установка конфигурации ACL для бакета {params[number=1.3.1;position=prefix;anchor=s3-instructions-bucket-acl-add-config]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. Подготовьте файл с [конфигурацией ACL](../../../api/acl#api-spec-s3-acl-request-body).
1. В консоли выполните команду:

   ```console
   aws s3api put-bucket-acl --bucket <ИМЯ_БАКЕТА>  --access-control-policy file://<ИМЯ_ФАЙЛА>.json --endpoint-url <ENDPOINT_URL>
   ```
   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого нужно установить ACL.
   - `<ИМЯ_ФАЙЛА>` — имя файла с конфигурацией ACL.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   <details>
   <summary>Пример команды</summary>


   Пример команды установки ACL для бакета `kuber_backup`:

   ```console
   aws s3api put-bucket-acl --output text --no-cli-pager --bucket kuber_backup --access-control-policy file://acl.json --endpoint-url https://hb.vkcloud-storage.ru
   ```

   Пример файла конфигурации ACL в формате JSON для выдачи прав на чтение (`READ`) метагруппе `AllUsers`:

   ```json
   {
      "Owner": {
         "ID": "owner-canonical-id",
         "DisplayName": "owner-display-name"
      },
      "Grants": [
         {
            "Grantee": {
                "Type": "Group",
                "URI": "http://acs.amazonaws.com/groups/global/AllUsers"
            },
            "Permission": "READ"
         }
      ]
   }
   ```
   
   </details>

   Полная информация о команде `put-bucket-acl` доступна на [сайте разработчика](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-bucket-acl.html).

</tabpanel>
<tabpanel>



Воспользуйтесь методом `PUT /?acl` [REST API сервиса](../../../api/acl#api-spec-s3-put-bucket-acl).

</tabpanel>
</tabs>

### Установка предопределенного ACL для бакета {params[number=1.3.2;position=prefix;anchor=s3-instructions-bucket-acl-add-preset]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. Выполните команду:

   ```console
   aws s3api put-bucket-acl \
       --bucket <ИМЯ_БАКЕТА> \
       --acl <ПРЕДОПРЕДЕЛЕННЫЙ_ACL> \
       --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого нужно установить ACL.
   - `<ПРЕДОПРЕДЕЛЕННЫЙ_ACL>` — название [стандартного ACL](../../../concepts/access/s3-acl#s3-concepts-acl-pre-set), который нужно установить для бакета.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

</tabpanel>
<tabpanel>



Воспользуйтесь методом `PUT /?acl` [REST API сервиса](../../../api/acl#api-spec-s3-put-bucket-acl).

</tabpanel>
</tabs>

### Установка отдельных разрешений ACL для бакета {params[number=1.3.3;position=prefix;anchor=s3-instructions-bucket-acl-add-permission]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. Выполните команду:

   ```console
   aws s3api put-bucket-acl \
       --bucket <ИМЯ_БАКЕТА> \
       --<ВИД_РАЗРЕШЕНИЯ> <ПОЛУЧАТЕЛЬ_РАЗРЕШЕНИЯ> \
       --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, для которого нужно установить ACL.
   - `<ВИД_РАЗРЕШЕНИЯ>` — доступны следующие варианты:

     - `grant-read` — для бакета будет установлено [разрешение](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `READ`.
     - `grant-write` — для бакета будет установлено [разрешение](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `WRITE`.
     - `grant-read-acp` — для бакета будет установлено [разрешение](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `READ_ACP`.
     - `grant-write-acp` — для бакета будет установлено [разрешение](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `WRITE_ACP`.
     - `grant-full-control` — для бакета будет установлено [разрешение](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `FULL_CONTROL`.
      
   - `<ПОЛУЧАТЕЛЬ_РАЗРЕШЕНИЯ>` — [получатель](../../../concepts/access/s3-acl#s3-concepts-acl-permittees), которому будет предоставлено разрешение для бакета:

     - `id=<ID_ПРОЕКТА>` — ID проекта;
     - `emailaddress=<PID_ПРОЕКТА>` — PID проекта;
     - `uri=http://acs.amazonaws.com/groups/global/AuthenticatedUsers` — метагруппа `AuthenticatedUsers`;
     - `uri=http://acs.amazonaws.com/groups/global/AllUsers` — метагруппа `AllUsers`.

   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   <details>
   <summary>Пример команды</summary>


   Пример команды выдачи прав на чтение (`READ`) метагруппе `AllUsers` для бакета `kuber_backup`:

   ```console
   aws s3api put-bucket-acl --bucket kuber_backup --grant-read uri=http://acs.amazonaws.com/groups/global/AllUsers --endpoint-url https://hb.vkcloud-storage.ru
   ```
   
   </details>

</tabpanel>
<tabpanel>



Воспользуйтесь методом `PUT /?acl`[REST API сервиса](../../../api/acl#api-spec-s3-put-bucket-acl).

</tabpanel>
</tabs>

## Установка ACL для объекта {params[number=1.4;position=prefix;anchor=s3-instructions-object-acl-add]}

### Установка конфигурации ACL для объекта {params[number=1.4.1;position=prefix;anchor=s3-instructions-object-acl-add-config]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. Подготовьте файл с [конфигурацией ACL](../../../api/acl#api-spec-s3-acl-request-body).
1. В консоли выполните команду:

   ```console
   aws s3api put-object-acl --bucket <ИМЯ_БАКЕТА> --key <КЛЮЧ_ОБЪЕКТА> --access-control-policy file://<ИМЯ_ФАЙЛА>.json --version-id <ID_ВЕРСИИ> --endpoint-url <ENDPOINT_URL>
   ```
   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, в котором расположен объект.
   - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, для которого нужно установить ACL, включая путь до него.
   - `<ИМЯ_ФАЙЛА>` — имя файла с конфигурацией ACL.
   - (Опционально) `<ID_ВЕРСИИ>` — [идентификатор версии](../../../concepts/versioning#s3-concepts-versioning-version-id) объекта в бакете с [версионированием](../../../concepts/versioning#s3-concepts-versioning). Если параметр `--version-id` не указан, будет использована текущая версия.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   <details>
   <summary>Пример команды</summary>


   Пример команды установки ACL для объекта `backups/keycloak/keycloak.tar.gz` в бакете `kuber_backup`:

   ```console
   aws s3api put-object-acl --bucket kuber_backup --key backups/keycloak/keycloak.tar.gz --access-control-policy file://acl.json --endpoint-url https://hb.vkcloud-storage.ru
   ```

   Пример файла конфигурации ACL в формате JSON для выдачи прав на чтение (`READ`) всем авторизированным пользователям VK Object Storage во всех проектах VK Cloud:

   ```json
   {
      "Owner": {
         "ID": "owner-canonical-id",
         "DisplayName": "owner-display-name"
      },
      "Grants": [
         {
            "Grantee": {
                "Type": "Group",
                "URI": "http://acs.amazonaws.com/groups/global/AuthenticatedUsers"
            },
            "Permission": "READ"
         }
      ]
   }
   ```
   
   </details>

   Полная информация о команде `put-object-acl` доступна на [сайте разработчика](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-object-acl.html).

</tabpanel>
<tabpanel>



Воспользуйтесь методом `PUT /{object}?acl` [REST API сервиса](../../../api/acl#api-spec-s3-put-object-acl).

</tabpanel>
</tabs>

### Установка предопределенного ACL для объекта {params[number=1.4.2;position=prefix;anchor=s3-instructions-object-acl-add-preset]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. Выполните команду:

   ```console
   aws s3api put-object-acl \
     --bucket <ИМЯ_БАКЕТА> \
     --key <КЛЮЧ_ОБЪЕКТА> \
     --acl <ПРЕДОПРЕДЕЛЕННЫЙ_ACL> \
     --version-id <ID_ВЕРСИИ> \
     --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, в котором расположен объект.
   - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, для которого нужно установить ACL, включая путь до него.
   - `<ПРЕДОПРЕДЕЛЕННЫЙ_ACL>` — название [стандартного ACL](../../../concepts/access/s3-acl#s3-concepts-acl-pre-set), который нужно установить для объекта.
   - (Опционально) `<ID_ВЕРСИИ>` — [идентификатор версии](../../../concepts/versioning#s3-concepts-versioning-version-id) объекта в бакете с [версионированием](../../../concepts/versioning#s3-concepts-versioning). Если параметр `--version-id` не указан, будет использована текущая версия.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

</tabpanel>
<tabpanel>



Воспользуйтесь методом `PUT /{object}?acl` [REST API сервиса](../../../api/acl#api-spec-s3-put-object-acl).

</tabpanel>
</tabs>

### Установка отдельных разрешений ACL для объекта {params[number=1.4.3;position=prefix;anchor=s3-instructions-object-acl-add-permission]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>API</tab>
</tablist>
<tabpanel>



1. Установите и настройте [AWS CLI](../../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
1. Выполните команду:

   ```console
   aws s3api put-object-acl \
     --endpoint-url <ENDPOINT_URL> \
     --bucket <ИМЯ_БАКЕТА> \
     --key <КЛЮЧ_ОБЪЕКТА> \
     --version-id <ID_ВЕРСИИ> \
     <ВИД_РАЗРЕШЕНИЯ> <ПОЛУЧАТЕЛЬ_РАЗРЕШЕНИЯ>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, в котором расположен объект.
   - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, для которого нужно установить ACL, включая путь до него.
   - `<ВИД_РАЗРЕШЕНИЯ>` — доступны следующие варианты:

     - `grant-read` — для объекта будет установлено [разрешение](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `READ`.
     - `grant-write` — для объекта будет установлено [разрешение](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `WRITE`.
     - `grant-read-acp` — для объекта будет установлено [разрешение](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `READ_ACP`.
     - `grant-write-acp` — для объекта будет установлено [разрешение](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `WRITE_ACP`.
     - `grant-full-control` — для объекта будет установлено [разрешение](../../../concepts/access/s3-acl#s3-concepts-acl-permissions) `FULL_CONTROL`.

   - `<ПОЛУЧАТЕЛЬ_РАЗРЕШЕНИЯ>` — [получатель](../../../concepts/access/s3-acl#s3-concepts-acl-permittees), которому будет предоставлено разрешение для объекта:

     - `id=<ID_ПРОЕКТА>` — ID проекта;
     - `emailaddress=<PID_ПРОЕКТА>` — PID проекта;
     - `uri=http://acs.amazonaws.com/groups/global/AuthenticatedUsers` — метагруппа `AuthenticatedUsers`;
     - `uri=http://acs.amazonaws.com/groups/global/AllUsers` — метагруппа `AllUsers`.

   - (Опционально) `<ID_ВЕРСИИ>` — [идентификатор версии](../../../concepts/versioning#s3-concepts-versioning-version-id) объекта в бакете с [версионированием](../../../concepts/versioning#s3-concepts-versioning). Если параметр `--version-id` не указан, будет использована текущая версия.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

   <details>
   <summary>Пример команды</summary>


   Пример команды выдачи прав на чтение (`READ`) метагруппе `AllUsers` для объекта `keycloak.tar.gz` бакета `kuber_backup`:

   ```console
   aws s3api put-object-acl --endpoint-url https://hb.vkcloud-storage.ru --bucket kuber_backup --key backups/keycloak/keycloak.tar.gz --grant-read uri=http://acs.amazonaws.com/groups/global/AllUsers
   ```
   
   </details>

</tabpanel>
<tabpanel>



Воспользуйтесь методом `PUT /{object}?acl` [REST API сервиса](../../../api/acl#api-spec-s3-put-object-acl).

</tabpanel>
</tabs>
