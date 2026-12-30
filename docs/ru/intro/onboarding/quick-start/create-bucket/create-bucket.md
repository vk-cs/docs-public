# VK Object Storage: создайте бакет в объектном хранилище и загрузите в него данные {params[number=1;position=prefix;anchor=onboarding-create-bucket]}

[VK Object Storage](/ru/storage/s3/concepts/about) — объектное хранилище с поддержкой S3 API, которое обеспечивает надежное масштабируемое хранение и стабильную скорость раздачи любых объектов независимо от числа одновременных обращений. VK Object Storage можно использовать для потоковой раздачи мультимедиа, хостинга сайтов и хранения самых разнообразных данных.

Начните работу с сервисом [VK Object Storage](https://cloud.vk.ru/storage/) любым удобным способом:

- Воспользуйтесь [инструкцией](#onboarding-create-bucket-create), создайте бакет, загрузите в него объект и предоставьте доступ к загруженному объекту по ссылке.
- Посмотрите короткое [видео](#onboarding-create-bucket-video), в котором будет создан аккаунт, позволяющий управлять бакетом по API, создан бакет и настроен доступ к нему, продемонстрированы настройки бакета.
- Пройдите [урок](https://cloud.vk.ru/cloud-native-courses/advanced/cloud-storage-s3/) бесплатного курса. В теоретической части урока рассмотрены общие характеристики, компоненты и функции VK Object Storage. В практической части вы создадите бакет и подключите его к Wordpress для хранения медиафайлов.
- Посмотрите [вебинары](#onboarding-create-bucket-webinars) о работе с VK Object Storage.

<info>


Интерфейс личного кабинета может отличаться от продемонстрированного в видео и уроке. 

</info>

## Создайте бакет и разместите в нем объект {params[number=1.1;position=prefix;anchor=onboarding-create-bucket-create]}

Пройдя все шаги этой инструкции, вы:

1. [Создадите](#create_account) аккаунт для сервиса VK Object Storage.
1. [Создадите](#create_bucket) бакет.
1. [Добавите](#create_public_object) объект с публичными настройками ACL и предоставите доступ к нему по ссылке.
1. [Проверите](#access_check) доступ к объекту.



### 1. Создайте аккаунт для сервиса VK Object Storage {params[number=1.1.1;position=prefix;anchor=create_account]}

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. Перейдите в раздел **Object Storage** → **Аккаунты**.
   1. Нажмите кнопку **Добавить аккаунт** или **Добавить**.
   1. Задайте имя аккаунта.
   1. Нажмите кнопку **Создать**.
   1. В открывшемся окне скопируйте и сохраните идентификатор ключа доступа (**Access Key ID**) и секретный ключ (**Secret Key**).

      <warn>

      
      После закрытия окна восстановить секретный ключ будет невозможно. Если ключ утерян, создайте новый.
      

      </warn>


### 2. Создайте бакет {params[number=1.1.2;position=prefix;anchor=create_bucket]}

1. Перейдите в раздел **Object Storage** → **Бакеты**.
1. Нажмите кнопку **Создать**.
1. Введите имя бакета, соответствующее [рекомендуемым правилам](../../../../storage/s3/concepts/about#s3-concepts-about-bucket-naming).

   После создания бакета изменить его имя будет невозможно.
1. Выберите [класс хранения](../../../../storage/s3/concepts/about#s3-concepts-about-storage-class). Вы сможете [изменить его](../../../../storage/s3/instructions/change-storage-class#s3-instructions-change-storage-class-bucket) позже.
1. Нажмите кнопку **Создать бакет**.


### 3. Добавьте объект с публичными настройками ACL и предоставьте доступ к нему {params[number=1.1.3;position=prefix;anchor=create_public_object]}

1. Добавьте объект:

   1. Нажмите на имя созданного бакета.
   1. Нажмите кнопку **Добавить файл**.
   1. Выберите настройку ACL `Public-read`.
   1. Нажмите кнопку **Выбрать файлы** и выберите любой файл для загрузки в бакет.

1. Предоставьте доступ к загруженному объекту по прямой ссылке:

   1. Нажмите ![ ](../../../../assets/more-icon.svg "inline") для загруженного ранее объекта и выберите пункт **Доступ к файлу**.
   1. Сохраните сгенерированную прямую ссылку.

      Ссылка имеет следующий вид:

      ```https
      https://<ИМЯ_БАКЕТА>.hb.ru-msk.vkcloud-storage.ru/...
      ```
      

### 4. Проверьте доступ к объекту {params[number=1.1.4;position=prefix;anchor=access_check]}
Перейдите в браузере по сгенерированной прямой ссылке. Должен загрузиться объект, [добавленный ранее с публичными настройками ACL](#create_public_object).

### Удалите неиспользуемые ресурсы {params[number=1.1.5;position=prefix;anchor=delete_unused]}

Бакет и загруженные в него объекты [тарифицируются](../../../../storage/s3/tariffication#s3-tariffication). Если они вам больше не нужны:

1. [Удалите объекты](../../../../storage/s3/instructions/objects/manage-object#s3-instructions-manage-object-delete).
1. [Удалите бакет](../../../../storage/s3/instructions/buckets/manage-bucket#s3-instructions-manage-bucket-delete).

## Видеоинструкция {params[number=1.2;position=prefix;anchor=video_bucket]}

В этом видео будет создан аккаунт, позволяющий управлять бакетом по API, создан бакет и настроен доступ к нему, продемонстрированы настройки бакета в личном кабинете VK Cloud.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="onboarding-create-bucket-video" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239414&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>

## Обучающий курс {params[number=1.3;position=prefix;anchor=onboarding-create-bucket-courses]}

Пройдите [урок](https://cloud.vk.ru/cloud-native-courses/advanced/cloud-storage-s3/) бесплатного курса.

В теоретической части урока рассмотрены общие характеристики, компоненты и функции VK Object Storage. В практической части вы создадите бакет и подключите его к Wordpress для хранения медиафайлов.

## Вебинары {params[number=1.4;position=prefix;anchor=onboarding-create-bucket-webinars]}

### Как начать работать с объектным хранилищем {params[number=1.4.1;position=prefix;anchor=onboarding-create-bucket-begin]}

Вы узнаете, как создавать бакеты, управлять доступами, защищать информацию с помощью встроенных механизмов безопасности и интегрировать VK Object Storage с другими облачными продуктами.

<details>
<summary>Запись вебинара</summary>

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_bucket_begin" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239395&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>
</details>

### Как построить эффективное и устойчивое объектное хранилище {params[number=1.4.2;position=prefix;anchor=onboarding-create-bucket-effective]}

Вебинар поможет разобраться в технических особенностях, архитектуре, защите данных и интеграции VK Object Storage с другими сервисами.

<details>
<summary>Запись вебинара</summary>

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_bucket_effective" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239686&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>
</details>

### Как использовать объектное хранилище для хранения данных 1С {params[number=1.4.3;position=prefix;anchor=onboarding-create-bucket-1c]}

На вебинаре раскрыты технические детали интеграции VK Object Storage с 1С. Освещены вопросы надежности, защиты данных и снижения затрат на инфраструктуру.

<details>
<summary>Запись вебинара</summary>

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_bucket_1c" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239701&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>
</details>