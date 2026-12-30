# Восстановление удаленных объектов с помощью версионирования {params[number=1;position=prefix;anchor=versioning-restore]}

С помощью сервиса VK Object Storage можно защитить данные в бакете от случайного удаления и несанкционированного изменения. Для этого используется [версионирование](../../concepts/versioning#s3-concepts-versioning) — механизм, который сохраняет все версии объекта при его перезаписи или удалении. Если объект удален по ошибке, его можно восстановить из предыдущей версии.

Версионирование также помогает защититься от ransomware-атак: даже если злоумышленник зашифрует или удалит данные, оригинальные версии останутся доступны в бакете.

Для примера далее используются следующие данные:

- Имя бакета — `versioning-test-bucket`.
- Ключ объекта — `report.txt`.
- Имя хоста для подключения — `https://hb.ru-msk.vkcloud-storage.ru` (для региона Москва).

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=versioning-restore-prepare]}

1. Создайте аккаунт для сервиса VK Object Storage, если это еще не сделано:
   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
   1. Перейдите в раздел **Object Storage** → **Аккаунты**.
   1. Нажмите кнопку **Добавить аккаунт** или **Добавить**.
   1. Задайте имя аккаунта.
   1. Нажмите кнопку **Создать**.
   1. В открывшемся окне скопируйте и сохраните идентификатор ключа доступа (**Access Key ID**) и секретный ключ (**Secret Key**).

      <warn>

      
      После закрытия окна восстановить секретный ключ будет невозможно. Если ключ утерян, создайте новый.
      

      </warn>

1. Убедитесь, что [AWS CLI](../../../../tools-for-using-services/cli/aws-cli) установлен и настроен для работы с созданным аккаунтом VK Object Storage.
1. [Создайте](../../instructions/buckets/create-bucket#s3-instructions-create-bucket) бакет с именем `versioning-test-bucket`.

## 1. Включите версионирование бакета {params[number=1.2;position=prefix;anchor=versioning-restore-step1]}

Включите версионирование для бакета `versioning-test-bucket`, выполнив команду:

```console
aws s3api put-bucket-versioning \
  --bucket versioning-test-bucket \
  --versioning-configuration Status=Enabled \
  --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
```

После включения версионирования все операции загрузки, перезаписи и удаления объектов в бакете будут сохранять предыдущие версии. Каждой версии присваивается уникальный идентификатор (`VersionId`).

<info>


Версионирование применяется ко всем объектам в бакете. Все версии объектов тарифицируются и занимают место в хранилище. Для контроля над объемом хранимых данных настройте правила жизненного цикла.

</info>

## 2. Загрузите тестовый объект в бакет {params[number=1.3;position=prefix;anchor=versioning-restore-step2]}

1. Создайте текстовый файл `report.txt` и загрузите его в бакет:

    ```console
    echo "Version 1" > report.txt
    aws s3 cp report.txt s3://versioning-test-bucket/report.txt --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```
    

1. Перезапишите объект, загрузив новую версию файла:

    ```console
    echo "Version 2" > report.txt
    aws s3 cp report.txt s3://versioning-test-bucket/report.txt --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```
    

1. Проверьте, что в бакете сохранены обе версии объекта:

    ```console
    aws s3api list-object-versions \
    --bucket versioning-test-bucket \
    --prefix report.txt \
    --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```
    

    <details>
    <summary>Пример вывода команды</summary>


    ```json
    {
        "Versions": [
            {
                "VersionId": "1234567890.abcdef",
                "Key": "report.txt",
                "LastModified": "2024-01-15T10:30:00.000Z",
                "IsLatest": true,
                "Size": 10
            },
            {
                "VersionId": "0987654321.fedcba",
                "Key": "report.txt",
                "LastModified": "2024-01-15T10:25:00.000Z",
                "IsLatest": false,
                "Size": 10
            }
        ]
    }
    ```

    
    </details>

Сохраните идентификатор версии (`VersionId`) нужной версии объекта — он понадобится для восстановления.

## 3. Удалите объект и проверьте создание маркера удаления {params[number=1.4;position=prefix;anchor=versioning-restore-step3]}

1. Удалите объект из бакета:

    ```console
    aws s3 rm s3://versioning-test-bucket/report.txt --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```
    

    При включенном версионировании обычное удаление объекта не удаляет его физически. Вместо этого создается [маркер удаления](../../concepts/versioning#s3-concepts-versioning-delete-marker), который помечает объект как удаленный.

1. Проверьте, что маркер удаления создан:

    ```console
    aws s3api list-object-versions \
    --bucket versioning-test-bucket \
    --prefix report.txt \
    --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```
    

    <details>
    <summary>Пример вывода команды</summary>


    ```json
    {
        "DeleteMarkers": [
            {
                "VersionId": "delete-marker-123",
                "Key": "report.txt",
                "LastModified": "2024-01-15T10:35:00.000Z",
                "IsLatest": true
            }
        ],
        "Versions": [
            {
                "VersionId": "1234567890.abcdef",
                "Key": "report.txt",
                "LastModified": "2024-01-15T10:30:00.000Z",
                "IsLatest": false,
                "Size": 10
            },
            {
                "VersionId": "0987654321.fedcba",
                "Key": "report.txt",
                "LastModified": "2024-01-15T10:25:00.000Z",
                "IsLatest": false,
                "Size": 10
            }
        ]
    }
    ```

    
    </details>

1. Убедитесь, что объект недоступен при обычном запросе:

    ```console
    aws s3 ls s3://versioning-test-bucket/report.txt --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```
    

## 4. Восстановите удаленный объект {params[number=1.5;position=prefix;anchor=versioning-restore-step4]}

1. Для восстановления объекта скопируйте нужную версию из бакета, указав ее идентификатор с помощью параметра `--version-id`:

    ```console
    aws s3 cp s3://versioning-test-bucket/report.txt restored_report.txt \
    --version-id <ID_ВЕРСИИ> \
    --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```
    

    Здесь `<ID_ВЕРСИИ>` — идентификатор версии объекта, полученный из вывода команды `list-object-versions`.

1. Проверьте содержимое восстановленного файла:

    ```console
    cat restored_report.txt
    ```

1. Скопируйте нужную версию обратно в бакет, чтобы восстановить объект непосредственно в бакете (сделать восстановленную версию текущей):

    ```console
    aws s3 cp s3://versioning-test-bucket/report.txt s3://versioning-test-bucket/report.txt \
    --version-id <ID_ВЕРСИИ> \
    --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```
    

## 5. Настройте автоматическую очистку старых версий {params[number=1.6;position=prefix;anchor=versioning-restore-step5]}

При длительном использовании версионирования количество версий объектов растет, что увеличивает затраты на хранение. Для автоматического удаления устаревших объектов настройте [правила жизненного цикла](../../concepts/lifecycle#s3-concepts-lifecycle-config) для бакета.

1. Создайте файл `lifecycle.json` с конфигурацией жизненного цикла:

    ```json
    {
    "Rules": [
        {
        "ID": "Expire old objects",
        "Status": "Enabled",
        "Filter": {
            "Prefix": ""
        },
        "NoncurrentVersionExpiration": {
            "NoncurrentDays": 30,
            "NewerNoncurrentVersions": 50
        }
        }
    ]
    }
    ```

    Здесь:

    - `NoncurrentDays` — количество дней, в течение которых хранится неактуальная версия объекта, после чего эта версия удаляется.
    - `NewerNoncurrentVersions` — количество хранимых неактуальных версий объекта. При достижении указанного лимита, старые версии объекта будут удаляться автоматически. При использовании совместно с `NoncurrentDays` удаление неактуальной версии выполнится только при достижении обоих лимитов.

1. Примените конфигурацию жизненного цикла к бакету:

    ```console
    aws s3api put-bucket-lifecycle-configuration \
    --bucket versioning-test-bucket \
    --lifecycle-configuration file://lifecycle.json \
    --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```
    

1. Проверьте, что конфигурация применена:

    ```console
    aws s3api get-bucket-lifecycle-configuration \
    --bucket versioning-test-bucket \
    --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
    ```
    

## 6. Проверьте работоспособность {params[number=1.7;position=prefix;anchor=versioning-restore-check]}

1. Убедитесь, что восстановленный объект доступен в бакете:

   ```console
   aws s3 ls s3://versioning-test-bucket/report.txt --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```
   

1. Скачайте объект и проверьте его содержимое:

   ```console
   aws s3 cp s3://versioning-test-bucket/report.txt downloaded_report.txt --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   cat downloaded_report.txt
   ```
   

   Содержимое файла должно соответствовать восстановленной версии.

1. Убедитесь, что конфигурация жизненного цикла применена:

   ```console
   aws s3api get-bucket-lifecycle-configuration \
     --bucket versioning-test-bucket \
     --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
   ```
   

## Удалите неиспользуемые ресурсы {params[number=1.8;position=prefix;anchor=versioning-restore-delete]}

Созданные ресурсы [тарифицируются](../../tariffication#s3-tariffication). Если они вам больше не нужны:

1. [Удалите объекты](../../instructions/objects/manage-object#s3-instructions-manage-object-delete)  из бакета, включая все версии объектов и Delete Markers.
1. [Удалите бакет](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete).