# Spark Connect-пен жұмыс істеу {params[number=1;position=prefix;anchor=mlspark-library-reference-spark-connect]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Бұл әдістер Spark Connect клиенті арқылы Managed Spark кластерімен қашықтан жұмыс істеуге мүмкіндік береді.

<warn>



Осы әдістерді пайдаланбас бұрын, [Spark Connect арқылы Managed Spark кластеріне қосылыңыз](../../../connect/spark-connect#mlspark-connect-spark-connect).

</warn>

## add_spark_connect_jars {params[number=1.1;position=prefix;anchor=mlspark-library-reference-spark-connect-add_spark_connect_jars]}

Spark Connect арқылы jar-файлдарға, Maven пакеттеріне және баламалы репозиторийлерге жолдарды Managed Spark кластеріне беру.

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../../authz#mlspark-library-authz).

### Аргументы метода {params[number=1.1.1;position=prefix;anchor=mlspark-library-reference-spark-connect-add_spark_connect_jars-arguments]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 66.6668%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Аргумент</th>
<th class="tableblock halign-left valign-top">Түрі</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cluster_id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің идентификаторы.

Managed Spark кластерлерінің тізімін және олардың идентификаторларын [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`jars`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[str]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">jar-файлдарға жолдар тізімі немесе `None` мәні. Әдепкі мәні: `None`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`packages`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[str]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Maven пакеттеріне жолдар тізімі немесе `None` мәні. Әдепкі мәні: `None`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`repositories`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[str]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Баламалы репозиторийлерге жолдар тізімі немесе `None` мәні. Әдепкі мәні: `None`</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.1.2;position=prefix;anchor=mlspark-library-reference-spark-connect-add_spark_connect_jars-result]}

Spark серверінің баптаулары туралы ақпаратты қамтитын `K8sSparkConnectSettings` класының объектісі.

### Сигнатура метода и пример использования {params[number=1.1.3;position=prefix;anchor=mlspark-library-reference-spark-connect-add_spark_connect_jars-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
add_spark_connect_jars(cluster_id: str,
                       jars: list[str] | None = None,
                       packages: list[str] | None = None, 
                       repositories: list[str] | None = None, 
                       **kwargs
                      ) -> mlplatform_client.serializers.spark_proxy.K8sSparkConnectSettings
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін қол жеткізу токенінің мәні Python скриптінің мысалында көрсетілген.

Production-ортада токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиясөздер қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../../authz#mlspark-library-authz).

</err>

1. [Кітапхананы орнатыңыз](../../install#mlspark-library-install), егер бұл әлі жасалмаса.
1. [Қол жеткізу токенін жасаңыз](../../authz#mlspark-library-authz) `Администратор` рөлімен, егер бұл әлі жасалмаса.
1. [Spark кластерін жасаңыз](../../../instructions/create#mlspark-instructions-create), егер бұл әлі жасалмаса.
1. [Managed Spark кластерінің бакетіне](/kz/storage/s3/instructions/objects/upload-object) Spark Connect арқылы қосу қажет jar-файлдарды жүктеңіз.
1. Бакет атауын сақтаңыз. Әрі қарай скриптте `spark-k8s-XXXX-bucket` атауы пайдаланылады.
1. [Spark Connect арқылы Managed Spark кластеріне қосылыңыз](../../../connect/spark-connect#mlspark-connect-spark-connect), егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   # Авторизоваться в библиотеке по токену доступа
   REFRESH_TOKEN = '<значение токена доступа>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   # Получить ID кластера Managed Spark
   clusters = mlp.get_clusters()
   CLUSTER_ID = clusters[0].id

   # Определить переменные, которые содержат пути к jar-файлам, пакетам Maven и альтернативным репозиториям
   jars = ["s3a://spark-k8s-XXXX-bucket/spark-files/example1.jar", "s3a://spark-k8s-XXXX-bucket/spark-files/example2.jar"]
   packages = ["ai.catboost:catboost-spark_3.4_2.12:1.2.2", "com.databricks:spark-csv_2.10:1.3.0"]
   repositories = None

   # Передать зависимости клиенту Spark Connect
   settings = mlp.add_spark_connect_jars(CLUSTER_ID, jars=jars, packages=packages, repositories=repositories)
   print(settings)

   ```

   Сәтті болған жағдайда Spark сервері баптаулары туралы ақпарат шығарылады. Атап айтқанда, `spark.jars` және `spark.jars.packages` параметрлері шығарылады, олардың ішінде Spark Connect арқылы берілген jar-файлдарға жолдар мен Maven пакеттері болады.

   ```txt
   spark.hadoop.parquet.block.size 33554432
   spark.connect.grpc.binding.port 15002
   spark.decommission.enabled true
   spark.delta.logStore.s3.impl io.delta.storage.S3DynamoDBLogStore
   spark.delta.logStore.s3a.impl io.delta.storage.S3DynamoDBLogStore
   spark.driver.cores 1
   spark.driver.coreRequest 1
   spark.driver.extraClassPath /opt/spark/jars/*

   ...

   spark.worker.ui.retainedDrivers	10
   spark.sql.ui.retainedExecutions 100
   spark.streaming.ui.retainedBatches 100
   spark.ui.retainedDeadExecutors 10
   spark.jars.ivy /tmp/.ivy
   spark.jars s3a://spark-k8s-XXXX-bucket/spark-files/example1.jar,s3a://spark-k8s-XXXX-bucket/spark-files/example2.jar
   spark.jars.packages ai.catboost:catboost-spark_3.4_2.12:1.2.2,com.databricks:spark-csv_2.10:1.3.0
   ```
</details>
