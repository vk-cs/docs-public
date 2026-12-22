# О сервисе {params[number=1;position=prefix;anchor=monitoring-architecture]}

Сервис Cloud Monitoring состоит из нескольких частей:

- Масштабируемый API по приему метрик.
- Распределенное хранилище метрик.
- Масштабируемый API по чтению значений метрик и построению запроса.
- Агенты для отправки стандартных метрик.
- Пользовательский интерфейс с возможностью строить дашборды и графики.
- Сервис централизованного обновления агентов мониторинга.

## Пространства имен (namespace) {params[number=1.1;position=prefix;anchor=monitoring-namespace]}

Каждый сервис пишет данные в свое пространство имен. Стандартные названия для пространств имен, формируемые сервисами VK Cloud, имеют вид: `mcs/servicename`. Если необходимо писать пользовательские метрики, то название для пространства имен не должно начинаться с символов `mcs/`.

#### Стандартные пространства имен {params[anchor=monitoring-standard-namespace]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Название сервиса</th>
<th class="tableblock halign-left valign-top">Название пространства имен</th>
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
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Bare Metal</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mcs/baremetal`</p></td>
</tr>
</tbody>
</table>


## Метки (label) {params[number=1.2;position=prefix;anchor=monitoring-label]}

В метках передается дополнительная метаинформация, которая может идентифицировать целевой ресурс, например для ВМ это могут быть название или идентификатор ВМ.

Для каждой метрики, которая отправляется в хранилище, можно указать произвольный набор меток, т.е. пар ключ/значение. Например, вы вместе со значением метрики `cpu_total` хотите передать имя хоста виртуальной машины и название зоны доступности, в которой она находится. Тогда вам необходимо заполнить значения для меток `host` и `availability_zone`.

Переданные метки и их значения сохраняются в базу данных Cloud Monitoring. Значения одной и той же метрики автоматически агрегируются с точностью до периодов 1 минута, 5 минут, 1 час. Агрегирование происходит по всем полям меток, с которыми было сохранено значение метрики.

Далее ключи и значения меток можно использовать для построения запросов, которые фильтруют и группируют значения метрик. Например, можно построить такой запрос в формате типа PromQL:

```promql
SUM BY(host) (cpu:Minimum{instance="<"span >"server1", app!="<"span >"system"})
```

```promql
SUM BY(job) (cpu:Average{host="<"span >"server1", job!="<"span >"system"}[12h] offset 24h)
```

## Язык запросов PromQL {params[number=1.3;position=prefix;anchor=monitoring-mon-read-metrics]}

Для получения значений метрик Cloud Monitoring предоставляет API с поддержкой подмножества языка запросов PromQL.

Синтаксис запросов, операторы фильтрации и функции агрегации описаны в [официальной документации Prometheus](https://prometheus.io/docs/prometheus/latest/querying/basics/).

## Агрегирование {params[number=1.4;position=prefix;anchor=monitoring-aggregation]}

Основные характеристики процесса агрегирования:

- Cloud Monitoring автоматически агрегирует значения метрик по интервалам 1 минута, 5 минут, 1 час.
- Сырые значения метрик автоматически удаляются после агрегирования.
- По умолчанию поддерживаются следующие функции агрегирования:

  - минимум,
  - максимум,
  - среднее.

- Агрегирование происходит по всем полям меток, с которыми было сохранено значение метрики.
- Агрегированные метрики хранятся в течение 30 дней.
- Пользователь может получить значения агрегированных метрик с фильтрацией по необходимым значениям меток.

## Единицы измерения {params[number=1.5;position=prefix;anchor=monitoring-units-of-measurement]}

В Cloud Monitoring есть стандартные единицы измерений, которые можно передавать и по которым можно агрегировать:

- `Seconds`, 
- `Microseconds`, 
- `Milliseconds`, 
- `Bytes`, 
- `Kilobytes`, 
- `Megabytes`, 
- `Gigabytes`, 
- `Terabytes`, 
- `Bits`, 
- `Kilobits`, 
- `Megabits`, 
- `Gigabits`, 
- `Terabits`, 
- `Percent`, 
- `Count`, 
- `Bytes/Second`, 
- `Kilobytes/Second`, 
- `Megabytes/Second`, 
- `Gigabytes/Second`, 
- `Terabytes/Second`, 
- `Bits/Second`, 
- `Kilobits/Second`, 
- `Megabits/Second`, 
- `Gigabits/Second`, 
- `Terabits/Second`, 
- `Count/Second`, 
- `None`.

Если единица измерений не указана, используется `None`.
