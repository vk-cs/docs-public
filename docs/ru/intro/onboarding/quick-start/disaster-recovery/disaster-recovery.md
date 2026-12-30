# Хайстекс Акура — аварийное восстановление из Marketplace: защитите сервисы от сбоев и аварий {params[number=1;position=prefix;anchor=onboarding-disaster-recovery]}

Магазин приложений расширяет возможности VK Cloud, предлагая сторонние сервисы для решения задач. Один из таких сервисов — [Хайстекс Акура — аварийное восстановление](https://msk.cloud.vk.ru/app/services/marketplace/v2/apps/service/440568b5-e418-431f-9d43-e54eb20ee05a/latest/info). С его помощью вы можете настроить Disaster Recovery (DR) — комплекс стратегий и процедур, направленных на восстановление работы приложений, данных и бизнес-процессов после сбоев, аварий в ЦОД или человеческих ошибок.

Для настройки DR вы подключаете сервис, авторизуетесь в личном кабинете Хайстекс Акура и устанавливаете агенты на серверы, которые нужно реплицировать в резервную инфраструктуру. Данные на основной и резервной площадке регулярно синхронизируются.

В случае сбоя основной инфраструктуры сервис автоматически или вручную переводится в режим аварийного восстановления. Все нужные сервисы и приложения запускаются на резервной площадке по заранее подготовленному плану аварийного восстановления.

Начните работу с Хайстекс Акура — аварийное восстановление любым удобным способом:

- Воспользуйтесь [инструкцией](#onboarding-disaster-recovery-guide), чтобы подключить сервис через Marketplace, проверить настройку DR для восстановления данных.
- Посмотрите [видео](#onboarding-disaster-recovery-video) о защите данных с помощью Disaster Recovery.

## Настройте DR с помощью сервиса из Marketplace {params[number=1.1;position=prefix;anchor=onboarding-disaster-recovery-guide]}

Пройдя все шаги этой инструкции, вы:

1. [Реплицируете](#replication) данные виртуальной машины.
1. [Создадите](#plan_create) план аварийного восстановления.
1. [Запустите](#plan_start) план, чтобы подготовить резервную инфраструктуру.
1. [Восстановите](#infrastructure_restore) ВМ в VK Cloud.
1. [Проверите](#vm_check) работоспособность восстановленной ВМ.


Используя сервис, вы соглашаетесь с лицензионными соглашениями сервисов [Marketplace](/ru/start/legal/offer/private-special-conditions/policy-marketplace) и [Хайстекс Акура — аварийное восстановление](https://хст.рф/terms-of-use).



### Подготовительные шаги {params[number=1.1.1;position=prefix;anchor=onboarding-disaster-recovery-prepare]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.




1. [Настройте](/ru/access/iam/instructions/manage-2fa) двухфакторную аутентификацию (2FA) для того аккаунта, от имени которого будет развернута восстановленная инфраструктура.
1. [Создайте ВМ](/ru/computing/iaas/instructions/vm/vm-create#iaas-vm-create), для которой будет применяться восстановление. В рамках быстрого старта будет использоваться ВМ `Ubuntu-DR` с операционной системой Ubuntu 18.04.
1. [Подключите](/ru/applications-and-services/marketplace/instructions/pr-instance-add) сервис Хайстекс Акура — аварийное восстановление.

   Дождитесь завершения установки — на почту придет ссылка с логином и паролем. Сервис будет развернут по адресу https://dr.mcs-cloud.ru (личный кабинет Хайстекс Акура).

### 1. Выполните репликацию данных {params[number=1.1.2;position=prefix;anchor=replication]}

1. [Авторизуйтесь](https://dr.mcs-cloud.ru) в личном кабинете Хайстекс Акура, используя полученные логин и пароль.
1. Нажмите кнопку **Install replication agents**.
1. На шаге **Agent selection** выберите **Linux** и нажмите кнопку **Next**.
1. На шаге **Agent settings** укажите параметры:

   - **Machines group**: `Default`.
   - **Select target Linux distribution**: `Debian/Ubuntu (.deb package)`.
   - **Snapshot driver deployment type**: `DKMS`.

1. Нажмите кнопку **Next**.
1. Установите агент на целевую ВМ, следуя инструкции для дистрибутива Ubuntu.

   <info>

   

   Можно установить агенты миграции на группу ВМ с разными ОС через Ansible.

   

   </info>

   <details>
   <summary>Манифест Ansible для установки агентов</summary>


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

   После установки агента ВМ `Ubuntu-DR` появится на главной странице [личного кабинета](https://dr.mcs-cloud.ru) Хайстекс Акура со статусом **Unprotected**.

1. Раскройте меню ВМ `Ubuntu-DR` в списке **Machines Groups** и выберите опцию **Edit Replication schedule**. В открывшемся окне укажите параметры:

   - **Use custom Replication schedule settings**: выберите опцию.
   - **Volume availability zone**: `MS1`.
   - **Volume type**: `CEPH-HDD`.

   <info>

   

   Подробней о репликации и создании расписания резервного копирования в [официальной документации Хайстекс](https://hstx.ru/documentation/disaster-recovery-and-cloud-backup/dr-overview.html#edit-replication-settings-schedule).

   

   </info>

1. Нажмите кнопку **Save**.
1. Раскройте меню ВМ `Ubuntu-DR` и выберите опцию **Start Protection**.
1. Дождитесь завершения операции — статус ВМ изменится на **Protected**.

### 2. Создайте план аварийного восстановления {params[number=1.1.3;position=prefix;anchor=plan_create]}

1. Нажмите кнопку **Create DR plan**.
1. В поле **Name** укажите название плана `DR-plan`.
1. Перейдите на вкладку **Expert** и нажмите кнопку **Generate DR plan from all machines**.

   Будет сформирован JSON-файл с ВМ `Ubuntu-DR`.

1. Скорректируйте план в соответствии с требованиями по восстановлению ВМ после сбоев:

    - В параметре `subnet_id` укажите идентификатор сети для ВМ `Ubuntu-DR`.
    - В параметре `flavor` укажите название шаблона ВМ, уточните его с помощью команды `openstack flavor list`.

    Подробное описание параметров в официальной документации [Хайстекс Акура](https://hstx.ru/documentation/live-migration/migration-overview.html#migration-plan-syntax).

    <details>
    <summary>Пример плана аварийного восстановления</summary>


    В этом плане описываются две ВМ и подсеть, в которой будут развернуты мигрируемые ВМ.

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

1. Нажмите кнопку **Save**.

### 3. Запустите план {params[number=1.1.4;position=prefix;anchor=plan_start]}

1. Перейдите в раздел **Recover**.
1. Выберите план `DR-plan` и нажмите кнопку **Next**.
1. В поле **Cloud Site Name** укажите значение `VK-Cloud-infra` и нажмите кнопку **Run Recover**.

   Начнется создание резервной инфраструктуры.

   - Если процесс завершится успешно, в блоке **Cloud Site** появится `VK-Cloud-infra` со статусом **Active**.
   - Если процесс завершился с ошибками, перезапустите его:

     1. В блоке **Cloud Sites** нажмите кнопку **Delete** для процесса, который завершился с ошибкой, и подтвердите удаление.
     1. В блоке **DR plans** для плана `DR-plan` нажмите кнопку **Edit**.
     1. Внесите необходимые изменения (в базовом или экспертном режиме).
     1. Нажмите кнопку **Save**.
     1. Повторно запустите план.

### 4. Восстановите инфраструктуру в VK Cloud {params[number=1.1.5;position=prefix;anchor=infrastructure_restore]}

1. Перейдите в раздел **Failback**.
1. На шаге **Select target cloud type** выберите опцию **OPENSTACK** и нажмите кнопку **Next**.
1. На шаге **Select target environment** выберите опцию **New OpenStack** и укажите параметры:

   - **Cloud name**: `VK Cloud`.
   - **Keystone API endpoint**: значение Keystone из [списка эндпоинтов](https://msk.cloud.vk.ru/app/mcs3723876490/project/endpoints), для VK Cloud — `https://infra.mail.ru/infra/identity/v3/`.
   - **User domain**: значение **User Domain Name** [настроек проекта](https://msk.cloud.vk.ru/app/project/keys).
   - **Username**: имя пользователя с [доступом по API](/ru/tools-for-using-services/api/rest-api/enable-api) и ролью не ниже Администратора проекта.
   - **Password**: пароль пользователя.
   - **Target project domain**: значение **Project Domain ID** [настроек проекта](https://msk.cloud.vk.ru/app/project/keys).
   - **Target project ID**: значение **Project ID** [настроек проекта](https://msk.cloud.vk.ru/app/project/keys)
   - **Service Network**: UUID сети, в которую будет разворачиваться ВМ.
   - **Floating IP Network**: внешняя сеть `ext-net`.

1. Нажмите кнопку **Next**.
1. На шаге **Select resource** из списка **From Cloud Site** выберите `VK-Cloud-infra`.
1. Нажмите кнопку **Next**.
1. На шаге **Failback settings** укажите название восстанавливаемой структуры.
1. Нажмите кнопку **Start Failback**.

   Инфраструктура в VK Cloud будет приведена в состояние, соответствующее `VK-Cloud-infra`.

### 5. Проверьте работоспособность восстановленной ВМ {params[number=1.1.6;position=prefix;anchor=vm_check]}

Найдите восстановленную ВМ в VK Cloud (`<PID_ПРОЕКТА>_cloud_agent`), [выполните](/ru/computing/iaas/instructions/vm/vm-manage) произвольные операции над ней.

### Удалите неиспользуемые ресурсы

Работающие ВМ потребляют вычислительные ресурсы. Если они вам больше не нужны:

- [Удалите](/ru/computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete) ВМ `Ubuntu-DR`.
- Удалите резервную инфраструктуру `VK-Cloud-infra` через [личный кабинет](https://dr.mcs-cloud.ru) Хайстекс Акура.
- [Удалите](/ru/networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-delete) Floating IP-адрес, если он был создан во время восстановления.

## Видеоинструкция {params[number=1.2;position=prefix;anchor=onboarding-disaster-recovery-video]}

В этом видео рассказано об особенностях Хайстекс Акура — аварийное восстановление и о том, как настроить восстановление сервера в VK Cloud.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_create_backup" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239704&hash=975afb49f1b7484a&hd=4" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>

## Вопросы и ответы {params[number=1.3;position=prefix;anchor=onboarding-disaster-recovery-faq]}

<details>
<summary>Зачем настраивать Disaster Recovery, если есть резервные копии?</summary>

Если вы используете DR, сервисы готовы к запуску на резервной площадке сразу после сбоя. Достаточно включить виртуальные машины.

Восстановление из резервной копии занимает больше времени и не так эффективно для сервисов, которые должны работать непрерывно.
</details>

<details>
<summary>С каких платформ и гипервизоров можно переносить данные?</summary>

Перенос поддерживается как с виртуальных, так и с физических платформ, включая основные корпоративные гипервизоры. Примеры: VMware vSphere, VMware ESXi, Microsoft Hyper‑V, KVM. При планировании обратитесь в [техническую поддержку](/ru/contacts), чтобы согласовать конкретный список.
</details>

<details>
<summary>Можно ли использовать VK Cloud как резервную площадку для восстановления данных?</summary>

VK Cloud может быть как основной, так и резервной площадкой для ваших сервисов. Для максимальной надежности размещайте основную и резервную площадки в разных ЦОД или регионах.
</details>

<details>
<summary>Как убедиться, что данные на резервной площадке восстановятся корректно?</summary>

После первой настройки протестируйте восстановление данных на резервной площадке, а далее регулярно актуализируйте план аварийного восстановления.
</details>

<details>
<summary>Что тарифицируется в сервисе Хайстекс Акура — аварийное восстановление?</summary>

Лицензии Хайстекс Акура — аварийное восстановление предоставляются бесплатно. Тарифицируется только инфраструктура для работы агента репликации.
</details>
