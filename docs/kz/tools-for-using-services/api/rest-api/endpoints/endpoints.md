# API эндпоинттері {params[number=1;position=prefix;anchor=rest-api-endpoints]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Жеке кабинетте API-ның қолжетімді эндпоинттерінің мекенжайларын көре аласыз. Эндпоинттердің тізімі мен мекенжайлары [өңірлер](../../../account/concepts/regions#tools-account-concepts-regions) бойынша ерекшеленеді.

VK Cloud қызметімен API арқылы жұмыс істеу үшін [API бойынша қолжетімділікті белсендіріңіз](../enable-api#rest-api-enable). Қызметтермен жұмыс істеу туралы толығырақ [API спецификациясы](../../api-spec#tools-api-spec) бөлімінде оқыңыз.

## Эндпоинттер тізімін көру {params[number=1.1;position=prefix;anchor=rest-api-endpoints-list]}

Тізім пайдаланушылардың [рөліне](../../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions) қарамастан барлық пайдаланушыларға қолжетімді.

Эндпоинттер тізімін көру үшін сіздің өңіріңіз үшін:

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Беттің жоғарғы жағындағы пайдаланушы атын басып, **Жоба баптаулары** тармағын таңдаңыз.
1. **API endpoints** қойындысына өтіңіз.

</tabpanel>
</tabs>


## Москва өңірінің эндпоинттері {params[number=1.2;position=prefix;anchor=rest-api-endpoints-msk]}

### Cloud Servers {params[number=1.2.1;position=prefix;anchor=rest-api-endpoints-iaas]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Эндпоинт</th>
<th class="tableblock halign-left valign-top">Мекенжай</th>
<th class="tableblock halign-left valign-top">Мақсаты</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Nova</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://infra.mail.ru:8774/v2.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[ВМ](../../../../computing/iaas/instructions/vm#iaas-vm) басқару</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Cinder</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://public.infra.mail.ru:8776/v3/<project_id></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Дисктер](../../../../computing/iaas/instructions/volumes#iaas-volumes) және олардың снапшоттарын басқару</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Glance</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://infra.mail.ru:9292</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[ВМ образдарын](../../../../computing/iaas/instructions/images#iaas-images) басқару</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Karboii</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://mcs.mail.ru/infra/karboii/v1
 ВМ және дерекқор инстанстарының [резервтік көшірмелерін](../../api-spec/backup-api#api-spec-karboii) басқару</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Manila</p></td>
</tr>
</tbody>
</table>

<info>


Жеке кабинетте Cloud Logging эндпоинті (https://mcs.mail.ru/cloudlogs/v1/logs) көрсетілмеген — ол [ВМ логтарын жинауға](../../api-spec/logging#api-spec-logging) мүмкіндік береді.

</info>

<details>
<summary>Қалған эндпоинттер</summary>


### Managed Containers {params[number=1.2.2;position=prefix;anchor=rest-api-endpoints-k8s]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Эндпоинт</th>
<th class="tableblock halign-left valign-top">Мекенжай</th>
<th class="tableblock halign-left valign-top">Мақсаты</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Magnum</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://msk.cloud.vk.ru/infra/kubernetes/v1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Containers қызметіндегі [бірінші буын](../../../../kubernetes/k8s#k8s-k8s) Kubernetes кластерлерін басқару</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Kubernetes</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://msk.cloud.vk.ru/infra/container/managed-kubernetes/v1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Containers қызметіндегі [екінші буын](../../../../kubernetes/mk8s#mk8s-k8s) Kubernetes кластерлерін басқару</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Magnum-addons</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://mcs.mail.ru/infra/container/addons</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Managed Containers қызметінің [аддондарын](../../../../kubernetes/k8s/instructions/addons#k8s-addons) басқару</p></td>
</tr>
</tbody>
</table>

### Cloud Networks {params[number=1.2.3;position=prefix;anchor=rest-api-endpoints-network]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Эндпоинт</th>
<th class="tableblock halign-left valign-top">Мекенжай</th>
<th class="tableblock halign-left valign-top">Мақсаты</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Neutron</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://infra.mail.ru:9696</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жалпыға қолжетімді DNS-зоналар мен жүктеме теңгерушілерін қоспағанда, [text=желілік инфрақұрылымы]}[Жүктеме теңгерушілерін](../../../../networks/vnet#vnet) объектілерінің барлығын басқару</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Octavia</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://public.infra.mail.ru:9876</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">{linkto(../../../../networks/balancing/instructions/manage-lb) басқару</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Publicdns</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://mcs.mail.ru/public-dns</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жалпыға қолжетімді [DNS-зоналарды](../../../../networks/dns/instructions/publicdns#dns-publicdns) басқару</p></td>
</tr>
</tbody>
</table>

### Cloud Databases {params[number=1.2.4;position=prefix;anchor=rest-api-endpoints-dbaas]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Эндпоинт</th>
<th class="tableblock halign-left valign-top">Мекенжай</th>
<th class="tableblock halign-left valign-top">Мақсаты</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Trove</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://msk.cloud.vk.ru/infra/database/v1.0/<project_id></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Дерекқорларды](../../../../dbs/dbaas#dbaas-dbaas) басқару</p></td>
</tr>
</tbody>
</table>

### VK Object Storage {params[number=1.2.5;position=prefix;anchor=rest-api-endpoints-s3]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Эндпоинт</th>
<th class="tableblock halign-left valign-top">Мекенжай</th>
<th class="tableblock halign-left valign-top">Мақсаты</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">VK Object Storage домені</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://hb.ru-msk.vkcloud-storage.ru/</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[VK Object Storage](../../api-spec/s3-rest-api#api-spec-s3) басқару</p></td>
</tr>
</tbody>
</table>

### Cloud ML Platform {params[number=1.2.6;position=prefix;anchor=rest-api-endpoints-ml]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Эндпоинт</th>
<th class="tableblock halign-left valign-top">Мекенжай</th>
<th class="tableblock halign-left valign-top">Мақсаты</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Mlplatform</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://msk.cloud.vk.ru/infra/mlplatform</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Cloud ML Platform](../../../../ml/mlplatform#mlplatform) басқару</p></td>
</tr>
</tbody>
</table>

### Қызметтермен байланыстырылмаған эндпоинттер {params[number=1.2.7;position=prefix;anchor=rest-api-endpoints-other]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Эндпоинт</th>
<th class="tableblock halign-left valign-top">Мекенжай</th>
<th class="tableblock halign-left valign-top">Мақсаты</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Audit</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://mcs.mail.ru/auditlogs/v1/<project_id></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жобадағы пайдаланушылар әрекеттерінің статистикасын жинау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Barbican</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://public.infra.mail.ru:9311</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Құпиясөздерді (SSH-кілттерін, Keystone токендерін, TLS сертификаттарын) қорғалған түрде сақтау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Keystone</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://infra.mail.ru/infra/identity/v3/</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоба пайдаланушыларын басқару, [токендер](../case-keystone-token#rest-api-keystone-token) негізінде пайдаланушыларды авторизациялау</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Quota-manager</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://mcs.mail.ru/quota-manager</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жобаның [квоттарын](../../../account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) көру</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Heat</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">https://infra.mail.ru:8004/v1/<project_id></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бұлттық қызметтердің оркестрациясы (эндпоинт ескірген)</p></td>
</tr>
</tbody>
</table>

<info>


Жеке кабинетте Service Users эндпоинті (https://msk.cloud.vk.ru/service-users/) көрсетілмеген — ол [сервистік тіркелгілерді](../../../../access/iam/concepts/service-accounts#iam-concepts-service-accounts) басқаруға мүмкіндік береді.

</info>
</details>

## Project ID алу {params[number=1.3;position=prefix;anchor=rest-api-endpoints-get-project-id]}

Кейбір эндпоинттердің мекенжайларында `<project_id>` айнымалысы бар. Сұраныс жасағанда бұл айнымалыны ағымдағы жобаның Project ID мәніне ауыстырыңыз.

Project ID жеке кабинеттегі [жоба идентификаторына](../../../account/instructions/project-settings/manage#project-pid-view) сәйкес келмейді. Бұл конфигурациялық файлдарда қолданылатын тағы бір идентификатор:

- `openrc.sh` файлында `OS_PROJECT_ID` айнымалысының мәні ретінде. Бұл файл OpenStack CLI немесе cURL сияқты қосымша құралдар арқылы жұмыс істеу үшін қажет.
- `vkcs_provider.tf` файлында `project_id` параметрінің мәні ретінде. Бұл файл Terraform арқылы жұмыс істеу үшін қажет.

Жоба үшін Project ID мәнін алу үшін:

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Қажетті жобаны жеке кабинет бетінің жоғарғы жағындағы тізімнен таңдап ашыңыз.
1. Беттің жоғарғы жағындағы пайдаланушы атын басып, **Жоба баптаулары** тармағын таңдаңыз.
1. **API бойынша қолжетімділік** қойындысын немесе **Terraform** қойындысын ашыңыз.

   Мән екі қойындыда да қолжетімді, тиісінше **Project ID** және **Project ID / tenant_id** тақырыптарының астында.

   <info>

   
   **API бойынша қолжетімділік** қойындысында **Project ID** мәні API бойынша қолжетімділік белсендірілген жағдайда көрсетіледі.
   

   </info>

   