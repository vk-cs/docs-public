# Жоба квоталарын басқару {params[number=1;position=prefix;anchor=tools-account-project-quotas]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Жоба квоталарын көру {params[number=1.1;position=prefix;anchor=project-view-quotas]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



Ең жиі пайдаланылатын [ресурстарға](../../../concepts/resources#tools-account-concepts-resources) квоталар [жеке кабинеттің](https://kz.cloud.vk.kz/app/) басты бетінде көрсетіледі.

Квоталардың толығырақ тізімін көріп, тізімдегі әр квота туралы толық ақпарат алу үшін:

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетына.




Жоба үшін квоталардың кеңейтілген тізімін OpenStack CLI арқылы алуға болады. Барлық квоталар және оларды арттыру мүмкіндіктері туралы ақпарат [Квоталар және лимиттер](../../../concepts/quotasandlimits#tools-account-concepts-quotasandlimits) бөлімінде.

</tabpanel>
<tabpanel>



Жоба үшін квоталардың кеңейтілген тізімін алу үшін:

1. OpenStack клиенті [орнатылғанын](../../../../cli/openstack-cli#openstack-install) және онымен жұмыс істеу үшін [қажетті пакеттер орнатылғанын](../../../../cli/openstack-cli#openstack-install-package) тексеріңіз.
1. Жобада [аутентификациядан өтіңіз](../../../../cli/openstack-cli#openstack-authorize).
1. Консольге команданы енгізіңіз:

   ```console
   openstack quota show
   ```

   <details>
   <summary>Мәскеу регионы үшін команданың шығару мысалы</summary>


   ```console
   +----------------------------+--------------------------------------------------+
   | Field                      | Value                                            |
   +----------------------------+--------------------------------------------------+
   | backup-gigabytes           | -1                                               |
   | backups                    | 400                                              |
   | cores                      | 9                                                |
   | fixed-ips                  | -1                                               |
   | floating-ips               | 6                                                |
   | gigabytes                  | 200                                              |
   | gigabytes_ceph             | -1                                               |
   | gigabytes_ceph-hdd         | -1                                               |
   | gigabytes_ceph-ssd         | -1                                               |
   | gigabytes_dev-ceph         | -1                                               |
   | gigabytes_dp1              | -1                                               |
   | gigabytes_dp1-high-iops    | 200                                              |
   | gigabytes_dp1-local-ssd    | -1                                               |
   | gigabytes_dp1-ssd          | -1                                               |
   | gigabytes_ef-nvme          | -1                                               |
   | gigabytes_high-iops        | 200                                              |
   | gigabytes_ko1-high-iops    | 200                                              |
   | gigabytes_ko1-local-ssd    | -1                                               |
   | gigabytes_ko1-local-ssd-g2 | -1                                               |
   | gigabytes_ko1-ssd          | -1                                               |
   | gigabytes_local-ssd        | -1                                               |
   | gigabytes_manila           | -1                                               |
   | gigabytes_ms1              | -1                                               |
   | gigabytes_octavia-hdd      | -1                                               |
   | gigabytes_octavia-ssd      | -1                                               |
   | gigabytes_perf-test        | -1                                               |
   | gigabytes_ssd              | -1                                               |
   | health_monitors            | -1                                               |
   | injected-file-size         | 10240                                            |
   | injected-files             | 5                                                |
   | injected-path-size         | 255                                              |
   | instances                  | 6                                                |
   | key-pairs                  | 100                                              |
   | l7_policies                | -1                                               |
   | listeners                  | -1                                               |
   | load_balancers             | 12                                               |
   | location                   | ...                                              |
   | networks                   | 10                                               |
   | per-volume-gigabytes       | -1                                               |
   | pools                      | 30                                               |
   | ports                      | 120                                              |
   | project                    | b5b7ffd4ef0547e5b222f44555dfXXXX                 |
   | project_name               | mcsXXXXXXXXXX                                    |
   | properties                 | 128                                              |
   | ram                        | 10240                                            |
   | rbac_policies              | 10                                               |
   | routers                    | 12                                               |
   | secgroup-rules             | 200                                              |
   | secgroups                  | 12                                               |
   | server-group-members       | 100                                              |
   | server-groups              | 50                                               |
   | snapshots                  | 200                                              |
   | snapshots_ceph             | -1                                               |
   | snapshots_ceph-hdd         | -1                                               |
   | snapshots_ceph-ssd         | -1                                               |
   | snapshots_dev-ceph         | -1                                               |
   | snapshots_dp1              | -1                                               |
   | snapshots_dp1-high-iops    | -1                                               |
   | snapshots_dp1-local-ssd    | -1                                               |
   | snapshots_dp1-ssd          | -1                                               |
   | snapshots_ef-nvme          | -1                                               |
   | snapshots_high-iops        | -1                                               |
   | snapshots_ko1-high-iops    | -1                                               |
   | snapshots_ko1-local-ssd    | -1                                               |
   | snapshots_ko1-local-ssd-g2 | -1                                               |
   | snapshots_ko1-ssd          | -1                                               |
   | snapshots_local-ssd        | -1                                               |
   | snapshots_manila           | -1                                               |
   | snapshots_ms1              | -1                                               |
   | snapshots_octavia-hdd      | -1                                               |
   | snapshots_octavia-ssd      | -1                                               |
   | snapshots_perf-test        | -1                                               |
   | snapshots_ssd              | -1                                               |
   | subnet_pools               | -1                                               |
   | subnets                    | 10                                               |
   | volumes                    | 10                                               |
   | volumes_ceph               | -1                                               |
   | volumes_ceph-hdd           | -1                                               |
   | volumes_ceph-ssd           | -1                                               |
   | volumes_dev-ceph           | -1                                               |
   | volumes_dp1                | -1                                               |
   | volumes_dp1-high-iops      | 10                                               |
   | volumes_dp1-local-ssd      | -1                                               |
   | volumes_dp1-ssd            | -1                                               |
   | volumes_ef-nvme            | -1                                               |
   | volumes_high-iops          | 10                                               |
   | volumes_ko1-high-iops      | 10                                               |
   | volumes_ko1-local-ssd      | -1                                               |
   | volumes_ko1-local-ssd-g2   | -1                                               |
   | volumes_ko1-ssd            | -1                                               |
   | volumes_local-ssd          | -1                                               |
   | volumes_manila             | -1                                               |
   | volumes_ms1                | -1                                               |
   | volumes_octavia-hdd        | -1                                               |
   | volumes_octavia-ssd        | -1                                               |
   | volumes_perf-test          | -1                                               |
   | volumes_ssd                | -1                                               |
   +----------------------------+--------------------------------------------------+
   ```
   
   </details>

   Квота үшін `-1` мәні «шектеусіз» дегенді білдіреді. Тізімдегі квоталар қандай ресурстарға сәйкес келетіні туралы [Квоталар және лимиттер](../../../concepts/quotasandlimits#tools-account-concepts-quotasandlimits) бөлімінен оқыңыз.

1. Бұрын орнатылған OpenStack-тің қажетті компоненттері бойынша квоталарды қараңыз. Мысалы, `nova` және `cinder` компоненттері бойынша квоталарды бөлек шығару үшін келесі командаларды орындаңыз:

   ```console
   nova quota-show
   ```

   ```console
   cinder quota-show <ЖОБА_ID>
   ```

   Мұнда `<ЖОБА_ID>` — [жоба идентификаторы](../manage#project-pid-view).

   OpenStack-тің басқа компоненттерінің (`manila`, `octavia`, `trove` және т.б.) квоталарын сәйкес пакеттердің командаларымен қарауға болады. Команда синтаксисі компонентке және клиент нұсқасына байланысты. Егер пакетте `quota-show` командасы болса, оның синтаксисін `<КОМПОНЕНТ> help quota-show` командасымен білуге болады, мысалы, `manila help quota-show`. Толығырақ — [OpenStack ресми құжаттамасында](https://docs.openstack.org/python-openstackclient/latest/).

</tabpanel>
</tabs>



## Жоба квоталарын арттыру {params[number=1.2;position=prefix;anchor=project-increase-quota]}

Квоталарды арттыру жоба иесінің [рөліне](../../../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions) ие пайдаланушы атынан арнайы форма арқылы орындалады:

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетына.
1. Жеке кабинеттің жоғарғы жағындағы жоба атауын басып, **Квоталарды басқару** тармағын таңдаңыз.
1. **Квоталар қосу** түймесін басыңыз. Квоталарды арттыру формасы ашылады.
1. Егер жоба үшін жедел немесе автоматты квота арттыруға рұқсат етілген болса, сұраныс түрін таңдау мүмкін болады. Олардың бірін таңдаңыз:

   - **Квоталарды жедел арттыру** — менеджермен келіспей, бір басу арқылы квоталарды арттыру. Барлық шарттар орындалған жағдайда қолжетімді:

     - Жоба бойынша төлемдер сомасы Мәскеу [аймағында](/kz/tools-for-using-services/account/concepts/regions) 5000 рубльден немесе Қазақстан аймағында 10000 теңгеден асады.
     - Жоба ең аз квоталары бар базалық деңгейде.

   - **Квоталарды автоматты арттыру** — квоталар менеджермен келіспей автоматты түрде кеңейтіледі. Әр квотаның мәнін ағымдағы мәннен небәрі 30%-ға дейін арттыруға болады. Барлық шарттар орындалған жағдайда қолжетімді:

     - Қаржылық тұтыну бойынша шарттардың бірі орындалады: соңғы 3 айда жұмсалған қаражат сомасы Мәскеу аймағында 10000 рубльден немесе Қазақстан аймағында 65000 теңгеден асады, не баланстағы қалдық Мәскеу аймағында 8000 рубльден бастап немесе Қазақстан аймағында 52000 теңгеден бастап.
     - Жобада тапсырыс берілген ресурстар саны бойынша шарттардың бірі орындалады: [виртуалды машиналар](/kz/computing/iaas/concepts/vm) — 4 данадан бастап немесе [жүктеме теңгергіштері](/kz/networks/balancing/concepts/about) — 2 данадан бастап.
     - Жоба үшін 50-ден аз [Floating IP-адрестер](/kz/networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip) бөлінген.

   - **Қосымша ресурстар** — сұраныс менеджермен келісіледі. Автоматты квота арттыру жеткіліксіз болса пайдаланыңыз.

   Егер сұраныс түрін таңдау болмаса, квоталарды арттыру сұранысы менеджермен келісіледі.

1. Квоталарды арттыру қажет ресурс таңдаңыз. Бірнеше ресурс түріне квоталарды арттыру үшін **Тағы қосу** түймесін басыңыз.

   Квоталарды арттыру сұранысынан ресурс жою үшін ![delete-icon](../../../../../assets/delete-icon.svg "inline") белгішесін басыңыз.

1. Қолжетімді тәсілдердің бірімен таңдауды растаңыз:

   - **Жіберу** түймесін басыңыз. Менеджерге сұраныс құрылады.
   - **Арттыру** түймесін басыңыз. Квоталар автоматты түрде арттырылады. Тек жедел немесе автоматты квота арттыруға рұқсат етілген жобалар үшін қолжетімді.

</tabpanel>
</tabs>

<info>


GeekBrains бағдарламасының қатысушылары үшін квоталарды арттыру туралы ақпарат [Сұрақтар мен жауаптарда](../../../faq#tools-account-faq) берілген.

</info>
