

<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>
Marketplace — клиенттерге әртүрлі үшінші тарап сервистеріне қолжетімділік беретін VK Cloud ішкі жүйесі:

- вендор ұсынатын;
- opensource-шешімдер;
- меншікті әзірлеме сервистері.

Инфрақұрылым мен БҚ-ны өрістету немесе тенантты (аккаунтты) жасау жөніндегі барлық егжей-тегжейлер VK Cloud жағында қалады. Пайдаланушы сервисінің дайындалған данасын (сервис инстансын) алады, оны қажет болған жағдайда өз қажеттіліктеріне қарай қосымша баптай алады. Өрістетілген барлық сервис инстанстары VK Cloud жобасы аясында [тарификацияланады](../../tariffication) және [басқарылады](../../instructions/pr-instance-manage). Қолданбалар дүкені сервистерді жылдамырақ іске қосуға көмектеседі және оларды қолдауды жеңілдетеді.

<warn>



Қолданбалар дүкеніндегі сервистерді пайдалана отырып, сіз [пайдаланушы келісімімен](/kz/start/legal/digital-cloud/marketplace) келісесіз.

</warn>

## Сервис түрлері {params[anchor=marketplace-about-types]}

VK Cloud сервистердің екі түрін қолдайды:

- SaaS сервистері — орталықтандырылған орнатылған [мультитенантты](https://habr.com/kz/companies/microsoft/articles/145027) өнімдер. Вендор сервисті не меншікті инфрақұрылымында, не VK Cloud-тағы өз жобасының инфрақұрылымында өрістетеді. Пайдаланушыға сервиске жеке аккаунт (тенант) арқылы қолжетімділік беріледі. Сервисті және оның инстанстарын басқару VK Cloud жағында орындалады.
- Image-based сервистері — VK Cloud жобасында виртуалды машиналар образдарының негізінде өрістетілетін өнім. Өнімді қолдау үшін қосымша инфрақұрылым пайдаланылуы мүмкін: виртуалды желілер, жүктеме теңгергіштері, DBaaS кластерлері, S3 объектілік қоймасы, резервтік көшіру. Сервисті, оның инстанстарын, сондай-ақ инфрақұрылымды басқару VK Cloud жағында орындалады.

Әр сервис түрі VK Cloud-та әртүрлі жолмен инициализацияланады:

<tabs>
<tablist>
<tab>SaaS</tab>
<tab>Image-based</tab>
</tablist>
<tabpanel>



1. Пайдаланушы сервисті жобаға [қосады](../../instructions/pr-instance-add).
1. VK Cloud жеткізушіге оның өнімінде аккаунт-тенант жасауға сұрау жібереді.
1. Жеткізуші жаңа аккаунтты тіркейді, реквизиттерді VK Cloud-қа жібереді.
1. VK Cloud [басқару](../../instructions/pr-instance-manage) үшін сервис инстансын жасайды және қолжетімділік реквизиттерін пайдаланушыға жібереді.

</tabpanel>
<tabpanel>



1. Пайдаланушы сервисті жобаға [қосады](../../instructions/pr-instance-add).
1. VK Cloud пайдаланушы жобасында қажетті инфрақұрылымды жасайды.
1. VK Cloud құрылған инфрақұрылымға сервисті орнатады.
1. VK Cloud [басқару](../../instructions/pr-instance-manage) үшін сервис инстансын жасайды және қолжетімділік реквизиттерін пайдаланушыға жібереді.

</tabpanel>
</tabs>

SaaS және image-based сервистері үшін негізгі айырмашылықтар:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Ерекшелік / Түрі</th>
<th class="tableblock halign-left valign-top"> SaaS</th>
<th class="tableblock halign-left valign-top"> Image-based</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Инфрақұрылымның орналасуы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жеткізуші компания жағындағы жеке аккаунт (тенант)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> VK Cloud-тағы жоба</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Өрістетілген инфрақұрылымды VK Cloud ЖК арқылы басқару</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Сервис инстансының мониторингі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> VK Cloud сервистерімен интеграция</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [Тарификация](../../tariffication)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Өнімді пайдалану</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Өнімді пайдалану + жобада өрістетілген инфрақұрылым</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Тарифтік жоспарды өзгерту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Тарифтік жоспар опцияларын баптау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

## Жеткізушілерге арналған ақпарат

Жеткізушілер `marketplace@cloud.vk.com` адресіне хат жазу арқылы өз софтын VK Cloud бұлтына қоса алады.