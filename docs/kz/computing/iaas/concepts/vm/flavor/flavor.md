# ВМ конфигурация қалыптары {params[number=1;position=prefix;anchor=iaas-concepts-vm-flavor]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Cloud платформасында ВМ процессорларының саны мен жедел жад көлемі конфигурация қалыптары арқылы беріледі.

## Виртуалды машиналар санаттары {params[number=1.1;position=prefix;anchor=iaas-flavor-vm-categories]}

Жеке кабинетте ВМ үлгілері санаттар бойынша топтастырылған:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Санат</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Көрсетілу шарты</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel Cascade Lake (Intel Xeon Gen 2)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel Cascade Lake CPU бар серверлердегі ВМ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әдепкі бойынша қолжетімді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel Ice Lake (Intel Xeon Gen 3)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel Ice Lake CPU бар серверлердегі ВМ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әдепкі бойынша қолжетімді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ-ның архивтік түрлері (legacy)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ конфигурациясының ескі үлгілері</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әдепкі сүзгілеу кезінде көрсетілмейді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоғары өнімді CPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">CPU сағаттық жиілігі арттырылған [серверлердегі](../../../../../computing/iaas/concepts/vm/cpu-generation#iaas-cpu-generation) ВМ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сәйкес ВМ түрлерін [техникалық қолдау көрсету](/kz/contacts) арқылы тапсырыс бергенде көрсетіледі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">GPU бар виртуалды машиналар</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бөлек [графикалық жеделдеткішті](../../../../../computing/gpu/concepts/about#gpu-about) ВМ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сәйкес ВМ түрлерін [Cloud GPU](https://cloud.vk.ru/cloud-gpu/) сервисі арқылы тапсырыс бергенде көрсетіледі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">vGPU бар виртуалды машиналар</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[vGPU технологиясының](../../../../../computing/gpu/concepts/vgpu#gpu-vgpu) негізіндегі [графикалық жеделдеткішті](../../../../../computing/gpu/concepts/about#gpu-about) ВМ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сәйкес ВМ түрлерін [Cloud GPU](https://cloud.vk.ru/cloud-gpu/) сервисі арқылы тапсырыс бергенде көрсетіледі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жергілікті дисктері бар ВМ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Гипервизордың жергілікті дисктерін пайдалану мүмкіндігі бар ВМ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сәйкес ВМ түрлерін [техникалық қолдау көрсету](/kz/contacts) арқылы тапсырыс бергенде көрсетіледі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бөлінген серверлердегі ВМ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бір клиенттің қажеттіліктеріне бөлінген гипервизорлардағы ВМ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сәйкес ВМ түрлерін сіздің менеджеріңіз арқылы тапсырыс бергенде көрсетіледі</p></td>
</tr>
</tbody>
</table>

Әдепкі бойынша тек өзекті конфигурация үлгілері көрсетіледі: Intel Cascade Lake және Intel Ice Lake CPU бар серверлердегі ВМ, сонымен қатар графикалық картасы қосылған, жоғары өнімді немесе бөлінген серверлердегі ВМ, егер олар жобага қосылған болса.

ВМ-ның жеке конфигурацияларын, соның ішінде 16 vCPU және 64 ГБ RAM-нан асатын ресурс көлемі бар ВМ-ды тізімге қосу үшін [техникалық қолдау көрсету қызметіне](/kz/contacts) жүгініңіз.

ВМ конфигурациясының ескі үлгілері **Архивтік (legacy) ВМ түрлері** санатын таңдағанда қолжетімді. Ескі конфигурациядағы ВМ жасау үшін сервер кездейсоқ таңдалады: Intel Cascade Lake немесе Intel Ice Lake. Сервер қолжетімсіз болған жағдайда (мысалы, алдын ала жоспарланған жұмыстар кезінде) бұл ВМ-дар басқа ұрпақ серверіне көшуі мүмкін.

<details>
<summary>ВМ-ның архивтік түрлері</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 33.3333%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Конфигурация параметрлері</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Basic</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2 vCPU-ға дейін <br/> 4 ГБ RAM-ға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Өнімділігі жоғары емес ВМ жасауға арналған базалық конфигурациялар</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Standard</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">2-ден 4 vCPU-ға дейін <br/> 4 ГБ-дан 16 ГБ RAM-ға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">CPU саны мен RAM көлемі арттырылған конфигурациялар</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Advanced</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">8-ден 16 vCPU-ға дейін <br/> 16 ГБ-дан 64 ГБ RAM-ға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоғары өнімді ВМ жасауға арналған конфигурациялар</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Heavy</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">16 vCPU-дан <br/> 64 ГБ RAM-дан</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоғары өнімді ВМ жасауға арналған жеке конфигурациялар</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Custom</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шектелмеген</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жеке конфигурациялар</p></td>
</tr>
</tbody>
</table>
</details>

Қосымша ВМ үлгілерін жасау үшін (мысалы, ресурс көлемі үлкенірек) [техникалық қолдау көрсету қызметіне](/kz/contacts) жүгініңіз. Бұл жағдайда ВМ құны әр сұрау үшін жеке есептеледі.

<info>


Бұрыннан жасалған виртуалды машинаның CPU саны мен түрін, сондай-ақ RAM көлемін ВМ үлгісін ауыстыру арқылы өзгертуге болады. Бұл процесс ВМ-ды қайта жүктемеуді қажет етеді.

</info>

## ВМ конфигурация қалыптарының атауы {params[number=1.2;position=prefix;anchor=iaas-flavor-vm-names]}

Конфигурация қалыбы атауының құрылымы ВМ санатына байланысты өзгереді, бірақ жалпы түрі мынадай:

```plaintext
<ВМ_САНАТЫ>-<CPU_САНЫ>-<RAM_КӨЛЕМІ>-...
```

Белгілі бір ВМ санаттарына тән қосымша параметрлер болса, олар соңында көрсетіледі.

Мысалдар:

|ВМ қалыбының атауы | Сипаттама |
| --- | --- |
| STD2-2-4 | Intel Cascade Lake процессоры, 2 vCPU және 4 ГБ жедел жады бар ВМ |
| STD3-4-8 | Intel Ice Lake процессоры, 4 vCPU және 8 ГБ жедел жады бар ВМ |
| GPU1A-32-96-A100-1 | AMD EPYC 7662 процессоры және бір қосылған Nvidia Tesla A10040GB графикалық картасы бар ВМ |

## Үзілетін ВМ {params[number=1.3;position=prefix;anchor=iaas-flavor-preemptible]}

Үзілетін ВМ — құны төмен виртуалды машина, оны VK Cloud кез келген сәтте тоқтата алады, бірақ соңғы іске қосудан кейін 24 сағаттан кешіктірмей. Мұндай ВМ тоқтатуға және қолмен қайта іске қосуға жол беретін міндеттерге жарайды: CI/CD, деректерді пакеттік өңдеу, аралық күйді сақтай отырып модельдерді оқыту, әзірлеу және тестілеу орталары, масштабтауға болатын фондық міндеттер. ВМ кез келген сәтте тоқтатылуы мүмкін болғандықтан, жұмыс нәтижелерін басқа сақтау жүйелеріне үнемі жүктеп отыру ұсынылады, мысалы, [файлдық сақтау орнына](../../data-storage/file-share#iaas-file-share) немесе [VK Object Storage](../../../../../storage/s3/concepts/about#s3-concepts-about).

Тұрақты қолжетімділік қажет сервистер үшін үзілетін ВМ пайдалану ұсынылмайды: дерекқорлар, критикалық бизнес-жүйелер. [Қызмет көрсету деңгейі туралы келісім (SLA)](/kz/start/legal/offer/service-level-agreement) үзілетін ВМ-ге қолданылмайды.

Үзілетін ВМ режимі ВМ [жасау](../../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create) кезінде таңдалады, содан кейін оны қарапайым ВМ-ге айналдыру мүмкін емес, және керісінше, қарапайым ВМ-ді үзілетін ВМ-ге айналдыру мүмкін емес. Жергілікті дискілері және GPU бар [конфигурация қалыптары](#iaas-flavor-vm-categories) үзілетін ВМ режимінде жұмыс істеуді қолдамайды.

Кездейсоқ сәтте немесе 24 сағат өткен соң үзілетін ВМ өшіріледі. Алдымен операциялық жүйенің жұмысын дұрыс аяқтауға әрекет жасалады (graceful shutdown). Әрекет сәтсіз болса, ВМ мәжбүрлі түрде өшіріледі (power off). Дисктердегі деректер, желі порттары, IP мекенжайлары және MAC мекенжайлары сақталады.

Автоматты түрде қайта іске қосылмайды, тоқтату туралы хабарландыру да жіберілмейді. Жұмысты жалғастыру үшін ВМ-ді өзіңіз [іске қосуыңыз](../../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) қажет. Бұл ретте қайта іске қосу кепілдендірілмейді: бұлтта бос ресурстар болмаса, іске қосу әрекеті қатемен аяқталады.

Сондай-ақ үзілетін ВМ үшін:

- Cloud Backup сервисі арқылы резервтік көшірме жасау қолжетімсіз.
- Қолжетімді операциялар іске қосумен, тоқтатумен, қайта жүктеумен, жоюмен, сондай-ақ дискілер мен желі интерфейстерін қосумен және ажыратумен шектеледі.

Үзілетін ВМ [тарификациялау](../../../../../computing/iaas/tariffication#iaas-tariffication-preemptible) үшін жеке ережелер қолданылады.
