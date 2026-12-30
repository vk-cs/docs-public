# Сервистік пакетті дүкенге жүктеу {params[number=1;position=prefix;anchor=ibservice_upload_package]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Жүктеу схемасы {params[number=1.1;position=prefix;anchor=upload_scheme]}

Сервистік пакетті дүкенге жүктеу Infra API сервисі арқылы орналастыру жүйесінің көмегімен жүзеге асырылады. Жүктеу схемасы [1 суретте](#pic_ib_upload) көрсетілген.

<div class="pp-caption-block pp-caption-block--center pp-caption-block--under">
<div id="pic_ib_upload" class="pp-caption-block__anchor"></div>
<div class="pp-caption-block__content">

<img src="../../../assets/IB_upload.png" alt="pic1" class="pp-img--align-left pp-img-noBorder" />

</div>
<div class="pp-caption pp-caption--center pp-caption--under">1 сурет — Сервистік пакетті жүктеу схемасы</div>
</div>

Схеманың негізгі элементтерінің сипаттамасы [1 кестеде](#tab_scheme_elements) берілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_scheme_elements" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">1 кесте — Схеманың негізгі элементтерінің сипаттамасы</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Infra API</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
image-based қосымшаларды орналастыру үшін дүкен мен бұлтты платформаның интеграция нүктесі болып табылады. Infra API сервистік пакетті жүктеп отырған немесе сервис инстансын орналастырып жатқан пайдаланушы деректерін тексереді. Сәтті тексеруден кейін Infra API Terraform манифестінде сипатталған ресурстарды жасау үшін сервис аралық өзара іс-қимылға қолжетімділік алады. Infra API орналастыру жүйесімен және конфигурацияларды басқару сервисімен өзара іс-қимыл жасайды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Орналастыру жүйесі (Deployment system)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Бұлтты платформада ВМ-де image-based қосымшаны орналастыруды қамтамасыз етеді. Сервис инфрақұрылымын және ПӘДlocsnbsp;— программалық қамтамасыз етуді басқарады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Image-based брокер</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервис инстансының өмірлік циклін басқарады, оған тенанттар кіреді. Тенанттар бір провайдердің (`vendor`) image-based қосымшаларын біріктіреді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Конфигурацияларды басқару сервисі (Configuration system)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Онда сақталатын сервер:

* Terraform манифесттерінде сипатталған конфигурация.
* Скрипттердің орындалу нәтижелері.
* Сервис инстансының ағымдағы конфигурациясы.

ВМ-ге орнатылатын агенттің өзекті нұсқасына қолжетімділік ұсынады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Marketplace агенты (Agent)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервис орналастыру процесінде ВМ-ге орнатылатын программалық қамтамасыз ету (толығырақ — [Marketplace агенты](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/vendor-preconditions/ib_image_agent) бөлімінде)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервистік пакет (VK Cloud product package)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
YAML-файлдардың және Terraform манифесттерінің құрылымдалған жиынтығы</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Әрбір сервис үшін дүкеннің тестілік (`NameSpace_test`) және ашық (`NameSpace_public`) аттар кеңістіктері сервистік кілтте берілген.

## Сервистік пакетті дүкенге жүктеу тәртібі {params[number=1.2;position=prefix;anchor=upload_actions]}

1. [Дайындық операциялар](../ibservice_upload_prepare#ibservice_upload_prepare) орындаңыз.
1. Terraform манифесттерін жергілікті түрде тестілендіріңіз (толығырақ — [Terraform манифесін жергілікті тестілеу](../ibservice_upload_localtest#ibservice_upload_localtest) бөлімінде).
1. Terraform манифесттерін орналастыру жүйесімен тестілендіріңіз (толығырақ — [Манифесттерді жүйеорталықтау жүйесімен тесттеу](../ibservice_upload_deploysystemtest#ibservice_upload_deploysystemtest) бөлімінде).
1. Сервистік пакеттің файлдары толтырылғанын және олардың құрылымы JSON-файл генераторының қолданылып жүрген нұсқасына сәйкес келетінін тексеріңіз (толығырақ — [Сервистік пакеттің құрылымы](../../ib_structure#ib_structure) бөлімінде).
1. Әрбір тарифтік жоспардың ID және ревизия тіркестерінің сервистік пакет шеңберінде бірегей екенін тексеріңіз.
1. Сервистік пакетті (сервистің конфигурациялық файлдары мен Terraform манифесттері бар `<SERVICE_NAME>` директориясы) zip-архивке ораңыз. Архив көлемі 30 МБ-нан аспауы тиіс.
1. Архивті дүкенге мына тәсілдердің бірімен жүктеңіз:

   <tabs>
   <tablist>
   <tab>Провайдер кабинеті</tab>
   <tab>Infra API</tab>
   </tablist>
   <tabpanel>
   
   

   1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
   1. **Қосымшалар дүкені** бөлімінде **Провайдер кабинетіне өту** түймесін басыңыз.
   1. **Сервистерді басқару** қойыншасында **Сервис қосу** түймесін басыңыз.
   1. Жүйеге жүктеу үшін құрылғыңыздан zip-архивті таңдаңыз.
   1. **Қосу** түймесін басыңыз.

   Осыдан кейін қосылған сервис `Жасырын` күйінде сервистер тізімінде пайда болады. Жүктелген архив файлы валидацияға жіберіледі.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Infra API сервисіне мына параметрлерімен сұраныс жіберіңіз:

   * Сұраныс әдісі: `POST`.
   * Сұраныс жолы: `https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/product`

      Мұнда `<CLOUD_HOST>` — бұлтты платформаның домендік атауы `https://cloud.vk.ru`.

   * Сұраныс денесі: zip-архив.
   * `x-service-token`: `<SERVICE_TOKEN>` — сервистік кілт.

      <div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
      <div class="pp-caption pp-caption--left pp-caption--above">Сервистік пакетті дүкенге жүктеу сұранысының мысалы</div>
      <div class="pp-caption-block__content">

      <tabs>
      <tablist>
      <tab>Linux (bash)</tab>
      <tab>Windows (cmd)</tab>
      </tablist>
      <tabpanel>
      
      

      ```console
      curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/product \
      -H 'x-service-token: <SERVICE_TOKEN>' \
      -F "upload=@/home/VKservice.zip"
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/product ^
      -H "x-service-token: <SERVICE_TOKEN>" ^
      -F "upload=@/home/VKservice.zip"
      ```

      
      
      </tabpanel>
      </tabs>
      
      </div>
      </div>

      Жауаптың HTTP-кодтары:

       * 204 — сервистік пакет жүктелді.
       * 400, 404, 500 — сұранысты орындау қатесі.
       * 401 — авторизация қатесі.

      Тарифтік жоспарларды және сервистің опцияларын сипаттайтын конфигурациялық файлдар image-based брокерге, Terraform манифесттері — орналастыру жүйесіне беріледі.

   
   
   </tabpanel>
   </tabs>

   Дүкенге жүктелетін сервистік пакет алдымен тестілік аттар кеңістігіне түседі, жарияланғаннан кейін — ашыққа.

1. Сервис жүктелуі аяқталғаннан кейін бұлтты платформаның ЖК-на кіріңіз және сервис дүкенде көрсетілетінін тексеріңіз. Жүктелген сервис сервистік кілтте көрсетілген дүкеннің тестілік аттар кеңістіктерінің пайдаланушыларына ғана қолжетімді болады.

   <info>

   

   Егер жүктегеннен кейін сервис дүкенде көрінбесе, ЖК-дан шығып, қайта кіріңіз.

   

   </info>

## Жариялануға дейін жүктелген сервисді тестілеу {params[number=1.3;position=prefix;anchor=upload_test]}

Сервистің бұлтты платформада қалай жұмыс істейтінін тексеру үшін сервистік пакетті жүктегеннен кейін сервисді дүкеннің тестілік аттар кеңістігінде тестілендіріңіз:

<info>



Сервисді тестілеу үшін бонусдар беріледі. Бонус алу үшін [marketplace@cloud.vk.com](mailto:marketplace@cloud.vk.com) мекенжайына хат жіберіңіз. Бонус қаражаты бұлтты платформаның жобасының бонусдық шотына есептеледі.

</info>

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. Әрбір тарифтік жоспардың конфигурация шебері дұрыс көрсетілетінін тексеріңіз.
1. Сервисді қосыңыз. Сервис инстансын орналастырудың сәтті өткенін тексеріңіз.

   Сервис инстансын орналастыру кезінде манифестте сипатталған ресурсты жасау мүмкін болмаса, орналастыру жүйесі сервисді орналастыру процесін қайта іске қосады. Қайталау әрекеттері 1,5 сағатқа дейін уақыт алуы мүмкін және оларды `settings.yaml` файлында өшіруге болады (толығырақ — [settings.yaml файлы](../../tf_manifest/tf_manifest_settings#tf_manifest_settings) бөлімінде).

   <warn>

   

   Сервисді орналастырудың әрбір жаңа әрекетінде барлық бар ресурстар жойылып, қайта жасалады.

   

   </warn>

   <info>

   

   Сервисді қосу кезінде қате орын алса, логтерді қараңыз (толығырақ — [Сервис инстансының логтерін қарау](#ibservice_upload_package_log) бөлімінде).

   

   </info>
1. Сервис инстансын жаңартыңыз:

   1. Ағымдағы тарифтік жоспардың тарифтік опцияларының мәндерін өзгертіңіз.
   1. Жаңа тарифтік жоспарға өтіңіз.

      Манифестте сипатталған ресурстардың параметрлерін өзгерту сервис инстансын қайта орнату процесін іске қосады, оның барысында тек өзгертілген ресурстар жаңартылады. Егер орналастыру жүйесі ресурстарды жаңарта алмаса, ол оларды қайта жаңартуға тырысады. Қайталау әрекеттерін ескере отырып, сервис инстансының конфигурациясын жаңарту процесі 1,5 сағатқа дейін уақыт алуы мүмкін. Қайталау әрекеттерін `settings.yaml` файлында өшіруге болады (толығырақ — [settings.yaml файлы](../../tf_manifest/tf_manifest_settings#tf_manifest_settings) бөлімінде).

   <warn>

   

   Сервис инстансының конфигурациясын жаңарту кезінде орналастыру жүйесі тек өзгертілген ресурстарды жаңартады.

   

   </warn>
1. Сервисдің негізгі пайдаланушы сценарийлерін тексеріңіз.
1. Сервис инстансын жойыңыз.
1. Қажет болса, сервисдің конфигурациясына өзгерістер енгізіңіз (толығырақ — [Image-based қосымшаны жаңарту](../../../../instructions/manage-ib-apps/update-ib-app#ibservice_update) бөлімінде).

   <warn>

   

   Егер тестілеу және отладка уақытына сервисдің конфигурациясында сервис құны үшін тестілік мәндер берілген болса, оларды өңдеңіз.

   

   </warn>
1. Егер тестілеу барысында сервистік пакетке өзгерістер енгізілген болса, сервисдің ревизиясы жаңартылғанын тексеріңіз.

## Сервис инстансының логтерін қарау {params[number=1.4;position=prefix;anchor=ibservice_upload_package_log]}

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. **Қосымшалар дүкені** бөліміне өтіңіз.
1. Консольді ашыңыз және дүкенде авторизацияның JWT-токенін алыңыз:

   <tabs>
   <tablist>
   <tab>Linux (bash)</tab>
   <tab>Windows (cmd)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   curl -X POST https://cloud.vk.ru/marketplace/api/um/v1/tokens/sid \
   --cookie 'sid=<SID>'
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   curl -X POST https://cloud.vk.ru/marketplace/api/um/v1/tokens/sid ^
   --cookie "sid=<SID>"
   ```

   
   
   </tabpanel>
   </tabs>

   Мұнда `<SID>` — веб-браузердегі `sid` cookie файлының мәні.

   Командаға жауапта JWT-токен көрсетіледі.
1. Сервис инстансының логін алыңыз:

   <tabs>
   <tablist>
   <tab>Linux (bash)</tab>
   <tab>Windows (cmd)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   curl -v https://cloud.vk.ru/marketplace/api/notifications/api/v1/instance?uuid=<UUID> \
   -H 'Authorization: Bearer <JWT_TOKEN>'
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   curl -v https://cloud.vk.ru/marketplace/api/notifications/api/v1/instance?uuid=<UUID> ^
   -H "Authorization: Bearer <JWT_TOKEN>"
   ```

   
   
   </tabpanel>
   </tabs>

   Мұнда:

   * `<UUID>` — сервис инстансының идентификаторы. Мән бұлтты платформаның ЖК-нда сервис инстансы бетінде көрсетіледі — **ID** параметрі.
   * `<JWT_TOKEN>` — алдыңғы қадамда алынған авторизацияның JWT-токені.