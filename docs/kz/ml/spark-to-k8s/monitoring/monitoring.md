# Spark кластеріне қосылу {params[number=1;position=prefix;anchor=mlspark-monitoring]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Сіз Spark кластерінің күйін бақылап, оның жұмысын келесі құралдар мен сервистерді пайдаланып талдай аласыз:

- Cloud Logging;
- Cloud Monitoring;
- Cloud Alerting;
- кластер оқиғалары журналы;
- Spark History Server;
- Cloud ML Platform кітапханасының әдістері.

## Cloud Logging пайдалану {params[number=1.1;position=prefix;anchor=mlspark-monitoring-cloud-logging]}

[Cloud Logging](/kz/monitoring-services/logging) сервисі пайдаланушы қолданбалары мен VK Cloud сервистерінің логтарын жинауды, сақтауды және көрсетуді орындайды.

Кластер логтарын көру мүмкіндігіне ие болу үшін:

1. Кластердің ВМ-на [логтау плагинін орнатыңыз](/kz/monitoring-services/logging/instructions/connect-plugin).
1. Деректер жиналуы үшін бірнеше минут күтіңіз.
1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. Қажетті кластер орналасқан жобаны таңдаңыз.
1. **Мониторинг** → **Логтау** бөліміне өтіңіз.
1. Кестедегі логтарды сүзуді [баптаңыз](/kz/monitoring-services/logging/instructions/view-logs).

## Cloud Monitoring пайдалану {params[number=1.2;position=prefix;anchor=mlspark-monitoring-cloud-monitoring]}

[Cloud Monitoring](/kz/monitoring-services/monitoring) сервисі кластердің күйін берілген метрикалар бойынша нақты уақыт режимінде бақылауға және талдауға мүмкіндік береді. Сервис метрикаларды жинау деректерін графиктерде көрсетеді, оларды кластер жұмысы туралы тек қажетті ақпаратты алатындай етіп баптауға болады.

Кластер мониторингі графигін қосу үшін [нұсқаулықты](/kz/monitoring-services/monitoring/instructions/manage-dashboards/manage-charts#monitoring-create-custom-chart) пайдаланыңыз. **Ресурс түрі** өрісінде **k8s-тағы Spark сервисі** нұсқасын таңдаңыз.

## Cloud Alerting пайдалану {params[number=1.3;position=prefix;anchor=mlspark-monitoring-cloud-alerting]}

[Cloud Alerting](/kz/monitoring-services/alerting) сервисі VK Cloud сервистерінің негізгі метрикалары өзгергені туралы хабарлауды баптауға мүмкіндік береді.

Кластер жұмысы туралы хабарламаларды алу үшін:

1. [Хабарландыру арнасын жасаңыз](/kz/monitoring-services/alerting/instructions/notification#alerting-notification-add).
1. Жасалған байланыс арнасы бойынша қандай шарттарда хабарламалар жіберілетінін [баптаңыз](/kz/monitoring-services/alerting/instructions/triggers#alerting-triggers-add).

## Оқиғалар журналын пайдалану {params[number=1.4;position=prefix;anchor=mlspark-monitoring-event-journal]}

Оқиғалар журналында кластер жұмысындағы сыни қателер туралы хабарламалар болады.

Оқиғалар журналын көру үшін:

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. Қажетті кластер орналасқан жобаны таңдаңыз.
1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
1. Қажетті кластердің атауын басыңыз.
1. **Оқиғалар журналы** қойындысына өтіңіз.

Егер кластер жұмысында қателер болса, олар қойындыда көрсетіледі.

## Spark History Server пайдалану {params[number=1.5;position=prefix;anchor=mlspark-monitoring-spark-history-server]}

Spark History Server сервисі тапсырмалардың орындалу тарихы туралы ақпаратты жинайды және қолданба логтарын веб-интерфейсте көруге мүмкіндік береді. Сервис әрбір Spark кластері үшін қосылады.

Spark History Server ішіндегі логтарды көру үшін:

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. Қажетті кластер орналасқан жобаны таңдаңыз.
1. **ML Platform → Spark в k8s** бөліміне өтіңіз.
1. Қажетті кластердің атауын басыңыз.
1. **Жалпы деректер** қойындысында **Spark History Server** жолындағы сілтеме бойынша өтіңіз.
1. Spark History Server инстансы ашылады. Авторизация үшін тіркелгі деректерін енгізіңіз:

    - VK Cloud жеке кабинетінің логині мен құпиясөзі — бұл тәсіл ескі кластерлер үшін қолданылады;
    - [қолжетімділік токені](../ml-platform-library/authz#mlspark-library-authz) — бұл тәсіл жаңа кластерлер үшін қолданылады.

Кластер оқиғаларының тізімі көрсетіледі.

## Cloud ML Platform кітапханасын пайдалану

[Cloud ML Platform](../ml-platform-library/library-reference) кітапханасы кластер оқиғалары мен логтарының тізімдерін алуға мүмкіндік береді.

Келесі әдістерді пайдаланыңыз:

- [spark_events](../ml-platform-library/library-reference/spark-jobs#mlspark-library-reference-spark-jobs-spark_events) — кластерде болған оқиғалардың тізімін алу.
- [spark_job_logs](../ml-platform-library/library-reference/spark-jobs#mlspark-library-reference-spark-jobs-spark_job_logs) — қажетті қолданбаның логтарын көрсету.
