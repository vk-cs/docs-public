# Миграция данных из AWS S3 в объектное хранилище VK Cloud {params[number=1;position=prefix;anchor=aws-s3-migration]}

С помощью сервиса VK Object Storage можно перенести данные из AWS S3, снизив затраты на хранение и уйдя привязки к поставщику (Vendor Lock-in). Миграция выполняется инструментами AWS CLI или rclone с последующей валидацией целостности данных и переключением приложений на новый эндпоинт.

Для примера далее используются следующие данные:

- **Источник:** бакет `my-aws-bucket` в AWS S3, регион `us-east-1`.
- **Назначение:** бакет `my-vk-bucket` в VK Object Storage, регион `ru-msk`.
- **Профиль AWS CLI для источника:** `aws-source`.
- **Профиль AWS CLI для назначения:** `vk-dest`.
- **Эндпоинт VK Object Storage:** `https://hb.ru-msk.vkcloud-storage.ru`.

Замените тестовые значения на ваши реальные данные.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=aws-s3-migration-prepare]}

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
1. (Опционально) Установите [rclone](https://rclone.org/install/), если планируется использовать его для миграции вместо AWS CLI.

## 1. Выберите стратегию миграции {params[number=1.2;position=prefix;anchor=aws-s3-migration-strategy]}

Доступны две стратегии миграции:

- **Big Bang** — полный перенос данных за один проход с последующим переключением всех приложений на новый эндпоинт. Подходит для небольших объемов данных или систем с допустимым окном простоя. Все изменения в исходном бакете после начала миграции нужно переносить повторно.
- **Поэтапная миграция (Dual write)** — приложения параллельно пишут данные в оба хранилища, а фоновый процесс переносит исторические данные. После завершения переноса приложения переключаются на VK Object Storage. Подходит для систем без допустимого простоя и больших объемов данных.

<info>


При поэтапной миграции приложения должны поддерживать запись в два хранилища одновременно. Если это невозможно — используйте стратегию Big Bang.

</info>

Далее рассматривается миграция по стратегии Big Bang с помощью `aws s3 sync`. Для поэтапной миграции используйте тот же инструмент, но запускайте синхронизацию повторно до полного переключения приложений.

## 2. Настройте профили AWS CLI для источника и назначения {params[number=1.3;position=prefix;anchor=aws-s3-migration-profiles]}

Для миграции с помощью `aws s3 sync` потребуются два профиля AWS CLI: один для чтения из AWS S3, другой для записи в VK Object Storage.

1. Настройте профиль `aws-source` для доступа к AWS S3, если он еще не настроен:

   ```console
   aws configure --profile aws-source
   ```

   Задайте значения:

   - `AWS Access Key ID` — ключ доступа к AWS S3.
   - `AWS Secret Access Key` — секретный ключ AWS S3.
   - `Default region name` — регион AWS S3, например `us-east-1`.
   - `Default output format` — `json`.

1. Настройте профиль `vk-dest` для доступа к VK Object Storage:

   ```console
   aws configure --profile vk-dest
   ```

   Задайте значения:

   - `AWS Access Key ID` — сохраненный ранее идентификатор ключа (**Access Key ID**) аккаунта VK Object Storage.
   - `AWS Secret Access Key` — сохраненный ранее секретный ключ (**Secret Key**) аккаунта VK Object Storage.
   - `Default region name` — `ru-msk`.
   - `Default output format` — `json`.

1. Проверьте доступ к обоим хранилищам:

   ```console
   aws s3 ls --profile aws-source
   aws s3 ls --endpoint-url https://hb.ru-msk.vkcloud-storage.ru --profile vk-dest
   ```
   

   Первая команда должна вывести список бакетов AWS S3, вторая — список бакетов VK Object Storage.

## 3. Создайте целевой бакет в VK Cloud {params[number=1.4;position=prefix;anchor=aws-s3-migration-create-bucket]}

[Создайте бакет](../../instructions/buckets/create-bucket#s3-instructions-create-bucket) `my-vk-bucket` в VK Object Storage через личный кабинет или с помощью AWS CLI:

```console
aws s3api create-bucket \
    --bucket my-vk-bucket \
    --endpoint-url https://hb.ru-msk.vkcloud-storage.ru \
    --region ru-msk \
    --profile vk-dest
```

<warn>


После создания бакета изменить его имя будет невозможно.

</warn>

## 4. Выполните миграцию данных {params[number=1.5;position=prefix;anchor=aws-s3-migration-sync]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
<tab>rclone</tab>
</tablist>
<tabpanel>



Команда `aws s3 sync` копирует объекты из исходного бакета в целевой, пропуская уже скопированные файлы с совпадающими ETag и размером.

1. Выполните синхронизацию:

   ```console
   aws s3 sync s3://my-aws-bucket s3://my-vk-bucket \
       --source-region us-east-1 \
       --region ru-msk \
       --endpoint-url https://hb.ru-msk.vkcloud-storage.ru \
       --profile vk-dest
   ```
   

   Здесь:

   - `s3://my-aws-bucket` — исходный бакет AWS S3.
   - `s3://my-vk-bucket` — целевой бакет VK Object Storage.
   - `--source-region us-east-1` — регион источника.
   - `--region ru-msk` — регион назначения.
   
   - `--endpoint-url` — endpoint VK Object Storage.
   - `--profile vk-dest` — профиль с ключами доступа к VK Object Storage.

   <info>

   
   Команда `aws s3 sync` использует профиль `vk-dest` для доступа к обоим бакетам. Для чтения из AWS S3 будет использован профиль по умолчанию, если не указан `--profile`. Если для AWS S3 нужен отдельный профиль, сначала скопируйте данные локально или используйте rclone.
   

   </info>

1. Дождитесь завершения синхронизации. Для больших объемов данных процесс может занять значительное время.

</tabpanel>
<tabpanel>



1. Настройте rclone, создав или отредактировав файл конфигурации:

   ```console
   rclone config
   ```

1. Добавьте два remote: `aws-source` для AWS S3 и `vk-dest` для VK Object Storage. Пример конфигурации:

   ```ini
   [aws-source]
   type = s3
   provider = AWS
   access_key_id = <AWS_ACCESS_KEY>
   secret_access_key = <AWS_SECRET_KEY>
   region = us-east-1

   [vk-dest]
   type = s3
   provider = Other
   access_key_id = <VK_ACCESS_KEY>
   secret_access_key = <VK_SECRET_KEY>
   endpoint = https://hb.ru-msk.vkcloud-storage.ru
   region = ru-msk
   ```
   

   Здесь `<AWS_ACCESS_KEY>`, `<AWS_SECRET_KEY>` — ключи доступа к AWS S3, `<VK_ACCESS_KEY>`, `<VK_SECRET_KEY>` — ключи доступа к VK Object Storage.

1. Выполните копирование:

   ```console
   rclone copy aws-source:my-aws-bucket vk-dest:my-vk-bucket --progress
   ```

1. Дождитесь завершения копирования.

</tabpanel>
</tabs>

## 5. Проверьте целостность перенесенных данных {params[number=1.6;position=prefix;anchor=aws-s3-migration-validate]}

После завершения миграции убедитесь, что все объекты перенесены корректно.

1. Сравните количество объектов в исходном и целевом бакетах:

   ```console
   aws s3api list-objects-v2 --bucket my-aws-bucket --profile aws-source --query "KeyCount" --output text
   aws s3api list-objects-v2 --bucket my-vk-bucket --endpoint-url https://hb.ru-msk.vkcloud-storage.ru --profile vk-dest --query "KeyCount" --output text
   ```
   

   Значения должны совпадать.

1. Сравните ETag (checksum) объектов. Получите списки объектов из обоих бакетов:

   ```console
   aws s3api list-objects-v2 --bucket my-aws-bucket --profile aws-source --query "Contents[*].[Key,ETag,Size]" --output text > aws-objects.txt
   aws s3api list-objects-v2 --bucket my-vk-bucket --endpoint-url https://hb.ru-msk.vkcloud-storage.ru --profile vk-dest --query "Contents[*].[Key,ETag,Size]" --output text > vk-objects.txt
   ```
   

1. Сравните полученные файлы:

   ```console
   diff aws-objects.txt vk-objects.txt
   ```

   Если вывод пустой — все объекты перенесены корректно. Если есть отличия, выполните повторную синхронизацию:

   ```console
   aws s3 sync s3://my-aws-bucket s3://my-vk-bucket \
       --source-region us-east-1 \
       --region ru-msk \
       --endpoint-url https://hb.ru-msk.vkcloud-storage.ru \
       --profile vk-dest
   ```
   

   <warn>

   
   ETag объектов, загруженных составной загрузкой (multipart upload), может отличаться между AWS S3 и VK Object Storage. Для таких объектов сравнивайте размер и ключ объекта, а для полной проверки целостности используйте скачивание и подсчет контрольной суммы локально.
   

   </warn>

## 6. Переключите приложения на новый эндпоинт {params[number=1.7;position=prefix;anchor=aws-s3-migration-switch]}

1. Обновите конфигурацию приложений для использования эндпоинта VK Object Storage:

- **Endpoint URL:** `https://hb.ru-msk.vkcloud-storage.ru`
   - **Region:** `ru-msk`
   - **Access Key ID** и **Secret Key** — ключи аккаунта VK Object Storage.
   - **Bucket name:** `my-vk-bucket`

1. Если приложения обращаются к бакету по доменному имени, обновите DNS-записи. Для публичных объектов используйте формат URL `https://<ИМЯ_БАКЕТА>.hb.ru-msk.vkcloud-storage.ru/<КЛЮЧ_ОБЪЕКТА>`.

1. Если используется стратегия Dual write, остановите запись в AWS S3 после подтверждения корректной работы приложений с VK Object Storage.

1. Выполните финальную синхронизацию для переноса объектов, измененных после основной миграции:

   ```console
   aws s3 sync s3://my-aws-bucket s3://my-vk-bucket \
       --source-region us-east-1 \
       --region ru-msk \
       --endpoint-url https://hb.ru-msk.vkcloud-storage.ru \
       --profile vk-dest
   ```
   

## Удалите неиспользуемые ресурсы {params[number=1.8;position=prefix;anchor=aws-s3-migration-delete]}

После завершения миграции и подтверждения корректной работы приложений с VK Object Storage удалите данные и бакет в AWS S3 согласно документации AWS.

Бакет и загруженные в него объекты в VK Object Storage [тарифицируются](../../tariffication#s3-tariffication). Если они вам больше не нужны:

1. [Удалите объекты](../../instructions/objects/manage-object#s3-instructions-manage-object-delete).
1. [Удалите бакет](../../instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete).

<warn>


Не удаляйте данные в AWS S3 до полного переключения приложений и подтверждения их работоспособности с VK Object Storage.

</warn>