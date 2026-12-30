# VK Object Storage: объектілік қоймада бакет жасаңыз және оған деректерді жүктеңіз {params[number=1;position=prefix;anchor=onboarding-create-bucket]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[VK Object Storage](/kz/storage/s3/concepts/about) — S3 API қолдауы бар объектілік қойма, ол кез келген объектілерді бір мезгілдегі сұраулар санына қарамастан сенімді масштабталатын сақтауды және тұрақты тарату жылдамдығын қамтамасыз етеді. VK Object Storage мультимедианы ағынмен тарату, сайттарды хостингтеу және сан алуан деректерді сақтау үшін пайдаланылуы мүмкін.

VK Object Storage сервисімен [жұмысты](https://cloud.vk.ru/storage/) кез келген ыңғайлы тәсілмен бастаңыз:

- [Нұсқаулықты](#onboarding-create-bucket-create) пайдаланыңыз, бакет жасаңыз, оған объект жүктеңіз және жүктелген объектіге сілтеме арқылы қолжетімділік беріңіз.
- API арқылы бакетті басқаруға мүмкіндік беретін аккаунт жасалатын, бакет жасалып, оған қолжетімділік бапталатын және бакет баптаулары көрсетілетін қысқа [бейнені](#onboarding-create-bucket-video) қараңыз.
- Тегін курстың [сабағынан](https://cloud.vk.ru/cloud-native-courses/advanced/cloud-storage-s3/) өтіңіз. Сабақтың теориялық бөлігінде VK Object Storage сервисінің жалпы сипаттамалары, компоненттері мен функциялары қарастырылады. Практикалық бөлікте сіз бакет жасап, медиафайлдарды сақтау үшін оны Wordpress-ке қосасыз.
- VK Object Storage-пен жұмыс туралы [вебинарларды](#onboarding-create-bucket-webinars) қараңыз.

<info>


Жеке кабинет интерфейсі бейнеде және сабақта көрсетілгеннен өзгеше болуы мүмкін. 

</info>

## Бакет жасаңыз және оған объект орналастырыңыз {params[number=1.1;position=prefix;anchor=onboarding-create-bucket-create]}

Осы нұсқаулықтың барлық қадамдарынан өткен соң, сіз:

1. [VK Object Storage сервисі үшін](#create_account) аккаунт жасайсыз.
1. [Бакет](#create_bucket) жасайсыз.
1. ACL жария баптаулары бар [объектіні](#create_public_object) қосып, оған сілтеме арқылы қолжетімділік бересіз.
1. [Объектіге](#access_check) қолжетімділікті тексересіз.



### 1. VK Object Storage сервисі үшін аккаунт жасаңыз {params[number=1.1.1;position=prefix;anchor=create_account]}

   1. [Өтіңіз](https://kz.cloud.vk.kz/app) VK Cloud жеке кабинетіне.
   1. **Object Storage → Аккаунттар** бөліміне өтіңіз.
   1. **Аккаунт қосу** немесе **Қосу** батырмасын басыңыз.
   1. Аккаунт атауын беріңіз.
   1. **Жасау** батырмасын басыңыз.
   1. Ашылған терезеде қатынас кілтінің идентификаторын (**Access Key ID**) және құпия кілтті (**Secret Key**) көшіріп, сақтаңыз.

      <warn>

      
      Терезе жабылғаннан кейін құпия кілтті қалпына келтіру мүмкін болмайды. Егер кілт жоғалса, жаңасын жасаңыз.
      

      </warn>


### 2. Бакет жасаңыз {params[number=1.1.2;position=prefix;anchor=create_bucket]}

1. **Object Storage** → **Бакеттер** бөліміне өтіңіз.
1. **Жасау** батырмасын басыңыз.
1. [Ұсынылған ережелерге](/kz/storage/s3/concepts/about#bucket_naming) сәйкес келетін бакет атауын енгізіңіз.

   Бакет жасалғаннан кейін оның атауын өзгерту мүмкін болмайды.

1. [Сақтау класын](/kz/storage/s3/concepts/about#storage_class) таңдаңыз. Оны кейінірек [өзгерте аласыз](/kz/storage/s3/instructions/change-storage-class).
1. **Бакет жасау** батырмасын басыңыз.


### 3. ACL жария баптаулары бар объектіні қосып, оған қолжетімділік беріңіз {params[number=1.1.3;position=prefix;anchor=create_public_object]}

1. Объектіні қосыңыз:

   1. Жасалған бакеттің атауын басыңыз.
   1. **Файл қосу** батырмасын басыңыз.
   1. `Public-read` ACL баптауын таңдаңыз.
   1. **Файлдарды таңдау** батырмасын басып, жүктеу үшін кез келген файлды таңдаңыз.

1. Жүктелген объектіге тікелей сілтеме арқылы қолжетімділік беріңіз:

   1. Бұрын жүктелген объекті үшін ![ ](/kz/assets/more-icon.svg "inline") белгішесін басып, **Файлға қолжетімділік** тармағын таңдаңыз.
   1. Жасалған тікелей сілтемені сақтаңыз.

      Сілтеме келесі түрде болады:

      ```https
      https://<ИМЯ_БАКЕТА>.hb.ru-msk.vkcloud-storage.ru/...
      ```

### 4. Объектіге қолжетімділікті тексеріңіз {params[number=1.1.4;position=prefix;anchor=access_check]}
Браузерде жасалған тікелей сілтеме бойынша өтіңіз. [Бұрын ACL жария баптауларымен қосылған](#create_public_object) объект жүктелуі тиіс.

### Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.1.5;position=prefix;anchor=delete_unused]}

Бакет және оған жүктелген объектілер [тарификацияланады](/kz/storage/s3/tariffication). Егер олар енді қажет болмаса:

1. [Объектілерді жойыңыз](/kz/storage/s3/instructions/objects/manage-object#udalenie_obekta).
1. [Бакетті жойыңыз](/kz/storage/s3/instructions/buckets/manage-bucket#bucket_delete).


## Бейненұсқаулық {params[number=1.2;position=prefix;anchor=video_bucket]}

Бұл бейнеде API арқылы бакетті басқаруға мүмкіндік беретін аккаунт жасалады, бакет жасалып, оған қолжетімділік бапталады, сондай-ақ VK Cloud жеке кабинетіндегі бакет баптаулары көрсетіледі.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="onboarding-create-bucket-video" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239414&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>

## Оқыту курсы {params[number=1.3;position=prefix;anchor=onboarding-create-bucket-courses]}

Тегін курстың [сабағынан](https://cloud.vk.ru/cloud-native-courses/advanced/cloud-storage-s3/) өтіңіз.

Сабақтың теориялық бөлігінде VK Object Storage сервисінің жалпы сипаттамалары, компоненттері мен функциялары қарастырылады. Практикалық бөлікте сіз бакет жасап, медиафайлдарды сақтау үшін оны Wordpress-ке қосасыз.

## Вебинарлар {params[number=1.4;position=prefix;anchor=onboarding-create-bucket-webinars]}

### Объектілік қоймамен жұмысты қалай бастау керек {params[number=1.4.1;position=prefix;anchor=onboarding-create-bucket-begin]}

Сіз бакеттерді қалай жасау керектігін, қолжетімділіктерді қалай басқаруды, кірістірілген қауіпсіздік тетіктерінің көмегімен ақпаратты қалай қорғауды және VK Object Storage-ты басқа бұлттық өнімдермен қалай интеграциялауды білесіз.

<details>
<summary>Вебинар жазбасы</summary>

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_bucket_begin" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239395&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>
</details>

### Тиімді және орнықты объектілік қойманы қалай құруға болады {params[number=1.4.2;position=prefix;anchor=onboarding-create-bucket-effective]}

Вебинар VK Object Storage-тың техникалық ерекшеліктерін, архитектурасын, деректерді қорғауды және басқа сервистермен интеграциясын түсінуге көмектеседі.

<details>
<summary>Вебинар жазбасы</summary>

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_bucket_effective" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239686&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>
</details>

### 1С деректерін сақтау үшін объектілік қойманы қалай пайдалану керек {params[number=1.4.3;position=prefix;anchor=onboarding-create-bucket-1c]}

Вебинарда VK Object Storage-ты 1С-пен интеграциялаудың техникалық егжей-тегжейлері ашылады. Сенімділік, деректерді қорғау және инфрақұрылым шығындарын азайту мәселелері қамтылады.

<details>
<summary>Вебинар жазбасы</summary>

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_bucket_1c" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239701&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>
</details>
