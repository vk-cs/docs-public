# OpenStack CLI-ға қосу {params[number=1;position=prefix;anchor=tools-cli-openstack]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


OpenStack пәрмен жолы интерфейсі (OpenStack CLI) VK Cloud сервистерімен консоль арқылы жұмыс істеуге мүмкіндік береді.









## Дайындық қадамдар {params[number=1.1;position=prefix;anchor=openstack-prepare]}



<tabs>
<tablist>
<tab>Ubuntu, Debian</tab>
<tab>CentOS</tab>
<tab>macOS</tab>
<tab>Windows</tab>
</tablist>
<tabpanel>



1. Егер Python 3 және virtualenv әлі орнатылмаған болса, оларды орнатыңыз:

   ```console
   sudo apt update
   sudo apt install python3 virtualenv
   ```

1. Егер pip3 әлі орнатылмаған болса, оны орнатыңыз:

   ```console
   sudo apt install python3-pip
   ```

1. OpenStack-пен жұмыс істеу үшін виртуалды ортаны жасаңыз және белсендіріңіз:

   ```console
   virtualenv env
   source env/bin/activate
   ```

</tabpanel>
<tabpanel>



<info>


Нұсқаулық CentOS 8 үшін жазылған. ОЖ-ның басқа нұсқалары үшін командалар өзгеше болуы мүмкін.

</info>

1. Егер Python 3 және virtualenv әлі орнатылмаған болса, оларды орнатыңыз:

   ```console
   sudo dnf update -y
   sudo dnf install python3 -y
   sudo dnf install virtualenv -y
   ```

1. Егер pip3 әлі орнатылмаған болса, оны орнатыңыз:

   ```console
   sudo dnf install python3-pip -y
   ```

</tabpanel>
<tabpanel>



1. Егер Python 3 және pip3 әлі орнатылмаған болса, оларды орнатыңыз:

   ```console
   brew install python3
   ```

1. Егер virtualenv әлі орнатылмаған болса, оны орнатыңыз:

   ```console
   pip3 install virtualenv
   ```

</tabpanel>
<tabpanel>



<info>


Нұсқаулық Python 3.10.11 және Microsoft C++ Build Tools 2022 мысалында жазылған. Бағдарламалардың басқа нұсқалары үшін компоненттердің атаулары мен нұсқалары өзгеше болуы мүмкін.

</info>

1. [Python 3](https://www.python.org/downloads/windows/) жүктеп алыңыз және орнатыңыз.
1. [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/ru/visual-cpp-build-tools/) жүктеп алыңыз және іске қосыңыз.
1. **Отдельные компоненты** қойындысына өтіп, тізімнен мыналарды таңдап орнатыңыз:

   - `Средства CMake C++ для Windows`. Бұл компонентті таңдағанда `MSVC версии 143 — VS 2022 С++ x64/x86 Build Tools (последняя версия)` компоненті автоматты түрде таңдалады.
   - `Пакет SDK для Windows 10`.

</tabpanel>
</tabs>

## 1. OpenStack клиентін орнатыңыз {params[number=1.2;position=prefix;anchor=openstack-install]}




1. Openstack CLI орнатыңыз:

   <tabs>
   <tablist>
   <tab>Ubuntu, Debian, CentOS</tab>
   <tab>macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   pip3 install python-openstackclient
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   brew install openstackclient
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   pip install python-openstackclient
   ```

   
   
   </tabpanel>
   </tabs>

1. OpenStack CLI орнатылғанын тексеріңіз:

   ```console
   openstack --version
   ```

   Егер OpenStack CLI дұрыс орнатылған болса, жауапта нұсқа нөмірі қайтарылады.








## 2. (Қалауыңыз бойынша) Қосымша пакеттерді орнатыңыз {params[number=1.3;position=prefix;anchor=openstack-install-package]}





1. Жеке OpenStack сервистерімен жұмыс істеуге арналған пакеттерді орнатыңыз:

   ```console
   pip3 install python-<НАЗВАНИЕ_СЕРВИСА>client
   ```

   Сервистер атаулары:

   - `cinder` — блоктық сақтау орны мен кеңейтімдерінің API;
   - `glance` — образдар API;
   - `heat` — оркестрлеу API;
   - `neutron` — желілер API;
   - `nova` — бұлттық есептеулер (ВМ) мен кеңейтімдерінің API;
   - `octavia` — жүктемені теңгеруші API;
   - `sahara` — үлкен деректерді өңдеу API;
   - `trove` — дерекқорлар API.

2. Manila CLI ортақ файлдық сақтау орны клиентін мына команда көмегімен орнатыңыз:

   ```console
   pip3 install "python-manilaclient==4.9.1"
   ```

   <info>

   
   `python-manilaclient` пакетінің ұсынылатын нұсқалары: 4.9.1 немесе одан жоғары. Ескілеу нұсқа қажет болса, 4.4.2 нұсқасын пайдаланыңыз.

   `python-manilaclient` басқа нұсқаларын пайдаланғанда `openstack share network` командалары қате беруі мүмкін.
   

   </info>







## 3. Аутентификациядан өтіңіз {params[number=1.4;position=prefix;anchor=openstack-authorize]}






1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Екі факторлы аутентификацияның [қосылғанына](../../../access/iam/instructions/manage-2fa#iam-manage-2fa-on) және API арқылы қолжетімділіктің [белсендірілгеніне](../../api/rest-api/enable-api#rest-api-enable-activate) көз жеткізіңіз.

   <warn>

   
   Екі факторлы аутентификацияны өшірсеңіз, API арқылы қолжетімділік автоматты түрде өшіріледі және OpenStack CLI мен басқа API құралдарымен жұмыс істеу мүмкін болмайды.
   

   </warn>
   

1. Жобаны таңдаңыз.
1. Бет тақырыбындағы пайдаланушы атын басып, **Жоба баптаулары** тармағын таңдаңыз.
1. **API арқылы қатынау** қойындысына өтіңіз.
1. **openrc 3-нұсқасын жүктеп алу** түймесін басыңыз. `<НАЗВАНИЕ_ПРОЕКТА>-openrc.sh` атауы бар файл жүктеледі.
1. Аутентификацияға арналған есептік деректерді орта айнымалыларында көрсетіңіз.

   <tabs>
   <tablist>
   <tab>Ubuntu, Debian, CentOS, macOS</tab>
   <tab>Windows (cmd)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

    1. Скриптті орындауды іске қосыңыз:

       ```console
       source <НАЗВАНИЕ_ПРОЕКТА>-openrc.sh
       ```

    1. Жоба пайдаланушысының құпиясөзін енгізіңіз.

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. `<НАЗВАНИЕ_ПРОЕКТА>-openrc.sh` файлынан параметрлер мәндерін тырнақшасыз көшіріп, командаларды орындаңыз:

       ```console
       set OS_INTERFACE=<OS_INTERFACE>
       set OS_IDENTITY_API_VERSION=<OS_IDENTITY_API_VERSION>
       set OS_PROJECT_ID=<OS_PROJECT_ID>
       set OS_REGION_NAME=<OS_REGION_NAME>
       set OS_USER_DOMAIN_NAME=<OS_USER_DOMAIN_NAME>
       set OS_USERNAME=<OS_USERNAME>
       set OS_AUTH_URL=<OS_AUTH_URL>
       ```

    1. Команданы орындау арқылы құпиясөзді көрсетіңіз:

       ```console
       set OS_PASSWORD=<ПАРОЛЬ>
       ```

       Мұнда `<ПАРОЛЬ>` — жоба пайдаланушысының құпиясөзі.

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. `<НАЗВАНИЕ_ПРОЕКТА>-openrc.sh` файлынан деректерді көшіріп, командаларды орындаңыз:

       ```console
       $env:OS_INTERFACE = "<OS_INTERFACE>"
       $env:OS_IDENTITY_API_VERSION = "<OS_IDENTITY_API_VERSION>"
       $env:OS_PROJECT_ID = "<OS_PROJECT_ID>"
       $env:OS_REGION_NAME = "<OS_REGION_NAME>"
       $env:OS_USER_DOMAIN_NAME = "<OS_USER_DOMAIN_NAME>"
       $env:OS_USERNAME = "<OS_USERNAME>"
       $env:OS_AUTH_URL = "<OS_AUTH_URL>"
       ```

    1. Команданы орындау арқылы құпиясөзді көрсетіңіз:

       ```console
       $env:OS_PASSWORD = "<ПАРОЛЬ>"
       ```

       Мұнда `<ПАРОЛЬ>` — жоба пайдаланушысының құпиясөзі.

   
   
   </tabpanel>
   </tabs>
   




## 4. OpenStack CLI-дің жұмысқа дайындығын тексеріңіз {params[number=1.5;position=prefix;anchor=openstack-check]}







1. OpenStack клиентінің бар-жоғын тексеріңіз:

   ```console
   openstack --version
   ```

   Егер OpenStack клиенті орнатылған болса, консоль шығысында оның нұсқасы көрсетіледі.

2. Команданы орындау арқылы орта айнымалыларының жобаға сәйкес келетініне көз жеткізіңіз:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   <tab>Windows (cmd)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   env | grep OS_
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   set | findstr OS_
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   gci env: | where name -like 'OS_*'
   ```

   
   
   </tabpanel>
   </tabs>

   Орта айнымалыларында жобаға сәйкес келетін аутентификацияға арналған есептік деректер болуы керек.

3. OpenStack клиентін пайдаланатын команданы орындаңыз, мысалы:

   ```console
   openstack project list
   ```

   Консоль шығысында қолжетімді жобалар тізімі көрсетілуі керек.



## OpenStack CLI командаларының мысалдары {params[number=1.6;position=prefix;anchor=openstack-example]}








- Қолжетімді конфигурация шаблондарының тізімін қарау:

   ```console
   openstack flavor list
   ```

  <details>
  <summary>Команданы орындау нәтижесінің мысалы</summary>


   ```console
   +--------------------------------------+-------------------+-------+------+-----------+-------+-----------+
   | ID                                   | Name              |   RAM | Disk | Ephemeral | VCPUs | Is Public |
   +--------------------------------------+-------------------+-------+------+-----------+-------+-----------+
   | 00bbf595-aa67-437a-b566-92cbe8d00941 | STD2-16-32        | 32768 |    0 |         0 |    16 | True      |
   | 03c66e24-b386-4ceb-91f8-36e898d7fa72 | STD3-1-2          |  2048 |    0 |         0 |     1 | True      |
   | 04db9642-04fe-474b-89cb-c5a778be9ef3 | STD2-6-24         | 24576 |    0 |         0 |     6 | True      |
   | 0c5d5d41-1317-4331-ab58-9c9e04da50d6 | STD2-4-12         | 12288 |    0 |         0 |     4 | True      |
   | 17f80791-c0dd-4124-adaa-8c4a83fa0c51 | STD2-8-16         | 16384 |    0 |         0 |     8 | True      |
   | 19ad4a49-5b3d-43bc-a61d-b4b8b44c9842 | STD3-16-64        | 65536 |    0 |         0 |    16 | True      |
   | 19dc16ec-6d6c-4a34-af1a-ff5cbb056bed | STD3-6-12         | 12288 |    0 |         0 |     6 | True      |
   ```

  
  </details>

- Жеке образ туралы ақпаратты шығару:

   ```console
   openstack image show c6320138-035f-40d8-XXXX-e814edb2ce5f
   ```

  <details>
  <summary>Команданы орындау нәтижесінің мысалы (қысқартылған шығыс)</summary>


    ```console
    +------------------+------------------------------------------------------+
    | Field            | Value                                                |
    +------------------+------------------------------------------------------+
    | checksum         | 896ea37e28d82a548cedf1e0aa92XXXX                     |
    | container_format | bare                                                 |
    | created_at       | 2023-03-29T14:06:44Z                                 |
    | disk_format      | raw                                                  |
    | file             | /v2/images/c6320138-035f-40d8-XXXX-e814edb2ce5f/file |
    | id               | c6320138-035f-40d8-XXXX-e814edb2ce5f                 |
    | min_disk         | 0                                                    |
    | min_ram          | 0                                                    |
    | name             | Alt-Linux-P9-Starter-Kit                             |
    | owner            | b5b7ffd4ef0547e5b222f44555dfXXXX                     |
    | properties       | base_image_ref='1a8aa332-d8ef-4c40-XXXX-cade8b59aea3'|
    | protected        | False                                                |
    | schema           | /v2/schemas/image                                    |
    | size             | 1653604352                                           |
    | status           | active                                               |
    | tags             |                                                      |
    | updated_at       | 2023-03-29T14:08:15Z                                 |
    | visibility       | private                                              |
    +------------------+------------------------------------------------------+
    ```

  
  </details>
- [Қолжетімділік аймақтарының](../../../start/concepts/architecture#architecture-az) тізімін шығару:

  ```console
  openstack availability zone list
  ```

  <details>
  <summary>Команданы орындау нәтижесінің мысалы (қысқартылған шығыс)</summary>


  ```console
  +-----------+-------------+
  | Zone Name | Zone Status |
  +-----------+-------------+
  | MS1       | available   |
  | GZ1       | available   |
  | ME1       | available   |
  | PA2       | available   |
  +-----------+-------------+
  ```

  
  </details>
  
