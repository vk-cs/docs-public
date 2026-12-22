# Жизненный цикл объектов {params[number=1;position=prefix;anchor=s3-concepts-lifecycle]}

VK Object Storage позволяет настроить жизненный цикл (lifecycle) объектов в бакете. Жизненный цикл — это автоматизированное удаление из бакета объектов или их [версий](../versioning#s3-concepts-versioning) по заданным правилам.

Правила устанавливаются на уровне одного бакета. Настроить жизненный цикл для группы бакетов или проекта нельзя.

В личном кабинете [управлять](../../instructions/manage-lifecycle#s3-instructions-manage-lifecycle) правилами жизненного цикла можно только по отдельности. Добавлять, удалять и изменять сразу несколько правил можно через:

- [AWS CLI](../../connect/s3-cli#s3-connect-cli) с помощью [JSON-конфигурации](#s3-concepts-lifecycle-config) жизненного цикла.  
- [API](../../api/lifecycle#s3-api-lifecycle) с помощью XML-конфигурации.

Особенности создания правил жизненного цикла:

- Конфигурация должна содержать как минимум одно правило.
- Наименование правила (параметр `ID`) — уникальный идентификатор, состоящий только из цифр, латинских букв и символов `_`, `.` и `-`.
- Каждое правило жизненного цикла включает в себя:

  - Фильтр (параметр `Filter`) для выбора объектов, попадающих под правило. Может содержать один или два вида фильтрации:

    - По префиксу [ключа](../about#s3-concepts-about-object-key) объекта (параметр `Prefix`). Примеры префиксов: `image`, `image/`, `image/photo`.

      Одно правило может содержать только один префикс. Чтобы фильтровать объекты по нескольким префиксам, нужно создать отдельное правило для каждого из префиксов.

    - По [тегам](../features#s3-concepts-features-tagging) объекта (параметр `Tag` или `Tags`).

  - Время жизни объекта (параметр `Expiration`). Определяет количество дней, через которое объект будет удален.

- Для сокращения расходов на хранение рекомендуется прерывать незавершенные составные загрузки с помощью параметра `AbortIncompleteMultipartUpload`. Он определяет количество дней после инициализации составной загрузки, по истечении которых незавершенная загрузка будет прервана, а загруженные части — удалены.

- После добавления правила оно автоматически применяется к соответствующим объектам или версиям объектов в бакете.

    Далее объекты удаляются в фоновом режиме: сначала, по истечении времени жизни, становятся недоступными, а затем удаляются в порядке очереди в течение следующих 24 часов.

Ограничения:

- Для каждого бакета можно установить не более 50 правил.
- При создании правил через API размер XML-файла с правилами не должен превышать 512 КБ.

Правила жизненного цикла работают асинхронно в фоновом режиме и не влияют на производительность сервиса VK Object Storage.

## Конфигурация правил жизненного цикла {params[number=1.1;position=prefix;anchor=s3-concepts-lifecycle-config]}

- `ID` — уникальный идентификатор правила.
- `Status` — статус правила. Возможные значения: `Enabled` — правило применяется, `Disabled` — правило не применяется.

Для JSON-конфигурации все правила задаются в виде массива (array) `Rules`, содержащего элементы `Rules[i]` формата `object`.

<warn>



Перед использованием шаблонов для [установки](../../instructions/manage-lifecycle#s3-instructions-manage-lifecycle) конфигурации необходимо:

- в блоке `Expiration` из элементов `Days`, `ExpiredObjectDeleteMarker` оставить только один и удалить остальные;
- удалить все комментарии `// <ТЕКСТ_КОММЕНТАРИЯ>`;
- заполнить поля необходимыми значениями;
- удалить элемент конфигурации `NoncurrentVersionExpiration`, если бакет без версионирования.

В противном случае выполнение команды AWS CLI может завершиться ошибкой.

</warn>

<details>
<summary>Шаблон конфигурации с префиксом и несколькими тегами в формате JSON</summary>


```json
{
  "Rules": [
    {
      "ID": "Object expiration rule",
      "Status": "Enabled",
      "Expiration": {
        "Days": 1,                                       // Указывается вместо ExpiredObjectDeleteMarker
        "ExpiredObjectDeleteMarker": true                // Указывается вместо Days (только для бакетов с версионированием)
      },
      "ID": "string",
      "Status": "Enabled",
      "Filter": {
        "And": {
          "Prefix": "string",
          "Tags": [
            { "Key": "tagKey1", "Value": "tagValue1" },
            { "Key": "tagKey2", "Value": "tagValue2" },
            { "Key": "tagKey3", "Value": "tagValue3" }
          ]
        }
      },
      "NoncurrentVersionExpiration": {                   // Только для бакетов с версионированием
        "NoncurrentDays": 30,
        "NewerNoncurrentVersions": 50
      },
      "AbortIncompleteMultipartUpload": {                // Прерывание незавершенных составных загрузок
        "DaysAfterInitiation": 7
      }
    }
  ]
}
```

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Expiration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Срок жизни объекта. В зависимости от текущей версии объекта, [статуса версионирования](../versioning#s3-concepts-versioning-status) и наличия [маркера удаления](../versioning#s3-concepts-versioning-delete-marker), по истечении этого срока к объекту применится одно из действий.

Для бакета с выключенным версионированием объект удаляется безвозвратно.

Для бакета с включенным версионированием.

- Текущая версия не маркер удаления — создается маркер удаления и становится текущей версией.
- Текущая версия маркер удаления — ничего не происходит. Однако если нет других версий и вместо `Days` используется `ExpiredObjectDeleteMarker`, маркер удаления будет удален.

Для бакета с приостановленным версионированием.

- `null` — единственная версия: удалится версия `null`.
- Версий несколько и текущая — `null`: удалится версия `null`. Если после удаления версии `null` останутся другие версии объекта, будет создан маркер удаления с версией `null`.
- Версий несколько и текущая не `null`: будет только создан маркер удаления с версией `null`.
- Текущая версия маркер удаления — ничего не происходит. Однако если нет других версий и вместо `Days` используется `ExpiredObjectDeleteMarker`, маркер удаления будет удален.

Задается с помощью элементов конфигурации `Days` или `ExpiredObjectDeleteMarker`.

Формат: `object`.

Полный путь: `Rules[i]` → `Expiration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество дней после загрузки в бакет.

Несовместимо с элементом конфигурации `Rules[i]` → `Expiration` → `ExpiredObjectDeleteMarker`.

Формат: `integer`.

Полный путь: `Rules[i]` → `Expiration` → `Days`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ExpiredObjectDeleteMarker`

(только для бакетов с версионированием)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Опция, которая определяет, нужно ли удалять из бакета маркер удаления объекта, когда других версий этого объекта не осталось.

Формат: `boolean` в значении `true`.

Полный путь: `Rules[i]` → `Expiration` → `ExpiredObjectDeleteMarker`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальный идентификатор правила.

Формат: `string`.

Полный путь: `Rules[i]` → `ID`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Статус правила.

Формат: `string`.

Возможные значения:

- `Enabled` — правило применяется;
- `Disabled` — правило не применяется.

Полный путь: `Rules[i]` → `Status`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Filter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Фильтр по объектам, к которым применяется правило.

Формат: `object`.

Полный путь: `Rules[i]` → `Filter`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`And`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Элемент конфигурации, который применяется при использовании в одном правиле и фильтрации по префиксу, и по нескольким тегам.

Формат: `object`.

Полный путь: `Rules[i]` → `Filter` → `And`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Prefix`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Префикс [ключа объекта](../about#s3-concepts-about-object-key)

Формат: `string`.

Полный путь: `Rules[i]` → `Filter` → `And` → `Prefix`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Tags`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Теги](../features#s3-concepts-features-tagging) объекта в виде массива (array). Каждый элемент массива `Tags[i]` имеет формат `object` и содержит пары ключ/значение `Key` и `Value`.

Формат: `array`.

Полный путь: `Rules[i]` → `Filter` → `And` → `Tags`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ключ [тега](../features#s3-concepts-features-tagging).

Формат: `string`.

Полный путь: `Rules[i]` → `Filter` → `And` → `Tags[i]` → `Key`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Value`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Значение [тега](../features#s3-concepts-features-tagging).

Формат: `string`.

Полный путь: `Rules[i]` → `Filter` → `And` → `Tags[i]` → `Value`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NoncurrentVersionExpiration`

(только для бакетов с версионированием)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Условия удаления неактуальных версий объекта.

Формат: `object`.

Полный путь: `Rules[i]` → `NoncurrentVersionExpiration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NoncurrentDays`

(только для бакетов с версионированием)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество дней, в течение которых хранится неактуальная версия объекта, после чего эта версия удаляется.

Если использовать совместно с `NewerNoncurrentVersions`, удаление неактуальной версии выполнится только при достижении обоих лимитов.

Формат: `integer`.

Полный путь: `Rules[i]` → `NoncurrentVersionExpiration` → `NoncurrentDays`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NewerNoncurrentVersions`

(только для бакетов с версионированием)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество хранимых неактуальных версий объекта. При достижении указанного лимита, старые версии объекта будут удаляться автоматически.

Если использовать совместно с `NoncurrentDays`, удаление неактуальной версии выполнится только при достижении обоих лимитов.

Формат: `integer`, но не более 100.

Полный путь: `Rules[i]` → `NoncurrentVersionExpiration` → `NewerNoncurrentVersions`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AbortIncompleteMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Условия прерывания незавершенных составных загрузок.

- Если составная загрузка не завершена в течение указанного в `DaysAfterInitiation` количества дней после инициализации, VK Object Storage прерывает составную загрузку и удаляет все связанные с ней загруженные части.
- Если составная загрузка завершена в течение указанного количества дней, никаких действий по этому правилу не выполняется.

Правило применяется ко всем незавершенным загрузкам, в том числе к уже существующим. `AbortIncompleteMultipartUpload` не удаляет объекты, только незавершенные части загружаемого объекта.

Формат: `object`.

Полный путь: `Rules[i]` → `AbortIncompleteMultipartUpload`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DaysAfterInitiation`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество дней после инициализации составной загрузки, по истечении которых незавершенная загрузка прерывается.

Формат: `integer`.

Полный путь: `Rules[i]` → `AbortIncompleteMultipartUpload` → `DaysAfterInitiation`</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Шаблон конфигурации только с префиксами в формате JSON</summary>


```json
{
  "Rules": [
    {
      "Expiration": {
        "Days": 30,                              // Указывается вместо ExpiredObjectDeleteMarker
        "ExpiredObjectDeleteMarker": true        // Указывается вместо Days (только для бакетов с версионированием)
      },
      "ID": "string",
      "Status": "Enabled",
      "Filter": {
        "Prefix": "string"
      },
      "NoncurrentVersionExpiration": {           // Только для бакетов с версионированием
        "NoncurrentDays": 30,
        "NewerNoncurrentVersions": 50
      },
      "AbortIncompleteMultipartUpload": {        // Прерывание незавершенных составных загрузок
        "DaysAfterInitiation": 7
      }
    }
  ]
}
```

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Expiration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Срок жизни объекта. В зависимости от текущей версии объекта, [статуса версионирования](../versioning#s3-concepts-versioning-status) и наличия [маркера удаления](../versioning#s3-concepts-versioning-delete-marker), по истечении этого срока к объекту применится одно из действий.

Для бакета с выключенным версионированием объект удаляется безвозвратно.

Для бакета с включенным версионированием.

- Текущая версия не маркер удаления — создается маркер удаления и становится текущей версией.
- Текущая версия маркер удаления — ничего не происходит. Однако если нет других версий и вместо `Days` используется `ExpiredObjectDeleteMarker`, маркер удаления будет удален.

Для бакета с приостановленным версионированием.

- `null` — единственная версия: удалится версия `null`.
- Версий несколько и текущая — `null`: удалится версия `null`. Если после удаления версии `null` останутся другие версии объекта, будет создан маркер удаления с версией `null`.
- Версий несколько и текущая не `null`: будет только создан маркер удаления с версией `null`.
- Текущая версия маркер удаления — ничего не происходит. Однако если нет других версий и вместо `Days` используется `ExpiredObjectDeleteMarker`, маркер удаления будет удален.

Задается с помощью элементов конфигурации `Days` или `ExpiredObjectDeleteMarker`.

Формат: `object`.

Полный путь: `Rules[i]` → `Expiration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество дней после загрузки в бакет.

Несовместимо с элементом конфигурации `Rules[i]` → `Expiration` → `ExpiredObjectDeleteMarker`.

Формат: `integer`.

Полный путь: `Rules[i]` → `Expiration` → `Days`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ExpiredObjectDeleteMarker`

(только для бакетов с версионированием)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Опция, которая определяет, нужно ли удалять из бакета маркер удаления объекта, когда других версий этого объекта не осталось.

Формат: `boolean` в значении `true`.

Полный путь: `Rules[i]` → `Expiration` → `ExpiredObjectDeleteMarker`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальный идентификатор правила.

Формат: `string`.

Полный путь: `Rules[i]` → `ID`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Статус правила.

Формат: `string`.

Возможные значения:

- `Enabled` — правило применяется;
- `Disabled` — правило не применяется.

Полный путь: `Rules[i]` → `Status`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Filter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Фильтр по объектам, к которым применяется правило.

Формат: `object`.

Полный путь: `Rules[i]` → `Filter`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Prefix`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Префикс [ключа объекта](../about#s3-concepts-about-object-key)

Формат: `string`.

Полный путь: `Rules[i]` → `Filter` → `Prefix`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NoncurrentVersionExpiration`

(только для бакетов с версионированием)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Условия удаления неактуальных версий объекта.

Формат: `object`.

Полный путь: `Rules[i]` → `NoncurrentVersionExpiration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NoncurrentDays`

(только для бакетов с версионированием)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество дней, в течение которых хранится неактуальная версия объекта, после чего эта версия удаляется.

Если использовать совместно с `NewerNoncurrentVersions`, удаление неактуальной версии выполнится только при достижении обоих лимитов.

Формат: `integer`.

Полный путь: `Rules[i]` → `NoncurrentVersionExpiration` → `NoncurrentDays`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NewerNoncurrentVersions`

(только для бакетов с версионированием)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество хранимых неактуальных версий объекта. При достижении указанного лимита, старые версии объекта будут удаляться автоматически.

Если использовать совместно с `NoncurrentDays`, удаление неактуальной версии выполнится только при достижении обоих лимитов.

Формат: `integer`, но не более 100.

Полный путь: `Rules[i]` → `NoncurrentVersionExpiration` → `NewerNoncurrentVersions`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AbortIncompleteMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Условия прерывания незавершенных составных загрузок.

- Если составная загрузка не завершена в течение указанного в `DaysAfterInitiation` количества дней после инициализации, VK Object Storage прерывает составную загрузку и удаляет все связанные с ней загруженные части.
- Если составная загрузка завершена в течение указанного количества дней, никаких действий по этому правилу не выполняется.

Правило применяется ко всем незавершенным загрузкам, в том числе к уже существующим. `AbortIncompleteMultipartUpload` не удаляет объекты, только незавершенные части загружаемого объекта.

Формат: `object`.

Полный путь: `Rules[i]` → `AbortIncompleteMultipartUpload`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DaysAfterInitiation`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество дней после инициализации составной загрузки, по истечении которых незавершенная загрузка прерывается.

Формат: `integer`.

Полный путь: `Rules[i]` → `AbortIncompleteMultipartUpload` → `DaysAfterInitiation`</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Шаблон конфигурации только по одному тегу в формате JSON</summary>


```json
{
  "Rules": [
    {
      "Expiration": {
        "Days": 30,                              // Указывается вместо ExpiredObjectDeleteMarker
        "ExpiredObjectDeleteMarker": true        // Указывается вместо Days (только для бакетов с версионированием)
      },
      "ID": "string",
      "Status": "Enabled",
      "Filter": {
        "Tag": { "Key": "env", "Value": "prod" }
      },
      "NoncurrentVersionExpiration": {           // Только для бакетов с версионированием
        "NoncurrentDays": 30,
        "NewerNoncurrentVersions": 50
      },
      "AbortIncompleteMultipartUpload": {        // Прерывание незавершенных составных загрузок
        "DaysAfterInitiation": 7
      }
    }
  ]
}
```
<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Имя</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Expiration`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Срок жизни объекта. В зависимости от текущей версии объекта, [статуса версионирования](../versioning#s3-concepts-versioning-status) и наличия [маркера удаления](../versioning#s3-concepts-versioning-delete-marker), по истечении этого срока к объекту применится одно из действий.

Для бакета с выключенным версионированием объект удаляется безвозвратно.

Для бакета с включенным версионированием.

- Текущая версия не маркер удаления — создается маркер удаления и становится текущей версией.
- Текущая версия маркер удаления — ничего не происходит. Однако если нет других версий и вместо `Days` используется `ExpiredObjectDeleteMarker`, маркер удаления будет удален.

Для бакета с приостановленным версионированием.

- `null` — единственная версия: удалится версия `null`.
- Версий несколько и текущая — `null`: удалится версия `null`. Если после удаления версии `null` останутся другие версии объекта, будет создан маркер удаления с версией `null`.
- Версий несколько и текущая не `null`: будет только создан маркер удаления с версией `null`.
- Текущая версия маркер удаления — ничего не происходит. Однако если нет других версий и вместо `Days` используется `ExpiredObjectDeleteMarker`, маркер удаления будет удален.

Задается с помощью элементов конфигурации `Days` или `ExpiredObjectDeleteMarker`.

Формат: `object`.

Полный путь: `Rules[i]` → `Expiration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Days`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество дней после загрузки в бакет.

Несовместимо с элементом конфигурации `Rules[i]` → `Expiration` → `ExpiredObjectDeleteMarker`.

Формат: `integer`.

Полный путь: `Rules[i]` → `Expiration` → `Days`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ExpiredObjectDeleteMarker`

(только для бакетов с версионированием)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Опция, которая определяет, нужно ли удалять из бакета маркер удаления объекта, когда других версий этого объекта не осталось.

Несовместимо с элементом конфигурации `Rules[i]` → `Expiration` → `Days`.

Формат: `boolean` в значении `true`.

Полный путь: `Rules[i]` → `Expiration` → `ExpiredObjectDeleteMarker`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ID`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальный идентификатор правила.

Формат: `string`.

Полный путь: `Rules[i]` → `ID`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Status`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Статус правила.

Формат: `string`.

Возможные значения:

- `Enabled` — правило применяется;
- `Disabled` — правило не применяется.

Полный путь: `Rules[i]` → `Status`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Filter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Фильтр по объектам, к которым применяется правило.

Формат: `object`.

Полный путь: `Rules[i]` → `Filter`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Tag`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Тег](../features#s3-concepts-features-tagging) объекта в виде пары ключ/значение `Key` и `Value`.

Формат: `object`.

Полный путь: `Rules[i]` → `Filter` → `Tag`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NoncurrentVersionExpiration`

(только для бакетов с версионированием)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Условия удаления неактуальных версий объекта.

Формат: `object`.

Полный путь: `Rules[i]` → `NoncurrentVersionExpiration`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NoncurrentDays`

(только для бакетов с версионированием)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество дней, в течение которых хранится неактуальная версия объекта, после чего эта версия удаляется.

Если использовать совместно с `NewerNoncurrentVersions`, удаление неактуальной версии выполнится только при достижении обоих лимитов.

Формат: `integer`.

Полный путь: `Rules[i]` → `NoncurrentVersionExpiration` → `NoncurrentDays`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NewerNoncurrentVersions`

(только для бакетов с версионированием)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество хранимых неактуальных версий объекта. При достижении указанного лимита, старые версии объекта будут удаляться автоматически.

Если использовать совместно с `NoncurrentDays`, удаление неактуальной версии выполнится только при достижении обоих лимитов.

Формат: `integer`, но не более 100.

Полный путь: `Rules[i]` → `NoncurrentVersionExpiration` → `NewerNoncurrentVersions`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AbortIncompleteMultipartUpload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Условия прерывания незавершенных составных загрузок.

- Если составная загрузка не завершена в течение указанного в `DaysAfterInitiation` количества дней после инициализации, VK Object Storage прерывает составную загрузку и удаляет все связанные с ней загруженные части.
- Если составная загрузка завершена в течение указанного количества дней, никаких действий по этому правилу не выполняется.

Правило применяется ко всем незавершенным загрузкам, в том числе к уже существующим. `AbortIncompleteMultipartUpload` не удаляет объекты, только незавершенные части загружаемого объекта.

Формат: `object`.

Полный путь: `Rules[i]` → `AbortIncompleteMultipartUpload`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DaysAfterInitiation`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Количество дней после инициализации составной загрузки, по истечении которых незавершенная загрузка прерывается.

Формат: `integer`.

Полный путь: `Rules[i]` → `AbortIncompleteMultipartUpload` → `DaysAfterInitiation`</p></td>
</tr>
</tbody>
</table>
</details>
