# Вопросы и ответы {params[number=1;position=prefix;anchor=ai-space-faq]}

<details>
<summary>Нужно ли заключать отдельные договоры с провайдерами моделей?</summary>


Нет. VK AI Space объединяет модели разных провайдеров в едином [каталоге](../instructions/models/search-and-view#ai-space-instructions-models-view). Доступ ко всем моделям и оплата идут через VK AI Space.
</details>

<details>
<summary>Почему сервис отклоняет запрос к модели?</summary>


По одной из этих причин:

- Недостаточно средств на лицевом счете при [предоплате](../concepts/billing#ai-space-concepts-balance-payment-scheme). [Пополните счет](../instructions/billing/balance#ai-space-instructions-billing-balance-topup). При постоплате баланс может уходить в минус, запросы при этом не блокируются.
- Исчерпан [лимит расходов](../concepts/billing#ai-space-concepts-balance-control) организации, проекта, пользователя или виртуального пользователя. [Проверьте свой лимит](../instructions/billing/limits#ai-space-instructions-billing-limits-own) в блоке **Мой лимит** или [лимиты организации](../instructions/billing/limits#ai-space-instructions-billing-limits) в настройках. [Увеличьте лимит](../instructions/billing/limits#ai-space-instructions-billing-limits) или дождитесь конца периода. Расход обнуляется по истечении суток, недели или месяца.
- Проект отключен. [Включить его](../instructions/organization/projects#ai-space-instructions-projects-on) могут владелец и администраторы организации.
- Отключен [виртуальный пользователь](../concepts/organization#ai-space-concepts-organization-users), ключом которого отправлен запрос. [Включите учетную запись](../instructions/users/service-accounts#ai-space-instructions-users-sa-enable), затем отдельно [включите его ключи](../instructions/access/sa-keys#ai-space-instructions-access-sa-keys-enable) — после включения пользователя ключи остаются отключенными.
- API-ключ отключен, удален, перевыпущен или истек. Проверьте личный ключ в [разделе](../instructions/access/personal-keys#ai-space-instructions-access-personal-keys-view) **Мои ключи** или ключ виртуального пользователя на вкладке **API-ключи AI Space** по столбцам **Статус** и **Истекает**. Личный ключ можно [включить](../instructions/access/personal-keys#ai-space-instructions-access-personal-keys-enable), [перевыпустить](../instructions/access/personal-keys#ai-space-instructions-access-personal-keys-reissue) или [создать заново](../instructions/access/personal-keys#ai-space-instructions-access-personal-keys-create). Для ключей виртуального пользователя — [включение](../instructions/access/sa-keys#ai-space-instructions-access-sa-keys-enable), [перевыпуск](../instructions/access/sa-keys#ai-space-instructions-access-sa-keys-reissue) и [создание](../instructions/access/sa-keys#ai-space-instructions-access-sa-keys-create). Если ключ перевыпустили, подставьте в приложении новое значение.
- Запрос отправлен личным ключом пользователя, которого исключили из организации. [Создайте свой личный ключ](../instructions/access/personal-keys#ai-space-instructions-access-personal-keys-create) или [ключ виртуального пользователя](../instructions/access/sa-keys#ai-space-instructions-access-sa-keys-create).
</details>

<details>
<summary>Почему приглашенный пользователь не может работать с моделями?</summary>


Приглашение добавляет пользователя только в организацию. Чтобы он мог работать с моделями, [добавьте его в проект](../instructions/users/project-users#ai-space-instructions-users-add-to-project). 

Пользователь также может [создать](../instructions/organization/projects#ai-space-instructions-projects-create) свой проект и стать его владельцем.
</details>

<details>
<summary>Почему администратор проекта не может пригласить нового пользователя?</summary>


Администратор проекта может добавить в проект только тех пользователей, кто уже состоит в организации. Чтобы пригласить в организацию сторонних пользователей, обратитесь к ее [владельцу или администратору](../concepts/roles#ai-space-concepts-roles-org).
</details>

<details>
<summary>Почему не получается исключить пользователя из организации?</summary>


Скорее всего, пользователь владеет проектами. Сначала [передайте права](../instructions/access/project-transfer#ai-space-instructions-access-project-transfer) на каждый его проект другому пользователю.

Также из организации нельзя исключить себя и владельца организации. Если у пользователя статус `Приглашён`, [отзовите приглашение](../instructions/users/org-users#ai-space-instructions-users-invite-revoke).
</details>

<details>
<summary>Можно ли удалить проект?</summary>


Нет, но проект можно [отключить](../instructions/organization/projects#ai-space-instructions-projects-off). Отключенный проект не принимает запросы. Позже его можно включить снова.
</details>

<details>
<summary>Почему после включения виртуального пользователя его ключи не работают?</summary>


При отключении виртуального пользователя отключаются и все его ключи. После повторного включения виртуального пользователя ключи остаются отключенными — [включите их отдельно](../instructions/access/sa-keys#ai-space-instructions-access-sa-keys-enable).
</details>

<details>
<summary>Почему я не вижу баланс организации?</summary>


Баланс и операции по лицевому счету видят только [владелец и администраторы организации](../concepts/roles#ai-space-concepts-roles-org). Роль владельца или администратора проекта доступа к балансу не дает.
</details>

<details>
<summary>Как пополнить лицевой счет? Можно ли оплатить картой?</summary>


[Пополнить](../instructions/billing/balance#ai-space-instructions-billing-balance-topup) лицевой счет можно только банковским переводом от юридического лица или ИП. Оплата картой не поддерживается.

Сумма пополнения указывается без учета НДС. Налог в размере 22 % начисляется дополнительно. Счет с НДС приходит на почту, указанную в параметре **Почта для счетов и актов** в [настройках организации](../instructions/organization/organization-manage#ai-space-instructions-organization-manage-settings). После оплаты на лицевой счет зачисляется сумма без НДС.
</details>

<details>
<summary>Почему счет оплачен, но баланс не изменился?</summary>


Проверьте статус пополнения на вкладке **Операции** в разделе [Баланс](../instructions/billing/balance#ai-space-instructions-billing-balance-operations). Статус `Ожидает` означает, что оплата еще не поступила.

Как только платеж будет зачислен, статус автоматически сменится на `Проведено`, а сумма без НДС будет зачислена на лицевой счет.
</details>

<details>
<summary>Что происходит при нулевом балансе? Можно ли уйти в минус?</summary>


Зависит от [схемы оплаты](../concepts/billing#ai-space-concepts-balance-payment-scheme):

- При предоплате в минус уйти нельзя. При нулевом балансе вкладка **Тестирование** недоступна, запросы через API отклоняются. Если для запроса не хватает средств, сервис тоже отклоняет запрос.
- При постоплате баланс может уходить в минус, и запросы продолжают выполняться.

При любой схеме оплаты сервис отклоняет запрос, если исчерпан [лимит расходов](../concepts/billing#ai-space-concepts-balance-control).
</details>

<details>
<summary>Оплачивается ли запрос, на который модель вернула ошибку?</summary>


Нет. Если потоковый ответ прерван, оплачивается только фактически полученная часть ответа.
</details>

<details>
<summary>Когда обнуляется лимит расходов?</summary>


В начале новых календарных суток, недели или месяца по московскому времени (UTC+3) — в зависимости от периода лимита. Например, лимит **24 часа** обнуляется в 00:00 по Москве. Лимит задается отдельно на каждый период.
</details>

<details>
<summary>Что будет, если поставить лимит ниже уже потраченной суммы?</summary>


Новые запросы к модели будут отклоняться, пока не закончится текущий лимитный период.
</details>

<details>
<summary>Почему сумма расходов по пользователям меньше итога организации?</summary>


Расход виртуальных пользователей не входит в статистику по пользователям. Он учитывается отдельно и доступен на вкладке **По виртуальным пользователям** в [статистике организации](../instructions/billing/statistics#ai-space-instructions-billing-statistics-view).
</details>
