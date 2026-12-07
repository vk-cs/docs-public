# {heading(Ключи доступа к бакету)[id=s3-instructions-bucket-keys]}

Чтобы предоставить кому-либо доступ к объектам в бакете, добавьте в него {linkto(../../../concepts/access/account-and-keys#s3-concepts-account-and-keys-bucket-access-keys)[text=ключи доступа]}. Ключи, привязанные к бакету, предоставляют доступ ко всему бакету или к объектам в нем, которые имеют общий {linkto(../../../concepts/about#s3-concepts-about-object-key)[text=префикс]}.

## {heading(Добавление ключей доступа)[id=s3-instructions-bucket-keys-add]}

{tabs}

{tab(Личный кабинет{ifdef(s3,s3-pdf)} IAM Only{/ifdef})}

{ifdef(public)}

1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет {var(cloud)}.

{/ifdef}

{ifdef(s3,s3-pdf)}

1. {linkto(../../iamo/iamo-auth#s3-instructions-iamo-auth)[text=Войдите]} в личный кабинет IAM Only.

{/ifdef}

1. {linkto(../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select)[text=Выберите проект]}, в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите на имя нужного бакета.
1. Перейдите на вкладку **Ключи** и нажмите кнопку **Добавить ключ**.
1. Введите имя ключа. Требования к имени:

   - содержит от 4 до 74 символов;
   - начинается и заканчивается буквой или цифрой;
   - состоит только из строчных латинских букв, цифр и символов: `.`, `-`, `_`;
   - уникально в рамках всей {ifdef(public)}платформы {var(cloud)}{/ifdef}{ifdef(s3,s3-pdf)}инсталляции {var(s3)}{/ifdef} во всех регионах.

1. Включите опцию **Ограничить доступ**, если нужно предоставить доступ только к некоторым объектам бакета. Если опция выключена, созданный ключ предоставит доступ ко всем объектам бакета.
1. Введите префикс объектов — доступ будет предоставлен только к тем объектам, имя которых содержит указанный префикс. Если вы указали префикс, которого еще нет в бакете, будет добавлена пустая директория с именем префикса.
1. Нажмите кнопку **Создать**.
1. Откроется окно, которое содержит идентификатор ключа (**Access Key ID**) и секретный ключ (**Secret Key**). Скопируйте значение поля **Secret Key** и сохраните его на своем устройстве.

{note:warn}
После закрытия окна восстановить секретный ключ будет невозможно. Если ключ утерян, создайте новый.
{/note}

{/tab}

{tab(API)}

Воспользуйтесь методом `CreatePrefixKey` {linkto(../../../api/pak#api-spec-s3-pak-create)[text=REST API сервиса]}.

{/tab}

{/tabs}

## {heading(Просмотр ключей доступа)[id=s3-instructions-bucket-keys-view]}

{tabs}

{tab(Личный кабинет{ifdef(s3,s3-pdf)} IAM Only{/ifdef})}

{ifdef(public)}

1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет {var(cloud)}.

{/ifdef}

{ifdef(s3,s3-pdf)}

1. {linkto(../../iamo/iamo-auth#s3-instructions-iamo-auth)[text=Войдите]} в личный кабинет IAM Only.

{/ifdef}

1. Выберите проект, в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите на имя нужного бакета и перейдите на вкладку **Ключи**.

На вкладке **Ключи** отображается список ключей доступа, добавленных в бакет.

{/tab}

{tab(API)}

Воспользуйтесь методом `ListPrefixKeys` {linkto(../../../api/pak#api-spec-s3-pak-list)[text=REST API сервиса]}.

{/tab}

{/tabs}

## {heading(Удаление ключей доступа)[id=s3-instructions-bucket-keys-delete]}

{tabs}

{tab(Личный кабинет{ifdef(s3,s3-pdf)} IAM Only{/ifdef})}

Это групповая операция: при необходимости можно удалить сразу несколько ключей, выбрав их с помощью флажков.

{ifdef(public)}

1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет {var(cloud)}.

{/ifdef}

{ifdef(s3,s3-pdf)}

1. {linkto(../../iamo/iamo-auth#s3-instructions-iamo-auth)[text=Войдите]} в личный кабинет IAM Only.

{/ifdef}

1. {linkto(../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select)[text=Выберите проект]}, в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите на имя нужного бакета и перейдите на вкладку **Ключи**.
1. Удалите ключ одним из способов:

   - Нажмите на значок ![trash-icon](../../../assets/trash-icon.svg "inline") напротив ключа, который нужно удалить.
   - Выберите ключ с помощью флажка, затем нажмите кнопку ![trash-icon](../../../assets/trash-icon.svg "inline") **Удалить**.

1. Подтвердите удаление.

{/tab}

{tab(API)}

Воспользуйтесь методом `DeletePrefixKey` {linkto(../../../api/pak#api-spec-s3-pak-delete)[text=REST API сервиса]}.

{/tab}

{/tabs}
