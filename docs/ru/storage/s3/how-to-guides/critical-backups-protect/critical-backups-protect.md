# Защита критических данных {params[number=1;position=prefix;anchor=s3-critical-backups-protect]}

VK Object Storage позволяет защитить объекты, [заблокировав их удаление или перезапись](../../concepts/objects-lock#s3-concepts-object-lock) (Object Lock). Используйте блокировку объектов для критических данных, например резервных копий или данных, которые необходимо хранить в неизменяемом виде в течение установленных сроков для обеспечения аудита и юридической значимости.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=s3-critical-backups-protect-prepare]}

Убедитесь, что у вас [установлен и настроен](../../connect/s3-cli#s3-connect-cli) AWS CLI.

## 1. Подготовьте бакет {params[number=1.2;position=prefix;anchor=s3-critical-backups-protect-create]}

1. Создайте новый бакет:

   ```console
   aws s3api create-bucket \
       --bucket <ИМЯ_БАКЕТА> \
       --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, соответствующее [рекомендуемым правилам](../../concepts/about#s3-concepts-about-bucket-naming).

     После создания бакета изменить его имя будет невозможно.

   - `<ENDPOINT_URL>` — домен сервиса VK Object Storage, должен соответствовать [региону](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.
   

1. Включите [версионирование](../../concepts/versioning#s3-concepts-versioning):

   ```console
   aws s3api put-bucket-versioning \
     --bucket <ИМЯ_БАКЕТА> \
     --versioning-configuration Status=Enabled \
     --endpoint-url <ENDPOINT_URL>  
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета.
   - `<ENDPOINT_URL>` — домен сервиса VK Object Storage, должен соответствовать [региону](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — домен региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — домен региона Казахстан.
   

1. Включите [блокировку объектов](../../concepts/objects-lock#s3-concepts-object-lock):

   ```console
   aws s3api put-object-lock-configuration \
     --bucket <ИМЯ_БАКЕТА> \
     --object-lock-configuration '{
       "ObjectLockEnabled": "Enabled"
       }' \
     --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
   

## 2. Загрузите объект и установите на него блокировку {params[number=1.3;position=prefix;anchor=s3-critical-backups-protect-download]}

1. Создайте объект:

   ```console
   echo "CRITICAL_DATA" > <ИМЯ_ОБЪЕКТА> \
   gzip <ИМЯ_ОБЪЕКТА>
   ```

1. Загрузите объект с установкой временной блокировки в [строгом режиме](../../concepts/objects-lock#s3-concepts-object-lock-compliance) (`COMPLIANCE`):

   ```console
   aws s3api put-object \
     --body <ПУТЬ> \
     --bucket <ИМЯ_БАКЕТА> \
     --key <КЛЮЧ_ОБЪЕКТА> \
     --object-lock-mode COMPLIANCE \
     --object-lock-retain-until-date "<СРОК_БЛОКИРОВКИ>" \
     --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ПУТЬ>` — путь до директории, срок хранения к объектам в которой нужно изменить.
   - `<ИМЯ_БАКЕТА>` — имя бакета.
   - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, включая путь до него.
   - `<СРОК_БЛОКИРОВКИ>` — дата и время окончания блокировки в формате [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html). Пример: `2030-01-01T00:00:00.000Z`.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
   

## 3. Убедитесь, что блокировка применена {params[number=1.4;position=prefix;anchor=s3-critical-backups-protect-block-on]}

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
- `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

  - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
  - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.

Ответ должен содержать JSON-структуру, подтверждающую режим и дату окончания блокировки.

## 4. Убедитесь, что объект нельзя удалить {params[number=1.5;position=prefix;anchor=s3-critical-backups-protect-not-delete]}

Попытайтесь удалить объект:

```console
aws s3api delete-object \
   --bucket <ИМЯ_БАКЕТА> \
   --key <КЛЮЧ_ОБЪЕКТА> \
   --version-id <ID_ВЕРСИИ> \
   --endpoint-url <ENDPOINT_URL>
```

Здесь:

- `<ИМЯ_БАКЕТА>` — имя бакета, в котором расположен объект.
- `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, включая путь до него.
- `<ID_ВЕРСИИ>` — [идентификатор версии](../../concepts/versioning#s3-concepts-versioning-version-id) объекта в бакете с [версионированием](../../concepts/versioning#s3-concepts-versioning).
- `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

   - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
   - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.

В ответ должна прийти ошибка `Access Denied`. Это подтверждает активную WORM-защиту.

## 5. Проверьте доступ к объекту {params[number=1.6;position=prefix;anchor=s3-critical-backups-protect-access]}

Скачайте объект:

```console
aws s3api get-object \
  --bucket <ИМЯ_БАКЕТА> \
  --key <КЛЮЧ_ОБЪЕКТА> \
  --version-id <ID_ВЕРСИИ> \
  <ИМЯ_ФАЙЛА> \
  --endpoint-url <ENDPOINT_URL>
```

Здесь:

- `<ИМЯ_БАКЕТА>` — имя бакета, в котором находится нужный объект.
- `<КЛЮЧ_ОБЪЕКТА>` — имя объекта и путь до него, включая директории, если они есть.
- `<ID_ВЕРСИИ>` — [идентификатор версии](../../concepts/versioning#s3-concepts-versioning-version-id) объекта в бакете с версионированием. Если параметр `--version-id` не указан, будет использована текущая версия.
- `<ИМЯ_ФАЙЛА>` — имя, которое будет присвоено скачанному файлу.
- `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

  - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
  - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.

Объект остается доступным для чтения и скачивания, что позволяет использовать его для восстановления.