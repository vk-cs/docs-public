# Мониторинг {params[number=1;position=prefix;anchor=bare-metal-monitoring]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

ОС [орнату](../instructions/os-setup#bare-metal-os-setup) кезінде, сондай-ақ жаңа серверге [тапсырыс беру](../instructions/manage-service#bare-metal-manage-service-order) кезінде **Мониторингті қосу** опциясы қолжетімді. Ол telegraf мониторинг агентін орнатады.

<info>


Мониторинг агенті ОС-ты VK Cloud образдарынан орнату кезінде ғана қолжетімді.

</info>

Агент Bare Metal сервер метрикаларын жинап, оларды [Cloud Monitoring](../../../monitoring-services/monitoring#monitoring) сервисіне жібереді. Бұл процессордың жүктемесін, жад пен диск кеңістігінің пайдаланылуын, желі жүктемесін және басқа көрсеткіштерді бақылауға мүмкіндік береді.

Сервердің метрикаларының ең аз жиынтығын VK Cloud жеке кабинетіндегі сервер картасында [көруге](../instructions/manage-server#bare-metal-server-get-info) немесе графиктері бар өз дашбордыңызды [дайындауға](../../../monitoring-services/monitoring/instructions/manage-dashboards/manage-charts#monitoring-create-custom-chart) болады.

## Bare Metal сервер метрикалары {params[number=1.1;position=prefix;anchor=bare-metal-monitoring-metrics]}

Агент операциялық жүйенің метрикаларын 10 секунд сайын жинап, оларды `mcs/baremetal` [атаулар кеңістігіне](../../../monitoring-services/monitoring/concepts/architecture#monitoring-namespace) жібереді.

Cloud Monitoring ішіндегі Bare Metal сервисінің [белгілері](../../../monitoring-services/monitoring/concepts/architecture#monitoring-label):

- `service_id` — мәні `BMaaS`.
- `group_id` — мәні `Server`.
- `stream_id` — сервердің идентификаторы, оны сервер картасынан [білуге](../instructions/manage-server#bare-metal-server-get-info) болады.

### Процессор {params[number=1.1.1;position=prefix;anchor=bare-metal-monitoring-metrics-cpu]}

Барлық метрикалар процессордың барлық ядролары бойынша жиынтық ағымдағы мәнді көрсетеді.

Cloud Monitoring ішіндегі белгі — `cpu=cpu-total`.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Метрика</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_user`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Процессордың пайдаланушы процестерін өңдеуге жұмсайтын уақытының үлесі.

Пайдаланушы қолданбалары тудыратын жүктемені бағалау үшін қолданылады.

Өлшем бірлігі: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_system`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Процессордың ОС ядросы деңгейіндегі жүйелік процестерді өңдеуге жұмсайтын уақытының үлесі.

Жүйе жұмысындағы ауытқуларды, мысалы, жиі жүйелік шақыруларды немесе диск пен желімен қарқынды жұмысты анықтауға мүмкіндік береді.

Өлшем бірлігі: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_iowait`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Процессордың кіріс-шығыс операцияларының аяқталуын күтіп бос тұратын уақытының үлесі.

Сақтау ішкі жүйесінің жұмысындағы кідірістерді анықтау үшін қолданылады. Себептері әртүрлі болуы мүмкін: жинақтауыш жүктемемен күресе алмайды; процестер кіріс-шығыс үшін бәсекелеседі; драйвер немесе төмен деңгейлі БЖ дұрыс жұмыс істемейді, деректерді тасымалдау шинасы немесе жинақтауыштың өзі ақаулы.

Өлшем бірлігі: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_irq`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Процессордың аппараттық үзілімдерді өңдеуге жұмсайтын уақытының үлесі.

Жабдықтан келетін сұрауларды өңдеу кезіндегі жоғары жүктемені, мысалы, қарқынды трафик кезінде желі адаптерлерінен түсетін жүктемені анықтауға мүмкіндік береді.

Өлшем бірлігі: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cpu_usage_guest`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Процессордың қонақ ОС кодын орындауға жұмсайтын уақытының үлесі.

Серверде гипервизор пайдаланылса, виртуалды машиналардың ресурстарды пайдалануын бағалауға мүмкіндік береді.

Өлшем бірлігі: %</p></td>
</tr>
</tbody>
</table>

### Жад {params[number=1.1.2;position=prefix;anchor=bare-metal-monitoring-metrics-mem]}

Барлық метрикалар ағымдағы мәнді көрсетеді. Cloud Monitoring белгілері пайдаланылмайды.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Метрика</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_used_percent`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланылатын оперативті жадтың жалпы көлемге қатысты үлесі.

Жадты тұтынуды бағалау үшін қолданылады.

Өлшем бірлігі: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_used`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланылатын оперативті жад көлемі.

Жадты тұтынуды абсолютті мәндерде бағалау үшін қолданылады.

Өлшем бірлігі: байт</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_available_percent`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімді жадтың жалпы көлемге қатысты үлесі.

Жаңа пайдаланушы қолданбалары үшін қолжетімді оперативті жад ресурсын бағалауға мүмкіндік береді.

Өлшем бірлігі: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_available`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолданбаларға своп-файлға жүгінбей қолжетімді жад көлемі.

Жаңа пайдаланушы қолданбалары үшін қолжетімді оперативті жад ресурсын абсолютті мәндерде бағалауға мүмкіндік береді.

Өлшем бірлігі: байт</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_cached`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Файлдық жүйе кэшімен алынған жад көлемі.

ОС дискімен жұмысты жылдамдату үшін пайдаланатын оперативті жад көлемін бағалауға мүмкіндік береді.

Өлшем бірлігі: байт</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_dirty`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жадта жазу кезегінде тұрған деректер көлемі.

Мән жоғары болса немесе `cpu_usage_iowait` метрикасымен бір мезгілде тез өссе, сақтау ішкі жүйесінің жұмысындағы кідірістерді анықтауға мүмкіндік береді. Ықтимал себептер `cpu_usage_iowait` метрикасы үшін сипатталған.

Өлшем бірлігі: байт</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mem_free`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Еш жерде пайдаланылмайтын жад көлемі.

Шынымен бос жадты жадтың басқа түрлерінен ажыратуға мүмкіндік береді.

Өлшем бірлігі: байт</p></td>
</tr>
</tbody>
</table>

### Файлдық жүйелер {params[number=1.1.3;position=prefix;anchor=bare-metal-monitoring-metrics-fs]}

Әрбір файлдық жүйе үшін ағымдағы мән жинақталады.

Cloud Monitoring белгілері:
- `device` — `/dev/` префиксінсіз құрылғы атауы;
- `path` — телу нүктесі;
- `fstype` — файлдық жүйе.

`tmpfs`, `devtmpfs`, `devfs`, `iso9660`, `overlay`, `aufs`, `squashfs` қызметтік файлдық жүйелері ескерілмейді.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Метрика</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disk_used_percent`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Файлдық жүйенің толуы.

Жинақтауыштардағы орынның пайдаланылуын бақылау үшін қолданылады.

Өлшем бірлігі: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disk_free`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Файлдық жүйедегі бос орын көлемі.

Жинақтауыштардың қолжетімді ресурсын абсолютті мәндерде бағалау үшін қолданылады.

Өлшем бірлігі: байт</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disk_inodes_free`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Файлдық жүйедегі бос индекстік дескрипторлар (inodes) саны.

Метадеректерді сақтауға арналған индекстік дескрипторлардың (inodes) жетіспеушілігін анықтауға мүмкіндік береді. Олардың саны шектеулі, сондықтан көптеген ұсақ файлдар болғанда индекстік дескрипторлар диск орнынан бұрын таусылып қалуы мүмкін, бұл жаңа объектілерді құруға мүмкіндік бермейді.

Өлшем бірлігі: дана</p></td>
</tr>
</tbody>
</table>

### Дискілік кіріс-шығыс {params[number=1.1.4;position=prefix;anchor=bare-metal-monitoring-metrics-diskio]}

Әрбір диск үшін бөлек мән жинақталады. Барлық метрикалар ОС жүктелген сәттен бергі есептегіштің мәнін көрсетеді.

Cloud Monitoring ішінде `name` белгісі пайдаланылады — `/dev/` префиксінсіз құрылғы атауы.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Метрика</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_reads`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Орындалған оқу операцияларының саны.

Оқу операцияларының қарқындылығын (IOPS) бағалау үшін қолданылады.

Өлшем бірлігі: дана</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_writes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Орындалған жазу операцияларының саны.

Жазу операцияларының қарқындылығын (IOPS) бағалау үшін қолданылады.

Өлшем бірлігі: дана</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_read_bytes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Оқылған деректер көлемі.

Аралық мәндерді салыстыру арқылы дискіден оқу жылдамдығын бағалау үшін қолданылады.

Өлшем бірлігі: байт</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_write_bytes`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жазылған деректер көлемі.

Аралық мәндерді салыстыру арқылы дискіге жазу жылдамдығын бағалау үшін қолданылады.

Өлшем бірлігі: байт</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_read_time`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Оқу операцияларын орындаудың жалпы уақыты.

Аралық мәндерді салыстыру арқылы оқу кезіндегі кідірістің артуын анықтауға мүмкіндік береді.

Өлшем бірлігі: миллисекунд</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_write_time`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жазу операцияларын орындаудың жалпы уақыты.

Аралық мәндерді салыстыру арқылы жазу кезіндегі кідірістің артуын анықтауға мүмкіндік береді.

Өлшем бірлігі: миллисекунд</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_io_time`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дискінің кіріс-шығыс операцияларымен бос емес болған уақыты.

Аралық мәндерді салыстыру арқылы кіріс-шығыс операцияларына жұмсалатын жалпы уақыттың артуын анықтауға мүмкіндік береді.

Өлшем бірлігі: миллисекунд</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`diskio_weighted_io_time`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кезектегі сұраулар санымен өлшенген дискінің бос емес болу уақыты.

Дискінің шамадан тыс жүктелуін анықтауға мүмкіндік береді: сұраулар кезекке тұрса, мән `diskio_io_time` метрикасынан жылдам өседі.

Өлшем бірлігі: миллисекунд</p></td>
</tr>
</tbody>
</table>

### Желі {params[number=1.1.5;position=prefix;anchor=bare-metal-monitoring-metrics-net]}

Әрбір желі интерфейсі үшін бөлек мән жинақталады. `netstat_tcp_established` метрикасынан басқа, барлық метрикалар ОС жүктелген сәттен бергі есептегіштің мәнін көрсетеді. `netstat_tcp_established` үшін ағымдағы мән көрсетіледі.

Cloud Monitoring ішінде `interface` белгісі пайдаланылады — Linux ядросы деңгейінде қолданылатын желі интерфейсінің атауы.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Метрика</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_bytes_sent`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жіберілген деректер көлемі.

Шығыс трафикті бағалау үшін қолданылады.

Өлшем бірлігі: байт</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_bytes_recv`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Алынған деректер көлемі.

Кіріс трафикті бағалау үшін қолданылады.

Өлшем бірлігі: байт</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_packets_sent`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жіберілген пакеттер саны.

Шығыс трафиктің пакеттердегі қарқындылығын бағалау үшін қолданылады.

Өлшем бірлігі: дана</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_packets_recv`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Алынған пакеттер саны.

Кіріс трафиктің пакеттердегі қарқындылығын бағалау үшін қолданылады.

Өлшем бірлігі: дана</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_err_in`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пакеттерді қабылдау кезіндегі қателер саны.

Санның артуы арқылы желі жабдығындағы немесе байланыс арнасындағы ақауларды анықтауға мүмкіндік береді.

Өлшем бірлігі: дана</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_err_out`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пакеттерді жіберу кезіндегі қателер саны.

Санның артуы арқылы желі жабдығындағы немесе байланыс арнасындағы ақауларды анықтауға мүмкіндік береді.

Өлшем бірлігі: дана</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_drop_in`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тасталған кіріс пакеттерінің саны.

Желі интерфейсінің немесе ОС-тың шамадан тыс жүктелуін анықтауға мүмкіндік береді.

Өлшем бірлігі: дана</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`net_drop_out`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тасталған шығыс пакеттерінің саны.

Желі интерфейсінің немесе ОС-тың шамадан тыс жүктелуін анықтауға мүмкіндік береді.

Өлшем бірлігі: дана</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`netstat_tcp_established`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Орнатылған TCP қосылымдарының саны.

Серверге белсенді қосылымдар санын бағалау үшін қолданылады.

Өлшем бірлігі: дана</p></td>
</tr>
</tbody>
</table>

### GPU {params[number=1.1.6;position=prefix;anchor=bare-metal-monitoring-metrics-gpu]}

GPU бар серверлер үшін әрбір құрылғыға бөлек мән жинақталады. Барлық метрикалар `nvidia-smi` утилитасы арқылы сұратылған ағымдағы мәнді көрсетеді.

Cloud Monitoring ішінде мынадай белгілер пайдаланылады:

- `index` — сервердегі GPU-дың `0`-ден басталатын реттік нөмірі;
- `uuid` — GPU-дың бірегей идентификаторы;
- `name` — GPU моделі.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Метрика</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_utilization_gpu`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GPU есептеу ядроларының жүктемесі.

GPU жүктемесін бағалау үшін қолданылады.

Өлшем бірлігі: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_utilization_memory`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GPU жад шинасының жүктемесі.

VRAM-ға қолжетімділік жылдамдығына байланысты өнімділік шектеуін анықтауға мүмкіндік береді.

Өлшем бірлігі: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_memory_used`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланылатын GPU жады көлемі.

VRAM жадының пайдаланылуын бақылау үшін қолданылады.

Өлшем бірлігі: МиБ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_memory_free`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GPU бос жады көлемі.

VRAM бос ресурсын бақылау үшін қолданылады.

Өлшем бірлігі: МиБ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_memory_total`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GPU жадының жалпы көлемі.

VRAM жалпы көлемін бағалауға және оны `nvidia_smi_memory_used` және `nvidia_smi_memory_free` көрсеткіштерімен салыстыруға мүмкіндік береді.

Өлшем бірлігі: МиБ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_temperature_gpu`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GPU температурасы.

Жиілікті төмендетудің (throttling) алдын алу үшін температураны бақылауға қолданылады.

Өлшем бірлігі: °C</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_power_draw`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GPU тұтынатын қуат.

Энергия тұтынуды бағалау үшін қолданылады.

Өлшем бірлігі: Вт</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_clocks_current_graphics`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Графикалық процессордың ағымдағы жиілігі.

Қызып кеткенде немесе қуат шектелгенде жиіліктің төмендеуін (throttling) бақылауға мүмкіндік береді.

Өлшем бірлігі: МГц</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_clocks_current_memory`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GPU жадының ағымдағы жиілігі.

Қызып кеткенде немесе қуат шектелгенде жад жиілігінің төмендеуін бақылауға мүмкіндік береді.

Өлшем бірлігі: МГц</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_fan_speed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GPU желдеткішінің айналу жылдамдығы максимумнан пайызбен.

Салқындату жүйесінің жұмысын тексеру үшін қолданылады.

Өлшем бірлігі: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_pcie_link_gen_current`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GPU қосылған PCIe интерфейсінің ағымдағы буыны.

Интерфейс буынын ескере отырып, GPU жұмысының өнімділігін талдауға мүмкіндік береді.

Өлшем бірлігі: буын нөмірі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_pcie_link_width_current`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GPU қосылған PCIe желілерінің ағымдағы саны.

Желілер санын ескере отырып, GPU жұмысының өнімділігін талдауға мүмкіндік береді.

Өлшем бірлігі: желілер саны</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_retired_pages_double_bit`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Түзетілмейтін ECC қателеріне байланысты өшірілген GPU жады беттерінің саны.

VRAM ақауын анықтауға мүмкіндік береді.

Өлшем бірлігі: дана</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`nvidia_smi_remapped_rows_uncorrectable`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Түзетілмейтін қателерге байланысты қайта тағайындалған GPU жады жолдарының саны.

VRAM ақауын анықтауға мүмкіндік береді.

Өлшем бірлігі: дана</p></td>
</tr>
</tbody>
</table>

## Стандартты дашборд графиктері {params[number=1.2;position=prefix;anchor=bare-metal-monitoring-dashboard]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">График</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">RAM Used</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жадты тұтынуды бағалауға мүмкіндік береді.

Метрикалар: `mem_used_percent`.

Шама: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Current IOWait</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сақтау ішкі жүйесінің жұмысындағы кідірістерді анықтауға мүмкіндік береді. Ықтимал себептер `cpu_usage_iowait` метрикасы үшін сипатталған.

Метрикалар: `cpu_usage_iowait`.

Шама: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Current CPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Процессордың жалпы жүктемесін бағалауға мүмкіндік береді.

Метрикалар: `cpu_usage_user`, `cpu_usage_system`, `cpu_usage_iowait`, `cpu_usage_irq`, `cpu_usage_guest` қосындысы.

Шама: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk Used</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Файлдық жүйедегі орынның пайдаланылуын бақылауға мүмкіндік береді.

Метрикалар: `disk_used_percent` (барлық файлдық жүйелер арасындағы ең жоғары мән).

Шама: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">CPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолданбалардан түсетін жүктеме мен кіріс-шығысты күтудің уақыт өте келе қалай өзгеретінін қадағалауға мүмкіндік береді.

Метрикалар: `cpu_usage_user` (**User** қатары), `cpu_usage_iowait` (**IO wait** қатары).

Шама: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">RAM</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Оперативті жадтың толуының уақыт өте келе қалай өзгеретінін қадағалауға мүмкіндік береді.

Метрикалар: `mem_used_percent` (**Used** қатары).

Шама: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk IO</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дискілерден оқу және оларға жазу жылдамдығының уақыт өте келе қалай өзгеретінін қадағалауға мүмкіндік береді.

Метрикалар: `diskio_read_bytes` (**Reads** қатары), `diskio_write_bytes` (**Writes** қатары), өзгеру жылдамдығы (`rate`) түрінде, барлық дискілер бойынша жиынтықта.

Шама: байт/с</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Disk used</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әрбір файлдық жүйенің толуының уақыт өте келе қалай өзгеретінін қадағалауға мүмкіндік береді.

Метрикалар: `disk_used_percent`, әрбір файлдық жүйе үшін бір қатардан.

Шама: %</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Network</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Желі бойынша деректерді жіберу және алу жылдамдығының уақыт өте келе қалай өзгеретінін қадағалауға мүмкіндік береді.

Метрикалар: `net_bytes_sent` (**Sent** қатары), `net_bytes_recv` (**Received** қатары), өзгеру жылдамдығы (`rate`) түрінде, барлық желі интерфейстері бойынша жиынтықта.

Шама: байт/с</p></td>
</tr>
</tbody>
</table>
