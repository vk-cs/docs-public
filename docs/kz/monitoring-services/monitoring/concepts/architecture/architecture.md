# Мониторинг қызметі туралы {params[number=1;position=prefix;anchor=monitoring-architecture]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Cloud Monitoring қызметі бірнеше бөліктен тұрады:

- Метрикаларды қабылдауға арналған масштабталатын API.
- Метрикалардың таратылған қоймасы.
- Метрикалардың мәндерін оқуға және сұрау құруға арналған масштабталатын API.
- Стандартты метрикаларды жібуге арналған агенттер.
- Дашбордтар мен графиктер құру мүмкіндігі бар пайдаланушы интерфейсі.
- Мониторинг агенттерін орталықтандырылған жаңарту қызметі.

#### Стандартты атаулар кеңістіктері {params[anchor=monitoring-standard-namespace]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Сервис атауы</th>
<th class="tableblock halign-left valign-top">Атаулар кеңістігінің атауы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Cloud Servers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mcs/vm`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Cloud Networks</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mcs/network`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">VK Object Storage</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mcs/cloudstorage`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Containers</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mcs/containers`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Cloud Databases</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mcs/databases`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">SQS</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mcs/managedqueue`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Marketplace</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mcs/marketplace`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">CDN</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mcs/cdn`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Arenadata DB as a Service</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mcs/dwh`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Cloud Monitoring</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mcs/monitoring`</p></td>
</tr>
</tbody>
</table>


## Белгілер (label) {params[number=1.1;position=prefix;anchor=monitoring-label]}

Белгілерде мақсатты ресурсты сәйкестендіре алатын қосымша метаақпарат беріледі, мысалы, ВМ үшін бұл ВМ атауы немесе идентификаторы болуы мүмкін.

Қоймаға жіберілетін әрбір метрика үшін еркін белгілер жиынын, яғни кілт/мән жұптарын, көрсетуге болады. Мысалы, `cpu_total` метрикасының мәнімен бірге виртуалды машинаның хост атауын және ол орналасқан қолжетімділік аймағының атауын бергіңіз келсе, онда `host` және `availability_zone` белгілері үшін мәндерді толтыруыңыз қажет.

Берілген белгілер мен олардың мәндері Cloud Monitoring дерекқорында сақталады. Бірдей метриканың мәндері 1 минут, 5 минут және 1 сағат кезеңдерінің дәлдігімен автоматты түрде агрегатталады. Агрегаттау метрика мәні сақталған белгілердің барлық өрістері бойынша орындалады.

Бұдан әрі белгілердің кілттері мен мәндерін метрика мәндерін сүзетін және топтайтын сұрауларды құру үшін пайдалануға болады. Мысалы, PromQL түріндегі пішімде мынадай сұрауды құруға болады:

```promql
SUM BY(host) (cpu:Minimum{instance="<"span >"server1", app!="<"span >"system"})
```

```promql
SUM BY(job) (cpu:Average{host="<"span >"server1", job!="<"span >"system"}[12h] offset 24h)
```

## PromQL сұрау тілі {params[number=1.2;position=prefix;anchor=monitoring-mon-read-metrics]}

Cloud Monitoring метрика мәндерін алу үшін PromQL сұрау тілінің ішкі жиынын қолдайтын API ұсынады.

Сұрау синтаксисі, сүзгілеу операторлары және агрегаттау функциялары [Prometheus ресми құжаттамасында](https://prometheus.io/docs/prometheus/latest/querying/basics/) сипатталған.

## Агрегаттау {params[number=1.3;position=prefix;anchor=monitoring-aggregation]}

Агрегаттау процесінің негізгі сипаттамалары:

- Cloud Monitoring метрика мәндерін 1 минут, 5 минут және 1 сағат интервалдары бойынша автоматты түрде агрегаттайды.
- Метрикалардың бастапқы мәндері агрегаттаудан кейін автоматты түрде жойылады.
- Әдепкі бойынша келесі агрегаттау функцияларына қолдау көрсетіледі:

  - минимум,
  - максимум,
  - орташа мән.

- Агрегаттау метрика мәні сақталған белгілердің барлық өрістері бойынша орындалады.
- Агрегатталған метрикалар 30 күн бойы сақталады.
- Пайдаланушы қажетті белгі мәндері бойынша сүзгілеп, агрегатталған метрикалардың мәндерін ала алады.

