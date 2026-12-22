# Cloud Databases: создайте первую управляемую базу данных {params[number=1;position=prefix;anchor=onboarding-db-create]}

[Cloud Databases](/ru/dbs/dbaas/concepts/about) — сервис, позволяющий работать с управляемыми базами данных.

Начните работу с сервисом [Cloud Databases](/ru/dbs/dbaas/concepts/about) любым удобным способом:

- Воспользуйтесь [инструкцией](#onboarding-db-create-postgre) и создайте первую управляемую базу данных PostgreSQL, подключитесь к ней и выполните тестовые запросы.
- Посмотрите [видео](#onboarding-db-create-video), в которых будут созданы управляемые базы данных MySQL, PostgreSQL и ClickHouse в конфигурации Single.
- Пройдите [бесплатный обучающий курс](https://cloud.vk.ru/cloud-native-courses/advanced/obschaya-teoriya-o-bazah-dannyh-i-tipah-hranilisch/). В теоретической части курса объясняется, что такое база данных и система управления базами данных, какие есть типы и конфигурации БД. В практической части курса вы создадите [кластер PostgreSQL](https://cloud.vk.ru/cloud-native-courses/advanced/postgresql/#sozdanieclastera) и [БД MySQL](https://cloud.vk.ru/cloud-native-courses/advanced/mysql/#praktikamysql), затем подключите созданную БД MySQL к приложению, установленному на виртуальной машине.

<info>

Инстанс БД потребляет вычислительные ресурсы и [тарифицируется](/ru/dbs/dbaas/tariffication).

</info>

## Создайте управляемую БД PostgreSQL {params[number=1.1;position=prefix;anchor=onboarding-db-create-postgre]}

Пройдя все шаги этой инструкции, вы:

1. [Создадите](#instance_create) инстанс БД PostgreSQL в конфигурации Single.
1. [Получите](#instance_ip) внешний IP-адрес созданного инстанса БД.
1. [Установите](#install_timescaledb) в инстанс БД расширение [TimescaleDB](https://docs.timescale.com).
1. [Подключитесь](#db_connect) к БД.
1. [Создадите](#tables_create) таблицы в БД.
1. [Наполните](#tables_fill) таблицы данными.
1. [Выполните](#db_select) тестовые запросы к БД.
1. (Опционально) [Познакомитесь](#db_monitoring) с данными мониторинга, собранными за время работы инстанса БД.

В качестве примера тестовых данных будет использован автоматически генерируемый набор данных, представляющий собой информацию от сенсоров интернета вещей (IoT): температуры и загрузки CPU. Подробнее про тестовый набор данных читайте в [документации Timescale](https://docs.timescale.com/tutorials/latest/simulate-iot-sensor-data/). Процедура генерации подобных наборов данных подробно [рассматривается в блоге Timescale](https://www.timescale.com/blog/how-to-create-lots-of-sample-time-series-data-with-postgresql-generate_series/).



### 1. Создайте инстанс БД PostgreSQL {params[number=1.1.1;position=prefix;anchor=instance_create]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Выберите [проект](/ru/tools-for-using-services/account/concepts/projects), в котором будет размещен инстанс БД.
1. Перейдите в раздел **Базы данных → Инстансы баз данных**.
1. Если в выбранном проекте нет ни одного инстанса БД, нажмите кнопку **Создать базу данных**.

   Иначе нажмите кнопку **Добавить**.

1. На шаге **Конфигурация** выберите:

    - Тип базы данных **PostgreSQL** и самую актуальную версию СУБД.
    - Конфигурацию **Single**.

1. Нажмите кнопку **Следующий шаг**.

1. На шаге **Создание инстанса** задайте:

    - **Имя инстанса базы данных:** например, `vk-cloud-dbaas-quickstart`.
    - **Тип виртуальной машины:** `STD3-2-8`.
    - **Зону доступности:** `Москва (ME1)`.
    - **Тип диска:** `SSD`.
    - **Размер диска, GB:** `10`.
    - **Включить автомасштабирование диска:** убедитесь, что эта опция не выбрана.
    - **Сеть:** `Создать новую сеть`.
    - **Адрес подсети:** `10.0.1.0/24`.
    - **Назначить внешний IP:** убедитесь, что эта опция выбрана.
    - **Настройки Firewall:** убедитесь, что выбран только вариант `default`.
    - **Создать реплику:** убедитесь, что эта опция не выбрана.
    - **Резервное копирование:** `Отключено`.

1. Нажмите кнопку **Следующий шаг**.

1. На шаге **Инициализация** задайте:

    - **Тип создания:** `Новая база данных`.
    - **Имя базы данных для создания:** `tsdb1`.
    - **Имя пользователя:** `tsuser1`.
    - **Пароль пользователя:** задайте пароль или сгенерируйте его.

      <info>

      

      Убедитесь, что пароль достаточно сложный.

      Высокая надежность пароля важна, так как этот инстанс БД будет доступен из интернета.

      

      </info>

1. Нажмите кнопку **Создать базу данных**.

   Дождитесь завершения создания инстанса БД, этот процесс может занять длительное время.

### 2. Получите внешний IP-адрес инстанса БД {params[number=1.1.2;position=prefix;anchor=instance_ip]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](/ru/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится инстанс БД.
1. Перейдите в раздел **Базы данных → Инстансы баз данных**.
1. Нажмите на имя инстанса БД. Откроется страница с информацией.
1. Перейдите на вкладку **Информация**.

   В параметре **Внешний IP-адрес** будет указан нужный адрес.

### 3. Установите расширение TimescaleDB {params[number=1.1.3;position=prefix;anchor=install_timescaledb]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](/ru/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится инстанс БД.
1. Перейдите в раздел **Базы данных → Инстансы баз данных**.
1. Нажмите на имя инстанса БД. Откроется страница с информацией.
1. Перейдите на вкладку **Расширения**.
1. Нажмите кнопку **Добавить**.
1. В выпадающем списке **Доступные расширения** выберите `Расширение с открытым исходным кодом для хранения данных временного ряда (timescaledb)`.
1. Нажмите кнопку **Добавить**.

   Дождитесь завершения установки расширения: оно должно перейти из состояния `Создается` в состояние `Активное`.

### 4. Подключитесь к базе данных {params[number=1.1.4;position=prefix;anchor=db_connect]}

1. Установите утилиту `psql`:

   <tabs>
   <tablist>
   <tab>Linux (APT)</tab>
   <tab>Linux (RPM)</tab>
   <tab>macOS (Homebrew)</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   
   
   1. Подключите репозиторий PostgreSQL:
   
      ```console
      sudo apt install curl ca-certificates gnupg
      curl https://www.postgresql.org/media/keys/ACCC4CF8.asc | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/apt.postgresql.org.gpg > /dev/null
      sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
      sudo apt update
      ```
   
   1. Установите утилиту `psql`:
   
      ```console
      sudo apt install -y postgresql-client
      ```
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Подключите репозиторий PostgreSQL:
   
      1. Заполните опросник на [странице загрузки PostgreSQL для Linux семейства RedHat](https://www.postgresql.org/download/linux/redhat/):
   
         * **Select version**: выберите самую актуальную версию.
         * **Select platform**: выберите дистрибутив операционной системы.
         * **Select architecture**: выберите архитектуру. Если вы не знаете, какую архитектуру выбрать, выберите `x86_64`.
   
         Появится текст установочного скрипта.
   
      1. Скопируйте команду из скрипта под комментарием `Install the repository RPM`. Ее вид зависит от выбранного дистрибутива:
   
         <tabs>
         <tablist>
         <tab>yum</tab>
         <tab>dnf</tab>
         </tablist>
         <tabpanel>
         
         
   
         ```console
         sudo yum install -y https://download.postgresql.org/pub/repos/yum/...
         ```
   
         
         
         </tabpanel>
         <tabpanel>
         
         
   
         ```console
         sudo dnf install -y https://download.postgresql.org/pub/repos/yum/...
         ```
   
         
         
         </tabpanel>
         </tabs>
   
      1. Выполните скопированную команду.
   
      1. Если использовалась команда вида `sudo dnf...`, отключите встроенный модуль PostgreSQL:
   
         ```console
         sudo dnf -qy module disable postgresql
         ```
   
   1. Установите утилиту `psql`:
   
      <tabs>
      <tablist>
      <tab>yum</tab>
      <tab>dnf</tab>
      </tablist>
      <tabpanel>
      
      
   
      ```console
      sudo yum install -y postgresql
      ```
   
      
      
      </tabpanel>
      <tabpanel>
      
      
   
      ```console
      sudo dnf install -y postgresql
      ```
   
      
      
      </tabpanel>
      </tabs>
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Установите утилиту `psql`:
   
      ```zsh
      brew install libpq
      ```
   
   1. Создайте символические ссылки на исполняемые файлы `libpq`:
   
      ```zsh
      brew link --force libpq
      ```
   
      Это необходимо, чтобы запускать утилиту `psql`, не указывая полный путь к ее исполняемому файлу.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. [Загрузите инсталлятор от EDB](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads) для самой актуальной версии PostgreSQL.
   
   1. Выполните установку.
   
      При установке:
      1. На шаге **Installation Directory** запишите путь, куда будет выполнена установка.
      1. На шаге **Select Components** снимите выбор со всех компонентов, кроме **Command Line Tools**.
   
   1. Добавьте путь к исполняемым файлам утилит командной строки PostgreSQL в переменную среды окружения `Path`:
   
      1. Откройте **Пуск → Этот компьютер → Свойства → Дополнительные параметры системы → Переменные среды**.
      1. В списке **Системные переменные** измените значение переменной `Path`, добавив к существующему значению путь к директории с исполняемыми файлами утилит командной строки PostgreSQL.
   
         Пример пути при установке PostgreSQL с параметрами по умолчанию:
   
         ```text
         C:\Program Files\PostgreSQL\15\bin\
         ```
   
   
   
   </tabpanel>
   </tabs>
   

1. Подключитесь к базе данных `tsdb1` с помощью утилиты `psql`:

   1. Выполните команду:

      ```console
      psql -h <внешний IP-адрес инстанса БД> -d tsdb1 -U tsuser1
      ```

   1. Введите пароль пользователя `tsuser1`, заданный при [создании инстанса БД](#instance_create).

   При успешном подключении должно отобразиться приглашение:

   ```console
   tsdb1=>
   ```

<warn>



Все дальнейшие шаги должны выполняться в командной строке `psql`.

</warn>

### 5. Создайте необходимые таблицы {params[number=1.1.5;position=prefix;anchor=tables_create]}

1. Убедитесь, что расширение TimescaleDB активировано:

   ```sql
   CREATE EXTENSION IF NOT EXISTS timescaledb;
   ```

   Дождитесь появления приглашения `tsdb1=>`.

1. Создайте таблицу `sensors`:

   ```sql
   CREATE TABLE sensors(
     id SERIAL PRIMARY KEY,
     type VARCHAR(50),
     location VARCHAR(50)
   );
   ```

1. Создайте таблицу `sensor_data`:

   ```sql
   CREATE TABLE sensor_data (
     time TIMESTAMPTZ NOT NULL,
     sensor_id INTEGER,
     temperature DOUBLE PRECISION,
     cpu DOUBLE PRECISION,
     FOREIGN KEY (sensor_id) REFERENCES sensors (id)
   );
   ```

1. Убедитесь, что таблицы были успешно созданы:

   ```sql
   SELECT tablename
   FROM pg_catalog.pg_tables
   WHERE tablename LIKE 'sensor%';
   ```

   <details>
   <summary>Результат запроса</summary>


   ```text
     tablename
   -------------
    sensor_data
    sensors
   (2 rows)
   ```

   
   </details>

1. Конвертируйте таблицу PostgreSQL `sensor_data` в гипертаблицу ([hypertable](https://docs.timescale.com/use-timescale/latest/hypertables/)) TimescaleDB:

   ```sql
   SELECT create_hypertable('sensor_data', 'time');
   ```

1. Убедитесь, что гипертаблица `sensor_data` была успешно создана:

   ```sql
   SELECT hypertable_name
   FROM timescaledb_information.hypertables;
   ```

   <details>
   <summary>Результат запроса</summary>


   ```text
    hypertable_name
   -----------------
    sensor_data
   (1 row)
   ```

   
   </details>

### 6. Наполните таблицы данными {params[number=1.1.6;position=prefix;anchor=tables_fill]}

<info>



Таблица `sensor_data` наполняется случайно сгенерированным набором данных, поэтому данные в вашей таблице будут отличаться от приведенных примеров.

</info>

1. Наполните таблицу `sensors` данными:

   ```sql
   INSERT INTO sensors (type, location) VALUES
   ('a','floor'),
   ('a', 'ceiling'),
   ('b','floor'),
   ('b', 'ceiling');
   ```

1. Убедитесь, что данные были успешно вставлены в таблицу:

   ```sql
   SELECT * FROM sensors;
   ```

   <details>
   <summary>Результат запроса</summary>


   ```text
    id | type | location
   ----+------+----------
     1 | a    | floor
     2 | a    | ceiling
     3 | b    | floor
     4 | b    | ceiling
   (4 rows)
   ```

   
   </details>

1. Наполните таблицу `sensor_data` случайно сгенерированными данными:

   ```sql
   INSERT INTO sensor_data (time, sensor_id, cpu, temperature)
   SELECT
     time,
     sensor_id,
     random() AS cpu,
     random()*100 AS temperature
   FROM generate_series(now() - interval '24 hour', now(), interval '5 minute') AS g1(time), generate_series(1,4,1) AS g2(sensor_id);
   ```

1. Убедитесь, что данные были успешно вставлены в таблицу, выведя первые несколько строк таблицы:

   ```sql
   SELECT * FROM sensor_data ORDER BY time LIMIT 8;
   ```

   <details>
   <summary>Пример результата запроса</summary>


   ```text
                time              | sensor_id |    temperature     |         cpu
   -------------------------------+-----------+--------------------+---------------------
    2023-05-21 07:43:52.133888+00 |         4 | 34.633736865959364 |  0.5569185687389719
    2023-05-21 07:43:52.133888+00 |         3 | 56.905440887294034 | 0.07377927779113236
    2023-05-21 07:43:52.133888+00 |         1 |  56.63560698774681 |  0.5716904026292013
    2023-05-21 07:43:52.133888+00 |         2 | 36.502832944119135 |  0.6536441978766803
    2023-05-21 07:48:52.133888+00 |         4 |   76.2173939498279 |  0.6182606187228714
    2023-05-21 07:48:52.133888+00 |         3 |  71.45127267625107 | 0.27642300219178395
    2023-05-21 07:48:52.133888+00 |         1 | 49.732367773230024 |   0.770096500403703
    2023-05-21 07:48:52.133888+00 |         2 |  31.10197931398453 |  0.8426620901373241
   (8 rows)
   ```

   
   </details>

### 7. Выполните тестовые запросы {params[number=1.1.7;position=prefix;anchor=db_select]}

<info>



Ранее таблица `sensor_data` была наполнена случайно сгенерированным набором данных, поэтому результаты запросов к вашей таблице будут отличаться от приведенных примеров.

</info>

1. Выведите средние значения температуры и загрузки CPU за тридцатиминутные интервалы:

   ```sql
   SELECT
     time_bucket('30 minutes', time) AS period,
     AVG(temperature) AS avg_temp,
     AVG(cpu) AS avg_cpu
   FROM sensor_data
   GROUP BY period
   ORDER BY period;
   ```

   <details>
   <summary>Пример части результата запроса</summary>


   ```text
            period         |      avg_temp      |       avg_cpu
   ------------------------+--------------------+---------------------
    2023-05-21 07:30:00+00 |  53.61763620602069 |  0.5413570794268665
    2023-05-21 08:00:00+00 | 45.105700825199456 |  0.5967307199039785
    2023-05-21 08:30:00+00 | 49.534870531748844 |  0.5244548233136944
    2023-05-21 09:00:00+00 |  48.11141443258068 | 0.40274852600539646
    2023-05-21 09:30:00+00 | 52.020211415250266 | 0.41570437093237916
    2023-05-21 10:00:00+00 |  56.50992475543965 |  0.5744052407007274
    2023-05-21 10:30:00+00 | 46.664477309117196 |  0.6187918344821526
    2023-05-21 11:00:00+00 |  47.68186282450759 |  0.5020627643634109

   ...

   ```

   
   </details>

1. Выведите средние значения температуры и загрузки CPU за тридцатиминутные интервалы, а также последнее зафиксированное за интервал значение температуры:

   ```sql
   SELECT
     time_bucket('30 minutes', time) AS period,
     AVG(temperature) AS avg_temp,
     last(temperature, time) AS last_temp,
     AVG(cpu) AS avg_cpu
   FROM sensor_data
   GROUP BY period
   ORDER BY period;
   ```

   <details>
   <summary>Пример части результата запроса</summary>


   ```text
            period         |      avg_temp      |     last_temp      |       avg_cpu
   ------------------------+--------------------+--------------------+---------------------
    2023-05-21 07:30:00+00 |  53.61763620602069 | 24.940269958716854 |  0.5413570794268665
    2023-05-21 08:00:00+00 | 45.105700825199456 | 14.089769297588717 |  0.5967307199039785
    2023-05-21 08:30:00+00 | 49.534870531748844 | 15.675718258720295 |  0.5244548233136944
    2023-05-21 09:00:00+00 |  48.11141443258068 | 54.914047493504725 | 0.40274852600539646
    2023-05-21 09:30:00+00 | 52.020211415250266 |  90.50501566182483 | 0.41570437093237916
    2023-05-21 10:00:00+00 |  56.50992475543965 |  17.26290517165019 |  0.5744052407007274
    2023-05-21 10:30:00+00 | 46.664477309117196 |  58.94930860972387 |  0.6187918344821526
    2023-05-21 11:00:00+00 |  47.68186282450759 | 62.973228176266005 |  0.5020627643634109

   ...
   ```

   
   </details>

Вывод результатов запросов, похожих на приведенные, свидетельствует о корректной работе PostgreSQL и расширения TimescaleDB.

### 8. (Опционально) Познакомьтесь с данными мониторинга инстанса БД {params[number=1.1.8;position=prefix;anchor=db_monitoring]}

Для PostgreSQL доступен мониторинг. Познакомьтесь с собранными данными мониторинга:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](/ru/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится инстанс БД.
1. Перейдите в раздел **Базы данных → Инстансы баз данных**.
1. Нажмите на имя инстанса БД. Откроется страница с информацией.
1. Перейдите на вкладку **Мониторинг**.
1. Выберите нужный временной интервал и посмотрите собранные данные.

### Удалите неиспользуемые ресурсы {params[number=1.1.9;position=prefix;anchor=dbaas-quick-start-delete]}

Инстанс БД [тарифицируется](/ru/dbs/dbaas/tariffication) и потребляет вычислительные ресурсы. Если он вам больше не нужен:

1. Удалите инстанс БД.
1. При необходимости [удалите Floating IP-адрес](/ru/networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-delete), назначенный инстансу БД. Присутствующие в проекте Floating IP-адреса [тарифицируются](/ru/networks/vnet/tariffication).


## Видеоинструкции {params[number=1.2;position=prefix;anchor=onboarding-db-create-video]}

<tabs>
<tablist>
<tab>MySQL</tab>
<tab>PostgreSQL</tab>
<tab>ClickHouse</tab>
</tablist>
<tabpanel>


В этом видео будет создана управляемая база данных MySQL в конфигурации Single, настроены резервное копирование и мониторинг, затем будет выполнено подключение к созданной БД. 

MySQL используется преимущественно для веб-приложений и небольших проектов.

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239409&hash=c7f0ae9350b0f51c&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</tabpanel>
<tabpanel>


В этом видео будет создана управляемая база данных PostgreSQL в конфигурации Single, настроен мониторинг, затем будет выполнено подключение к созданной БД. 

PostgreSQL подходит для критически важных приложений, где необходимы высокая доступность и целостность данных.

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239411&hash=297f56a0664e28de&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</tabpanel>
<tabpanel>


В этом видео будет создана управляемая база данных ClickHouse в конфигурации Single, настроены резервное копирование и мониторинг, затем будет выполнено подключение к созданной БД. 

ClickHouse используется преимущественно для аналитики больших объемов данных в режиме реального времени и построения отчетов.

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239410&hash=5dd6bfe20d0e063e&hd=4" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</tabpanel>
</tabs>

## Обучающий курс {params[number=1.3;position=prefix;anchor=onboarding-db-create-courses]}

Пройдите [бесплатный обучающий курс](https://cloud.vk.ru/cloud-native-courses/advanced/obschaya-teoriya-o-bazah-dannyh-i-tipah-hranilisch/).

В теоретической части курса объясняется, что такое база данных и система управления базами данных, какие есть типы и конфигурации БД. В практической части курса вы создадите [кластер PostgreSQL](https://cloud.vk.ru/cloud-native-courses/advanced/postgresql/#sozdanieclastera) и [БД MySQL](https://cloud.vk.ru/cloud-native-courses/advanced/mysql/#praktikamysql), затем подключите созданную БД MySQL к приложению, установленному на виртуальной машине.

## Вопросы и ответы {params[number=1.4;position=prefix;anchor=onboarding-db-create-faq]}

<details>
<summary>Какие СУБД доступны в облаке?</summary>


Полный [список](/ru/dbs/dbaas/concepts/types) поддерживаемых СУБД и их [конфигурации](/ru/dbs/dbaas/concepts/work-configs).
</details>

<details>
<summary>Как масштабировать базу данных?</summary>


Вы можете изменить тип виртуальной машины, на которой размещены базы данных, или увеличить размер диска. При смене типа ВМ изменения вступают в силу после перезагрузки ВМ.

Также вы можете подключить автомасштабирование размера диска базы данных. Тогда при увеличении объема данных размер диска увеличится автоматически.

Инструкции по масштабированию инстанса БД в разделе [Управление инстансом БД](/ru/dbs/dbaas/instructions/manage-instance).
</details>

<details>
<summary>Какие расширения и плагины можно установить на инстанс БД?</summary>


[Список](/ru/dbs/dbaas/concepts/extensions) доступных расширений и плагинов для разных СУБД.
</details>
