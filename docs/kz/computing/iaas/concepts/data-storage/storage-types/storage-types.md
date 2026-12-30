# Деректерді сақтау түрлері {params[number=1;position=prefix;anchor=iaas-concepts-storage-types]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Cloud келесі сақтау түрлерін қолдайды:

- _Блоктық (block-based)_. Деректерді қатты дискілердегі сияқты логикалық блоктар түрінде сақтайды. Блоктық сақтау ВМ және контейнерлердің деректерін, сондай-ақ диск снимоктарын сақтау үшін қолайлы. VK Cloud ішінде бұл түр ВМ-ге қосылатын дискілер және [Kubernetes кластерлеріндегі дискілер](/kz/kubernetes/mk8s/concepts/storage) арқылы ұсынылған.

  VK Cloud ішіндегі блоктық дискілер желілік және жергілікті болуы мүмкін, сақтау сенімділігімен, репликацияланатын деректер көшірмелерінің санымен және [өнімділік](../volume-sla) параметрлерімен ерекшеленеді. Толығырақ — [блоктық сақтау дискілері](../disk-types) бөлімінде.

- _Объектілік (object-based)_. Деректерді метадеректері бар тәуелсіз объектілер түрінде сақтайды. Сирек қолжеткізілетін үлкен көлемдегі деректерді (резервтік көшірмелер, BigData, үлкен медиафайлдар және т.б.) сақтау үшін қолайлы. VK Cloud ішінде бұл түр S3 API қолдауы бар [VK Object Storage](/kz/storage/s3) сақтауымен ұсынылған.
- _Файлдық (file-based)_. Бірнеше виртуалды машинаға қосуға болатын виртуалды файлдық жүйе. Бұлттың жеке желісі ішінде орналасқан клиенттер арасында файлдармен орталықтандырылған алмасуды іске асырады. Деректерге жүгінгенде ең аз кідірісті талап ететін тұрақты тапсырмаларға қолайлы. Толығырақ — [файлдық сақтау орны](../file-share) бөлімінде.

Сақтау түрлерінің әрқайсысының өз артықшылықтары мен кемшіліктері бар. Түрді таңдау қолданбаның қажеттіліктеріне, сондай-ақ өнімділікке, ауқымдылыққа және деректерді басқаруға қойылатын талаптарға байланысты.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 10%;">
<col style="width: 30%;">
<col style="width: 30%;">
<col style="width: 30%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Түрі</th>
<th class="tableblock halign-left valign-top"> Интерфейс</th>
<th class="tableblock halign-left valign-top"> Артықшылықтары</th>
<th class="tableblock halign-left valign-top"> Ерекшеліктері</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Блоктық</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Деректер блоктарын оқу/жазу интерфейсін ұсынады.

Amazon EBS, Google Persistent Disk, Microsoft Azure Managed Disks үшін алмастыру</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Енгізу-шығару операциялары үшін жоғары өнімділік.

Виртуалды машиналармен және контейнерлермен біріктірудің қарапайымдылығы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Төмен ауқымдылық.

Деректерге қол жеткізу үшін сақтау орнын ВМ-ге немесе контейнерге қосу қажет</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Объектілік</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Объектілерге қол жеткізу/басқару интерфейсін ұсынады.

Amazon S3, Google Object Storage, Microsoft Azure Blob Storage үшін алмастыру</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Төмен құны.

Шексіз ауқымдылық және жоғары қолжетімділік.

Қолданбалармен біріктірудің қарапайымдылығы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Салыстырмалы түрде төмен өнімділік. Деректерге жиі өзгерістер енгізілетін жұмыс үшін басқа түрлерге қарағанда азырақ қолайлы.

Қолданба тарапынан S3 протоколын қолдау талап етіледі.

S3-ке қосылуға арналған трафиктің салыстырмалы түрде жоғары құны</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Файлдық</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Файлдық жүйелерге ұқсас файлдармен жұмыс істеу интерфейсін ұсынады. NFS, SMB немесе CIFS протоколдары арқылы файлдармен жұмыс істеуге оңтайландырылған.

Amazon EFS, Google Cloud Filestore, Microsoft Azure Files үшін алмастыру</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Пайдаланушыларға үйреншікті файлдармен жұмыс істеу интерфейсі.

Күрделі каталогтар иерархиясын қолдау.

Деректерге жылдам қол жеткізу және оларды өзгерту мүмкіндігі.

Қолданбалардың кең ауқымымен интеграция</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Басқа түрлермен салыстырғанда баптауы мен әкімшілендірілуі күрделірек.

Тек бір қолжетімділік аймағы шеңберінде қосылады. Басқа қолжетімділік аймақтарына репликация қарастырылмаған</p></td>
</tr>
</tbody>
</table>
