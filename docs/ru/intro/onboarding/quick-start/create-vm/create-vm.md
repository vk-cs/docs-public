# Cloud Servers: создайте первую виртуальную машину {params[number=1;position=prefix;anchor=onboarding-create-vm]}

[Cloud Servers](../../../../computing/iaas/concepts/about#iaas-about) — сервис, позволяющий работать с виртуальными машинами. Виртуальные машины применяются для развертывания и запуска приложений, баз данных, рабочих станций и любых других сервисов, работающих постоянно.

Начните работу с сервисом [Cloud Servers](/ru/computing/iaas) любым удобным способом:

- Воспользуйтесь [инструкцией](#onboarding-create-vm-linux) и создайте первую виртуальную машину на базе Linux из образа `Ubuntu 22.04` и подключитесь к ней.
- Посмотрите [видео](#onboarding-create-vm-video), в котором будет создана виртуальная машина, выбраны диски, настроены резервное копирование и мониторинг.
- Пройдите [бесплатный обучающий курс](https://cloud.vk.ru/cloud-native-courses/advanced/virtualnye-mashiny/). В теоретической части курса объясняется, что такое виртуальная машина, какие есть типы ВМ и дисков. В практической части курса вы создадите виртуальную машину, воспроизведете на ней неисправность, а затем устраните эту неисправность восстановлением ВМ из резервной копии.

<info>

Работающая ВМ потребляет вычислительные ресурсы и [тарифицируется](../../../../computing/iaas/tariffication#iaas-tariffication).

</info>

## Создайте ВМ на базе Linux {params[number=1.1;position=prefix;anchor=onboarding-create-vm-linux]}

Пройдя все шаги этой инструкции, вы создадите новую виртуальную машину из образа `Ubuntu 22.04` и подключитесь к ней по протоколу SSH.



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **Облачные вычисления → Виртуальные машины**.
1. Нажмите кнопку **Создать инстанс** или **Добавить**.
1. Раскройте блок **Конфигурация** и укажите конфигурацию ВМ:

   1. В поле **Операционная система** выберите `Ubuntu 22.04`.
   1. Остальные значения параметров оставьте по умолчанию. 

1. Раскройте блок **Сеть и настройки firewall** и укажите параметры сети:

   1. В поле **Сеть** выберите `Внешняя сеть (internet)`.

      Во внешней сети виртуальной машине будет автоматически назначен внешний IP-адрес.

   1. В поле **Ключ виртуальной машины** выберите `Создать новый ключ`.
   1. Нажмите кнопку **Добавить группу безопасности** и выберите дополнительную группу безопасности `ssh`.
   
1. Нажмите кнопку **Создать**. Файл ключа `.pem` будет автоматически загружен на компьютер.

   <warn>

   
   Не закрывайте страницу до завершения процесса создания виртуальной машины.
   

   </warn>

1. Дождитесь, когда процесс создания виртуальной машины завершится. Новая ВМ появится в списке в разделе **Виртуальные машины**.
1. Подождите 10–15 минут после успешного создания ВМ. В это время уже созданная ВМ готовится к работе: на ее диске разворачивается операционная система, работают системные инструменты, применяющие к ВМ выбранные настройки.
1. Подключитесь к ВМ по протоколу SSH:
   


   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows 10/11</tab>
   <tab>Windows 7/8</tab>
   </tablist>
   <tabpanel>
   
   

   1. Найдите загруженный файл ключа `.pem` и скопируйте путь к нему.
   1. Сделайте ключ доступным только текущему пользователю:

      ```console
      chmod 400 <ПУТЬ_К_КЛЮЧУ>
      ```
   1. Выполните команду в терминале:
   
      ```shell
      ssh -i <ПУТЬ_К_КЛЮЧУ> ubuntu@<IP-АДРЕС>
      ```
      Здесь:

      - `<ПУТЬ_К_КЛЮЧУ>` — путь к файлу ключа `.pem`.
      - `<IP-АДРЕС>` — внешний IP-адрес ВМ. Его можно посмотреть в [личном кабинете](https://msk.cloud.vk.ru/app/) VK Cloud в разделе **Облачные вычисления → Виртуальные машины**.
      
      Например:
      
      ```shell
      ssh -i ubuntu-key.pem ubuntu@213.219.212.130
      ```
      
      
      При первом подключении подтвердите подключение к неизвестному ранее хосту:
      
      ```txt
      The authenticity of host 'XXX.XXX.XXX.XXX (XXX.XXX.XXX.XXX)' can't be established.
      ECDSA key fingerprint is SHA256:aYZIWs9N6KRtfFOuic6eoWcluhSp6+j************
      Are you sure you want to continue connecting (yes/no)?
      ```
      
      Введите в терминале `yes` и нажмите ENTER.
      
   
   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Найдите загруженный файл ключа `.pem` и скопируйте путь к нему.
   1. Выполните команду в командной строке:
   
      ```shell
      ssh -i <ПУТЬ_К_КЛЮЧУ> ubuntu@<IP-АДРЕС>
      ```
      Здесь:

      - `<ПУТЬ_К_КЛЮЧУ>` — путь к файлу ключа `.pem`.
      - `<IP-АДРЕС>` — внешний IP-адрес ВМ. Его можно посмотреть в [личном кабинете](https://msk.cloud.vk.ru/app/) VK Cloud в разделе **Облачные вычисления → Виртуальные машины**.
      
      Например:
      
      ```shell
      ssh -i ubuntu-key.pem ubuntu@213.219.212.130
      ```
   
      
      При первом подключении подтвердите подключение к неизвестному ранее хосту:
      
      ```txt
      The authenticity of host 'XXX.XXX.XXX.XXX (XXX.XXX.XXX.XXX)' can't be established.
      ECDSA key fingerprint is SHA256:aYZIWs9N6KRtfFOuic6eoWcluhSp6+j************
      Are you sure you want to continue connecting (yes/no)?
      ```
      
      Введите в терминале `yes` и нажмите ENTER.
      
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   В Windows 7/8 для подключения по SSH используйте приложение PuTTY.
   
   1. [Установите](https://www.putty.org/) PuTTY.
   1. Запустите приложение PuTTYgen, которое идет в комплекте:
   
      1. В меню **Conversions** выберите **Import Key** и укажите имеющийся ключ `.pem`.
      1. Нажмите на кнопку **Save private key**, выберите директорию и укажите желаемое имя ключа `.ppk`.
   
   1. Запустите приложение Pageant, которое идет в комплекте:
   
      1. Нажмите правой кнопкой мыши на значок Pageant на панели задач.
      1. В контекстном меню выберите **Add key**.
      1. Выберите сгенерированный приватный ключ в формате `.ppk`.
   
   1. Запустите PuTTY:
   
      1. В поле **Host Name (or IP address)** введите внешний IP-адрес виртуальной машины. Укажите порт `22` и тип соединения `SSH`.
   
         <info>

         
         Внешний IP-адрес ВМ можно посмотреть в [личном кабинете](https://msk.cloud.vk.ru/app/) VK Cloud в разделе **Облачные вычисления → Виртуальные машины**.
         

         </info>
       
      1. В дереве слева перейдите в категорию **Connection → SSH → Auth**.
      1. Установите флаг **Allow agent forwarding**.
      1. Откройте в дереве слева пункт **Auth → Credentials**.
      1. В поле **Private key file for authentication** выберите файл `.ppk` с приватным ключом.
      1. Нажмите кнопку **Open**.
   
         Если это первое подключение к виртуальной машине, подтвердите его в появившемся окне.
   
      1. В появившемся окне терминала введите логин `ubuntu`.
   
         Если все настроено верно, будет установлено соединение с сервером.
   
   
   
   </tabpanel>
   </tabs>


## Видеоинструкция {params[number=1.2;position=prefix;anchor=onboarding-create-vm-video]}

В этом видео будет создана виртуальная машина, выбраны диски, настроены резервное копирование и мониторинг через личный кабинет VK Cloud.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_create_vm" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239692&hash=816c5b89636647fc&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>

## Обучающий курс {params[number=1.3;position=prefix;anchor=onboarding-create-vm-courses]}

Пройдите [бесплатный обучающий курс](https://cloud.vk.ru/cloud-native-courses/advanced/virtualnye-mashiny/). В теоретической части курса объясняется, что такое виртуальная машина, какие есть типы ВМ и дисков. В практической части курса вы создадите виртуальную машину, воспроизведете на ней неисправность, а затем устраните эту неисправность восстановлением ВМ из резервной копии.

## Вопросы и ответы {params[number=1.4;position=prefix;anchor=onboarding-create-vm-faq]}

<details>
<summary>Какие операционные системы доступны для виртуальных машин в VK Cloud?</summary>


Полный список готовых образов доступен в личном кабинете в [окне создания новой виртуальной машины](https://msk.cloud.vk.ru/app/services/infra/servers/add).

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Семейство</th>
<th class="tableblock halign-left valign-top">Лицензия</th>
<th class="tableblock halign-left valign-top">Операционная система</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">Linux</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бесплатная</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Almalinux, CentOS, Debian, openSUSE, Ubuntu</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Платная</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Astra Linux SE, Альт, РЕД ОС</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Windows</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Платная</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Windows Server</p></td>
</tr>
</tbody>
</table>

При необходимости вы можете [импортировать образ](../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-import) ОС самостоятельно.
</details>

<details>
<summary>Как масштабировать виртуальную машину?</summary>

Для вертикального масштабирования виртуальной машины:

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **Облачные вычисления** → **Виртуальные машины**.
1. В списке виртуальных машин нажмите ![ ](../../../../assets/more-icon.svg "inline") для нужной ВМ.
1. Выберите действие **Изменить тип ВМ**.
1. Выберите новый тип виртуальной машины и нажмите кнопку **Сохранить**.

   <info>

   ВМ будет перезапущена.

   </info>
</details>

<details>
<summary>Как связать тестовую и продуктовую ВМ?</summary>


Чаще всего используется один из двух способов:

1. Обе ВМ подключены к одной приватной подсети и связаны по внутренним IP-адресам.
1. ВМ подключены к разным подсетям одной сети, а подсети связаны через маршрутизатор.

Оба способа требуют настройки [групп безопасности](../../../../networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-secgroups). Например, обе ВМ можно добавить в группу безопасности `default` — для нее разрешен любой входящий и исходящий трафик в рамках самой группы. 
</details>

<details>
<summary>Как загрузить свой образ ОС?</summary>


Вы можете [импортировать образ](../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-import) из файла через личный кабинет в [окне создания нового образа](https://msk.cloud.vk.ru/app/services/infra/images) или с использованием CLI.

<warn>

 Поддерживаются только образы в формате RAW. Если ваш образ в другом формате, [выполните его конвертацию](../../../../computing/iaas/how-to-guides/packer#iaas-packer-convert-image).

</warn>
</details>

<details>
<summary>Какими способами можно подключиться к ВМ?</summary>


Рекомендуемые способы подключения к виртуальным машинам:

- по [SSH](../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix) для ВМ на базе Linux;
- по [RDP](../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-win#iaas-vm-connect-win) для ВМ на базе Windows.

Если рекомендованные способы не работают, или ВМ не имеет внешнего IP-адреса, воспользуйтесь [VNC-консолью](../../../../computing/iaas/instructions/vm/vm-console#iaas-vm-console-vnc).
</details>

<details>
<summary>Как подключиться к ВМ и настроить веб-сервер Ngnix?</summary>


Посмотрите видео, в котором будет выполнено подключение к виртуальной машине по SSH и развертывание на ней веб-сервера Ngnix.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_nginx" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239333&hash=e178745de33ad86f&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>
</details>
