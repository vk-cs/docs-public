# Сервис архитектурасы {params[number=1;position=prefix;anchor=backup-architecture]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Cloud Backup екі бөліктен тұрады: *оркестратордан* және *резервтік көшірмелер қоймасынан*. Оркестратор тапсырмаларды іске қосады, кестені бақылайды және сақтау ережелерін қолданады. Қойма резервтік көшірмелерді бастапқы ресурстардан бөлек сақтайды.

## Оркестратор {params[number=1.1;position=prefix;anchor=backup-architecture-orchestrator]}

Оркестратор — VK Cloud компоненттерінің жиынтығы, ол:

- пайдаланушы пәрмендерін жеке кабинеттен және API арқылы қабылдайды;
- резервтік көшіру жоспарларының баптауларын сақтайды және кестелердің орындалуын бақылайды;
- көшірмелерді жасау тапсырмаларын іске қосады және олардың күйлерін қадағалайды;
- сақтау стратегияларын қолданады және ескірген көшірмелерді автоматты түрде жояды.

Көшірме жасау кезінде қате орын алса, тапсырма күйі мен қате туралы мәліметтер жеке кабинетте қолжетімді. Мәселелерді шешу бойынша ұсынымдар [Ақауларды жою](../../troubleshooting#backup-troubleshooting) бөлімінде берілген.

## Резервтік көшірмелер қоймасы {params[number=1.2;position=prefix;anchor=backup-architecture-storage]}

Барлық резервтік көшірмелер VK Object Storage объектілік қоймасына `BackupBucket` [сақтау класы](../../../s3/concepts/about#s3-concepts-about) бар автоматты түрде жасалатын бакеттерге орналастырылады. Бұл класс резервтік көшірмелерді сақтауға арналған.

Резервтік көшіру жоспары автоматты көшірмелердің кестесін және сақтау ережелерін белгілейді. Қолмен жасалған көшірмелер пайдаланушы жойғанға дейін сақталады. Қоймаға жүктеу алдында деректер сығылады, бұл сақтау көлемін азайтады.

Сақтау құны көшірмелер көлеміне байланысты, оған көшірмелер түрі мен сақтау ережелері әсер етеді. Толығырақ [Тарификация](../../tariffication#backup-backup-cost) бөлімінде.

## Қолмен және автоматты көшірмелер {params[number=1.3;position=prefix;anchor=backup-architecture-manual-auto]}

Резервтік көшірмелер қолмен немесе резервтік көшіру жоспары аясында автоматты түрде жасалады. Жоспар автоматты көшірмелердің кестесін және сақтау ережелерін белгілейді.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Сипаттама</th>
<th class="tableblock halign-left valign-top">Қолмен жасалған көшірмелер</th>
<th class="tableblock halign-left valign-top">Автоматты көшірмелер</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қалай жасалады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис немесе инстанс бетінде сұрау бойынша</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Резервтік көшіру жоспарының кестесі бойынша</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Көшірмелер түрі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әрқашан толық</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоспар баптауларына байланысты толық және инкременттік</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ көшірмелерін жоюдан блоктау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Көшірме жасау кезінде орнатылады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоспардан мұраланады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сақтау мерзімі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы жойғанға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоспардың сақтау стратегиясымен анықталады</p></td>
</tr>
</tbody>
</table>

## Резервтік көшірмелер түрлері {params[number=1.4;position=prefix;anchor=backup-architecture-types]}

Резервтік көшірмелер толық және инкременттік болады. Толық көшірмеде барлық деректер бар, инкременттік көшірмеде тек алдыңғы көшірмеден кейін енгізілген өзгерістер бар, сондықтан ол аз орын алады. Көшірмелерді сақтау мерзімін сақтау стратегиясы анықтайды:

- [Көшірмелер санын шектеу](../forward-incremental#backup-forward-incremental). Толық көшірмелер саны лимиттен асса, сервис ең ескілерін жояды, сақтау ережелері мен жоюдан қорғауды ескереді.
- [GFS](../gfs-backup#backup-gfs) (Grandfather-Father-Son, «ата-әке-бала»). Апталық, айлық және жылдық көшірмелер үшін әртүрлі сақтау мерзімдерін белгілейді.

### Сақтау стратегияларын салыстыру {params[number=1.4.1;position=prefix;anchor=backup-architecture-strategies-comparison]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Сипаттама</th>
<th class="tableblock halign-left valign-top">Көшірмелер санын шектеу</th>
<th class="tableblock halign-left valign-top">GFS</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Не жойылады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ең ескі толық көшірмелер және олардың инкременттік көшірмелері, толық көшірмелер саны лимиттен асқанда</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Өз деңгейінің сақтау мерзімі аяқталған көшірмелер</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инкременттік көшірмелер</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Өзінің толық көшірмесімен бірге сақталады және онымен бірге жойылады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тек апталық көшірмелер арасында болады және өзінің толық көшірмесімен бірге сақталады. Айлық және жылдық көшірмелер әрқашан толық</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ұзақ мерзімді сақтау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоқ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Иә. Айлық және жылдық толық көшірмелер</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоюдан блоктау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қосуға болады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">GFS-пен бірге қосуға болмайды</p></td>
</tr>
</tbody>
</table>

## Резервтік көшірме жасау {params[number=1.5;position=prefix;anchor=backup-architecture-creation]}

Көшірме жасау тәртібі ресурс түріне байланысты:

- [Виртуалды машина (ВМ)](#backup-architecture-creation-vm) — көшірме дисктердің снимоктарынан QEMU қонақ агентінің қатысуымен жасалады.
- [Деректер қорының инстансы](#backup-architecture-creation-db) немесе аналитикалық деректер қоры — көшірме СУБД-ның штаттық құралдарымен, дискі снимоктарынсыз жасалады.

### Виртуалды машина {params[number=1.5.1;position=prefix;anchor=backup-architecture-creation-vm]}

Сервис ВМ таңдалған дисктерінің снимоктарын жасайды, содан кейін олардың негізінде резервтік көшірме құрады. Деректерді өңдеу және қоймаға жүктеу фондық режимде орындалады.

Жоспар баптауларына байланысты толық немесе инкременттік резервтік көшірме жасалады. Снимоктан дисктердің деректері мен ВМ метадеректері оқылады, деректер сығылып, қоймаға жүктеледі. Содан кейін көшірме үшін бапталған сақтау ережелері қолданылады.

Резервтік көшірмеге сақталатын қосылған дисктер жиыны резервтік көшіруді баптау кезінде анықталады. Дисктердің бір бөлігін, мысалы, үлкен data-дискілерді алып тастасаңыз, резервтік көшіру уақыты мен көшірме өлшемі азаяды. Дисктерді таңдау қолмен де, автоматты режимде де қолжетімді.

### Деректер қорының инстансы {params[number=1.5.2;position=prefix;anchor=backup-architecture-creation-db]}

ДҚ инстанстары және аналитикалық ДҚ үшін резервтік көшіруді де оркестратор іске қосады, бірақ көшірме басқарылатын деректер қорлары сервисі арқылы СУБД-ның штаттық құралдарымен жасалады — дискі снимоктарынсыз және QEMU қонақ агентінің қатысуынсыз. Деректердің үйлесімділігі СУБД деңгейінде қамтамасыз етіледі. Дайын көшірме қоймаға ВМ көшірмесі сияқты жүктеледі.

## RPO және RTO метрикалары {params[number=1.6;position=prefix;anchor=backup-architecture-rpo-rto]}

Резервтік көшіруді жоспарлау кезінде екі метрика қолданылады:

- *RPO* (Recovery Point Objective, қалпына келтірудің мақсатты нүктесі) — ақау кезінде деректерді жоғалтуға рұқсат етілген кезең. Мысалы, 15 минут RPO соңғы 15 минуттағы өзгерістерді жоғалтуға болатынын білдіреді.
- *RTO* (Recovery Time Objective, қалпына келтірудің мақсатты уақыты) — ақаудан кейін сервис жұмысын қалпына келтіруге рұқсат етілген уақыт.

Деректердің әртүрлі санаттары үшін RPO және RTO мәндерін таңдау [Резервтік көшіруді баптаудың үздік тәжірибелері](../best-practices#backup-categorization) бөлімінде берілген.

### RPO-ға әсер ететін факторлар {params[number=1.6.1;position=prefix;anchor=backup-architecture-rpo]}

Деректердің ықтимал жоғалу тереңдігіне резервтік көшіру жиілігі, көшірмелерді жасау уақыты және сәтсіз іске қосулар әсер етеді.

Резервтік көшіруді іске қосу арасындағы аралықты жоспар баптаулары белгілейді:

- Толық көшірме тәулігіне бір рет жасалса, іске қосу арасындағы аралық 24 сағатты құрайды.
- ДҚ инстансы үшін **Әр 3 сағат сайын** немесе **Әр 12 сағат сайын** кестесін таңдағанда, іске қосу арасындағы аралық тиісінше 3 немесе 12 сағатты құрайды.
- PostgreSQL СУБД үшін [PITR](../../instructions/point-in-time-recovery-pitr#backup-pitr) қолданылғанда деректерді жоғалту тереңдігін СУБД журналдарын резервтік көшіру аралығы анықтайды.

Қолжетімді қалпына келтіру нүктелерін жасау жиілігі бірдей болса, көшірме түрі деректердің ықтимал жоғалу тереңдігін өзгертпейді.

### RTO-ға әсер ететін факторлар {params[number=1.6.2;position=prefix;anchor=backup-architecture-rto]}

Қалпына келтіру уақыты мынадай факторларға байланысты:

- Резервтік көшірме түрі — инкременттік көшірмеден қалпына келтіру көбірек уақыт алады, себебі бұл кезде алдымен толық көшірмеден деректер қалпына келтіріледі, содан кейін кейінгі инкременттік көшірмелерден өзгерістер ретімен қосылады.
- Деректер көлемі — дисктердің жиынтық өлшемі неғұрлым үлкен болса, қалпына келтіру соғұрлым ұзақ жүреді.
- Мақсатты ВМ-нің [дискі өнімділігі](../../../../computing/iaas/concepts/data-storage/volume-sla#iaas-volume-sla) — ол неғұрлым жоғары болса, қалпына келтіру соғұрлым жылдам жүреді.
- Қалпына келтіру түрі — бастапқы ВМ-ге қалпына келтіру жаңасын жасаудан аз уақыт алады.

Қалпына келтірудің нақты уақыты алдын ала белгіленбейді: ол осы факторлардың үйлесіміне байланысты. Ұзақтықты бағалауға жобадағы алдыңғы қалпына келтірулер статистикасы көмектеседі. Толығырақ [Резервтік көшірмеден қалпына келтіру](../../instructions/restore-from-backup#backup-restore) бөлімінде.

## Қауіпсіздік {params[number=1.7;position=prefix;anchor=backup-architecture-security]}

Резервтік көшірмелердің тұтастығы мен қауіпсіздігін мынадай тетіктер қамтамасыз етеді:

- Жоюдан қорғау — ВМ резервтік көшірмелерін баптауға болатын [блоктау](../blocked-backup#backup-blocked), ол көшірмелерді жоюға және қайта жазуға тыйым салады. Қорғау мерзімі және оны алу мүмкіндігі таңдалған түрге және режимге байланысты.
- Деректерді оқшаулау — әр жобаның резервтік көшірмелері бөлек бакеттерде сақталады және басқа жобалардан қолжетімсіз.
- Қолжетімділікті басқару — резервтік көшіру операциялары жоба иесіне және суперәкімшісіне қолжетімді.

## Қолжетімділік және сенімділік {params[number=1.8;position=prefix;anchor=backup-architecture-availability]}

Cloud Backup оркестраторы VK Cloud құрамында жұмыс істейді және қолжетімділікті қамтамасыз ету үшін сізден қосымша әрекеттерді талап етпейді.

VK Object Storage қоймасындағы көшірмелер қосарланған репликациямен екі түрлі деректерді өңдеу орталығында (ДӨО) сақталады, бұл сақтаудың төзімділігін арттырады.
