# ConfigMaps-пен жұмыс істеу {params[number=1;position=prefix;anchor=mlspark-library-reference-configmaps]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Бұл әдістер Managed Spark кластерінің жұмысын қамтамасыз ететін Managed Containers кластерінің [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) (конфигурация карталарымен) жұмыс істеуге мүмкіндік береді. Олар конфигурациялық деректерді: орта айнымалыларын, пәрмен жолы аргументтерін немесе конфигурация файлдарын сақтау үшін пайдаланылады. ConfigMap қолдану нақты орындау ортасына тәуелді конфигурациялық деректер баптауын қолданба кодынан бөлуге мүмкіндік береді. Бұл сіздің Spark қолданбаларыңызды кодты орындау орталары арасында тасымалдауды жеңілдетеді.

<warn>



ConfigMap класы сақталатын деректердің құпиялылығы мен шифрлануын қамтамасыз етпейді. Құпия деректермен жұмыс істеу үшін [құпиялармен жұмыс істеу әдістерін](../secrets#mlspark-library-reference-secrets) немесе үшінші тарап құралдарын пайдаланыңыз.

</warn>

## create_configmap_from_yaml {params[number=1.1;position=prefix;anchor=mlspark-library-reference-configmaps-create_configmap_from_yaml]}

Берілген манифест негізінде көрсетілген атаулар кеңістігінде ConfigMap жасаңыз. Манифест YAML форматында болуы керек.

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../../authz#mlspark-library-authz).

### Әдіс аргументтері {params[number=1.1.1;position=prefix;anchor=mlspark-library-reference-configmaps-create_configmap_from_yaml-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`configmap_yaml_path`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне беру керек манифесті бар YAML-файлға жол</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ConfigMap жасау керек атаулар кеңістігінің атауы. Атаулар кеңістігі бар болуы керек, әйтпесе ConfigMap жасалмайды.

Аргумент болмаған жағдайда әдепкі мән пайдаланылады: `default`</p></td>
</tr>
</tbody>
</table>

### Қайтарылатын мән {params[number=1.1.2;position=prefix;anchor=mlspark-library-reference-configmaps-create_configmap_from_yaml-result]}

Жасалған ConfigMap туралы ақпаратты қамтитын `K8sConfigmap` класының объектісі.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 66.6668%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Өріс</th>
<th class="tableblock halign-left valign-top">Түрі</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`data`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`dict[str,str]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`кілт: мән` жұптары түріндегі ConfigMap деректері</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ConfigMap атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ConfigMap жасалған атаулар кеңістігінің атауы</p></td>
</tr>
</tbody>
</table>

### Әдіс сигнатурасы, манифест мысалдары және әдісті пайдалану мысалы {params[number=1.1.3;position=prefix;anchor=mlspark-library-reference-configmaps-create_configmap_from_yaml-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
create_configmap_from_yaml(cluster_id: str,
                           configmap_yaml_path: str,
                           namespace: str = 'default',
                           **kwargs
                          ) -> mlplatform_client.serializers.spark_proxy.K8sConfigmap
```
</details>

<details>
<summary>Managed Spark кластеріне арналған қолданба коды бар манифест мысалы</summary>


```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: custom-job-py
  namespace: default
data:
  custom_job.py: |
    import sys
    import os

    from random import random
    from operator import add

    from pyspark.sql import SparkSession

    """
        Usage: pi [partitions]
    """
    spark = SparkSession\
        .builder\
        .appName("PythonPi")\
        .getOrCreate()
    spark.sparkContext.setLogLevel('DEBUG')

    partitions = int(sys.argv[1]) if len(sys.argv) > 1 else 2
    n = 100000 * partitions

    def f(_: int) -> float:
        x = random() * 2 - 1
        y = random() * 2 - 1
        return 1 if x ** 2 + y ** 2 <= 1 else 0

    count = spark.sparkContext.parallelize(range(1, n + 1), partitions).map(f).reduce(add)
    print("Pi is roughly %f" % (4.0 * count / n))

    spark.stop()
```
</details>

<details>
<summary>MongoDB дерекқоры инстансына қол жеткізу баптаулары бар манифест мысалы (mongodb_configmap.yaml)</summary>


```yaml
kind: ConfigMap
apiVersion: v1
metadata:
  name: example-configmap
data:
  # Configuration values can be set as key-value properties
  database: mongodb
  database_uri: mongodb://localhost:27017
  # Or set as complete file contents (even JSON!)
  keys: | 
    image.public.key=771 
    rsa.public.key=42
```
</details>

<details>
<summary>mongodb_configmap.yaml манифесті үшін әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін қол жеткізу токенінің мәні Python скрипті мысалында көрсетілген.

production-ортада токендермен ашық түрде жұмыс істемеңіз. Орта айнымалыларын, құпиялар қоймаларын немесе сезімтал деректермен жұмыс істеуге арналған басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../../authz#mlspark-library-authz).

</err>

1. [Кітапхананы орнатыңыз](../../install#mlspark-library-install), егер бұл әлі жасалмаса.
1. [Қол жеткізу токенін жасаңыз](../../authz#mlspark-library-authz) `Администратор` рөлімен, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

```python
   from mlplatform_client import MLPlatform

   REFRESH_TOKEN = '<значение токена доступа>'

   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   configmap = mlp.create_configmap_from_yaml(
               cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
               configmap_yaml_path='/home/user/mongodb_configmap.yaml',
               namespace='default')

   print(configmap)
```

Сәтті орындалған жағдайда жауап көрсетіледі:

```txt
data:
  database: mongodb
  database_uri: mongodb://localhost:27017
  keys: "image.public.key=771 \nrsa.public.key=42"
name: example-configmap
namespace: default      
```
</details>

## list_configmaps {params[number=1.2;position=prefix;anchor=mlspark-library-reference-configmaps-list_configmaps]}

Көрсетілген атаулар кеңістігіндегі барлық ConfigMap атауларының тізімін алу.

Тізімдегі жеке ConfigMap туралы егжей-тегжейлі ақпаратты алу үшін [get_configmap_detail](#mlspark-library-reference-configmaps-get_configmap_detail) әдісін пайдаланыңыз.

Токеннің қажетті рөлі: `Администратор` немесе `Пользователь`. [Токен рөлдері туралы толығырақ](../../authz#mlspark-library-authz).

### Әдіс аргументтері {params[number=1.2.1;position=prefix;anchor=mlspark-library-reference-configmaps-list_configmaps-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Барлық ConfigMap тізімін алу керек атаулар кеңістігінің атауы.

Аргумент болмаған жағдайда әдепкі мән пайдаланылады: `default`</p></td>
</tr>
</tbody>
</table>

### Қайтарылатын мән {params[number=1.2.2;position=prefix;anchor=mlspark-library-reference-configmaps-list_configmaps-result]}

Көрсетілген атаулар кеңістігіндегі барлық ConfigMap атауларының тізімін қамтитын `K8sObjectNamesList[str]` класының объектісі.

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.2.3;position=prefix;anchor=mlspark-library-reference-configmaps-list_configmaps-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
list_configmaps(cluster_id: str,
                namespace: str = 'default',
                **kwargs
               ) -> mlplatform_client.serializers.spark_proxy.K8sObjectNamesList[str]
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін қол жеткізу токенінің мәні Python скрипті мысалында көрсетілген.

production-ортада токендермен ашық түрде жұмыс істемеңіз. Орта айнымалыларын, құпиялар қоймаларын немесе сезімтал деректермен жұмыс істеуге арналған басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../../authz#mlspark-library-authz).

</err>

1. [Кітапхананы орнатыңыз](../../install#mlspark-library-install), егер бұл әлі жасалмаса.
1. [Қол жеткізу токенін жасаңыз](../../authz#mlspark-library-authz) `Администратор` немесе `Пользователь` рөлімен, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   REFRESH_TOKEN = '<значение токена доступа>'

   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   configmap_names = mlp.list_configmaps(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
      namespace='default')

   print(configmap_names)
   ```

   Сәтті орындалған жағдайда `default` атаулар кеңістігіндегі барлық ConfigMap атаулары шығарылады.
</details>

## get_configmap_detail {params[number=1.3;position=prefix;anchor=mlspark-library-reference-configmaps-get_configmap_detail]}

Көрсетілген атауы бар ConfigMap туралы ақпарат алу.

Токеннің қажетті рөлі: `Администратор` немесе `Пользователь`. [Токен рөлдері туралы толығырақ](../../authz#mlspark-library-authz).

### Әдіс аргументтері {params[number=1.3.1;position=prefix;anchor=mlspark-library-reference-configmaps-get_configmap_detail-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`configmap_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ConfigMap атауы.

Барлық ConfigMap атауларының тізімін [list_configmaps](#mlspark-library-reference-configmaps-list_configmaps) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ConfigMap орналасқан атаулар кеңістігінің атауы.

Аргумент болмаған жағдайда әдепкі мән пайдаланылады: `default`</p></td>
</tr>
</tbody>
</table>

### Қайтарылатын мән {params[number=1.3.2;position=prefix;anchor=mlspark-library-reference-configmaps-get_configmap_detail-result]}

Көрсетілген атауы бар ConfigMap туралы ақпараты бар `K8sConfigmap` класының объектісі.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 66.6668%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Өріс</th>
<th class="tableblock halign-left valign-top">Түрі</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`data`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`dict[str,str]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`кілт: мән` жұптары түріндегі ConfigMap деректері</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ConfigMap объектісінің атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ConfigMap орналасқан атаулар кеңістігінің атауы</p></td>
</tr>
</tbody>
</table>

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.3.3;position=prefix;anchor=mlspark-library-reference-configmaps-get_configmap_detail-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
get_configmap_detail(cluster_id: str,
                     configmap_name: str,
                     namespace: str = 'default',
                     **kwargs
                    ) -> mlplatform_client.serializers.spark_proxy.K8sConfigmap
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін қол жеткізу токенінің мәні Python скрипті мысалында көрсетілген.

production-ортада токендермен ашық түрде жұмыс істемеңіз. Орта айнымалыларын, құпиялар қоймаларын немесе сезімтал деректермен жұмыс істеуге арналған басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../../authz#mlspark-library-authz).

</err>

1. [Кітапхананы орнатыңыз](../../install#mlspark-library-install), егер бұл әлі жасалмаса.
1. [Қол жеткізу токенін жасаңыз](../../authz#mlspark-library-authz) `Администратор` немесе `Пользователь` рөлімен, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   REFRESH_TOKEN = '<значение токена доступа>'

   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   configmap_details = mlp.get_configmap_detail(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
      configmap_name='example-configmap',
      namespace='default')

   print(configmap_details)
   ```

   Сәтті орындалған жағдайда `example-configmap` атауы бар ConfigMap туралы ақпарат шығарылады.
</details>

## delete_configmap {params[number=1.4;position=prefix;anchor=mlspark-library-reference-configmaps-delete_configmap]}

Көрсетілген атауы бар ConfigMap жою.

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../../authz#mlspark-library-authz).

### Әдіс аргументтері {params[number=1.4.1;position=prefix;anchor=mlspark-library-reference-configmaps-delete_configmap-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`configmap_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ConfigMap атауы.

Барлық ConfigMap атауларының тізімін [list_configmaps](#mlspark-library-reference-configmaps-list_configmaps) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ConfigMap орналасқан атаулар кеңістігінің атауы.

Аргумент болмаған жағдайда әдепкі мән пайдаланылады: `default`</p></td>
</tr>
</tbody>
</table>

### Қайтарылатын мән {params[number=1.4.2;position=prefix;anchor=mlspark-library-reference-configmaps-delete_configmap-result]}

Қайтарылатын мән жоқ.

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.4.3;position=prefix;anchor=mlspark-library-reference-configmaps-delete_configmap-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
delete_configmap(cluster_id: str,
                 configmap_name: str,
                 namespace: str = 'default',
                 **kwargs)
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін қол жеткізу токенінің мәні Python скрипті мысалында көрсетілген.

production-ортада токендермен ашық түрде жұмыс істемеңіз. Орта айнымалыларын, құпиялар қоймаларын немесе сезімтал деректермен жұмыс істеуге арналған басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../../authz#mlspark-library-authz).

</err>

1. [Кітапхананы орнатыңыз](../../install#mlspark-library-install), егер бұл әлі жасалмаса.
1. [Қол жеткізу токенін жасаңыз](../../authz#mlspark-library-authz) `Администратор` рөлімен, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   REFRESH_TOKEN = '<значение токена доступа>'

   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   mlp.delete_configmap(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
      configmap_name='example-configmap',
      namespace='default')
   ```

   Көрсетілген атауы бар ConfigMap Managed Spark кластерінен жойылады. Мұны [list_configmaps](#mlspark-library-reference-configmaps-list_configmaps) әдісі арқылы тексеруге болады.
</details>
