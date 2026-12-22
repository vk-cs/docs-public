# Работа с секретами {params[number=1;position=prefix;anchor=mlspark-library-reference-secrets]}

Эти методы позволяют работать с секретами кластера Kubernetes в сервисе Managed Containers, который обеспечивает работу кластера Managed Spark. [Секреты Kubernetes](https://kubernetes.io/docs/concepts/configuration/secret/) позволяют организовать безопасное хранение и использование чувствительных данных, которые могут понадобиться во время выполнения задания Spark.

## create_secret_from_yaml {params[number=1.1;position=prefix;anchor=mlspark-library-reference-secrets-create_secret_from_yaml]}

Создать секрет в указанном пространстве имен на основе предоставленного манифеста. Манифест должен быть в формате YAML.

Необходимая роль токена: `Администратор`. [Подробнее о ролях токенов](../../authz#mlspark-library-authz).

### Аргументы метода {params[number=1.1.1;position=prefix;anchor=mlspark-library-reference-secrets-create_secret_from_yaml-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор кластера Managed Spark, в котором нужно создать секрет. Список кластеров Managed Spark и их идентификаторов можно получить с помощью метода [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`secret_yaml_path`

(обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Путь к YAML-файлу с манифестом</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(необязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя пространства имен, в котором нужно создать секрет. Это пространство имен должно существовать, иначе секрет не будет создан.

Если опустить этот аргумент при вызове метода, то будет использовано значение по умолчанию: `default`</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.1.2;position=prefix;anchor=mlspark-library-reference-secrets-create_secret_from_yaml-result]}

Объект класса `K8sSecret` с информацией о созданном секрете.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя секрета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип секрета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя пространства имен, в котором находится секрет</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`data`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`dict[str,str]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Данные секрета в виде пар `ключ: значение`. Для безопасности данные не выводятся в открытом виде</p></td>
</tr>
</tbody>
</table>

### Сигнатура метода и пример использования {params[number=1.1.3;position=prefix;anchor=mlspark-library-reference-secrets-create_secret_from_yaml-signature]}

<details>
<summary>Сигнатура метода</summary>


```python
create_secret_from_yaml(cluster_id: str,
                        secret_yaml_path: str,
                        namespace: str = 'default',
                        **kwargs
                       ) -> mlplatform_client.serializers.spark_proxy.K8sSecret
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
   secret = mlp.create_secret_from_yaml(
               cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
               secret_yaml_path='/home/user/sample-secret.yaml',
               namespace='default')
   
   print(secret)
   ```
</details>

## list_secrets {params[number=1.2;position=prefix;anchor=mlspark-library-reference-secrets-list_secrets]}

Получить список имен секретов в указанном пространстве имен.

Чтобы получить детальную информацию об отдельном секрете из списка, используйте метод [get_secret_detail](#mlspark-library-reference-secrets-get_secret_detail).

Необходимая роль токена: `Администратор` или `Пользователь`. [Подробнее о ролях токенов](../../authz#mlspark-library-authz).

### Аргументы метода {params[number=1.2.1;position=prefix;anchor=mlspark-library-reference-secrets-list_secrets-arguments]}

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

(необязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор кластера Managed Spark, для которого нужно получить список секретов.

Список кластеров Managed Spark и их идентификаторов можно получить с помощью метода [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(необязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя пространства имен, из которого нужно получить список секретов.

Если опустить этот аргумент при вызове метода, то будет использовано значение по умолчанию: `default`</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.2.2;position=prefix;anchor=mlspark-library-reference-secrets-list_secrets-result]}

Объект класса `K8sObjectNamesList`, который содержит в себе список имен секретов.

### Сигнатура метода и пример использования {params[number=1.2.3;position=prefix;anchor=mlspark-library-reference-secrets-list_secrets-signature]}

<details>
<summary>Сигнатура метода</summary>


```python
list_secrets(cluster_id: str,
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
   secrets = mlp.list_secrets(
                cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
                namespace='default')

   print(secrets)
   ```

   В случае успеха будут выведен список секретов в пространстве имен `default`.
</details>

## get_secret_detail {params[number=1.3;position=prefix;anchor=mlspark-library-reference-secrets-get_secret_detail]}

Получить подробную информацию о [секрете Kubernetes](https://kubernetes.io/docs/concepts/configuration/secret/) по его имени.

Необходимая роль токена: `Администратор` или `Пользователь`. [Подробнее о ролях токенов](../../authz#mlspark-library-authz).

### Аргументы метода {params[number=1.3.1;position=prefix;anchor=mlspark-library-reference-secrets-get_secret_detail-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор кластера Managed Spark, для которого нужно получить информацию о секрете.

Список кластеров Managed Spark и их идентификаторов можно получить с помощью метода [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`secret_name`

(обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя секрета, информацию о котором нужно получить.

Список имен секретов можно получить с помощью метода [list_secrets](#mlspark-library-reference-secrets-list_secrets)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(необязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя пространства имен, в котором находится секрет.

Если опустить этот аргумент при вызове метода, то будет использовано значение по умолчанию: `default`</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.3.2;position=prefix;anchor=mlspark-library-reference-secrets-get_secret_detail-result]}

Объект класса `K8sSecret` с информацией о секрете.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя секрета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип секрета</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя пространства имен, в котором находится секрет</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`data`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`dict[str,str]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Данные секрета в виде пар `ключ: значение`.

Для безопасности данные не выводятся в открытом виде</p></td>
</tr>
</tbody>
</table>

### Сигнатура метода и пример использования {params[number=1.3.3;position=prefix;anchor=mlspark-library-reference-secrets-get_secret_detail-signature]}

<details>
<summary>Сигнатура метода</summary>


```python
get_secret_detail(cluster_id: str,
                  secret_name: str,
                  namespace: str = 'default',
                  **kwargs
                 ) -> mlplatform_client.serializers.spark_proxy.K8sSecret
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
   secret_details = mlp.get_secret_detail(
                        cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
                        secret_name='sample-secret',
                        namespace='default')

   print(secret_details)
   ```

   В случае успеха будет выведена информация о секрете `sample-secret`.
</details>

## delete_secret {params[number=1.4;position=prefix;anchor=mlspark-library-reference-secrets-delete_secret]}

Удалить секрет по его имени.

Необходимая роль токена: `Администратор`. [Подробнее о ролях токенов](../../authz#mlspark-library-authz).

### Аргументы метода {params[number=1.4.1;position=prefix;anchor=mlspark-library-reference-secrets-delete_secret-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор кластера Managed Spark, для которого нужно получить информацию о секрете.

Список кластеров Managed Spark и их идентификаторов можно получить с помощью метода [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`secret_name`

(обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя секрета, который нужно удалить.

Список имен секретов можно получить с помощью метода [list_secrets](#mlspark-library-reference-secrets-list_secrets)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(необязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя пространства имен, в котором находится секрет.

Если опустить этот аргумент при вызове метода, то будет использовано значение по умолчанию: `default`</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.4.2;position=prefix;anchor=mlspark-library-reference-secrets-delete_secret-result]}

Возвращаемого значения нет.

### Сигнатура метода и пример использования {params[number=1.4.3;position=prefix;anchor=mlspark-library-reference-secrets-delete_secret-signature]}

<details>
<summary>Сигнатура метода</summary>


```python
delete_secret(cluster_id: str,
              secret_name: str,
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
   mlp.delete_secret(
        cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
        secret_name='sample-secret',
        namespace='default')
   ```

   Секрет будет удален из кластера Managed Spark. Это можно проверить с помощью метода [list_secrets](#mlspark-library-reference-secrets-list_secrets).
</details>
