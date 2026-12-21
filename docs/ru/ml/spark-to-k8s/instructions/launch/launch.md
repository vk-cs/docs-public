# {heading(Запуск заданий в кластере Spark)[id=mlspark-instructions-launch]}

Чтобы запустить задание на {linkto(../create#mlspark-instructions-create)[text=созданном]} кластере Managed Spark:

1. {linkto(../../ml-platform-library/authz#mlspark-library-authz)[text=Авторизуйтесь]} в библиотеке Cloud ML Platform.

    {cut(Пример скрипта Python)}

    ```python
    from mlplatform_client import MLPlatform

    REFRESH_TOKEN = '<ЗНАЧЕНИЕ_ТОКЕНА_ДОСТУПА>'
    mlp = MLPlatform(REFRESH_TOKEN)
    ```

    {/cut}

1. Создайте манифест `job_manifest` с описанием задания одним из способов:

    - Получите стандартный манифест с помощью метода [get_default_manifest](../../ml-platform-library/library-reference/spark-jobs#mlspark-library-reference-spark-jobs-get_default_manifest).
    - Загрузите манифест из YAML-файла с помощью метода {linkto(../../ml-platform-library/library-reference/spark-jobs#mlspark-library-reference-spark-jobs-get_manifest_from_yaml_file)[text=get_manifest_from_yaml_file]}.

1. (Опционально) [Создайте](/ru/storage/s3/instructions/buckets/create-bucket) дополнительные бакеты для хранения файлов или зависимостей.

    {note:info}

    По умолчанию кластер Managed Spark имеет доступ к бакету, имя которого указано в параметре `s3_bucket_name`. Получить это имя можно с помощью метода {linkto(../../ml-platform-library/library-reference/clusters#mlspark-library-reference-clusters-get_clusters)[text=get_clusters]} или в разделе **ML Platform → Spark в k8s** личного кабинета {var(cloud)} на странице свойств кластера Managed Spark.

    {/note}

1. (Опционально) {linkto(../../instructions/buckets#mlspark-instructions-buckets)[text=Предоставьте]} кластеру Managed Spark доступ к дополнительно созданным бакетам.
1. (Опционально) [Загрузите](/ru/storage/s3/instructions/objects/upload-object) в бакеты файлы и зависимости, необходимые для выполнения задания Spark.

    {cut(Пример скрипта Python)}

    ```python
    job_manifest.set_jars([f"s3a://<ИМЯ_БАКЕТА>/spark-files/test.jar"])
    job_manifest.set_files([f"s3a://<ИМЯ_БАКЕТА>/datasets/dataset.csv"])
    job_manifest.add_pyfiles([f"s3a://<ИМЯ_БАКЕТА>/spark-files/python_file.py"])
    ```

    {/cut}

1. (Опционально) Настройте манифест `job_manifest` в соответствии с требованиями задания:

    - Создайте переменные.

      {cut(Пример скрипта Python)}

      ```python
      #Получить список кластеров Managed Spark
      clusters = mlp.get_clusters()

      #Задать значения для часто используемых переменных
      CLUSTER_ID = clusters[0].id
      BUCKET_NAME = clusters[0].s3_bucket_name
      JOB_NAME = "sample-spark-job"
        
      #Задать переменные окружения для драйвера Spark
      job_manifest.add_driver_env(
          [{"name": "S3_INPUT_PATH", "value": "s3a://{BUCKET_NAME}/input"},
           {"name": "S3_OUTPUT_PATH", "value": "s3a://{BUCKET_NAME}/output"}])

      #Задать переменные окружения для исполнителя Spark
      job_manifest.add_executor_env(
          [{"name": "S3_INPUT_PATH", "value": "s3a://{BUCKET_NAME}/input"},
           {"name": "S3_OUTPUT_PATH", "value": "s3a://{BUCKET_NAME}/output"}])

      ```

      {/cut}

    - Измените настройки исполнителя Spark.

      {cut(Пример скрипта Python)}

      ```python
      job_manifest.set_executor_settings(
        {"instances": 2, "cores": 2, "memory": "1024m"})
      ```

      {/cut}

    - Измените настройки драйвера Spark.

      {cut(Пример скрипта Python)}

      ```python
      job_manifest.set_driver_settings(
        {"coreLimit": "100m", "cores": 2, "memory": "1024m"})
      ```

      {/cut}

    Больше примеров настройки манифеста приведено в описании метода {linkto(../../ml-platform-library/library-reference/spark-jobs#mlspark-library-reference-spark-jobs-get_default_manifest-signature)[text=get_default_manifest-signature]}.

1. Отправьте задание Spark в кластер с помощью метода {linkto(../../ml-platform-library/library-reference/spark-jobs#mlspark-library-reference-spark-jobs-spark_submit_job)[text=spark_submit_job]}. Чтобы указать путь к файлу с кодом приложения, используйте один из способов:

    {tabs}
    
    {tab(Локальный файл)}
    Укажите локальный путь к файлу приложения на Python в аргументе `pycode_file_path` метода `spark_submit_job`.

    Пример скрипта Python:

    ```python
    mlp.spark_submit_job(cluster_id=CLUSTER_ID, manifest=job_manifest, pycode_file_path="<ИМЯ_ПРИЛОЖЕНИЯ>.py")
    ```

    {/tab}
    
    {tab(Файл в Docker-образе)}
        
    Укажите путь к файлу приложения, встроенному в Docker-образ кластера Managed Spark, в поле `main_app_file` манифеста приложения.

    Пример скрипта Python:

    ```python
    job_manifest.main_app_file="local:///opt/spark/examples/src/main/python/<ИМЯ_ПРИЛОЖЕНИЯ>.py"
    mlp.spark_submit_job(cluster_id=CLUSTER_ID, manifest=job_manifest)
    ```

    {/tab}
    
    {tab(Файл в бакете)}
    
    Укажите путь к файлу приложения, загруженному в бакет, в поле `main_app_file` манифеста приложения.

    Пример скрипта для разных языков:

    {tabs}
    
    {tab(Scala)}
        
    ```scala
    job_manifest.spec_type = "Scala"
    job_manifest.main_class = "org.apache.spark.examples.<имя главного класса>"
    job_manifest.main_app_file = f"s3a://{BUCKET_NAME}/spark-files/<ИМЯ_ПРИЛОЖЕНИЯ>.jar"

    mlp.spark_submit_job(cluster_id=CLUSTER_ID, manifest=job_manifest)
    ```

    {/tab}
    
    {tab(Java)}
    
    ```java
    job_manifest.spec_type = "Java"
    job_manifest.main_class = "org.apache.spark.examples.<имя главного класса>"
    job_manifest.main_app_file = f"s3a://{BUCKET_NAME}/spark-files/<ИМЯ_ПРИЛОЖЕНИЯ>.java"

    mlp.spark_submit_job(cluster_id=CLUSTER_ID, manifest=job_manifest)
    ```

    {/tab}
    
    {tab(Python)}
    
    ```python
    job_manifest.main_app_file = f"s3a://{BUCKET_NAME}/spark-files/<ИМЯ_ПРИЛОЖЕНИЯ>.py"

    mlp.spark_submit_job(cluster_id=CLUSTER_ID, manifest=job_manifest)
    ```

    {/tab}

    {/tabs}

    Здесь `spark-files` — директория бакета, куда ранее были загружены файлы с кодом приложения.

    {/tab}

    {/tabs}

{note:info}

Подробные примеры запуска заданий Spark приведены в разделах {linkto(../../how-to-guides/submit-basic-job-pi#mlspark-htg-basic)[text=Базовая работа с заданиями Spark]} и {linkto(../../how-to-guides/submit-advanced-job-clickhouse#mlspark-htg-advanced)[text=Продвинутая работа с заданиями Spark]}.

{/note}
