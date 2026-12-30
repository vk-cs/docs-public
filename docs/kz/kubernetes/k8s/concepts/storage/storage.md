# Кластердегі сақтау қоймасы {params[number=1;position=prefix;anchor=k8s-storage]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Kubernetes кластеріндегі деректер бірнеше тәсілмен сақталуы мүмкін: тікелей контейнерде немесе _томдарда_ (volumes). Деректерді контейнерде сақтау кезінде мынадай мәселелер туындайды:

- Контейнер істен шыққанда немесе тоқтағанда, деректер жоғалады.
- Контейнер деректері басқа контейнерлерге қолжетімсіз, тіпті барлық контейнерлер бір [подта](../../reference/pods#k8s-pods) болса да.

Осы мәселелерді шешу үшін Kubernetes томдары қолданылады. Томдардың өмірлік циклі пайдалану сценарийіне байланысты әртүрлі болады:

- _Уақытша томдардың_ (ephemeral volume, EV) өмірлік циклі подтың өмірлік циклімен сәйкес келеді. Мұндай томды пайдаланатын под өмір сүруін тоқтатқанда, том да жойылады. Уақытша томдарды тек бір под қана пайдалана алады, сондықтан томдар тікелей под манифесінде жарияланады.

- _Тұрақты томдардың_ (persistent volume, PV) подтың өмірлік цикліне тәуелді емес өз [өмірлік циклі](../../reference/pvs-and-pvcs#k8s-pvs-and-pvcs) бар. Өмірлік циклдердің бөлінуінің арқасында мұндай томдарды кейін басқа подтармен қайта пайдалануға болады. Тұрақты томдармен жұмыс істеу үшін подтар мен басқа да жүктемелер Persistent Volume Claim (PVC) пайдаланады.

Managed Containers сервисінде ReadWriteMany (RWX) режиміндегі Persistent Volume Claim қолжетімділігі іске асырылмаған. Бұл әртүрлі түйіндердегі бірнеше подтан бір PV-ге бір уақытта деректер жаза алмайтыныңызды білдіреді.

Әртүрлі түйіндердегі бірнеше подтан деректерге ортақ қолжеткізуді ұйымдастыру үшін, [бөлек виртуалды машинада NFS серверін өрістетіңіз](../../../../computing/iaas/instructions/fs-manage#iaas-fs-manage). NFS сервері деректерге желі арқылы ортақ қолжеткізуді қамтамасыз етіп, бірнеше подқа ортақ томдағы деректерді бір уақытта оқуға және жазуға мүмкіндік береді.

PV жұмысын қамтамасыз ету үшін VK Cloud-та Kubernetes кластерлері платформамен тығыз ықпалдастырылған:

- Кластер VK Cloud платформасы ұсынатын сақтау қоймаларын [қолдайды](#k8s-storage-supported-storage-types). Блоктық сақтау қоймаларын қолдау [Cinder CSI](#k8s-storage-csi) арқылы іске асырылған.
- Кластерде блоктық сақтау қоймасына арналған, [тұрақты томдарды босату саясаттарын](#k8s-storage-reclaim-policies) іске асыратын [алдын ала бапталған сақтау кластары](#k8s-storage-storage-classes) (storage class) қолжетімді.

PV-ні көшіруге немесе жоюға оны түйіндер тобына қоспаған жағдайда ғана болады.

## VK Cloud қолдайтын сақтау қоймаларының түрлері {params[number=1.1;position=prefix;anchor=k8s-storage-supported-storage-types]}

- Блоктық сақтау қоймалары:

  - [Ceph](https://ceph.io/en/) негізінде. Істен шығуға төзімділікті және деректердің сақталуын қамтамасыз ету үшін сақтау қоймасы әртүрлі сервер сөрелерінде орналасқан үш репликадан тұрады. Сақтау қоймасы SSD дискілерін пайдаланады.

  - Жоғары өнімді [NVMe](https://www.snia.org/education/what-is-nvme) SSD дискілері (High-IOPS SSD) негізінде. Мұндай сақтау қоймасы [iSCSI](https://www.snia.org/education/what-is-iscsi) протоколы арқылы қосылады. Істен шығуға төзімділікті және деректердің сақталуын қамтамасыз ету үшін сақтау қоймасы деңгейінде аппараттық RAID-10 қолданылады.

- [Файлдық сақтау қоймалары](https://www.snia.org/education/what-is-nas), [NFS](https://www.ibm.com/docs/en/aix/7.1?topic=management-network-file-system) және [CIFS](https://learn.microsoft.com/en-us/windows/win32/fileio/microsoft-smb-protocol-and-cifs-protocol-overview) протоколдары арқылы қосылады.

## Контейнерлік сақтау интерфейсімен (CSI) жұмыс істеу {params[number=1.2;position=prefix;anchor=k8s-storage-csi]}

VK Cloud қызметіндегі Kubernetes кластерлері блоктық сақтау орнымен интеграция үшін [OpenStack Cinder](https://docs.openstack.org/cinder/latest/) қызметін пайдаланады.

Cinder CSI арқылы Kubernetes кластерында қолжетімді сақтау түрлері VK Cloud блоктық сақтау орындарымен мынадай түрде сәйкес келеді:

- Ceph SSD — Cinder-дегі `ceph-ssd` сақтау орнына сәйкес.
- High-IOPS SSD — Cinder-дегі `high-iops` сақтау орнына сәйкес.
- High-IOPS HA SSD — Cinder-дегі `high-iops-ha` сақтау орнына сәйкес.

Cinder CSI қолдану мүмкіндік береді:

- Блоктық сақтау орындарының негізінде PV-ді статикалық (static provisioning) және динамикалық (dynamic provisioning) тәсілмен [дайындауға](../../reference/pvs-and-pvcs#k8s-pvs-and-pvcs-prepare).

  Томды динамикалық дайындау кезінде алдын ала бапталған сақтау класстарын пайдалануға болады.

- PV-ді автоматты түрде қайта тіркеуге (перемонтировать):

  - Томды пайдаланатын под сәтсіздікке ұшырағанда немесе под орналасқан worker-торапы істен шыққанда (под осы немесе басқа торапта қалпына келтірілетін жағдайда).
  - Томды пайдаланатын под бір worker-торабынан екіншісіне көшірілгенде.

- PV пайдаланатын VK Cloud сақтау орнын басқаруға:
  - Том динамикалық дайындалған кезде VK Cloud қызметінде осы томға сәйкес диск автоматты түрде жасалады.
  - Егер том үшін `Delete` босату саясаты орнатылса, PVC жойылғаннан кейін оған байланысты том және VK Cloud қызметіндегі осы томға сәйкес диск жойылады.

## Тұрақты томдарды босатудың қолжетімді саясаттары {params[number=1.3;position=prefix;anchor=k8s-storage-reclaim-policies]}

PV үшін осы томмен байланысты PVC жойылған кезде іске қосылатын [босату саясатын](../../reference/pvs-and-pvcs#k8s-pvs-and-pvcs-release) (reclaim policy) орнатуға болады:

- Томды сақтау (`Retain`). PV және онымен байланысты VK Cloud сақтау қоймасы жойылмайды.

  Бұл саясат блоктық та, файлдық та сақтау қоймаларына қолданылады. Оны маңызды деректері бар PV үшін пайдаланыңыз, осылайша PVC кездейсоқ жойылған кезде деректерді қорғайсыз. Қажет болса, осы саясат орнатылған PV-лерді және олармен байланысты VK Cloud сақтау қоймаларын қолмен тазалап, жоюға болады.

- Томды жою (`Delete`). PV және онымен байланысты VK Cloud сақтау қоймасы жойылады.

  Бұл саясат тек блоктық сақтау қоймаларына қолданылады.

  <warn>

  

  Осы саясатты және оны іске асыратын сақтау кластарын абайлап пайдаланыңыз: PVC жою PV мен осы томға сәйкес келетін дискінің жойылуына әкеледі.

  

  </warn>

## Алдын ала бапталған сақтау сыныптары {params[number=1.4;position=prefix;anchor=k8s-storage-storage-classes]}

Тұрақты томды [динамалық дайындауды](../../reference/pvs-and-pvcs#k8s-pvs-and-pvcs-prepare) пайдаланған кезде сақтау сыныбын көрсету қажет. Әдепкі сақтау сыныбы Managed Containers кластерлерінде бапталмаған. Әдепкі сыныпты өзіңіз таңдай аласыз немесе PVC жасаған кезде қажетті сыныпты тікелей көрсетесіз.

Managed Containers қызметінде блоктық сақтау орнына арналған Cinder CSI қолданатын алдын ала бапталған сақтау сыныптары бар. Олар белгілі бір [аймақ](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) үшін қолжетімділік аймағын көрсете отырып, тұрақты томды динамалық дайындау кезінде пайдалануға болатын әртүрлі сақтау орны түрлерін ұсынады.

Әр сақтау сыныбына тұрақты томдарды босату саясаты сәйкес келеді.

<tabs>
<tablist>
<tab>Аймақ: Мәскеу</tab>
</tablist>
<tabpanel>



<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Сақтау сыныбының атауы</th>
<th class="tableblock halign-left valign-top"> Cinder CSI сақтау орнының түрі</th>
<th class="tableblock halign-left valign-top"> Қолжетімділік аймағы</th>
<th class="tableblock halign-left valign-top"> Reclaim Policy</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-ceph-ssd-gz1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `ceph-ssd`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GZ1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Delete</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-ceph-ssd-gz1-retain</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `ceph-ssd`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GZ1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Retain</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-ceph-ssd-me1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ceph-ssd`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ME1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Delete</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-ceph-ssd-me1-retain</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `ceph-ssd`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ME1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Retain</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-ceph-ssd-pa2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`ceph-ssd`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> PA2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Delete</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-ceph-ssd-pa2-retain</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `ceph-ssd`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> PA2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Retain</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-high-iops-gz1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GZ1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Delete</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-high-iops-gz1-retain</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GZ1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Retain</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-high-iops-me1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ME1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Delete</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-high-iops-me1-retain</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ME1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Retain</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-high-iops-pa2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> PA2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Delete</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-high-iops-pa2-retain</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `high-iops`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> PA2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Retain</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-highops-ha-me1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `high-iops-ha`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ME1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Delete</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> csi-highops-ha-me1-retain</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `high-iops-ha`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ME1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Retain</p></td>
</tr>
</tbody>
</table>

Тізімделген барлық сақтау сыныптары:

- Томның ұлғаюына рұқсат береді (`allowVolumeExpansion: true`).
- Томды бірден бөліп беру және байланыстыруды қолданады (`volumeBindingMode: Immediate`).

</tabpanel>
</tabs>

## Сондай-ақ қараңыз {params[number=1.5;position=prefix;anchor=k8s-storage-see-also]}

- [Managed Containers сервисіне шолу](../about#k8s-about).
- [Managed Containers сервисінің архитектурасы](../architecture#k8s-architecture).
- [Кластердегі желі](../network#k8s-network).