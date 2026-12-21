# {heading(Управление топиками через Kafka CLI)[id=kafka_topics]}

{ifdef(public)}
{include(/ru/_includes/_dp-unavailable.md)}
{/ifdef}

С помощью Kafka CLI можно создать {linkto(../../concepts/entities#kafka_entities_topic)[text=топик]} Managed Kafka, посмотреть его параметры, изменить настройки и удалить топик.

Доступные действия с топиками зависят от роли, которую назначают пользователю Managed Kafka при {linkto(../create#kafka_create)[text=создании экземпляра]} или {linkto(../management#kafka_user-add)[text=добавлении учетной записи]}:

- `Владелец кластера`: может {linkto(#kafka_topics_create)[text=создавать топики]}, {linkto(#kafka_topics_view)[text=просматривать их параметры]}, {linkto(#kafka_topics_partitions)[text=увеличивать количество партиций]}, {linkto(#kafka_topics_retention)[text=изменять срок хранения сообщений]} и {linkto(#kafka_topics_delete)[text=удалять топики]}.
- `Стандартный пользователь`: может {linkto(#kafka_topics_create)[text=создавать топики]}, {linkto(#kafka_topics_view)[text=просматривать их параметры]}, {linkto(#kafka_topics_partitions)[text=увеличивать количество партиций]}, {linkto(#kafka_topics_retention)[text=изменять срок хранения сообщений]} и {linkto(#kafka_topics_delete)[text=удалять топики]}.
- `Наблюдатель` и `Аудитор безопасности`: могут {linkto(#kafka_topics_view)[text=просматривать список топиков и их параметры]}.

## {heading(Создание топика)[id=kafka_topics_create]}

1. {linkto(../connections/connect#kafka_connect-kafka-cli)[text=Подключитесь]} к экземпляру сервиса через Kafka CLI.
1. Создайте топик с нужным количеством {linkto(../../concepts/entities#kafka_entities_partition)[text=партиций]} и {linkto(../../concepts/entities#kafka_entities_replica)[text=фактором репликации]}:

   {tabs}

   {tab(Linux/macOS)}

   ```bash
   "${K_CLI_BASE}/kafka-topics" \
       --command-config "${K_CONFIG}" \
       --bootstrap-server "${K_BOOTSTRAP}" \
       --create \
       --topic <ИМЯ_ТОПИКА> \
       --partitions <КОЛИЧЕСТВО_ПАРТИЦИЙ> \
       --replication-factor <ФАКТОР_РЕПЛИКАЦИИ>
   ```

   {/tab}

   {tab(Windows)}

   ```powershell
   & "$env:K_CLI_BASE\kafka-topics.bat" `
       --command-config "$env:K_CONFIG" `
       --bootstrap-server "$env:K_BOOTSTRAP" `
       --create `
       --topic <ИМЯ_ТОПИКА> `
       --partitions <КОЛИЧЕСТВО_ПАРТИЦИЙ> `
       --replication-factor <ФАКТОР_РЕПЛИКАЦИИ>
   ```

   {/tab}

   {/tabs}

   Здесь:

   - `<ИМЯ_ТОПИКА>` — имя создаваемого топика, например `test-topic`.
   - `<КОЛИЧЕСТВО_ПАРТИЦИЙ>` — нужное количество партиций.
   - `<ФАКТОР_РЕПЛИКАЦИИ>` — количество копий каждой партиции. Значение не может превышать количество узлов-брокеров в экземпляре сервиса. Их количество можно {linkto(../management#kafka_view)[text=посмотреть]} на вкладке **Архитектура** страницы экземпляра сервиса.

   После создания топика в терминале появится сообщение: `Created topic <ИМЯ_ТОПИКА>.`.

1. {linkto(#kafka_topics_view)[text=Проверьте]}, что топик появился в списке.

## {heading(Просмотр топиков и их параметров)[id=kafka_topics_view]}

1. {linkto(../connections/connect#kafka_connect-kafka-cli)[text=Подключитесь]} к экземпляру сервиса через Kafka CLI.
1. Получите список топиков:

   {tabs}

   {tab(Linux/macOS)}

   ```bash
   "${K_CLI_BASE}/kafka-topics" \
       --command-config "${K_CONFIG}" \
       --bootstrap-server "${K_BOOTSTRAP}" \
       --list
   ```

   {/tab}

   {tab(Windows)}

   ```powershell
   & "$env:K_CLI_BASE\kafka-topics.bat" `
       --command-config "$env:K_CONFIG" `
       --bootstrap-server "$env:K_BOOTSTRAP" `
       --list
   ```

   {/tab}

   {/tabs}

1. Посмотрите параметры нужного топика:

   {tabs}

   {tab(Linux/macOS)}

   ```bash
   "${K_CLI_BASE}/kafka-topics" \
       --command-config "${K_CONFIG}" \
       --bootstrap-server "${K_BOOTSTRAP}" \
       --describe \
       --topic <ИМЯ_ТОПИКА>
   ```

   {/tab}

   {tab(Windows)}

   ```powershell
   & "$env:K_CLI_BASE\kafka-topics.bat" `
       --command-config "$env:K_CONFIG" `
       --bootstrap-server "$env:K_BOOTSTRAP" `
       --describe `
       --topic <ИМЯ_ТОПИКА>
   ```

   {/tab}

   {/tabs}

   Здесь `<ИМЯ_ТОПИКА>` — имя топика из полученного списка.

    В выводе отобразится количество партиций, фактор репликации, конфигурация топика и информация о каждой партиции.

## {heading(Увеличение количества партиций)[id=kafka_topics_partitions]}

{note:warn}
Количество партиций нельзя уменьшить.
{/note}

Если сообщения распределяются по {linkto(../../concepts/entities#kafka-entities-order)[text=ключу]}, увеличение числа партиций может изменить распределение новых сообщений и порядок их обработки. Существующие сообщения останутся в прежних партициях.

1. {linkto(../connections/connect#kafka_connect-kafka-cli)[text=Подключитесь]} к экземпляру сервиса через Kafka CLI.
1. Посмотрите текущее количество партиций топика:

   {tabs}

   {tab(Linux/macOS)}

   ```bash
   "${K_CLI_BASE}/kafka-topics" \
       --command-config "${K_CONFIG}" \
       --bootstrap-server "${K_BOOTSTRAP}" \
       --describe \
       --topic <ИМЯ_ТОПИКА>
   ```

   {/tab}

   {tab(Windows)}

   ```powershell
   & "$env:K_CLI_BASE\kafka-topics.bat" `
       --command-config "$env:K_CONFIG" `
       --bootstrap-server "$env:K_BOOTSTRAP" `
       --describe `
       --topic <ИМЯ_ТОПИКА>
   ```

   {/tab}

   {/tabs}

   Здесь `<ИМЯ_ТОПИКА>` — имя изменяемого топика.

   Текущее количество партиций будет указано в поле `PartitionCount`.

1. Укажите новое общее количество партиций, которое больше текущего:

   {tabs}

   {tab(Linux/macOS)}

   ```bash
   "${K_CLI_BASE}/kafka-topics" \
       --command-config "${K_CONFIG}" \
       --bootstrap-server "${K_BOOTSTRAP}" \
       --alter \
       --topic <ИМЯ_ТОПИКА> \
       --partitions <НОВОЕ_КОЛИЧЕСТВО_ПАРТИЦИЙ>
   ```

   {/tab}

   {tab(Windows)}

   ```powershell
   & "$env:K_CLI_BASE\kafka-topics.bat" `
       --command-config "$env:K_CONFIG" `
       --bootstrap-server "$env:K_BOOTSTRAP" `
       --alter `
       --topic <ИМЯ_ТОПИКА> `
       --partitions <НОВОЕ_КОЛИЧЕСТВО_ПАРТИЦИЙ>
   ```

   {/tab}

   {/tabs}

   Здесь `<НОВОЕ_КОЛИЧЕСТВО_ПАРТИЦИЙ>` — общее количество партиций после изменения.

1. Проверьте, что значение `PartitionCount` совпадает с указанным новым количеством:

   {tabs}

   {tab(Linux/macOS)}

   ```bash
   "${K_CLI_BASE}/kafka-topics" \
       --command-config "${K_CONFIG}" \
       --bootstrap-server "${K_BOOTSTRAP}" \
       --describe \
       --topic <ИМЯ_ТОПИКА>
   ```

   {/tab}

   {tab(Windows)}

   ```powershell
   & "$env:K_CLI_BASE\kafka-topics.bat" `
       --command-config "$env:K_CONFIG" `
       --bootstrap-server "$env:K_BOOTSTRAP" `
       --describe `
       --topic <ИМЯ_ТОПИКА>
   ```

   {/tab}

   {/tabs}

## {heading(Изменение срока хранения сообщений)[id=kafka_topics_retention]}

Параметр `retention.ms` задает срок хранения сообщений в миллисекундах, если `cleanup.policy` имеет значение `delete` или `delete,compact`. По умолчанию в Managed Kafka используется `delete`, а срок хранения не ограничен (`retention.ms=-1`).

{ifndef(public)}
Брокер {linkto(../../concepts/storage#kafka-storage-retention-time)[text=удаляет сообщения]} целыми сегментами, поэтому фактический срок хранения может быть больше заданного.
{/ifndef}

{note:warn}
Сокращение срока хранения может привести к удалению ранее записанных сообщений. Kafka удаляет их вместе с сегментами лога, поэтому удаление происходит не сразу.
{/note}

1. {linkto(../connections/connect#kafka_connect-kafka-cli)[text=Подключитесь]} к экземпляру сервиса через Kafka CLI.
1. Установите нужный срок хранения сообщений:

   {tabs}

   {tab(Linux/macOS)}

   ```bash
   "${K_CLI_BASE}/kafka-configs" \
       --command-config "${K_CONFIG}" \
       --bootstrap-server "${K_BOOTSTRAP}" \
       --alter \
       --entity-type topics \
       --entity-name <ИМЯ_ТОПИКА> \
       --add-config retention.ms=<СРОК_ХРАНЕНИЯ>
   ```

   {/tab}

   {tab(Windows)}

   ```powershell
   & "$env:K_CLI_BASE\kafka-configs.bat" `
       --command-config "$env:K_CONFIG" `
       --bootstrap-server "$env:K_BOOTSTRAP" `
       --alter `
       --entity-type topics `
       --entity-name <ИМЯ_ТОПИКА> `
       --add-config retention.ms=<СРОК_ХРАНЕНИЯ>
   ```

   {/tab}

   {/tabs}

   Здесь:

   - `<ИМЯ_ТОПИКА>` — название изменяемого топика.
   - `<СРОК_ХРАНЕНИЯ>` — срок хранения сообщений в миллисекундах. Пример: `86400000` — одни сутки.

   После изменения срока хранения в терминале появится сообщение: `Completed updating config for topic <ИМЯ_ТОПИКА>`.
1. Проверьте значение параметра:

   {tabs}

   {tab(Linux/macOS)}

   ```bash
   "${K_CLI_BASE}/kafka-configs" \
       --command-config "${K_CONFIG}" \
       --bootstrap-server "${K_BOOTSTRAP}" \
       --describe \
       --entity-type topics \
       --entity-name <ИМЯ_ТОПИКА>
   ```

   {/tab}

   {tab(Windows)}

   ```powershell
   & "$env:K_CLI_BASE\kafka-configs.bat" `
       --command-config "$env:K_CONFIG" `
       --bootstrap-server "$env:K_BOOTSTRAP" `
       --describe `
       --entity-type topics `
       --entity-name <ИМЯ_ТОПИКА>
   ```

   {/tab}

   {/tabs}

   В выводе должна появиться строка `retention.ms` с указанным сроком хранения.

## {heading(Изменение параметров сегментов)[id=kafka_topics_segments]}

Для отдельного топика можно изменить предельный размер сегмента (`segment.bytes`) и время до его смены (`segment.ms`). Меньшие сегменты увеличивают число файлов на брокере. Эти параметры не задают срок и размер хранения сообщений.

{note:info}
При уменьшении значений сегменты могут раньше стать доступны для удаления по действующим правилам хранения или для компакции. Удаленные данные не восстановить.
{/note}

1. {linkto(../connections/connect#kafka_connect-kafka-cli)[text=Подключитесь]} к экземпляру сервиса через Kafka CLI.
1. Установите нужные параметры сегментов топика:

   {tabs}

   {tab(Linux/macOS)}

   ```console
   "${K_CLI_BASE}/kafka-configs" \
      --command-config "${K_CONFIG}" \
      --bootstrap-server "${K_BOOTSTRAP}" \
      --alter \
      --entity-type topics \
      --entity-name <ИМЯ_ТОПИКА> \
      --add-config segment.bytes=<РАЗМЕР_СЕГМЕНТА>,segment.ms=<ВРЕМЯ_ДО_СМЕНЫ_СЕГМЕНТА>
   ```

   {/tab}

   {tab(Windows)}

   ```powershell
   & "$env:K_CLI_BASE\kafka-configs.bat" `
      --command-config "$env:K_CONFIG" `
      --bootstrap-server "$env:K_BOOTSTRAP" `
      --alter `
      --entity-type topics `
      --entity-name <ИМЯ_ТОПИКА> `
      --add-config segment.bytes=<РАЗМЕР_СЕГМЕНТА>,segment.ms=<ВРЕМЯ_ДО_СМЕНЫ_СЕГМЕНТА>
   ```

   {/tab}

   {/tabs}

   Здесь:

   - `<ИМЯ_ТОПИКА>` — название изменяемого топика.
   - `<РАЗМЕР_СЕГМЕНТА>` — размер сегмента в байтах, не меньше `1048576` (1 мебибайт). Пример: `268435456` — 256 мебибайт.
   - `<ВРЕМЯ_ДО_СМЕНЫ_СЕГМЕНТА>` — время до смены сегмента в миллисекундах, не меньше `1`. Пример: `86400000` — одни сутки. После истечения этого времени при продолжающейся публикации брокер создаст новый сегмент при следующей записи.

   Чтобы изменить только один параметр, оставьте в `--add-config` только соответствующую пару `параметр=значение`.

   После изменения параметров в терминале появится сообщение: `Completed updating config for topic <ИМЯ_ТОПИКА>.`.

1. Проверьте значения параметров:

   {tabs}

   {tab(Linux/macOS)}

   ```console
   "${K_CLI_BASE}/kafka-configs" \
      --command-config "${K_CONFIG}" \
      --bootstrap-server "${K_BOOTSTRAP}" \
      --describe \
      --entity-type topics \
      --entity-name <ИМЯ_ТОПИКА>
   ```

   {/tab}

   {tab(Windows)}

   ```powershell
   & "$env:K_CLI_BASE\kafka-configs.bat" `
      --command-config "$env:K_CONFIG" `
      --bootstrap-server "$env:K_BOOTSTRAP" `
      --describe `
      --entity-type topics `
      --entity-name <ИМЯ_ТОПИКА>
   ```

   {/tab}

   {/tabs}

   В выводе должны появиться строки `segment.bytes` и `segment.ms` с указанными значениями. Проверка подтверждает применение настроек, но не завершение очистки данных.

## {heading(Включение компакции)[id=kafka_topics_compaction]}

Компакция (`cleanup.policy=compact`) удаляет предыдущие значения ключей в пределах каждой партиции. Включайте ее для топиков состояния, где нужны актуальные значения, а не полная история событий. Брокер обрабатывает закрытые сегменты в фоне, поэтому несколько версий ключа могут оставаться доступными для чтения.

{note:info}
Перед включением компакции убедитесь, что поставщики публикуют сообщения с ключами и направляют обновления одного ключа в одну партицию. Брокер отклоняет новые сообщения без ключа, а ранее записанные бесключевые сообщения очиститель лога может удалить. При переходе на `compact` ограничения `retention.ms` и `retention.bytes` перестают действовать.
{/note}

Для удаления значения ключа передавайте `null`, а не пустую строку.

{ifndef(public)}
Потребитель {linkto(../../concepts/storage#kafka-storage-tombstone)[text=восстанавливает состояние]} по сообщениям и маркерам удаления, пока они доступны в топике.
{/ifndef}

1. {linkto(../connections/connect#kafka_connect-kafka-cli)[text=Подключитесь]} к экземпляру сервиса через Kafka CLI.
1. Включите компакцию для топика:

   {tabs}

   {tab(Linux/macOS)}

   ```bash
   "${K_CLI_BASE}/kafka-configs" \
       --command-config "${K_CONFIG}" \
       --bootstrap-server "${K_BOOTSTRAP}" \
       --alter \
       --entity-type topics \
       --entity-name <ИМЯ_ТОПИКА> \
       --add-config cleanup.policy=compact
   ```

   {/tab}

   {tab(Windows)}

   ```powershell
   & "$env:K_CLI_BASE\kafka-configs.bat" `
      --command-config "$env:K_CONFIG" `
      --bootstrap-server "$env:K_BOOTSTRAP" `
      --alter `
      --entity-type topics `
      --entity-name <ИМЯ_ТОПИКА> `
      --add-config cleanup.policy=compact
   ```

   {/tab}

   {/tabs}

   Здесь `<ИМЯ_ТОПИКА>` — название изменяемого топика.

   После изменения политики в терминале появится сообщение: `Completed updating config for topic <ИМЯ_ТОПИКА>.`.

1. Проверьте значение параметра:

   {tabs}

   {tab(Linux/macOS)}

   ```console
   "${K_CLI_BASE}/kafka-configs" \
      --command-config "${K_CONFIG}" \
      --bootstrap-server "${K_BOOTSTRAP}" \
      --describe \
      --entity-type topics \
      --entity-name <ИМЯ_ТОПИКА>
   ```

   {/tab}

   {tab(Windows)}

   ```powershell
   & "$env:K_CLI_BASE\kafka-configs.bat" `
      --command-config "$env:K_CONFIG" `
      --bootstrap-server "$env:K_BOOTSTRAP" `
      --describe `
      --entity-type topics `
      --entity-name <ИМЯ_ТОПИКА>
   ```

   {/tab}

   {/tabs}

   В выводе должна появиться строка `cleanup.policy` со значением `compact`. Это подтверждает применение политики, но не завершение компакции.

## {heading(Проверка действующих настроек топика)[id=kafka_topics_config_check]}

Проверьте настройки, чтобы узнать, какие правила хранения и очистки действуют для топика, в том числе унаследованные от экземпляра.

1. {linkto(../connections/connect#kafka_connect-kafka-cli)[text=Подключитесь]} к экземпляру сервиса через Kafka CLI.
1. Получите действующие настройки топика:

   {tabs}

   {tab(Linux/macOS)}

   ```console
   "${K_CLI_BASE}/kafka-configs" \
      --command-config "${K_CONFIG}" \
      --bootstrap-server "${K_BOOTSTRAP}" \
      --describe --all \
      --entity-type topics \
      --entity-name <ИМЯ_ТОПИКА>
   ```

   {/tab}

   {tab(Windows)}

   ```powershell
   & "$env:K_CLI_BASE\kafka-configs.bat" `
      --command-config "$env:K_CONFIG" `
      --bootstrap-server "$env:K_BOOTSTRAP" `
      --describe --all `
      --entity-type topics `
      --entity-name <ИМЯ_ТОПИКА>
   ```

   {/tab}

   {/tabs}

   Здесь `<ИМЯ_ТОПИКА>` — название существующего топика.

   Опция `--all` включает в вывод унаследованные значения. Без нее видны только собственные настройки топика.
1. Найдите в выводе нужные параметры и сравните их значения с ожидаемыми:

   - `cleanup.policy` — политика очистки;
   - `retention.ms` — срок хранения в миллисекундах, `-1` отключает ограничение;
   - `retention.bytes` — максимальный размер данных одной партиции в байтах, `-1` отключает ограничение;
   - `segment.bytes` — предельный размер сегмента в байтах;
   - `segment.ms` — время до смены сегмента в миллисекундах.

   Для топиков с компакцией проверьте также `min.cleanable.dirty.ratio`, `min.compaction.lag.ms`, `max.compaction.lag.ms` и `delete.retention.ms`.

   Поле `synonyms` показывает источники значений. Источник `DYNAMIC_TOPIC_CONFIG` означает собственную настройку топика. Она важнее общего значения экземпляра.

   Если значения совпадают с ожидаемыми, настройки применены. Проверка не подтверждает завершение очистки. Старые сообщения и файлы могут оставаться до ее выполнения.

## {heading(Примеры параметров хранения и очистки)[id=kafka_topics_storage_examples]}

Ниже приведены примеры аргумента `--add-config` для команд `kafka-configs` из разделов выше. Полные команды с параметрами подключения и аутентификации приведены в разделе {linkto(../connections/connect#kafka_connect-kafka-cli)[text=Kafka CLI и kcat]}.

- Хранить историю до 7 суток с ограничением 10 гибибайт на партицию:

   ```text
   --add-config 'cleanup.policy=delete,retention.ms=604800000,retention.bytes=10737418240'
   ```

   Если партиция достигнет максимального размера раньше, часть истории будет удалена до окончания 7 суток.

- Хранить последние значения ключей без удаления по возрасту:

   ```text
   --add-config 'cleanup.policy=compact'
   ```

   Старые версии удаляются в фоне, но появление новых ключей продолжает увеличивать объем топика.

- Совместить компакцию с удалением по сроку:

   ```text
   --add-config 'cleanup.policy=[delete,compact],retention.ms=604800000'
   ```

   Квадратные скобки объединяют два значения одной политики. Этот вариант может удалить и последние значения ключей.

Настройку топика можно вернуть к общему значению экземпляра или отключить ограничение:

- `--delete-config retention.ms` удаляет настройку топика, и начинает действовать общий срок хранения;
- `retention.ms=-1` не удаляет настройку, а отключает ограничение для топика.

## {heading(Удаление топика)[id=kafka_topics_delete]}

{note:warn}
Перед удалением убедитесь, что топик больше не нужен приложениям. При удалении топика хранящиеся в нем сообщения будут потеряны.
{/note}

1. {linkto(../connections/connect#kafka_connect-kafka-cli)[text=Подключитесь]} к экземпляру сервиса через Kafka CLI.
1. Удалите топик:

   {tabs}

   {tab(Linux/macOS)}

   ```bash
   "${K_CLI_BASE}/kafka-topics" \
       --command-config "${K_CONFIG}" \
       --bootstrap-server "${K_BOOTSTRAP}" \
       --delete \
       --topic <ИМЯ_ТОПИКА>
   ```

   {/tab}

   {tab(Windows)}

   ```powershell
   & "$env:K_CLI_BASE\kafka-topics.bat" `
       --command-config "$env:K_CONFIG" `
       --bootstrap-server "$env:K_BOOTSTRAP" `
       --delete `
       --topic <ИМЯ_ТОПИКА>
   ```

   {/tab}

   {/tabs}

   Здесь `<ИМЯ_ТОПИКА>` — имя удаляемого топика.
1. Получите список топиков и проверьте, что удаленного топика в нем нет:

   {tabs}

   {tab(Linux/macOS)}

   ```bash
   "${K_CLI_BASE}/kafka-topics" \
       --command-config "${K_CONFIG}" \
       --bootstrap-server "${K_BOOTSTRAP}" \
       --list
   ```

   {/tab}

   {tab(Windows)}

   ```powershell
   & "$env:K_CLI_BASE\kafka-topics.bat" `
       --command-config "$env:K_CONFIG" `
       --bootstrap-server "$env:K_BOOTSTRAP" `
       --list
   ```

   {/tab}

   {/tabs}
