Төменде Terraform манифестін орналастыру жүйесімен тестілеуге арналған API әдістері сипатталған.

## Terraform манифестін орналастыру жүйесіне жүктеу {params[anchor=upload_terraform_manifest]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Сұрау Terraform манифестін орналастыру жүйесіне жүктейді.

`plans/<ЖОСПАР_АТЫ>/deployment/deploy.tf` манифестін жүктеу сұрауының параметрлері:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау әдісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`POST`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау жолы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`https://<VK_CLOUD_ХОСТЫ>/marketplace/api/infra-api/api/v1-public/hoe/config/<МАНИФЕСТ_АТЫ>`

Мұнда:

* `<VK_CLOUD_ХОСТЫ>` — VK Cloud платформасының домендік атауы (`https://cloud.vk.ru`).
* `<МАНИФЕСТ_АТЫ>` — орналастыру жүйесіндегі манифест атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау денесі (`--data-binary`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`plans/<ЖОСПАР_АТЫ>/deployment/deploy.tf` манифестінің мазмұны.

Егер тестілеу үшін провайдерлердің қосымша ресурстары қажет болса, оларды сұрау денесіне қосу керек</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<ҚАТЫНАУ_ТОКЕНІ>` — API-ға қатынау токені</p></td>
</tr>
</tbody>
</table>

Сұрау мысалы:

<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 \
-H 'x-auth-token: <ҚАТЫНАУ_ТОКЕНІ>' \
--data-binary "@deploy.tf"
```

</tabpanel>
<tabpanel>



```console
curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 ^
-H "x-auth-token: <ҚАТЫНАУ_ТОКЕНІ>" ^
--data-binary "@deploy.tf"
```

</tabpanel>
</tabs>

Жауаптың HTTP-кодтары:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Манифест жүктелді немесе жаңартылды</p></td>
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

Орналастыру жүйесінде бұрыннан бар манифест атауымен сұрау жіберілгенде, осы манифесттің конфигурациясы жаңартылады. Манифесттің бұрын жүктелген барлық конфигурациялары Terraform-ның дұрыс жұмыс істеуін қамтамасыз ету үшін орналастыру жүйесінде сақталады.

## Terraform манифестінің ағымдағы конфигурациясын тексеру {params[anchor=check_terraform_configuration]}

Сұрау сұрауда көрсетілген Terraform манифестінің ағымдағы конфигурациясын қайтарады.

Сұрау параметрлері:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау әдісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GET`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау жолы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`https://<VK_CLOUD_ХОСТЫ>/marketplace/api/infra-api/api/v1-public/hoe/config/<МАНИФЕСТ_АТЫ>`

Мұнда:

* `<VK_CLOUD_ХОСТЫ>` — VK Cloud платформасының домендік атауы (`https://cloud.vk.ru`).
* `<МАНИФЕСТ_АТЫ>` — орналастыру жүйесіндегі манифест атауы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<ҚАТЫНАУ_ТОКЕНІ>` — API-ға қатынау кілті</p></td>
</tr>
</tbody>
</table>

Сұрау мысалы:

<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 \
-H 'x-auth-token: <ҚАТЫНАУ_ТОКЕНІ>'
```

</tabpanel>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/config/test_1.0 ^
-H "x-auth-token: <ҚАТЫНАУ_ТОКЕНІ>"
```

</tabpanel>
</tabs>

Жауаптың HTTP-кодтары:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау орындалды.

Сұрауға жауап көрсетілген Terraform манифестінің ағымдағы конфигурациясын қамтиды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Авторизация қатесі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Манифест табылмады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрауды орындау қатесі</p></td>
</tr>
</tbody>
</table>

## Сервис инстансын жасау {params[anchor=create_service_instance]}

Сұрау Terraform манифестінің ағымдағы конфигурациясына сәйкес ресурстарды жасайды.

Сервис инстансын жасау сұрауының параметрлері:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау әдісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`POST`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау жолы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`https://<VK_CLOUD_ХОСТЫ>/marketplace/api/infra-api/api/v1-public/hoe/object`

Мұнда `<VK_CLOUD_ХОСТЫ>` — VK Cloud платформасының домендік атауы (`https://cloud.vk.ru`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Content-Type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`application/json`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау денесі (`--data`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Келесі параметрлер көрсетілуі тиіс:

* `uuid` — UUID4 генераторы көмегімен жасалған сервис инстансының идентификаторы.
* `config` — орналастыру жүйесіндегі манифест атауы.
* `vars` — манифесттің сыртқы кіріс айнымалылары. Тарифтік жоспарды конфигурациялау шеберінде пайдаланушының әрекеттерін имитациялау үшін мұндай айнымалылардың мәндерін сұрау денесінде орнату</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<ҚАТЫНАУ_ТОКЕНІ>` — API-ға қатынау кілті</p></td>
</tr>
</tbody>
</table>

Сұрау мысалы:

<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object \
-H "Content-Type: application/json" \
-H 'x-auth-token: <ҚАТЫНАУ_ТОКЕНІ>' \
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
-H "x-auth-token: <ҚАТЫНАУ_ТОКЕНІ>" ^
--data "{\"uuid\": \"675f6f08-XXXX-f02311f795d7\", \"config\": \"test_1.0\", \"vars\": {\"sub_network\": \"a793470c-XXXX-67af6c178c8e\", \"image_uuid\": \"163ff752-XXXX-b0001e3e65d3\", \"volume_type\": \"ceph-ssd\", \"flavor_uuid\": \"6e61564f-XXXX-08df5fd84514\"}}"
```

</tabpanel>
</tabs>

Мұнда:

* `sub_network` — ішкі желінің ID-сы.
* `image_uuid` — сервис образының ID-сы.
* `volume_type` — диск түрі.
* `flavor_uuid` — ВМ конфигурациясының шаблонының ID-сы.

Жауаптың HTTP-кодтары:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис инстансы жасалды</p></td>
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

## Сервис инстансын жою {params[anchor=delete_service_instance]}

Сұрау Terraform манифестінің орындалуы нәтижесінде жасалған сервис инстансын жояды

Сұрау параметрлері:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау әдісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`DELETE`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау жолы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`https://<VK_CLOUD_ХОСТЫ>/marketplace/api/infra-api/api/v1-public/hoe/object/<ОБЪЕКТ_UUID_СЫ>`

Мұнда:

* `<VK_CLOUD_ХОСТЫ>` — VK Cloud платформасының домендік атауы (`https://cloud.vk.ru`).
* `<ОБЪЕКТ_UUID_СЫ>` — сервис инстансын орналастыру идентификаторы. Мән [сервис инстансын жасау](#create_service_instance) сұрауындағы `uuid` параметріне сәйкес келеді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<ҚАТЫНАУ_ТОКЕНІ>` — API-ға қатынау кілті</p></td>
</tr>
</tbody>
</table>

Сұрау мысалы:

<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl -v -X DELETE https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 \
-H 'x-auth-token: <ҚАТЫНАУ_ТОКЕНІ>'
```

</tabpanel>
<tabpanel>



```console
curl -v -X DELETE https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 ^
-H "x-auth-token: <ҚАТЫНАУ_ТОКЕНІ>"
```

</tabpanel>
</tabs>

Жауаптың HTTP-кодтары:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис инстансы жойылды</p></td>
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

## Сервис инстансының күйін тексеру {params[anchor=check_instance_status]}

Сұрау сервис инстансының статусын қайтарады.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау әдісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GET`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау жолы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`https://<VK_CLOUD_ХОСТЫ>/marketplace/api/infra-api/api/v1-public/hoe/object/<ОБЪЕКТ_UUID_СЫ>`

Мұнда:

* `<VK_CLOUD_ХОСТЫ>` — VK Cloud платформасының домендік атауы (`https://cloud.vk.ru`).
* `<ОБЪЕКТ_UUID_СЫ>` — сервис инстансын орналастыру идентификаторы. Мән [сервис инстансын жасау](#create_service_instance) сұрауындағы `uuid` параметріне сәйкес келеді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<ҚАТЫНАУ_ТОКЕНІ>` — API-ға қатынау кілті</p></td>
</tr>
</tbody>
</table>

Сұрау мысалы:

<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 \
-H 'x-auth-token: <ҚАТЫНАУ_ТОКЕНІ>'
```

</tabpanel>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/hoe/object/675f6f08-XXXX-f02311f795d7 ^
-H "x-auth-token: <ҚАТЫНАУ_ТОКЕНІ>"
```

</tabpanel>
</tabs>

Жауаптың HTTP-кодтары:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау орындалды.

Сұрауға жауап сервис инстансының статусын қамтиды (`status`). Мүмкін статустар:

* `applying` — манифест орындалуда, ресурстар жасалу үстінде.
* `running` — манифест орындалды, сервис инстансы жасалды.
* `failed` — манифест қатемен аяқталды, сервис инстансы жасалмады.
* `deleted` — сервис инстансы жойылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Авторизация қатесі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис инстансының идентификаторы табылмады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрауды орындау қатесі</p></td>
</tr>
</tbody>
</table>

Сервис инстансын жойғаннан кейін орындалған сұрауға жауап мысалы:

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

Мұнда:

* `uuid` — сервис инстансын орналастыру идентификаторы.
* `target_status` — сервис инстансының мақсатты статусы (`deleted` немесе `running`).
* `vars` — манифесттің кіріс айнымалылары.
* `out` — манифесттің шығыс параметрлері.
* `status` — сервис инстансының ағымдағы статусы.
* `conf_name` — сервисді орналастырған пайдаланушының атауы.
* `conf_hash` — сервис инстансы конфигурациясының хеші.
* `pid` — сервисді орналастырған пайдаланушының жобасының идентификаторы (Project ID).
* `create_at` — сервис инстансы жасалған күн мен уақыт.
* `update_at` — сервис инстансының орналастыру жүйесімен соңғы жаңартылған күні мен уақыты.
* `full_deployed` — сервис инстансы сәтті орналастырылды ма (статус `deleted` үшін мәні `false` тең).
* `attempts` — сервис инстансын орналастыру кезінде орындалған қайталама әрекеттер саны.
* `max_attempts` — қайталама әрекеттердің максималды саны.

## Сервис инстансының логтерін көру {params[anchor=deploysystemtest_log]}

Сұрау сервис инстансының логтерін қайтарады.

Сұрау параметрлері:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау әдісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`GET`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау жолы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`https://<VK_CLOUD_ХОСТЫ>/marketplace/api/infra-api/api/v1-public/logs/instance/<ОБЪЕКТ_UUID_СЫ>`

Мұнда:

* `<VK_CLOUD_ХОСТЫ>` — VK Cloud платформасының домендік атауы (`https://cloud.vk.ru`).
* `<ОБЪЕКТ_UUID_СЫ>` — сервис инстансын орналастыру идентификаторы. Мән [сервис инстансын жасау](#create_service_instance) сұрауындағы `uuid` параметріне сәйкес келеді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`x-auth-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`<ҚАТЫНАУ_ТОКЕНІ>` — API-ға қатынау кілті</p></td>
</tr>
</tbody>
</table>

Сұрау мысалы:

<tabs>
<tablist>
<tab>Linux (bash)</tab>
<tab>Windows (cmd)</tab>
</tablist>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/logs/instance/675f6f08-XXXX-f02311f795d7 \
-H 'x-auth-token: <ҚАТЫНАУ_ТОКЕНІ>'
```

</tabpanel>
<tabpanel>



```console
curl https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/logs/instance/675f6f08-XXXX-f02311f795d7 ^
-H "x-auth-token: <ҚАТЫНАУ_ТОКЕНІ>"
```

</tabpanel>
</tabs>

Жауаптың HTTP-кодтары:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау орындалды.

Сұрауға жауаптың `message` параметрінде сервис инстансының логтері көрсетіледі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Авторизация қатесі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис инстансының идентификаторы табылмады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрауды орындау қатесі</p></td>
</tr>
</tbody>
</table>

Жауап мысалы:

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