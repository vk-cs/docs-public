# {heading(Проверка транзакционной обработки)[id=kafka_transactions]}

С помощью утилиты `kcat` можно проверить отмену и подтверждение транзакции в Managed Kafka и сравнить режимы чтения `read_committed` и `read_uncommitted`. Выходной топик создается автоматически при первой {linkto(../../concepts/delivery#kafka-delivery-eos)[text=транзакционной записи]}.

{note:info}
Проверка не охватывает атомарную фиксацию смещений потребителя через метод `sendOffsetsToTransaction()`. Утилита `kcat` не поддерживает эту операцию.
{/note}

## {heading(Подготовительные шаги)[id=kafka_transactions_preparation]}

Для проверки подготовьте:

- Тестовый экземпляр Managed Kafka с включенным автоматическим созданием топиков. Параметр брокера `auto.create.topics.enable=true` задается в {linkto(../../instructions/management#kafka_config)[text=настройках экземпляра]}.
- Учетную запись Managed Kafka с ролью `Владелец кластера` или `Стандартный пользователь`, а также ее логин и пароль. Эти роли дают права на создание топиков, запись, чтение и использование транзакционных идентификаторов.
- Утилиту `kcat` с поддержкой транзакций.

Команды приведены для Linux и macOS. Выполняйте их в одном терминале.

1. Проверьте поддержку транзакций в `kcat`:

   ```console
   kcat -h
   ```

   Убедитесь, что в описании параметра `-X transactional.id=..` есть `Enable transactions`.

1. Задайте параметры подключения:

   ```console
   export K_BOOTSTRAP="<АДРЕС_И_ПОРТ_BOOTSTRAP_СЕРВЕРА>"
   export K_USERNAME="<ЛОГИН>"
   export K_PASSWORD="<ПАРОЛЬ>"
   export KCAT_CONFIG=/tmp/kcat-client.properties
   ```

   Здесь:

   - `<АДРЕС_И_ПОРТ_BOOTSTRAP_СЕРВЕРА>` — адрес и порт bootstrap-сервера для начального подключения к Managed Kafka;
   - `<ЛОГИН>` и `<ПАРОЛЬ>` — логин и пароль учетной записи Managed Kafka.

1. Создайте файл настроек `kcat` для подключения с TLS или без него:

   {tabs}

   {tab(TLS)}

   Задайте путь к файлу цепочки сертификатов и создайте файл настроек:

   ```bash
   export K_CA="<ПУТЬ_К_ЦЕПОЧКЕ_СЕРТИФИКАТОВ>"
   umask 077
   cat > "${KCAT_CONFIG}" <<EOF
   security.protocol=SASL_SSL
   sasl.mechanism=SCRAM-SHA-512
   sasl.username=${K_USERNAME}
   sasl.password=${K_PASSWORD}
   ssl.ca.location=${K_CA}
   request.timeout.ms=30000
   EOF
   ```

   {/tab}

   {tab(Без TLS)}

   {note:warn}
   При подключении без TLS трафик не шифруется. Используйте этот вариант только в изолированной сети.
   {/note}

   Создайте файл настроек без TLS:

   ```bash
   umask 077
   cat > "${KCAT_CONFIG}" <<EOF
   security.protocol=SASL_PLAINTEXT
   sasl.mechanism=SCRAM-SHA-512
   sasl.username=${K_USERNAME}
   sasl.password=${K_PASSWORD}
   request.timeout.ms=30000
   EOF
   ```

   {/tab}

   {/tabs}

   В результате создан файл `${KCAT_CONFIG}` с правами только для владельца.

1. Проверьте подключение:

   ```console
   kcat -F "${KCAT_CONFIG}" -b "${K_BOOTSTRAP}" -L
   ```

   В выводе должны быть брокеры экземпляра Managed Kafka.

1. Задайте уникальный суффикс проверки, имя топика и транзакционный идентификатор:

   ```console
   export DEMO_RUN="<УНИКАЛЬНЫЙ_СУФФИКС>"
   export K_TOPIC="delivery-${DEMO_RUN}-out"
   export K_TXN="delivery-${DEMO_RUN}-txn"
   ```

   Здесь `<УНИКАЛЬНЫЙ_СУФФИКС>` — новый для каждой проверки набор строчных латинских букв и цифр. Пример: `check01`.

   Для повторной проверки задайте новый суффикс. Не используйте транзакционный идентификатор `${K_TXN}` в других приложениях.

## {heading(Отмена транзакции)[id=kafka_transactions_abort]}

{note:warn}
Не используйте `printf ... | kcat` для отмены транзакции. При закрытии стандартного ввода (stdin) утилита `kcat` подтвердит транзакцию.
{/note}

1. Запустите транзакционного поставщика:

   ```console
   kcat -F "${KCAT_CONFIG}" -b "${K_BOOTSTRAP}" \
       -P -t "${K_TOPIC}" -p 0 -T -m 30 \
       -X transactional.id="${K_TXN}" \
       -X acks=all
   ```

1. Введите сообщение и нажмите ENTER:

   ```text
   attempt=abort; order-42
   ```

   Дождитесь появления строки `attempt=abort; order-42` в выводе команды.

1. Нажмите CTRL+C и ENTER. Утилита `kcat` отменит транзакцию.

## {heading(Подтверждение транзакции)[id=kafka_transactions_commit]}

Запустите подтверждение транзакции с теми же значениями:

```console
printf '%s\n' 'attempt=commit; order-42' | kcat \
    -F "${KCAT_CONFIG}" -b "${K_BOOTSTRAP}" \
    -P -t "${K_TOPIC}" -p 0 -m 30 \
    -X transactional.id="${K_TXN}" \
    -X acks=all
```

После закрытия стандартного ввода утилита `kcat` подтвердит транзакцию. Убедитесь, что в выводе есть `Transaction successfully committed`.

## {heading(Проверка режима read_committed)[id=kafka_transactions_read_committed]}

Прочитайте выходной топик в режиме `read_committed`:

```console
kcat -F "${KCAT_CONFIG}" -b "${K_BOOTSTRAP}" \
    -C -t "${K_TOPIC}" -p 0 -o beginning -c 1 \
    -X isolation.level=read_committed \
    -f '%s\n'
```

Команда завершится после чтения одной записи. Убедитесь, что в выводе только подтвержденная запись:

```text
attempt=commit; order-42
```

## {heading(Проверка режима read_uncommitted)[id=kafka_transactions_read_uncommitted]}

1. Прочитайте тот же топик в режиме `read_uncommitted`:

   ```console
   kcat -F "${KCAT_CONFIG}" -b "${K_BOOTSTRAP}" \
       -C -t "${K_TOPIC}" -p 0 -o beginning -c 2 \
       -X isolation.level=read_uncommitted \
       -f '%s\n'
   ```

1. Убедитесь, что в выводе команды обе записи отображаются в том порядке, в котором они были записаны:

   ```text
   attempt=abort; order-42
   attempt=commit; order-42
   ```

   Отмененная запись остается в логе, но скрыта от потребителей с `read_committed`.

## {heading(Удаление тестового топика)[id=kafka_transactions_cleanup]}

{linkto(../topics#kafka_topics_delete)[text=Удалите]} тестовый топик, созданный при проверке.
