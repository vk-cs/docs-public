# Image-based қосымшаны архивке түсіру {params[number=1;position=prefix;anchor=archive]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Архивке тесттік кеңістік-атында (namespace) орналасқан image-based қосымшаның нақты бір ревизиясы түсіріледі.

Архивке түсірілген сервис ревизиясы Marketplace каталогінде енді көрінбейді.

Сервис ревизиясы архивке түсірілгенге дейін жасалған сервис инстанстары пайдаланушыға қолжетімді күйінде қалады, бірақ оларды жаңартуға (тарифтік жоспарды немесе опцияларды өзгертуге) болмайды.

Сервис ревизиясын архивке түсіру үшін:

<tabs>
<tablist>
<tab>Жеткізуші кабинеті</tab>
<tab>Infra API</tab>
</tablist>
<tabpanel>



1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. **Қосымшалар дүкені** бөлімінде **Жеткізуші кабинетіне өту** түймесін басыңыз.
1. **Сервистерді басқару** қойындысына өтіңіз.
1. Тізімнен қажетті сервисті таңдаңыз.
1. Қажетті ревизия үшін ![ ](/kz/assets/more-icon.svg "inline") түймесін басып, **Архивке түсіру** тармағын таңдаңыз.
1. Операцияны **Архивке түсіру** түймесін басып растаңыз.

Таңдалған ревизия үшін тізімде `Архив` статусы көрсетіледі.

</tabpanel>
<tabpanel>


Келесі параметрлермен сұрау орындаңыз:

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

Мұнда `<CLOUD_HOST>` — `https://cloud.vk.ru` бұлтты платформасының домендік атауы</p></td>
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

* `id` — UUID4 форматындағы сервис ID-сы.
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

Сервисті архивке түсіру сұрауының мысалы:

```console
$ curl -v -X POST https://cloud.vk.ru/marketplace/api/infra-api/api/v1-public/product/archive \
-H "Content-Type: application/json" \
-H "x-service-token: $token" \
--data '{
  "services": [
    {
      "id": "b27ee400-b045-43eb-8a7d-db48c280ba16",
      "revision": "v.1.1"
    }
  ]
}'
```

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
<td class="tableblock halign-left valign-top"><p class="tableblock">204</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис архивке түсірілді</p></td>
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
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис табылмады</p></td>
</tr>
</tbody>
</table>

</tabpanel>
</tabs>