# {heading(Kafka CLI и kcat)[id=kafka_connect-cli]}

{ifdef(public)}
{include(/ru/_includes/_dp-unavailable.md)}
{/ifdef}

Для подключения к развернутому экземпляру Managed Kafka из терминала используйте Kafka CLI или kcat. Выберите инструмент в зависимости от задачи:

- Kafka CLI — для администрирования Kafka, отправки и чтения сообщений.
- kcat — для проверки подключения, отправки и чтения сообщений без установки Java.

## {heading(Подготовка к подключению)[id=kafka_connect-preparation]}

{note:info}
Для работы Kafka CLI требуется установленная Java.
{/note}

1. Установите [Kafka CLI](https://kafka.apache.org/quickstart/) или [kcat](https://github.com/edenhill/kcat#install).

   {note:info}
   Имена скриптов зависят от способа установки. Homebrew ставит их без расширения (`kafka-topics`), официальный архив Apache Kafka — с `.sh` (`kafka-topics.sh`). В примерах ниже команды указаны без расширения. Если у вас скрипты с `.sh`, добавляйте расширение, иначе оболочка не найдет файл.
   {/note}

{ifdef(public)}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет {var(cloud)}.

{/ifdef}

1. Перейдите в раздел **Data Platform** → **Экземпляры сервисов**.
1. Нажмите на название экземпляра Managed Kafka.
1. Скопируйте на вкладке **Общая информация** строку подключения для нужного варианта:

   - **Строка подключения Bootstrap с TLS** — для подключения по TLS;
   - **Строка подключения Bootstrap** — для подключения без TLS.

1. Загрузите цепочку сертификатов для подключения по TLS: на вкладке **Общая информация** в карточке сертификата нажмите ![значок](../../../../assets/more-icon.svg "inline") → **Скачать цепочку сертификатов**.

1. Подготовьте логин и пароль учетной записи Managed Kafka. Учетную запись можно {linkto(../../management#kafka_user-add)[text=добавить]} на странице экземпляра сервиса.

## {heading(Kafka CLI)[id=kafka_connect-kafka-cli]}

### {heading(Linux и macOS)[id=kafka_connect-kafka-cli-unix]}

1. Откройте терминал и задайте переменные с логином и паролем учетной записи Managed Kafka:

   ```bash
   K_USERNAME="<ЛОГИН>"
   K_PASSWORD="<ПАРОЛЬ>"
   ```

1. Создайте файл конфигурации `/tmp/client.properties` для подключения с TLS или без него:

   {tabs}

   {tab(TLS)}

   ```bash
   cat > /tmp/client.properties <<EOF
   security.protocol=SASL_SSL
   sasl.mechanism=SCRAM-SHA-512
   sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required username="${K_USERNAME}" password="${K_PASSWORD}";
   ssl.truststore.type=PEM
   ssl.truststore.location=<ПУТЬ_К_ЦЕПОЧКЕ_СЕРТИФИКАТОВ>
   ssl.endpoint.identification.algorithm=
   request.timeout.ms=30000
   EOF
   ```

   Здесь `<ПУТЬ_К_ЦЕПОЧКЕ_СЕРТИФИКАТОВ>`: путь к файлу цепочки сертификатов, скачанному на вкладке **Общая информация** при подготовке к подключению.

   {note:info}
   Параметр `ssl.endpoint.identification.algorithm` отключает проверку соответствия имени сервера сертификату. Проверка доверия к сертификату по указанному файлу сохраняется.
   {/note}

   {/tab}

   {tab(Без TLS)}

   {note:warn}
   При подключении без TLS трафик не шифруется. Используйте этот вариант только в изолированной сети.
   {/note}

   ```bash
   cat > /tmp/client.properties <<EOF
   security.protocol=SASL_PLAINTEXT
   sasl.mechanism=SCRAM-SHA-512
   sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required username="${K_USERNAME}" password="${K_PASSWORD}";
   request.timeout.ms=30000
   EOF
   ```

   {/tab}

   {/tabs}

1. Задайте переменные окружения:

   ```bash
   export K_BOOTSTRAP="<АДРЕС_И_ПОРТ_BOOTSTRAP_СЕРВЕРА>"
   export K_CLI_BASE="<ПУТЬ_К_ДИРЕКТОРИИ_KAFKA_CLI>"
   export K_CONFIG=/tmp/client.properties
   ```

   Здесь:

   - `<АДРЕС_И_ПОРТ_BOOTSTRAP_СЕРВЕРА>`: строка подключения, скопированная при подготовке;
   - `<ПУТЬ_К_ДИРЕКТОРИИ_KAFKA_CLI>`: директория, в которой установлен Kafka CLI. Пример: `/opt/homebrew/opt/kafka/bin`.

1. Получите список топиков:

   ```bash
   "${K_CLI_BASE}/kafka-topics" \
       --command-config "${K_CONFIG}" \
       --bootstrap-server "${K_BOOTSTRAP}" \
       --list
   ```

   В терминале появится список доступных топиков. Если доступных топиков нет, вывод может быть пустым.

### {heading(Windows)[id=kafka_connect-kafka-cli-windows]}

1. Откройте PowerShell и задайте переменные с логином и паролем учетной записи Managed Kafka:

   ```powershell
   $env:K_USERNAME = "<ЛОГИН>"
   $env:K_PASSWORD = "<ПАРОЛЬ>"
   ```

1. Создайте файл конфигурации клиента для подключения с TLS (трафик шифруется) или без TLS (трафик не шифруется):

   {tabs}

   {tab(TLS)}

   ```powershell
   @"
   security.protocol=SASL_SSL
   sasl.mechanism=SCRAM-SHA-512
   sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required username="$env:K_USERNAME" password="$env:K_PASSWORD";
   ssl.truststore.type=PEM
   ssl.truststore.location=<ПУТЬ_К_ЦЕПОЧКЕ_СЕРТИФИКАТОВ>
   ssl.endpoint.identification.algorithm=
   request.timeout.ms=30000
   "@ | Set-Content -Path "$env:TEMP\client.properties" -Encoding ASCII
   ```

   Здесь `<ПУТЬ_К_ЦЕПОЧКЕ_СЕРТИФИКАТОВ>`: путь к файлу цепочки сертификатов, скачанному на вкладке **Общая информация** при подготовке к подключению. В пути используйте прямые слеши, например `C:/certs/ca.crt`.

   {note:info}
   Параметр `ssl.endpoint.identification.algorithm` отключает проверку соответствия имени сервера сертификату. Проверка доверия к сертификату по указанному файлу сохраняется.
   {/note}

   {/tab}

   {tab(Без TLS)}

   {note:warn}
   При подключении без TLS трафик не шифруется. Используйте этот вариант только в изолированной сети.
   {/note}

   ```powershell
   @"
   security.protocol=SASL_PLAINTEXT
   sasl.mechanism=SCRAM-SHA-512
   sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required username="$env:K_USERNAME" password="$env:K_PASSWORD";
   request.timeout.ms=30000
   "@ | Set-Content -Path "$env:TEMP\client.properties" -Encoding ASCII
   ```

   {/tab}

   {/tabs}

1. Задайте переменные окружения:

   ```powershell
   $env:K_BOOTSTRAP = "<АДРЕС_И_ПОРТ_BOOTSTRAP_СЕРВЕРА>"
   $env:K_CLI_BASE  = "<ПУТЬ_К_ДИРЕКТОРИИ_KAFKA_CLI>"
   $env:K_CONFIG    = "$env:TEMP\client.properties"
   ```

   Здесь:

   - `<АДРЕС_И_ПОРТ_BOOTSTRAP_СЕРВЕРА>`: строка подключения, скопированная при подготовке;
   - `<ПУТЬ_К_ДИРЕКТОРИИ_KAFKA_CLI>`: директория со скриптами Kafka CLI, например `C:\kafka\bin\windows`.

   Используйте для Kafka CLI директорию с коротким путем, например `C:\kafka`. При длинном пути скрипт может завершиться с ошибкой `The input line is too long`.

1. Получите список топиков:

   ```powershell
   & "$env:K_CLI_BASE\kafka-topics.bat" `
       --command-config "$env:K_CONFIG" `
       --bootstrap-server "$env:K_BOOTSTRAP" `
       --list
   ```

   В терминале появится список доступных топиков. Если доступных топиков нет, вывод может быть пустым.

## {heading(kcat)[id=kafka_connect-kcat]}

Откройте терминал и выполните команду для выбранного варианта подключения.

{tabs}

{tab(TLS)}

```console
kcat -b "<АДРЕС_И_ПОРТ_BOOTSTRAP_СЕРВЕРА>" -X security.protocol=SASL_SSL -X sasl.mechanism=SCRAM-SHA-512 -X sasl.username="<ЛОГИН>" -X sasl.password="<ПАРОЛЬ>" -X ssl.ca.location="<ПУТЬ_К_ЦЕПОЧКЕ_СЕРТИФИКАТОВ>" -L
```

Команда выведет информацию о брокерах и топиках экземпляра Managed Kafka.

{/tab}

{tab(Без TLS)}

{note:warn}
При подключении без TLS трафик не шифруется. Используйте этот вариант только в изолированной сети.
{/note}

```console
kcat -b "<АДРЕС_И_ПОРТ_BOOTSTRAP_СЕРВЕРА>" -X security.protocol=SASL_PLAINTEXT -X sasl.mechanism=SCRAM-SHA-512 -X sasl.username="<ЛОГИН>" -X sasl.password="<ПАРОЛЬ>" -L
```

Команда выведет информацию о брокерах и топиках экземпляра Managed Kafka.

{/tab}

{/tabs}

{include(../../../../_includes/_kafka.md)[tags=connection-values]}
