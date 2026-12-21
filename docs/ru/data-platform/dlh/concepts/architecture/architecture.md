# {heading(Архитектура сервиса)[id=dlh_architecture]}

{ifdef(public)}
{include(/ru/_includes/_dp-unavailable.md)}
{/ifdef}

{linkto(../about#dlh_info)[text=Data Lakehouse (DLH)]} собирает структурированные и неструктурированные данные из различных источников, обрабатывает их через {linkto(../components/spark#dlh_spark)[text=Managed Spark]} ([ETL](https://ru.wikipedia.org/wiki/ETL) или ELT) или {linkto(../components/trino#dlh_trino)[text=Managed Trino]} (SQL-запросы), хранит в {linkto(../components/s3#dlh_s3)[text=S3-хранилище]} с каталогизацией в {linkto(../components/iceberg#dlh_iceberg)[text=Managed Iceberg Metastore]}, управляет метаданными в DataHub и предоставляет данные для аналитики, BI и ML через Managed Trino, Managed Spark или {linkto(../components/clickhouse#dlh_clickhouse)[text=Managed ClickHouse]}.

![](assets/arch_diagram.png){params[noBorder=true]}

1. Структурированные данные из оперативных ([OLTP](https://ru.wikipedia.org/wiki/OLTP)) и корпоративных (CRM, ERP) систем поступают в Managed Trino напрямую или через Managed Spark для выполнения сложных ETL- и ELT-процессов.
 
1. Полуструктурированные (JSON, XML, CSV) и неструктурированные (медиафайлы, документы) данные передаются в хранилище S3 в виде потоков или блоками.

1. {linkto(../components/trino#dlh_trino)[text=Managed Trino]} и {linkto(../components/spark#dlh_spark)[text=Managed Spark]} используют API Managed Iceberg Metastore для обмена данными с хранилищем S3.

    В Managed Trino процесс обработки запросов включает прием ([PULL-модель](#dlh_data_processing_models)) и оптимизацию SQL-запросов координатором (Coordinator), который затем распределяет их между рабочими узлами (Workers), обеспечивая функциональность, аналогичную традиционным СУБД.

    Managed Spark применяется для выполнения сложных ETL- и ELT-процессов. Этот сервис поддерживает как пакетную, так и потоковую обработку данных:

    - При [потоковой обработке](https://en.wikipedia.org/wiki/Stream_processing) (Streaming Processing) данные обрабатываются непрерывно, микропартиями (mini-batches) или событийно (event-by-event), в режиме реального времени. Потоковая обработка осуществляется по [PUSH-модели](#dlh_data_processing_models).

    - При [пакетной обработке](https://en.wikipedia.org/wiki/Batch_processing) (Batch Processing) данные накапливаются партиями (файлы, таблицы) и обрабатываются единовременно. Процесс извлечения запускается по расписанию или вручную ([PULL-модель](#dlh_data_processing_models)).

1. Managed Iceberg Metastore каталогизирует объекты {linkto(../components/s3#dlh_s3)[text=хранилища S3]} и предоставляет API для доступа к нему.

    Хранение данных организовано с поддержкой [ACID](https://ru.wikipedia.org/wiki/ACID)-транзакций через сервис {linkto(../components/iceberg#dlh_iceberg)[text=Managed Iceberg Metastore]}, который позволяет представить объекты хранилища S3 как таблицы БД. Использование хранилища S3 значительно снижает стоимость хранения.

1. Общий список объектов и правил их обработки публикуется в каталоге данных на базе DataHub (с поддержкой функционала Data Discovery, Data Quality, Metadata Management, Data Governance, Data Lineage) для управления доступом и отслеживания истории данных.
1. Обработанные данные из Managed Trino и Managed Spark могут быть использованы в различных внешних аналитических системах: MLflow, Jupyter, ClickHouse. Эти системы позволяют проводить углубленный анализ данных, создавать детализированные визуализации и управлять жизненным циклом моделей машинного обучения.

## {heading(Модели обработки данных)[id=dlh_data_processing_models]}

В зависимости от задачи данные могут обрабатываться следующими способами:

- _PULL-модель_ — это подход, при котором данные из источника извлекаются по расписанию путем выполнения batch-процессов, которыми удобно управлять в Managed Airflow. Подход применяется для простых ETL- и ELT-процессов, аналитики в хранилище S3, BI-интеграции, SQL-запросов к базам данных и если нагрузку на источник нужно контролировать.

- _PUSH-модель_ — это подход, при котором данные из источника автоматически отправляются в Managed Spark или Managed Trino. Подход используется для задач, где критична непрерывная доставка и обработка больших объемов данных: сложные ETL- и ELT-процессы, подготовка данных для аналитики, машинное обучение на больших данных.

При проектировании архитектуры Data Lakehouse важно определить, какие типы данных и каким образом будут обрабатываться:

[cols="<,<,<",options="header"]
|===
| Критерий
| PULL-модель
| PUSH-модель

| Сервис
| {linkto(../components/airflow#dlh_airflow)[text=Managed Airflow]}, {linkto(../components/trino#dlh_trino)[text=Managed Trino]}, {linkto(../components/spark#dlh_spark)[text=Managed Spark]} (пакетная обработка)
| {linkto(../components/spark#dlh_spark)[text=Managed Spark]} (потоковая обработка, микробатчи)

| Поддержка источников
| API, БД, файлы
| Для каждого источника необходимо разработать компонент, который будет отправлять данные через Producer API

| Частота обновления
| По расписанию
| В реальном времени

| Задержка данных  
| 5–60 минут
| < 1 секунды

| Нагрузка на источник
| Высокая (50–500 подключений в час)
| Низкая (1–5 постоянных подключений)

| Масштабируемость
| Ограниченная (до 100 параллельных операций в секунду)
| Высокая (до 10 000 параллельных операций в секунду)

| Сложность интеграции
| Низкая (1–2 дня на конфигурацию)
| Высокая (требуется разработка Producer)
|===
