# Манифесттерді жүйеорталықтау жүйесімен тесттеу {params[number=1;position=prefix;anchor=ibservice_upload_deploysystemtest]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Terraform манифесттерін жергілікті тесттеуден кейін және сервистік пакетті дүкенге жүктемес бұрын `plans/<PLAN_NAME>/deployment/deploy.tf` манифесттерін жүйеорталықтау жүйесімен тесттеу ұсынылады. Бұл сипатталған барлық ресурстарды жүйеорталықтау жүйесі жасай алатынына көз жеткізуге мүмкіндік береді.

<warn>



Жүйеорталықтау жүйесімен тесттеуден бұрын OpenStack PID жеткізушілер тізіміне енгізілгеніне көз жеткізіңіз (толығырақ — [Дайындық операциялар](../ibservice_upload_prepare#ibservice_upload_prepare) бөлімінде).

</warn>

Тесттеу барысында қажет болады:

* API-ға қолжетімділік кілті. Кілт бұлт платформасының ЖК-да жобаның баптаулар бетінде көрсетіледі (API арқылы қолжетімділік туралы ақпарат бар қойынды).
* Бұлт платформасының домендік атауы — `https://cloud.vk.ru`.

Terraform манифестін жүйеорталықтау жүйесімен тесттеу үшін:

1. Бұлт платформасының ЖК-да екіфакторлы аутентификацияны (2FA) және API арқылы қолжетімділікті қосыңыз (толығырақ — [2FA басқару](/kz/access/iam/instructions/manage-2fa) бөлімінде).
1. API-сұрауларды орындаңыз:

   1. Манифестті жүйеорталықтау жүйесіне жүктеңіз.
   1. Жүктелген манифесттің ағымдағы конфигурациясын тексеріңіз.
   1. Сервистің инстансын жасаңыз.
   1. Сервистің инстансын жойыңыз.

   API-сұраулардың параметрлері келесі бөлімдерде сипатталған.

<info>



Сервистің инстансын жасау барысында, жасаудан кейін және жоюдан кейін оның күйін тексеріңіз. Сервистің инстансының статусы `failed` болса, қатенің логын қараңыз (толығырақ — [Сервистің инстансының логтарды қарау](#deploysystemtest_log) бөлімінде).

</info>

## Terraform манифестін жүйеорталықтау жүйесіне жүктеу {params[number=1.1;position=prefix;anchor=upload_terraform_manifest]}

`plans/<PLAN_NAME>/deployment/deploy.tf` манифестін жүйеорталықтау жүйесіне жүктеу үшін [1 кестеде](#tab_request_params) келтірілген параметрлері бар сұрауды орындаңыз.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_request_params" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">1 кесте — Манифестті жүктеуге арналған сұрау параметрлері</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Мәні</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау әдісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`POST`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау жолы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/hoe/config/<MANIFEST_NAME>`

Мұнда:

* `<CLOUD_HOST>` — бұлт платформасының домендік атауы.
* `<MANIFEST_NAME>` — манифест атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау денесі (`--data-binary`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`plans/<PLAN_NAME>/deployment/deploy.tf` манифестінің мазмұны.

Егер тесттеу үшін жеткізушілердің қосымша ресурстары қажет болса, оларды сұрау денесіне қосыңыз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<AUTH_TOKEN>` — API-ға қолжетімділік кілті</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Манифестті жүктеуге арналған сұрау мысалы</div>
<div class="pp-caption-block__content">


<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 \
-H 'x-auth-token: <AUTH_TOKEN>' \
--data-binary "@deploy.tf"
```

</tabpanel>
<tabpanel>



```console
curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 ^
-H "x-auth-token: <AUTH_TOKEN>" ^
--data-binary "@deploy.tf"
```

</tabpanel>
</tabs>


</div>
</div>

Жауаптың HTTP-кодтары [2 кестеде](#tab_http_codes) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_codes" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">2 кесте — Жауаптың HTTP-кодтары</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">201</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Манифест жүктелген немесе жаңартылған</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">400, 500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрауды орындау қатесі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Авторизация қатесі</p></td>
</tr>
</tbody>
</table>

</div>
</div>

Жүйеорталықтау жүйесінде бұрыннан бар манифест атауымен сұрау жіберілгенде, осы манифестің конфигурациясы жаңартылады.

Манифесттер бір пайдаланушы аккаунты шегінде жүктеледі.

Бұрын жүктелген манифест конфигурацияларының барлығы Terraform дұрыс жұмыс істеуін қамтамасыз ету үшін жүйеорталықтау жүйесінде сақталады. Сервистің инстансы манифесттің ағымдағы конфигурациясымен орналастырылады, оны `/hoe/config/<MANIFEST_NAME>` GET-сұрауы арқылы көруге болады (толығырақ — [Terraform манифестінің ағымдағы конфигурациясын тексеру](#check_terraform_configuration) бөлімінде).

## Terraform манифестінің ағымдағы конфигурациясын тексеру {params[number=1.2;position=prefix;anchor=check_terraform_configuration]}

Жүйеорталықтау жүйесінде орналасқан Terraform манифестінің ағымдағы конфигурациясын тексеру үшін [3 кестеде](#tab_check_terraform_configuration) келтірілген параметрлері бар сұрауды орындаңыз.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_check_terraform_configuration" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">3 кесте — Манифесттің ағымдағы конфигурациясын тексеру сұрауының параметрлері</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Мәні</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау әдісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`GET`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау жолы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/hoe/config/<MANIFEST_NAME>`

Мұнда:

* `<CLOUD_HOST>` — бұлт платформасының домендік атауы.
* `<MANIFEST_NAME>` — манифест атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<AUTH_TOKEN>` — API-ға қолжетімділік кілті</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Манифесттің ағымдағы конфигурациясын тексеру сұрауының мысалы</div>
<div class="pp-caption-block__content">


<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 \
-H 'x-auth-token: <AUTH_TOKEN>'
```

</tabpanel>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 ^
-H "x-auth-token: <AUTH_TOKEN>"
```

</tabpanel>
</tabs>


</div>
</div>

Жауаптың HTTP-кодтары [4 кестеде](#tab_http_codes_after_check) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_codes_after_check" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">4 кесте — Жауаптың HTTP-кодтары</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау орындалды.

Сұрауға жауап көрсетілген Terraform манифестінің ағымдағы конфигурациясын қамтиды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Авторизация қатесі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Манифест табылмады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрауды орындау қатесі</p></td>
</tr>
</tbody>
</table>

</div>
</div>

## Сервистің инстансын жасау {params[number=1.3;position=prefix;anchor=create_service_instance]}

Сервистің инстансын жасау үшін [5 кестеде](#tab_create_service_instance) келтірілген параметрлері бар сұрауды орындаңыз. Terraform манифестінің ағымдағы конфигурациясының ресурстары жасалады.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_create_service_instance" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">5 кесте — Сервистің инстансын жасау сұрауының параметрлері</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Мәні</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау әдісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`POST`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау жолы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/hoe/object`

Мұнда `<CLOUD_HOST>` — бұлт платформасының домендік атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`Content-Type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`application/json`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау денесі (`--data`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Келесі параметрлерді көрсетіңіз:

* `uuid` — UUID4 генераторымен жасалған сервистің инстансының идентификаторы.
* `config` — манифест атауы.
* `vars` — манифесттің сыртқы кіріс айнымалылары. Мұндай айнымалыларға мәндерді сұрау денесінде беру тарифтік жоспарды конфигурациялау шеберінде пайдаланушының әрекеттерін имитациялайды.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<AUTH_TOKEN>` — API-ға қолжетімділік кілті</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Сервистің инстансын жасау сұрауының мысалы</div>
<div class="pp-caption-block__content">


<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object \
-H "Content-Type: application/json" \
-H 'x-auth-token: <AUTH_TOKEN>' \
--data '{
  "uuid": "675f6f08-XXXX-f02311f795d7",
  "config": "test_1.0",
  "vars": {
    "sub_network": "a793470c-XXXX-67af6c178c8e",
    "image_uuid": "163ff752-XXXX-b0001e3e65d3",
    "volume_type": "ceph-ssd",
    "flavor_uuid": "6e61564f-XXXX-08df5fd84514"
  }
  }'
```

</tabpanel>
<tabpanel>



```console
curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object ^
-H "Content-Type: application/json" ^
-H "x-auth-token: <AUTH_TOKEN>" ^
--data "{\"uuid\": \"675f6f08-XXXX-f02311f795d7\", \"config\": \"test_1.0\", \"vars\": {\"sub_network\": \"a793470c-XXXX-67af6c178c8e\", \"image_uuid\": \"163ff752-XXXX-b0001e3e65d3\", \"volume_type\": \"ceph-ssd\", \"flavor_uuid\": \"6e61564f-XXXX-08df5fd84514\"}}"
```

</tabpanel>
</tabs>

Мұнда:

* `sub_network` — подсеть ID-сы.
* `image_uuid` — сервистің бейнесінің ID-сы.
* `volume_type` — диск түрі.
* `flavor_uuid` — ВМ конфигурациясының үлгісінің ID-сы.


</div>
</div>

Жауаптың HTTP-кодтары [6 кестеде](#tab_http_codes_after_create) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_codes_after_create" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">6 кесте — Жауаптың HTTP-кодтары</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">201</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервистің инстансы жасалған</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">400, 500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрауды орындау қатесі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Авторизация қатесі</p></td>
</tr>
</tbody>
</table>

</div>
</div>

## Сервистің инстансын жою {params[number=1.4;position=prefix;anchor=delete_service_instance]}

Terraform манифестін орындау нәтижесінде жасалған сервистің инстансын жою үшін [7 кестеде](#tab_delete_service_instance) келтірілген параметрлері бар сұрауды орындаңыз.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_delete_service_instance" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">7 кесте — Сервистің инстансын жою сұрауының параметрлері</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Мәні</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау әдісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау жолы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/hoe/object/<OBJECT_UUID>`

Мұнда:

* `<CLOUD_HOST>` — бұлт платформасының домендік атауы.
* `<OBJECT_UUID>` — сервистің инстансын орналастыру идентификаторы. Мән сервистің инстансын орналастыру сұрауындағы `uuid` параметріне сәйкес келеді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<AUTH_TOKEN>` — API-ға қолжетімділік кілті</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Сервистің инстансын жою сұрауының мысалы</div>
<div class="pp-caption-block__content">


<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl -v -X DELETE https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 \
-H 'x-auth-token: <AUTH_TOKEN>'
```

</tabpanel>
<tabpanel>



```console
curl -v -X DELETE https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 ^
-H "x-auth-token: <AUTH_TOKEN>"
```

</tabpanel>
</tabs>


</div>
</div>

Жауаптың HTTP-кодтары [8 кестеде](#tab_http_codes_after_delete) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_codes_after_delete" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">8 кесте — Жауаптың HTTP-кодтары</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">201</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервистің инстансы жойылған</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">400, 500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрауды орындау қатесі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Авторизация қатесі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Манифест табылмады</p></td>
</tr>
</tbody>
</table>

</div>
</div>

## Сервистің инстансының күйін тексеру {params[number=1.5;position=prefix;anchor=check_instance_status]}

Сервистің инстансының күйін тексеру үшін [9 кестеде](#tab_check_instance_status) келтірілген параметрлері бар сұрауды орындаңыз.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_check_instance_status" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">9 кесте — Сервистің инстансының күйін тексеру сұрауының параметрлері</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Мәні</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау әдісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`GET`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау жолы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/hoe/object/<OBJECT_UUID>`

Мұнда:

* `<CLOUD_HOST>` — бұлт платформасының домендік атауы.
* `<OBJECT_UUID>` — сервистің инстансын орналастыру идентификаторы. Мән сервистің инстансын орналастыру сұрауындағы `uuid` параметріне сәйкес келеді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<AUTH_TOKEN>` — API-ға қолжетімділік кілті</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Сервистің инстансының күйін тексеру сұрауының мысалы</div>
<div class="pp-caption-block__content">


<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 \
-H 'x-auth-token: <AUTH_TOKEN>'
```

</tabpanel>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 ^
-H "x-auth-token: <AUTH_TOKEN>"
```

</tabpanel>
</tabs>


</div>
</div>

Жауаптың HTTP-кодтары [10 кестеде](#tab_http_codes_status) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_codes_status" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">10 кесте — Жауаптың HTTP-кодтары</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау орындалды.

Сұрауға жауап сервистің инстансының статусын қамтиды (`status`). Мүмкін статустар:

* `applying` — манифест орындалуда, ресурстар жасалу үдерісінде.
* `running` — манифест орындалған, сервистің инстансы жасалған.
* `failed` — манифест қатемен аяқталған, сервистің инстансы жасалмаған.
* `deleted` — сервистің инстансы жойылған</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Авторизация қатесі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервистің инстансының идентификаторы табылмады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрауды орындау қатесі</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Сервистің инстансын жойғаннан кейін орындалған сұрауға жауаптың мысалы</div>
<div class="pp-caption-block__content">

```yaml
{
    "uuid": "675f6f08-XXXX-f02311f795d7",
    "target_status": "deleted",
    "vars": {},
    "out": "{}",
    "status": "deleted",
    "conf_name": "user@vk.team",
    "conf_hash": "75587baeXXXX",
    "pid": "b66dde3dXXXX",
    "create_at": "2023-04-26T13:57:54.849565Z",
    "update_at": "2023-04-26T14:02:42.667399Z",
    "full_deployed": false,
    "attempts": 0,
    "max_attempts": 15
}
```

</div>
</div>

Мұнда:

* `uuid` — сервистің инстансын орналастыру идентификаторы.
* `target_status` — сервистің инстансының мақсатты статусы (`deleted` немесе `running`).
* `vars` — манифесттің кіріс айнымалылары.
* `out` — манифесттің шығыс параметрлері.
* `status` — сервистің инстансының ағымдағы статусы.
* `conf_name` — сервисті орналастырған пайдаланушының атауы.
* `conf_hash` — сервистің инстансы конфигурациясының хеші.
* `pid` — сервисті орналастырған пайдаланушы жобасының идентификаторы (OpenStack PID).
* `create_at` — сервистің инстансы жасалған күн мен уақыт.
* `update_at` — сервистің инстансын жүйеорталықтау жүйесі соңғы жаңартқан күн мен уақыт.
* `full_deployed` — сервистің инстансы сәтті орналастырылды ма (`deleted` статусы үшін мән `false` тең).
* `attempts` — сервистің инстансын орналастыру кезінде орындалған қайталап күш жұмсау саны.
* `max_attempts` — қайталап күш жұмсаудың максималды саны.

## Сервистің инстансының логтарды қарау {params[number=1.6;position=prefix;anchor=deploysystemtest_log]}

Сервистің инстансының логын қарау үшін [11 кестеде](#tab_log_request) келтірілген параметрлері бар сұрауды орындаңыз.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_log_request" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">11 кесте — Сервистің инстансының логын шығару сұрауының параметрлері</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Мәні</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау әдісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`GET`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау жолы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/logs/instance/<OBJECT_UUID>`

Мұнда:

* `<CLOUD_HOST>` — бұлт платформасының домендік атауы.
* `<OBJECT_UUID>` — сервистің инстансын орналастыру идентификаторы. Мән сервистің инстансын орналастыру сұрауындағы `uuid` параметріне сәйкес келеді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<AUTH_TOKEN>` — API-ға қолжетімділік кілті</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Сервистің инстансының логын шығару сұрауының мысалы</div>
<div class="pp-caption-block__content">


<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/logs/instance/675f6f08-XXXX-f02311f795d7 \
-H 'x-auth-token: <AUTH_TOKEN>'
```

</tabpanel>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/logs/instance/675f6f08-XXXX-f02311f795d7 ^
-H "x-auth-token: <AUTH_TOKEN>"
```

</tabpanel>
</tabs>


</div>
</div>

Жауаптың HTTP-кодтары [12 кестеде](#tab_http_codes_log) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_codes_log" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">12 кесте — Жауаптың HTTP-кодтары</div>
<div class="pp-caption-block__content">

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрау орындалды.

Сұрауға жауапта `message` параметрінде сервистің инстансының логтары көрсетіледі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Авторизация қатесі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сервистің инстансының идентификаторы табылмады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Сұрауды орындау қатесі</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Сұрауға жауаптың мысалы</div>
<div class="pp-caption-block__content">

```yaml
[
  {
    "message": " Apply complete! Resources: 1 added, 0 changed, 0 destroyed. ",
    "src": "terraform",
    "level": "debug",
    "created_at": "2024-05-30T08:32:24Z",
    "uuid": "675f6f08-XXXX-f02311f795d7",
    "broker_id": ""
  }
]
```

</div>
</div>

## Агенттің жұмыс логтары мен нәтижелерін қарау {params[number=1.7;position=prefix;anchor=agent_log]}

Агенттің жұмыс логтары мен нәтижелерін қарау үшін:

1. Агент орнатылған ВМ-ге қашықтан қолжетімділік протоколы арқылы қосылыңыз (толығырақ — [ВМ-ге қосылу](/kz/computing/iaas/instructions/vm/vm-connect) бөлімінде) немесе бұлт платформасының ЖК-дағы VNC-консолі көмегімен.

   <info>

   

   Агент орнатылған ВМ-нің атауы `plans/<PLAN_NAME>/deployment/deploy.tf` манифестіндегі `ivkcs_agent_init` немесе `ivkcs_user_data` ресурсында берілген.

   

   </info>
1. Логтарды қарау үшін `journalctl -u sower` командасын орындаңыз.
1. Нәтижелерді қарау үшін `/etc/sower/result` директориясына өтіңіз.