# Аутентификация және авторизация {params[number=1;position=prefix;anchor=mllib-lib-reference]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Бұл әдістер келесі операцияларды орындауға мүмкіндік береді:

- JupyterHub, MLflow және MLflow Deploy инстанстарын жасауға қажетті ақпаратты алу.
- JupyterHub, MLflow және MLflow Deploy инстанстарын жасау және оларды басқару.
- MLflow Deploy инстанстарында ML-модельдерді өрістету және олардың жұмысқа қабілеттілігін тексеру.
- ML-модельдердің болжамдарын алу.

## get_flavors {params[number=1.1;position=prefix;anchor=mllib-lib-reference-get_flavors]}

JupyterHub, MLflow, MLflow Deploy инстанстарын жасауға қолжетімді барлық [ВМ конфигурация шаблондарының](/kz/computing/iaas/concepts/vm/flavor) тізімін алу.

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../lib-authz).

### Әдіс аргументтері {params[number=1.1.1;position=prefix;anchor=mllib-lib-reference-get_flavors-arguments]}

Аргументтер жоқ.

### Қайтарылатын мән {params[number=1.1.2;position=prefix;anchor=mllib-lib-reference-get_flavors-payloads]}

Қолжетімді ВМ конфигурация шаблондарының тізімі. Тізімнің әрбір элементі келесі ақпаратты қамтиды:

- шаблон ID-і;
- шаблон атауы;
- жедел жад көлемі;
- CPU ядроларының саны;
- қосымша спецификациялар.

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.1.3;position=prefix;anchor=mllib-lib-reference-get_flavors-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
get_flavors(**kwargs
           ) -> List[mlplatform_client.serializers.nova.NovaFlavor]
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін рұқсат токенінің мәні Python скриптінің мысалында көрсетілген.

production-ортада жұмыс істегенде токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../lib-authz).

</err>

1. [Кітапхананы орнатыңыз](../lib-install), егер бұл әлі жасалмаса.
1. [Рұқсат токенін жасаңыз](../lib-authz), оған `Администратор` рөлін беріп, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   # Авторизоваться в библиотеке по токену доступа
   REFRESH_TOKEN = '<значение токена доступа>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   # Получить и вывести на экран список всех шаблонов конфигурации
   flavors = mlp.get_flavors()
   print(flavors)
   ```

   Сәтті орындалса, JupyterHub, MLflow, MLflow Deploy инстанстарын жасауға қолжетімді барлық конфигурация шаблондары туралы ақпарат шығарылады. Шығыстың бір бөлігінің мысалы:

   ```txt
    [
    ---------------
    Flavor Info:
    ---------------
    id: 00bbf595-XXXX
    name: STD2-16-32
    ram: 32768
    vcpus: 16
    extra_specs: 
        cpu_sockets: 2
        cpu_type: standard
        agg_gpu: None
        filter_gpu: None
        availability_zone: None
        gpu_info: , 
    ---------------
    Flavor Info:
    ---------------
    id: 04db9642-XXXX
    name: STD2-6-24
    ram: 24576
    vcpus: 6
    extra_specs: 
        cpu_sockets: 1
        cpu_type: standard
        agg_gpu: None
        filter_gpu: None
        availability_zone: None
        gpu_info: , 
    # конец фрагмента
   ```
</details>

## get_internal_networks {params[number=1.2;position=prefix;anchor=mllib-lib-reference-get_internal_networks]}

Жобада қолжетімді барлық [стандартты желілердің](/kz/networks/vnet/concepts/net-types#vnet-net-types-standard-net) тізімін алу.

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../lib-authz).

### Әдіс аргументтері {params[number=1.2.1;position=prefix;anchor=mllib-lib-reference-get_internal_networks-arguments]}

Аргументтер жоқ.

### Қайтарылатын мән {params[number=1.2.2;position=prefix;anchor=mllib-lib-reference-get_internal_networks-payloads]}

Жобаның стандартты желілерінің тізімі. Тізімнің әрбір элементі ID-ді, атауды, [SDN](/kz/networks/vnet/concepts/sdn) және желінің басқа параметрлерін қамтиды.

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.2.3;position=prefix;anchor=mllib-lib-reference-get_internal_networks-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
get_internal_networks(**kwargs
                     ) -> List[mlplatform_client.serializers.gateway.NetworkOut]
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін рұқсат токенінің мәні Python скриптінің мысалында көрсетілген.

production-ортада жұмыс істегенде токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../lib-authz).

</err>

1. [Кітапхананы орнатыңыз](../lib-install), егер бұл әлі жасалмаса.
1. [Рұқсат токенін жасаңыз](../lib-authz), оған `Администратор` рөлін беріп, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   # Авторизоваться в библиотеке по токену доступа
   REFRESH_TOKEN = '<значение токена доступа>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   # Получить и вывести на экран список всех стандартных сетей
   networks = mlp.get_internal_networks()
   print(networks)
   ```

   Сәтті орындалса, барлық қолжетімді стандартты желілер туралы ақпарат шығарылады. Шығыстың бір бөлігінің мысалы:

   ```txt
    [
    ---------------
    Network Info:
    ---------------
    id: 1996dbe9-XXXX
    name: first_net
    admin_state_up: True
    created_at: 2024-05-18 14:57:35+00:00
    updated_at: 2024-06-18 12:58:47+00:00
    sdn: neutron
    external: False, 
    ---------------
    Network Info:
    ---------------
    id: 2a443a80-XXXX
    name: second_net
    admin_state_up: True
    created_at: 2023-12-11 06:59:00+00:00
    updated_at: 2023-12-11 12:32:24+00:00
    sdn: neutron
    external: False, 
    # конец фрагмента
   ```
</details>

## get_external_networks {params[number=1.3;position=prefix;anchor=mllib-lib-reference-get_external_networks]}

Жобада қолжетімді барлық [сыртқы желілердің](/kz/networks/vnet/concepts/net-types#vnet-net-types-external-net) тізімін алу.

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../lib-authz).

### Әдіс аргументтері {params[number=1.3.1;position=prefix;anchor=mllib-lib-reference-get_external_networks-arguments]}

Аргументтер жоқ.

### Қайтарылатын мән {params[number=1.3.2;position=prefix;anchor=mllib-lib-reference-get_external_networks-payloads]}

Жобаның сыртқы желілерінің тізімі. Тізімнің әрбір элементі ID-ді, атауды, [SDN](/kz/networks/vnet/concepts/sdn) және желінің басқа параметрлерін қамтиды.

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.3.3;position=prefix;anchor=mllib-lib-reference-get_external_networks-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
get_external_networks(**kwargs
                     ) -> List[mlplatform_client.serializers.gateway.NetworkOut]
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін рұқсат токенінің мәні Python скриптінің мысалында көрсетілген.

production-ортада жұмыс істегенде токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../lib-authz).

</err>

1. [Кітапхананы орнатыңыз](../lib-install), егер бұл әлі жасалмаса.
1. [Рұқсат токенін жасаңыз](../lib-authz), оған `Администратор` рөлін беріп, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   # Авторизоваться в библиотеке по токену доступа
   REFRESH_TOKEN = '<значение токена доступа>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   # Получить и вывести на экран список всех внешних сетей
   ext_networks = mlp.get_external_networks()
   print(ext_networks)
   ```

   Сәтті орындалса, барлық қолжетімді сыртқы желілер туралы ақпарат шығарылады. Шығыс мысалы:

   ```txt
    [
    ---------------
    Network Info:
    ---------------
    id: 298117ae-XXXX
    name: ext-net
    admin_state_up: True
    created_at: 2017-03-27 13:50:05+00:00
    updated_at: 2024-03-29 13:25:58+00:00
    sdn: neutron
    external: True]
   ```
</details>

## create_jupyter_hub {params[number=1.4;position=prefix;anchor=mllib-lib-reference-create_jupyter_hub]}

JupyterHub инстансын жасау.

<info>



Cloud ML Platform аясында JupyterHub инстансы ML-модельдерді әзірлеу және оқыту үшін пайдаланылады.

</info>

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../lib-authz).

### Әдіс аргументтері {params[number=1.4.1;position=prefix;anchor=mllib-lib-reference-create_jupyter_hub-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`instance_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">JupyterHub инстансының атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`domain_name`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстанстың домендік атауы. Егер көрсетілмесе, автоматты түрде жасалады.

Домендік атауға қойылатын талаптар:

- ең үлкен ұзындығы — 63 таңба;
- тек цифрларды, кіші латын әріптерін және `.`, `-` арнайы таңбаларын қамтуы мүмкін;
- `-` арнайы таңбасымен басталмауы және аяқталмауы тиіс</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`jh_admin_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстанс әкімшісінің логині</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`jh_admin_password`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстанс әкімшісінің құпиясөзі.

Құпиясөзге қойылатын талаптар:

- кемінде 8 таңбадан тұруы тиіс;
- тек цифрларды, `!`,`#`,`$`,`%`,`&`,`(`,`)`,`*`,`+`,`,`,`.`,`:`,`;`,`<`,`=`,`>`,`?`,`@`,`[`,`]`,`^`,`_`,`{`,<code>&#124;</code>,`}`,`~`,`-` арнайы таңбаларын, сондай-ақ бас және кіші латын әріптерін қамтуы мүмкін</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстанс ВМ-ын жасауға арналған конфигурация шаблонының идентификаторы.

Конфигурация шаблондарының тізімін және олардың идентификаторларын [get_flavors](#mllib-lib-reference-get_flavors) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`List[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстанс дискілерінің тізімі.

Әрбір диск `MLPlatformVolumeIn` класының объектісімен сипатталады, оның өрістері:

- `size`: диск көлемі, ГБ (түрі `int`).
- `volume_type`: [диск түрі](/kz/computing/iaas/concepts/data-storage/disk-types). Рұқсат етілген мәндер — `VolumeType.ceph_ssd` және `VolumeType.high_iops`.
- `availability_zone`: [қолжетімділік аймағы](/kz/start/concepts/architecture#architecture-az). Рұқсат етілген мәндер — `AvailabilityZone.GZ1` және `AvailabilityZone.MS1`.

<warn>



Тек бір дискісі бар JupyterHub инстанстарына қолдау көрсетіледі.

</warn>

Диск сипаттамасының мысалы:

```python
MLPlatformVolumeIn(
    size=50,
    volume_type=VolumeType.ceph_ssd,
    availability_zone=AvailabilityZone.MS1)
```</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`networks`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`MLPlatformNetworkIn`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстанс қосылатын желі.

Желі `network_id` өрісі бар `MLPlatformVolumeIn` класының объектісімен сипатталады, бұл өріс желі идентификаторын қамтиды. Жобаның стандартты және сыртқы желілерінің тізімдерін және олардың идентификаторларын [get_internal_networks](#mllib-lib-reference-get_internal_networks) және [get_external_networks](#mllib-lib-reference-get_external_networks) әдістері арқылы алуға болады.

Желі сипаттамасының мысалы:

```python
MLPlatformNetworkIn(network_id="net-12345")
```</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3fs_bucket`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстансқа қосылатын бакет атауы.

Егер жоқ бакет атауы көрсетілсе, көрсетілген атаумен жаңа бакет жасалады.

Жаңа бакет атауына қойылатын талаптар:

- тұтастай алғанда VK Object Storage сервисі үшін бірегей болуы тиіс (тек жоба шегінде ғана емес);
- 4-тен 63-ке дейін таңбаны қамтуы тиіс;
- тек цифрларды, кіші латын әріптерін және `.`, `-` арнайы таңбаларын қамтуы мүмкін;
- тек кіші латын әріптерімен немесе цифрлармен басталып, солармен аяқталуы тиіс</p></td>
</tr>
</tbody>
</table>

### Қайтарылатын мән {params[number=1.4.2;position=prefix;anchor=mllib-lib-reference-create_jupyter_hub-payloads]}

Жасалған JupyterHub инстансы туралы ақпараты бар `VmDetailInfo` класының объектісі.

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.4.3;position=prefix;anchor=mllib-lib-reference-create_jupyter_hub-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
create_jupiter_hub(instance_name: str,
                   domain_name: Optional[str] = None,
                   jh_admin_name: str,
                   jh_admin_password: str,
                   flavor: str, 
                   volumes: List[mlplatform_client.serializers.gateway.MLPlatformVolumeIn],
                   networks: mlplatform_client.serializers.gateway.MLPlatformNetworkIn,
                   s3fs_bucket: Optional[str] = None,
                   **kwargs
                  ) -> mlplatform_client.serializers.gateway.VmDetailInfo
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін рұқсат токенінің мәні Python скриптінің мысалында көрсетілген.

production-ортада жұмыс істегенде токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../lib-authz).

</err>

1. [Кітапхананы орнатыңыз](../lib-install), егер бұл әлі жасалмаса.
1. [Рұқсат токенін жасаңыз](../lib-authz), оған `Администратор` рөлін беріп, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform
   from mlplatform_client.serializers.gateway import MLPlatformVolumeIn, MLPlatformNetworkIn, VolumeType, AvailabilityZone

   # Авторизоваться в библиотеке по токену доступа
   REFRESH_TOKEN = '<значение токена доступа>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   # Получить ID одного из шаблонов конфигурации в списке доступных
   flavors = mlp.get_flavors()
   FLAVOR_ID = flavors[0].id

   # Получить ID одной из стандартных сетей в списке доступных
   networks = mlp.get_internal_networks()
   NETWORK_ID = networks[0].id

   # Создать инстанс JupyterHub
   jh = mlp.create_jupyter_hub(
       instance_name="jh-test",
       jh_admin_name="admin",
       jh_admin_password="Admin123@",
       flavor=FLAVOR_ID,
       s3fs_bucket=<имя бакета>,  # Опционально
       volumes=[MLPlatformVolumeIn(
           size=50,
           volume_type=VolumeType.ceph_ssd,
           availability_zone=AvailabilityZone.MS1,
       )],
       networks=MLPlatformNetworkIn(
           network_id=NETWORK_ID,
       )
    )
    print(jh)

   ```

   Сәтті орындалса, жасалып жатқан JupyterHub инстансы туралы ақпарат шығарылады. Шығыс мысалы:

   ```txt
    ---------------
    Jupyter Hub Detail Info:
    ---------------
    id: 6178700a-XXXX
    name: jh-test
    status: CREATING
    flavor_id: 00bbf595-XXXX
    created_dt: 2024-08-01T09:28:44.221252Z
    public_ip: None
    private_ip: None
    domain_name: None
    status_reason: None
    instance_type: JUPYTERHUB
    mlflow_jh_instance_id: None
    mlflow_deploy_instance_id: None
    jh_admin_name: admin
    availability_zone: MS1
    volumes: [
    ---------------
        name: None
        size: 50
        volume_type: ceph-ssd
        imageRef: None
        availability_zone: MS1
        cinder_id: None]
   ```

   `create_jupyter_hub` әдісі шақырылғаннан кейін инстанс жасау процесінде болады, сондықтан кейбір параметрлер анықталмайды, мысалы: домендік атау және IP мекенжайы.
</details>

## attach_s3_bucket_to_jh {params[number=1.5;position=prefix;anchor=mllib-lib-reference-attach_s3_bucket_to_jh]}

Бакетті JupyterHub инстансына қосу.

<info>



Бір инстансқа тек бір бакетті ғана қосуға болады.

</info>

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../lib-authz).

### Әдіс аргументтері {params[number=1.5.1;position=prefix;anchor=mllib-lib-reference-attach_s3_bucket_to_jh-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`jh_id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">JupyterHub инстансының идентификаторы.

Cloud ML Platform-тың барлық инстанстарының тізімін және олардың идентификаторларын [get_all_instances_info](#mllib-lib-reference-get_all_instances_info) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`s3fs_bucket`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстансқа қосылатын бакет атауы.

Егер жоқ бакет атауы көрсетілсе, көрсетілген атаумен жаңа бакет жасалады.

Жаңа бакет атауына қойылатын талаптар:

- тұтастай алғанда VK Object Storage сервисі үшін бірегей болуы тиіс (тек жоба шегінде ғана емес);
- 4-тен 63-ке дейін таңбаны қамтуы тиіс;
- тек цифрларды, кіші латын әріптерін және `.`, `-` арнайы таңбаларын қамтуы мүмкін;
- тек кіші латын әріптерімен немесе цифрлармен басталып, солармен аяқталуы тиіс</p></td>
</tr>
</tbody>
</table>

### Қайтарылатын мән {params[number=1.5.2;position=prefix;anchor=mllib-lib-reference-attach_s3_bucket_to_jh-payloads]}

Қайтарылатын мән жоқ.

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.5.3;position=prefix;anchor=mllib-lib-reference-attach_s3_bucket_to_jh-signatures]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
attach_s3_bucket_to_jh(
                       jh_id: str,
                       s3fs_bucket: str,
                       **kwargs
                      ) -> None
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін рұқсат токенінің мәні Python скриптінің мысалында көрсетілген.

production-ортада жұмыс істегенде токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../lib-authz).

</err>

1. [Кітапхананы орнатыңыз](../lib-install), егер бұл әлі жасалмаса.
1. [Рұқсат токенін жасаңыз](../lib-authz), оған `Администратор` рөлін беріп, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   # Авторизоваться в библиотеке по токену доступа
   REFRESH_TOKEN = '<значение токена доступа>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   # Подключить бакет 
   mlp.attach_s3_bucket_to_jh(jh_id=<ID инстанса JupyterHub>,
                              s3fs_bucket="jh-bucket-1234")
   ```

   Қосылған бакет көрсетілген идентификаторы бар JupyterHub инстансында `/shared/s3fs` бумасы ретінде қолжетімді болады.
</details>

## create_mlflow {params[number=1.6;position=prefix;anchor=mllib-lib-reference-create_mlflow]}

Бар JupyterHub инстансына қосылған MLflow инстансын жасау.

<info>



Cloud ML Platform аясында MLflow инстансы ML-модельдерді және олардың параметрлерін сақтау үшін пайдаланылады.

</info>

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../lib-authz).

### Әдіс аргументтері {params[number=1.6.1;position=prefix;anchor=mllib-lib-reference-create_mlflow-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`instance_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MLflow инстансының атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`jh_id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MLflow инстансы қосылатын бар JupyterHub инстансының идентификаторы.

Cloud ML Platform-тың барлық инстанстарының тізімін және олардың идентификаторларын [get_all_instances_info](#mllib-lib-reference-get_all_instances_info) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`domain_name`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстанстың домендік атауы. Егер көрсетілмесе, автоматты түрде жасалады.

Домендік атауға қойылатын талаптар:

- ең үлкен ұзындығы — 63 таңба;
- тек цифрларды, кіші латын әріптерін және `.`, `-` арнайы таңбаларын қамтуы мүмкін;
- `-` арнайы таңбасымен басталмауы және аяқталмауы тиіс</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстанс ВМ-ын жасауға арналған конфигурация шаблонының идентификаторы.

Конфигурация шаблондарының тізімін және олардың идентификаторларын [get_flavors](#mllib-lib-reference-get_flavors) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`List[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстанс дискілерінің тізімі.

Әрбір диск `MLPlatformVolumeIn` класының объектісімен сипатталады, оның өрістері:

- `size`: диск көлемі, ГБ (түрі `int`).
- `volume_type`: [диск түрі](/kz/computing/iaas/concepts/data-storage/disk-types). Рұқсат етілген мәндер — `VolumeType.ceph_ssd` және `VolumeType.high_iops`.
- `availability_zone`: [қолжетімділік аймағы](/kz/start/concepts/architecture#architecture-az). Рұқсат етілген мәндер — `AvailabilityZone.GZ1` және `AvailabilityZone.MS1`.

<warn>



Тек бір дискісі бар MLflow инстанстарына қолдау көрсетіледі.

</warn>

Диск сипаттамасының мысалы:

```python
MLPlatformVolumeIn(
    size=50,
    volume_type=VolumeType.ceph_ssd,
    availability_zone=AvailabilityZone.MS1)
```</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`networks`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`MLPlatformNetworkIn`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстанс қосылатын желі. Ол MLflow инстансы қосылатын JupyterHub инстансының желісімен сәйкес келуі тиіс.

Желі `network_id` өрісі бар `MLPlatformVolumeIn` класының объектісімен сипатталады, бұл өріс желі идентификаторын қамтиды. Жобаның стандартты және сыртқы желілерінің тізімдерін және олардың идентификаторларын [get_internal_networks](#mllib-lib-reference-get_internal_networks) және [get_external_networks](#mllib-lib-reference-get_external_networks) әдістері арқылы алуға болады.

Желі сипаттамасының мысалы:

```python
MLPlatformNetworkIn(network_id="net-12345")
```</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`is_mlflow_demo_mode`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`bool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MLflow инстансын демо режимінде жасау:

- `True` — инстанс демо режимінде жасалады. Инстанс ВМ-ында жергілікті SQLite дерекқоры жасалады.
- `False` — инстанс PRO режимінде жасалады. [Cloud Databases](/kz/dbs/dbaas) сервисінде MLflow инстансында қолжетімді PostgreSQL дерекқоры жасалады.

Әдепкі мәні: `True`.

<warn>



ML-модельдерді және олардың нәтижелерін сақтау үшін демо режимін функционалмен танысу мақсатында ғана пайдалану ұсынылады

</warn></p></td>
</tr>
</tbody>
</table>

### Қайтарылатын мән {params[number=1.6.2;position=prefix;anchor=mllib-lib-reference-create_mlflow-payloads]}

Жасалған MLflow инстансы туралы ақпараты бар `VmDetailInfo` класының объектісі.

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.6.3;position=prefix;anchor=mllib-lib-reference-create_mlflow-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
create_mlflow(instance_name: str,
              jh_id: str,
              domain_name: Optional[str] = None,              
              flavor: str,
              volumes: List[mlplatform_client.serializers.gateway.MLPlatformVolumeIn],
              networks: mlplatform_client.serializers.gateway.MLPlatformNetworkIn,
              is_mlflow_demo_mode: bool = True,
              **kwargs
             ) -> mlplatform_client.serializers.gateway.VmDetailInfo
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін рұқсат токенінің мәні Python скриптінің мысалында көрсетілген.

production-ортада жұмыс істегенде токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../lib-authz).

</err>

1. [Кітапхананы орнатыңыз](../lib-install), егер бұл әлі жасалмаса.
1. [Рұқсат токенін жасаңыз](../lib-authz), оған `Администратор` рөлін беріп, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform
   from mlplatform_client.serializers.gateway import MLPlatformVolumeIn, MLPlatformNetworkIn, VolumeType, AvailabilityZone

   # Авторизоваться в библиотеке по токену доступа
   REFRESH_TOKEN = '<значение токена доступа>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   # Получить ID одного из шаблонов конфигурации в списке доступных
   flavors = mlp.get_flavors()
   FLAVOR_ID = flavors[0].id

   # Получить ID одной из стандартных сетей в списке доступных
   networks = mlp.get_internal_networks()
   NETWORK_ID = networks[0].id

   # Создать инстанс MLflow
   mlflow = mlp.create_mlflow(
       instance_name="mlflow-test",
       jh_id="6178700a-ХХХХ", # Инстанс JupyterHub уже должен быть создан
       flavor=FLAVOR_ID,
       volumes=[MLPlatformVolumeIn(
           size=30,
           volume_type=VolumeType.ceph_ssd,
           availability_zone=AvailabilityZone.MS1,
       )],
       networks=MLPlatformNetworkIn(
           network_id=NETWORK_ID,
       ),
       is_mlflow_demo_mode=True
   )
   print(mlflow)
   ```

   Сәтті орындалса, жасалып жатқан MLflow инстансы туралы ақпарат шығарылады. Шығыс мысалы:

   ```txt
    ---------------
    MLflow Detail Info:
    ---------------
    id: f8258286-ХХХХ
    name: mlflow-test
    status: CREATING
    flavor_id: 1b624937-ХХХХ
    created_dt: 2024-08-02T11:02:27.752687Z
    public_ip: None
    private_ip: None
    domain_name: None
    status_reason: None
    instance_type: MLFLOW
    mlflow_jh_instance_id: 6178700a-ХХХХ
    mlflow_deploy_instance_id: None
    jh_admin_name: jh_default_admin
    availability_zone: MS1
    volumes: [
    ---------------
        name: None
        size: 30
        volume_type: ceph-ssd
        imageRef: None
        availability_zone: MS1
        cinder_id: None]
   ```

   `create_mlflow` әдісі шақырылғаннан кейін инстанс жасау процесінде болады, сондықтан кейбір параметрлер анықталмайды, мысалы: домендік атау және IP мекенжайы.
</details>

## create_deploy {params[number=1.7;position=prefix;anchor=mllib-lib-reference-create_deploy]}

Бар MLflow немесе [MLflow Standalone](../../concepts/mlflow-modes#mlplatform-standalone) инстансына қосылған MLflow Deploy инстансын жасау.

<info>



Cloud ML Platform аясында MLflow Deploy инстансы онда ML-модельдерді өрістету үшін пайдаланылады.

</info>

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../lib-authz).

### Әдіс аргументтері {params[number=1.7.1;position=prefix;anchor=mllib-lib-reference-create_deploy-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`instance_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MLflow Deploy инстансының атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mlflow_id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MLflow Deploy инстансы қосылатын бар MLflow немесе [MLflow Standalone](../../concepts/mlflow-modes#mlplatform-standalone) инстансының идентификаторы.

Cloud ML Platform-тың барлық инстанстарының тізімін және олардың идентификаторларын [get_all_instances_info](#mllib-lib-reference-get_all_instances_info) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`username`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">JupyterHub инстансы немесе [MLflow Standalone](../../concepts/mlflow-modes#mlplatform-standalone) әкімшісінің логині</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`password`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">JupyterHub инстансы немесе [MLflow Standalone](../../concepts/mlflow-modes#mlplatform-standalone) әкімшісінің құпиясөзі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`domain_name`

(міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстанстың домендік атауы. Егер көрсетілмесе, автоматты түрде жасалады.

Домендік атауға қойылатын талаптар:

- ең үлкен ұзындығы — 63 таңба;
- тек цифрларды, кіші латын әріптерін және `.`, `-` арнайы таңбаларын қамтуы мүмкін;
- `-` арнайы таңбасымен басталмауы және аяқталмауы тиіс</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстанс ВМ-ын жасауға арналған конфигурация шаблонының идентификаторы.

Конфигурация шаблондарының тізімін және олардың идентификаторларын [get_flavors](#mllib-lib-reference-get_flavors) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`volumes`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`List[MLPlatformVolumeIn]`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстанс дискілерінің тізімі.

Әрбір диск `MLPlatformVolumeIn` класының объектісімен сипатталады, оның өрістері:

- `size`: диск көлемі, ГБ (түрі `int`).
- `volume_type`: [диск түрі](/kz/computing/iaas/concepts/data-storage/disk-types). Рұқсат етілген мәндер — `VolumeType.ceph_ssd` және `VolumeType.high_iops`.
- `availability_zone`: [қолжетімділік аймағы](/kz/start/concepts/architecture#architecture-az). Рұқсат етілген мәндер — `AvailabilityZone.GZ1` және `AvailabilityZone.MS1`.

<warn>



Тек бір дискісі бар MLflow Deploy инстанстарына қолдау көрсетіледі.

</warn>

Диск сипаттамасының мысалы:

```python
MLPlatformVolumeIn(
    size=50,
    volume_type=VolumeType.ceph_ssd,
    availability_zone=AvailabilityZone.MS1)
```</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`networks`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`MLPlatformNetworkIn`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инстанс қосылатын желі. Ол MLflow Deploy инстансы қосылатын JupyterHub немесе [MLflow Standalone](../../concepts/mlflow-modes#mlplatform-standalone) инстансының желісімен сәйкес келуі тиіс.

Желі `network_id` өрісі бар `MLPlatformVolumeIn` класының объектісімен сипатталады, бұл өріс желі идентификаторын қамтиды. Жобаның стандартты және сыртқы желілерінің тізімдерін және олардың идентификаторларын [get_internal_networks](#mllib-lib-reference-get_internal_networks) және [get_external_networks](#mllib-lib-reference-get_external_networks) әдістері арқылы алуға болады.

Желі сипаттамасының мысалы:

```python
MLPlatformNetworkIn(network_id="net-12345")
```</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`is_mlflow_demo_mode`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`bool`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MLflow Deploy инстансын демо режимінде жасау:

- `True` — инстанс демо режимінде жасалады.
- `False` — инстанс PRO режимінде жасалады.

Әдепкі мәні: `True`.

<warn>



MLflow Deploy инстансының жұмыс режимі ол қосылатын MLflow немесе [MLflow Standalone](../../concepts/mlflow-modes#mlplatform-standalone) инстансының жұмыс режимімен сәйкес келуі тиіс.

</warn></p></td>
</tr>
</tbody>
</table>

### Қайтарылатын мән {params[number=1.7.2;position=prefix;anchor=mllib-lib-reference-create_deploy-arguments-payloads]}

Жасалған MLflow Deploy инстансы туралы ақпараты бар `VmDetailInfo` класының объектісі.

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.7.3;position=prefix;anchor=mllib-lib-reference-create_deploy-arguments-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
create_deploy(instance_name: str,
              mlflow_id: str, 
              username: str, 
              password: str, 
              domain_name: Optional[str] = None, 
              flavor: str, 
              volumes: List[mlplatform_client.serializers.gateway.MLPlatformVolumeIn], 
              networks: mlplatform_client.serializers.gateway.MLPlatformNetworkIn, 
              is_mlflow_demo_mode: bool = True, 
              **kwargs
              ) -> mlplatform_client.serializers.gateway.VmDetailInfo
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін рұқсат токенінің мәні Python скриптінің мысалында көрсетілген.

production-ортада жұмыс істегенде токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../lib-authz).

</err>

1. [Кітапхананы орнатыңыз](../lib-install), егер бұл әлі жасалмаса.
1. [Рұқсат токенін жасаңыз](../lib-authz), оған `Администратор` рөлін беріп, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform
   from mlplatform_client.serializers.gateway import MLPlatformVolumeIn, MLPlatformNetworkIn, VolumeType, AvailabilityZone

   # Авторизоваться в библиотеке по токену доступа
   REFRESH_TOKEN = '<значение токена доступа>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   # Получить ID одного из шаблонов конфигурации в списке доступных
   flavors = mlp.get_flavors()
   FLAVOR_ID = flavors[0].id

   # Получить ID одной из стандартных сетей в списке доступных
   networks = mlp.get_internal_networks()
   NETWORK_ID = networks[0].id

   # Создать инстанс MLflow Deploy
   mlflow_deploy = mlp.create_deploy(
       instance_name="mlflow-deploy-test",
       mlflow_id="f8258286-ХХХХ", # Инстанс MLflow уже должен быть создан
       username="admin",
       password="Admin123@",
       flavor=FLAVOR_ID,
       volumes=[MLPlatformVolumeIn(
           size=30,
           volume_type=VolumeType.ceph_ssd,
           availability_zone=AvailabilityZone.MS1,
       )],
       networks=MLPlatformNetworkIn(
           network_id=NETWORK_ID,
       ),
       is_mlflow_demo_mode=True
   )
   print(mlflow_deploy)
   ```

   Сәтті орындалса, жасалып жатқан MLflow Deploy инстансы туралы ақпарат шығарылады. Шығыс мысалы:

   ```txt
    ---------------
    MLflow Deploy Detail Info:
    ---------------
    id: b27fdd89-XXXX
    name: mlflow-deploy-test
    status: CREATING
    flavor_id: 1b624937-XXXX
    created_dt: 2024-08-05T08:48:45.698165Z
    public_ip: None
    private_ip: None
    domain_name: None
    status_reason: None
    instance_type: DEPLOY
    mlflow_jh_instance_id: None
    mlflow_deploy_instance_id: f8258286-XXXX
    jh_admin_name: admin
    availability_zone: MS1
    volumes: [
    ---------------
        name: None
        size: 30
        volume_type: ceph-ssd
        imageRef: None
        availability_zone: MS1
        cinder_id: None]

   ```

   `create_deploy` әдісі шақырылғаннан кейін инстанс жасау процесінде болады, сондықтан кейбір параметрлер анықталмайды, мысалы: домендік атау және IP мекенжайы.
</details>

## get_all_instances_info {params[number=1.8;position=prefix;anchor=mllib-lib-reference-get_all_instances_info]}

Cloud ML Platform-тың барлық инстанстарының тізімін алу: JupyterHub, MLflow және MLflow Deploy.

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../lib-authz).

### Әдіс аргументтері {params[number=1.8.1;position=prefix;anchor=mllib-lib-reference-get_all_instances_info-arguments]}

Аргументтер жоқ.

### Қайтарылатын мән {params[number=1.8.2;position=prefix;anchor=mllib-lib-reference-get_all_instances_info-payloads]}

Жобада бар барлық JupyterHub, MLflow және MLflow Deploy инстанстары туралы ақпараты бар `VmDetailInfo` класы объектілерінің тізімі.

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.8.3;position=prefix;anchor=mllib-lib-reference-get_all_instances_info-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
get_all_instances_info(**kwargs
                      ) -> List[mlplatform_client.serializers.gateway.VmDetailInfo]
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін рұқсат токенінің мәні Python скриптінің мысалында көрсетілген.

production-ортада жұмыс істегенде токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../lib-authz).

</err>

1. [Кітапхананы орнатыңыз](../lib-install), егер бұл әлі жасалмаса.
1. [Рұқсат токенін жасаңыз](../lib-authz), оған `Администратор` рөлін беріп, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   # Авторизоваться в библиотеке по токену доступа
   REFRESH_TOKEN = '<значение токена доступа>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   # Получить и вывести на экран список всех инстансов Cloud ML Platform
   instances = mlp.get_all_instances_info()
   print(instances)
   ```

   Сәтті орындалса, жобада бар Cloud ML Platform-тың барлық инстанстары туралы ақпарат шығарылады. Шығыстың бір бөлігінің мысалы:

   ```txt
    ---------------
    Jupyter Hub Detail Info:
    ---------------
    id: 6178700a-ХХХХ
    name: jh-test
    status: RUNNING
    flavor_id: 00bbf595-ХХХХ
    created_dt: 2024-08-01T09:28:44.221252Z
    public_ip: None
    private_ip: 10.0.2.40
    domain_name: jh-test-mlp-ХХХХ.ml.msk.vkcs.cloud/jh
    status_reason: None
    instance_type: JUPYTERHUB
    mlflow_jh_instance_id: f8258286-ХХХХ
    mlflow_deploy_instance_id: None
    jh_admin_name: admin
    availability_zone: MS1
    volumes: [
    ---------------
        name: ml_platform_boot_volume
        size: 50
        volume_type: ceph-ssd
        imageRef: None
        availability_zone: MS1
        cinder_id: ba1b3d71-ХХХХ, 
    ---------------
        name: ml_platform_data_volume
        size: 50
        volume_type: ceph-ssd
        imageRef: None
        availability_zone: MS1
        cinder_id: d6ee2d16-ХХХХ],
    # конец фрагмента
    ```
</details>

## get_instance_info {params[number=1.9;position=prefix;anchor=mllib-lib-reference-get_instance_info]}

Cloud ML Platform (JupyterHub, MLflow, MLflow Deploy) инстансы туралы ақпаратты оның идентификаторы бойынша алу.

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../lib-authz).

### Әдіс аргументтері {params[number=1.9.1;position=prefix;anchor=mllib-lib-reference-get_instance_info-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`instance_id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Cloud ML Platform инстансының идентификаторы.

Cloud ML Platform-тың барлық инстанстарының тізімін және олардың идентификаторларын [get_all_instances_info](#mllib-lib-reference-get_all_instances_info) әдісі арқылы алуға болады</p></td>
</tr>
</tbody>
</table>

### Қайтарылатын мән {params[number=1.9.2;position=prefix;anchor=mllib-lib-reference-get_instance_info-payloads]}

Көрсетілген идентификаторы бар Cloud ML Platform инстансы туралы ақпараты бар `VmDetailInfo` класының объектісі.

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.9.3;position=prefix;anchor=mllib-lib-reference-get_instance_info-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
get_instance_info(instance_id: str,
                  **kwargs
                 ) -> mlplatform_client.serializers.gateway.VmDetailInfo
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін рұқсат токенінің мәні Python скриптінің мысалында көрсетілген.

production-ортада жұмыс істегенде токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../lib-authz).

</err>

1. [Кітапхананы орнатыңыз](../lib-install), егер бұл әлі жасалмаса.
1. [Рұқсат токенін жасаңыз](../lib-authz), оған `Администратор` рөлін беріп, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   # Авторизоваться в библиотеке по токену доступа
   REFRESH_TOKEN = '<значение токена доступа>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   # Получить список всех инстансов Cloud ML Platform
   instances = mlp.get_all_instances_info()

   # Получить и вывести на экран информацию о втором инстансе в списке
   INSTANCE_ID = instances[1].id
   instance_info = mlp.get_instance_info(instance_id=INSTANCE_ID)
   print(instance_info)
   ```

   Сәтті орындалса, көрсетілген идентификаторы бар инстанс туралы ақпарат шығарылады. Шығыс мысалы:

   ```txt
    ---------------
    Jupyter Hub Detail Info:
    ---------------
    id: 6178700a-ХХХХ
    name: jh-test
    status: RUNNING
    flavor_id: 00bbf595-ХХХХ
    created_dt: 2024-08-01T09:28:44.221252Z
    public_ip: None
    private_ip: 10.0.2.40
    domain_name: jh-test-mlp-ХХХХ.ml.msk.vkcs.cloud/jh
    status_reason: None
    instance_type: JUPYTERHUB
    mlflow_jh_instance_id: f8258286-ХХХХ
    mlflow_deploy_instance_id: None
    jh_admin_name: admin
    availability_zone: MS1
    volumes: [
    ---------------
        name: ml_platform_boot_volume
        size: 50
        volume_type: ceph-ssd
        imageRef: None
        availability_zone: MS1
        cinder_id: ba1b3d71-ХХХХ, 
    ---------------
        name: ml_platform_data_volume
        size: 50
        volume_type: ceph-ssd
        imageRef: None
        availability_zone: MS1
        cinder_id: d6ee2d16-ХХХХ],
    ```
</details>

## delete_instance {params[number=1.10;position=prefix;anchor=mllib-lib-reference-delete_instance]}

Cloud ML Platform инстансын жою (JupyterHub, MLflow немесе MLflow Deploy).

Токеннің қажетті рөлі: `Администратор`. [Токен рөлдері туралы толығырақ](../lib-authz).

### Әдіс аргументтері {params[number=1.10.1;position=prefix;anchor=mllib-lib-reference-delete_instance-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`instance_id`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Cloud ML Platform инстансының идентификаторы.

Cloud ML Platform-тың барлық инстанстарының тізімін және олардың идентификаторларын [get_all_instances_info](#mllib-lib-reference-get_all_instances_info) әдісі арқылы алуға болады</p></td>
</tr>
</tbody>
</table>

### Қайтарылатын мән {params[number=1.10.2;position=prefix;anchor=mllib-lib-reference-delete_instance-payloads]}

Қайтарылатын мән жоқ.

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.10.3;position=prefix;anchor=mllib-lib-reference-delete_instance-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
delete_instance(instance_id: str,
                **kwargs
               ) -> None
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін рұқсат токенінің мәні Python скриптінің мысалында көрсетілген.

production-ортада жұмыс істегенде токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../lib-authz).

</err>

1. [Кітапхананы орнатыңыз](../lib-install), егер бұл әлі жасалмаса.
1. [Рұқсат токенін жасаңыз](../lib-authz), оған `Администратор` рөлін беріп, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   # Авторизоваться в библиотеке по токену доступа
   REFRESH_TOKEN = '<значение токена доступа>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   # Получить и вывести на экран список всех инстансов Cloud ML Platform
   instances = mlp.get_all_instances_info()
   print(instances)

   # Удалить первый инстанс в списке
   INSTANCE_ID = instances[0].id
   mlp.delete_instance(instance_id=INSTANCE_ID)

   # Получить и вывести на экран список инстансов еще раз для проверки
   instances = mlp.get_all_instances_info()
   print(instances)
   ```

   Cloud ML Platform инстанстарының тізімі екі рет шығарылады:

   - жоюға дейінгі инстанстар тізімі;
   - жойғаннан кейінгі инстанстар тізімі.

   Сәтті орындалса, екінші тізімде жойылған инстанс болмайды.
</details>

## create_deployment {params[number=1.11;position=prefix;anchor=mllib-lib-reference-create_deployment]}

Қашықтағы ML-модельді өрістетуді жасау.

<info>



Өрістету ішінде оралған ML-моделі бар Docker контейнері ретінде жасалады және MLflow Deploy инстансында іске қосылады. Контейнерге қолжеткізу REST API арқылы қамтамасыз етіледі.

</info>

Токеннің қажетті рөлі: `Пользователь` немесе `Администратор`. [Токен рөлдері туралы толығырақ](../lib-authz).

### Әдіс аргументтері {params[number=1.11.1;position=prefix;anchor=mllib-lib-reference-create_deployment-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`deploy_server_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қашықтағы ML-модель өрістетілетін MLflow Deploy инстансының атауы.

Cloud ML Platform-тың барлық инстанстарының тізімін және олардың атауларын [get_all_instances_info](#mllib-lib-reference-get_all_instances_info) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`deployment_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қашықтағы ML-модель өрістетуінің атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`model_uri`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MLflow инстансының артефакттар қоймасындағы ML-модельдің URI-і</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`username`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MLflow Deploy инстансы байланыстырылған JupyterHub инстансы немесе [MLflow Standalone](../../concepts/mlflow-modes#mlplatform-standalone) әкімшісінің логині</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`password`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MLflow Deploy инстансы байланыстырылған JupyterHub инстансы немесе [MLflow Standalone](../../concepts/mlflow-modes#mlplatform-standalone) әкімшісінің құпиясөзі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`model_username`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қашықтағы ML-модель әдістеріне, яғни [predict_model](#mllib-lib-reference-predict_model) және [ping_model](#mllib-lib-reference-ping_model) әдістеріне қол жеткізуге арналған пайдаланушы логині</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`model_password`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қашықтағы ML-модель әдістеріне қол жеткізуге арналған пайдаланушы құпиясөзі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`port_out`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`int`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қашықтағы ML-модель қолжетімді болатын MLflow Deploy инстансының порты.

Егер `None` мәні көрсетілсе, 62000–65000 диапазонындағы бірінші бос порт таңдалады</p></td>
</tr>
</tbody>
</table>

### Қайтарылатын мән {params[number=1.11.2;position=prefix;anchor=mllib-lib-reference-create_deployment-payloads]}

Жасалған ML-модель өрістетуі туралы ақпараты бар `DeployOut` класының объектісі: оның атауы, мәртебесі және басқа параметрлері.

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.11.3;position=prefix;anchor=mllib-lib-reference-create_deployment-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
create_deployment(deploy_server_name: str,
                  deployment_name: str, 
                  model_uri: str, 
                  username: str, 
                  password: str, 
                  model_username: str, 
                  model_password: str, 
                  port_out: int = None, 
                  **kwargs
                 ) -> mlplatform_client.serializers.deployment.DeployOut
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін рұқсат токенінің мәні Python скриптінің мысалында көрсетілген.

production-ортада жұмыс істегенде токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../lib-authz).

</err>

1. [Кітапхананы орнатыңыз](../lib-install), егер бұл әлі жасалмаса.
1. [Рұқсат токенін жасаңыз](../lib-authz), оған `Пользователь` рөлін беріп, егер бұл әлі жасалмаса.
1. Python скриптін орындап, рұқсат токені бойынша кітапханада авторизациядан өтіңіз:

   ```python
   from mlplatform_client import MLPlatform

   # Авторизоваться в библиотеке по токену доступа
   REFRESH_TOKEN = '<значение токена доступа>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   ```

1. [JupyterHub](../../jupyterhub/instructions/create) инстансын жасаңыз, егер бұл әлі жасалмаса.
1. [MLflow](../../mlflow/instructions/create) инстансын жасаңыз, егер бұл әлі жасалмаса.
1. ML-модельді жасап, оны оқытыңыз, егер бұл әлі жасалмаса.
1. [MLflow Deploy](../../deploymlflow/instructions/create) инстансын жасаңыз, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   # Создать развертывание ML-модели
   deployment = mlp.create_deployment(
       deploy_server_name="mlflow-deploy-test",
       deployment_name="test_deployment_1", 
       model_uri="mlflow-artifacts:/2/bc303eb8eXXXX/artifacts/model", 
       username="admin", 
       password="Admin123@", 
       model_username="user123", 
       model_password="Password123!",
       port_out = None
   )
   print(deployment)

   ```

   Сәтті орындалса, жасалған ML-модель өрістетуі туралы ақпарат шығарылады. Шығыс мысалы:

   ```txt
   2024-08-08 04:57:50,907 [ WARNING ]  Time-consuming operation was started, need to wait 2-3 mins or above

   ---------------
   Deployment Info:
   ---------------
   name: test_deployment_1
   status: running
   port: 62001
   image_tags: ['test_deployment_1_image:latest', 'test_deployment_image:latest']
   model_ref: https://jh-test-mlp-XXXX.ml.msk.vkcs.cloud/deploy/f27bd56d-XXXX/test_deployment_1
   predict_ref: https://jh-test-mlp-XXXX.ml.msk.vkcs.cloud/deploy/f27bd56d-XXXX/test_deployment_1/invocations
   ```

   Өрістетуді жасауға дайындық туралы — [MLflow Client көмегімен инстансты басқару](../../deploymlflow/how-to-guides/manage-mlflow-client) бөлімінде.
</details>

## list_deployments {params[number=1.12;position=prefix;anchor=mllib-lib-reference-list_deployments]}

MLflow Deploy инстансында қолжетімді барлық ML-модель өрістетулерінің тізімін алу.

Токеннің қажетті рөлі: `Пользователь` немесе `Администратор`. [Токен рөлдері туралы толығырақ](../lib-authz).

### Әдіс аргументтері {params[number=1.12.1;position=prefix;anchor=mllib-lib-reference-list_deployments-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`deploy_server_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MLflow Deploy инстансының атауы.

Cloud ML Platform-тың барлық инстанстарының тізімін және олардың атауларын [get_all_instances_info](#mllib-lib-reference-get_all_instances_info) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`username`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MLflow Deploy инстансы байланыстырылған JupyterHub инстансы немесе [MLflow Standalone](../../concepts/mlflow-modes#mlplatform-standalone) әкімшісінің логині</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`password`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MLflow Deploy инстансы байланыстырылған JupyterHub инстансы немесе [MLflow Standalone](../../concepts/mlflow-modes#mlplatform-standalone) әкімшісінің құпиясөзі</p></td>
</tr>
</tbody>
</table>

### Қайтарылатын мән {params[number=1.12.2;position=prefix;anchor=mllib-lib-reference-list_deployments-payloads]}

Көрсетілген инстанста қолжетімді ML-модель өрістетулері туралы ақпараты бар `DeployOut` класы объектілерінің тізімі: олардың атаулары, мәртебелері және басқа параметрлері.

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.12.3;position=prefix;anchor=mllib-lib-reference-list_deployments-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
list_deployments(deploy_server_name: str,
                 username: str,
                 password: str, 
                 **kwargs
                ) -> List[mlplatform_client.serializers.deployment.DeployOut]
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін рұқсат токенінің мәні Python скриптінің мысалында көрсетілген.

production-ортада жұмыс істегенде токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../lib-authz).

</err>

1. [Кітапхананы орнатыңыз](../lib-install), егер бұл әлі жасалмаса.
1. [Рұқсат токенін жасаңыз](../lib-authz), оған `Пользователь` рөлін беріп, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   # Авторизоваться в библиотеке по токену доступа
   REFRESH_TOKEN = '<значение токена доступа>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   # Получить и вывести на экран список развертываний ML-моделей
   deployments = mlp.list_deployments(
       deploy_server_name="mlflow-deploy-test", # Инстанс MLflow Deploy должен существовать
       username="admin", 
       password="Admin123@"
   )
   print(deployments)

   ```

   Сәтті орындалса, инстанста қолжетімді ML-модель өрістетулері туралы ақпараты бар тізім шығарылады. Шығыс мысалы:

   ```txt
   [
   ---------------
   Deployment Info:
   ---------------
   name: test_deployment_1
   status: running
   port: 62001
   image_tags: ['test_deployment_1_image:latest', 'test_deployment_image:latest']
   model_ref: https://jh-test-mlp-XXXX.ml.msk.vkcs.cloud/deploy/f27bd56d-XXXX/test_deployment_1
   predict_ref: https://jh-test-mlp-XXXX.ml.msk.vkcs.cloud/deploy/f27bd56d-XXXX/test_deployment_1/invocations, 
   ---------------
   Deployment Info:
   ---------------
   name: test_deployment
   status: running
   port: 62000
   image_tags: ['test_deployment_1_image:latest', 'test_deployment_image:latest']
   model_ref: 
   predict_ref: ]
   ```
</details>

## get_deployment {params[number=1.13;position=prefix;anchor=mllib-lib-reference-get_deployment]}

ML-модель өрістетуі туралы ақпаратты оның атауы бойынша алу.

Токеннің қажетті рөлі: `Пользователь` немесе `Администратор`. [Токен рөлдері туралы толығырақ](../lib-authz).

### Әдіс аргументтері {params[number=1.13.1;position=prefix;anchor=mllib-lib-reference-get_deployment-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`deploy_server_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MLflow Deploy инстансының атауы.

Cloud ML Platform-тың барлық инстанстарының тізімін және олардың атауларын [get_all_instances_info](#mllib-lib-reference-get_all_instances_info) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`deployment_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қашықтағы ML-модель өрістетуінің атауы.

Барлық өрістетулердің тізімін және олардың атауларын [list_deployments](#mllib-lib-reference-list_deployments) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`username`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MLflow Deploy инстансы байланыстырылған JupyterHub инстансы немесе [MLflow Standalone](../../concepts/mlflow-modes#mlplatform-standalone) әкімшісінің логині</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`password`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MLflow Deploy инстансы байланыстырылған JupyterHub инстансы немесе [MLflow Standalone](../../concepts/mlflow-modes#mlplatform-standalone) әкімшісінің құпиясөзі</p></td>
</tr>
</tbody>
</table>

### Қайтарылатын мән {params[number=1.13.2;position=prefix;anchor=mllib-lib-reference-get_deployment-payloads]}

Көрсетілген ML-модель өрістетуі туралы ақпараты бар `DeployOut` класының объектісі: оның атауы, мәртебесі және басқа параметрлері.

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.13.3;position=prefix;anchor=mllib-lib-reference-get_deployment-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
get_deployment(deploy_server_name: str,
               deployment_name: str, 
               username: str, 
               password: str, 
               **kwargs
              ) -> mlplatform_client.serializers.deployment.DeployOut
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін рұқсат токенінің мәні Python скриптінің мысалында көрсетілген.

production-ортада жұмыс істегенде токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../lib-authz).

</err>

1. [Кітапхананы орнатыңыз](../lib-install), егер бұл әлі жасалмаса.
1. [Рұқсат токенін жасаңыз](../lib-authz), оған `Пользователь` рөлін беріп, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   # Авторизоваться в библиотеке по токену доступа
   REFRESH_TOKEN = '<значение токена доступа>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   # Инстанс MLflow Deploy должен существовать и на нем должно быть доступно хотя бы одно развертывание

   # Получить список развертываний ML-моделей
   deployments = mlp.list_deployments(
       deploy_server_name="mlflow-deploy-test",
       username="admin", 
       password="Admin123@"
   )

   # Получить и вывести на экран информацию о первом развертывании в списке
   DEPLOYMENT_NAME = deployments[0].name
   deployment_info = mlp.get_deployment(
       deploy_server_name="mlflow-deploy-test",
       deployment_name=DEPLOYMENT_NAME,
       username="admin", 
       password="Admin123@"
   )
   print(deployment_info)

   ```

   Сәтті орындалса, көрсетілген MLflow Deploy инстансындағы тізімдегі бірінші ML-модель өрістетуі туралы ақпарат шығарылады. Шығыс мысалы:

   ```txt
   ---------------
   Deployment Info:
   ---------------
   name: test_deployment_1
   status: running
   port: 62001
   image_tags: ['test_deployment_1_image:latest', 'test_deployment_image:latest']
   model_ref: https://jh-test-mlp-XXXX.ml.msk.vkcs.cloud/deploy/f27bd56d-XXXX/test_deployment_1
   predict_ref: https://jh-test-mlp-XXXX.ml.msk.vkcs.cloud/deploy/f27bd56d-XXXX/test_deployment_1/invocations
   ```
</details>

## delete_deployment {params[number=1.14;position=prefix;anchor=mllib-lib-reference-delete_deployment]}

ML-модель өрістетуін жою.

Токеннің қажетті рөлі: `Пользователь` немесе `Администратор`. [Токен рөлдері туралы толығырақ](../lib-authz).

### Әдіс аргументтері {params[number=1.14.1;position=prefix;anchor=mllib-lib-reference-delete_deployment-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`deploy_server_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MLflow Deploy инстансының атауы.

Cloud ML Platform-тың барлық инстанстарының тізімін және олардың атауларын [get_all_instances_info](#mllib-lib-reference-get_all_instances_info) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`deployment_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ML-модель өрістетуінің атауы.

Барлық өрістетулердің тізімін және олардың атауларын [list_deployments](#mllib-lib-reference-list_deployments) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`username`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MLflow Deploy инстансы байланыстырылған JupyterHub инстансы немесе [MLflow Standalone](../../concepts/mlflow-modes#mlplatform-standalone) әкімшісінің логині</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`password`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">MLflow Deploy инстансы байланыстырылған JupyterHub инстансы немесе [MLflow Standalone](../../concepts/mlflow-modes#mlplatform-standalone) әкімшісінің құпиясөзі</p></td>
</tr>
</tbody>
</table>

### Қайтарылатын мән {params[number=1.14.2;position=prefix;anchor=mllib-lib-reference-delete_deployment-payloads]}

Қайтарылатын мән жоқ.

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.14.3;position=prefix;anchor=mllib-lib-reference-delete_deployment-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
delete_deployment(deploy_server_name: str,
                  deployment_name: str, 
                  username: str, 
                  password: str, 
                  **kwargs
                 ) -> None
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін рұқсат токенінің мәні Python скриптінің мысалында көрсетілген.

production-ортада жұмыс істегенде токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../lib-authz).

</err>

1. [Кітапхананы орнатыңыз](../lib-install), егер бұл әлі жасалмаса.
1. [Рұқсат токенін жасаңыз](../lib-authz), оған `Пользователь` рөлін беріп, егер бұл әлі жасалмаса.
1. Python скриптін орындаңыз:

   ```python
   from mlplatform_client import MLPlatform

   # Авторизоваться в библиотеке по токену доступа
   REFRESH_TOKEN = '<значение токена доступа>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)

   # Инстанс MLflow Deploy должен существовать и на нем должно быть доступно хотя бы одно развертывание

   # Получить и вывести на экран список развертываний ML-моделей
   deployments = mlp.list_deployments(
       deploy_server_name="mlflow-deploy-test",
       username="admin", 
       password="Admin123@" 
   )
   print(deployments)

   # Удалить первое развертывание в списке
   DEPLOYMENT_NAME = deployments[0].name
   mlp.delete_deployment(
       deploy_server_name="mlflow-deploy-test",
       deployment_name=DEPLOYMENT_NAME,
       username="admin", 
       password="Admin123@" 
   )

   # Повторно получить и вывести на экран список развертываний
   deployments_after_deletion = mlp.list_deployments(
       deploy_server_name="mlflow-deploy-test",
       username="admin", 
       password="Admin123@"
   )
   print(deployments_after_deletion)

   ```

   ML-модель өрістетулерінің тізімі екі рет шығарылады:

   - жоюға дейінгі өрістетулер тізімі;
   - жойғаннан кейінгі өрістетулер тізімі.

   Сәтті орындалса, екінші тізімде жойылған өрістету болмайды.
</details>

## ping_model {params[number=1.15;position=prefix;anchor=mllib-lib-reference-ping_model]}

Қашықтағы ML-модельдің жұмысқа дайындығын тексеру.

Токеннің қажетті рөлі: `Пользователь` немесе `Администратор`. [Токен рөлдері туралы толығырақ](../lib-authz).

### Әдіс аргументтері {params[number=1.15.1;position=prefix;anchor=mllib-lib-reference-ping_model-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`deploy_server_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ML-модель өрістетілген MLflow Deploy инстансының атауы.

Cloud ML Platform-тың барлық инстанстарының тізімін және олардың атауларын [get_all_instances_info](#mllib-lib-reference-get_all_instances_info) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`deployment_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қашықтағы ML-модель өрістетуінің атауы.

Барлық өрістетулердің тізімін және олардың атауларын [list_deployments](#mllib-lib-reference-list_deployments) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`model_username`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[create_deployment](#mllib-lib-reference-create_deployment) әдісін шақырғанда көрсетілген қашықтағы ML-модель әдістеріне қол жеткізуге арналған пайдаланушы логині</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`model_password`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[create_deployment](#mllib-lib-reference-create_deployment) әдісін шақырғанда көрсетілген қашықтағы ML-модель әдістеріне қол жеткізуге арналған пайдаланушы құпиясөзі</p></td>
</tr>
</tbody>
</table>

### Қайтарылатын мән {params[number=1.15.2;position=prefix;anchor=mllib-lib-reference-ping_model-payloads]}

Егер модель жұмысқа дайын болса, жаңа жолдың `\n` символы.

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.15.3;position=prefix;anchor=mllib-lib-reference-ping_model-signatures]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
ping_model(deploy_server_name: str,
           deployment_name: str, 
           model_username: str, 
           model_password: str, 
           **kwargs
          ) -> str
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін рұқсат токенінің мәні Python скриптінің мысалында көрсетілген.

production-ортада жұмыс істегенде токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../lib-authz).

</err>

1. [Кітапхананы орнатыңыз](../lib-install), егер бұл әлі жасалмаса.
1. [Рұқсат токенін жасаңыз](../lib-authz), оған `Пользователь` рөлін беріп, егер бұл әлі жасалмаса.
1. Python скриптін орындап, рұқсат токені бойынша кітапханада авторизациядан өтіңіз:

   ```python
   from mlplatform_client import MLPlatform

   # Авторизоваться в библиотеке по токену доступа
   REFRESH_TOKEN = '<значение токена доступа>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   ```

1. [JupyterHub](../../jupyterhub/instructions/create) инстансын жасаңыз, егер бұл әлі жасалмаса.
1. [MLflow](../../mlflow/instructions/create) инстансын жасаңыз, егер бұл әлі жасалмаса.
1. ML-модельді жасап, оны оқытыңыз, егер бұл әлі жасалмаса.
1. [MLflow Deploy](../../deploymlflow/instructions/create) инстансын жасаңыз, егер бұл әлі жасалмаса.
1. [create_deployment](#mllib-lib-reference-create_deployment) әдісі арқылы MLflow Deploy инстансында ML-модельді өрістетіңіз.
1. Python скриптін орындаңыз:

   ```python
   # Проверить готовность ML-модели к работе
   result = mlp.ping_model(deploy_server_name="mlflow-deploy-test", 
       deployment_name="test_deployment_1", 
       model_username="user123", 
       model_password="Password123!"
   )
   print(result)
   ```

   Сәтті орындалса, бос жол шығарылады.

   ML-модельді пайдалануға дайындық туралы — [MLflow Client көмегімен инстансты басқару](../../deploymlflow/how-to-guides/manage-mlflow-client) бөлімінде.
</details>

## predict_model {params[number=1.16;position=prefix;anchor=mllib-lib-reference-predict_model]}

Берілген кіріс деректері үшін ML-модельдің болжамын алу.

Токеннің қажетті рөлі: `Пользователь` немесе `Администратор`. [Токен рөлдері туралы толығырақ](../lib-authz).

### Әдіс аргументтері {params[number=1.16.1;position=prefix;anchor=mllib-lib-reference-predict_model-arguments]}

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`data`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Dict`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ML-модельге арналған кіріс деректері</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`deploy_server_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ML-модель өрістетілген MLflow Deploy инстансының атауы.

Cloud ML Platform-тың барлық инстанстарының тізімін және олардың атауларын [get_all_instances_info](#mllib-lib-reference-get_all_instances_info) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`deployment_name`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қашықтағы ML-модель өрістетуінің атауы.

Барлық өрістетулердің тізімін және олардың атауларын [list_deployments](#mllib-lib-reference-list_deployments) әдісі арқылы алуға болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`model_username`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[create_deployment](#mllib-lib-reference-create_deployment) әдісін шақырғанда көрсетілген қашықтағы ML-модель әдістеріне қол жеткізуге арналған пайдаланушы логині</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`model_password`

(міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`str`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[create_deployment](#mllib-lib-reference-create_deployment) әдісін шақырғанда көрсетілген қашықтағы ML-модель әдістеріне қол жеткізуге арналған пайдаланушы құпиясөзі</p></td>
</tr>
</tbody>
</table>

### Қайтарылатын мән {params[number=1.16.2;position=prefix;anchor=mllib-lib-reference-predict_model-payloads]}

Берілген кіріс деректері үшін `Dict[str, Any]` форматындағы ML-модель болжамы.

### Әдіс сигнатурасы және пайдалану мысалы {params[number=1.16.3;position=prefix;anchor=mllib-lib-reference-predict_model-signature]}

<details>
<summary>Әдіс сигнатурасы</summary>


```python
predict_model(data: Dict,
              deploy_server_name: str, 
              deployment_name: str, 
              model_username: str, 
              model_password: str, 
              **kwargs
             ) -> Dict[str, Any]
```
</details>

<details>
<summary>Әдісті пайдалану мысалы</summary>


<err>



Қарапайымдылық үшін рұқсат токенінің мәні Python скриптінің мысалында көрсетілген.

production-ортада жұмыс істегенде токендерді ашық түрде пайдаланбаңыз. Сезімтал деректермен жұмыс істеу үшін орта айнымалыларын, құпиялар қоймаларын немесе басқа құралдарды пайдаланыңыз. [Токендер туралы толығырақ](../lib-authz).

</err>

1. [Кітапхананы орнатыңыз](../lib-install), егер бұл әлі жасалмаса.
1. [Рұқсат токенін жасаңыз](../lib-authz), оған `Пользователь` рөлін беріп, егер бұл әлі жасалмаса.
1. Python скриптін орындап, рұқсат токені бойынша кітапханада авторизациядан өтіңіз:

   ```python
   from mlplatform_client import MLPlatform

   # Авторизоваться в библиотеке по токену доступа
   REFRESH_TOKEN = '<значение токена доступа>'
   mlp = MLPlatform(refresh_token=REFRESH_TOKEN)
   ```

1. [JupyterHub](../../jupyterhub/instructions/create) инстансын жасаңыз, егер бұл әлі жасалмаса.
1. [MLflow](../../mlflow/instructions/create) инстансын жасаңыз, егер бұл әлі жасалмаса.
1. ML-модельді жасап, оны оқытыңыз, егер бұл әлі жасалмаса.
1. [MLflow Deploy](../../deploymlflow/instructions/create) инстансын жасаңыз, егер бұл әлі жасалмаса.
1. [create_deployment](#mllib-lib-reference-create_deployment) әдісі арқылы MLflow Deploy инстансында ML-модельді өрістетіңіз.
1. Python скриптін орындаңыз:

   ```python
   # Определить входные данные для ML-модели
   data = {"inputs":[[0.045341,  0.050680,  0.060618,  0.031065,  0.028702, -0.047347, -0.054446, 0.071210,  0.133597, 0.135612],
                     [0.075341,  0.010680,  0.030618,  0.011065,  0.098702, -0.007347, -0.014446, 0.071210,  0.093597, 0.115612]
                    ]}

   # Получить и вывести на экран предсказание ML-модели
   result = mlp.predict_model(data=data,
       deploy_server_name="mlflow-deploy-test", 
       deployment_name="test_deployment", 
       model_username="user123", 
       model_password="Password123!"
   )
   print(result)
   ```

   Сәтті орындалса, ML-модельдің болжамы шығарылады. Шығыс мысалы:

   ```txt
   {'predictions': [262.3591008044226, 215.47878674779508]}
   ```

   ML-модельді пайдалануға дайындық туралы — [MLflow Client көмегімен инстансты басқару](../../deploymlflow/how-to-guides/manage-mlflow-client) бөлімінде.
</details>
