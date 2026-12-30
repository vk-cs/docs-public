# Классы хранения {params[number=1;position=prefix;anchor=s3-instructions-change-storage-class]}

VK Object Storage поддерживает изменение [классов хранения](../../concepts/about#s3-concepts-about-storage-class) для сущностей:

- бакета,
- объекта,
- составной загрузки.


<err>


При изменении класса хранения происходит передача трафика, который [тарифицируется](../../tariffication).

</err>

## Изменение класса хранения бакета {params[number=1.1;position=prefix;anchor=s3-instructions-change-storage-class-bucket]}

<warn>


При изменении класса хранения бакета класс хранения уже входящих в него объектов остается прежним. Новый класс будет распространяться на новые добавляемые объекты.

</warn>

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>




1. [Перейдите](https://msk.cloud.vk.ru/app) в личный кабинет VK Cloud.


1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится нужный бакет.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Перейдите в настройки бакета одним из способов:

   - Нажмите ![ ](../../assets/more-icon.svg "inline") для нужного бакета и выберите пункт **Настройки**.
   - Нажмите на имя нужного бакета, затем на странице бакета нажмите кнопку **Настройки бакета**.

1. Перейдите на вкладку **Класс хранения**.
1. Отметьте нужный класс и нажмите кнопку **Сохранить изменения**.
   
   Теперь новые объекты, которые вы будете добавлять в этот бакет, будут иметь соответствующий класс хранения. Класс хранения добавленных ранее объектов не изменится. 
   
   Класс хранения каждого объекта можно [просмотреть](../objects/manage-object#s3-instructions-manage-object-list) в столбце **Класс хранения** в списке объектов бакета.

</tabpanel>
</tabs>

## Изменение класса хранения объекта {params[number=1.2;position=prefix;anchor=s3-instructions-change-storage-class-object]}

<tabs>
<tablist>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. Установите и настройте [AWS CLI](../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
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
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

</tabpanel>
</tabs>

## Изменение класса хранения составной загрузки {params[number=1.3;position=prefix;anchor=s3-instructions-change-storage-class-multipart-upload]}

Класс хранения задается на этапе инициализации или завершения составной загрузки (операции `InitiateMultipart` и `CompleteMultipart`). Если класс не указан, будет присвоен класс хранения бакета.

Чтобы изменить класс хранения объекта, помещенного в бакет с помощью составной загрузки:

<tabs>
<tablist>
<tab>AWS CLI</tab>
</tablist>
<tabpanel>



1. Установите и настройте [AWS CLI](../../connect/s3-cli#s3-connect-cli), если он еще не установлен.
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
   - `<ENDPOINT_URL>` — адрес эндпоинта VK Object Storage. Должен соответствовать [региону](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions) аккаунта:

     - `https://hb.vkcloud-storage.ru` или `https://hb.ru-msk.vkcloud-storage.ru` — для региона Москва;
     - `https://hb.kz-ast.vkcloud-storage.ru` — для региона Казахстан.
     

</tabpanel>
</tabs>
