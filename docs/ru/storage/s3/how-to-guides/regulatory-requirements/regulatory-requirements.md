# Настройка хранилища для соответствия нормативным требованиям {params[number=1;position=prefix;anchor=s3-regulatory-requirements]}

VK Object Storage позволяет защитить объекты, [заблокировав их удаление или перезапись](../../concepts/objects-lock#s3-concepts-object-lock) (Object Lock). Используйте блокировку объектов для критических данных (например, персональных данных), которые согласно нормативным или законодательным требованиям необходимо хранить в неизменяемом виде в течение установленных сроков с последующим уничтожением. Это поможет обеспечить аудит и юридическую значимость.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=s3-regulatory-requirements-prepare]}

Убедитесь, что у вас [установлен и настроен](../../connect/s3-cli#s3-connect-cli) AWS CLI.

## 1. Подготовьте бакет {params[number=1.2;position=prefix;anchor=s3-regulatory-requirements-bucket-create]}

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
   

## 2. Настройте политику хранения для бакета по умолчанию {params[number=1.3;position=prefix;anchor=s3-regulatory-requirements-policy-settings]}

Установите для бакета временную блокировку в [строгом режиме](../../concepts/objects-lock#s3-concepts-object-lock-compliance) (`COMPLIANCE`) и укажите точный срок хранения данных:

```console
aws s3api put-object-lock-configuration \
  --bucket <ИМЯ_БАКЕТА> \
  --object-lock-configuration '{
    "ObjectLockEnabled": "Enabled",
    "Rule": {
      "DefaultRetention": {
        "Mode": "<РЕЖИМ_БЛОКИРОВКИ>",
        "Days": <СРОК_БЛОКИРОВКИ>
      }
    }
  }' \
  --endpoint-url <ENDPOINT_URL>
```

Здесь:

- `<ИМЯ_БАКЕТА>` — имя бакета.
- `<РЕЖИМ_БЛОКИРОВКИ>` — режим блокировки:
  - `GOVERNANCE` — [управляемый режим блокировки](../../concepts/objects-lock#s3-concepts-object-lock-governance) с возможностью ее обхода;
  - `COMPLIANCE` — [строгий режим блокировки](../../concepts/objects-lock#s3-concepts-object-lock-compliance) без возможности ее снятия до истечения установленного срока.
- `<СРОК_БЛОКИРОВКИ>` — срок блокировки в днях (`Days`) или годах (`Years`) от момента загрузки объекта. Нельзя указать `Days` и `Years` одновременно. Пример: `1825` дней (5 лет).
- `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

  - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
  - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.

<err>


После установки режима `COMPLIANCE` его нельзя ослабить или отключить, но можно увеличить срок хранения данных.

</err>

## 3. (Опционально) Установите индивидуальный срок хранения для объекта {params[number=1.4;position=prefix;anchor=s3-regulatory-requirements-shelf-life]}

Индивидуальный срок хранения может устанавливаться для объектов, которые относятся к разным категориям и имеют разный срок хранения.

Установите блокировку при загрузке объекта:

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

## 4. Проверьте статус блокировки {params[number=1.5;position=prefix;anchor=s3-regulatory-requirements-status-block]}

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

<details>
<summary>Пример вывода команды</summary>


```json
{
  "Retention": {
    "Mode": "COMPLIANCE",
    "RetainUntilDate": "2030-01-01T00:00:00+00:00"
  }
}
```
</details>

## 5. (Опционально) Установите бессрочную блокировку {params[number=1.6;position=prefix;anchor=s3-regulatory-requirements-legal-hold-lock]}

При получении официального запроса на сохранение данных на неопределенный срок, используйте [бессрочную блокировку](../../concepts/objects-lock#s3-concepts-object-lock-legal-hold) (legal hold). Она имеет приоритет над любыми сроками хранения и бессрочно запрещает удаление или изменение объекта до ее явного снятия.

1. Установите блокировку:

   ```console
   aws s3api put-object-legal-hold \
     --bucket <ИМЯ_БАКЕТА> \
     --key <КЛЮЧ_ОБЪЕКТА> \
     --legal-hold Status=ON \
     --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, в котором находится нужный объект.
   - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, включая путь до него.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
   

1. Проверьте статус блокировки:

   ```console
   aws s3api get-object-legal-hold \
     --bucket <ИМЯ_БАКЕТА> \
     --key <КЛЮЧ_ОБЪЕКТА> \
     --endpoint-url <ENDPOINT_URL>
   ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета.
   - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, включая путь до него.
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
   
   
   <details>
   <summary>Пример вывода команды</summary>

   
   ```json
   {
     "LegalHold": {
       "Status": "ON"
     }
   }
   ```
   
   
   </details>

<warn>


[Снятие блокировки](../../instructions/objects/object-lock#s3-instructions-object-lock-legal-hold) возможно только при наличии соответствующих прав и выполняется командой с параметром `Status=OFF`.

</warn>