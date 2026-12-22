# {heading(Блоктық сақтау дисктерінің өнімділігі)[id=iaas-volume-sla]}

{include(/kz/_includes/_translated_by_ai_kz.md)}

{var(cloud)} деректерді сақтау жүйесінде әртүрлі типтегі дисктер қолданылады:

- HDD;
- SSD;
- High-IOPS SSD;
- High-IOPS HA SSD;
- Low Latency NVMe.

Толығырақ — {var(cloud)} қызметіндегі {linkto(../../../../../computing/iaas/concepts/data-storage/disk-types#iaas-disk-types)[text=блоктық сақтау дисктері]} туралы бөлімде.

Дисктің әрбір түрі үшін кестеде күтілетін өнімділік сипаттамалары келтірілген. Дисктердің саны мен өлшемі бойынша квоталар мен шектеулер {linkto(../../../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits)[text=Квоталар мен шектеулер]} мақаласында келтірілген.

{note:info}
Барлық диск түрлері үшін кешігу (latency) мәндері күтілетін мәндер болып табылады және анықтама ретінде көрсетілген.
{/note}

[cols="2,1,1,1,1,1", options="header"]
|===
|Диск түрі<br/>(API-дегі атауы)
|Оқу, IOPS<br/>мин.—макс.
|Оқу,<br/>IOPS/ГБ
|Жазу, IOPS <br/>мин.—макс.
|Жазу,<br/>IOPS/ГБ
|Кешігу, мс<br/>макс.

|Желілік HDD-диск<br/>(ceph-hdd)
|300–2000
|1
|150–800
|1
|20

|Желілік SSD-диск<br/>(ceph-ssd)
|1000–16000
|30
|500–8000
|15
|3

|High-IOPS SSD<br/>(high-iops)
|10000–45000
|30
|5000–30000
|25
|1

|High-IOPS HA SSD<br/>(high-iops-ha)
|7500–35000
|25
|2000–12000
|15
|1

|Low Latency NVMe<br/>(ef-nvme)
|10000–75000
|75
|5000–50000
|35
|0,5
|===

{note:info}
Дисктің өнімділігі оның көлеміне байланысты. Кейбір жағдайларда деректерді өңдеу жылдамдығын арттыру үшін дисктің өлшемін үлкейту жеткілікті.
{/note}

## {heading(Желілік HDD-диск)[id=iaas-volume-sla-hdd]}

Төменде әртүрлі көлемдегі желілік HDD-дисктер үшін күтілетін өнімділік сипаттамалары берілген.

[cols="1,1,1,1,1", options="header"]
|===
|Өлшемі, ГБ
|Оқу, IOPS<br/>bs=4k,<br/>iodepth=32
|Оқу, МБ/с<br/>bs=1M,<br/>iodepth=16
|Жазу, IOPS<br/>bs=4k,<br/>iodepth=32
|Жазу, МБ/с<br/>bs=1M,<br/>iodepth=16

|10
|300
|38
|150
|19

|50
|300
|38
|150
|19

|128
|300
|38
|150
|19

|256
|300
|38
|250
|31

|512
|500
|63
|500
|63

|1024
|1000
|125
|800
|100

|1540
|1500
|188
|800
|100

|2048
|2000
|250
|800
|100
|===

Мұнда `bs` және `iodepth` — {linkto(#iaas-volume-sla-volume-test)[text=өнімділікті тестілеу]} параметрлері.

## {heading(Желілік SSD-диск)[id=iaas-volume-sla-ssd]}

Төменде әртүрлі көлемдегі желілік SDD-дисктер үшін күтілетін өнімділік сипаттамалары берілген.

[cols="1,1,1,1,1", options="header"]
|===
|Өлшемі, ГБ
|Оқу, IOPS<br/>bs=4k,<br/>iodepth=32
|Оқу, МБ/с<br/>bs=1M,<br/>iodepth=16
|Жазу, IOPS<br/>bs=4k,<br/>iodepth=32
|Жазу, МБ/с<br/>bs=1M,<br/>iodepth=16

|10
|1000
|125
|500
|63

|50
|1500
|188
|750
|94

|128
|3000
|375
|1500
|188

|256
|7500
|400
|3750
|400

|512
|15000
|400
|7500
|400

|1024
|16000
|400
|8000
|400

|1540
|16000
|400
|8000
|400

|2048
|16000
|400
|8000
|400
|===

Мұнда `bs` және `iodepth` — {linkto(#iaas-volume-sla-volume-test)[text=өнімділікті тестілеу]} параметрлері.

## {heading(High-IOPS SSD)[id=iaas-volume-sla-high-iops-ssd]}

Төменде әртүрлі көлемдегі High-IOPS SSD желілік дисктері үшін күтілетін өнімділік сипаттамалары берілген.

[cols="1,1,1,1,1", options="header"]
|===
|Өлшемі, ГБ
|Оқу, IOPS<br/>bs=4k,<br/>iodepth=32
|Оқу, МБ/с<br/>bs=1M,<br/>iodepth=16
|Жазу, IOPS<br/>bs=4k,<br/>iodepth=32
|Жазу, МБ/с<br/>bs=1M,<br/>iodepth=16

|10
|10000
|500
|5000
|500

|50
|10000
|500
|5000
|500

|128
|10000
|500
|5000
|500

|256
|10000
|500
|6250
|500

|512
|15000
|500
|12500
|500

|1024
|30000
|500
|25000
|500

|1540
|45000
|500
|30000
|500

|2048
|45000
|500
|30000
|500
|===

Мұнда `bs` және `iodepth` — {linkto(#iaas-volume-sla-volume-test)[text=өнімділікті тестілеу]} параметрлері.

## {heading(High-IOPS HA SSD)[id=iaas-volume-sla-high-iops-ha-ssd]}

Төменде әртүрлі көлемдегі High-IOPS HA SSD желілік дисктері үшін күтілетін өнімділік сипаттамалары берілген.

[cols="1,1,1,1,1", options="header"]
|===
|Өлшемі, ГБ
|Оқу, IOPS<br/>bs=4k,<br/>iodepth=32
|Оқу, МБ/с<br/>bs=1M,<br/>iodepth=16
|Жазу, IOPS<br/>bs=4k,<br/>iodepth=32
|Жазу, МБ/с<br/>bs=1M,<br/>iodepth=16

|10
|7500
|375
|2000
|250

|50
|7500
|375
|2000
|250

|128
|7500
|375
|2000
|250

|256
|7500
|375
|3750
|300

|512
|12500
|375
|7500
|300

|1024
|25000
|375
|12000
|300

|1540
|35000
|375
|12000
|300

|2048
|35000
|375
|12000
|300
|===

Мұнда `bs` және `iodepth` — {linkto(#iaas-volume-sla-volume-test)[text=өнімділікті тестілеу]} параметрлері.

## {heading(Low Latency NVMe)[id=iaas-volume-sla-llnvme]}

Төменде әртүрлі көлемдегі Low Latency NVMe локальды дисктері үшін толық күтілетін өнімділік сипаттамалары берілген.

[cols="1,1,1,1,1", options="header"]
|===
|Өлшемі, ГБ
|Оқу, IOPS<br/>bs=4k,<br/>iodepth=32
|Оқу, МБ/с<br/>bs=1M,<br/>iodepth=16
|Жазу, IOPS<br/>bs=4k,<br/>iodepth=32
|Жазу, МБ/с<br/>bs=1M,<br/>iodepth=16

|10
|10000
|500
|5000
|500

|50
|10000
|500
|5000
|500

|128
|10000
|500
|5000
|500

|256
|18750
|586
|8750
|500

|512
|37500
|1172
|17500
|547

|1024
|75000
|1200
|35000
|900

|1540
|75000
|1200
|50000
|900

|2048
|75000
|1200
|50000
|900
|===

Мұнда `bs` және `iodepth` — {linkto(#iaas-volume-sla-volume-test)[text=өнімділікті тестілеу]} параметрлері.

## {heading(Дисктердің өнімділігін тестілеу)[id=iaas-volume-sla-volume-test]}

1. Тестілеуден бұрын мына шарттардың орындалатынын тексеріңіз:

   - диск {linkto(../../../../../computing/iaas/instructions/vm/vm-root-replace#iaas-vm-root-replace)[text=жүктелмейтін]} диск болуы керек;
   - дискке операциялық жүйе тарапынан жүктеме түспеуі керек.

   Осы шарттар орындалған кезде IOPS өлшеудің күтілетін нәтижелері:

   [cols="3,2", options="header"]
   |===
   |Тестілеу түрі
   |Нәтиже, IOPS

   |4 КБ блоктармен 32 ағында оқу және жазу
   |Мақсатты өнімділікке сәйкес

   |8 КБ блоктармен 32 ағында оқу және жазу
   |Мақсатты өнімділіктің кемінде 75%-ы

   |16 КБ блоктармен 32 ағында оқу және жазу
   |Мақсатты өнімділіктің кемінде 50%-ы
   |===

1. Дискті тестілеңіз.

   {tabs}

   {tab(Windows)}

   Оқу және жазу кезіндегі IOPS өлшеу үшін DiskSpd немесе FIO утилиталарын қолданыңыз.

   {note:info}
   DiskSpd және FIO көмегімен алынған өлшеу нәтижелері әртүрлі болуы мүмкін. DiskSpd — Windows ОС-нда дисктерді тестілеуге арналған Microsoft жасаған және ұсынған утилита.
   {/note}

   **DiskSpd**

   1. Командалық жолды администратор атынан іске қосыңыз.
   1. `temp` каталогын және кемінде 10 ГБ өлшемді бос файл жасаңыз:

      ```console
      md C:\temp
      fsutil file createnew C:\temp\test.bin 10485760000
      ```

   1. [Утилитаны жүктеп алыңыз](https://github.com/microsoft/diskspd/releases/latest) және қажетті каталогқа тарқатыңыз.
   1. Тарқатылған утилитаның `amd64` каталогына өтіңіз.
   1. `diskspd` командасын тест түріне сәйкес параметрлермен орындаңыз:

      - `-w` — жазу операцияларының пайызы, оқу тесті үшін `-w0`, жазу тесті үшін `-w100`;
      - `-b` — блок өлшемі байтпен.

      `diskspd` командасының барлық параметрлерінің толық сипаттамасы — [ресми құжаттамада](https://github.com/Microsoft/diskspd/wiki/Command-line-and-parameters).

      - 4 КБ блоктармен кездейсоқ жазу тесті:

        ```console
        diskspd -Suw -b4K -o1 -t32 -r -w100 C:\temp\test.bin > C:\temp\random_write_results.txt
        ```

      - 4 КБ блоктармен кездейсоқ оқу тесті:

        ```console
        diskspd -Suw -b4K -o1 -t32 -r -w0 C:\temp\test.bin > C:\temp\random_read_results.txt
        ```

   **FIO**

   1. FIO қызметін [жүктеп алыңыз](https://bsdio.com/fio/) және орнатыңыз.
   1. `fio` командасын тест түріне сәйкес параметрлермен орындаңыз:

      - `--rw` — `randread` немесе `randwrite`.
      - `--bs` — блок өлшемі.
      - `--filename` — тестілік файл атауы.
      - `--rate_iops` — мақсатты IOPS мәні (міндетті емес). Бұл параметрді мақсатты IOPS мәнін тестілеу кезінде кешігу (latency) дәлірек мәнін алу үшін қолданыңыз.

      Команданың барлық параметрлерінің толық сипаттамасы — [FIO құжаттамасында](https://fio.readthedocs.io/en/latest/fio_doc.html#command-line-options).

      - 4 КБ блоктармен кездейсоқ жазу тесті:

        {note:err}
        `filename` параметріне қажетті деректері бар файлдың атауын көрсетпеңіз! Жазу тесттерінде бұл файлдың мазмұны қайта жазылады.
        {/note}

        {tabs}

        {tab(PowerShell)}

        ```console
        fio `
           --name=randwrite `
           --iodepth=32 `
           --rw=randwrite `
           --bs=4k `
           --direct=1 `
           --size=10G `
           --numjobs=1 `
           --runtime=240 `
           --group_reporting `
           --filename=C:\Users\ADMIN\test
        ```

        {/tab}

        {tab(Командалық жол)}

        ```console
        fio ^
           --name=randwrite ^
           --iodepth=32 ^
           --rw=randwrite ^
           --bs=4k ^
           --direct=1 ^
           --size=10G ^
           --numjobs=1 ^
           --runtime=240 ^
           --group_reporting ^
           --filename=C:\Users\ADMIN\test
        ```

        {/tab}

        {/tabs}

      - 4 КБ блоктармен кездейсоқ оқу тесті:

        {tabs}

        {tab(PowerShell)}

        ```console
        fio `
           --name=randread `
           --iodepth=32 `
           --rw=randread `
           --bs=4k `
           --direct=1 `
           --size=10G `
           --numjobs=1 `
           --runtime=240 `
           --group_reporting `
           --filename=C:\Users\ADMIN\test
        ```

        {/tab}

        {tab(Командалық жол)}

        ```console
        fio ^
           --name=randread ^
           --iodepth=32 ^
           --rw=randread ^
           --bs=4k ^
           --direct=1 ^
           --size=10G ^
           --numjobs=1 ^
           --runtime=240 ^
           --group_reporting ^
           --filename=C:\Users\ADMIN\test
        ```

        {/tab}

        {/tabs}

   {/tab}

   {tab(Linux)}

   Оқу және жазу кезіндегі IOPS өлшеу үшін FIO утилитасын қолданыңыз.

   {note:info}
   Бұл әдістеме тек `ext2`, `ext3`, `ext4` немесе `xfs` файлдық жүйесі бар бөлімдерді тестілеу үшін қолданылады.
   {/note}

   1. Пакеттер тізімін жаңартыңыз:

      ```console
      sudo apt update
      ```

   1. FIO қызметін орнатыңыз:

      ```console
      sudo apt install fio
      ```

   1. `fio` командасын тест түріне сәйкес параметрлермен орындаңыз:

      - `--rw` — `randread` немесе `randwrite`.
      - `--bs` — блок өлшемі.
      - `--filename` — тестілік файл атауы. Пайдаланушыда тесттерді іске қосу үшін `filename` файлына оқу және жазу құқықтары болуы керек.
      - `--rate_iops` — мақсатты IOPS мәні (міндетті емес). Бұл параметрді мақсатты IOPS мәнін тестілеу кезінде кешігу (latency) дәлірек мәнін алу үшін қолданыңыз.

      Команданың барлық параметрлерінің толық сипаттамасы — [FIO құжаттамасында](https://fio.readthedocs.io/en/latest/fio_doc.html#command-line-options).

      - 4 КБ блоктармен кездейсоқ жазу тесті:

        {note:err}
        `filename` параметріне қажетті деректері бар файлдың атауын көрсетпеңіз! Жазу тесттерінде бұл файлдың мазмұны қайта жазылады.
        {/note}

        ```console
        fio \
           --name=randwrite \
           --ioengine=libaio \
           --iodepth=32 \
           --rw=randwrite \
           --bs=4k \
           --direct=1 \
           --size=512M \
           --numjobs=1 \
           --runtime=240 \
           --group_reporting \
           --filename=/home/user/test
        ```

      - 4 КБ блоктармен кездейсоқ оқу тесті:

        ```console
        fio \
           --name=randread \
           --ioengine=libaio \
           --iodepth=32 \
           --rw=randread \
           --bs=4k \
           --direct=1 \
           --size=512M \
           --numjobs=1 \
           --runtime=240 \
           --group_reporting \
           --filename=/home/user/test
        ```

   {/tab}

   {/tabs}

1. Барлық шарттар орындалған кезде тест нәтижелері көрсетілген мәндерге сәйкес келмесе, [техникалық қолдау көрсету қызметіне](/kz/contacts) хабарласыңыз.
1. Тестілеу аяқталғаннан және нәтижелер өңделгеннен кейін дисктегі орынды босату үшін үлкен өлшемді тестілік файлдарды жойыңыз. {var(cloud)} ресурстарын пайдалану бойынша квоталар мен шектеулер {linkto(../../../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits)[text=Квоталар мен шектеулер]} мақаласында келтірілген.
