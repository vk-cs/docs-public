# Сервис туралы {params[number=1;position=prefix;anchor=mlspark-concepts-about]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>



Apache Spark — үлкен деректерді үлестірілген түрде өңдеуге арналған сервис. Ол Java, Scala, Python және R тілдеріндегі API-интерфейстерден, сондай-ақ SQL үшін [Spark SQL](https://spark.apache.org/docs/latest/sql-programming-guide.html), [Pandas API](https://spark.apache.org/docs/latest/api/python/getting_started/quickstart_ps.html), машиналық оқытуға арналған [MLlib](https://spark.apache.org/docs/latest/ml-guide.html), графтарды өңдеуге арналған [GraphX](https://spark.apache.org/docs/latest/graphx-programming-guide.html) және ағындық өңдеуге арналған [Structured Streaming](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html) өңдеу құралдарынан тұрады. Spark көбінесе Hadoop-кластерінің құрамында пайдаланылады.

Managed Spark — VK Cloud ұсынған [Apache Spark Operator](https://github.com/GoogleCloudPlatform/spark-on-k8s-operator) және [Managed Containers](/kz/kubernetes/mk8s) негізіндегі шешім. Ол Hadoop-кластерін пайдаланбай, Docker Registry-ден алынған образдың көмегімен Kubernetes ішінде Spark-ты орналастыруға мүмкіндік береді.

## Сервис қандай міндеттерге жарайды {params[number=1.1;position=prefix;anchor=use_cases]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>
- Үлкен деректерді үлестірілген түрде өңдеу.
- Объектілік сақтау орнынан деректерді оқып, оларды кейін өңдеу үшін БД-ға экспорттау (ClickHouse, Greenplum, PostgreSQL). Сондай-ақ деректерді БД-дан объектілік сақтау орнына жіберуге болады.
- Үлкен деректерді пайдаланып ML-модельдерді үлестірілген түрде оқыту.
- [GraphX](https://spark.apache.org/docs/latest/graphx-programming-guide.html) компонентін пайдалана отырып графтық есептеулерді орындау.






## Сервистің мүмкіндіктері {params[number=1.2;position=prefix;anchor=mlspark-concepts-about-capabilities]}

- Kubernetes ішінде Spark кластерін өрістету.
- Өрістетілетін кластерлердің master-түйіндерін автоматты түрде баптау.
- Алдын ала орнатылған Spark бейнесі бар VK Cloud [Docker Registry](/kz/kubernetes/mk8s/instructions/addons/advanced-installation/install-advanced-registry) пайдалану.
- Автоматты масштабтауды қолдай отырып, кластерді көлденең және тік масштабтау.
- Токендер мен рөлдік модель арқылы қолжетімділікті шектеу.
- Кластерді жою немесе оны кесте бойынша ұйқы режиміне ауыстыру.
- Spark History Server көмегімен Spark тапсырмаларының орындалу тарихын бақылау.
- [Cloud Logging](/kz/monitoring-services/logging), [Cloud Alerting](/kz/monitoring-services/alerting), [Cloud Monitoring](/kz/monitoring-services/monitoring) сервистері арқылы өнімділікті талдау, қателерді іздеу және кластер күйін мониторингтеу.
- S3 қолдауы бар [VK Object Storage](/kz/storage/s3) қоймасында объектілерді сақтау.
- [Cloud ML Platform Python-кітапханасы](../../ml-platform-library) арқылы кластерді басқару, қолданбаларды іске қосу және жөндеу.
