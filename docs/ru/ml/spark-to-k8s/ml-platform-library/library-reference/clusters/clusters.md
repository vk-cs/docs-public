# Работа с кластерами Managed Spark {params[number=1;position=prefix;anchor=mlspark-library-reference-clusters]}

Эти методы позволяют управлять доступными в проекте кластерами Managed Spark.

## get_clusters {params[number=1.1;position=prefix;anchor=mlspark-library-reference-clusters-get_clusters]}

Получить список всех доступных кластеров Managed Spark.

Необходимая роль токена: `Администратор` или `Пользователь`. [Подробнее о ролях токенов](../../authz#mlspark-library-authz).

### Аргументы метода {params[number=1.1.1;position=prefix;anchor=mlspark-library-reference-clusters-get_clusters-arguments]}

Аргументов нет.

### Возвращаемое значение {params[number=1.1.2;position=prefix;anchor=mlspark-library-reference-clusters-get_clusters-result]}

Список объектов класса `K8sClusterInfo` с информацией о доступных кластерах Managed Spark.


<details>
<summary>Описание полей объектов типа K8sClusterInfo</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальный идентификатор кластера Managed Spark</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальное имя кластера Managed Spark</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`k8s_id`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор кластера Kubernetes, привязанного к кластеру Managed Spark. Можно найти в личном кабинете в разделе  **Кластеры Kubernetes → Кластеры Kubernetes**.

`None`, если кластер не привязан (например, в первые секунды после запроса создания кластера)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Статус кластера Managed Spark. Принимаемые значения:

- `CREATING` — создание кластера;
- `CREATING_REGISTRY` — подготовка кластера;
- `INSTALL_SPARK_OPERATOR` — подготовка кластера;
- `PROVISIONING` — подготовка кластера;
- `RECONCILING` — подготовка кластера;
- `CREATE_FAILED` — создание кластера завершилось с ошибкой;
- `ERROR` — ошибка;
- `STARTING` — запуск кластера;
- `RUNNING` —  кластер запущен;
- `FREEZING` — остановка кластера;
- `SHUTOFF` — кластер остановлен;
- `DELETING` — удаление кластера</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status_reason`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Информация о причине перехода кластера Managed Spark в текущий статус, например, описание ошибки в случае, если `status == CREATE_FAILED`.

`None` при отсутствии ошибок на протяжении всей работы кластера</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3_bucket_name`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя [бакета](/ru/storage/s3/concepts/about#s3-concepts-about-bucket), привязанного к кластеру Managed Spark. Можно найти в личном кабинете в разделе  **Объектное хранилище → Бакеты**.

`None`, если бакет для кластера еще не создан</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry_id`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор инстанса DockerRegistry, привязанного к кластеру Managed Spark. Можно найти в личном кабинете в разделе  **ML Platform → Инстансы**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`history_server_url`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">URL сервера Spark History Server.

`None`, если сервер еще не создан</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`inactive_min`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в минутах с момента окончания последней активной задачи</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suspend_after_inactive_min`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в минутах, по истечении которого кластер переходит в спящий режим, если не используется.

`None`, если предельное время бездействия кластера не установлено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete_after_inactive_min`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в минутах, по истечении которого кластер удаляется, если он не используется.

`None`, если предельное время бездействия кластера не установлено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VmDetailInfo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Подробная информация о ВМ, привязанной к инстансу DockerRegistry кластера Managed Spark.

`None`, если инстанс DockerRegistry еще не создан</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Описание полей объектов типа VmDetailInfo</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Зона доступности ВМ. Принимаемые значения: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Список подключенных к ВМ дисков</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Описание полей объектов типа MLPlatformVolumeIn</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`size`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume_type`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`imageRef`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ссылка на образ диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Зона доступности ВМ. Принимаемые значения: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cinder_id`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор подключенного диска. Можно найти в личном кабинете в разделе **Облачные вычисления → Диски**.

`None`, если диск еще не создан</p></td>
</tr>
</tbody>
</table>
</details>


### Сигнатура метода и пример использования {params[number=1.1.3;position=prefix;anchor=mlspark-library-reference-clusters-get_clusters-sinature]}

<details>
<summary>Сигнатура метода</summary>


```python
get_clusters(**kwargs
            ) -> List[mlplatform_client.serializers.spark_proxy.K8sClusterInfo]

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
      clusters = mlp.get_clusters()

      print(clusters)
   ```
</details>

## get_cluster_info {params[number=1.2;position=prefix;anchor=mlspark-library-reference-clusters-get_cluster_info]}

Получить подробную информацию о кластере Managed Spark по его идентификатору.

Необходимая роль токена: `Администратор` или `Пользователь`. [Подробнее о ролях токенов](../../authz#mlspark-library-authz).

### Аргументы метода {params[number=1.2.1;position=prefix;anchor=mlspark-library-reference-clusters-get_cluster_info-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор кластера Managed Spark

Список кластеров Managed Spark и их идентификаторов можно получить с помощью метода [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters)</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.2.2;position=prefix;anchor=mlspark-library-reference-clusters-get_cluster_info-result]}

Объект класса `K8sClusterInfo` с информацией о кластере.


<details>
<summary>Описание полей объектов типа K8sClusterInfo</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальный идентификатор кластера Managed Spark</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальное имя кластера Managed Spark</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`k8s_id`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор кластера Kubernetes, привязанного к кластеру Managed Spark. Можно найти в личном кабинете в разделе  **Кластеры Kubernetes → Кластеры Kubernetes**.

`None`, если кластер не привязан (например, в первые секунды после запроса создания кластера)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Статус кластера Managed Spark. Принимаемые значения:

- `CREATING` — создание кластера;
- `CREATING_REGISTRY` — подготовка кластера;
- `INSTALL_SPARK_OPERATOR` — подготовка кластера;
- `PROVISIONING` — подготовка кластера;
- `RECONCILING` — подготовка кластера;
- `CREATE_FAILED` — создание кластера завершилось с ошибкой;
- `ERROR` — ошибка;
- `STARTING` — запуск кластера;
- `RUNNING` —  кластер запущен;
- `FREEZING` — остановка кластера;
- `SHUTOFF` — кластер остановлен;
- `DELETING` — удаление кластера</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status_reason`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Информация о причине перехода кластера Managed Spark в текущий статус, например, описание ошибки в случае, если `status == CREATE_FAILED`.

`None` при отсутствии ошибок на протяжении всей работы кластера</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3_bucket_name`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя [бакета](/ru/storage/s3/concepts/about#s3-concepts-about-bucket), привязанного к кластеру Managed Spark. Можно найти в личном кабинете в разделе  **Объектное хранилище → Бакеты**.

`None`, если бакет для кластера еще не создан</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry_id`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор инстанса DockerRegistry, привязанного к кластеру Managed Spark. Можно найти в личном кабинете в разделе  **ML Platform → Инстансы**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`history_server_url`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">URL сервера Spark History Server.

`None`, если сервер еще не создан</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`inactive_min`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в минутах с момента окончания последней активной задачи</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suspend_after_inactive_min`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в минутах, по истечении которого кластер переходит в спящий режим, если не используется.

`None`, если предельное время бездействия кластера не установлено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete_after_inactive_min`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в минутах, по истечении которого кластер удаляется, если он не используется.

`None`, если предельное время бездействия кластера не установлено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VmDetailInfo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Подробная информация о ВМ, привязанной к инстансу DockerRegistry кластера Managed Spark.

`None`, если инстанс DockerRegistry еще не создан</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Описание полей объектов типа VmDetailInfo</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Зона доступности ВМ. Принимаемые значения: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Список подключенных к ВМ дисков</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Описание полей объектов типа MLPlatformVolumeIn</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`size`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume_type`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`imageRef`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ссылка на образ диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Зона доступности ВМ. Принимаемые значения: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cinder_id`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор подключенного диска. Можно найти в личном кабинете в разделе **Облачные вычисления → Диски**.

`None`, если диск еще не создан</p></td>
</tr>
</tbody>
</table>
</details>


### Сигнатура метода и пример использования {params[number=1.2.3;position=prefix;anchor=mlspark-library-reference-clusters-get_cluster_info-signature]}

<details>
<summary>Сигнатура метода</summary>


```python
get_cluster_info(cluster_id: str,
                 **kwargs
                ) -> mlplatform_client.serializers.spark_proxy.K8sClusterInfo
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
   cluster_info = mlp.get_cluster_info(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX')

   print(cluster_info)
   ```

   В случае успеха будет выведена информация о кластере.
</details>

## set_cluster_delete_time {params[number=1.3;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_delete_time]}

Установить время бездействия кластера, по истечении которого кластер будет автоматически удален.

Необходимая роль токена: `Администратор`. [Подробнее о ролях токенов](../../authz#mlspark-library-authz).

### Аргументы метода {params[number=1.3.1;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_delete_time-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`minutes`

(обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Предельное время бездействия кластера в минутах</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.3.2;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_delete_time-result]}

Объект класса `K8sClusterInfo`. В случае успеха поле `delete_after_inactive_min` объекта будет содержать заданное предельное время бездействия кластера.


<details>
<summary>Описание полей объектов типа K8sClusterInfo</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальный идентификатор кластера Managed Spark</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальное имя кластера Managed Spark</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`k8s_id`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор кластера Kubernetes, привязанного к кластеру Managed Spark. Можно найти в личном кабинете в разделе  **Кластеры Kubernetes → Кластеры Kubernetes**.

`None`, если кластер не привязан (например, в первые секунды после запроса создания кластера)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Статус кластера Managed Spark. Принимаемые значения:

- `CREATING` — создание кластера;
- `CREATING_REGISTRY` — подготовка кластера;
- `INSTALL_SPARK_OPERATOR` — подготовка кластера;
- `PROVISIONING` — подготовка кластера;
- `RECONCILING` — подготовка кластера;
- `CREATE_FAILED` — создание кластера завершилось с ошибкой;
- `ERROR` — ошибка;
- `STARTING` — запуск кластера;
- `RUNNING` —  кластер запущен;
- `FREEZING` — остановка кластера;
- `SHUTOFF` — кластер остановлен;
- `DELETING` — удаление кластера</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status_reason`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Информация о причине перехода кластера Managed Spark в текущий статус, например, описание ошибки в случае, если `status == CREATE_FAILED`.

`None` при отсутствии ошибок на протяжении всей работы кластера</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3_bucket_name`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя [бакета](/ru/storage/s3/concepts/about#s3-concepts-about-bucket), привязанного к кластеру Managed Spark. Можно найти в личном кабинете в разделе  **Объектное хранилище → Бакеты**.

`None`, если бакет для кластера еще не создан</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry_id`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор инстанса DockerRegistry, привязанного к кластеру Managed Spark. Можно найти в личном кабинете в разделе  **ML Platform → Инстансы**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`history_server_url`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">URL сервера Spark History Server.

`None`, если сервер еще не создан</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`inactive_min`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в минутах с момента окончания последней активной задачи</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suspend_after_inactive_min`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в минутах, по истечении которого кластер переходит в спящий режим, если не используется.

`None`, если предельное время бездействия кластера не установлено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete_after_inactive_min`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в минутах, по истечении которого кластер удаляется, если он не используется.

`None`, если предельное время бездействия кластера не установлено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VmDetailInfo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Подробная информация о ВМ, привязанной к инстансу DockerRegistry кластера Managed Spark.

`None`, если инстанс DockerRegistry еще не создан</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Описание полей объектов типа VmDetailInfo</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Зона доступности ВМ. Принимаемые значения: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Список подключенных к ВМ дисков</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Описание полей объектов типа MLPlatformVolumeIn</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`size`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume_type`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`imageRef`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ссылка на образ диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Зона доступности ВМ. Принимаемые значения: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cinder_id`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор подключенного диска. Можно найти в личном кабинете в разделе **Облачные вычисления → Диски**.

`None`, если диск еще не создан</p></td>
</tr>
</tbody>
</table>
</details>


### Сигнатура метода и пример использования {params[number=1.3.3;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_delete_time-signature]}

<details>
<summary>Сигнатура метода</summary>


```python
set_cluster_delete_time(cluster_id: str,
                        minutes: int,
                        **kwargs
                       ) -> mlplatform_client.serializers.spark_proxy.K8sClusterInfo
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
   cluster = mlp.set_cluster_delete_time(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
      minutes=1440)

   print(cluster.delete_after_inactive_min)
   ```
   В случае успеха будет выведено число `1440`.
</details>

## remove_cluster_delete_time {params[number=1.4;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_delete_time]}

Удалить предельное время бездействия кластера, по истечении которого кластер будет автоматически удален.

Необходимая роль токена: `Администратор`. [Подробнее о ролях токенов](../../authz#mlspark-library-authz).

### Аргументы метода {params[number=1.4.1;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_delete_time-arguments]}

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
</tbody>
</table>

### Возвращаемое значение {params[number=1.4.2;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_delete_time-result]}

Объект класса `K8sClusterInfo`. В случае успеха поле `delete_after_inactive_min` объекта будет содержать значение `None`.


<details>
<summary>Описание полей объектов типа K8sClusterInfo</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальный идентификатор кластера Managed Spark</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальное имя кластера Managed Spark</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`k8s_id`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор кластера Kubernetes, привязанного к кластеру Managed Spark. Можно найти в личном кабинете в разделе  **Кластеры Kubernetes → Кластеры Kubernetes**.

`None`, если кластер не привязан (например, в первые секунды после запроса создания кластера)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Статус кластера Managed Spark. Принимаемые значения:

- `CREATING` — создание кластера;
- `CREATING_REGISTRY` — подготовка кластера;
- `INSTALL_SPARK_OPERATOR` — подготовка кластера;
- `PROVISIONING` — подготовка кластера;
- `RECONCILING` — подготовка кластера;
- `CREATE_FAILED` — создание кластера завершилось с ошибкой;
- `ERROR` — ошибка;
- `STARTING` — запуск кластера;
- `RUNNING` —  кластер запущен;
- `FREEZING` — остановка кластера;
- `SHUTOFF` — кластер остановлен;
- `DELETING` — удаление кластера</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status_reason`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Информация о причине перехода кластера Managed Spark в текущий статус, например, описание ошибки в случае, если `status == CREATE_FAILED`.

`None` при отсутствии ошибок на протяжении всей работы кластера</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3_bucket_name`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя [бакета](/ru/storage/s3/concepts/about#s3-concepts-about-bucket), привязанного к кластеру Managed Spark. Можно найти в личном кабинете в разделе  **Объектное хранилище → Бакеты**.

`None`, если бакет для кластера еще не создан</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry_id`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор инстанса DockerRegistry, привязанного к кластеру Managed Spark. Можно найти в личном кабинете в разделе  **ML Platform → Инстансы**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`history_server_url`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">URL сервера Spark History Server.

`None`, если сервер еще не создан</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`inactive_min`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в минутах с момента окончания последней активной задачи</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suspend_after_inactive_min`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в минутах, по истечении которого кластер переходит в спящий режим, если не используется.

`None`, если предельное время бездействия кластера не установлено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete_after_inactive_min`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в минутах, по истечении которого кластер удаляется, если он не используется.

`None`, если предельное время бездействия кластера не установлено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VmDetailInfo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Подробная информация о ВМ, привязанной к инстансу DockerRegistry кластера Managed Spark.

`None`, если инстанс DockerRegistry еще не создан</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Описание полей объектов типа VmDetailInfo</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Зона доступности ВМ. Принимаемые значения: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Список подключенных к ВМ дисков</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Описание полей объектов типа MLPlatformVolumeIn</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`size`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume_type`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`imageRef`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ссылка на образ диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Зона доступности ВМ. Принимаемые значения: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cinder_id`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор подключенного диска. Можно найти в личном кабинете в разделе **Облачные вычисления → Диски**.

`None`, если диск еще не создан</p></td>
</tr>
</tbody>
</table>
</details>


### Сигнатура метода и пример использования {params[number=1.4.3;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_delete_time-signature]}

<details>
<summary>Сигнатура метода</summary>


```python
remove_cluster_delete_time(cluster_id: str,
                           **kwargs
                          ) -> mlplatform_client.serializers.spark_proxy.K8sClusterInfo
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
   cluster = mlp.remove_cluster_delete_time(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX')
   
   print(cluster.delete_after_inactive_min)
   ```

   В случае успеха будет выведено значение `None`.
</details>

## set_cluster_suspend_time {params[number=1.5;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_suspend_time]}

Установить время бездействия кластера, по истечении которого кластер будет автоматически остановлен.

Необходимая роль токена: `Администратор`. [Подробнее о ролях токенов](../../authz#mlspark-library-authz).

### Аргументы метода {params[number=1.5.1;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_suspend_time-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`minutes`

(обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Предельное время бездействия кластера в минутах</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.5.2;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_suspend_time-result]}

Объект класса `K8sClusterInfo`. В случае успеха поле `suspend_after_inactive_min` объекта будет содержать заданное предельное время бездействия кластера.


<details>
<summary>Описание полей объектов типа K8sClusterInfo</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальный идентификатор кластера Managed Spark</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальное имя кластера Managed Spark</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`k8s_id`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор кластера Kubernetes, привязанного к кластеру Managed Spark. Можно найти в личном кабинете в разделе  **Кластеры Kubernetes → Кластеры Kubernetes**.

`None`, если кластер не привязан (например, в первые секунды после запроса создания кластера)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Статус кластера Managed Spark. Принимаемые значения:

- `CREATING` — создание кластера;
- `CREATING_REGISTRY` — подготовка кластера;
- `INSTALL_SPARK_OPERATOR` — подготовка кластера;
- `PROVISIONING` — подготовка кластера;
- `RECONCILING` — подготовка кластера;
- `CREATE_FAILED` — создание кластера завершилось с ошибкой;
- `ERROR` — ошибка;
- `STARTING` — запуск кластера;
- `RUNNING` —  кластер запущен;
- `FREEZING` — остановка кластера;
- `SHUTOFF` — кластер остановлен;
- `DELETING` — удаление кластера</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status_reason`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Информация о причине перехода кластера Managed Spark в текущий статус, например, описание ошибки в случае, если `status == CREATE_FAILED`.

`None` при отсутствии ошибок на протяжении всей работы кластера</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3_bucket_name`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя [бакета](/ru/storage/s3/concepts/about#s3-concepts-about-bucket), привязанного к кластеру Managed Spark. Можно найти в личном кабинете в разделе  **Объектное хранилище → Бакеты**.

`None`, если бакет для кластера еще не создан</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry_id`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор инстанса DockerRegistry, привязанного к кластеру Managed Spark. Можно найти в личном кабинете в разделе  **ML Platform → Инстансы**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`history_server_url`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">URL сервера Spark History Server.

`None`, если сервер еще не создан</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`inactive_min`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в минутах с момента окончания последней активной задачи</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suspend_after_inactive_min`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в минутах, по истечении которого кластер переходит в спящий режим, если не используется.

`None`, если предельное время бездействия кластера не установлено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete_after_inactive_min`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в минутах, по истечении которого кластер удаляется, если он не используется.

`None`, если предельное время бездействия кластера не установлено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VmDetailInfo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Подробная информация о ВМ, привязанной к инстансу DockerRegistry кластера Managed Spark.

`None`, если инстанс DockerRegistry еще не создан</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Описание полей объектов типа VmDetailInfo</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Зона доступности ВМ. Принимаемые значения: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Список подключенных к ВМ дисков</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Описание полей объектов типа MLPlatformVolumeIn</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`size`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume_type`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`imageRef`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ссылка на образ диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Зона доступности ВМ. Принимаемые значения: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cinder_id`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор подключенного диска. Можно найти в личном кабинете в разделе **Облачные вычисления → Диски**.

`None`, если диск еще не создан</p></td>
</tr>
</tbody>
</table>
</details>


### Сигнатура метода и пример использования {params[number=1.5.3;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_suspend_time-signature]}

<details>
<summary>Сигнатура метода</summary>


```python
set_cluster_suspend_time(cluster_id: str,
                         minutes: int,
                         **kwargs
                        ) -> mlplatform_client.serializers.spark_proxy.K8sClusterInfo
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
   cluster = mlp.set_cluster_suspend_time(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
      minutes=120)
   
   print(cluster.suspend_after_inactive_min)
   ```

   В случае успеха будет выведено число `120`.
</details>

## remove_cluster_suspend_time {params[number=1.6;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_suspend_time]}

Удалить предельное время бездействия кластера, по истечении которого кластер будет автоматически остановлен.

Необходимая роль токена: `Администратор`. [Подробнее о ролях токенов](../../authz#mlspark-library-authz).

### Аргументы метода {params[number=1.6.1;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_suspend_time-arguments]}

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
</tbody>
</table>

### Возвращаемое значение {params[number=1.6.2;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_suspend_time-result]}

Объект класса `K8sClusterInfo`. В случае успеха поле `suspend_after_inactive_min` объекта будет содержать значение `None`.


<details>
<summary>Описание полей объектов типа K8sClusterInfo</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальный идентификатор кластера Managed Spark</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уникальное имя кластера Managed Spark</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`k8s_id`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор кластера Kubernetes, привязанного к кластеру Managed Spark. Можно найти в личном кабинете в разделе  **Кластеры Kubernetes → Кластеры Kubernetes**.

`None`, если кластер не привязан (например, в первые секунды после запроса создания кластера)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Статус кластера Managed Spark. Принимаемые значения:

- `CREATING` — создание кластера;
- `CREATING_REGISTRY` — подготовка кластера;
- `INSTALL_SPARK_OPERATOR` — подготовка кластера;
- `PROVISIONING` — подготовка кластера;
- `RECONCILING` — подготовка кластера;
- `CREATE_FAILED` — создание кластера завершилось с ошибкой;
- `ERROR` — ошибка;
- `STARTING` — запуск кластера;
- `RUNNING` —  кластер запущен;
- `FREEZING` — остановка кластера;
- `SHUTOFF` — кластер остановлен;
- `DELETING` — удаление кластера</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status_reason`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Информация о причине перехода кластера Managed Spark в текущий статус, например, описание ошибки в случае, если `status == CREATE_FAILED`.

`None` при отсутствии ошибок на протяжении всей работы кластера</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3_bucket_name`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Имя [бакета](/ru/storage/s3/concepts/about#s3-concepts-about-bucket), привязанного к кластеру Managed Spark. Можно найти в личном кабинете в разделе  **Объектное хранилище → Бакеты**.

`None`, если бакет для кластера еще не создан</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry_id`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор инстанса DockerRegistry, привязанного к кластеру Managed Spark. Можно найти в личном кабинете в разделе  **ML Platform → Инстансы**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`history_server_url`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">URL сервера Spark History Server.

`None`, если сервер еще не создан</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`inactive_min`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в минутах с момента окончания последней активной задачи</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suspend_after_inactive_min`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в минутах, по истечении которого кластер переходит в спящий режим, если не используется.

`None`, если предельное время бездействия кластера не установлено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete_after_inactive_min`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в минутах, по истечении которого кластер удаляется, если он не используется.

`None`, если предельное время бездействия кластера не установлено</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VmDetailInfo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Подробная информация о ВМ, привязанной к инстансу DockerRegistry кластера Managed Spark.

`None`, если инстанс DockerRegistry еще не создан</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Описание полей объектов типа VmDetailInfo</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Зона доступности ВМ. Принимаемые значения: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Список подключенных к ВМ дисков</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Описание полей объектов типа MLPlatformVolumeIn</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`size`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Размер диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume_type`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`imageRef`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ссылка на образ диска</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(обязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Зона доступности ВМ. Принимаемые значения: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cinder_id`

(необязательное)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Идентификатор подключенного диска. Можно найти в личном кабинете в разделе **Облачные вычисления → Диски**.

`None`, если диск еще не создан</p></td>
</tr>
</tbody>
</table>
</details>


### Сигнатура метода и пример использования {params[number=1.6.3;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_suspend_time-signature]}

<details>
<summary>Сигнатура метода</summary>


```python
remove_cluster_suspend_time(cluster_id: str,
                            **kwargs
                           ) -> mlplatform_client.serializers.spark_proxy.K8sClusterInfo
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
   cluster = mlp.remove_cluster_suspend_time(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX')
   
   print(cluster.suspend_after_inactive_min)
   ```

   В случае успеха будет выведено значение `None`.
</details>

## stop {params[number=1.7;position=prefix;anchor=mlspark-library-reference-clusters-stop]}

Завершить все текущие подключения к кластеру.

Необходимая роль токена: `Администратор`. [Подробнее о ролях токенов](../../authz#mlspark-library-authz).

<info>



При выполнении данного метода кластер не останавливается.

</info>

### Аргументы метода {params[number=1.7.1;position=prefix;anchor=mlspark-library-reference-clusters-stop-arguments]}

Аргументов нет.

### Возвращаемое значение {params[number=1.7.2;position=prefix;anchor=mlspark-library-reference-clusters-stop-result]}

Возвращаемого значения нет.

### Сигнатура метода и пример использования {params[number=1.7.3;position=prefix;anchor=mlspark-library-reference-clusters-stop-signature]}

<details>
<summary>Сигнатура метода</summary>


```python
stop() 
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
   mlp.stop()
   ```
</details>

## wake_up_cluster {params[number=1.8;position=prefix;anchor=mlspark-library-reference-clusters-wake_up_cluster]}

Активировать кластер.

Необходимая роль токена: `Администратор`. [Подробнее о ролях токенов](../../authz#mlspark-library-authz).

<warn>



Активировать можно только остановленный кластер.

</warn>

### Аргументы метода {params[number=1.8.1;position=prefix;anchor=mlspark-library-reference-clusters-wake_up_cluster-arguments]}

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
</tbody>
</table>

### Возвращаемое значение {params[number=1.8.2;position=prefix;anchor=mlspark-library-reference-clusters-wake_up_cluster-result]}

Возвращаемого значения нет.

### Сигнатура метода и пример использования {params[number=1.8.3;position=prefix;anchor=mlspark-library-reference-clusters-wake_up_cluster-signature]}

<details>
<summary>Сигнатура метода</summary>


```python
wake_up_cluster(cluster_id: str,
                **kwargs
               )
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
   mlp.wake_up_cluster(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX')
   ```

   Начнется запуск кластера.
</details>
