# {heading(Управление проектом)[id=tools-account-project-manage]}

{ifdef(public,private,private-pg,private-pdf,private-pg-pdf)}
## {heading(Выбор проекта)[id=tools-account-project-select]}

1. {ifndef(public)}{linkto(../../lk-entry#tools-account-lk-entry)[text=Перейдите]}{/ifndef} {ifndef(private,private-pg,private-pdf,private-pg-pdf)}[Перейдите](https://msk.cloud.vk.ru/app/){/ifndef} в личный кабинет {var(cloud)}.
1. В шапке личного кабинета нажмите на имя {linkto(../../../concepts/projects#tools-account-concepts-projects)[text=проекта]}.

   Откроется список проектов, в которых вы являетесь участником.

1. Выберите проект. Если в {var(cloud)} больше пяти проектов, воспользуйтесь:

   * поиском по идентификатору или названию проекта;
   * фильтром по ролям пользователя.
{/ifdef}

## {heading(Получение идентификатора проекта)[id=project-pid-view]}

{include(../../../../../_includes/_project_pid_common.md)}

Чтобы получить идентификатор проекта:

{ifdef(public)}
{tabs}

{tab(Личный кабинет)}
{/ifdef}

{include(../../../../../_includes/_project_pid_tab_lk.md)}

{ifdef(public)}
{/tab}

{tab({var(cloud)} Аккаунт)}

{include(../../../../../_includes/_project_pid_tab_account.md)}

{/tab}

{/tabs}
{/ifdef}

## {heading(Изменение имени проекта)[id=project-name-edit]}

Имя проекта можно изменить на любом этапе жизни проекта.

{ifdef(public)}
{tabs}

{tab(Личный кабинет)}
{/ifdef}

{include(../../../../../_includes/_project_rename_tab_lk.md)}

{ifdef(public)}
{/tab}

{tab({var(cloud)} Аккаунт)}

{include(../../../../../_includes/_project_rename_tab_account.md)}

{/tab}

{/tabs}
{/ifdef}

{include(../../../../../_includes/_project_rename_common.md)}

{ifdef(public)}
## {heading(Смена владельца проекта)[id=project-owner-edit]}

У проекта может быть только один владелец. После назначения владельцем другого пользователя вы поменяетесь с ним {linkto(../../../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions)[text=ролями]}.

Перед сменой владельца убедитесь, что новый владелец {linkto(../../../../../access/iam/instructions/access-manage#iam-access-manage)[text=добавлен в список участников проекта]} и принял приглашение: в списке у него должен отображаться статус активации **Да**.

При необходимости отвяжите от проекта карту оплаты, обратившись в [техническую поддержку](/ru/contacts).

{note:info}
Смена владельца возможна при любом состоянии баланса проекта.
{/note}

Чтобы сменить владельца проекта:

{tabs}

{tab(Личный кабинет)}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет {var(cloud)}.

1. Обратитесь в [техническую поддержку](/ru/contacts) от имени текущего владельца проекта и укажите:

   - {linkto(#project-pid-view)[text=идентификатор]} проекта (PID);
   - почту нового владельца.

1. Убедитесь, что владелец проекта изменился. Для этого {linkto(../../../../../access/iam/instructions/access-manage#iam-access-manage-view-user)[text=откройте]} список участников проекта и проверьте, что роль **Владелец проекта** назначена новому владельцу. Если у нового владельца роль суперадминистратора, администратора проекта или администратора пользователей (IAM), он сможет проверить свою и вашу роли по тому же принципу.

{/tab}

{/tabs}

Новому владельцу может потребоваться {linkto(../../../../../intro/billing/instructions/add-card#billing-add-card-bind)[text=привязать карту оплаты]}, если у проекта нет привязанной карты, и {linkto(../../../../../intro/onboarding/account/create-account#onboarding-create-account-confirm-phone)[text=подтвердить номер телефона]}.

{/ifdef}

## {heading(Консервация проекта)[id=project-freeze]}

Если вы хотите приостановить работу в проекте, законсервируйте проект, чтобы прекратить списание средств.{ifdef(public)} Если проект уйдет в минус, он будет {linkto(../../../concepts/projects#projects-auto-freeze)[text=заморожен]} с последующим удалением объектов и данных.{/ifdef}

Чтобы законсервировать проект:

{ifdef(public)}
{tabs}

{tab(Личный кабинет)}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет {var(cloud)}.
{/ifdef}

1. Определите, какие данные из проекта вы хотите сохранить:

   1. Нажмите на имя пользователя в шапке страницы личного кабинета, выберите пункт **Баланс и платежи**.
   1. Раскройте содержимое каждого сервиса, чтобы увидеть объекты, в которых хранятся данные, и их стоимость.

1. Остановите все виртуальные машины, данные с которых вы хотите сохранить.
1. Перенесите или скопируйте все необходимые данные.

   Например, {linkto(../../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-create)[text=создайте]} и {linkto(../../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-export)[text=экспортируйте]} образы дисков виртуальных машин, остановленных на предыдущем шаге.

1. Удалите все объекты, которые тарифицируются или занимают дисковое пространство — Floating IP-адреса, диски, {ifdef(public)}бакеты, {/ifdef}балансировщики нагрузки и другие.

   Полный список таких объектов — также на странице **Баланс и платежи**.

   Так как загрузочные диски виртуальных машин нельзя удалить отдельно, {linkto(../../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-delete)[text=удалите]} виртуальные машины.

   Объекты, которые не потребляют ресурсы — например, сети и подсети — можно оставить в проекте.

{ifdef(public)}
{/tab}
{/tabs} 
{/ifdef}

Вы сможете расконсервировать проект спустя любой период времени, загрузив в него сохраненные данные и восстановив инфраструктуру.

{ifdef(public)}
## {heading(Просмотр цен на услуги проекта)[id=project-prices-view]}

{include(/ru/_includes/_project_prices.md)[tags=prices]}

## {heading(Просмотр SDN проекта)[id=project-sdn-view]}

{tabs}

{tab(Личный кабинет)}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет {var(cloud)}.
1. Откройте настройки проекта одним из способов:

   - В шапке личного кабинета нажмите на имя проекта. Нажмите ![more-icon](../../../../../assets/more-icon.svg "inline") для нужного проекта и выберите пункт **Настройки проекта**.
   - В шапке личного кабинета нажмите на имя пользователя и выберите пункт **Настройки проекта**.

1. Перейдите на вкладку **Виртуальные сети**.

На вкладке отображаются SDN по умолчанию и дополнительная {linkto(../../../../../networks/vnet/concepts/sdn#vnet-sdn)[text=SDN]} проекта, если подключена. Если в проекте используется только SDN Neutron, обратитесь в [техническую поддержку](/ru/contacts), чтобы подключить SDN Sprut.

{/tab}

{/tabs}

{/ifdef}

## {heading(Удаление проекта)[id=project-delete]}

{ifdef(public)}
Удаление проекта возможно и при отрицательном балансе.

Чтобы удалить проект:

{tabs}

{tab(Личный кабинет)}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет {var(cloud)}.
1. Убедитесь, что вы перенесли из проекта все необходимые данные.
1. Обратитесь в [техническую поддержку](/ru/contacts) от имени владельца проекта и укажите:

   - {linkto(#project-pid-view)[text=идентификатор]} (PID);
   - {linkto(../../../concepts/regions#tools-account-concepts-regions)[text=регион]} удаляемого проекта.
1. (Для юридических лиц) Укажите, за какой период нужны {linkto(../../../../../intro/billing/concepts/report#billing-report-legal-entities)[text=отчетные документы]}.

    С вами свяжутся для подтверждения удаления.

{/tab}

{/tabs}

{/ifdef}

{ifndef(public)}
1. Убедитесь, что отсутствуют привязанные автоматические способы оплаты.
1. Проверьте, что все необходимые данные экспортированы из проекта.
1. Обратитесь к администратору {var(cloud)} от имени владельца проекта с просьбой удалить проект.
{/ifndef}

{note:err}
После подтверждения проект и его данные удаляются без возможности восстановления.
{/note}
