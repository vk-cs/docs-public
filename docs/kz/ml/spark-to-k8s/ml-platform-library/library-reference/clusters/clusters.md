# Managed Spark кластерлерімен жұмыс істеу {params[number=1;position=prefix;anchor=mlspark-library-reference-clusters]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Бұл әдістер жобада қолжетімді Managed Spark кластерлерін басқаруға мүмкіндік береді.

## get_clusters {params[number=1.1;position=prefix;anchor=mlspark-library-reference-clusters-get_clusters]}

Қолжетімді барлық Managed Spark кластерлерінің тізімін алу.

Токеннің қажетті рөлі: `Администратор` немесе `Пользователь`. [Токен рөлдері туралы толығырақ](../../authz#mlspark-library-authz).

### Аргументы метода {params[number=1.1.1;position=prefix;anchor=mlspark-library-reference-clusters-get_clusters-arguments]}

Аргументтер жоқ.

### Возвращаемое значение {params[number=1.1.2;position=prefix;anchor=mlspark-library-reference-clusters-get_clusters-result]}

Қолжетімді Managed Spark кластерлері туралы ақпараты бар `K8sClusterInfo` класы объектілерінің тізімі.


<details>
<summary>K8sClusterInfo типіндегі объектілер өрістерінің сипаттамасы</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің бірегей идентификаторы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің бірегей атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`k8s_id`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне байланыстырылған Kubernetes кластерінің идентификаторы. Оны жеке кабинеттегі **Кластеры Kubernetes → Кластеры Kubernetes** бөлімінен табуға болады.

`None`, егер кластер байланыстырылмаған болса (мысалы, кластерді құру сұрауы жіберілгеннен кейінгі алғашқы секундтарда)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің күйі. Қабылданатын мәндер:

- `CREATING` — кластерді құру;
- `CREATING_REGISTRY` — кластерді дайындау;
- `INSTALL_SPARK_OPERATOR` — кластерді дайындау;
- `PROVISIONING` — кластерді дайындау;
- `RECONCILING` — кластерді дайындау;
- `CREATE_FAILED` — кластерді құру қателікпен аяқталды;
- `ERROR` — қате;
- `STARTING` — кластерді іске қосу;
- `RUNNING` —  кластер іске қосылған;
- `FREEZING` — кластерді тоқтату;
- `SHUTOFF` — кластер тоқтатылған;
- `DELETING` — кластерді жою</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status_reason`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің ағымдағы күйге ауысу себебі туралы ақпарат, мысалы, `status == CREATE_FAILED` болған жағдайда қате сипаттамасы.

`None`, егер кластердің бүкіл жұмыс істеу кезеңінде қателер болмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3_bucket_name`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне байланыстырылған [бакет атауы](/kz/storage/s3/concepts/about#bucket). Оны жеке кабинеттегі **Объектное хранилище → Бакеты** бөлімінен табуға болады.

`None`, егер кластер үшін бакет әлі жасалмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry_id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне байланыстырылған DockerRegistry инстансының идентификаторы. Оны жеке кабинеттегі **ML Platform → Инстансы** бөлімінен табуға болады.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`history_server_url`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Spark History Server серверінің URL мекенжайы.

`None`, егер сервер әлі жасалмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`inactive_min`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Соңғы белсенді тапсырма аяқталған сәттен бастап өткен минуттар саны</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suspend_after_inactive_min`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластер пайдаланылмаса, осы уақыт минутпен өткеннен кейін ол ұйқы режиміне өтеді.

`None`, егер кластердің әрекетсіздігінің шекті уақыты орнатылмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete_after_inactive_min`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластер пайдаланылмаса, осы уақыт минутпен өткеннен кейін ол жойылады.

`None`, егер кластердің әрекетсіздігінің шекті уақыты орнатылмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VmDetailInfo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің DockerRegistry инстансына байланыстырылған ВМ туралы толық ақпарат.

`None`, егер DockerRegistry инстансы әлі жасалмаған болса</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>VmDetailInfo типіндегі объектілер өрістерінің сипаттамасы</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ қолжетімділік аймағы. Қабылданатын мәндер: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ-ге қосылған дискілер тізімі</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>MLPlatformVolumeIn типіндегі объектілер өрістерінің сипаттамасы</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`size`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск өлшемі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume_type`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск түрі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`imageRef`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск бейнесіне сілтеме</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ қолжетімділік аймағы. Қабылданатын мәндер: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cinder_id`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қосылған дискінің идентификаторы. Оны жеке кабинеттегі **Облачные вычисления → Диски** бөлімінен табуға болады.

`None`, егер диск әлі жасалмаған болса</p></td>
</tr>
</tbody>
</table>
</details>


### Сигнатура метода и пример использования {params[number=1.1.3;position=prefix;anchor=mlspark-library-reference-clusters-get_clusters-sinature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
get_clusters(**kwargs
            ) -> List[mlplatform_client.serializers.spark_proxy.K8sClusterInfo]

```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін қол жеткізу токенінің мәні Python скриптінің мысалында көрсетілген.

Production-ортада токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../../authz#mlspark-library-authz).

</err>

1. [Кітапхананы орнатыңыз](../../install#mlspark-library-install), егер бұл әлі жасалмаса.
1. [Қол жеткізу токенін жасаңыз](../../authz#mlspark-library-authz) `Администратор` немесе `Пользователь` рөлімен, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
      from mlplatform_client import MLPlatform

      REFRESH_TOKEN = '<значение токена доступа>'

      mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
      clusters = mlp.get_clusters()

      print(clusters)
   ```
</details>

## get_cluster_info {params[number=1.2;position=prefix;anchor=mlspark-library-reference-clusters-get_cluster_info]}

Идентификаторы бойынша Managed Spark кластері туралы толық ақпарат алу.

Токеннің қажетті рөлі: `Администратор` немесе `Пользователь`. [Токен рөлдері туралы толығырақ](../../authz#mlspark-library-authz).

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
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cluster_id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің идентификаторы

Managed Spark кластерлерінің тізімін және олардың идентификаторларын [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) әдісі арқылы алуға болады</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.2.2;position=prefix;anchor=mlspark-library-reference-clusters-get_cluster_info-result]}

Кластер туралы ақпараты бар `K8sClusterInfo` класының объектісі.


<details>
<summary>K8sClusterInfo типіндегі объектілер өрістерінің сипаттамасы</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің бірегей идентификаторы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің бірегей атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`k8s_id`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне байланыстырылған Kubernetes кластерінің идентификаторы. Оны жеке кабинеттегі **Кластеры Kubernetes → Кластеры Kubernetes** бөлімінен табуға болады.

`None`, егер кластер байланыстырылмаған болса (мысалы, кластерді құру сұрауы жіберілгеннен кейінгі алғашқы секундтарда)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің күйі. Қабылданатын мәндер:

- `CREATING` — кластерді құру;
- `CREATING_REGISTRY` — кластерді дайындау;
- `INSTALL_SPARK_OPERATOR` — кластерді дайындау;
- `PROVISIONING` — кластерді дайындау;
- `RECONCILING` — кластерді дайындау;
- `CREATE_FAILED` — кластерді құру қателікпен аяқталды;
- `ERROR` — қате;
- `STARTING` — кластерді іске қосу;
- `RUNNING` —  кластер іске қосылған;
- `FREEZING` — кластерді тоқтату;
- `SHUTOFF` — кластер тоқтатылған;
- `DELETING` — кластерді жою</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status_reason`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің ағымдағы күйге ауысу себебі туралы ақпарат, мысалы, `status == CREATE_FAILED` болған жағдайда қате сипаттамасы.

`None`, егер кластердің бүкіл жұмыс істеу кезеңінде қателер болмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3_bucket_name`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне байланыстырылған [бакет атауы](/kz/storage/s3/concepts/about#bucket). Оны жеке кабинеттегі **Объектное хранилище → Бакеты** бөлімінен табуға болады.

`None`, егер кластер үшін бакет әлі жасалмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry_id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне байланыстырылған DockerRegistry инстансының идентификаторы. Оны жеке кабинеттегі **ML Platform → Инстансы** бөлімінен табуға болады.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`history_server_url`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Spark History Server серверінің URL мекенжайы.

`None`, егер сервер әлі жасалмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`inactive_min`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Соңғы белсенді тапсырма аяқталған сәттен бастап өткен минуттар саны</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suspend_after_inactive_min`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластер пайдаланылмаса, осы уақыт минутпен өткеннен кейін ол ұйқы режиміне өтеді.

`None`, егер кластердің әрекетсіздігінің шекті уақыты орнатылмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete_after_inactive_min`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластер пайдаланылмаса, осы уақыт минутпен өткеннен кейін ол жойылады.

`None`, егер кластердің әрекетсіздігінің шекті уақыты орнатылмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VmDetailInfo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің DockerRegistry инстансына байланыстырылған ВМ туралы толық ақпарат.

`None`, егер DockerRegistry инстансы әлі жасалмаған болса</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>VmDetailInfo типіндегі объектілер өрістерінің сипаттамасы</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ қолжетімділік аймағы. Қабылданатын мәндер: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ-ге қосылған дискілер тізімі</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>MLPlatformVolumeIn типіндегі объектілер өрістерінің сипаттамасы</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`size`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск өлшемі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume_type`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск түрі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`imageRef`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск бейнесіне сілтеме</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ қолжетімділік аймағы. Қабылданатын мәндер: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cinder_id`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қосылған дискінің идентификаторы. Оны жеке кабинеттегі **Облачные вычисления → Диски** бөлімінен табуға болады.

`None`, егер диск әлі жасалмаған болса</p></td>
</tr>
</tbody>
</table>
</details>


### Сигнатура метода и пример использования {params[number=1.2.3;position=prefix;anchor=mlspark-library-reference-clusters-get_cluster_info-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
get_cluster_info(cluster_id: str,
                 **kwargs
                ) -> mlplatform_client.serializers.spark_proxy.K8sClusterInfo
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін қол жеткізу токенінің мәні Python скриптінің мысалында көрсетілген.

Production-ортада токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../../authz#mlspark-library-authz).

</err>

1. [Кітапхананы орнатыңыз](../../install#mlspark-library-install), егер бұл әлі жасалмаса.
1. [Қол жеткізу токенін жасаңыз](../../authz#mlspark-library-authz) `Администратор` немесе `Пользователь` рөлімен, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   REFRESH_TOKEN = '<значение токена доступа>'

   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   cluster_info = mlp.get_cluster_info(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX')

   print(cluster_info)
   ```

   Сәтті болған жағдайда кластер туралы ақпарат шығарылады.
</details>

## set_cluster_delete_time {params[number=1.3;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_delete_time]}

Кластердің әрекетсіздік уақытын орнату, ол өткеннен кейін кластер автоматты түрде жойылады.

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../../authz#mlspark-library-authz).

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
<th class="tableblock halign-left valign-top">Сипаттама</th>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`minutes`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластердің әрекетсіздігінің шекті уақыты, минутпен</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.3.2;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_delete_time-result]}

`K8sClusterInfo` класының объектісі. Сәтті болған жағдайда объектінің `delete_after_inactive_min` өрісінде кластердің берілген шекті әрекетсіздік уақыты болады.


<details>
<summary>K8sClusterInfo типіндегі объектілер өрістерінің сипаттамасы</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің бірегей идентификаторы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің бірегей атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`k8s_id`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне байланыстырылған Kubernetes кластерінің идентификаторы. Оны жеке кабинеттегі **Кластеры Kubernetes → Кластеры Kubernetes** бөлімінен табуға болады.

`None`, егер кластер байланыстырылмаған болса (мысалы, кластерді құру сұрауы жіберілгеннен кейінгі алғашқы секундтарда)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің күйі. Қабылданатын мәндер:

- `CREATING` — кластерді құру;
- `CREATING_REGISTRY` — кластерді дайындау;
- `INSTALL_SPARK_OPERATOR` — кластерді дайындау;
- `PROVISIONING` — кластерді дайындау;
- `RECONCILING` — кластерді дайындау;
- `CREATE_FAILED` — кластерді құру қателікпен аяқталды;
- `ERROR` — қате;
- `STARTING` — кластерді іске қосу;
- `RUNNING` —  кластер іске қосылған;
- `FREEZING` — кластерді тоқтату;
- `SHUTOFF` — кластер тоқтатылған;
- `DELETING` — кластерді жою</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status_reason`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің ағымдағы күйге ауысу себебі туралы ақпарат, мысалы, `status == CREATE_FAILED` болған жағдайда қате сипаттамасы.

`None`, егер кластердің бүкіл жұмыс істеу кезеңінде қателер болмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3_bucket_name`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне байланыстырылған [бакет атауы](/kz/storage/s3/concepts/about#bucket). Оны жеке кабинеттегі **Объектное хранилище → Бакеты** бөлімінен табуға болады.

`None`, егер кластер үшін бакет әлі жасалмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry_id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне байланыстырылған DockerRegistry инстансының идентификаторы. Оны жеке кабинеттегі **ML Platform → Инстансы** бөлімінен табуға болады.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`history_server_url`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Spark History Server серверінің URL мекенжайы.

`None`, егер сервер әлі жасалмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`inactive_min`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Соңғы белсенді тапсырма аяқталған сәттен бастап өткен минуттар саны</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suspend_after_inactive_min`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластер пайдаланылмаса, осы уақыт минутпен өткеннен кейін ол ұйқы режиміне өтеді.

`None`, егер кластердің әрекетсіздігінің шекті уақыты орнатылмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete_after_inactive_min`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластер пайдаланылмаса, осы уақыт минутпен өткеннен кейін ол жойылады.

`None`, егер кластердің әрекетсіздігінің шекті уақыты орнатылмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VmDetailInfo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің DockerRegistry инстансына байланыстырылған ВМ туралы толық ақпарат.

`None`, егер DockerRegistry инстансы әлі жасалмаған болса</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>VmDetailInfo типіндегі объектілер өрістерінің сипаттамасы</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ қолжетімділік аймағы. Қабылданатын мәндер: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ-ге қосылған дискілер тізімі</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>MLPlatformVolumeIn типіндегі объектілер өрістерінің сипаттамасы</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`size`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск өлшемі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume_type`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск түрі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`imageRef`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск бейнесіне сілтеме</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ қолжетімділік аймағы. Қабылданатын мәндер: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cinder_id`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қосылған дискінің идентификаторы. Оны жеке кабинеттегі **Облачные вычисления → Диски** бөлімінен табуға болады.

`None`, егер диск әлі жасалмаған болса</p></td>
</tr>
</tbody>
</table>
</details>


### Сигнатура метода и пример использования {params[number=1.3.3;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_delete_time-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
set_cluster_delete_time(cluster_id: str,
                        minutes: int,
                        **kwargs
                       ) -> mlplatform_client.serializers.spark_proxy.K8sClusterInfo
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін қол жеткізу токенінің мәні Python скриптінің мысалында көрсетілген.

Production-ортада токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../../authz#mlspark-library-authz).

</err>

1. [Кітапхананы орнатыңыз](../../install#mlspark-library-install), егер бұл әлі жасалмаса.
1. [Қол жеткізу токенін жасаңыз](../../authz#mlspark-library-authz) `Администратор` рөлімен, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   REFRESH_TOKEN = '<значение токена доступа>'

   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   cluster = mlp.set_cluster_delete_time(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
      minutes=1440)

   print(cluster.delete_after_inactive_min)
   ```
   Сәтті болған жағдайда `1440` саны шығарылады.
</details>

## remove_cluster_delete_time {params[number=1.4;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_delete_time]}

Кластердің шекті әрекетсіздік уақытын жою, ол өткеннен кейін кластер автоматты түрде жойылады.

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../../authz#mlspark-library-authz).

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
<th class="tableblock halign-left valign-top">Сипаттама</th>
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
</tbody>
</table>

### Возвращаемое значение {params[number=1.4.2;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_delete_time-result]}

`K8sClusterInfo` класының объектісі. Сәтті болған жағдайда объектінің `delete_after_inactive_min` өрісінде `None` мәні болады.


<details>
<summary>K8sClusterInfo типіндегі объектілер өрістерінің сипаттамасы</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің бірегей идентификаторы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің бірегей атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`k8s_id`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне байланыстырылған Kubernetes кластерінің идентификаторы. Оны жеке кабинеттегі **Кластеры Kubernetes → Кластеры Kubernetes** бөлімінен табуға болады.

`None`, егер кластер байланыстырылмаған болса (мысалы, кластерді құру сұрауы жіберілгеннен кейінгі алғашқы секундтарда)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің күйі. Қабылданатын мәндер:

- `CREATING` — кластерді құру;
- `CREATING_REGISTRY` — кластерді дайындау;
- `INSTALL_SPARK_OPERATOR` — кластерді дайындау;
- `PROVISIONING` — кластерді дайындау;
- `RECONCILING` — кластерді дайындау;
- `CREATE_FAILED` — кластерді құру қателікпен аяқталды;
- `ERROR` — қате;
- `STARTING` — кластерді іске қосу;
- `RUNNING` —  кластер іске қосылған;
- `FREEZING` — кластерді тоқтату;
- `SHUTOFF` — кластер тоқтатылған;
- `DELETING` — кластерді жою</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status_reason`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің ағымдағы күйге ауысу себебі туралы ақпарат, мысалы, `status == CREATE_FAILED` болған жағдайда қате сипаттамасы.

`None`, егер кластердің бүкіл жұмыс істеу кезеңінде қателер болмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3_bucket_name`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне байланыстырылған [бакет атауы](/kz/storage/s3/concepts/about#bucket). Оны жеке кабинеттегі **Объектное хранилище → Бакеты** бөлімінен табуға болады.

`None`, егер кластер үшін бакет әлі жасалмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry_id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне байланыстырылған DockerRegistry инстансының идентификаторы. Оны жеке кабинеттегі **ML Platform → Инстансы** бөлімінен табуға болады.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`history_server_url`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Spark History Server серверінің URL мекенжайы.

`None`, егер сервер әлі жасалмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`inactive_min`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Соңғы белсенді тапсырма аяқталған сәттен бастап өткен минуттар саны</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suspend_after_inactive_min`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластер пайдаланылмаса, осы уақыт минутпен өткеннен кейін ол ұйқы режиміне өтеді.

`None`, егер кластердің әрекетсіздігінің шекті уақыты орнатылмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete_after_inactive_min`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластер пайдаланылмаса, осы уақыт минутпен өткеннен кейін ол жойылады.

`None`, егер кластердің әрекетсіздігінің шекті уақыты орнатылмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VmDetailInfo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің DockerRegistry инстансына байланыстырылған ВМ туралы толық ақпарат.

`None`, егер DockerRegistry инстансы әлі жасалмаған болса</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>VmDetailInfo типіндегі объектілер өрістерінің сипаттамасы</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ қолжетімділік аймағы. Қабылданатын мәндер: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ-ге қосылған дискілер тізімі</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>MLPlatformVolumeIn типіндегі объектілер өрістерінің сипаттамасы</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`size`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск өлшемі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume_type`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск түрі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`imageRef`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск бейнесіне сілтеме</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ қолжетімділік аймағы. Қабылданатын мәндер: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cinder_id`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қосылған дискінің идентификаторы. Оны жеке кабинеттегі **Облачные вычисления → Диски** бөлімінен табуға болады.

`None`, егер диск әлі жасалмаған болса</p></td>
</tr>
</tbody>
</table>
</details>


### Сигнатура метода и пример использования {params[number=1.4.3;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_delete_time-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
remove_cluster_delete_time(cluster_id: str,
                           **kwargs
                          ) -> mlplatform_client.serializers.spark_proxy.K8sClusterInfo
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін қол жеткізу токенінің мәні Python скриптінің мысалында көрсетілген.

Production-ортада токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../../authz#mlspark-library-authz).

</err>

1. [Кітапхананы орнатыңыз](../../install#mlspark-library-install), егер бұл әлі жасалмаса.
1. [Қол жеткізу токенін жасаңыз](../../authz#mlspark-library-authz) `Администратор` рөлімен, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   REFRESH_TOKEN = '<значение токена доступа>'

   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   cluster = mlp.remove_cluster_delete_time(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX')

   print(cluster.delete_after_inactive_min)
   ```

   Сәтті болған жағдайда `None` мәні шығарылады.
</details>

## set_cluster_suspend_time {params[number=1.5;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_suspend_time]}

Кластердің әрекетсіздік уақытын орнату, ол өткеннен кейін кластер автоматты түрде тоқтатылады.

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../../authz#mlspark-library-authz).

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
<th class="tableblock halign-left valign-top">Сипаттама</th>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`minutes`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластердің әрекетсіздігінің шекті уақыты, минутпен</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.5.2;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_suspend_time-result]}

`K8sClusterInfo` класының объектісі. Сәтті болған жағдайда объектінің `suspend_after_inactive_min` өрісінде кластердің берілген шекті әрекетсіздік уақыты болады.


<details>
<summary>K8sClusterInfo типіндегі объектілер өрістерінің сипаттамасы</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің бірегей идентификаторы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің бірегей атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`k8s_id`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне байланыстырылған Kubernetes кластерінің идентификаторы. Оны жеке кабинеттегі **Кластеры Kubernetes → Кластеры Kubernetes** бөлімінен табуға болады.

`None`, егер кластер байланыстырылмаған болса (мысалы, кластерді құру сұрауы жіберілгеннен кейінгі алғашқы секундтарда)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің күйі. Қабылданатын мәндер:

- `CREATING` — кластерді құру;
- `CREATING_REGISTRY` — кластерді дайындау;
- `INSTALL_SPARK_OPERATOR` — кластерді дайындау;
- `PROVISIONING` — кластерді дайындау;
- `RECONCILING` — кластерді дайындау;
- `CREATE_FAILED` — кластерді құру қателікпен аяқталды;
- `ERROR` — қате;
- `STARTING` — кластерді іске қосу;
- `RUNNING` —  кластер іске қосылған;
- `FREEZING` — кластерді тоқтату;
- `SHUTOFF` — кластер тоқтатылған;
- `DELETING` — кластерді жою</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status_reason`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің ағымдағы күйге ауысу себебі туралы ақпарат, мысалы, `status == CREATE_FAILED` болған жағдайда қате сипаттамасы.

`None`, егер кластердің бүкіл жұмыс істеу кезеңінде қателер болмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3_bucket_name`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне байланыстырылған [бакет атауы](/kz/storage/s3/concepts/about#bucket). Оны жеке кабинеттегі **Объектное хранилище → Бакеты** бөлімінен табуға болады.

`None`, егер кластер үшін бакет әлі жасалмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry_id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне байланыстырылған DockerRegistry инстансының идентификаторы. Оны жеке кабинеттегі **ML Platform → Инстансы** бөлімінен табуға болады.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`history_server_url`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Spark History Server серверінің URL мекенжайы.

`None`, егер сервер әлі жасалмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`inactive_min`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Соңғы белсенді тапсырма аяқталған сәттен бастап өткен минуттар саны</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suspend_after_inactive_min`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластер пайдаланылмаса, осы уақыт минутпен өткеннен кейін ол ұйқы режиміне өтеді.

`None`, егер кластердің әрекетсіздігінің шекті уақыты орнатылмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete_after_inactive_min`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластер пайдаланылмаса, осы уақыт минутпен өткеннен кейін ол жойылады.

`None`, егер кластердің әрекетсіздігінің шекті уақыты орнатылмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VmDetailInfo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің DockerRegistry инстансына байланыстырылған ВМ туралы толық ақпарат.

`None`, егер DockerRegistry инстансы әлі жасалмаған болса</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>VmDetailInfo типіндегі объектілер өрістерінің сипаттамасы</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ қолжетімділік аймағы. Қабылданатын мәндер: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ-ге қосылған дискілер тізімі</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>MLPlatformVolumeIn типіндегі объектілер өрістерінің сипаттамасы</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`size`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск өлшемі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume_type`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск түрі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`imageRef`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск бейнесіне сілтеме</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ қолжетімділік аймағы. Қабылданатын мәндер: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cinder_id`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қосылған дискінің идентификаторы. Оны жеке кабинеттегі **Облачные вычисления → Диски** бөлімінен табуға болады.

`None`, егер диск әлі жасалмаған болса</p></td>
</tr>
</tbody>
</table>
</details>


### Сигнатура метода и пример использования {params[number=1.5.3;position=prefix;anchor=mlspark-library-reference-clusters-set_cluster_suspend_time-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
set_cluster_suspend_time(cluster_id: str,
                         minutes: int,
                         **kwargs
                        ) -> mlplatform_client.serializers.spark_proxy.K8sClusterInfo
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін қол жеткізу токенінің мәні Python скриптінің мысалында көрсетілген.

Production-ортада токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../../authz#mlspark-library-authz).

</err>

1. [Кітапхананы орнатыңыз](../../install#mlspark-library-install), егер бұл әлі жасалмаса.
1. [Қол жеткізу токенін жасаңыз](../../authz#mlspark-library-authz) `Администратор` рөлімен, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   REFRESH_TOKEN = '<значение токена доступа>'

   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   cluster = mlp.set_cluster_suspend_time(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
      minutes=120)

   print(cluster.suspend_after_inactive_min)
   ```

   Сәтті болған жағдайда `120` саны шығарылады.
</details>

## remove_cluster_suspend_time {params[number=1.6;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_suspend_time]}

Кластердің шекті әрекетсіздік уақытын жою, ол өткеннен кейін кластер автоматты түрде тоқтатылады.

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../../authz#mlspark-library-authz).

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
<th class="tableblock halign-left valign-top">Сипаттама</th>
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
</tbody>
</table>

### Возвращаемое значение {params[number=1.6.2;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_suspend_time-result]}

`K8sClusterInfo` класының объектісі. Сәтті болған жағдайда объектінің `suspend_after_inactive_min` өрісінде `None` мәні болады.


<details>
<summary>K8sClusterInfo типіндегі объектілер өрістерінің сипаттамасы</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің бірегей идентификаторы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің бірегей атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`k8s_id`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне байланыстырылған Kubernetes кластерінің идентификаторы. Оны жеке кабинеттегі **Кластеры Kubernetes → Кластеры Kubernetes** бөлімінен табуға болады.

`None`, егер кластер байланыстырылмаған болса (мысалы, кластерді құру сұрауы жіберілгеннен кейінгі алғашқы секундтарда)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің күйі. Қабылданатын мәндер:

- `CREATING` — кластерді құру;
- `CREATING_REGISTRY` — кластерді дайындау;
- `INSTALL_SPARK_OPERATOR` — кластерді дайындау;
- `PROVISIONING` — кластерді дайындау;
- `RECONCILING` — кластерді дайындау;
- `CREATE_FAILED` — кластерді құру қателікпен аяқталды;
- `ERROR` — қате;
- `STARTING` — кластерді іске қосу;
- `RUNNING` —  кластер іске қосылған;
- `FREEZING` — кластерді тоқтату;
- `SHUTOFF` — кластер тоқтатылған;
- `DELETING` — кластерді жою</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`status_reason`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің ағымдағы күйге ауысу себебі туралы ақпарат, мысалы, `status == CREATE_FAILED` болған жағдайда қате сипаттамасы.

`None`, егер кластердің бүкіл жұмыс істеу кезеңінде қателер болмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3_bucket_name`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне байланыстырылған [бакет атауы](/kz/storage/s3/concepts/about#bucket). Оны жеке кабинеттегі **Объектное хранилище → Бакеты** бөлімінен табуға болады.

`None`, егер кластер үшін бакет әлі жасалмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry_id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластеріне байланыстырылған DockerRegistry инстансының идентификаторы. Оны жеке кабинеттегі **ML Platform → Инстансы** бөлімінен табуға болады.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`history_server_url`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Spark History Server серверінің URL мекенжайы.

`None`, егер сервер әлі жасалмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`inactive_min`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Соңғы белсенді тапсырма аяқталған сәттен бастап өткен минуттар саны</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`suspend_after_inactive_min`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластер пайдаланылмаса, осы уақыт минутпен өткеннен кейін ол ұйқы режиміне өтеді.

`None`, егер кластердің әрекетсіздігінің шекті уақыты орнатылмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`delete_after_inactive_min`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластер пайдаланылмаса, осы уақыт минутпен өткеннен кейін ол жойылады.

`None`, егер кластердің әрекетсіздігінің шекті уақыты орнатылмаған болса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`docker_registry`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VmDetailInfo`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Spark кластерінің DockerRegistry инстансына байланыстырылған ВМ туралы толық ақпарат.

`None`, егер DockerRegistry инстансы әлі жасалмаған болса</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>VmDetailInfo типіндегі объектілер өрістерінің сипаттамасы</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ қолжетімділік аймағы. Қабылданатын мәндер: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`list[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ-ге қосылған дискілер тізімі</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>MLPlatformVolumeIn типіндегі объектілер өрістерінің сипаттамасы</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 14.2857%;">
<col style="width: 14.2857%;">
<col style="width: 71.4286%;">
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
<td class="tableblock halign-left valign-top"><p class="tableblock">`size`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск өлшемі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volume_type`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск түрі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`imageRef`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск бейнесіне сілтеме</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`availability_zone`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ қолжетімділік аймағы. Қабылданатын мәндер: `MS1`, `GZ1`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cinder_id`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қосылған дискінің идентификаторы. Оны жеке кабинеттегі **Облачные вычисления → Диски** бөлімінен табуға болады.

`None`, егер диск әлі жасалмаған болса</p></td>
</tr>
</tbody>
</table>
</details>


### Сигнатура метода и пример использования {params[number=1.6.3;position=prefix;anchor=mlspark-library-reference-clusters-remove_cluster_suspend_time-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
remove_cluster_suspend_time(cluster_id: str,
                            **kwargs
                           ) -> mlplatform_client.serializers.spark_proxy.K8sClusterInfo
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін қол жеткізу токенінің мәні Python скриптінің мысалында көрсетілген.

Production-ортада токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../../authz#mlspark-library-authz).

</err>

1. [Кітапхананы орнатыңыз](../../install#mlspark-library-install), егер бұл әлі жасалмаса.
1. [Қол жеткізу токенін жасаңыз](../../authz#mlspark-library-authz) `Администратор` рөлімен, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   REFRESH_TOKEN = '<значение токена доступа>'

   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   cluster = mlp.remove_cluster_suspend_time(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX')

   print(cluster.suspend_after_inactive_min)
   ```

   Сәтті болған жағдайда `None` мәні шығарылады.
</details>

## stop {params[number=1.7;position=prefix;anchor=mlspark-library-reference-clusters-stop]}

Кластерге барлық ағымдағы қосылымдарды аяқтау.

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../../authz#mlspark-library-authz).

<info>



Бұл әдісті орындау кезінде кластер тоқтатылмайды.

</info>

### Аргументы метода {params[number=1.7.1;position=prefix;anchor=mlspark-library-reference-clusters-stop-arguments]}

Аргументтер жоқ.

### Возвращаемое значение {params[number=1.7.2;position=prefix;anchor=mlspark-library-reference-clusters-stop-result]}

Қайтарылатын мән жоқ.

### Сигнатура метода и пример использования {params[number=1.7.3;position=prefix;anchor=mlspark-library-reference-clusters-stop-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
stop() 
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін қол жеткізу токенінің мәні Python скриптінің мысалында көрсетілген.

Production-ортада токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../../authz#mlspark-library-authz).

</err>

1. [Кітапхананы орнатыңыз](../../install#mlspark-library-install), егер бұл әлі жасалмаса.
1. [Қол жеткізу токенін жасаңыз](../../authz#mlspark-library-authz) `Администратор` рөлімен, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   REFRESH_TOKEN = '<значение токена доступа>'

   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   mlp.stop()
   ```
</details>

## wake_up_cluster {params[number=1.8;position=prefix;anchor=mlspark-library-reference-clusters-wake_up_cluster]}

Кластерді белсендіру.

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../../authz#mlspark-library-authz).

<warn>



Тек тоқтатылған кластерді ғана белсендіруге болады.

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
<th class="tableblock halign-left valign-top">Сипаттама</th>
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
</tbody>
</table>

### Возвращаемое значение {params[number=1.8.2;position=prefix;anchor=mlspark-library-reference-clusters-wake_up_cluster-result]}

Қайтарылатын мән жоқ.

### Сигнатура метода и пример использования {params[number=1.8.3;position=prefix;anchor=mlspark-library-reference-clusters-wake_up_cluster-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
wake_up_cluster(cluster_id: str,
                **kwargs
               )
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін қол жеткізу токенінің мәні Python скриптінің мысалында көрсетілген.

Production-ортада токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../../authz#mlspark-library-authz).

</err>

1. [Кітапхананы орнатыңыз](../../install#mlspark-library-install), егер бұл әлі жасалмаса.
1. [Қол жеткізу токенін жасаңыз](../../authz#mlspark-library-authz) `Администратор` рөлімен, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   REFRESH_TOKEN = '<значение токена доступа>'

   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   mlp.wake_up_cluster(
      cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX')
   ```

   Кластерді іске қосу басталады.
</details>
