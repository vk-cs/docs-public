# Быстрый старт {params[number=1;position=prefix;anchor=s3-quick-start]}

Быстрый старт поможет вам начать работу с сервисом и познакомиться с его возможностями.

Пройдя все шаги быстрого старта, вы научитесь загружать объекты в бакет и предоставлять доступ к загруженным объектам по ссылке.

<warn>


Загруженные в бакет объекты [тарифицируются](../tariffication). После прохождения быстрого старта [удалите эти объекты и бакет](#delete_unused), если они вам больше не нужны.

</warn>


## Подготовительные шаги {params[number=1.1;position=prefix;anchor=preparation]}

1. Убедитесь, что [AWS CLI](../../../tools-for-using-services/cli/aws-cli#tools-cli-aws) установлен.
1. Создайте аккаунт для сервиса VK Object Storage:


   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
   1. Перейдите в раздел **Object Storage** → **Аккаунты**.
   1. Нажмите кнопку **Добавить аккаунт** или **Добавить**.
   1. Задайте имя аккаунта.
   1. Нажмите кнопку **Создать**.
   1. В открывшемся окне скопируйте и сохраните идентификатор ключа доступа (**Access Key ID**) и секретный ключ (**Secret Key**).

      <warn>

      
      После закрытия окна восстановить секретный ключ будет невозможно. Если ключ утерян, создайте новый.
      

      </warn>

1. Настройте AWS CLI на работу с созданным аккаунтом:

   1. Выполните команду:

      ```console
      aws configure
      ```

   1. Задайте необходимые настройки:

      1. `AWS Access Key ID`: введите сохраненное ранее значение **Access Key ID**.
      1. `AWS Secret Access Key`: введите сохраненное ранее значение **Secret Key**.
      1. `Default region name`: введите `ru-msk`.
      1. `Default output format`: введите `json`.

## 1. Создайте бакет {params[number=1.2;position=prefix;anchor=create_bucket]}

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите кнопку **Создать**.
1. Введите имя бакета, соответствующее [рекомендуемым правилам](../../../storage/s3/concepts/about#s3-concepts-about-bucket-naming).

   После создания бакета изменить его имя будет невозможно.
1. Выберите [класс хранения](../../../storage/s3/concepts/about#s3-concepts-about-storage-class). Вы сможете [изменить его](../../../storage/s3/instructions/change-storage-class#s3-instructions-change-storage-class-bucket) позже.
1. Нажмите кнопку **Создать бакет**.

## 2. Добавьте объект с приватными настройками ACL и предоставьте доступ к нему {params[number=1.3;position=prefix;anchor=create_private_object]}

1. Добавьте объект:

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится созданный бакет.
   1. Перейдите в раздел **Object Storage** → **Бакеты**.
   1. Нажмите на имя созданного бакета.
   1. Нажмите кнопку **Добавить файл**.
   1. Убедитесь, что выбрана настройка ACL `Private`.
   1. Нажмите кнопку **Выбрать файлы** и выберите файл, который нужно загрузить в бакет.

1. Предоставьте доступ к загруженному объекту по временной [подписанной ссылке](../../../storage/s3/concepts/access/signed-url#s3-concepts-signed-url):

   1. Сгенерируйте временную ссылку для доступа к объекту с приватными настройками ACL, выполнив команду:

      ```console
      aws s3 presign s3://<ИМЯ_БАКЕТА>/<КЛЮЧ_ОБЪЕКТА> --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
      ```
      

      Здесь:

      - `<ИМЯ_БАКЕТА>` — имя бакета, в который загружен файл.
      - `<КЛЮЧ_ОБЪЕКТА>` — [ключ объекта](../../../storage/s3/concepts/about#s3-concepts-about-object-key). В этом сценарии ключ совпадает с именем загруженного объекта.

      <details>
      <summary>Пример</summary>


      Пусть в бакет `my-cloud-bucket` был загружен объект `cat_image_private_acl.png`.

      Тогда команда будет иметь вид:

      ```console
      aws s3 presign s3://my-cloud-bucket/cat_image_private_acl.png --endpoint-url https://hb.ru-msk.vkcloud-storage.ru
      ```
      

      
      </details>

   1. Сохраните сгенерированную временную ссылку.

      Ссылка имеет следующий вид:

      ```https
      https://hb.ru-msk.vkcloud-storage.ru/<ИМЯ_БАКЕТА>/...?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=...%2F...%2Fru-msk%2Fs3%2Faws4_request&X-Amz-Date=...&X-Amz-Expires=3600&X-Amz-SignedHeaders=host&X-Amz-Signature=...
      ```
      

      <info>

      
      Такая ссылка действует ограниченное время (по умолчанию 1 час). По истечении этого времени нужно будет сгенерировать новую ссылку на объект.
      

      </info>

## 3. Добавьте объект с публичными настройками ACL и предоставьте доступ к нему {params[number=1.4;position=prefix;anchor=create_public_object]}

1. Добавьте объект:

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится созданный бакет.
   1. Перейдите в раздел **Object Storage** → **Бакеты**.
   1. Нажмите на имя созданного бакета.
   1. Нажмите кнопку **Добавить файл**.
   1. Выберите настройку ACL `Public-read`.
   1. Нажмите кнопку **Выбрать файлы** и выберите любой файл для загрузки в бакет.

1. Предоставьте доступ к загруженному объекту по прямой ссылке:

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), в котором находится созданный бакет.
   1. Перейдите в раздел **Object Storage** → **Бакеты**.
   1. Нажмите на имя созданного бакета.
   1. Нажмите ![ ](../../../assets/more-icon.svg "inline") для загруженного ранее объекта и выберите пункт **Доступ к файлу**.
   1. Сохраните сгенерированную прямую ссылку.

      Ссылка имеет следующий вид:

      ```https
      https://<ИМЯ_БАКЕТА>.hb.ru-msk.vkcloud-storage.ru/...
      ```
      

## 4. Проверьте доступ к объекту {params[number=1.5;position=prefix;anchor=access_check]}

1. Перейдите в браузере по сгенерированной временной ссылке. Должен загрузиться объект, [добавленный ранее с приватными настройками ACL](#create_private_object).
1. Перейдите в браузере по сгенерированной прямой ссылке. Должен загрузиться объект, [добавленный ранее с публичными настройками ACL](#create_public_object).

## Удалите неиспользуемые ресурсы {params[number=1.6;position=prefix;anchor=delete_unused]}

Бакет и загруженные в него объекты [тарифицируются](../../../storage/s3/tariffication#s3-tariffication). Если они вам больше не нужны:

1. [Удалите объекты](../../../storage/s3/instructions/objects/manage-object#s3-instructions-manage-object-delete).
1. [Удалите бакет](../../../storage/s3/instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete).