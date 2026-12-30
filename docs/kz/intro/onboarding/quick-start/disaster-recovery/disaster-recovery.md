# Marketplace-тен Хайстекс Акура DR: сервистерді істен шығулар мен апаттардан қорғаңыз {params[number=1;position=prefix;anchor=onboarding-disaster-recovery]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Қолданбалар дүкені міндеттерді шешуге арналған үшінші тарап сервистерін ұсына отырып, VK Cloud мүмкіндіктерін кеңейтеді. Осындай сервистердің бірі — [Хайстекс Акура — аварийное восстановление](https://kz.cloud.vk.kz/app/services/marketplace/v2/apps/service/440568b5-e418-431f-9d43-e54eb20ee05a/latest/info). Оның көмегімен қолданбалардың, деректердің және бизнес-процестердің жұмысын істен шығулардан, ЦОД-тағы апаттардан немесе адам қателерінен кейін қалпына келтіруге бағытталған стратегиялар мен рәсімдер кешені — Disaster Recovery (DR) баптай аласыз.

DR баптау үшін сіз сервисті қосасыз, Хайстекс Акура жеке кабинетінде авторизацияланасыз және резервтік инфрақұрылымға репликациялау қажет серверлерге агенттерді орнатасыз. Негізгі және резервтік алаңдағы деректер үнемі синхрондалып отырады.

Негізгі инфрақұрылым істен шыққан жағдайда сервис автоматты түрде немесе қолмен апаттық қалпына келтіру режиміне ауыстырылады. Барлық қажетті сервистер мен қолданбалар алдын ала дайындалған апаттық қалпына келтіру жоспары бойынша резервтік алаңда іске қосылады.

Хайстекс Акура — аварийное восстановление қызметімен жұмысты өзіңізге ыңғайлы кез келген тәсілмен бастаңыз:

- Marketplace арқылы сервисті қосу, DR баптауын және деректерді қалпына келтіруді тексеру үшін [нұсқаулықты](#onboarding-disaster-recovery-guide) пайдаланыңыз.
- Disaster Recovery көмегімен деректерді қорғау туралы [видеоны](#onboarding-disaster-recovery-video) қараңыз.

## Marketplace-тегі сервис көмегімен DR баптаңыз {params[number=1.1;position=prefix;anchor=onboarding-disaster-recovery-guide]}

Осы нұсқаулықтың барлық қадамдарынан өткеннен кейін, сіз:

1. [Виртуалды машинаның деректерін](#replication) репликациялайсыз.
1. [Апаттық қалпына келтіру жоспарын](#plan_create) жасайсыз.
1. [Резервтік инфрақұрылымды](#plan_start) дайындау үшін жоспарды іске қосасыз.
1. [ВМ-ді](#infrastructure_restore) VK Cloud ішінде қалпына келтіресіз.
1. [Қалпына келтірілген ВМ-нің](#vm_check) жұмысқа қабілеттілігін тексересіз.


Хайстекс Акура — аварийное восстановление сервисін пайдалану арқылы сіз [Marketplace](/kz/start/legal/vk/marketplace) және [Хайстекс Акура — аварийное восстановление](https://хст.рф/terms-of-use) сервистерінің лицензиялық келісімдерімен келісесіз.




### Дайындық қадамдары {params[number=1.1.1;position=prefix;anchor=onboarding-disaster-recovery-prepare]}

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).




1. Қалпына келтірілген инфрақұрылым атынан жайылдырылатын аккаунт үшін екі факторлы аутентификацияны (2FA) [баптаңыз](/kz/access/iam/instructions/manage-2fa).
1. Қалпына келтіру қолданылатын ВМ-ді [жасаңыз](/kz/computing/iaas/instructions/vm/vm-create#iaas-vm-create). Жылдам бастау шеңберінде Ubuntu 18.04 операциялық жүйесі бар `Ubuntu-DR` ВМ-і пайдаланылады.
1. Хайстекс Акура — аварийное восстановление сервисін [қосыңыз](/kz/applications-and-services/marketplace/instructions/pr-instance-add).

   Орнатудың аяқталуын күтіңіз — поштаға логин мен құпиясөзі бар сілтеме келеді. Сервис https://dr.mcs-cloud.ru мекенжайында жайылдырылады (Хайстекс Акура жеке кабинеті).

### 1. Деректер репликациясын орындаңыз {params[number=1.1.2;position=prefix;anchor=replication]}

1. Алынған логин мен құпиясөзді пайдаланып, Хайстекс Акура [жеке кабинетінде](https://dr.mcs-cloud.ru) [авторизациядан өтіңіз](https://dr.mcs-cloud.ru).
1. **Install replication agents** түймесін басыңыз.
1. **Agent selection** қадамында **Linux** таңдаңыз және **Next** түймесін басыңыз.
1. **Agent settings** қадамында параметрлерді көрсетіңіз:

   - **Machines group**: `Default`.
   - **Select target Linux distribution**: `Debian/Ubuntu (.deb package)`.
   - **Snapshot driver deployment type**: `DKMS`.

1. **Next** түймесін басыңыз.
1. Ubuntu дистрибутивіне арналған нұсқаулықты орындай отырып, агентті мақсатты ВМ-ге орнатыңыз.

   <info>

   

   Ansible арқылы әртүрлі ОС-і бар ВМ топтарына көшіру агенттерін орнатуға болады.

   

   </info>

   <details>
   <summary>Агенттерді орнатуға арналған Ansible манифесті</summary>


   ```yaml
   - hosts: all
     vars:
       ansible_ssh_pipelining: true

     tasks:
       - name: Generate URL rpm
         set_fact:
           download_url: "https://{{ acura_host }}/linux_agent/{{ customer_id }}?dist_type=rpm&platform=x64"
           remote_path: /tmp/hlragent.rpm
         when: ansible_os_family == "RedHat"

       - name: Generate URL deb
         set_fact:
           download_url: "https://{{ acura_host }}/linux_agent/{{ customer_id }}?dist_type=deb&platform=x64"
           remote_path: /tmp/hlragent.deb
         when: ansible_os_family == "Debian"

       - name: Download agent
         get_url:
           url: "{{ download_url }}"
           dest: "{{ remote_path }}"
           mode: 0644
           validate_certs: no
           timeout: 300
         become: yes

       - name: Install Linux Replication Agent from rpm package
         yum:
           name: "{{ remote_path }}"
           state: present
         become: yes
         when: ansible_os_family == "RedHat"

       - name: Install Linux Replication Agent from deb package
         apt:
           deb: "{{ remote_path }}"
           state: present
         become: yes
         when: ansible_os_family == "Debian"

       - name: Remove package file
         file:
           path: "{{ remote_path }}"
           state: absent
         become: yes
   ```

   
   </details>

   Агент орнатылғаннан кейін `Ubuntu-DR` ВМ-і Хайстекс Акура [жеке кабинетінің](https://dr.mcs-cloud.ru) басты бетінде **Unprotected** мәртебесімен пайда болады.

1. **Machines Groups** тізімінде `Ubuntu-DR` ВМ-нің мәзірін ашып, **Edit Replication schedule** опциясын таңдаңыз. Ашылған терезеде параметрлерді көрсетіңіз:

   - **Use custom Replication schedule settings**: опцияны таңдаңыз.
   - **Volume availability zone**: `MS1`.
   - **Volume type**: `CEPH-HDD`.

   <info>

   

   Репликация және сақтық көшірмелеу кестесін жасау туралы толығырақ [Хайстекс ресми құжаттамасында](https://hstx.ru/documentation/disaster-recovery-and-cloud-backup/dr-overview.html#edit-replication-settings-schedule).

   

   </info>

1. **Save** түймесін басыңыз.
1. `Ubuntu-DR` ВМ мәзірін ашып, **Start Protection** опциясын таңдаңыз.
1. Операцияның аяқталуын күтіңіз — ВМ мәртебесі **Protected** болып өзгереді.

### 2. Апаттық қалпына келтіру жоспарын жасаңыз {params[number=1.1.3;position=prefix;anchor=plan_create]}

1. **Create DR plan** түймесін басыңыз.
1. **Name** өрісінде `DR-plan` жоспар атауын көрсетіңіз.
1. **Expert** қойындысына өтіп, **Generate DR plan from all machines** түймесін басыңыз.

   `Ubuntu-DR` ВМ-і бар JSON-файл қалыптастырылады.

1. Істен шығудан кейін ВМ-ді қалпына келтіру талаптарына сәйкес жоспарды түзетіңіз:

    - `subnet_id` параметрінде `Ubuntu-DR` ВМ-іне арналған желі идентификаторын көрсетіңіз.
    - `flavor` параметрінде ВМ шаблонының атауын көрсетіңіз, оны `openstack flavor list` командасы арқылы нақтылаңыз.

    Параметрлердің толық сипаттамасы [Хайстекс Акура ресми құжаттамасында](https://hstx.ru/documentation/live-migration/migration-overview.html#migration-plan-syntax).

    <details>
    <summary>Апаттық қалпына келтіру жоспарының мысалы</summary>


    Бұл жоспарда екі ВМ және көшірілетін ВМ-дер жайылдырылаатын ішкі желі сипатталады.

    ```json
    {
      "subnets": {
        "subnet_0": {
          "name": "subnet_0",
          "cidr": "10.0.1.0/24",
          "subnet_id": "2aebd081-44a8-480f-xxxx-yyyyyyyyyyyy"
        }
      },
      "devices": {
        "ubuntu01": {
          "id": "ec09a435-3389-d19f-4cf4-zzzzzzzzzzz",
          "security_groups": [
            "default_all"
          ],
          "availability_zone": "MS1",
          "rank": 0,
          "flavor": "STD3-4-8",
          "ports": [
            {
              "name": "port_0",
              "ip": "10.0.1.23",
              "floating_ip": true,
              "subnet": "subnet_0"
            }
          ]
        },
        "centos01": {
          "id": "a40d5ef3-e244-dab5-9df0-aaaaaaaaaaaa",
          "security_groups": [
            "default_all"
          ],
          "availability_zone": "DP1",
          "rank": 0,
          "flavor": "STD3-4-8",
          "ports": [
            {
              "name": "port_0",
              "ip": "10.0.1.27",
              "floating_ip": true,
              "subnet": "subnet_0"
            }
          ]
        }
      }
    }
    ```

    
    </details>

1. **Save** түймесін басыңыз.

### 3. Жоспарды іске қосыңыз {params[number=1.1.4;position=prefix;anchor=plan_start]}

1. **Recover** бөліміне өтіңіз.
1. `DR-plan` жоспарын таңдап, **Next** түймесін басыңыз.
1. **Cloud Site Name** өрісінде `VK-Cloud-infra` мәнін көрсетіп, **Run Recover** түймесін басыңыз.

   Резервтік инфрақұрылымды жасау басталады.

   - Егер процесс сәтті аяқталса, **Cloud Site** блогында **Active** мәртебесі бар `VK-Cloud-infra` пайда болады.
   - Егер процесс қателермен аяқталса, оны қайта іске қосыңыз:

     1. **Cloud Sites** блогында қателермен аяқталған процесс үшін **Delete** түймесін басып, жоюды растаңыз.
     1. **DR plans** блогында `DR-plan` жоспары үшін **Edit** түймесін басыңыз.
     1. Қажетті өзгерістерді енгізіңіз (базалық немесе сарапшылық режимде).
     1. **Save** түймесін басыңыз.
     1. Жоспарды қайта іске қосыңыз.

### 4. VK Cloud-та инфрақұрылымды қалпына келтіріңіз {params[number=1.1.5;position=prefix;anchor=infrastructure_restore]}

1. **Failback** бөліміне өтіңіз.
1. **Select target cloud type** қадамында **OPENSTACK** опциясын таңдап, **Next** түймесін басыңыз.
1. **Select target environment** қадамында **New OpenStack** опциясын таңдап, параметрлерді көрсетіңіз:

   - **Cloud name**: `VK Cloud`.
   - **Keystone API endpoint**: [эндпоинттер тізімінен](https://kz.cloud.vk.kz/app/mcs3723876490/project/endpoints) Keystone мәні, VK Cloud үшін — `https://infra.mail.ru/infra/identity/v3/`.
   - **User domain**: [жоба баптауларындағы](https://kz.cloud.vk.kz/app/project/keys) **User Domain Name** мәні.
   - **Username**: [API арқылы қолжетімділігі](/kz/tools-for-using-services/api/rest-api/enable-api) бар және Жоба әкімшісінен төмен емес рөлдегі пайдаланушының аты.
   - **Password**: пайдаланушының құпиясөзі.
   - **Target project domain**: [жоба баптауларындағы](https://kz.cloud.vk.kz/app/project/keys) **Project Domain ID** мәні.
   - **Target project ID**: [жоба баптауларындағы](https://kz.cloud.vk.kz/app/project/keys) **Project ID** мәні.
   - **Service Network**: ВМ жайылдырылаатын желінің UUID-і.
   - **Floating IP Network**: сыртқы `ext-net` желісі.

1. **Next** түймесін басыңыз.
1. **Select resource** қадамында **From Cloud Site** тізімінен `VK-Cloud-infra` таңдаңыз.
1. **Next** түймесін басыңыз.
1. **Failback settings** қадамында қалпына келтірілетін құрылымның атауын көрсетіңіз.
1. **Start Failback** түймесін басыңыз.

   VK Cloud-тағы инфрақұрылым `VK-Cloud-infra` күйіне сәйкес күйге келтіріледі.

### 5. Қалпына келтірілген ВМ-нің жұмысқа қабілеттілігін тексеріңіз {params[number=1.1.6;position=prefix;anchor=vm_check]}

VK Cloud-та қалпына келтірілген ВМ-ді (`<PID_ПРОЕКТА>_cloud_agent`) тауып, онымен кез келген операцияларды [орындаңыз](/kz/computing/iaas/instructions/vm/vm-manage).

### Пайдаланылмайтын ресурстарды жойыңыз

Жұмыс істеп тұрған ВМ-дер есептеу ресурстарын тұтынады. Егер олар сізге енді қажет болмаса:

- `Ubuntu-DR` ВМ-ін [жойыңыз](/kz/computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete).
- `VK-Cloud-infra` резервтік инфрақұрылымын Хайстекс Акура [жеке кабинеті](https://dr.mcs-cloud.ru) арқылы жойыңыз.
- Егер қалпына келтіру кезінде Floating IP-мекенжайы жасалған болса, оны [жойыңыз](/kz/networks/vnet/instructions/ip/floating-ip#delete).


## Бейненұсқаулық {params[number=1.2;position=prefix;anchor=onboarding-disaster-recovery-video]}

Бұл видеода Хайстекс Акура — аварийное восстановление ерекшеліктері және VK Cloud ішінде серверді қалпына келтіруді қалай баптау керектігі туралы айтылады.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_create_backup" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239704&hash=975afb49f1b7484a&hd=4" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>

## Сұрақтар мен жауаптар {params[number=1.3;position=prefix;anchor=onboarding-disaster-recovery-faq]}

<details>
<summary>Егер резервтік көшірмелер болса, не үшін Disaster Recovery баптау керек?</summary>

Егер сіз DR қолдансаңыз, сервистер істен шыққаннан кейін бірден резервтік алаңда іске қосуға дайын болады. Виртуалды машиналарды қосу жеткілікті.

Резервтік көшірмеден қалпына келтіру көбірек уақыт алады және үздіксіз жұмыс істеуі тиіс сервистер үшін соншалықты тиімді емес.
</details>

<details>
<summary>Деректерді қандай платформалар мен гипервизорлардан көшіруге болады?</summary>

Көшіру негізгі корпоративтік гипервизорларды қоса алғанда, виртуалды платформалардан да, физикалық платформалардан да қолдау табады. Мысалдар: VMware vSphere, VMware ESXi, Microsoft Hyper‑V, KVM. Жоспарлау кезінде нақты тізімді келісу үшін [техникалық қолдауға](/kz/contacts) жүгініңіз.
</details>

<details>
<summary>VK Cloud сервисін деректерді қалпына келтіруге арналған резервтік алаң ретінде пайдалануға бола ма?</summary>

VK Cloud сервистеріңіз үшін негізгі алаң да, резервтік алаң да бола алады. Ең жоғары сенімділік үшін негізгі және резервтік алаңдарды әртүрлі ЦОД-та немесе өңірлерде орналастырыңыз.
</details>

<details>
<summary>Резервтік алаңдағы деректердің дұрыс қалпына келтірілетініне қалай көз жеткізуге болады?</summary>

Алғашқы баптаудан кейін резервтік алаңда деректерді қалпына келтіруді тестілеңіз, ал одан кейін апаттық қалпына келтіру жоспарын үнемі өзекті етіп отырыңыз.
</details>

<details>
<summary>Хайстекс Акура — аварийное восстановление сервисінде не тарифтеледі?</summary>

Хайстекс Акура — аварийное восстановление лицензиялары тегін беріледі. Тек репликация агентінің жұмысына арналған инфрақұрылым тарифтеледі.
</details>
