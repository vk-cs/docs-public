# image-based қолданбасын архивке көшіру {params[number=1;position=prefix;anchor=archive]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Архивке test атаулар кеңістігінде орналастырылған image-based қолданбасының нақты ревизиясы көшіріледі.

Архивке көшірілген сервис ревизиясы Marketplace каталогында көрсетілмейді.

Сервис ревизиясы архивке көшірілгенге дейін жасалған сервис инстанстары пайдаланушыға қолжетімді болып қалады, бірақ оларды жаңарту мүмкін емес (тарифтік жоспарды немесе опцияларды өзгерту).

Сервис ревизиясын архивке көшіру үшін:

<tabs>
<tablist>
<tab>Жеткізуші кабинеті</tab>
<tab>Infra API</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. **Қолданбалар дүкені** бөлімінде **Жеткізуші кабинетіне өту** батырмасын басыңыз.
1. **Сервистерді басқару** қойындысына өтіңіз.
1. Тізімнен қажетті сервисті таңдаңыз.
1. Қажетті ревизия үшін ![ ](/kz/assets/more-icon.svg "inline") белгішесін басып, **Архивтеу** тармағын таңдаңыз.
1. **Архивтеу** батырмасын басу арқылы операцияны растаңыз.

Тізімде таңдалған ревизия үшін `Архив` мәртебесі көрсетіледі.

</tabpanel>
<tabpanel>



[1 кестеде](#tab_service_archiving) келтірілген параметрлермен сұрауды орындаңыз.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_service_archiving" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 1 — Сервисті архивтеуге арналған сұрау параметрлері</div>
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
`https://<CLOUD_HOST>/marketplace/api/infra-api/api/v1-public/product/archive`

Мұнда `<CLOUD_HOST>` — `https://cloud.vk.com` бұлттық платформасының домендік атауы</p></td>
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
Сұрау денесінде сервистер тізімі беріледі.

Әрбір сервис үшін келесі параметрлерді көрсетіңіз:

* `id` — UUID4 пішіміндегі сервис ID-і.
* `revision` — сервис ревизиясы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`x-service-token`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
`<SERVICE_TOKEN>` — сервистік кілт</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Сервисті архивтеуге арналған сұрау мысалы</div>
<div class="pp-caption-block__content">

```console
$ curl -v -X POST https://cloud.vk.com/marketplace/api/infra-api/api/v1-public/product/archive -H "Content-Type: application/json" -H "x-service-token: $token" --data '{
  "services": [
    {
      "id": "b27ee400-b045-43eb-8a7d-db48c280ba16",
      "revision": "v.1.1"
    }
  ]
}'
```

</div>
</div>

Жауаптың HTTP-кодтары [2 кестеде](#tab_http_response_codes1) келтірілген.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_http_response_codes1" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">Кесте 2 — Жауаптың HTTP-кодтары</div>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">204</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис архивке көшірілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">400, 500</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрауды орындау қатесі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">401</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Авторландыру қатесі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">404</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис табылмады</p></td>
</tr>
</tbody>
</table>

</div>
</div>

</tabpanel>
</tabs>
