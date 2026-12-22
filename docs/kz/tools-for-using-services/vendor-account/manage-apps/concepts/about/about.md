# Жалпы ақпарат {params[number=1;position=prefix;anchor=index]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Сервислер орналастырылатын жүйенің толық атауы: Marketplace қосымшалар дүкені (XaaS).

Жүйенің қысқа атаулары: Marketplace, қосымшалар дүкені, дүкен.

Marketplace VK Cloud бұлтты платформасымен интеграцияланған. Marketplace бұлтты платформасының пайдаланушыларына онда орналастырылған сервислерге қол жеткізуді қамтамасыз етеді.

<info>



Дүкенге қосылған сервислер бұлтты платформасының ЖК-дегі **Қосымшалар дүкені** бөлімінде көрсетіледі.

</info>

Дүкенмен өзара әрекеттесетін пайдаланушы рөлдері:

* Жеткізуші — сервисті дүкенге қосады. Дүкеннің тесттік және ашық кеңістіктері (namespace) қолжетімді.
* Тұтынушы — дүкенде орналастырылған сервисді пайдаланады. Тек дүкеннің ашық кеңістіктері (namespace) қолжетімді.

Осы құжат жеткізушілерге арналған.

Осы құжат сервистерді дүкенге қосу рәсімін сипаттайды.

## Сервис түрлері {params[number=1.1;position=prefix;anchor=xaas_vendor_index_type_services]}

Дүкен келесі сервис түрлерін орналастыруға мүмкіндік береді:

* SaaS-қосымша — орталықтандырылған түрде орнатылған мультитенанттық өнім. Сервис жұмысына арналған инфрақұрылымды жеткізуші ұсынады. Жеткізуші сервисті үшінші тарап инфрақұрылымында да, бұлтты платформаның инфрақұрылымындағы өз жобасында да орналастырады. Пайдаланушыға сервис инстансына жеке тенант/аккаунт арқылы қол жеткізу беріледі.
* Image-based қосымша — пайдаланушының бұлтты жобасындағы виртуалды машиналардың бейнелері (образ) негізінде орналастырылатын өнім. Сервис жұмысы үшін бұлтты платформаның қосымша инфрақұрылымы пайдаланылуы мүмкін: виртуалды желілер, жүктемені теңгерушілер, DBaaS кластерлері, VK Object Storage, резервтік көшірмелеу. Сервис жұмысына арналған инфрақұрылымды бұлтты платформа ұсынады. Сервис инстанстары пайдаланушының жобасында орналастырылады.

   Marketplace бір ВМ-де де, кластерде де орналастырылатын image-based қосымшаларды орналастыруға мүмкіндік береді.

Сервис ұсынатын қызметтер тарифтік жоспарлар мен опциялар арқылы сипатталады. Тарифтік опция — жоспардың нақты бір параметрі.

Дүкеннің сервистермен өзара әрекеттесуі VK OSB протоколы бойынша брокерлер арқылы жүзеге асырылады ([сурет 1](#pic_xaas)). Брокер сервис конфигурациясын дүкенге жеткізуді қамтамасыз етеді: дүкен брокерді сервисдің ағымдағы конфигурациясы туралы мерзімді түрде сұрайды.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_xaas" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../assets/XaaS.png" alt="pic1" class="pp-img--align-left pp-img-noBorder" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 1 — Дүкеннің сервистермен өзара әрекеттесуі</div>
</div>

SaaS-брокер нақты бір SaaS-қосымшаның дүкенмен өзара әрекеттесуін қамтамасыз етеді. Image-based брокер image-based қосымшалардың дүкенмен өзара әрекеттесуін қамтамасыз етеді. Image-based брокердің ішінде бір жеткізушінің image-based қосымшаларын біріктіретін тенанттар бар.

<warn>



SaaS-қосымшаның жеткізушісі SaaS-брокерді әзірлейді.

Image-based қосымшаның жеткізушісі image-based брокер үшін сервистік пакетті әзірлейді.

Image-based қосымшаларға арналған брокерді VK әзірлеген.

</warn>

Дүкеннің құрамына кіреді:

* Сервис жариялануына дейінгі конфигурациясы тексерілетін тесттік кеңістіктер (`NameSpace_test`). Сервисдің барлық ревизиялары қолжетімді.
* Сервис жарияланатын ашық кеңістіктер (`NameSpace_public`). Тек сервисдің соңғы жарияланған ревизиясы қолжетімді.

Тесттік кеңістіктерге (namespace) қол жеткізу тек жеткізушілерге беріледі. Пайдаланушының бірнеше кеңістікке (namespace) қол жеткізуі болса, дүкеннің каталогында оған қол жеткізуі бар кеңістіктердің кемінде бірінде орналастырылған барлық сервистер мен олардың ревизиялары көрінеді.

Image-based қосымша үшін тесттік және ашық кеңістіктер (namespace) сервистік кілтте және image-based брокерде, ал SaaS-қосымша үшін — брокерді Marketplace-те тіркеу кезінде SaaS-брокерде белгіленеді.

Сервисмен байланысты және дүкенмен интеграция кезінде пайдаланылатын сущностілер [кестеде 1](#tab_entities) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_entities" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 1 — Сервисмен байланысты сущностілер</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис инстансы (Service instance)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Пайдаланушыда орналастырылған сервис данасы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервистік байланыстыру (Service binding)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Брокерге бұлтты платформаның сұрауы негізінде сервис инстансы орналастырылғаннан кейін жасалатын және сервис инстансымен байланысатын сущность.

Сервистік байланыстыру көбіне пайдаланушыға сервиске қол жеткізуге арналған құпия ақпаратты беруге қолданылады. Егер сервис дүкеннің қатысуынсыз қол жеткізу деректерін жібере алатын болса, бұл міндетке сервистік байланыстыруды қолданудың қажеті жоқ. Сервистік байланыстырулар қолданылатын міндеттер нақты бір сервиске байланысты</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<info>



SaaS-қосымшаның сервис инстансы — SaaS-қосымшаның тенанты/аккаунты. Мысалы, VK Testers SaaS-қосымшасының инстансы VK Testers-тегі бір компанияға сәйкес келеді.

</info>

## Тарифтік опциялардың түрлері {params[number=1.2;position=prefix;anchor=xaas_option_types]}

[кестеде 2](#tab_tariff_options_types) келтірілген тарифтік опция түрлері қолдау көрсетіледі.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_tariff_options_types" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 2 — Тарифтік опциялардың түрлері</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Тарифтік опция түрі</th>
<th class="tableblock halign-left valign-top">SaaS-қосымша</th>
<th class="tableblock halign-left valign-top">Image-based қосымша</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сандық (integer, number)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жолдық (string)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Логикалық (boolean)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Datasource</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

</div>
</div>

`datasource` опция түрі бұлтты платформаның сущностілерімен байланысты опцияларды сипаттау үшін қолданылады. Мұндай түр бұлтты платформаның деректерін нақты уақыт режимінде пайдалануға мүмкіндік береді. Сервисді қосу немесе тарифтік жоспарды жаңарту кезінде опцияның мүмкін мәндері осы деректер негізінде қалыптастырылады.

`datasource` қолдайтын түрлері:

* Бұлтты платформаның пайдаланушы жобасында қолжетімді ВМ түрлері.
* Бұлтты платформаның қолжетімділік аймақтары.
* Бұлтты платформаның жобасында қолжетімді виртуалды желілер.
* Диск түрі.

## Тарификация {params[number=1.3;position=prefix;anchor=xaas_billing]}

Тарифтік жоспарлар ақылы немесе тегін болуы мүмкін.

Тарифтік жоспарларда ақылы тарифтік опциялар болуы мүмкін. Келесі түрдегі ақылы опциялар қолдау көрсетіледі:

* Сандық.
* Логикалық.

Тарифтік жоспарлар мен опциялардың құны сервис конфигурациясында сипатталады.

Тарификация түрлерінің (төлем тәсілдерінің) сипаттамасы [кестеде 3](#tab_tariff_types) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_tariff_types" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 3 — Тарификация түрлері</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тегін (Free)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервисді пайдаланғаны үшін төлем жоқ.

Image-based қосымша үшін бұлтты платформаның инфрақұрылымы төленеді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Алдын ала төлемді (Upfront Commitment)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервис үшін төлем есепті кезеңде бір рет, сервис қосылған күні немесе тарифтік жоспар өзгерген күні алынады. Есепті кезеңнің ұзақтығы мен алу күні сервис конфигурациясында бапталады (толығырақ — [plan.yaml файлы](/kz/tools-for-using-services/vendor-account/manage-apps/ibservice_add/ibservice_configure/ibplan#ibplan), [Тарифтік жоспардың параметрлері](/kz/tools-for-using-services/vendor-account/manage-apps/saas_add/saas_configure/saas_plan#saas_plan_param) бөлімдерінде).

Құны тұрақты.

Егер алу сәтінде жобаның шотында қаражат жеткіліксіз болса, пайдаланушы мәжбүрлі түрде тегін тарифтік жоспарға ауыстырылады.

Егер сервистің тегін тарифтік жоспары болмаса, сервис инстансы деактивацияланады және пайдаланушы оған қол жеткізуден айырылады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кейін төлемді (Usage Based)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервис үшін төлем есепті кезеңде сервис ресурстарының іс жүзінде пайдаланылған көлеміне байланысты есептеледі (мысалы, пайдаланылған қойма көлемі).

Сервис ресурстарының (тарифтік опциялардың) пайдаланылуы үшін төлем дүкен алған метрикалар негізінде пайдалану фактісі бойынша жүргізіледі. Метрикаларды алу тәсілдері:

* Pull-модель.
* Push-модель.

Дүкен метрикалар алатын тарифтік опциялар сервис конфигурациясында сипатталуы тиіс.

Аулардың жиілігі метрикаларды алу жиілігіне байланысты. Мысалы, дүкен метрикаларды айына бір рет алса, төлем айына бір рет алынады.

Егер алу сәтінде жобаның шотында қаражат жеткіліксіз болса, soft-кезең басталады:

* Пайдаланушыға шотты толтыру қажеттілігі туралы email-хабарлама жіберіледі, әйтпесе soft-кезең аяқталғаннан кейін сервис инстансы деактивацияланады (тоқтатылады).
* Soft-кезең ішінде жобаның шот балансы күн сайын тексеріледі. Қаражат жеткілікті болса, алу жүргізіледі.

Егер soft-кезең аяқталмай тұрып шот қажетті сомаға толтырылмаса, hard-кезең басталады:

* Жобаның шотынан қаражат мәжбүрлі түрде алынады, жоба мұздатылады.
* Сервис инстансы деактивацияланады, пайдаланушы оған қол жеткізуден айырылады.
* Пайдаланушыға шотты толтыру қажеттілігі туралы email-хабарлама жіберіледі, әйтпесе hard-кезең аяқталғаннан кейін сервис инстансы өшіріледі.

<err>



Егер hard-кезең аяқталмай тұрып жобаның шот балансы оң мәнге дейін толтырылмаса, сервис инстансы өшіріледі.

</err>

<warn>



Кейін төлемді алу тәсілі тек тегін тарифтік жоспардағы тарифтік опцияларға қолданылады.

</warn></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">BYOL (Bring Your Own License)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервистер үшін үшінші тарап лицензияларын пайдалану. Сервис инстансы лицензиясыз орналастырылады</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<warn>



Бұлтты платформаның сервистері кейін төлем шарттарымен ұсынылатын жобаларда сервис инстанстарының деактивациясы қолданылмайды.

</warn>

### Кейін төлемді тарификацияның Pull-моделі {params[number=1.3.1;position=prefix;anchor=billing_pull]}

<warn>



Кейін төлемді тарификацияның Pull-моделі тек SaaS-қосымшалар үшін қолдау көрсетіледі.

</warn>

Pull-модель — сервисден алынған есеп негізінде іс жүзінде пайдаланылған ресурстар бойынша метрикаларды алу тәсілі. Дүкен тарапынан белгіленген жиілікпен брокерге өңделмеген есептердің бар-жоғы туралы сұрау жіберіледі ([сурет 2](#pic_xaas_saas_broker_resource_usage)):

1. Егер брокерде өңделмеген есептер болса, брокер оларды дүкенге жібереді.
1. Егер брокерде өңделмеген есептер болмаса, келесі әрекеттер орындалады:

   1. Брокер сервисден есеп сұрайды.
   1. Брокердің сұрауы бойынша сервис оған барлық бар сервис инстанстары бойынша есеп жібереді.
   1. Брокер есепке `batch_id` идентификаторын тағайындайды.
   1. Брокер дүкеннің сұрауына жауап ретінде оған өңделмеген есепті жібереді.

1. Дүкен алынған есеп негізінде пайдаланылған ресурстардың құнын есептейді.
1. Есеп өңделгеннен кейін (бұл есеп бойынша қаражат алынды немесе жоспарланды) дүкен брокерге осы есептің `batch_id`-ін хабарлайды. Әрі қарай брокер өңделген есептерді дүкенге жібермейді.

Дүкеннен брокерге сұраулардың жіберілу жиілігі сервис конфигурациясындағы `billing_cycle_step` параметрінде бапталады (толығырақ — [Тарифтік жоспардың параметрлері](/kz/tools-for-using-services/vendor-account/manage-apps/saas_add/saas_configure/saas_plan#saas_plan_param) бөлімінде).

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_xaas_saas_broker_resource_usage" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../assets/SaaS_broker_resource_usage.png" alt="pic1" class="pp-img--align-left pp-img-noBorder" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 2 — Дүкен мен брокер арасындағы есеп берудің алмасуы</div>
</div>

SaaS-брокерде дүкенге есеп жіберетін әдістер іске асырылуы тиіс. Есептің пішімі [2. SaaS-брокерді әзірлеңіз](/kz/tools-for-using-services/vendor-account/manage-apps/saas_add/saas_broker#saas_broker) бөлімінде келтірілген.

### Кейін төлемді тарификацияның Push-моделі {params[number=1.3.2;position=prefix;anchor=billing_push]}

Push-модель — сервис жіберетін API-сұрау арқылы іс жүзінде пайдаланылған ресурстар бойынша метрикаларды алу тәсілі. API-сұраудың параметрлері [кестеде 4](#tab_metrics_request) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_metrics_request" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 4 — Дүкенге метрикалар жіберу сұрауының параметрлері</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Мәні</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау әдісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`POST`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау жолы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/usages`

Мұнда `<CLOUD_HOST>` — `https://cloud.vk.ru` бұлтты платформасының домендік атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`Content-Type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`application/json`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау денесі (`--data`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау денесінде сервис инстанстары бойынша метрикалар беріледі. Келесі параметрлерді көрсету қажет:

* `base_date` — метрикаларды жіберу күні, RFC3339 пішімінде.

   Егер күн көрсетілмесе, API-сұраудың орындалуының ағымдағы күні мен уақыты қолданылады.
* `broker_id` — брокердің дүкенде тіркелген ID-сі. Брокердің ID-сін алу үшін [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына келесі ақпаратпен хат жіберіңіз:

   * Компания атауы.
   * Сервис атауы.

   Компанияда тек бір SaaS-брокер немесе image-based брокерде тек бір тенант болса, бұл параметрді көрсетпеңіз.
* `usages` — сервисдің пайдаланылған ресурстары бойынша метрикалар.

   * `usages.instance_uuid` — сервис инстансының ID-сі.
   * `usages.param` — тарифтік опцияның атауы. SaaS-қосымша үшін атау JSON-файлда көрсетілген атауға, ал image-based қосымша үшін опцияның YAML-файлының атауына сәйкес болуы тиіс.
   * `usages.value` — тұтынылған тарифтік опция мөлшері</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-service-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<SERVICE_TOKEN_USAGES>` — метрикаларды жіберу үшін арналған сервистік кілт. Метрикаларға арналған сервистік кілтті алу үшін [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына келесі ақпаратпен хат жіберіңіз:

* Компания атауы.
* Метрикаларды жібергендегі сервистік кілттің иесі болып тағайындалатын пайдаланушының email мекенжайы.

Әдепкі бойынша метрикаларға арналған сервистік кілттің қолданылу мерзімі — 1 жыл.

<warn>



Image-based қосымшаның сервистік пакетін жүктеу кезінде қолданылатын сервистік кілт арқылы дүкенге метрикалар жіберу мүмкін емес.

</warn></p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Дүкенге метрикалар жіберу сұрауының мысалы</div>
<div class="pp-caption-block__content">

```console
$ curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/usages \
-H "Content-Type: application/json" \
-H 'x-service-token: <SERVICE_TOKEN_USAGES>' \
--data '{
      "broker_id": "7",
      "usages: [
        {
        "instance_uuid": "078621f1-ebe3-4f16-b998-503c487e4bfc",
        "param": "storage", // JSON-файлдағы опцияның атауы немесе YAML-файлдың атауы
        "value": 2.55786
        }
      ]
}'
```


</div>
</div>

HTTP жауап кодтары [кестеде 5](#tab_http_response_codes) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_response_codes" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 5 — HTTP жауап кодтары</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Метрикалар жіберілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">400, 500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрауды орындау қатесі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Авторизация қатесі</p></td>
</tr>
</tbody>
</table>

</div>
</div>

## Тарифтік жоспарлар матрицасы {params[number=1.4;position=prefix;anchor=xaas_tariff_matrix]}

Тарифтік жоспарлар матрицасы ([сурет 3](#pic_preview)) сервис туралы ақпаратты қараған кезде тарифтер бетінде көрсетіледі. Матрица негізінде пайдаланушы сервисдің тарифтерін бір-бірімен салыстыра алады: қандай опциялар қандай тарифтік жоспарға кіреді.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_preview" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../assets/Preview.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 3 — Тарифтік жоспарлар матрицасы</div>
</div>

Тарифтік жоспарлар матрицасы сервис конфигурациясында сипатталады. Онда пайдаланушы тарифтік жоспарды таңдайтын сервисдің тарифтік опциялары көрсетіледі.

## Тарифтік жоспар конфигурациясының шебері {params[number=1.5;position=prefix;anchor=xaas_wizard]}

Сервисді қосу кезінде және тарифтік жоспарды жаңарту кезінде пайдаланушыға тарифтік жоспар конфигурациясының шебері көрсетіледі.

Тарифтік жоспар конфигурациясының шебері пайдаланушыға нақты бір тарифтік жоспар үшін тарифтік опцияларды баптауға мүмкіндік береді.

Дүкеннің интерфейсінде тарифтік жоспар конфигурациясының шебері жеке беттерге бөлінген ([сурет 4](#pic_xaas_wizard)). Әр бет тарифтік жоспарды баптаудың нақты бір кезеңін сипаттайды. Бетте осы кезеңде бапталатын тарифтік опциялар көрсетіледі. Опциялар топтарға біріктірілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_xaas_wizard" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

![pic1](../../assets/Wizard.png)

</div>
<div class="pp-caption pp-caption--center pp-caption--under">Сурет 4 — Тарифтік жоспар конфигурациясының шебері</div>
</div>

Тарифтік жоспар конфигурациясы шеберінің бірінші және соңғы беттері автоматты түрде қосылады. Қалған беттер сервис конфигурациясында сипатталады.

Тарифтік жоспар конфигурациясының шеберінде тарифтік жоспардың және ақылы тарифтік опциялардың құны көрсетіледі. Image-based қосымшалар үшін қосымша түрде бұлтты платформаның инфрақұрылымының құны көрсетіледі, ол бұлтты платформаның тарифтеріне сәйкес автоматты түрде есептеледі. Есептеуге арналған параметрлер image-based қосымшаның конфигурациясында сипатталады.