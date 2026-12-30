# Развертывание Хайстекс {params[number=1;position=prefix;anchor=marketplace-dr-quick-start]}

Вы можете настроить восстановление данных и IT-инфраструктуры в случае непредвиденных обстоятельств с помощью сервиса [Хайстекс Акура — аварийное восстановление](https://msk.cloud.vk.ru/app/services/marketplace/v2/apps/service/440568b5-e418-431f-9d43-e54eb20ee05a/latest/info) без приостановки работы приложений. Использование сервиса позволяет оптимизировать показатели:

- Конечная точка восстановления (RPO) — время между созданием последней резервной копии и моментом возникновения аварии. Может настраиваться индивидуально для каждого ресурса.
- Конечное время восстановления (RTO) — время между реакцией на аварию и восстановлением инфраструктуры. Сервис позволяет свести этот показатель к минимуму.

<details>
<summary>Принцип работы сервиса</summary>


1. На целевые ВМ устанавливаются агенты для синхронизации с Хайстекс Акура — аварийное восстановление.
1. Выполняется репликация данных для синхронизованных ВМ. При необходимости настраивается расписание резервного копирования ВМ.
1. Создается план аварийного восстановления: описание инфраструктуры и набор инструкций по воссозданию бизнес-приложения в облаке VK Cloud. Возможно создать несколько планов. Чтобы уменьшить значение RPO, планы аварийного восстановления должны поддерживаться в актуальном состоянии.
1. На основе плана создается резервная инфраструктура.
1. При возникновении аварийных ситуаций резервная инфраструктура принимает на себя всю нагрузку.
</details>

Пройдя все шаги инструкции, вы:

1. Создадите аккаунт в Хайстекс Акура — аварийное восстановление через VK Cloud.
1. Установите агент на ВМ и выполните репликацию данных для нее.
1. Создадите резервную инфраструктуру с использованием плана резервного восстановления.
1. Восстановите резервируемую инфраструктуру в VK Cloud.


Используя сервис, вы соглашаетесь с лицензионными соглашениями сервисов [Marketplace](/ru/start/legal/offer/private-special-conditions/policy-marketplace) и [Хайстекс Акура — аварийное восстановление](https://хст.рф/terms-of-use).


## Подготовительные шаги

1. [Зарегистрируйтесь](/ru/intro/onboarding/account) в VK Cloud.

1. [Настройте](/ru/access/iam/instructions/manage-2fa) двухфакторную аутентификацию (2FA) для того аккаунта, от имени которого будет развернута восстановленная инфраструктура.
1. [Создайте ВМ](/ru/computing/iaas/instructions/vm/vm-create#iaas-vm-create), для которой будет применяться восстановление. В рамках быстрого старта будет использоваться ВМ `Ubuntu-DR` с операционной системой Ubuntu 18.04.
1. [Подключите](/ru/applications-and-services/marketplace/instructions/pr-instance-add) сервис Хайстекс Акура — аварийное восстановление.

   Дождитесь завершения установки — на почту придет ссылка с логином и паролем. Сервис будет развернут по адресу https://dr.mcs-cloud.ru (личный кабинет Хайстекс Акура).

## 1. Выполните репликацию данных {params[number=1.1;position=prefix;anchor=replication]}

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

## 2. Создайте план аварийного восстановления {params[number=1.2;position=prefix;anchor=plan_create]}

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

## 3. Запустите план {params[number=1.3;position=prefix;anchor=plan_start]}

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

## 4. Восстановите инфраструктуру в VK Cloud {params[number=1.4;position=prefix;anchor=infrastructure_restore]}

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

## 5. Проверьте работоспособность восстановленной ВМ {params[number=1.5;position=prefix;anchor=vm_check]}

Найдите восстановленную ВМ в VK Cloud (`<PID_ПРОЕКТА>_cloud_agent`), [выполните](/ru/computing/iaas/instructions/vm/vm-manage) произвольные операции над ней.

## Удалите неиспользуемые ресурсы

Работающие ВМ потребляют вычислительные ресурсы. Если они вам больше не нужны:

- [Удалите](/ru/computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete) ВМ `Ubuntu-DR`.
- Удалите резервную инфраструктуру `VK-Cloud-infra` через [личный кабинет](https://dr.mcs-cloud.ru) Хайстекс Акура.
- [Удалите](/ru/networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-delete) Floating IP-адрес, если он был создан во время восстановления.