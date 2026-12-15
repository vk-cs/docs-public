# {heading(Классы хранения)[id=s3-instructions-change-storage-class]}

{var(s3)} поддерживает изменение {linkto(../../concepts/about#s3-concepts-about-storage-class)[text=классов хранения]} для сущностей:

- бакета,
- объекта,
- составной загрузки.

{ifdef(public)}

{note:err}
При изменении класса хранения происходит передача трафика, который [тарифицируется](../../tariffication).
{/note}

{/ifdef}

## {heading(Изменение класса хранения бакета)[id=s3-instructions-change-storage-class-bucket]}

{note:warn}
При изменении класса хранения бакета класс хранения уже входящих в него объектов остается прежним. Новый класс будет распространяться на новые добавляемые объекты.
{/note}

{tabs}

{tab(Личный кабинет{ifdef(s3,s3-pdf)} IAM Only{/ifdef})}

{ifdef(public)}

1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет {var(cloud)}.

{/ifdef}

{ifdef(s3,s3-pdf)}

1. {linkto(../iamo/iamo-auth#s3-instructions-iamo-auth)[text=Войдите]} в личный кабинет IAM Only.

{/ifdef}

1. {linkto(../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select)[text=Выберите проект]}, в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Перейдите в настройки бакета одним из способов:

   - Нажмите ![ ](../../assets/more-icon.svg "inline") для нужного бакета и выберите пункт **Настройки**.
   - Нажмите на имя нужного бакета, затем на странице бакета нажмите кнопку **Настройки бакета**.

1. Перейдите на вкладку **Класс хранения**.
1. Отметьте нужный класс и нажмите кнопку **Сохранить изменения**.
   
   Теперь новые объекты, которые вы будете добавлять в этот бакет, будут иметь соответствующий класс хранения. Класс хранения добавленных ранее объектов не изменится. 
   
   Класс хранения каждого объекта можно {linkto(../objects/manage-object#s3-instructions-manage-object-list)[text=просмотреть]} в столбце **Класс хранения** в списке объектов бакета.

{/tab}

{/tabs}

## {heading(Изменение класса хранения объекта)[id=s3-instructions-change-storage-class-object]}

{tabs}

{tab(AWS CLI)}

1. Установите и настройте {linkto(../../connect/s3-cli#s3-connect-cli)[text=AWS CLI]}, если он еще не установлен.
1. В консоли выполните команду:

   - для одного объекта в бакете:

     ```console
     aws s3 cp s3://<ИМЯ_БАКЕТА>/<КЛЮЧ_ОБЪЕКТА> s3://<ИМЯ_БАКЕТА>/ --storage-class <КЛАСС_ХРАНЕНИЯ> --endpoint-url <ENDPOINT_URL>
     ```

   - для всех объектов в бакете:

     ```console
     aws s3 cp s3://<ИМЯ_БАКЕТА>/ s3://<ИМЯ_БАКЕТА>/ --recursive --storage-class <КЛАСС_ХРАНЕНИЯ> --endpoint-url <ENDPOINT_URL>
     ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, в котором находится нужный объект или объекты.
   - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, включая путь до него.
   - `<КЛАСС_ХРАНЕНИЯ>` — класс хранения, который будет присвоен объектам.
     {ifdef(public)}
   - `<ENDPOINT_URL>` — адрес эндпоинта {var(s3)}. Должен соответствовать {linkto(../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=региону]} аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     {/ifdef}
     {ifdef(s3,s3-pdf)}
   - `<ENDPOINT_URL>` — адрес эндпоинта с доменным именем, которое используется в вашей инсталляции {var(s3)}. Формат имени может отличаться. Чтобы узнать точный формат ссылки, обратитесь к вашему администратору.
     {/ifdef}

{/tab}

{/tabs}

## {heading(Изменение класса хранения составной загрузки)[id=s3-instructions-change-storage-class-multipart-upload]}

Класс хранения задается на этапе инициализации или завершения составной загрузки (операции `InitiateMultipart` и `CompleteMultipart`). Если класс не указан, будет присвоен класс хранения бакета.

Чтобы изменить класс хранения объекта, помещенного в бакет с помощью составной загрузки:

{tabs}

{tab(AWS CLI)}

1. Установите и настройте {linkto(../../connect/s3-cli#s3-connect-cli)[text=AWS CLI]}, если он еще не установлен.
1. Дождитесь завершения составной загрузки.
1. В консоли выполните команду:

   - для одного объекта в бакете:

     ```console
     aws s3 cp s3://<ИМЯ_БАКЕТА>/<КЛЮЧ_ОБЪЕКТА> s3://<ИМЯ_БАКЕТА>/ --storage-class <КЛАСС_ХРАНЕНИЯ> --endpoint-url <ENDPOINT_URL>
     ```

   - для всех объектов в бакете:

     ```console
     aws s3 cp s3://<ИМЯ_БАКЕТА>/ s3://<ИМЯ_БАКЕТА>/ --recursive --storage-class <КЛАСС_ХРАНЕНИЯ> --endpoint-url <ENDPOINT_URL>
     ```

   Здесь:

   - `<ИМЯ_БАКЕТА>` — имя бакета, в котором находится нужный объект или объекты.
   - `<КЛЮЧ_ОБЪЕКТА>` — полное имя объекта, включая путь до него.
   - `<КЛАСС_ХРАНЕНИЯ>` — класс хранения, который будет присвоен объектам.
     {ifdef(public)}
   - `<ENDPOINT_URL>` — адрес эндпоинта {var(s3)}. Должен соответствовать {linkto(../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions)[text=региону]} аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     {/ifdef}
     {ifdef(s3,s3-pdf)}
   - `<ENDPOINT_URL>` — адрес эндпоинта с доменным именем, которое используется в вашей инсталляции {var(s3)}. Формат имени может отличаться. Чтобы узнать точный формат ссылки, обратитесь к вашему администратору.
     {/ifdef}

{/tab}

{/tabs}
