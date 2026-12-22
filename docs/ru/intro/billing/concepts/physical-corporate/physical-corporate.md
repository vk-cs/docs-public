# Биллинг физических и юридических лиц {params[number=1;position=prefix;anchor=billing-physical-corporate]}

Эта статья описывает схемы работы и возможности, которые доступны в VK Cloud физическим и юридическим лицам (включая индивидуальных предпринимателей).

По умолчанию в новых проектах применяется схема работы для физических лиц. Эта схема не подразумевает получения бухгалтерских [отчетных документов](../report#billing-report-legal-entities) от VK Cloud.

Для удобства юридических лиц (ЮЛ) и индивидуальных предпринимателей (ИП) реализованы возможности, которые позволяют получать отчетные документы, оптимизируют ведение документооборота и помогают более удобно оплачивать сервисы. Эти опции нужно дополнительно подключать и настраивать в проекте.

Организации и ИП могут работать с VK Cloud как физические или юридические лица, по их выбору.

<info>


Если вы планируете работать с VK Cloud как юридическое лицо или ИП, пройдите [дорегистрацию](#billing-physical-corporate-legal-entities-registration-complete) ЮЛ в личном кабинете.

</info>

## Схема оплаты {params[number=1.1;position=prefix;anchor=billing-physical-corporate-payment-scheme]}

### Предоплата {params[number=1.1.1;position=prefix;anchor=billing-physical-corporate-prepay]}

Пользователь заранее [пополняет](../../instructions/payment#billing-payment-balance-charge) баланс проекта на определенную сумму. Внесенные средства поступают на лицевой счет проекта, откуда потом расходуются на оплату сервисов. Если проект уходит в минус, он автоматически [замораживается](../../../../tools-for-using-services/account/concepts/projects#projects-auto-freeze) до тех пор, пока баланс лицевого счета не станет положительным.

<tabs>
<tablist>
<tab>Физические лица</tab>
<tab>Юридические лица и ИП</tab>
</tablist>
<tabpanel>



Физические лица работают с VK Cloud только по предоплате.

</tabpanel>
<tabpanel>



Юридические лица и ИП по умолчанию работают по предоплате, но им доступна и работа по постоплате.

При работе по предоплате юридическому лицу из [отчетных документов](../report#billing-report-legal-entities) предоставляется только универсальный передаточный документ (УПД). Другие документы опциональны.

</tabpanel>
</tabs>

### Постоплата {params[number=1.1.2;position=prefix;anchor=billing-physical-corporate-postpay]}

Пользователю раз в месяц выставляется счет за использование сервисов.

<tabs>
<tablist>
<tab>Физические лица</tab>
<tab>Юридические лица и ИП</tab>
</tablist>
<tabpanel>



Физическим лицам работа по постоплате недоступна.

</tabpanel>
<tabpanel>



Работа по постоплате доступна, если заключить с VK Cloud [индивидуальный договор](#billing-physical-corporate-agreement-type), в котором зафиксирована эта схема. По умолчанию юридические лица и ИП работают по предоплате.

При работе по постоплате юридическому лицу и ИП в качестве [отчетных документов](../report#billing-report-legal-entities) предоставляются универсальный передаточный документ (УПД) и счет на оплату. Другие документы опциональны. Вы можете [скачать](/ru/intro/billing/instructions/closing-docs#billing-closing-docs) отчетные документы в личном кабинете VK Cloud.

</tabpanel>
</tabs>

## Тип договора {params[number=1.2;position=prefix;anchor=billing-physical-corporate-agreement-type]}

<tabs>
<tablist>
<tab>Физические лица</tab>
<tab>Юридические лица и ИП</tab>
</tablist>
<tabpanel>



Физические лица работают с VK Cloud по [договорам публичной оферты](/ru/start/legal) соответствующих сервисов. Со стороны VK Cloud договоры публичной оферты заключаются:

- для проектов в [регионе](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) Москва — от имени ООО «ВК», зарегистрированного в РФ;
- для проектов в регионе Казахстан — от имени ТОО «QazCloud», зарегистрированного в Казахстане.

</tabpanel>
<tabpanel>



ЮЛ и ИП работают с VK Cloud либо на основании договоров [публичной оферты](/ru/start/legal) соответствующих сервисов, либо по индивидуальному договору.

По всем вопросам, связанным с договорами, пишите в отдел документооборота VK Cloud на почту [docs_vktech@vk.company](mailto:docs_vktech@vk.company).

### Договоры публичной оферты {params[number=1.2.1;position=prefix;anchor=billing-physical-corporate-offer]}

По умолчанию все пользователи работают по договорам публичной оферты. Со стороны VK Cloud договоры публичной оферты заключаются:

- для проектов в регионе Москва — от имени ООО «ВК», зарегистрированного в РФ;
- для проектов в регионе Казахстан — от имени ТОО «QazCloud», зарегистрированного в Казахстане.

### Индивидуальный договор {params[number=1.2.2;position=prefix;anchor=billing-physical-corporate-individual]}

Если ваше ЮЛ или ИП не является резидентом страны, соответствующей региону проекта, или вам необходимы более гибкие условия договора — например, [постоплатная](#billing-physical-corporate-payment-scheme) схема расчетов, — [заключите индивидуальный договор](../../../../intro/billing/instructions/corporate#billing-corporate-setup) c VK Cloud.

</tabpanel>
</tabs>

## Рекомендованные способы оплаты {params[number=1.3;position=prefix;anchor=billing-physical-corporate-payment-methods]}

И физическим, и юридическим лицам, включая ИП, доступны все [способы оплаты](../../concepts/payment-methods#billing-payment-methods) в соответствующем регионе, но одни из них более удобны для физических, другие — для юридических лиц.

<tabs>
<tablist>
<tab>Физические лица</tab>
<tab>Юридические лица и ИП</tab>
</tablist>
<tabpanel>



Привязанная к проекту банковская карта  — наиболее удобный способ оплаты. Преимущества этого способа:

- можно настроить [автопополнение](../../instructions/add-card#billing-add-card-refill) баланса;
- при пополнении вручную не нужно каждый раз вводить реквизиты карты.

</tabpanel>
<tabpanel>



Рекомендуется оплачивать сервисы банковским переводом, так как только такие платежи могут быть отражены в [отчетных документах](../report#billing-report-edm).

<info>


Юридические лица и ИП тоже могут пополнять баланс проекта с банковской карты — например, если нужно экстренно зачислить средства, чтобы избежать заморозки проекта. Списания по платежам с банковских карт не включаются в [закрывающие документы для юридических лиц](../report#billing-report-documents-composition): УПД, акт сверки взаиморасчетов.

</info>

</tabpanel>
</tabs>

## Дорегистрация юридических лиц {params[number=1.4;position=prefix;anchor=billing-physical-corporate-legal-entities-registration-complete]}

Под [закрывающими документами для юридических лиц](../../instructions/corporate#billing-corporate) понимается сохранение реквизитов юридического лица или ИП в настройках проекта в личном кабинете. Вручную указывать реквизиты не нужно, они заполняются автоматически после ввода ИНН.

После дорегистрации те организации, которые работают по [предоплате](#billing-physical-corporate-payment-scheme), могут выгружать [счета на оплату](../../instructions/bill-generation#billing-bill-generation) с полными реквизитами из личного кабинета. Организации, работающие по постоплате, получают счета на оплату от VK Cloud в конце отчетного периода, а также могут [скачивать](../../instructions/closing-docs#billing-closing-docs) их в личном кабинете VK Cloud.

## ЭДО {params[number=1.5;position=prefix;anchor=billing-physical-corporate-edm]}

<tabs>
<tablist>
<tab>Физические лица</tab>
<tab>Юридические лица и ИП</tab>
</tablist>
<tabpanel>



Физическим лицам работа с VK Cloud через системы электронного документооборота (ЭДО) недоступна.

</tabpanel>
<tabpanel>



Организации и ИП, которые работают с VK Cloud через систему [электронного документооборота (ЭДО)](../report#billing-report-edm), получают от VK Cloud [отчетные документы](../report#billing-report) в электронном виде.

Организации и ИП, которые работают не по ЭДО, получают [оригиналы отчетных документов](../report#billing-report-originals-delivering) на свой почтовый адрес.

По умолчанию ЭДО не подключен.

<info>


Работа по ЭДО доступна только организациям-резидентам РФ и ИП, которые работают в [регионе](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) Москва.

</info>

</tabpanel>
</tabs>

## Различия для физических и юридических лиц {params[number=1.6;position=prefix;anchor=billing-physical-corporate-differences]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"></th>
<th class="tableblock halign-left valign-top">Физические лица</th>
<th class="tableblock halign-left valign-top">Юридические лица и ИП</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Схема оплаты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Предоплата</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Предоплата или постоплата</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип договора</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Договоры публичной оферты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Договоры публичной оферты или индивидуальный договор</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Рекомендованный<br>способ оплаты</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Карта, привязанная к проекту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Банковский перевод</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Дорегистрация</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Опциональна</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Подключение к ЭДО</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Опционально</p></td>
</tr>
</tbody>
</table>

Значок ![](../../../../assets/no.svg "inline") означает, что опция недоступна или не релевантна.
