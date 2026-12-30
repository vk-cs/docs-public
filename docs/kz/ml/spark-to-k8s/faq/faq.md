# Сұрақтар мен жауаптар {params[number=1;position=prefix;anchor=mlspark-faq]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

<details>
<summary>master-түйін үшін қандай конфигурация пайдаланылады?</summary>


Master-түйін конфигурациясын кластердің жұмыс режимі анықтайды.

- **DEV**: master-түйін үшін 2 vCPU және 4 GB RAM бар виртуалды машина пайдаланылады.
- **PROD**: master-түйін үшін 6 vCPU және 6 GB RAM бар виртуалды машина пайдаланылады.
</details>

<details>
<summary>Кластерге kubectl немесе кітапхана арқылы қосылуға бола ма?</summary>


Кластерге қосылу үшін VK Cloud жеке кабинетінде немесе Cloud ML Platform кітапханасында қолжетімділік токендерін пайдаланыңыз. Токендерді жасау процесі [Аутентификация және авторизация](../ml-platform-library/authz#mlspark-library-authz) бөлімінде егжей-тегжейлі сипатталған.

<err>



Spark кластеріне қосылу үшін kubectl қолданбаңыз және Kubernetes мәндерін тікелей өзгертпеңіз: secrets, namespaces, Deployments, ConfigMaps, Spark Operator баптаулары.

Бұл қолданбаның дұрыс жұмыс істемеуіне әкелуі мүмкін.

</err>
</details>

<details>
<summary>Spark History Server-ге қалай қол жеткізуге болады?</summary>


[нұсқаулықты](../monitoring#mlspark-monitoring-spark-history-server) пайдаланыңыз.
</details>

<details>
<summary>Бакетке қалай қол жеткізуге болады?</summary>


Әдепкі бойынша Spark кластерінің кластермен бірге автоматты түрде жасалатын [VK Object Storage](/kz/storage/s3) бакетіне қолжетімділігі бар. Басқа бакеттерге қол жеткізу үшін [нұсқаулықты](../instructions/buckets#mlspark-instructions-buckets) пайдаланыңыз.
</details>

<details>
<summary>Spark кластері үшін мониторинг және логтау бойынша қандай сервистерді қосуға болады?</summary>


Spark кластерлері әдепкі бойынша келесі сервистерге қосылған:

- [Cloud Logging](/kz/monitoring-services/logging) — логтарды жинау және талдау.
- [Cloud Alerting](/kz/monitoring-services/alerting) — VK Cloud сервистерінің негізгі метрикалары өзгерген кезде хабарламалар жіберу.
- [Cloud Monitoring](/kz/monitoring-services/monitoring) — метрикалардың кең жиынтығын пайдалана отырып, ресурстардың күйін бақылау.

Толығырақ — [Кластер мониторингі](../monitoring#mlspark-monitoring) мақаласында.
</details>
