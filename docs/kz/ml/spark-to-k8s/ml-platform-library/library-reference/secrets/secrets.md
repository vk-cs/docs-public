# Құпиясөздермен жұмыс істеу {params[number=1;position=prefix;anchor=mlspark-library-reference-secrets]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Бұл әдістер Managed Spark кластерінің жұмысын қамтамасыз ететін Managed Containers кластерінің құпиясөздерімен жұмыс істеуге мүмкіндік береді. [Kubernetes құпиясөздері](https://kubernetes.io/docs/concepts/configuration/secret/) Spark тапсырмасын орындау кезінде қажет болуы мүмкін сезімтал деректерді қауіпсіз сақтауды және пайдалануды ұйымдастыруға мүмкіндік береді.

## create_secret_from_yaml {params[number=1.1;position=prefix;anchor=mlspark-library-reference-secrets-create_secret_from_yaml]}

Берілген манифест негізінде көрсетілген аттар кеңістігінде құпиясөз жасау. Манифест YAML форматында болуы керек.

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../../authz#mlspark-library-authz).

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
<th class="tableblock halign-left valign-top">Түрі</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cluster_id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құпиясөз жасау қажет болатын Managed Spark кластерінің идентификаторы. Managed Spark кластерлерінің тізімін және олардың идентификаторларын [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`secret_yaml_path`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Манифесті бар YAML-файлына жол</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құпиясөз жасау қажет болатын аттар кеңістігінің атауы. Бұл аттар кеңістігі бар болуы керек, әйтпесе құпиясөз жасалмайды.

Егер әдісті шақыру кезінде бұл аргументті өткізіп жіберсе, әдепкі мән пайдаланылады: `default`</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.1.2;position=prefix;anchor=mlspark-library-reference-secrets-create_secret_from_yaml-result]}

Жасалған құпиясөз туралы ақпараты бар `K8sSecret` класының объектісі.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құпиясөз атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құпиясөз түрі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құпиясөз орналасқан аттар кеңістігінің атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`data`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`dict[str,str]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`кілт: мән` жұптары түріндегі құпиясөз деректері. Қауіпсіздік мақсатында деректер ашық түрде көрсетілмейді</p></td>
</tr>
</tbody>
</table>

### Сигнатура метода и пример использования {params[number=1.1.3;position=prefix;anchor=mlspark-library-reference-secrets-create_secret_from_yaml-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
create_secret_from_yaml(cluster_id: str,
                        secret_yaml_path: str,
                        namespace: str = 'default',
                        **kwargs
                       ) -> mlplatform_client.serializers.spark_proxy.K8sSecret
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін қол жеткізу токенінің мәні Python скриптінің мысалында көрсетілген.

Production-ортада токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиясөздер қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../../authz#mlspark-library-authz).

</err>

1. [Кітапхананы орнатыңыз](../../install#mlspark-library-install), егер бұл әлі жасалмаса.
1. [Қол жеткізу токенін жасаңыз](../../authz#mlspark-library-authz) `Администратор` рөлімен, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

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

Көрсетілген аттар кеңістігіндегі құпиясөз атауларының тізімін алу.

Тізімдегі жеке құпиясөз туралы толық ақпаратты алу үшін [get_secret_detail](#mlspark-library-reference-secrets-get_secret_detail) әдісін пайдаланыңыз.

Токеннің қажетті рөлі: `Администратор` немесе `Пользователь`. [Токен рөлдері туралы толығырақ](../../authz#mlspark-library-authz).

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
<th class="tableblock halign-left valign-top">Түрі</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cluster_id`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құпиясөздер тізімін алу қажет болатын Managed Spark кластерінің идентификаторы.

Managed Spark кластерлерінің тізімін және олардың идентификаторларын [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құпиясөздер тізімін алу қажет болатын аттар кеңістігінің атауы.

Егер әдісті шақыру кезінде бұл аргументті өткізіп жіберсе, әдепкі мән пайдаланылады: `default`</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.2.2;position=prefix;anchor=mlspark-library-reference-secrets-list_secrets-result]}

Құпиясөз атауларының тізімін қамтитын `K8sObjectNamesList` класының объектісі.

### Сигнатура метода и пример использования {params[number=1.2.3;position=prefix;anchor=mlspark-library-reference-secrets-list_secrets-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
list_secrets(cluster_id: str,
             namespace: str = 'default',
             **kwargs
            ) -> mlplatform_client.serializers.spark_proxy.K8sObjectNamesList[str]
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін қол жеткізу токенінің мәні Python скриптінің мысалында көрсетілген.

Production-ортада токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиясөздер қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../../authz#mlspark-library-authz).

</err>

1. [Кітапхананы орнатыңыз](../../install#mlspark-library-install), егер бұл әлі жасалмаса.
1. [Қол жеткізу токенін жасаңыз](../../authz#mlspark-library-authz) `Администратор` немесе `Пользователь` рөлімен, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   REFRESH_TOKEN = '<значение токена доступа>'

   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   secrets = mlp.list_secrets(
                cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
                namespace='default')

   print(secrets)
   ```

   Сәтті болған жағдайда `default` аттар кеңістігіндегі құпиясөздер тізімі шығарылады.
</details>

## get_secret_detail {params[number=1.3;position=prefix;anchor=mlspark-library-reference-secrets-get_secret_detail]}

[Kubernetes құпиясөзі](https://kubernetes.io/docs/concepts/configuration/secret/) туралы оның атауы бойынша толық ақпарат алу.

Токеннің қажетті рөлі: `Администратор` немесе `Пользователь`. [Токен рөлдері туралы толығырақ](../../authz#mlspark-library-authz).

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
<th class="tableblock halign-left valign-top">Түрі</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cluster_id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құпиясөз туралы ақпарат алу қажет болатын Managed Spark кластерінің идентификаторы.

Managed Spark кластерлерінің тізімін және олардың идентификаторларын [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`secret_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ақпаратын алу қажет болатын құпиясөз атауы.

Құпиясөз атауларының тізімін [list_secrets](#mlspark-library-reference-secrets-list_secrets) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құпиясөз орналасқан аттар кеңістігінің атауы.

Егер әдісті шақыру кезінде бұл аргументті өткізіп жіберсе, әдепкі мән пайдаланылады: `default`</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.3.2;position=prefix;anchor=mlspark-library-reference-secrets-get_secret_detail-result]}

Құпиясөз туралы ақпараты бар `K8sSecret` класының объектісі.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құпиясөз атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құпиясөз түрі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құпиясөз орналасқан аттар кеңістігінің атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`data`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`dict[str,str]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`кілт: мән` жұптары түріндегі құпиясөз деректері.

Қауіпсіздік мақсатында деректер ашық түрде көрсетілмейді</p></td>
</tr>
</tbody>
</table>

### Сигнатура метода и пример использования {params[number=1.3.3;position=prefix;anchor=mlspark-library-reference-secrets-get_secret_detail-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
get_secret_detail(cluster_id: str,
                  secret_name: str,
                  namespace: str = 'default',
                  **kwargs
                 ) -> mlplatform_client.serializers.spark_proxy.K8sSecret
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін қол жеткізу токенінің мәні Python скриптінің мысалында көрсетілген.

Production-ортада токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиясөздер қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../../authz#mlspark-library-authz).

</err>

1. [Кітапхананы орнатыңыз](../../install#mlspark-library-install), егер бұл әлі жасалмаса.
1. [Қол жеткізу токенін жасаңыз](../../authz#mlspark-library-authz) `Администратор` немесе `Пользователь` рөлімен, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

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

   Сәтті болған жағдайда `sample-secret` құпиясөзі туралы ақпарат шығарылады.
</details>

## delete_secret {params[number=1.4;position=prefix;anchor=mlspark-library-reference-secrets-delete_secret]}

Құпиясөзді оның атауы бойынша жою.

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../../authz#mlspark-library-authz).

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
<th class="tableblock halign-left valign-top">Түрі</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cluster_id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құпиясөз туралы ақпарат алу қажет болатын Managed Spark кластерінің идентификаторы.

Managed Spark кластерлерінің тізімін және олардың идентификаторларын [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`secret_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жою қажет болатын құпиясөз атауы.

Құпиясөз атауларының тізімін [list_secrets](#mlspark-library-reference-secrets-list_secrets) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`namespace`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құпиясөз орналасқан аттар кеңістігінің атауы.

Егер әдісті шақыру кезінде бұл аргументті өткізіп жіберсе, әдепкі мән пайдаланылады: `default`</p></td>
</tr>
</tbody>
</table>

### Возвращаемое значение {params[number=1.4.2;position=prefix;anchor=mlspark-library-reference-secrets-delete_secret-result]}

Қайтарылатын мән жоқ.

### Сигнатура метода и пример использования {params[number=1.4.3;position=prefix;anchor=mlspark-library-reference-secrets-delete_secret-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
delete_secret(cluster_id: str,
              secret_name: str,
              namespace: str = 'default',
              **kwargs)
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін қол жеткізу токенінің мәні Python скриптінің мысалында көрсетілген.

Production-ортада токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиясөздер қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../../authz#mlspark-library-authz).

</err>

1. [Кітапхананы орнатыңыз](../../install#mlspark-library-install), егер бұл әлі жасалмаса.
1. [Қол жеткізу токенін жасаңыз](../../authz#mlspark-library-authz) `Администратор` рөлімен, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   REFRESH_TOKEN = '<значение токена доступа>'

   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   mlp.delete_secret(
        cluster_id='XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX',
        secret_name='sample-secret',
        namespace='default')
   ```

   Құпиясөз Managed Spark кластерінен жойылады. Мұны [list_secrets](#mlspark-library-reference-secrets-list_secrets) әдісі арқылы тексеруге болады.
</details>
