# Работа с ConfigMaps {params[number=1;position=prefix;anchor=mlspark-library-reference-configmaps]}

Эти методы позволяют работать с [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) (картами конфигурации) кластера Kubernetes в сервисе Managed Containers, который обеспечивает работу кластера Managed Spark. Они используются для хранения конфигурационных данных: переменных окружения, аргументов командной строки или файлов конфигурации. Применение ConfigMap позволяет отделить настройку конфигурационных данных, зависящих от конкретной среды исполнения, от кода приложения. Это облегчает перенос ваших приложений Spark между средами исполнения кода.

<warn>



Класс ConfigMap не обеспечивает секретность и шифрование хранимых данных. Для работы с конфиденциальными данными используйте [методы работы с секретами](../secrets#mlspark-library-reference-secrets) или сторонние инструменты.

</warn>

## create_configmap_from_yaml {params[number=1.1;position=prefix;anchor=mlspark-library-reference-configmaps-create_configmap_from_yaml]}

Создать ConfigMap в указанном пространстве имен на основе предоставленного манифеста. Манифест должен быть в формате YAML.

Необходимая роль токена: `Администратор`. [Подробнее о ролях токенов](../../authz#mlspark-library-authz).

### Аргументы метода {params[number=1.1.1;position=prefix;anchor=mlspark-library-reference-configmaps-create_configmap_from_yaml-arguments]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 66.6668%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Аргумент</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cluster_id`

(обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор кластера Managed Spark.

Список кластеров Managed Spark и их идентификаторов можно получить с помощью метода [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`configmap_yaml_path`

(обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Путь к YAML-файлу с манифестом, который нужно передать кластеру Managed Spark</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(необязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя пространства имен, в котором нужно создать ConfigMap. Пространство имен должно существовать, иначе ConfigMap не будет создан.

При отсутствии аргумента используется значение по умолчанию: `default`</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.1.2;position=prefix;anchor=mlspark-library-reference-configmaps-create_configmap_from_yaml-result]}

Объект класса `K8sConfigmap` с информацией о созданном ConfigMap.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 66.6668%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Поле</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`data`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`dict[str,str]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Данные ConfigMap в виде пар `ключ: значение`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя ConfigMap</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя пространства имен, в котором создан ConfigMap</p></td>
</tr>
</tbody>
</table>

### Сигнатура метода, примеры манифестов и пример использования метода {params[number=1.1.3;position=prefix;anchor=mlspark-library-reference-configmaps-create_configmap_from_yaml-signature]}

<details>
<summary>Сигнатура метода</summary>


```python
create_configmap_from_yaml(cluster_id: str,
                           configmap_yaml_path: str,
                           namespace: str = 'default',
                           **kwargs
                          ) -> mlplatform_client.serializers.spark_proxy.K8sConfigmap
```
</details>

<details>
<summary>Пример манифеста с кодом приложения для кластера Managed Spark</summary>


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
<summary>Пример манифеста с настройками доступа к инстансу базы данных MongoDB (mongodb_configmap.yaml)</summary>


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
<summary>Пример использования метода для манифеста mongodb_configmap.yaml</summary>


<err>



Для простоты значение токена доступа указано в примере скрипта Python.

При работе в production-среде не оперируйте токенами в открытом виде. Используйте переменные среды окружения, хранилища секретов или другие инструменты для работы с чувствительными данными. [Подробнее про токены](../../authz#mlspark-library-authz).

</err>

1. [Установите библиотеку](../../install#mlspark-library-install), если это еще не сделано.
1. [Создайте токен доступа](../../authz#mlspark-library-authz) с ролью `Администратор`, если это еще не сделано.
1. Выполните скрипт Python:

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

В случае успеха отобразится ответ:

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

Получить список имен всех ConfigMap в указанном пространстве имен.

Чтобы получить детальную информацию об отдельном ConfigMap из списка, используйте метод [get_configmap_detail](#mlspark-library-reference-configmaps-get_configmap_detail).

Необходимая роль токена: `Администратор` или `Пользователь`. [Подробнее о ролях токенов](../../authz#mlspark-library-authz).

### Аргументы метода {params[number=1.2.1;position=prefix;anchor=mlspark-library-reference-configmaps-list_configmaps-arguments]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 66.6668%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Аргумент</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cluster_id`

(обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор кластера Managed Spark.

Список кластеров Managed Spark и их идентификаторов можно получить с помощью метода [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(необязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя пространства имен, для которого нужно получить список всех ConfigMap.

При отсутствии аргумента используется значение по умолчанию: `default`</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.2.2;position=prefix;anchor=mlspark-library-reference-configmaps-list_configmaps-result]}

Объект класса `K8sObjectNamesList[str]`, который содержит список имен всех ConfigMap в указанном пространстве имен.

### Сигнатура метода и пример использования {params[number=1.2.3;position=prefix;anchor=mlspark-library-reference-configmaps-list_configmaps-signature]}

<details>
<summary>Сигнатура метода</summary>


```python
list_configmaps(cluster_id: str,
                namespace: str = 'default',
                **kwargs
               ) -> mlplatform_client.serializers.spark_proxy.K8sObjectNamesList[str]
```
</details>

<details>
<summary>Пример использования метода</summary>


<err>



Для простоты значение токена доступа указано в примере скрипта Python.

При работе в production-среде не оперируйте токенами в открытом виде. Используйте переменные среды окружения, хранилища секретов или другие инструменты для работы с чувствительными данными. [Подробнее про токены](../../authz#mlspark-library-authz).

</err>

1. [Установите библиотеку](../../install#mlspark-library-install), если это еще не сделано.
1. [Создайте токен доступа](../../authz#mlspark-library-authz) с ролью `Администратор` или `Пользователь`, если это еще не сделано.
1. Выполните скрипт Python:

   ```python
   from mlplatform_client import MLPlatform

   REFRESH_TOKEN = '<значение токена доступа>'

   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   configmap_names = mlp.list_configmaps(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
      namespace='default')

   print(configmap_names)
   ```

   В случае успеха будут выведены имена всех ConfigMap в пространстве имен `default`.
</details>

## get_configmap_detail {params[number=1.3;position=prefix;anchor=mlspark-library-reference-configmaps-get_configmap_detail]}

Получить информацию о ConfigMap с указанным именем.

Необходимая роль токена: `Администратор` или `Пользователь`. [Подробнее о ролях токенов](../../authz#mlspark-library-authz).

### Аргументы метода {params[number=1.3.1;position=prefix;anchor=mlspark-library-reference-configmaps-get_configmap_detail-arguments]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 66.6668%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Аргумент</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cluster_id`

(обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор кластера Managed Spark.

Список кластеров Managed Spark и их идентификаторов можно получить с помощью метода [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`configmap_name`

(обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя ConfigMap.

Список имен всех ConfigMap можно получить с помощью метода [list_configmaps](#mlspark-library-reference-configmaps-list_configmaps)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(необязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя пространства имен, в котором находится ConfigMap.

При отсутствии аргумента используется значение по умолчанию: `default`</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.3.2;position=prefix;anchor=mlspark-library-reference-configmaps-get_configmap_detail-result]}

Объект класса `K8sConfigmap` с информацией о ConfigMap с указанным именем.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 66.6668%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Поле</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`data`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`dict[str,str]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Данные ConfigMap в виде пар `ключ: значение`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя объекта ConfigMap</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя пространства имен, в котором находится ConfigMap</p></td>
</tr>
</tbody>
</table>

### Сигнатура метода и пример использования {params[number=1.3.3;position=prefix;anchor=mlspark-library-reference-configmaps-get_configmap_detail-signature]}

<details>
<summary>Сигнатура метода</summary>


```python
get_configmap_detail(cluster_id: str,
                     configmap_name: str,
                     namespace: str = 'default',
                     **kwargs
                    ) -> mlplatform_client.serializers.spark_proxy.K8sConfigmap
```
</details>

<details>
<summary>Пример использования метода</summary>


<err>



Для простоты значение токена доступа указано в примере скрипта Python.

При работе в production-среде не оперируйте токенами в открытом виде. Используйте переменные среды окружения, хранилища секретов или другие инструменты для работы с чувствительными данными. [Подробнее про токены](../../authz#mlspark-library-authz).

</err>

1. [Установите библиотеку](../../install#mlspark-library-install), если это еще не сделано.
1. [Создайте токен доступа](../../authz#mlspark-library-authz) с ролью `Администратор` или `Пользователь`, если это еще не сделано.
1. Выполните скрипт Python:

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

   В случае успеха будет выведена информация о ConfigMap с именем `example-configmap`.
</details>

## delete_configmap {params[number=1.4;position=prefix;anchor=mlspark-library-reference-configmaps-delete_configmap]}

Удалить ConfigMap с указанным именем.

Необходимая роль токена: `Администратор`. [Подробнее о ролях токенов](../../authz#mlspark-library-authz).

### Аргументы метода {params[number=1.4.1;position=prefix;anchor=mlspark-library-reference-configmaps-delete_configmap-arguments]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 66.6668%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Аргумент</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cluster_id`

(обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор кластера Managed Spark.

Список кластеров Managed Spark и их идентификаторов можно получить с помощью метода [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`configmap_name`

(обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя ConfigMap.

Список имен всех ConfigMap можно получить с помощью метода [list_configmaps](#mlspark-library-reference-configmaps-list_configmaps)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(необязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя пространства имен, в котором находится ConfigMap.

При отсутствии аргумента используется значение по умолчанию: `default`</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.4.2;position=prefix;anchor=mlspark-library-reference-configmaps-delete_configmap-result]}

Возвращаемого значения нет.

### Сигнатура метода и пример использования {params[number=1.4.3;position=prefix;anchor=mlspark-library-reference-configmaps-delete_configmap-signature]}

<details>
<summary>Сигнатура метода</summary>


```python
delete_configmap(cluster_id: str,
                 configmap_name: str,
                 namespace: str = 'default',
                 **kwargs)
```
</details>

<details>
<summary>Пример использования метода</summary>


<err>



Для простоты значение токена доступа указано в примере скрипта Python.

При работе в production-среде не оперируйте токенами в открытом виде. Используйте переменные среды окружения, хранилища секретов или другие инструменты для работы с чувствительными данными. [Подробнее про токены](../../authz#mlspark-library-authz).

</err>

1. [Установите библиотеку](../../install#mlspark-library-install), если это еще не сделано.
1. [Создайте токен доступа](../../authz#mlspark-library-authz) с ролью `Администратор`, если это еще не сделано.
1. Выполните скрипт Python:

   ```python
   from mlplatform_client import MLPlatform
   
   REFRESH_TOKEN = '<значение токена доступа>'
   
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   mlp.delete_configmap(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
      configmap_name='example-configmap',
      namespace='default')
   ```

   ConfigMap с указанным именем будет удален из кластера Managed Spark. Это можно проверить с помощью метода [list_configmaps](#mlspark-library-reference-configmaps-list_configmaps).
</details>
