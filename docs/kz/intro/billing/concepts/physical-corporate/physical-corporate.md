# Жеке және заңды тұлғалардың биллингі {params[number=1;position=prefix;anchor=billing-physical-corporate]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Бұл мақалада VK Cloud жүйесінде жеке және заңды тұлғаларға (соның ішінде жеке кәсіпкерлерге) қолжетімді жұмыс схемалары мен мүмкіндіктер сипатталған.

Әдепкі бойынша жаңа жобаларда жеке тұлғаларға арналған жұмыс схемасы қолданылады. Бұл схема VK Cloud тарапынан бухгалтерлік [есептік құжаттарды](../report#billing-report-legal-entities) алуды көздемейді.

Заңды тұлғаларға (ЮЛ) және жеке кәсіпкерлерге (ИП) ыңғайлы болу үшін есептік құжаттарды алуға, құжат айналымын оңтайландыруға және қызметтерді ыңғайлырақ төлеуге мүмкіндік беретін мүмкіндіктер іске асырылған. Бұл опцияларды жобада қосымша қосып, баптау керек.

Ұйымдар мен ИП VK Cloud жүйесімен жеке немесе заңды тұлға ретінде, өз таңдауы бойынша жұмыс істей алады.

<info>


Егер сіз VK Cloud жүйесімен заңды тұлға немесе ИП ретінде жұмыс істеуді жоспарласаңыз, жеке кабинетте ЮЛ-ді [қосымша тіркеуден](#billing-physical-corporate-legal-entities-registration-complete) өткізіңіз.

</info>

## Төлем схемасы {params[number=1.1;position=prefix;anchor=billing-physical-corporate-payment-scheme]}

### Алдын ала төлем {params[number=1.1.1;position=prefix;anchor=billing-physical-corporate-prepay]}

Пайдаланушы жоба балансын алдын ала белгілі бір сомаға [толтырады](../../instructions/payment#billing-payment-balance-charge). Енгізілген қаражат жобаның дербес шотына түседі, кейіннен сол жерден қызметтерді төлеуге жұмсалады. Егер жоба минусқа кетсе, дербес шот балансы оң мәнге айналғанға дейін ол автоматты түрде [мұздатылады](../../../../tools-for-using-services/account/concepts/projects#projects-auto-freeze).

<tabs>
<tablist>
<tab>Жеке тұлғалар</tab>
<tab>Заңды тұлғалар және ИП</tab>
</tablist>
<tabpanel>



Жеке тұлғалар VK Cloud жүйесімен тек алдын ала төлем бойынша жұмыс істейді.

</tabpanel>
<tabpanel>



Заңды тұлғалар мен ИП әдепкі бойынша алдын ала төлем бойынша жұмыс істейді, бірақ олар үшін кейінгі төлем бойынша жұмыс та қолжетімді.

Алдын ала төлем бойынша жұмыс істегенде заңды тұлғаға [есептік құжаттардан](../report#billing-report-legal-entities) тек әмбебап беру құжаты (УПД) ұсынылады. Қалған құжаттар опционалды.

</tabpanel>
</tabs>

### Кейінгі төлем {params[number=1.1.2;position=prefix;anchor=billing-physical-corporate-postpay]}

Пайдаланушыға айына бір рет қызметтерді пайдаланғаны үшін шот қойылады. Мұндай схема кезінде жоба дербес шотының балансы әрқашан теріс болады, бірақ жоба [мұздатылмайды](../../../../tools-for-using-services/account/concepts/projects#projects-auto-freeze).

<tabs>
<tablist>
<tab>Жеке тұлғалар</tab>
<tab>Заңды тұлғалар және ИП</tab>
</tablist>
<tabpanel>



Жеке тұлғалар үшін кейінгі төлем бойынша жұмыс істеу қолжетімсіз.

</tabpanel>
<tabpanel>



Кейінгі төлем бойынша жұмыс істеу VK Cloud жүйесімен осы схема бекітілген [жеке шарт](#billing-physical-corporate-agreement-type) жасалған жағдайда қолжетімді. Әдепкі бойынша заңды тұлғалар мен ИП алдын ала төлем бойынша жұмыс істейді.

Кейінгі төлем бойынша жұмыс істегенде заңды тұлға мен ИП үшін [есептік құжаттар](../report#billing-report-legal-entities) ретінде әмбебап беру құжаты (УПД) мен төлем шоты ұсынылады. Қалған құжаттар опционалды.

</tabpanel>
</tabs>

## Шарт түрі {params[number=1.2;position=prefix;anchor=billing-physical-corporate-agreement-type]}

<tabs>
<tablist>
<tab>Жеке тұлғалар</tab>
<tab>Заңды тұлғалар және ИП</tab>
</tablist>
<tabpanel>



Жеке тұлғалар VK Cloud жүйесімен тиісті қызметтердің [жария оферта шарттары](/kz/start/legal) бойынша жұмыс істейді. VK Cloud тарапынан жария оферта шарттары мынадай түрде жасалады:

- [Мәскеу өңіріндегі](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) жобалар үшін — РФ-да тіркелген ООО «ВК» атынан;
- Қазақстан өңіріндегі жобалар үшін — Қазақстанда тіркелген ТОО «QazCloud» атынан.

</tabpanel>
<tabpanel>



ЮЛ және ИП VK Cloud жүйесімен тиісті қызметтердің [жария офертасы](/kz/start/legal) шарттары негізінде немесе жеке шарт бойынша жұмыс істейді.

Шарттарға қатысты барлық сұрақтар бойынша VK Cloud құжат айналымы бөліміне [docs_vktech@vk.company](mailto:docs_vktech@vk.company) поштасына жазыңыз.

### Жария оферта шарттары {params[number=1.2.1;position=prefix;anchor=billing-physical-corporate-offer]}

Әдепкі бойынша барлық пайдаланушылар жария оферта шарттары бойынша жұмыс істейді. VK Cloud тарапынан жария оферта шарттары мынадай түрде жасалады:

- Мәскеу өңіріндегі жобалар үшін — РФ-да тіркелген ООО «ВК» атынан;
- Қазақстан өңіріндегі жобалар үшін — Қазақстанда тіркелген ТОО «QazCloud» атынан.

### Жеке шарт {params[number=1.2.2;position=prefix;anchor=billing-physical-corporate-individual]}

Егер сіздің ЮЛ немесе ИП жоба өңіріне сәйкес елдің резиденті болмаса немесе сізге шарттың неғұрлым икемді талаптары қажет болса — мысалы, [кейінгі төлем](#billing-physical-corporate-payment-scheme) есеп айырысу схемасы, — VK Cloud жүйесімен [жеке шарт жасаңыз](../../../../intro/billing/instructions/corporate#billing-corporate-setup).

</tabpanel>
</tabs>

## Ұсынылатын төлем тәсілдері {params[number=1.3;position=prefix;anchor=billing-physical-corporate-payment-methods]}

Жеке және заңды тұлғаларға, соның ішінде ИП-ға да, тиісті өңірдегі барлық [төлем тәсілдері](../../concepts/payment-methods#billing-payment-methods) қолжетімді, бірақ олардың кейбірі жеке тұлғаларға, ал басқалары заңды тұлғаларға ыңғайлырақ.

<tabs>
<tablist>
<tab>Жеке тұлғалар</tab>
<tab>Заңды тұлғалар және ИП</tab>
</tablist>
<tabpanel>



Жобаға байланыстырылған банктік карта — ең ыңғайлы төлем тәсілі. Бұл тәсілдің артықшылықтары:

- балансты [автоматты толтыруды](../../instructions/add-card#billing-add-card-refill) баптауға болады;
- қолмен толтырғанда карта деректемелерін әр жолы қайта енгізудің қажеті жоқ.

</tabpanel>
<tabpanel>



Қызметтерді банктік аударым арқылы төлеу ұсынылады, өйткені тек осындай төлемдер ғана [есептік құжаттарда](../report#billing-report-edm) көрсетілуі мүмкін.

<info>


Заңды тұлғалар мен ИП да жоба балансын банктік картадан толтыра алады — мысалы, жобаның мұздатылуын болдырмау үшін қаражатты шұғыл есепке жатқызу қажет болса. Банктік карталармен жасалған төлемдер бойынша есептен шығарулар [заңды тұлғаларға арналған жабушы құжаттарға](../report#billing-report-documents-composition) кірмейді: УПД, өзара есеп айырысуларды салыстыру актісі.

</info>

</tabpanel>
</tabs>

## Заңды тұлғаларды қосымша тіркеу {params[number=1.4;position=prefix;anchor=billing-physical-corporate-legal-entities-registration-complete]}

[заңды тұлғаларға арналған жабушы құжаттар](../../instructions/corporate#billing-corporate) деп жеке кабинеттегі жоба баптауларында заңды тұлғаның немесе ИП-ның деректемелерін сақтауды айтады. Деректемелерді қолмен көрсету қажет емес, олар СТН енгізілгеннен кейін автоматты түрде толтырылады.

Қосымша тіркеуден кейін [алдын ала төлем](#billing-physical-corporate-payment-scheme) бойынша жұмыс істейтін ұйымдар жеке кабинеттен толық деректемелері бар [төлем шоттарын](../../instructions/bill-generation#billing-bill-generation) жүктей алады. Кейінгі төлем бойынша жұмыс істейтін ұйымдар төлем шоттарын VK Cloud тарапынан алады және оларды ЖК-де өздігінен қалыптастыра алмайды.

## ЭДО {params[number=1.5;position=prefix;anchor=billing-physical-corporate-edm]}

<tabs>
<tablist>
<tab>Жеке тұлғалар</tab>
<tab>Заңды тұлғалар және ИП</tab>
</tablist>
<tabpanel>



Жеке тұлғалар үшін VK Cloud жүйесімен электрондық құжат айналымы (ЭДО) жүйелері арқылы жұмыс істеу қолжетімсіз.

</tabpanel>
<tabpanel>



VK Cloud жүйесімен [электрондық құжат айналымы (ЭДО)](../report#billing-report-edm) жүйесі арқылы жұмыс істейтін ұйымдар мен ИП VK Cloud тарапынан [есептік құжаттарды](../report#billing-report-legal-entities) электрондық түрде алады.

ЭДО бойынша жұмыс істемейтін ұйымдар мен ИП [есептік құжаттардың түпнұсқаларын](../report#billing-report-originals-delivering) өздерінің пошталық мекенжайына алады.

Әдепкі бойынша ЭДО қосылмаған.

<info>


ЭДО бойынша жұмыс тек РФ резиденті ұйымдарға және [Мәскеу өңірінде](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) жұмыс істейтін ИП-ға ғана қолжетімді.

</info>

</tabpanel>
</tabs>

## Жеке және заңды тұлғалар үшін айырмашылықтар: қорытынды {params[number=1.6;position=prefix;anchor=billing-physical-corporate-differences]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"></th>
<th class="tableblock halign-left valign-top">Жеке тұлғалар</th>
<th class="tableblock halign-left valign-top">Заңды тұлғалар және ИП</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Төлем схемасы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Алдын ала төлем</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Алдын ала төлем немесе кейінгі төлем</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Шарт түрі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жария оферта шарттары</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жария оферта шарттары немесе жеке шарт</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ұсынылатын<br>төлем тәсілі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жобаға байланыстырылған карта</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Банктік аударым</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қосымша тіркеу</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Опционалды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">ЭДО-ға қосылу</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Опционалды</p></td>
</tr>
</tbody>
</table>

![](../../../../assets/no.svg "inline") белгішесі опцияның қолжетімсіз немесе қатысы жоқ екенін білдіреді.
