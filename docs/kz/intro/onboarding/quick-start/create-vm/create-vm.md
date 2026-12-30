# Cloud Servers: алғашқы виртуалды машинаны жасаңыз {params[number=1;position=prefix;anchor=onboarding-create-vm]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Cloud Servers](../../../../computing/iaas/concepts/about#iaas-about) — виртуалды машиналармен жұмыс істеуге мүмкіндік беретін сервис. Виртуалды машиналар қосымшаларды, дерекқорларды, жұмыс станцияларын және тұрақты жұмыс істейтін кез келген басқа сервистерді орналастыру және іске қосу үшін пайдаланылады.

Cloud Servers сервисімен [жұмысты](/kz/computing/iaas) кез келген ыңғайлы тәсілмен бастаңыз:

- [Нұсқаулықты](#onboarding-create-vm-linux) пайдаланып, `Ubuntu 22.04` образы негізінде Linux жүйесіндегі алғашқы виртуалды машинаны жасаңыз және оған қосылыңыз.
- Виртуалды машина жасалатын, дискілер таңдалатын, резервтік көшіру мен мониторинг бапталатын [бейнені](#onboarding-create-vm-video) қараңыз.
- [Тегін оқыту курсынан](https://cloud.vk.ru/cloud-native-courses/advanced/virtualnye-mashiny/) өтіңіз. Курстың теориялық бөлігінде виртуалды машина деген не, ВМ мен дискілердің қандай түрлері бар екені түсіндіріледі. Практикалық бөлікте сіз виртуалды машина жасап, ондағы ақауды қайта шығарасыз, содан кейін бұл ақауды ВМ-ді резервтік көшірмеден қалпына келтіру арқылы түзетесіз.

<info>

Жұмыс істеп тұрған ВМ есептеу ресурстарын тұтынады және [тарифтеледі](../../../../computing/iaas/tariffication#iaas-tariffication).

</info>

## Linux негізіндегі ВМ жасаңыз {params[number=1.1;position=prefix;anchor=onboarding-create-vm-linux]}

Осы нұсқаулықтың барлық қадамдарынан өткен соң, сіз `Ubuntu 22.04` образы негізінде жаңа виртуалды машина жасап, оған SSH протоколы арқылы қосыласыз.



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. **Облачные вычисления → Виртуальные машины** бөліміне өтіңіз.
1. **Создать инстанс** немесе **Добавить** батырмасын басыңыз.
1. **Конфигурация** блогын ашып, ВМ конфигурациясын көрсетіңіз:

   1. **Операционная система** өрісінде `Ubuntu 22.04` таңдаңыз.
   1. Қалған параметрлердің мәндерін әдепкі қалпында қалдырыңыз. 

1. **Сеть и настройки firewall** блогын ашып, желі параметрлерін көрсетіңіз:

   1. **Сеть** өрісінде `Внешняя сеть (internet)` таңдаңыз.

      Сыртқы желіде виртуалды машинаға сыртқы IP-мекенжай автоматты түрде тағайындалады.

   1. **Ключ виртуальной машины** өрісінде `Создать новый ключ` таңдаңыз.
   1. **Добавить группу безопасности** батырмасын басып, `ssh` қосымша қауіпсіздік тобын таңдаңыз.

1. **Создать** батырмасын басыңыз. `.pem` кілт файлы компьютерге автоматты түрде жүктеледі.

   <warn>

   
   Виртуалды машинаны жасау процесі аяқталғанша бетті жаппаңыз.
   

   </warn>

1. Виртуалды машинаны жасау процесі аяқталғанша күтіңіз. Жаңа ВМ **Виртуальные машины** бөліміндегі тізімде пайда болады.
1. ВМ сәтті жасалғаннан кейін 10–15 минут күтіңіз. Осы уақытта жасалған ВМ жұмысқа дайындалады: оның дискісіне операциялық жүйе жайылады, ВМ-ге таңдалған баптауларды қолданатын жүйелік құралдар жұмыс істейді.
1. SSH протоколы арқылы ВМ-ге қосылыңыз:
   


   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows 10/11</tab>
   <tab>Windows 7/8</tab>
   </tablist>
   <tabpanel>
   
   

   1. Жүктелген `.pem` кілт файлын тауып, оған дейінгі жолды көшіріңіз.
   1. Кілтті тек ағымдағы пайдаланушыға қолжетімді етіңіз:

      ```console
      chmod 400 <ПУТЬ_К_КЛЮЧУ>
      ```
   1. Терминалда команданы орындаңыз:

      ```shell
      ssh -i <ПУТЬ_К_КЛЮЧУ> ubuntu@<IP-АДРЕС>
      ```
      Мұнда:

      - `<ПУТЬ_К_КЛЮЧУ>` — `.pem` кілт файлына дейінгі жол.
      - `<IP-АДРЕС>` — ВМ сыртқы IP-мекенжайы. Оны VK Cloud [жеке кабинетінде](https://kz.cloud.vk.kz/app/) **Облачные вычисления → Виртуальные машины** бөлімінде көруге болады.

      Мысалы:

      ```shell
      ssh -i ubuntu-key.pem ubuntu@213.219.212.130
      ```

      
      Алғашқы қосылу кезінде бұрын белгісіз болған хостқа қосылуды растаңыз:
      
      ```txt
      The authenticity of host 'XXX.XXX.XXX.XXX (XXX.XXX.XXX.XXX)' can't be established.
      ECDSA key fingerprint is SHA256:aYZIWs9N6KRtfFOuic6eoWcluhSp6+j************
      Are you sure you want to continue connecting (yes/no)?
      ```
      
      Терминалда `yes` енгізіп, ENTER пернесін басыңыз.
      

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Жүктелген `.pem` кілт файлын тауып, оған дейінгі жолды көшіріңіз.
   1. Пәрмен жолында команданы орындаңыз:

      ```shell
      ssh -i <ПУТЬ_К_КЛЮЧУ> ubuntu@<IP-АДРЕС>
      ```
      Мұнда:

      - `<ПУТЬ_К_КЛЮЧУ>` — `.pem` кілт файлына дейінгі жол.
      - `<IP-АДРЕС>` — ВМ сыртқы IP-мекенжайы. Оны VK Cloud [жеке кабинетінде](https://kz.cloud.vk.kz/app/) **Облачные вычисления → Виртуальные машины** бөлімінде көруге болады.

      Мысалы:

      ```shell
      ssh -i ubuntu-key.pem ubuntu@213.219.212.130
      ```

      
      Алғашқы қосылу кезінде бұрын белгісіз болған хостқа қосылуды растаңыз:
      
      ```txt
      The authenticity of host 'XXX.XXX.XXX.XXX (XXX.XXX.XXX.XXX)' can't be established.
      ECDSA key fingerprint is SHA256:aYZIWs9N6KRtfFOuic6eoWcluhSp6+j************
      Are you sure you want to continue connecting (yes/no)?
      ```
      
      Терминалда `yes` енгізіп, ENTER пернесін басыңыз.
      

   
   
   </tabpanel>
   <tabpanel>
   
   

   Windows 7/8 жүйесінде SSH арқылы қосылу үшін PuTTY қолданбасын пайдаланыңыз.

   1. PuTTY-ді [орнатыңыз](https://www.putty.org/).
   1. Жинаққа кіретін PuTTYgen қолданбасын іске қосыңыз:

      1. **Conversions** мәзірінде **Import Key** тармағын таңдап, бар `.pem` кілтін көрсетіңіз.
      1. **Save private key** батырмасын басып, директорияны таңдап, `.ppk` кілтінің қалаған атауын көрсетіңіз.

   1. Жинаққа кіретін Pageant қолданбасын іске қосыңыз:

      1. Тапсырмалар панеліндегі Pageant белгішесін тінтуірдің оң жақ батырмасымен басыңыз.
      1. Контекстік мәзірден **Add key** тармағын таңдаңыз.
      1. `.ppk` форматындағы жасалған жеке кілтті таңдаңыз.

   1. PuTTY-ді іске қосыңыз:

      1. **Host Name (or IP address)** өрісіне виртуалды машинаның сыртқы IP-мекенжайын енгізіңіз. `22` портын және `SSH` қосылым түрін көрсетіңіз.

         <info>

         
         ВМ сыртқы IP-мекенжайын VK Cloud [жеке кабинетінде](https://kz.cloud.vk.kz/app/) **Облачные вычисления → Виртуальные машины** бөлімінде көруге болады.
         

         </info>

      1. Сол жақтағы ағашта **Connection → SSH → Auth** санатына өтіңіз.
      1. **Allow agent forwarding** жалаушасын орнатыңыз.
      1. Сол жақтағы ағашта **Auth → Credentials** тармағын ашыңыз.
      1. **Private key file for authentication** өрісінде жеке кілті бар `.ppk` файлын таңдаңыз.
      1. **Open** батырмасын басыңыз.

         Егер бұл виртуалды машинаға алғашқы қосылу болса, ашылған терезеде оны растаңыз.

      1. Ашылған терминал терезесінде `ubuntu` логинін енгізіңіз.

         Егер бәрі дұрыс бапталған болса, сервермен байланыс орнатылады.

   
   
   </tabpanel>
   </tabs>



## Бейненұсқаулық {params[number=1.2;position=prefix;anchor=onboarding-create-vm-video]}

Бұл бейнеде виртуалды машина жасалады, дискілер таңдалады, резервтік көшіру мен мониторинг VK Cloud жеке кабинеті арқылы бапталады.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_create_vm" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239692&hash=816c5b89636647fc&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>

## Оқыту курсы {params[number=1.3;position=prefix;anchor=onboarding-create-vm-courses]}

[Тегін оқыту курсынан](https://cloud.vk.ru/cloud-native-courses/advanced/virtualnye-mashiny/) өтіңіз. Курстың теориялық бөлігінде виртуалды машина деген не, ВМ мен дискілердің қандай түрлері бар екені түсіндіріледі. Практикалық бөлікте сіз виртуалды машина жасап, ондағы ақауды қайта шығарасыз, содан кейін бұл ақауды ВМ-ді резервтік көшірмеден қалпына келтіру арқылы түзетесіз.

## Сұрақтар мен жауаптар {params[number=1.4;position=prefix;anchor=onboarding-create-vm-faq]}

<details>
<summary>VK Cloud ішіндегі виртуалды машиналар үшін қандай операциялық жүйелер қолжетімді?</summary>


Дайын образдардың толық тізімі жеке кабинеттегі [жаңа виртуалды машинаны жасау терезесінде](https://kz.cloud.vk.kz/app/services/infra/servers/add) қолжетімді.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Топ</th>
<th class="tableblock halign-left valign-top">Лицензия</th>
<th class="tableblock halign-left valign-top">Операциялық жүйе</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top" rowspan="2"><p class="tableblock">Linux</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тегін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Almalinux, CentOS, Debian, openSUSE, Ubuntu</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ақылы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Astra Linux SE, Альт, РЕД ОС</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Windows</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ақылы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Windows Server</p></td>
</tr>
</tbody>
</table>

Қажет болса, ОЖ образын [өз бетіңізше импорттай](../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-import) аласыз.
</details>

<details>
<summary>Виртуалды машинаны қалай масштабтауға болады?</summary>

Виртуалды машинаны вертикалды масштабтау үшін:

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).

1. **Бұлттық есептеулер → Виртуалды машиналар** бөліміне өтіңіз.

1. Виртуалды машиналар тізімінде қажетті ВМ үшін ![ ](../../../../assets/more-icon.svg "inline") батырмасын басыңыз.

1. **ВМ түрін өзгерту** әрекетін таңдаңыз.

1. Жаңа виртуалды машина түрін таңдап, **Сақтау** батырмасын басыңыз.

   <info>

   ВМ қайта жүктеледі.

   </info>
</details>

<details>
<summary>Тестілік және өнімдік ВМ-ді қалай байланыстыруға болады?</summary>


Көбіне екі тәсілдің бірі қолданылады:

1. Екі ВМ де бір жеке ішкі желіге қосылған және ішкі IP-мекенжайлар арқылы байланыстырылған.
1. ВМ-дер бір желінің әртүрлі ішкі желілеріне қосылған, ал ішкі желілер маршрутизатор арқылы байланыстырылған.

Екі тәсіл де [қауіпсіздік топтарын](../../../../networks/vnet/concepts/traffic-limiting#vnet-traffic-limiting-secgroups) баптауды талап етеді. Мысалы, екі ВМ-ді де `default` қауіпсіздік тобына қосуға болады — бұл топ үшін топтың өз шегінде кез келген кіріс және шығыс трафикке рұқсат етілген. 
</details>

<details>
<summary>ОЖ-ның өз образыңызды қалай жүктеуге болады?</summary>


Образды файлдан жеке кабинеттегі [жаңа образды жасау терезесі](https://kz.cloud.vk.kz/app/services/infra/images) арқылы немесе CLI көмегімен [импорттай](../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-import) аласыз.

<warn>

 Тек RAW форматындағы образдарға қолдау көрсетіледі. Егер образыңыз басқа форматта болса, [оны түрлендіріңіз](../../../../computing/iaas/how-to-guides/packer#iaas-packer-convert-image).

</warn>
</details>

<details>
<summary>ВМ-ге қандай тәсілдермен қосылуға болады?</summary>


Виртуалды машиналарға қосылудың ұсынылатын тәсілдері:

- Linux негізіндегі ВМ үшін [SSH](../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix) арқылы;
- Windows негізіндегі ВМ үшін [RDP](../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-win#iaas-vm-connect-win) арқылы.

Егер ұсынылатын тәсілдер жұмыс істемесе немесе ВМ-нің сыртқы IP-мекенжайы болмаса, [VNC консолін](../../../../computing/iaas/instructions/vm/vm-console#vm-console-vnc) пайдаланыңыз.
</details>

<details>
<summary>ВМ-ге қалай қосылып, Ngnix веб-серверін баптауға болады?</summary>


Виртуалды машинаға SSH арқылы қосылу және онда Ngnix веб-серверін орналастыру орындалатын бейнені қараңыз.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--under">
<div id="video_nginx" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<div class="pp-video-container pp-video pp-video--align-left"><iframe src="https://vkvideo.ru/video_ext.php?oid=-164978780&id=456239333&hash=e178745de33ad86f&hd=3" frameborder="0" allow="autoplay; encrypted-media; fullscreen; picture-in-picture; screen-wake-lock;" allowfullscreen></iframe></div>

</div>
<div class="pp-caption pp-caption--right pp-caption--under"></div>
</div>
</details>
