# Cloud Backup: резервтік көшіруді баптаңыз {params[number=1;position=prefix;anchor=onboarding-backup]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Cloud Backup](/kz/storage/backups/concepts/about) — виртуалды машиналардың, дерекқорлардың және аналитикалық дерекқорлардың резервтік көшірмелерін жасауға және сақтауға арналған сервис. Сіз тұрақты резервтік көшіруді баптай аласыз, сондай-ақ маңызды өзгерістер алдында резервтік көшірмелерді қолмен жасай аласыз.

Резервтік көшірмелер ақау немесе деректер жоғалған жағдайда жекелеген файлдарды, директорияларды немесе бүкіл жүйені қалпына келтіруге мүмкіндік береді. Бұл клиент деректері, қаржылық есептілік, CRM-жүйелер және конфигурация файлдары сияқты бизнес үшін аса маңызды ақпаратты қорғайды.

Cloud Backup сервисімен жұмысты кез келген ыңғайлы тәсілмен бастаңыз:

- Жойылған ВМ-ді резервтік көшірмеден қалпына келтіруді тексеру үшін [нұсқаулықты](#onboarding-backup-guide) пайдаланыңыз.
- Cloud Backup сервисімен жұмыс туралы [бейнені](#onboarding-backup-video) қараңыз.

<info>

Резервтік көшіру кезінде жасалатын бұлттық ресурстар тарифтеледі.

</info>

## Резервтік көшіруді баптаңыз {params[number=1.1;position=prefix;anchor=onboarding-backup-guide]}

Осы нұсқаулықтың барлық қадамдарынан өткен соң, сіз:

1. [Виртуалды машинаның](#onboarding-backup-backup-create) резервтік көшірмесін жасайсыз.
1. [ВМ-ді](#onboarding-backup-vm-delete) жоясыз.
1. [ВМ-ді](#onboarding-backup-vm-restore) резервтік көшірмеден қалпына келтіресіз.

### Дайындық қадамдары {params[number=1.1.1;position=prefix;anchor=onboarding-backup-prepare]}

1. Тестілеу үшін `test-vm` атауымен Linux негізіндегі жаңа ВМ-ді [жасаңыз](../../../../intro/onboarding/quick-start/create-vm#onboarding-create-vm).
1. Резервтік көшірмеден қалпына келтіруді тексеру үшін ВМ-де еркін мазмұндағы файл жасаңыз.

   Файл жасауға арналған пәрменнің мысалы:

   ```console
   echo "Успех" > test.txt
   ```

### 1. Резервтік көшірмені қолмен жасаңыз {params[number=1.1.2;position=prefix;anchor=onboarding-backup-backup-create]}

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. **Бұлттық есептеулер → Виртуалды машиналар** бөліміне өтіңіз.
1. Қажетті ВМ үшін ![ ](../../../../assets/more-icon.svg "inline") батырмасын басып, **Бэкап жасау** тармағын таңдаңыз.
1. **Бэкап жасау** батырмасын басыңыз.

`test-vm` ВМ-іне арналған резервтік көшірме **Cloud Backup → Резервтік көшіру** бөлімінің **Қолмен** қойындысында пайда болады.

### 2. ВМ-ді жойыңыз {params[number=1.1.3;position=prefix;anchor=onboarding-backup-vm-delete]}

1. Виртуалды машиналар тізімінде жойылуы керек тестілік ВМ үшін ![ ](../../../../assets/more-icon.svg "inline") батырмасын басыңыз.
1. **Жою** тармағын таңдап, әрекетті растаңыз.

### 3. ВМ-ді резервтік көшірмеден қалпына келтіріңіз {params[number=1.1.4;position=prefix;anchor=onboarding-backup-vm-restore]}

1. **Cloud Backup → Резервтік көшіру** бөліміне өтіңіз.
1. **Қолмен** қойындысына өтіңіз.
1. `test-vm` ВМ-і үшін **Қалпына келтіру нүктелері** бағанындағы мәнді басыңыз. Қолмен жасаған резервтік көшірмесі бар бет ашылады.
1. Резервтік көшірме үшін ![ ](../../../../assets/more-icon.svg "inline") батырмасын басып, **Бэкаптан қалпына келтіру** тармағын таңдаңыз.
1. Қалпына келтіру параметрлерін орнатыңыз:

   - **Қалпына келтіру түрі**: `Жаңа инстанс` таңдаңыз.
   - **Виртуалды машинаның атауы**: `test-vm-restored` көрсетіңіз.
   - **Желі**: `Сыртқы желі (internet)` таңдаңыз.

     Сыртқы желіде виртуалды машинаға сыртқы IP-мекенжай автоматты түрде тағайындалады.
   - **Виртуалды машина кілті**: `Жаңа кілт жасау` таңдаңыз.
   - **Қолжетімділік аймағы**: `Мәскеу (ME1)` таңдаңыз.
   - **Диск түрі**: `HDD` таңдаңыз.

1. **Инстансты қалпына келтіру** батырмасын басыңыз.
1. **Бұлттық есептеулер → Виртуалды машиналар** бөліміне өтіп, тізімнен `test-vm-restored` ВМ-ін табыңыз.
1. `test-vm-restored` ВМ-інің күйі резервтік көшіруге дейінгі `test-vm` күйіне сәйкес келетініне көз жеткізіңіз. Ол үшін дайындық кезеңінде жасаған файлдың бар-жоғын және мазмұнын тексеріңіз.

   Файлды тексеруге арналған пәрменнің мысалы:

   ```console
   cat test.txt
   ```

   Сәтті нәтижеге мысал:

   ```bash
   Успех
   ```

### Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.1.5;position=prefix;anchor=onboarding-backup-delete]}

Қалпына келтірілген `test-vm-restored` виртуалды машинасы [тарифтеледі](../../../../computing/iaas/tariffication#iaas-tariffication), ал резервтік көшірме VK Object Storage сервисінің ақылы сақтау орнында дискілік кеңістікті алады. Егер олар сізге енді қажет болмаса:

1. `test-vm-restored` виртуалды машинасын жойыңыз:

   1. **Бұлттық есептеулер → Виртуалды машиналар** бөліміне өтіңіз.
   1. Виртуалды машиналар тізімінде `test-vm-restored` ВМ-і үшін ![ ](../../../../assets/more-icon.svg "inline") батырмасын басыңыз.
   1. **Жою** тармағын таңдап, әрекетті растаңыз.

1. Резервтік көшірмені жойыңыз:

   1. **Cloud Backup → Резервтік көшіру** бөлімінің **Қолмен** қойындысына өтіңіз.
   1. `test-vm` ВМ-і үшін ![ ](../../../../assets/more-icon.svg "inline") батырмасын басып, **Жою** тармағын таңдап, әрекетті растаңыз.

## Бейненұсқаулықтар {params[number=1.2;position=prefix;anchor=onboarding-backup-video]}

Бейнеде Cloud Backup сервисіндегі қолмен және автоматты резервтік көшіру, сондай-ақ резервтік көшіру жоспарын жасау көрсетілген.

<details>
<summary>Қолмен резервтік көшіру</summary>


<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_create_backup" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239764&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>
</details>

<details>
<summary>Автоматты резервтік көшіру</summary>


<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_schedule" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239765&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>
</details>

<details>
<summary>Резервтік көшіру жоспарын жасау</summary>


<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_create_plan" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239766&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>
</details>

## Сұрақтар мен жауаптар {params[number=1.3;position=prefix;anchor=onboarding-backup-faq]}

<details>
<summary>Инфрақұрылымымның резервтік көшіруін баптауды неден бастау керек?</summary>


Резервтік көшіруді баптау бойынша [үздік тәжірибелермен](/kz/storage/backups/concepts/best-practices) танысыңыз.
</details>

<details>
<summary>Cloud Backup сервисі үшін қандай резервтік көшіру стратегиялары қолайлы?</summary>


- Сақталатын көшірмелердің ең көп саны бойынша шектеуі бар [стратегия](/kz/storage/backups/concepts/forward-incremental).
- Көшірмелерді сақтау уақыты бойынша шектеуі бар GFS [стратегиясы](/kz/storage/backups/concepts/gfs-backup).
- Жоюдан бұғаттаумен (қорғаумен) резервтік көшірмелер жасауға арналған [стратегия](/kz/storage/backups/concepts/blocked-backup).
</details>

<details>
<summary>Резервтік көшірмелер қайда сақталады?</summary>

VK Object Storage сервисінде (S3 объектілік қоймасы). Резервтік көшірмелерге арналған бакеттер автоматты түрде жасалады, оларды өз бетінше жасауға немесе жоюға болмайды.
</details>

<details>
<summary>Резервтік көшірмелерді жоюды қалай автоматтандыруға болады?</summary>

Резервтік көшіру жоспарында көшірмелерді келесі критерийлердің бірі бойынша автоматты түрде жоюды баптаңыз:

- Уақыты бойынша: **Толық көшірмелерді сақтау стратегиясын қосу (GFS)** опциясын қосып, сақтау мерзімін орнатыңыз. Ол аяқталғаннан кейін көшірмелер жойылады.
- Саны бойынша: **Толық көшірмелерді сақтау стратегиясын қосу (GFS)** опциясын өшіріп, толық көшірмелердің ең көп санын көрсетіңіз. Лимиттен асқан кезде ең ескі көшірмелер жойылады.
</details>

<details>
<summary>Cloud Backup сервисінде не тарифтеледі?</summary>

Келесі деректер сақталатын дискілік кеңістік тарифтеледі:

- Резервтік көшірмелер. Құны Cloud Backup тарифтері бойынша есептеледі.
- Резервтік көшірмелерді жасау үшін қажет уақытша снимоктар. Бұл снимоктар көшірмелер жасалғаннан кейін бірден жойылады. Әдетте бұл бір сағаттан аспайды.

  Құны образдарға арналған тарифтер бойынша есептеледі. Мұндай тарифтердің атауында «Snapshot» көрсетілген.

Өзекті тарифтерді [прайс-парақтан](https://cloud.vk.kz/pricelist/) білуге болады.
</details>
