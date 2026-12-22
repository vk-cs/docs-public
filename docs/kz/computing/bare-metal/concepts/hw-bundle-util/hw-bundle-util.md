# hw-bundle-util диагностикалық утилитасы {params[number=1;position=prefix;anchor=bare-metal-concepts-hw-bundle-util]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

`hw-bundle-util` — VK Cloud жасаған, Bare Metal серверінің диагностикалық деректерін жинауға арналған Linux утилитасы. Утилита жабдық пен ОЖ туралы мәліметтерді бір архивке жинайды, мысалы, [техникалық қолдау қызметіне](/kz/contacts) жүгіну үшін.

Утилитаны пайдаланушы ОЖ-де қолмен іске қосады. Мынадай Linux дистрибутивтері (`amd64` және `arm64`) қолдау табады:
- Ubuntu 18.04/20.04/22.04/24.04,
- Debian 10/11/12,
- CentOS 8, CentOS Stream 9,
- AlmaLinux 8/9,
- Rocky Linux 8/9,
- РЕД ОС 7/8.

Диагностикалық ақпараттың бір бөлігі тек суперпайдаланушы құқықтарымен қолжетімді, сондықтан `hw-bundle-util` утилитасын `sudo` арқылы немесе тікелей `root` тіркелгісінен [іске қосу](../../instructions/hw-bundle-util#bare-metal-instructions-hw-bundle-util) ұсынылады.

Утилита пайдаланушы деректерін және ОЖ параметрлерін өзгертпейді. Іске қосқаннан кейін орындалатын файлдың жанында диагностикалық [ақпаратты](#bare-metal-concepts-hw-bundle-util-collect) жинауға арналған директория жасалады. Әдепкі бойынша `hw-bundle-util` сәтті орындалып, [есеп](#bare-metal-concepts-hw-bundle-util-report) қалыптастырылғаннан кейін барлық уақытша файлдар жойылады. Қажет болса, өз іске қосу [параметрлеріңізді](#bare-metal-concepts-hw-bundle-util-launch) беруге болады.

## Жиналатын ақпарат {params[number=1.1;position=prefix;anchor=bare-metal-concepts-hw-bundle-util-collect]}

Жүйенің әртүрлі құрамдастары туралы ақпарат жинау үшін Linux дистрибутивтерінің көпшілігінде қолжетімді көмекші утилиталар пайдаланылады, сондай-ақ `procfs` виртуалды файлдық жүйесінен жүйелік ақпарат оқылады.

`hw-bundle-util` мынадай дереккөздерді пайдаланады:

- Bare Metal серверінің платформасы сипаттамалары (аналық плата, процессор, жады, BIOS/UEFI нұсқасы): `dmidecode`.
- ОЖ параметрлері және жүйелік көрсеткіштер: `hostname`, `hostnamectl`, `lscpu`, `/proc/cpuinfo`, `uname`, `/etc/os-release`, `/proc/uptime`, `/proc/loadavg`.
- Жедел жады күйі: `free -h`, `/proc/meminfo`.
- Файлдық жүйе және жинақтауыштар параметрлері: `lsblk`, `blkid`, `/sys/block`, `/proc/partitions`.
- SMART көрсеткіштері: табылған әрбір құрылғы бойынша `smartctl` кеңейтілген шығысы.
- EDAC ішкі жүйесінен жабдықтың жұмысындағы қателер: `/sys/devices/system/edac`, `ras-mc-ctl`, `edac-util`, `/var/log/mcelog`, `rasdaemon` және ядро журналы (`dmesg`) жазбалары.
- Соңғы 24 сағаттағы `dmesg -T` ядро журналы, `journalctl --dmesg` және `/var/log/kern.log` файлының соңғы жазбалары.
- Желі күйі: `ethtool` арқылы желі интерфейстерінің параметрлері, DNS конфигурациясы және `vk.ru` мен `cloud.vk.ru` атауларының шешілуін тексеру (`dig`), шлюзге, `vk.ru` және `cloud.vk.ru` мекенжайларына, сондай-ақ `8.8.8.8`, `8.8.4.4`, `77.88.8.8`, `77.88.8.88` жалпыға ортақ DNS серверлеріне байланысты тексеру (`ping`).
- Ағымдағы уақыт және жүйелік уақыт параметрлері: `date`, `timedatectl`.
- Жүйелік файлдар: `/proc/cmdline`, `/proc/uptime`, `/proc/cpuinfo`, `/proc/meminfo`, `/proc/sys/kernel/tainted`, `/etc/os-release` көшірмелері, `/var/log/syslog` немесе `/var/log/messages` файлының соңғы 10000 байты.

Желі жылдамдығы тексерілмейді.

## Есеп мазмұны {params[number=1.2;position=prefix;anchor=bare-metal-concepts-hw-bundle-util-report]}

Утилита жұмысын аяқтағаннан кейін орындалатын файлдың жанында мынадай құрылымы бар `bmaas-bundle.tar.gz` архиві жасалады:

```text
bmaas-bundle.tar.gz
├── log.log
└── bundle/
    ├── hw-bundle-util.version
    ├── sanitize.legend
    ├── collect/
    ├── exec/
    │   └── <ПРОВЕРКА>/
    │       ├── <ИМЯ_УТИЛИТЫ>[.<УТОЧНЕНИЕ>].stdout
    │       ├── <ИМЯ_УТИЛИТЫ>[.<УТОЧНЕНИЕ>].stderr
    │       ├── <ИМЯ_УТИЛИТЫ>.version
    │       └── legend
    └── collection.incomplete
```
Мұндағы:

- `log.log`: `hw-bundle-util` жұмысының журналы.
- `bundle/hw-bundle-util.version`: есеп жиналған `hw-bundle-util` нұсқасы.
- `bundle/sanitize.legend`: есеп буып-түйілместен бұрын ядроны жүктеу параметрлерінде ауыстырылған мәндердің тізбесі.
- `bundle/collect/`: жүйеден көшірілген ОЖ файлдары. `/proc/cmdline` көшірмесі алдын ала құпия деректерден тазартылады.
- `bundle/exec/<ПРОВЕРКА>/`: көмекші утилиталарды шақыру нәтижелері. Әрбір тексеру үшін бөлек директория жасалады, онда мыналар болады:

  - `<ИМЯ_УТИЛИТЫ>[.<УТОЧНЕНИЕ>].stdout` және `<ИМЯ_УТИЛИТЫ>[.<УТОЧНЕНИЕ>].stderr`: `stdout` стандартты ағынынан, сондай-ақ `stderr` стандартты қате ағынынан шығыс жазылған файлдар. Көмекші утилитаның жұмысы кезінде диагностикалық және жөндеу хабарламалары болмаса, `stderr` файлы болмайды.

    Мұндағы `<УТОЧНЕНИЕ>` — тексеру туралы қосымша ақпарат. Мысалы, `ethtool` үшін интерфейс атауы нақтыланады: `ethtool.eth0`.

  - `<ИМЯ_УТИЛИТЫ>.version`: көмекші утилита нұсқасы.
  - `legend`: көмекші утилитаны іске қосу туралы жиынтық — аргументтер және нәтиженің жоқ болу себептері.

- `bundle/collection.incomplete`: орындау мүмкін болмаған тексерулердің тізбесі және себептері. Файл деректер толық жиналмаған жағдайда ғана жасалады, мысалы, жүйеде қажетті көмекші утилита болмаса немесе root құқықтарынсыз іске қосылса.

Есеп жасалғанға дейін ядроны жүктеу параметрлеріндегі тіркелгі деректері тазартылады. Жою құпия ақпаратты сақтаудың белгілі үлгілері бойынша, сондай-ақ `password`, `passwd`, `token`, `secret`, `credential`, `apikey`, `api_key`, `accesskey`, `access_key` кілт сөздері бойынша орындалады. Жойылған мәннің орнында `secret:S0:secret-key:len=<КОЛИЧЕСТВО_СИМВОЛОВ>:fp=<ОТПЕЧАТОК>` түріндегі жазба қалады, жолдың қалған бөлігі өзгермейді. Мұндағы `<ОТПЕЧАТОК>` — бір құпия үшін бірдей таңбалар тізбегі. Осылайша құпияның мазмұнын ашпай, қандай құпия қайда пайдаланылатынын білуге болады. Утилитаны қайта іске қосса, жаңа архивте бірдей құпиялардың жазбалары өзгереді. Бұл ізқалдырғыш әр іске қосқан сайын қайта жасалатындықтан болады.

Тазарту `collect/cmdline` файлына, сондай-ақ `exec/kernel/dmesg.stdout` және `journalctl.stdout` шығысына қолданылады. Қалған мазмұн архивке өзгеріссіз кіреді: көмекші утилиталардың шығысы, `/proc`, `/sys` және `/etc` ішіндегі файлдардың көшірмелері, утилитаның өз жұмыс журналы. `/var/log/syslog` немесе `/var/log/messages` және `/var/log/kern.log` файлдарынан архивке файлдың бүкіл мазмұны емес, тек соңғы жазбалар енгізіледі.

<warn>


`hw-bundle-util` ішіндегі құпияларды іздеу әдісі құпия ақпаратты сақтаудың барлық мүмкін форматтарын қамтымайды. Алынған есепті Bare Metal серверінің шегінен тыс беруден бұрын нәтижені тексеру ұсынылады.

</warn>

## Командалар және іске қосу параметрлері {params[number=1.3;position=prefix;anchor=bare-metal-concepts-hw-bundle-util-launch]}

Іске қосу пішімі:

```console
./hw-bundle-util [КОМАНДА] [ПАРАМЕТРЫ]
```

### Командалар {params[number=1.3.1;position=prefix;anchor=bare-metal-concepts-hw-bundle-util-launch-command]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 80%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Команда</th>
<th class="tableblock halign-left valign-top">Мақсаты</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`collect`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диагностикалық деректерді жинау. Команда көрсетілмесе, әдепкі бойынша пайдаланылады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`version`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Утилита нұсқасын шығару</p></td>
</tr>
</tbody>
</table>

### Параметрлер {params[number=1.3.2;position=prefix;anchor=bare-metal-concepts-hw-bundle-util-launch-options]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 14.2857%;">
<col style="width: 57.1429%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Әдепкі мәні</th>
<th class="tableblock halign-left valign-top">Мақсаты</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**Анықтама**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`--help`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">—</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Анықтаманы шығару. `./hw-bundle-util --help` — утилита бойынша анықтама, `./hw-bundle-util collect --help` — жинау параметрлері бойынша анықтама</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**`collect` командасының жұмыс директориясы және журналдау параметрлері**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`--working-dir`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`./bmaas-bundle`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жұмыс директориясы. Архив оның жанында жасалады және атауы сондай болады, бірақ `.tar.gz` кеңейтімімен. Директория бұрыннан бар болса, утилита іске қосылғанда оның мазмұны қайта жазылады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`--console-log-level`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`info`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Терминалға шығарудың егжей-тегжейлілігі. Рұқсат етілген мәндер: `debug`, `info`, `warn`, `error`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`--file-log-level`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`debug`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Архив ішіндегі `log.log` файлына жазудың егжей-тегжейлілігі. Рұқсат етілген мәндер: `debug`, `info`, `warn`, `error`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`--no-cleanup`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланылмайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Архив жасалғаннан кейін жиналған каталогтар ағашын жоймау. Әдепкі бойынша ол жойылады, өйткені архивте дәл сол деректер бар</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="3"><p class="tableblock">**`collect` командасының архивті жіберу параметрлері**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`--upload-url`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">—</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Архивті жіберу керек URL мекенжайы. Параметр көрсетілмесе, архив тек дискіде, орындалатын файлдың жанында немесе `--working-dir` параметрімен берілген директорияда сақталады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`--upload-method`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`S3`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жіберу тәсілі. Рұқсат етілген мәндер: `S3`, `PUT`, `POST`. Басқа мән берілсе, утилита `3` қайтару кодымен аяқталады. `--upload-url` параметрімен бірге пайдаланылады. `--upload-url` болмаса, `--upload-method` параметрі еленбейді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`--upload-timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`10m`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жіберуге арналған уақыт шектеуі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`--additional-headers`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">—</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`'кілт: мән'` форматындағы қосымша HTTP тақырыбы. Параметрді бірнеше рет көрсетуге болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`--skip-ssl`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланылмайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервер сертификатын тексермеу. Өздігінен қол қойылған сертификаты бар орталарда пайдаланылады</p></td>
</tr>
</tbody>
</table>

## Қайтару кодтары {params[number=1.4;position=prefix;anchor=bare-metal-concepts-hw-bundle-util-exit-codes]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 80%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Мағынасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`0`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сәтті: есеп толық жиналды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`1`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Күтпеген қате</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`3`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пәрмен жолы аргументтеріндегі қате</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`4`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Белгісіз команда берілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`6`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Архивті жасау мүмкін болмады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`7`, `14`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Директорияны жасау мүмкін болмады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`8`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Файлды жасау мүмкін болмады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`9`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Файлды жазу мүмкін болмады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`10`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Архивті жіберу мүмкін болмады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`11`, `12`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жұмыс директориясын анықтау мүмкін болмады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`13`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Директорияны жою мүмкін болмады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`100`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Есеп жиналып, жеткізілді, бірақ тексерулердің бір бөлігі деректер бермеді. Толығырақ `collection.incomplete` файлында</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`130`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`SIGINT` (`CTRL+C`) арқылы тоқтатылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`143`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`SIGTERM` арқылы тоқтатылды</p></td>
</tr>
</tbody>
</table>
