# Cloud Databases: алғашқы басқарылатын дерекқорды жасаңыз {params[number=1;position=prefix;anchor=onboarding-db-create]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Cloud Databases](/kz/dbs/dbaas/concepts/about) — басқарылатын дерекқорлармен жұмыс істеуге мүмкіндік беретін сервис.

Cloud Databases сервисімен [жұмысты](/kz/dbs/dbaas/concepts/about) кез келген ыңғайлы тәсілмен бастаңыз:

- [Нұсқаулықты](#onboarding-db-create-postgre) пайдаланып, алғашқы басқарылатын PostgreSQL дерекқорын жасаңыз, оған қосылыңыз және тестілік сұрауларды орындаңыз.
- Single конфигурациясындағы MySQL, PostgreSQL және ClickHouse басқарылатын дерекқорлары жасалатын [бейнелерді](#onboarding-db-create-video) қараңыз.
- [Тегін оқыту курсынан](https://cloud.vk.ru/cloud-native-courses/advanced/obschaya-teoriya-o-bazah-dannyh-i-tipah-hranilisch/) өтіңіз. Курстың теориялық бөлігінде дерекқор мен дерекқорды басқару жүйесі деген не, БД-ның қандай түрлері мен конфигурациялары бар екені түсіндіріледі. Практикалық бөлікте сіз [PostgreSQL кластерін](https://cloud.vk.ru/cloud-native-courses/advanced/postgresql/#sozdanieclastera) және [MySQL БД-сын](https://cloud.vk.ru/cloud-native-courses/advanced/mysql/#praktikamysql) жасайсыз, содан кейін жасалған MySQL БД-сын виртуалды машинада орнатылған қосымшаға қосасыз.

<info>

БД инстансы есептеу ресурстарын тұтынады және [тарифтеледі](/kz/dbs/dbaas/tariffication).

</info>

## Басқарылатын PostgreSQL БД-сын жасаңыз {params[number=1.1;position=prefix;anchor=onboarding-db-create-postgre]}

Осы нұсқаулықтың барлық қадамдарынан өткен соң, сіз:

1. Single конфигурациясындағы PostgreSQL БД [инстансын](#instance_create) жасайсыз.
1. Жасалған БД инстансының [сыртқы IP-мекенжайын](#instance_ip) аласыз.
1. БД инстансына [TimescaleDB](https://docs.timescale.com) [кеңейтімін](#install_timescaledb) орнатасыз.
1. БД-ға [қосыласыз](#db_connect).
1. БД-да [кестелер](#tables_create) жасайсыз.
1. Кестелерді [деректермен толтырасыз](#tables_fill).
1. БД-ға [тестілік сұрауларды](#db_select) орындайсыз.
1. (Қосымша) БД инстансы жұмыс істеген уақыт ішінде жиналған мониторинг деректерімен [танысасыз](#db_monitoring).

Тестілік деректердің мысалы ретінде температура мен CPU жүктемесі туралы ақпаратты қамтитын заттар интернеті (IoT) сенсорларынан келетін автоматты түрде жасалатын деректер жиыны пайдаланылады. Тестілік деректер жиыны туралы толығырақ [Timescale құжаттамасынан](https://docs.timescale.com/tutorials/latest/simulate-iot-sensor-data/) оқыңыз. Осындай деректер жиындарын жасау процедурасы [Timescale блогында](https://www.timescale.com/blog/how-to-create-lots-of-sample-time-series-data-with-postgresql-generate_series/) егжей-тегжейлі қарастырылады.



### 1. PostgreSQL БД инстансын жасаңыз {params[number=1.1.1;position=prefix;anchor=instance_create]}

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. БД инстансы орналастырылатын [жобаны](/kz/tools-for-using-services/account/concepts/projects) таңдаңыз.
1. **Базы данных → Инстансы баз данных** бөліміне өтіңіз.
1. Егер таңдалған жобада бірде-бір БД инстансы болмаса, **Создать базу данных** батырмасын басыңыз.

   Әйтпесе **Добавить** батырмасын басыңыз.

1. **Конфигурация** қадамында мыналарды таңдаңыз:

    - **PostgreSQL** дерекқор түрін және СУБД-ның ең өзекті нұсқасын.
    - **Single** конфигурациясын.

1. **Следующий шаг** батырмасын басыңыз.

1. **Создание инстанса** қадамында мыналарды орнатыңыз:

    - **Имя инстанса базы данных:** мысалы, `vk-cloud-dbaas-quickstart`.
    - **Тип виртуальной машины:** `STD3-2-8`.
    - **Зону доступности:** `Москва (ME1)`.
    - **Тип диска:** `SSD`.
    - **Размер диска, GB:** `10`.
    - **Включить автомасштабирование диска:** бұл опция таңдалмағанына көз жеткізіңіз.
    - **Сеть:** `Создать новую сеть`.
    - **Адрес подсети:** `10.0.1.0/24`.
    - **Назначить внешний IP:** бұл опция таңдалғанына көз жеткізіңіз.
    - **Настройки Firewall:** тек `default` нұсқасы ғана таңдалғанына көз жеткізіңіз.
    - **Создать реплику:** бұл опция таңдалмағанына көз жеткізіңіз.
    - **Резервное копирование:** `Отключено`.

1. **Следующий шаг** батырмасын басыңыз.

1. **Инициализация** қадамында мыналарды орнатыңыз:

    - **Тип создания:** `Новая база данных`.
    - **Имя базы данных для создания:** `tsdb1`.
    - **Имя пользователя:** `tsuser1`.
    - **Пароль пользователя:** пароль орнатыңыз немесе оны жасаңыз.

      <info>

      

      Пароль жеткілікті түрде күрделі екеніне көз жеткізіңіз.

      Парольдің жоғары сенімділігі маңызды, себебі бұл БД инстансы интернеттен қолжетімді болады.

      

      </info>

1. **Создать базу данных** батырмасын басыңыз.

   БД инстансын жасау аяқталғанша күтіңіз, бұл процесс ұзақ уақыт алуы мүмкін.

### 2. БД инстансының сыртқы IP-мекенжайын алыңыз {params[number=1.1.2;position=prefix;anchor=instance_ip]}

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. БД инстансы орналасқан жобаны таңдаңыз.
1. **Базы данных → Инстансы баз данных** бөліміне өтіңіз.
1. БД инстансының атауын басыңыз. Ақпарат беті ашылады.
1. **Информация** қойындысына өтіңіз.

   Қажетті мекенжай **Внешний IP-адрес** параметрінде көрсетіледі.

### 3. TimescaleDB кеңейтімін орнатыңыз {params[number=1.1.3;position=prefix;anchor=install_timescaledb]}

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. БД инстансы орналасқан жобаны таңдаңыз.
1. **Базы данных → Инстансы баз данных** бөліміне өтіңіз.
1. БД инстансының атауын басыңыз. Ақпарат беті ашылады.
1. **Расширения** қойындысына өтіңіз.
1. **Добавить** батырмасын басыңыз.
1. **Доступные расширения** ашылмалы тізімінен `Расширение с открытым исходным кодом для хранения данных временного ряда (timescaledb)` таңдаңыз.
1. **Добавить** батырмасын басыңыз.

   Кеңейтімді орнату аяқталғанша күтіңіз: оның күйі `Создается` күйінен `Активное` күйіне ауысуы тиіс.

### 4. Дерекқорға қосылыңыз {params[number=1.1.4;position=prefix;anchor=db_connect]}

1. `psql` утилитасын орнатыңыз:

   <tabs>
   <tablist>
   <tab>Linux (APT)</tab>
   <tab>Linux (RPM)</tab>
   <tab>macOS (Homebrew)</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   1. PostgreSQL репозиторийін қосыңыз:

      ```console
      sudo apt install curl ca-certificates gnupg
      curl https://www.postgresql.org/media/keys/ACCC4CF8.asc | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/apt.postgresql.org.gpg > /dev/null
      sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
      sudo apt update
      ```

   1. `psql` утилитасын орнатыңыз:

      ```console
      sudo apt install -y postgresql-client
      ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. PostgreSQL репозиторийін қосыңыз:

      1. [RedHat тектес Linux үшін PostgreSQL жүктеу бетінде](https://www.postgresql.org/download/linux/redhat/) сауалнаманы толтырыңыз:

         * **Select version**: ең өзекті нұсқаны таңдаңыз.
         * **Select platform**: операциялық жүйе дистрибутивін таңдаңыз.
         * **Select architecture**: архитектураны таңдаңыз. Қай архитектураны таңдау керегін білмесеңіз, `x86_64` таңдаңыз.

         Орнату скриптінің мәтіні пайда болады.

      1. Скрипттегі `Install the repository RPM` түсіндірмесінің астындағы команданы көшіріңіз. Оның түрі таңдалған дистрибутивке байланысты:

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

      1. Көшірілген команданы орындаңыз.

      1. Егер `sudo dnf...` түріндегі команда қолданылса, PostgreSQL кірістірілген модулін өшіріңіз:

         ```console
         sudo dnf -qy module disable postgresql
         ```

   1. `psql` утилитасын орнатыңыз:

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
   
   

   1. `psql` утилитасын орнатыңыз:

      ```zsh
      brew install libpq
      ```

   1. `libpq` орындалатын файлдарына символдық сілтемелер жасаңыз:

      ```zsh
      brew link --force libpq
      ```

      Бұл `psql` утилитасын оның орындалатын файлына толық жолды көрсетпей іске қосу үшін қажет.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. PostgreSQL-дің ең өзекті нұсқасына арналған [EDB орнатқышын жүктеп алыңыз](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads).

   1. Орнатуды орындаңыз.

      Орнату кезінде:
      1. **Installation Directory** қадамында орнату орындалатын жолды жазып алыңыз.
      1. **Select Components** қадамында **Command Line Tools** компонентінен басқасының барлығынан таңдауды алып тастаңыз.

   1. PostgreSQL пәрмен жолы утилиталарының орындалатын файлдарына дейінгі жолды `Path` орта айнымалысына қосыңыз:

      1. **Пуск → Этот компьютер → Свойства → Дополнительные параметры системы → Переменные среды** тармағын ашыңыз.
      1. **Системные переменные** тізімінде `Path` айнымалысының мәнін өзгертіп, оған PostgreSQL пәрмен жолы утилиталарының орындалатын файлдары орналасқан директорияға дейінгі жолды қосыңыз.

         Әдепкі параметрлермен орнатылғандағы жолдың мысалы:

         ```text
         C:\Program Files\PostgreSQL\15\bin\
         ```

   
   
   </tabpanel>
   </tabs>

1. `tsdb1` дерекқорына `psql` утилитасының көмегімен қосылыңыз:

   1. Команданы орындаңыз:

      ```console
      psql -h <внешний IP-адрес инстанса БД> -d tsdb1 -U tsuser1
      ```

   1. [БД инстансын жасау](#instance_create) кезінде орнатылған `tsuser1` пайдаланушысының паролін енгізіңіз.

   Қосылу сәтті болған жағдайда келесі шақыру көрсетілуі тиіс:

   ```console
   tsdb1=>
   ```

<warn>



Барлық келесі қадамдар `psql` пәрмен жолында орындалуы тиіс.

</warn>

### 5. Қажетті кестелерді жасаңыз {params[number=1.1.5;position=prefix;anchor=tables_create]}

1. TimescaleDB кеңейтімі белсендірілгеніне көз жеткізіңіз:

   ```sql
   CREATE EXTENSION IF NOT EXISTS timescaledb;
   ```

   `tsdb1=>` шақыруы пайда болғанша күтіңіз.

1. `sensors` кестесін жасаңыз:

   ```sql
   CREATE TABLE sensors(
     id SERIAL PRIMARY KEY,
     type VARCHAR(50),
     location VARCHAR(50)
   );
   ```

1. `sensor_data` кестесін жасаңыз:

   ```sql
   CREATE TABLE sensor_data (
     time TIMESTAMPTZ NOT NULL,
     sensor_id INTEGER,
     temperature DOUBLE PRECISION,
     cpu DOUBLE PRECISION,
     FOREIGN KEY (sensor_id) REFERENCES sensors (id)
   );
   ```

1. Кестелердің сәтті жасалғанына көз жеткізіңіз:

   ```sql
   SELECT tablename
   FROM pg_catalog.pg_tables
   WHERE tablename LIKE 'sensor%';
   ```

   <details>
   <summary>Сұрау нәтижесі</summary>


   ```text
     tablename
   -------------
    sensor_data
    sensors
   (2 rows)
   ```

   
   </details>

1. PostgreSQL `sensor_data` кестесін TimescaleDB гиперкестесіне ([hypertable](https://docs.timescale.com/use-timescale/latest/hypertables/)) түрлендіріңіз:

   ```sql
   SELECT create_hypertable('sensor_data', 'time');
   ```

1. `sensor_data` гиперкестесінің сәтті жасалғанына көз жеткізіңіз:

   ```sql
   SELECT hypertable_name
   FROM timescaledb_information.hypertables;
   ```

   <details>
   <summary>Сұрау нәтижесі</summary>


   ```text
    hypertable_name
   -----------------
    sensor_data
   (1 row)
   ```

   
   </details>

### 6. Кестелерді деректермен толтырыңыз {params[number=1.1.6;position=prefix;anchor=tables_fill]}

<info>



`sensor_data` кестесі кездейсоқ жасалған деректер жиынтығымен толтырылады, сондықтан сіздің кестеңіздегі деректер келтірілген мысалдардан өзгеше болады.

</info>

1. `sensors` кестесін деректермен толтырыңыз:

   ```sql
   INSERT INTO sensors (type, location) VALUES
   ('a','floor'),
   ('a', 'ceiling'),
   ('b','floor'),
   ('b', 'ceiling');
   ```

1. Деректердің кестеге сәтті енгізілгеніне көз жеткізіңіз:

   ```sql
   SELECT * FROM sensors;
   ```

   <details>
   <summary>Сұрау нәтижесі</summary>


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

1. `sensor_data` кестесін кездейсоқ жасалған деректермен толтырыңыз:

   ```sql
   INSERT INTO sensor_data (time, sensor_id, cpu, temperature)
   SELECT
     time,
     sensor_id,
     random() AS cpu,
     random()*100 AS temperature
   FROM generate_series(now() - interval '24 hour', now(), interval '5 minute') AS g1(time), generate_series(1,4,1) AS g2(sensor_id);
   ```

1. Кестенің алғашқы бірнеше жолын шығарып, деректердің сәтті енгізілгеніне көз жеткізіңіз:

   ```sql
   SELECT * FROM sensor_data ORDER BY time LIMIT 8;
   ```

   <details>
   <summary>Сұрау нәтижесінің мысалы</summary>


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

### 7. Тест сұрауларын орындаңыз {params[number=1.1.7;position=prefix;anchor=db_select]}

<info>



Бұрын `sensor_data` кестесі кездейсоқ жасалған деректер жиынтығымен толтырылған, сондықтан сіздің кестеңізге жасалған сұраулардың нәтижелері келтірілген мысалдардан өзгеше болады.

</info>

1. Отыз минуттық интервалдар бойынша температура мен CPU жүктемесінің орташа мәндерін шығарыңыз:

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
   <summary>Сұрау нәтижесінің бір бөлігінің мысалы</summary>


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

1. Отыз минуттық интервалдар бойынша температура мен CPU жүктемесінің орташа мәндерін, сондай-ақ интервал бойынша тіркелген температураның соңғы мәнін шығарыңыз:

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
   <summary>Сұрау нәтижесінің бір бөлігінің мысалы</summary>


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

Келтірілгендерге ұқсас сұрау нәтижелерінің шығарылуы PostgreSQL және TimescaleDB кеңейтімінің дұрыс жұмыс істейтінін көрсетеді.

### 8. (Қосымша) БД инстансының мониторинг деректерімен танысыңыз {params[number=1.1.8;position=prefix;anchor=db_monitoring]}

PostgreSQL үшін мониторинг қолжетімді. Жиналған мониторинг деректерімен танысыңыз:

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. БД инстансы орналасқан жобаны таңдаңыз.
1. **Базы данных → Инстансы баз данных** бөліміне өтіңіз.
1. БД инстансының атауын басыңыз. Ақпарат беті ашылады.
1. **Мониторинг** қойындысына өтіңіз.
1. Қажетті уақыт аралығын таңдап, жиналған деректерді қараңыз.

### Пайдаланылмайтын ресурстарды жойыңыз

БД инстансы [тарификацияланады](/kz/dbs/dbaas/tariffication) және есептеу ресурстарын тұтынады. Егер ол енді қажет болмаса:

1. БД инстансын жойыңыз.
1. Қажет болса, БД инстансына тағайындалған [Floating IP мекенжайын жойыңыз](/kz/networks/vnet/instructions/ip/floating-ip#delete). Жобада бар Floating IP мекенжайлары [тарификацияланады](/kz/networks/vnet/tariffication).


## Бейненұсқаулықтар {params[number=1.2;position=prefix;anchor=onboarding-db-create-video]}

<tabs>
<tablist>
<tab>MySQL</tab>
<tab>PostgreSQL</tab>
<tab>ClickHouse</tab>
</tablist>
<tabpanel>


Бұл бейнеде Single конфигурациясындағы MySQL басқарылатын дерекқоры жасалады, резервтік көшіру мен мониторинг бапталады, содан кейін жасалған БД-ға қосылу орындалады. 

MySQL көбінесе веб-қосымшалар мен шағын жобалар үшін пайдаланылады.

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239409&hash=c7f0ae9350b0f51c&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</tabpanel>
<tabpanel>


Бұл бейнеде Single конфигурациясындағы PostgreSQL басқарылатын дерекқоры жасалады, мониторинг бапталады, содан кейін жасалған БД-ға қосылу орындалады. 

PostgreSQL жоғары қолжетімділік пен деректер тұтастығы қажет болатын аса маңызды қолданбаларға сай келеді.

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239411&hash=297f56a0664e28de&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</tabpanel>
<tabpanel>


Бұл бейнеде Single конфигурациясындағы ClickHouse басқарылатын дерекқоры жасалады, резервтік көшіру мен мониторинг бапталады, содан кейін жасалған БД-ға қосылу орындалады. 

ClickHouse көбінесе нақты уақыт режимінде үлкен көлемдегі деректер аналитикасы мен есептер құру үшін пайдаланылады.

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239410&hash=5dd6bfe20d0e063e&hd=4" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</tabpanel>
</tabs>

## Оқыту курсы {params[number=1.3;position=prefix;anchor=onboarding-db-create-courses]}

[Тегін оқыту курсынан](https://cloud.vk.ru/cloud-native-courses/advanced/obschaya-teoriya-o-bazah-dannyh-i-tipah-hranilisch/) өтіңіз.

Курстың теориялық бөлігінде дерекқор мен дерекқорды басқару жүйесі деген не, БД-ның қандай түрлері мен конфигурациялары бар екені түсіндіріледі. Практикалық бөлікте сіз [PostgreSQL кластерін](https://cloud.vk.ru/cloud-native-courses/advanced/postgresql/#sozdanieclastera) және [MySQL БД-сын](https://cloud.vk.ru/cloud-native-courses/advanced/mysql/#praktikamysql) жасайсыз, содан кейін жасалған MySQL БД-сын виртуалды машинада орнатылған қосымшаға қосасыз.

## Сұрақтар мен жауаптар {params[number=1.4;position=prefix;anchor=onboarding-db-create-faq]}

<details>
<summary>Бұлтта қандай СУБД қолжетімді?</summary>


Қолдау көрсетілетін СУБД-лардың толық [тізімі](/kz/dbs/dbaas/concepts/types) және олардың [конфигурациялары](/kz/dbs/dbaas/concepts/work-configs).
</details>

<details>
<summary>Дерекқорды қалай масштабтауға болады?</summary>


Сіз дерекқорлар орналастырылған виртуалды машинаның түрін өзгерте аласыз немесе диск көлемін ұлғайта аласыз. ВМ түрі өзгерген кезде өзгерістер ВМ қайта жүктелгеннен кейін күшіне енеді.

Сондай-ақ дерекқор дискісінің өлшемін автоматты масштабтауды қоса аласыз. Онда деректер көлемі ұлғайған кезде диск өлшемі автоматты түрде артады.

БД инстансын масштабтау бойынша нұсқаулықтар [БД инстансын басқару](/kz/dbs/dbaas/instructions/manage-instance) бөлімінде берілген.
</details>

<details>
<summary>БД инстансына қандай кеңейтімдер мен плагиндерді орнатуға болады?</summary>


Әртүрлі СУБД үшін қолжетімді кеңейтімдер мен плагиндердің [тізімі](/kz/dbs/dbaas/concepts/extensions).
</details>
