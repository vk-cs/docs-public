# {heading(Құпиясөздермен жұмыс істеу)[id=mlspark-library-reference-secrets]}

{include(/kz/_includes/_translated_by_ai.md)}

Бұл әдістер Managed Spark кластерінің жұмысын қамтамасыз ететін Managed Containers кластерінің құпиясөздерімен жұмыс істеуге мүмкіндік береді. [Kubernetes құпиясөздері](https://kubernetes.io/docs/concepts/configuration/secret/) Spark тапсырмасын орындау кезінде қажет болуы мүмкін сезімтал деректерді қауіпсіз сақтауды және пайдалануды ұйымдастыруға мүмкіндік береді.

## {heading(create_secret_from_yaml)[id=mlspark-library-reference-secrets-create_secret_from_yaml]}

Берілген манифест негізінде көрсетілген аттар кеңістігінде құпиясөз жасау. Манифест YAML форматында болуы керек.

Токеннің қажетті рөлі: `Администратор`. {linkto(../../authz#mlspark-library-authz)[text=Токен рөлдері туралы толығырақ]}.

### {heading(Аргументы метода)[id=mlspark-library-reference-secrets-create_secret_from_yaml-arguments]}

[cols="1,1,4", options="header", width=100%]
|===
|Аргумент
|Түрі
|Сипаттамасы

|`cluster_id`

(міндетті)
|`str`
|Құпиясөз жасау қажет болатын Managed Spark кластерінің идентификаторы. Managed Spark кластерлерінің тізімін және олардың идентификаторларын [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) әдісі арқылы алуға болады

|`secret_yaml_path`

(міндетті)
|`str`
|Манифесті бар YAML-файлына жол

|`namespace`

(міндетті емес)
|`str`
|Құпиясөз жасау қажет болатын аттар кеңістігінің атауы. Бұл аттар кеңістігі бар болуы керек, әйтпесе құпиясөз жасалмайды.

Егер әдісті шақыру кезінде бұл аргументті өткізіп жіберсе, әдепкі мән пайдаланылады: `default`
|===

### {heading(Возвращаемое значение)[id=mlspark-library-reference-secrets-create_secret_from_yaml-result]}

Жасалған құпиясөз туралы ақпараты бар `K8sSecret` класының объектісі.

[cols="1,1,4", options="header", width=100%]
|===
|Өріс
|Түрі
|Сипаттамасы

|`name`
|`str`
|Құпиясөз атауы

|`type`
|`str`
|Құпиясөз түрі

|`namespace`
|`str`
|Құпиясөз орналасқан аттар кеңістігінің атауы

|`data`
|`dict[str,str]`
|`кілт: мән` жұптары түріндегі құпиясөз деректері. Қауіпсіздік мақсатында деректер ашық түрде көрсетілмейді
|===

### {heading(Сигнатура метода и пример использования)[id=mlspark-library-reference-secrets-create_secret_from_yaml-signature]}

{cut(Әдіс сигнатурасы)}

```python
create_secret_from_yaml(cluster_id: str,
                        secret_yaml_path: str,
                        namespace: str = 'default',
                        **kwargs
                       ) -> mlplatform_client.serializers.spark_proxy.K8sSecret
```
{/cut}

{cut(Әдісті пайдалану мысалы)}

{note:err}

Қарапайымдылық үшін қол жеткізу токенінің мәні Python скриптінің мысалында көрсетілген.

Production-ортада токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиясөздер қоймаларын немесе басқа құралдарды пайдаланыңыз. {linkto(../../authz#mlspark-library-authz)[text=Токендер туралы толығырақ]}.

{/note}

1. {linkto(../../install#mlspark-library-install)[text=Кітапхананы орнатыңыз]}, егер бұл әлі жасалмаса.
1. {linkto(../../authz#mlspark-library-authz)[text=Қол жеткізу токенін жасаңыз]} `Администратор` рөлімен, егер бұл әлі жасалмаса.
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

{/cut}

## {heading(list_secrets)[id=mlspark-library-reference-secrets-list_secrets]}

Көрсетілген аттар кеңістігіндегі құпиясөз атауларының тізімін алу.

Тізімдегі жеке құпиясөз туралы толық ақпаратты алу үшін [get_secret_detail](#mlspark-library-reference-secrets-get_secret_detail) әдісін пайдаланыңыз.

Токеннің қажетті рөлі: `Администратор` немесе `Пользователь`. {linkto(../../authz#mlspark-library-authz)[text=Токен рөлдері туралы толығырақ]}.

### {heading(Аргументы метода)[id=mlspark-library-reference-secrets-list_secrets-arguments]}

[cols="1,1,4", options="header", width=100%]
|===
|Аргумент
|Түрі
|Сипаттамасы

|`cluster_id`

(міндетті емес)
|`str`
|Құпиясөздер тізімін алу қажет болатын Managed Spark кластерінің идентификаторы.

Managed Spark кластерлерінің тізімін және олардың идентификаторларын [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) әдісі арқылы алуға болады

|`namespace`

(міндетті емес)
|`str`
|Құпиясөздер тізімін алу қажет болатын аттар кеңістігінің атауы.

Егер әдісті шақыру кезінде бұл аргументті өткізіп жіберсе, әдепкі мән пайдаланылады: `default`
|===

### {heading(Возвращаемое значение)[id=mlspark-library-reference-secrets-list_secrets-result]}

Құпиясөз атауларының тізімін қамтитын `K8sObjectNamesList` класының объектісі.

### {heading(Сигнатура метода и пример использования)[id=mlspark-library-reference-secrets-list_secrets-signature]}

{cut(Әдіс сигнатурасы)}

```python
list_secrets(cluster_id: str,
             namespace: str = 'default',
             **kwargs
            ) -> mlplatform_client.serializers.spark_proxy.K8sObjectNamesList[str]
```

{/cut}

{cut(Әдісті пайдалану мысалы)}

{note:err}

Қарапайымдылық үшін қол жеткізу токенінің мәні Python скриптінің мысалында көрсетілген.

Production-ортада токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиясөздер қоймаларын немесе басқа құралдарды пайдаланыңыз. {linkto(../../authz#mlspark-library-authz)[text=Токендер туралы толығырақ]}.

{/note}

1. {linkto(../../install#mlspark-library-install)[text=Кітапхананы орнатыңыз]}, егер бұл әлі жасалмаса.
1. {linkto(../../authz#mlspark-library-authz)[text=Қол жеткізу токенін жасаңыз]} `Администратор` немесе `Пользователь` рөлімен, егер бұл әлі жасалмаса.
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

{/cut}

## {heading(get_secret_detail)[id=mlspark-library-reference-secrets-get_secret_detail]}

[Kubernetes құпиясөзі](https://kubernetes.io/docs/concepts/configuration/secret/) туралы оның атауы бойынша толық ақпарат алу.

Токеннің қажетті рөлі: `Администратор` немесе `Пользователь`. {linkto(../../authz#mlspark-library-authz)[text=Токен рөлдері туралы толығырақ]}.

### {heading(Аргументы метода)[id=mlspark-library-reference-secrets-get_secret_detail-arguments]}

[cols="1,1,4", options="header", width=100%]
|===
|Аргумент
|Түрі
|Сипаттамасы

|`cluster_id`

(міндетті)
|`str`
|Құпиясөз туралы ақпарат алу қажет болатын Managed Spark кластерінің идентификаторы.

Managed Spark кластерлерінің тізімін және олардың идентификаторларын [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) әдісі арқылы алуға болады

|`secret_name`

(міндетті)
|`str`
|Ақпаратын алу қажет болатын құпиясөз атауы.

Құпиясөз атауларының тізімін [list_secrets](#mlspark-library-reference-secrets-list_secrets) әдісі арқылы алуға болады

|`namespace`

(міндетті емес)
|`str`
|Құпиясөз орналасқан аттар кеңістігінің атауы.

Егер әдісті шақыру кезінде бұл аргументті өткізіп жіберсе, әдепкі мән пайдаланылады: `default`
|===

### {heading(Возвращаемое значение)[id=mlspark-library-reference-secrets-get_secret_detail-result]}

Құпиясөз туралы ақпараты бар `K8sSecret` класының объектісі.

[cols="1,1,4", options="header", width=100%]
|===
|Өріс
|Түрі
|Сипаттамасы

|`name`
|`str`
|Құпиясөз атауы

|`type`
|`str`
|Құпиясөз түрі

|`namespace`
|`str`
|Құпиясөз орналасқан аттар кеңістігінің атауы

|`data`
|`dict[str,str]`
|`кілт: мән` жұптары түріндегі құпиясөз деректері.

Қауіпсіздік мақсатында деректер ашық түрде көрсетілмейді
|===

### {heading(Сигнатура метода и пример использования)[id=mlspark-library-reference-secrets-get_secret_detail-signature]}

{cut(Әдіс сигнатурасы)}

```python
get_secret_detail(cluster_id: str,
                  secret_name: str,
                  namespace: str = 'default',
                  **kwargs
                 ) -> mlplatform_client.serializers.spark_proxy.K8sSecret
```

{/cut}

{cut(Әдісті пайдалану мысалы)}

{note:err}

Қарапайымдылық үшін қол жеткізу токенінің мәні Python скриптінің мысалында көрсетілген.

Production-ортада токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиясөздер қоймаларын немесе басқа құралдарды пайдаланыңыз. {linkto(../../authz#mlspark-library-authz)[text=Токендер туралы толығырақ]}.

{/note}

1. {linkto(../../install#mlspark-library-install)[text=Кітапхананы орнатыңыз]}, егер бұл әлі жасалмаса.
1. {linkto(../../authz#mlspark-library-authz)[text=Қол жеткізу токенін жасаңыз]} `Администратор` немесе `Пользователь` рөлімен, егер бұл әлі жасалмаса.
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

{/cut}

## {heading(delete_secret)[id=mlspark-library-reference-secrets-delete_secret]}

Құпиясөзді оның атауы бойынша жою.

Токеннің қажетті рөлі: `Администратор`. {linkto(../../authz#mlspark-library-authz)[text=Токен рөлдері туралы толығырақ]}.

### {heading(Аргументы метода)[id=mlspark-library-reference-secrets-delete_secret-arguments]}

[cols="1,1,4", options="header", width=100%]
|===
|Аргумент
|Түрі
|Сипаттамасы

|`cluster_id`

(міндетті)
|`str`
|Құпиясөз туралы ақпарат алу қажет болатын Managed Spark кластерінің идентификаторы.

Managed Spark кластерлерінің тізімін және олардың идентификаторларын [get_clusters](../clusters#mlspark-library-reference-clusters-get_clusters) әдісі арқылы алуға болады

|`secret_name`

(міндетті)
|`str`
|Жою қажет болатын құпиясөз атауы.

Құпиясөз атауларының тізімін [list_secrets](#mlspark-library-reference-secrets-list_secrets) әдісі арқылы алуға болады

|`namespace`

(міндетті емес)
|`str`
|Құпиясөз орналасқан аттар кеңістігінің атауы.

Егер әдісті шақыру кезінде бұл аргументті өткізіп жіберсе, әдепкі мән пайдаланылады: `default`
|===

### {heading(Возвращаемое значение)[id=mlspark-library-reference-secrets-delete_secret-result]}

Қайтарылатын мән жоқ.

### {heading(Сигнатура метода и пример использования)[id=mlspark-library-reference-secrets-delete_secret-signature]}

{cut(Әдіс сигнатурасы)}

```python
delete_secret(cluster_id: str,
              secret_name: str,
              namespace: str = 'default',
              **kwargs)
```

{/cut}

{cut(Әдісті пайдалану мысалы)}

{note:err}

Қарапайымдылық үшін қол жеткізу токенінің мәні Python скриптінің мысалында көрсетілген.

Production-ортада токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиясөздер қоймаларын немесе басқа құралдарды пайдаланыңыз. {linkto(../../authz#mlspark-library-authz)[text=Токендер туралы толығырақ]}.

{/note}

1. {linkto(../../install#mlspark-library-install)[text=Кітапхананы орнатыңыз]}, егер бұл әлі жасалмаса.
1. {linkto(../../authz#mlspark-library-authz)[text=Қол жеткізу токенін жасаңыз]} `Администратор` рөлімен, егер бұл әлі жасалмаса.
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

{/cut}
