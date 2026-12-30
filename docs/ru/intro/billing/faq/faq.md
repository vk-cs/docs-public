# Вопросы и ответы {params[number=1;position=prefix;anchor=billing-faq]}

## Оплата, возврат, бонусы {params[number=1.1;position=prefix;anchor=billing-faq-payment-refunds-bonuses]}

<details>
<summary>Изменится ли стоимость услуг в 2026 году?</summary>


12 января 2026 года начнет действовать новый прайс-лист. Подробности об изменениях будут в рассылке и [блоге VK Cloud](https://cloud.vk.ru/blog/).
</details>

<details>
<summary>Как получить бонусы за регистрацию в личном кабинете?</summary>


[Бонусы](../concepts/balance#billing-balance-bonuses) начисляются при регистрации новой учетной записи. Начисление бонусов происходит после прохождения всех этапов [регистрации](../../../intro/onboarding/account#onboarding-account).

Бонусы не начисляются при создании новых проектов существующими пользователями и при входе нового пользователя в проект по приглашению.

<warn>


В некоторых случаях ранее начисленные бонусы могут быть аннулированы или в их начислении может быть отказано. Подробнее в [пункте 8.3 Условий использования VK Cloud](/ru/start/legal/offer/offer-agreement).

</warn>
</details>

<details>
<summary>Почему приветственные бонусы для новых пользователей не начислились?</summary>


<tabs>
<tablist>
<tab>Физические лица</tab>
<tab>Юридические лица</tab>
</tablist>
<tabpanel>



Бонусы для новых пользователей начисляются при соблюдении [условий](https://cloud.vk.ru/bonus/) акции. Если бонус не был начислен автоматически, [обратитесь в техническую поддержку](/ru/contacts)

</tabpanel>
<tabpanel>



Приветственные бонусы для юридических лиц начисляются после регистрации аккаунта и привязки корпоративной карты или первого пополнения счета. Если условия выполнены, но бонусы не начислены, [обратитесь в техническую поддержку](/ru/contacts).

</tabpanel>
</tabs>
</details>

<details>
<summary>Как распределяются бонусы и как можно ими распоряжаться?</summary>


Бонусы начисляются на бонусный счет проекта VK Cloud. Тип бонусов соответствует тем сервисам и объектам VK Cloud, на оплату которых можно потратить эти бонусы.

Подробнее — в разделе [Бонусы](../concepts/balance#billing-balance-bonuses).
</details>

<details>
<summary>Что делать, если я не получил бонусы за миграцию в VK Cloud, тестирование ее производительности или участие в других акциях?</summary>


Если вы не получили [бонусы](../concepts/balance#billing-balance-bonuses), обратитесь к вашему персональному менеджеру VK Cloud или создайте запрос через [форму обратной связи](https://cloud.vk.ru/form/).
</details>

<details>
<summary>Почему не списались бонусы, почему они могли закончиться?</summary>


[Бонусы](../concepts/balance#billing-balance-bonuses) тратятся на использование сервисов и ресурсов в облаке. Бонусы бывают разных типов, каждый тип бонусов можно тратить только на соответствующие ему сервисы VK Cloud. Один бонус равен одному рублю.

Бонусы выдаются на 60 дней, после этого они сгорают. Детализацию по расходам можно посмотреть на странице **Баланс** в личном кабинете.

<warn>


Вывести бонусы из проекта нельзя.

</warn>
</details>

<details>
<summary>Почему не получается использовать бонусы для создания новых ресурсов?</summary>


Если [баланс лицевого счета](../concepts/balance#billing-balance-expenditure) проекта отрицательный, создание новых ресурсов приостанавливается — даже при наличии бонусных средств.

Чтобы возобновить работу, пополните лицевой счет.
</details>

<details>
<summary>Списываются ли деньги после окончания тестового периода?</summary>


После окончания тестового периода или сгорания бонусов для оплаты ресурсов расходуются деньги, внесенные на баланс лицевого счета. Если баланс лицевого счета нулевой, проект [замораживается](../../../tools-for-using-services/account/concepts/projects#projects-auto-freeze).
</details>

<details>
<summary>Как происходит списание средств?</summary>


VK Cloud ежеминутно фиксирует потребление ресурсов в облаке, средства за использование ресурсов списываются с баланса лицевого счета также поминутно. Списание за лицензии происходит 1 раз в сутки.
</details>

<details>
<summary>В проекте вообще не отображается баланс. Как его включить?</summary>


[Баланс](../concepts/balance#billing-balance) отображается, если выполнены два условия:

- Ваша [роль](../../../access/iam/concepts/roles-reference#iam-roles-reference) в проекте — владелец, суперадминистратор или администратор биллинга.
- Завершена [процедура регистрации](../../../intro/onboarding/account#onboarding-account) в VK Cloud: привязаны телефон, почта и карта для оплаты.
</details>

<details>
<summary>Чем грозит отрицательный баланс?</summary>


Баланс лицевого счета в личном кабинете может уходить в отрицательное значение. Если вы работаете с VK Cloud по [предоплате](../concepts/physical-corporate#billing-physical-corporate-prepay)), работа сервисов и ресурсов в этом случае будет приостановлена.

Пени на отрицательный остаток не начисляются, но для продолжения работы необходимо [пополнить лицевой счет](../instructions/payment#billing-payment-balance-charge).

<warn>


Разблокировка услуг занимает до 15 минут с момента зачисления средств.

</warn>
</details>

<details>
<summary>На какую сумму пополнить счет для возобновления работы?</summary>


Работа проекта возобновится автоматически при положительном балансе лицевого счета.

Рекомендуется класть на счет сумму, равную суточному списанию, или включить [автопополнение](../instructions/add-card#billing-add-card-refill).
</details>

<details>
<summary>Я оплатил счет, сервисы в проекте активны. Почему я не вижу свой баланс?</summary>


Вероятно, вы юридическое лицо и работаете с VK Cloud по постоплате. В этом случае баланс лицевого счета вашего проекта в личном кабинете не отображается.

Если вы не знаете вашу схему оплаты, уточните ее в отделе документооборота VK Cloud:

1. Напишите на почту [docs_vktech@vk.company](mailto:docs_vktech@vk.company).
1. Укажите полное название и реквизиты организации.
</details>

<details>
<summary>Что делать, если случайно зачислил деньги на другой счет?</summary>


Обратитесь в [техническую поддержку](/ru/contacts). Перенос ошибочно зачисленных средств между лицевыми счетами производится на основании вашего запроса. Обработка таких запросов может занимать несколько рабочих дней.
</details>

<details>
<summary>Как оплатить работу услуги от юридического лица, получить счет и закрывающие документы?</summary>


Если вы работаете с VK Cloud по предоплате, [сформируйте счет](../instructions/bill-generation#billing-bill-generation) и оплатите его в личном кабинете.

Если вы работаете с VK Cloud по постоплате, [закрывающие документы](../concepts/report#billing-report-legal-entities) за отчетный период направляются через систему электронного документооборота (ЭДО) в течение пяти рабочих дней месяца, следующего за отчетным. Вы также можете [скачать](/ru/intro/billing/instructions/closing-docs#billing-closing-docs) закрывающие документы в личном кабинете VK Cloud.

Если вы не получили закрывающие документы, обратитесь в отдел документооборота VK Cloud:

1. Напишите на почту [docs_vktech@vk.company](mailto:docs_vktech@vk.company).
1. Укажите:

   - полное название организации;
   - реквизиты организации.
</details>

<details>
<summary>Как подключить схему постоплаты?</summary>


Постоплата доступна:

- только юридическим лицам;
- только в рамках индивидуального договора c VK Cloud.

Чтобы подключить схему постоплаты, [заключите индивидуальный договор](../instructions/corporate#billing-corporate) и пройдите дорегистрацию ЮЛ в личном кабинете VK Cloud.
</details>

<details>
<summary>Как долго зачисляются средства при оплате банковским переводом?</summary>


До 3 банковских дней.
</details>

<details>
<summary>Зачем мне привязывать карту, если я являюсь юридическим лицом и плачу по реквизитам?</summary>


Карта может понадобиться, если вы работаете по предоплате, и вам необходимо экстренно пополнить баланс лицевого счета, например, чтобы избежать [заморозки](../../../tools-for-using-services/account/concepts/projects#projects-auto-freeze) проекта.

<warn>


Списания по платежам с банковских карт не включаются в [закрывающие документы для юридических лиц](../concepts/report#billing-report-documents-composition): УПД, акт сверки взаиморасчетов.

</warn>
</details>

<details>
<summary>Возникла ошибка при привязке карты. Что делать?</summary>


1. Убедитесь, что на карте достаточно средств. При привязке карты с нее списывается тестовая сумма, которая затем зачисляется на баланс проекта.
1. Проверьте, что банк не блокирует интернет-платежи и поддерживает 3D Secure.
1. Попробуйте использовать карту другого банка. Виртуальные карты некоторых платежных систем могут не поддерживаться.
</details>

<details>
<summary>Когда и как я получу отчетные документы после оплаты?</summary>


<tabs>
<tablist>
<tab>Физические лица</tab>
<tab>Юридические лица</tab>
</tablist>
<tabpanel>



Сразу после зачисления средств чек отправляется на электронную почту владельца проекта.

</tabpanel>
<tabpanel>



В составе пакета [отчетных документов](../concepts/report#billing-report) за соответствующий отчетный период (месяц).

При работе через систему электронного документооборота (ЭДО) документы доступны сразу же. Если организация ведет с VK Cloud бумажный документооборот, добавляется срок доставки оригиналов документов.

Если вы не получили оригиналы документов или вам нужны отсканированные копии, напишите в отдел документооборота VK Cloud на почту [docs_vktech@vk.company](mailto:docs_vktech@vk.company).

</tabpanel>
</tabs>
</details>

<details>
<summary>Я пополнил баланс, но платеж не зачислен. Что делать?</summary>


Сроки зачисления средств зависят от [способа оплаты](../concepts/payment-methods#billing-payment-methods):

- Оплата при помощи банковского перевода — платеж может идти до трех банковских дней с момента перечисления средств банком.
- Оплата остальными способами — платеж зачисляется в течение 5–10 минут после подтверждения платежа.

Если платеж не поступил в срок, напишите в отдел документооборота VK Cloud на почту [docs_vktech@vk.company](mailto:docs_vktech@vk.company). Для розыска платежа потребуются следующие данные:

- [идентификатор (PID)](../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view) проекта;
- [регион](../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) проекта;
- квитанция об оплате.
</details>

<details>
<summary>Как сделать возврат платежа?</summary>


Обратитесь в [техническую поддержку](/ru/contacts). Подробнее об условиях возврата и о требованиях к заявке в разделе [Возврат денежных средств](../instructions/refund#billing-refund).


Можно вернуть только те средства, которые вы сами зачислили ранее на лицевой счет. [Бонусы](../concepts/balance#billing-balance-bonuses) вернуть нельзя.

Для физических лиц средства будут возвращены на счет, с которого производилась оплата.
</details>

<details>
<summary>Почему с банковской карты списались денежные средства, когда услуги не заказывались?</summary>


Проверьте детализацию расходов в личном кабинете на [странице баланса](https://msk.cloud.vk.ru/app/services/billing) проекта.

Если причина списания останется неясной, [обратитесь в техническую поддержку](/ru/contacts). Мы проанализируем списания, поможем сделать возврат платежа и отвязать банковскую карту при необходимости.


В обращении укажите:

- дату и сумму списания;
- [идентификатор (PID) проекта](../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view);
- последние 4 цифры номера привязанной карты.
</details>

<details>
<summary>Как отключить подписки VK Cloud?</summary>


Обратитесь в [техническую поддержку](/ru/contacts). Мы проанализируем активные услуги, поможем их отключить и сделать возврат платежа при необходимости.


В обращении укажите:

- [идентификатор (PID) проекта](../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view);
- если списания за подписки уже происходят — дату и сумму последнего из них.
</details>

<details>
<summary>Как настроить мониторинг баланса?</summary>


Публичный API для получения баланса не предоставляется.

Для контроля расходов:

1. [Установите](../instructions/payment#billing-payment-expense-notifications) уведомления о достижении лимита расходов.
1. [Анализируйте](../instructions/detail#billing-detail) детализированный отчет о потреблении.
</details>

<details>
<summary>Доступна только оплата банковской картой, как сформировать счет на оплату?</summary>


Убедитесь, что в настройках вашего проекта указан тип плательщика «Юридическое лицо» и заполнены все реквизиты.
</details>

<details>
<summary>Почему перестали работать все сервисы?</summary>


Наиболее частая причина остановки сервисов — отрицательный баланс проекта. Проверьте баланс в шапке страницы личного кабинета.

Если вы представляете благотворительную организацию, как можно скорее [обратитесь в техническую поддержку](/ru/contacts).
</details>

<details>
<summary>Почему сервисы не возобновили работу после пополнения баланса?</summary>


После пополнения баланса статус проекта меняется с задержкой. Если ВМ не запустилась, перезапустите ее вручную.
</details>

<details>
<summary>Есть ли возможность купить облачное хранилище при оплате от юрлица?</summary>


Да, все услуги VK Cloud, включая объектное хранилище, доступны для оплаты юридическими лицами. Вы можете [пополнять баланс](../instructions/payment#billing-payment) по счету.
</details>

<details>
<summary>Как проанализировать затраты?</summary>


[Скачайте](../instructions/detail#includes-detail-report-download) гранулярный отчет. Он показывает сумму расходов по каждому параметру с группировкой по дням.
</details>

## Заморозка проекта {params[number=1.2;position=prefix;anchor=billing-faq-freeze]}

<details>
<summary>Баланс стал отрицательным, как восстановить работу сервисов?</summary>


При работе по предоплате при отрицательном балансе лицевого счета проект автоматически [замораживается](../../../tools-for-using-services/account/concepts/projects#projects-auto-freeze). Его объекты помещаются в очередь на удаление на период:

- 3 дня, если вы ни разу не пополняли лицевой счет проекта.
- 30 дней, если вы хотя бы раз пополнили лицевой счет проекта.

   <err>

   

   Как только срок хранения в очереди истечет, все ресурсы проекта будут безвозвратно удалены.

   

   </err>

Чтобы восстановить работу сервисов:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Пополните](../instructions/payment#billing-payment-balance-charge) лицевой счет проекта [удобным способом](../concepts/payment-methods#billing-payment-methods). Чтобы средства быстрее поступили на баланс лицевого счета, используйте физические банковские карты. С них средства зачисляются сразу, а при оплате банковским переводом процесс может занять до 3 рабочих дней.
1. Дождитесь активации сервисов в проекте. Она может занять до 15 минут с момента зачисления средств.
1. Вручную активируйте ресурсы проекта:

   - [виртуальные машины](../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart);
   - [контейнеры Kubernetes](../../../kubernetes/k8s/instructions/manage-cluster#k8s-manage-cluster-start);
   - [резервное копирование ВМ](../../../storage/backups/instructions/manage-backup-plan#backup-plan-activate-stop-delete);
   - другие ресурсы.

<info>


Чтобы узнать время нахождения ресурсов в очереди на удаление, обратитесь в [техническую поддержку](/ru/contacts) и укажите:


- [идентификатор (PID)](../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view);
- [регион](../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) проекта.

</info>
</details>

<details>
<summary>Я пополнил баланс, чтобы разблокировать сервисы. Сколько ждать?</summary>


Разблокировка может занимать до 15 минут с момента зачисления средств.

После разблокировки вручную запустите объекты, которые были остановлены, например, виртуальные машины.
</details>

<details>
<summary>Я могу взять обещанный платеж, чтобы избежать заморозки?</summary>


Обещанный платеж не поддерживается.
</details>

<details>
<summary>Не успеваю оплатить сервисы переводом. Как избежать заморозки?</summary>


Оплатите сервисы банковской картой, платежи с карт проходят быстрее.

<warn>


Списания по платежам с банковских карт не включаются в [закрывающие документы для юридических лиц](../concepts/report#billing-report-documents-composition): УПД, акт сверки взаиморасчетов.

</warn>
</details>

<details>
<summary>Я пополнил баланс, но платеж не прошел. Как избежать заморозки?</summary>


1. Обратитесь в [техническую поддержку](/ru/contacts).
1. Укажите:

   - [идентификатор (PID)](../../../tools-for-using-services/account/instructions/project-settings/manage#project-pid-view) проекта;
   - [регион](../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) проекта;
   - подтверждение платежа.
</details>

## Работа с юридическими лицами {params[number=1.3;position=prefix;anchor=billing-faq-legal-entities]}

<details>
<summary>Мы компания не из РФ, как начать работать с VK Cloud?</summary>


При помощи VK Cloud вы можете работать с инфраструктурой сервисов, которая физически развернута:

- На территории России — [зарегистрируйте](../../../intro/onboarding/account#onboarding-account) учетную запись в [регионе](../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) Москва по адресу https://cloud.vk.ru.
- На территории Казахстана — [зарегистрируйте](../../../intro/onboarding/account#onboarding-account) учетную запись в [регионе](../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) Казахстан по адресу https://v1cloud.kz или https://kz.cloud.v1.kz/.

В каждом регионе для нерезидентов РФ есть свои особенности работы:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Особенности</th>
<th class="tableblock halign-left valign-top"> Москва</th>
<th class="tableblock halign-left valign-top"> Казахстан</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Договорные отношения</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Организации-нерезиденты РФ могут работать с VK Cloud как юридические лица и получать [отчетные документы](../concepts/report#billing-report) только в рамках индивидуального договора</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Юридические лица-резиденты Казахстана могут работать как по договору публичной оферты, так и по индивидуальному договору</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Номер телефона</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Чтобы привязать к учетной записи иностранный номер телефона, обратитесь в [техническую поддержку](/ru/contacts)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Оплата сервисов</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Валюта платежей и другие условия оплаты обсуждаются при оформлении договора</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> В регионе Казахстан можно оплачивать сервисы:
  - только в тенге;
  - при оплате картой принимаются только карты, выпущенные банками Азербайджана, Армении, Беларуси, Грузии, Казахстана, Кыргызстана, Латвии, Литвы, Таджикистана, Узбекистана или Эстонии</p></td>
</tr>
</tbody>
</table>
</details>

<details>
<summary>Мы компания из РФ, как оплатить сервисы?</summary>


<tabs>
<tablist>
<tab>Работа по предоплате</tab>
<tab>Работа по постоплате</tab>
</tablist>
<tabpanel>



1. Пройдите [дорегистрацию](../../../intro/billing/instructions/corporate#billing-corporate-registration-complete) юридического лица, если это еще не сделано.
1. [Сформируйте счет](../instructions/bill-generation#billing-bill-generation) на нужную сумму в личном кабинете.
1. Оплатите счет при помощи банковского перевода.

</tabpanel>
<tabpanel>



1. Получите счет на оплату одним из способов:

   - [Cкачайте](/ru/intro/billing/instructions/closing-docs#billing-closing-docs) счет на оплату в личном кабинете VK Cloud.
   - Дождитесь счета от VK Cloud. Счет приходит в составе пакета [отчетных документов](../concepts/report#billing-report) за соответствующий отчетный период (месяц).
   
1. Оплатите счет при помощи банковского перевода.

</tabpanel>
</tabs>
</details>

<details>
<summary>Как заключить индивидуальный договор с VK Cloud?</summary>


1. Напишите в отдел по работе с клиентами VK Cloud на почту [sales-team@mcs.mail.ru](mailto:sales-team@mcs.mail.ru).
1. Укажите:

   - полное название и реквизиты организации;
   - ФИО и номер телефона контактного лица.

С вами свяжется менеджер для уточнения желаемых условий договора.
</details>

<details>
<summary>Как узнать реквизиты VK Cloud?</summary>


<tabs>
<tablist>
<tab>Москва</tab>
<tab>Казахстан</tab>
</tablist>
<tabpanel>



Если ваш проект в [регионе](../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) Москва и вы работаете с ООО «ВК», его основные реквизиты доступны по адресу https://cloud.vk.ru/contacts.

Если вы работаете с VK Cloud по предоплате, можно [сформировать счет](../instructions/bill-generation#billing-bill-generation) в личном кабинете и посмотреть содержимое поля **Поставщик**.

</tabpanel>
<tabpanel>



Если ваш проект в [регионе](../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) Казахстан и вы работаете с TOO «QazCloud», его реквизиты доступны по адресу https://vkcloud.kz/contacts/.

</tabpanel>
</tabs>
</details>

<details>
<summary>Как узнать условия моего договора с VK Cloud?</summary>


Уточните этот вопрос в отделе документооборота VK Cloud:

1. Напишите на почту [docs_vktech@vk.company](mailto:docs_vktech@vk.company).
1. Укажите:

   - полное название;
   - реквизиты организации.
</details>

<details>
<summary>Как получить отчетные документы для бухгалтерии?</summary>


1. Напишите в отдел документооборота VK Cloud на почту [docs_vktech@vk.company](mailto:docs_vktech@vk.company).
1. Укажите:

   - полное название и реквизиты организации;
   - состав [отчетных документов](../concepts/report#billing-report), которые вам требуются;
   - способ получения документов: через [систему электронного документооборота (ЭДО)](../concepts/report#billing-report-edm) или [в бумажном виде на почтовый адрес](../concepts/report#billing-report-originals-delivering).

   <info>

   
   Работа по ЭДО доступна только организациям, зарегистрированным в РФ.
   

   </info>

Отчетные документы будут приходить раз в отчетный период (месяц).

VK Cloud может дублировать отчетные документы в виде скан-копий в формате PDF на электронную почту. Если вы хотите получать скан-копии, напишите об этом в запросе и укажите электронный адрес получателя.
</details>

<details>
<summary>Как перейти на электронный документооборот (ЭДО)?</summary>



VK Cloud работает в системе ЭДО [Контур.Диадок](https://www.diadoc.ru/).

Если ваша организация работает с другим оператором ЭДО из [реестра ФНС РФ](https://www.nalog.gov.ru/rn77/oedo/search_edo/), настройте роуминг для обмена документами с ООО «ВК», используя его идентификатор участника ЭДО — `2BM-7743001840-2012052807514600749280000000000`.

Вы можете настроить ЭДО с VK Cloud самостоятельно или отправить заявку на настройку в отдел документооборота VK Cloud ([docs_vktech@vk.company](mailto:docs_vktech@vk.company)). В заявке укажите:

- полное название организации и ее реквизиты;
- состав [отчетных документов](../../../intro/billing/concepts/report#billing-report-documents-composition), которые вам требуются;
- формат ведения документооборота: ЭДО;
- ФИО и телефон контактного лица.

<info>


Работа по ЭДО доступна только для проектов в [регионе](../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) Москва и только организациям и ИП, зарегистрированным в РФ.

</info>
</details>

<details>
<summary>Как получить акт сверки за нужный период?</summary>


1. Напишите в отдел документооборота VK Cloud на почту [docs_vktech@vk.company](mailto:docs_vktech@vk.company).
1. Укажите:

   - полное название и реквизиты организации;
   - период, за который необходим акт.
</details>

<details>
<summary>Выгрузил счет, в нем нет моих реквизитов. Как их добавить?</summary>


Чтобы в счетах, которые вы [формируете в личном кабинете](../instructions/bill-generation#billing-bill-generation), появились данные вашей организации в поле **Плательщик**, пройдите [дорегистрацию](../instructions/corporate#billing-corporate-registration-complete) юридического лица.

Дорегистрация доступна только в [регионе](../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) Москва и только компаниям-резидентам РФ.
</details>

<details>
<summary>Как переоформить проект на другое юридическое лицо?</summary>


<info>


Изменить почту владельца проекта можно только через [смену владельца](../../../tools-for-using-services/account/instructions/project-settings/manage#project-owner-edit).

</info>

Чтобы перерегистрировать проект на другую организацию:

1. Напишите в отдел документооборота VK Cloud на почту [docs_vktech@vk.company](mailto:docs_vktech@vk.company).
1. Укажите:

   - полное название и реквизиты организации, на которую был зарегистрирован проект;
   - полное название и реквизиты организации, на которую проект нужно переоформить.

1. Для юридических лиц-резидентов РФ в регионе Москва: [укажите](../instructions/corporate#billing-corporate-registration-complete) новые реквизиты в личном кабинете.
</details>

<details>
<summary>Как получить сканы ваших учредительных документов?</summary>


1. Напишите в отдел документооборота VK Cloud на почту [docs_vktech@vk.company](mailto:docs_vktech@vk.company).
1. Укажите список документов, копии которых вам требуются.
</details>

<details>
<summary>Как получить сканы наших отчетных документов?</summary>


1. Напишите в отдел документооборота VK Cloud на почту [docs_vktech@vk.company](mailto:docs_vktech@vk.company).
1. Укажите:

   - полное название и реквизиты организации;
   - список документов, копии которых вам требуются;
   - электронную почту, на которую выслать копии.

Копии предоставляются в формате PDF.

Если вы хотите получать копии каждый отчетный период, укажите это в запросе.
</details>
