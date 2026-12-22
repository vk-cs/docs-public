# Политики доступа (bucket policy) {params[number=1;position=prefix;anchor=s3-concepts-bucket-policy]}

_Политика доступа (bucket policy)_ — способ управления доступом к содержимому и настройкам [бакета](../../about#s3-concepts-about-bucket). В отличие от [списка управления доступом (ACL)](../s3-acl#s3-concepts-acl), политика доступа дает более предсказуемую и гибкую модель доступа.

Совместное использование политики доступа и ACL регулируется параметром бакета `OwnershipControls`, который имеет два режима:
- `BucketOwnerEnforced` — используется только политика доступа, ACL не используется (отключен). Рекомендуемый способ для гибкого управления правами в одном месте.
- `BucketOwnerPreferred` — сначала проверяется доступ по политике, затем проверяется ACL. Может использоваться в случае, например, сохранения обратной совместимости. Включен по умолчанию.

Использование `BucketOwnerPreferred` может вызывать конфликты между политикой доступа и ACL. По возможности рекомендуется [отключить](../../../instructions/access-management/bucket-policy#s3-instructions-bucket-acl-enable-and-disable) ACL в настройках бакета, после чего режим `OwnershipControls` будет изменен на `BucketOwnerEnforced`.

Примеры использования политики доступа:

- управление доступом к объектам внутри бакета;
- контроль доступа бакета для чтения или записи извне;
- назначение прав доступа отдельным пользователям или проектам;
- ограничение доступа по IP-адресам, префиксам путей или другим условиям.

## Конфигурация {params[number=1.1;position=prefix;anchor=s3-concepts-bucket-policy-config]}

Конфигурация политики доступа задается в формате JSON, который содержит одно или несколько правил.

Структура JSON-файла:

```json
{
  "Version": "2012-10-17",
  "Id": "",
  "Statement": [
    {
      "Sid": "",
      "Action": [""],
      "Effect": "",
      "Principal": {
        "AWS":[""]
      },
      "Resource": [""],
      "Condition": {
        ...
      }
    },
  ...
  ]
}
```

Здесь:

- `Id` — уникальный идентификатор (название) политики доступа.
- `Statement` — массив правил политики доступа.
- `Sid` — уникальный идентификатор (название) правила.
- `Action` — строка или массив строк с [действиями](#s3-concepts-bucket-policy-actions), на которые распространяется правило.
- `Effect` — [разрешение или запрет](#s3-concepts-bucket-policy-effect) на выполнение действия.
- `Principal` — строка или массив строк с [принципалами](#s3-concepts-bucket-policy-principal) (субъектами), на которые распространяется правило.
- `Condition` — определяет, при каких [условиях](#s3-concepts-bucket-policy-conditions) срабатывает правило.
- `Resource` — строка или массив строк в формате `arn:aws:s3:::<РЕСУРС>` с указанием [ресурса](#s3-concepts-bucket-policy-resources), для которого устанавливается правило.

Подробные описания параметров `Action`, `Effect`, `Principal`, `Condition` и `Resource` доступны ниже.

## Действия {params[number=1.2;position=prefix;anchor=s3-concepts-bucket-policy-actions]}

Параметр `Action` определяет какие действия с бакетами и объектами будут [разрешены или запрещены](#s3-concepts-bucket-policy-effect).

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:AbortMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Отменить составную загрузку и удалить уже загруженные части</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:ListMultipartUploadParts`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить части составной загрузки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:ListBucketMultipartUploads`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить список незавершенных составных загрузок в бакете</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить (скачать) содержимое объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectVersion`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить (скачать) содержимое конкретной версии объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectAttributes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить расширенные атрибуты объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectVersionAttributes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить расширенные атрибуты конкретной версии объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Загрузить или перезаписать объект (при включенном версионировании — создать новую версию)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:DeleteObject`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалить объект</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:DeleteObjectVersion`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалить конкретную версию объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить ACL объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectVersionAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить ACL конкретной версии объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutObjectAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установить или перезаписать ACL объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutObjectVersionAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установить или перезаписать ACL конкретной версии объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить теги объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установить или перезаписать теги объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:DeleteObjectTagging`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалить теги объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectLegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Проверить статус бессрочной блокировки объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutObjectLegalHold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установить или снять бессрочную блокировку объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetObjectRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получить статус временной блокировки объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutObjectRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установить или изменить временную блокировку объекта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:BypassGovernanceRetention`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обойти временную блокировку</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:ListBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить список объектов в бакете</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:ListBucketVersions`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить список версий объектов и маркеров удаления</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить ACL бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketAcl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установить или перезаписать ACL бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketPolicy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить политику доступа бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketPolicy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установить или перезаписать политику доступа бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:DeleteBucketPolicy`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалить политику доступа бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketPolicyStatus`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить статус бакета, указывающий на публичный доступ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketOwnershipControls`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить конфигурацию управления доступом в бакете</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketOwnershipControls`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установить или перезаписать конфигурацию управления доступом в бакете</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketObjectLockConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить конфигурацию блокировки объектов на уровне бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketObjectLockConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установить или перезаписать конфигурацию блокировки объектов на уровне бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить CORS-конфигурацию бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketCORS`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установить или перезаписать CORS-конфигурацию бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketWebsite`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить конфигурацию статического веб-сайта бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketWebsite`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установить или перезаписать конфигурацию статического веб-сайта бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:DeleteBucketWebsite`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалить у бакета конфигурацию статического веб-сайта</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketNotification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить конфигурацию уведомлений</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketNotification`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установить или перезаписать конфигурацию уведомлений</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketVersioning`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить статус версионирования бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutBucketVersioning`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Включить или приостановить версионирование бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetEncryptionConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить конфигурацию шифрования в бакете</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutEncryptionConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установить или перезаписать конфигурацию шифрования в бакете</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetLifecycleConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Запросить правила жизненного цикла бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:PutLifecycleConfiguration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Установить или перезаписать правила жизненного цикла бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:GetBucketLocation`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Получить регион бакета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3:DeleteBucket`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Удалить бакет</p></td>
</tr>
</tbody>
</table>

## Разрешение и запрет {params[number=1.3;position=prefix;anchor=s3-concepts-bucket-policy-effect]}

Ко всем [действиям](#s3-concepts-bucket-policy-actions) может быть применено разрешение (`Allow`) или запрет (`Deny`) в неявном (impicit) и явном (explicit) виде.
- Неявное разрешение (impicit allow): задается автоматически VK Object Storage и применяется по умолчанию для всех внутренних [принципалов](#s3-concepts-bucket-policy-principal).
- Неявный запрет (impicit deny): задается автоматически VK Object Storage и применяется по умолчанию для всех внешних [принципалов](#s3-concepts-bucket-policy-principal).
- Явное разрешение (explicit allow): [задается](../../../instructions/access-management/bucket-policy#s3-instructions-bucket-policy) пользователем с помощью политик доступа через параметр `Effect`:

    ```json
    ...
    "Effect": "Allow"
    ...
    ```

- Явный запрет (explicit deny): [задается](../../../instructions/access-management/bucket-policy#s3-instructions-bucket-policy) пользователем с помощью политик доступа через параметр `Effect`:

    ```json
    ...
    "Effect": "Deny"
    ...
    ```

Соответственно:

- внутренним принципалам по умолчанию разрешены все действия (impicit allow), а доступ ограничивается явными запретами (explicit deny).
- внешним принципалам: по умолчанию запрещены все действия (impicit deny), а доступ расширяется за счет явных разрешений (explicit allow).

## Принципалы {params[number=1.4;position=prefix;anchor=s3-concepts-bucket-policy-principal]}

  <info>

  

  VK Object Storage не поддерживает идентификацию принципала по [Canonical User ID](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html#principal-federated-web-identity), а также принципала в составе [федерации](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html#principal-federated-web-identity).

  

  </info>

Параметр `Principal` определяет, кому именно разрешены или запрещены действия. Поддерживаются несколько вариантов принципалов.

- Публичный доступ без аутентификации (анонимно). Например, для публикации статических сайтов.

  <warn>

  
  Не рекомендуется [разрешать](#s3-concepts-bucket-policy-effect) анонимный доступ без аутентификации, если в этом нет необходимости. Открытая публикация связана с определенными рисками: утеря данных, нежелательные загрузки в хранилище, незапланированное изменение конфигурации. 
  

  </warn>

  ```json
  ...
  "Principal": "*"
  ...
  ```
  
- Доступ по проекту — политика распространяется на пользователей и сервисные учетные записи проекта VK Cloud.

  ```json
  ...
  "Principal": {
      "AWS": "<ID_ПРОЕКТА>"
  }
  ...
  ```

  Здесь `<ID_ПРОЕКТА>` — идентификатор проекта, к которому необходимо применять политику. Может указывать как на собственный проект, так и на другой проект VK Cloud.

- Предоставление доступа определенному аккаунту VK Object Storage.

  ```json
  ...
  "Principal": {
      "AWS": "arn:aws:iam::<ID_ПРОЕКТА>:user/<АККАУНТ_S3>"
  }
  ...
  ```

  Здесь:
  
    - `<ID_ПРОЕКТА>` — идентификатор проекта, к которому необходимо применять политику. Может указывать как на собственный проект, так и на другой проект VK Cloud.
    - `<АККАУНТ_S3>` — имя аккаунта VK Object Storage.

- Доступ для приложений или сервисов с помощью сервисной учетной записи.

  ```json
  ...
  "Principal": {
      "AWS": "arn:aws:iam::<ID_ПРОЕКТА>:user/serviceusers-<СЕРВИСНЫЙ_ПОЛЬЗОВАТЕЛЬ>"
  }
  ...
  ```

  Здесь:
  
    - `<ID_ПРОЕКТА>` — идентификатор проекта, к которому необходимо применять политику. Может указывать как на собственный проект, так и на другой проект VK Cloud.
    - `<СЕРВИСНЫЙ_ПОЛЬЗОВАТЕЛЬ>` — имя сервисного пользователя VK Cloud для VK Object Storage.

- Префиксный ключ VK Object Storage:

  ```json
  ...
  "Principal": {
      "AWS": "arn:aws:iam::<ID_ПРОЕКТА>:user/<ПРЕФИКСНЫЙ_КЛЮЧ>"
  }
  ...
  ```

  Здесь:
  
    - `<ID_ПРОЕКТА>` — идентификатор проекта, к которому необходимо применять политику. Поддерживаются только префиксные ключи, которые привязаны к одному из бакетов в проекте.
    - `<ПРЕФИКСНЫЙ_КЛЮЧ>` — имя префиксного ключа VK Object Storage.

## Условия {params[number=1.5;position=prefix;anchor=s3-concepts-bucket-policy-conditions]}

Параметр `Condition` определяет, при каких условиях будет срабатывать правило. Задается с помощью двух параметров: [оператора](#s3-concepts-bucket-policy-conditions-operator) и [ключа](#s3-concepts-bucket-policy-conditions-keys).

### Операторы {params[number=1.5.1;position=prefix;anchor=s3-concepts-bucket-policy-conditions-operator]}

Указывается внутри блока `Condition` и определяет, как будет проводиться проверка значений.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 83.3334%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`StringEquals`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Проверка на строгое соответствие строкового значения ключа условия указанному значению (или одному из значений в списке)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`StringNotEquals`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Проверка на отсутствие строгого соответствия строкового значения ключа условия указанному значению (или ни одному из значений в списке)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NumericEquals`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Проверка на строгое соответствие числового значения ключа условия указанному числу (или одному из чисел в списке)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NumericLessThan`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Истина, если числовое значение ключа условия меньше указанного числа</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DateEquals`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Истина, если значение даты и времени равно указанному значению в [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`IpAddress`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Истина, если IP-адрес источника запроса попадает в указанный IPv4 или IPv6 CIDR-диапазон</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NotIpAddress`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Истина, если IP-адрес источника запроса не попадает в указанный IPv4 или IPv6 CIDR-диапазон</p></td>
</tr>
</tbody>
</table>

### Ключи {params[number=1.5.2;position=prefix;anchor=s3-concepts-bucket-policy-conditions-keys]}

Указывается внутри [оператора](#s3-concepts-bucket-policy-conditions-operator) в формате ключ/значение.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 36.3636%;">
<col style="width: 63.6364%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3:object-lock-legal-hold`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Статус бессрочной блокировки объекта. Разрешает или запрещает операции в зависимости от того, включена ли бессрочная блокировка. Возможные значения: `ON`, `OFF`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3:object-lock-mode`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Режим временной блокировки объекта. Используется для контроля операций в зависимости от режима удержания. Возможные значения: `GOVERNANCE`, `COMPLIANCE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3:object-lock-remaining-retention-days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Оставшееся число дней до окончания временной блокировки объекта. Используется для контроля операций в зависимости от количества оставшихся дней блокировки. Поддерживаются числовые значения от 0 и больше</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3:object-lock-retain-until-date`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дата и время, до которых удерживается объект, в формате [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html). Используется для контроля операций в зависимости от даты окончания блокировки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`aws:SourceIp`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">IP-адрес клиента, откуда пришел запрос. Используется для ограничения доступа по IPv4 или IPv6 CIDR-диапазонам</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3:x-amz-server-side-encryption`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Алгоритм шифрования. Используется для ограничения загрузки в хранилище без шифрования [SSE-S3](../../encryption#s3-concepts-encryption-process-sse-s3). Возможное значение: `AES256`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3:x-amz-server-side-encryption-customer-algorithm`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Алгоритм шифрования. Используется для ограничения загрузки в хранилище без шифрования [SSE-C](../../encryption#s3-concepts-encryption-process-sse-c). Возможное значение: `AES256`</p></td>
</tr>
</tbody>
</table>

## Ресурсы {params[number=1.6;position=prefix;anchor=s3-concepts-bucket-policy-resources]}

Параметр `Resource` может содержать:
- строку, указывающую на бакет:

  ```json
  "Resource": "arn:aws:s3:::<ИМЯ_БАКЕТА>"
  ```

- строку, указывающую на объект:

  ```json
  "Resource": "arn:aws:s3:::<ИМЯ_БАКЕТА>/<КЛЮЧ_ОБЪЕКТА>"
  ```

- строку с маской `*` (wildcard), указывающую на объекты с определенным префиксом ключа объекта:

  ```json
  "Resource": "arn:aws:s3:::<ИМЯ_БАКЕТА>/<ЧАСТЬ_КЛЮЧА_ОБЪЕКТА>/*"
  ```

  или

  ```json
  "Resource": "arn:aws:s3:::<ИМЯ_БАКЕТА>/<ЧАСТЬ_КЛЮЧА_ОБЪЕКТА>*"
  ```

- строку с маской `*` (wildcard), указывающую на объекты с определенным суффиксом ключа объекта:

  ```json
  "Resource": "arn:aws:s3:::<ИМЯ_БАКЕТА>/*<ЧАСТЬ_КЛЮЧА_ОБЪЕКТА>"
  ```

- массив строк с несколькими ресурсами:

  ```json
  "Resource": [
    "arn:aws:s3:::<ИМЯ_БАКЕТА>",
    "arn:aws:s3:::<ИМЯ_БАКЕТА>/<КЛЮЧ_ОБЪЕКТА>"
  ]
  ```

  При этом действия для бакетов будут применены только для бакетов, а действия для объектов — только для объектов.

## Примеры конфигурации {params[number=1.7;position=prefix;anchor=s3-concepts-bucket-policy-examples]}

- Разрешить скачивать объекты только из указанного диапазона IP-адресов анонимным пользователям (внешним [принципалам](#s3-concepts-bucket-policy-effect)):

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AllowGetOnlyFromCIDR",
        "Effect": "Allow",
        "Principal": "*",
        "Action": "s3:GetObject",
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "IpAddress": {
            "aws:SourceIp": ["203.0.113.0/24", "198.51.100.0/24"]
          }
        }
      }
    ]
  }
  ```

- Запретить скачивать объекты с указанного IP-адреса определеннному пользователю (внутреннему [принципалу](#s3-concepts-bucket-policy-effect)):

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyGetFromSingleIP",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-b"
        },
        "Action": "s3:GetObject",
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "IpAddress": {
            "aws:SourceIp": "198.51.100.10/32"
          }
        }
      }
    ]
  }
  ```

- Разрешить некоторым пользователям (внешним [принципалам](#s3-concepts-bucket-policy-effect) из другого проекта `mcs9876543210`) полный доступ к объектам с определенным префиксом:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "UserAFullAccessToFolderA",
        "Effect": "Allow",
        "Principal": {
          "AWS": "arn:aws:iam::mcs9876543210:user/user-external-a"
        },
        "Action": [
          "s3:GetObject",
          "s3:GetObjectAttributes",
          "s3:PutObject",
          "s3:DeleteObject",
          "s3:GetObjectTagging",
          "s3:PutObjectTagging",
          "s3:DeleteObjectTagging",
          "s3:GetObjectAcl",
          "s3:PutObjectAcl",
          "s3:AbortMultipartUpload",
          "s3:ListMultipartUploadParts"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/folder-a/*"]
      },
      {
        "Sid": "UserBFullAccessToFolderB",
        "Effect": "Allow",
        "Principal": {
          "AWS": "arn:aws:iam::mcs9876543210:user/user-external-b"
        },
        "Action": [
          "s3:GetObject",
          "s3:GetObjectAttributes",
          "s3:PutObject",
          "s3:DeleteObject",
          "s3:GetObjectTagging",
          "s3:PutObjectTagging",
          "s3:DeleteObjectTagging",
          "s3:GetObjectAcl",
          "s3:PutObjectAcl",
          "s3:AbortMultipartUpload",
          "s3:ListMultipartUploadParts"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/folder-b/*"]
      }
    ]
  }
  ```

- Предоставить пользователям или сервисным аккаунтам (внешним [принципалам](#s3-concepts-bucket-policy-effect) из другого проекта `mcs9876543210`) полный доступ к объектам с определенным префиксом:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "ProjectFullAccessToSharedFolder",
        "Effect": "Allow",
        "Principal": {
          "AWS": "mcs9876543210"
        },
        "Action": [
          "s3:GetObject",
          "s3:GetObjectAttributes",
          "s3:PutObject",
          "s3:DeleteObject",
          "s3:GetObjectTagging",
          "s3:PutObjectTagging",
          "s3:DeleteObjectTagging",
          "s3:GetObjectAcl",
          "s3:PutObjectAcl",
          "s3:AbortMultipartUpload",
          "s3:ListMultipartUploadParts"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/shared/*"]
      }
    ]
  }
  ```

- Разрешить пользователям или сервисным аккаунтам (внешним [принципалам](#s3-concepts-bucket-policy-effect) из другого проекта `mcs9876543210`) запись объектов только с определенных IP-адресов:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AllowPutOnlyFromCIDR",
        "Effect": "Allow",
        "Principal": {
          "AWS": "mcs9876543210"
        },
        "Action": "s3:PutObject",
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "IpAddress": {
            "aws:SourceIp": ["203.0.113.0/24"]
          }
        }
      }
    ]
  }
  ```

- Запретить скачивать любые объекты и предотвратить обход данного запрета определенному пользователю (внутреннему [принципалу](#s3-concepts-bucket-policy-effect)):

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyDownloadObjectAndVersions",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-b"
        },
        "Action": [
          "s3:GetObject",
          "s3:GetObjectVersion"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/*"]
      },
  
      {
        "Sid": "DenyBypassPrevention",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-b"
        },
        "Action": [
          "s3:PutBucketPolicy",
          "s3:DeleteBucketPolicy"
        ],
        "Resource": ["arn:aws:s3:::my-bucket"]
      }
    ]
  }
  ```

- Запретить удалять любые объекты и предотвратить обход данного запрета определенному пользователю (внутреннему [принципалу](#s3-concepts-bucket-policy-effect)):

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyDeleteObjectAndVersions",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:DeleteObject",
          "s3:DeleteObjectVersion"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/*"]
      },
      
      {
        "Sid": "DenyBypassPreventionObject",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:PutObject"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/*"]
      },

      {
        "Sid": "DenyBypassPreventionBucket",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:PutLifecycleConfiguration",
          "s3:PutBucketPolicy",
          "s3:DeleteBucketPolicy",
          "s3:PutBucketVersioning" 
        ],
        "Resource": ["arn:aws:s3:::my-bucket"]
      }
    ]
  }
  ```

- Разрешить устанавливать или изменять срок блокировки объектов определенному пользователю (внешнему [принципалу](#s3-concepts-bucket-policy-effect) из другого проекта `mcs9876543210`), если запрашиваемый срок не более 10 дней:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AllowShortRetention",
        "Effect": "Allow",
        "Principal": {
          "AWS": "arn:aws:iam::mcs9876543210:user/user-external-a"
        },
        "Action": [
          "s3:PutObjectRetention"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "NumericLessThan": {
            "s3:object-lock-remaining-retention-days": 11
          }
        }
      }
    ]
  }
  ```

- Полностью запретить пользователю (внутреннему [принципалу](#s3-concepts-bucket-policy-effect)) доступ к бакету:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "ExplicitDenyInternalUser",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": "s3:*",
        "Resource": [
          "arn:aws:s3:::my-bucket",
          "arn:aws:s3:::my-bucket/*"
        ]
      }
    ]
  }
  ```

- Разрешить пользователю (внешнему [принципалу](#s3-concepts-bucket-policy-effect) из другого проекта `mcs9876543210`) только просмотр списка версий (истории) самого бакета:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AllowExternalUserListBucket",
        "Effect": "Allow",
        "Principal": {
          "AWS": "arn:aws:iam::mcs9876543210:user/user-external-a"
        },
        "Action": [
          "s3:ListBucket",
          "s3:ListBucketVersions",
        ],
        "Resource": ["arn:aws:s3:::my-bucket"]
      }
    ]
  }
  ```

- Установить набор правил для определенного бакета, объекта, префикса внешним и внутренним [принципалам](#s3-concepts-bucket-policy-effect):

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "Разрешить list-object анонимным пользователям",
        "Effect": "Allow",
        "Principal": "*",
        "Action": "s3:ListBucket",
        "Resource": ["arn:aws:s3:::my-bucket"]
      },
      {
        "Sid": "Запретить просмотр, редактирование, удаление объекта my-object-1 внутреннему пользователю user-internal-a",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:GetObject",
          "s3:GetObjectVersion",
          "s3:PutObject",
          "s3:DeleteObject",
          "s3:DeleteObjectVersion"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/my-object-1"]
      },
      {
        "Sid": "Запретить изменение правил жизненного цикла бакета и его объектов внутреннему пользователю user-internal-a",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:PutLifecycleConfiguration"
        ],
        "Resource": ["arn:aws:s3:::my-bucket"]
      },
      {
        "Sid": "Запретить изменение и удаление политики бакета my-bucket внутреннему пользователю user-internal-a",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:PutBucketPolicy",
          "s3:DeleteBucketPolicy"
        ],
        "Resource": ["arn:aws:s3:::my-bucket"]
      },
      {
        "Sid": "Разрешить list-bucket для get-object объектов только с префиксом 'directory' внешним пользователям из другого проекта mcs9876543210",
        "Effect": "Allow",
        "Principal": {
            "AWS": "mcs9876543210"
        },
        "Action": [
          "s3:ListBucket"
        ],
        "Resource": ["arn:aws:s3:::my-bucket"]
      },
      {
        "Sid": "Разрешить get-object объектов только с префиксом 'directory' внешним пользователям из другого проекта mcs9876543210",
        "Effect": "Allow",
        "Principal": {
            "AWS": "mcs9876543210"
        },
        "Action": [
          "s3:GetObject"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/directory/*"]
      }     
    ]
  }
  ```

- Запретить определенному пользователю (внутреннему [принципалу](#s3-concepts-bucket-policy-effect)) изменение бессрочной блокировки объектов, если она включена:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyPutLegalHold",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:PutObjectLegalHold"
        ],
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "StringEquals": {
            "s3:object-lock-legal-hold": "ON"
          }
        }
      }
    ]
  }
  ```

- Запретить определенному пользователю (внутреннему [принципалу](#s3-concepts-bucket-policy-effect)) изменение временной блокировки объектов, где установлен режим `GOVERNANCE`:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyPutObjectRetention",
        "Effect": "Deny",
        "Principal": {
          "AWS": "arn:aws:iam::mcs1234567890:user/user-internal-a"
        },
        "Action": [
          "s3:PutObjectRetention",
          "s3:BypassGovernanceRetention"
        ],
        "Resource": ["arn:aws:s3:::test-bucket-1/*"],
        "Condition": {
          "StringEquals": {
            "s3:object-lock-mode": "COMPLIANCE"
          }
        }
      }
    ]
  }
  ```

- Разрешить устанавливать срок хранения объектов пользователям (внешним [принципалам](#s3-concepts-bucket-policy-effect) из другого проекта `mcs9876543210`), если запрашиваемая дата `2026-09-17`:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "ExplicitAllowForExternalPrincipals",
        "Effect": "Allow",
        "Principal": {
          "AWS": "mcs9876543210" 
        },
        "Action": [
          "s3:PutObjectRetention",
          "s3:BypassGovernanceRetention"
        ],
        "Resource": ["arn:aws:s3:::test-bucket-1/*"],
        "Condition": {
          "DateEquals": {
            "s3:object-lock-retain-until-date": "2026-09-17T00:00:00Z"
          }
        }
      }
    ]
  }
  ```

- Запретить загрузку объектов без шифрования SSE-S3:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyUnencryptedUploads",
        "Effect": "Deny",
        "Principal": "*",
        "Action": "s3:PutObject",
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "StringNotEquals": {
            "s3:x-amz-server-side-encryption": "AES256"
          }
        }
      }
    ]
  }
  ```

- Запретить загрузку объектов без шифрования SSE-C:

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "DenyUploadsWithoutSSEC",
        "Effect": "Deny",
        "Principal": "*",
        "Action": "s3:PutObject",
        "Resource": ["arn:aws:s3:::my-bucket/*"],
        "Condition": {
          "StringNotEquals": {
            "s3:x-amz-server-side-encryption-customer-algorithm": "AES256"
          }
        }
      }
    ]
  }
  ```
