


<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

`billing` секциясы [сервистің JSON конфигурация файлында](../../../instructions/manage-saas-apps/saas-add#service_config) келесі ақпаратты қамтиды:

* Тарифтік жоспардың құны.
* Тарифтеу үшін есепті кезеңнің ұзақтығы.
* Marketplace ресурс пайдалану туралы есептерді брокерден қаншалықты жиі сұрайтыны.
* Пайдаланылмаған бонустармен жұмыс істеу тәртібі.
* `integer` типті тарифтік опцияларды өзгерту қадамы.
* Жоспардың тарифтік опцияларының құны. Келесі ақылы тарифтік опциялар типтері қолдау көрсетіледі:

  * Сандық (`integer`, `number`). Алдын ала төлемді және кейін төлемді тарифтеу қолдау көрсетіледі.
  * Логикалық (`boolean`). Алдын ала төлемді тарифтеу қолдау көрсетіледі.

Тарифтеу типтері туралы толығырақ — [Тарифтеу](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing) бөлімінде.

<warn>



Тарифтік жоспарда алдын ала төлемді және кейін төлемді опцияларды бір уақытта пайдалануға болмайды. Кейін төлемді тарифтік опциялар тек тегін тарифтік жоспарда болуы мүмкін.

</warn>

Қолданылатын тарифтеу типі тарифтік опциялар [schemas секциясында](../schemas-section) қай жерде сипатталғанына байланысты:

* Егер опциялар `service_instance.create` және `service_instance.update` секцияларында сипатталса, алдын ала төлемді тарифтеу қолданылады.
* Егер опциялар `service_instance.resource_usages` секциясында сипатталса, кейін төлемді тарифтеу қолданылады.

`billing` секциясының құрылымы келесідей:

```json
"billing": {
            "cost": <ҚҰНЫ>,
            "billing_cycle_flat": <ЕСЕПТІК_КЕЗЕҢ>,
            "billing_cycle_step": <ТЕКСЕРУЖИІЛІГІ>,
            "refundable": <ҚАЙТарылуға_ЖАТАДЫ>,
            "options": {
              "<ОПЦИЯ_АТЫ>": {
                <БИЛЛИНГ_ОПЦИЯЛАРЫ>
                },
              ...
              }
            }
```

Мұнда:

* `<ҚҰНЫ>` — ақылы тарифтік опцияларды есептемегенде, есептік кезең үшін жоспардың құны. Marketplace орналастырылған елдің валютасында көрсетіледі. Егер жоспар тегін болса, `0` мәні көрсетіледі. Тек алдын ала төлемді тарифтеу қолдау көрсетіледі.

* (Қосымша) `<ЕСЕПТІК_КЕЗЕҢ>` — тарифтеу үшін есептік кезеңнің ұзақтығы. Тек алдын ала төлемді тарифтік жоспар үшін орнатуға болады.

  Келесі форматта көрсетіледі: `<АЙ_САНЫ> mons <КҮН_САНЫ> days`. Мысалы, `1 mons 15 days` немесе `30 days`. Айдағы `mons` күндер саны күнтізбе бойынша есептеледі, сондықтан `1 mons 0 days` және `0 mons 31 days` кезеңдері бір-біріне тең емес.

* (Қосымша) `<ТЕКСЕРУЖИІЛІГІ>` — Marketplace брокерде өңделмеген есептердің бар-жоғын тексеретін кезеңнің ұзақтығы. Толығырақ — [Тарифтеу](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_billing) бөлімінде. Тек кейін төлемді тарифтік опциялары бар тарифтік жоспар үшін орнатуға болады.

  Келесі форматта көрсетіледі: `<АЙ_САНЫ> mons <КҮН_САНЫ> days`. Мысалы, `1 mons 15 days` немесе `30 days`. Айдағы `mons` күндер саны күнтізбе бойынша есептеледі, сондықтан `1 mons 0 days` және `0 mons 31 days` кезеңдері бір-біріне тең емес.

* (Қосымша) `<ҚАЙТарылуға_ЖАТАДЫ>` — пайдаланушы тарифтік жоспарды өзгертсе немесе сервис инстансын жойса, есептік кезеңнің қалған күндері үшін ақшаны жобаның бонус шотына қайтару керек пе. Тек алдын ала төлемді тарифтік жоспар үшін көрсетуге болады. Әдепкі мәні — `true`.

  Параметр пайдаланушы тарифтік жоспарды өзгерткенде (тарифтік опцияларды өңдегенде немесе жаңасына ауысқанда) сервис үшін ақы алу күніне әсер етеді:

  * `true` — күн өзгермейді.
  * `false` — күн тарифтік жоспар өзгертілген күнге жаңартылады.

* (Қосымша) `options` секциясы ақылы тарифтік опциялардың құнын сипаттайды.
  * `<ОПЦИЯ_АТЫ>` — сервистің JSON конфигурация файлындағы тарифтік опцияның атауы.
  * `<БИЛЛИНГ_ОПЦИЯЛАРЫ>` — тарифтік опцияның құны және `integer` типті опция үшін өзгерту қадамының параметрлері. Тарифтік опцияның өзі (типі, мән параметрлері) [schemas секциясында](../schemas-section) сипатталады.

`<БИЛЛИНГ_ОПЦИЯЛАРЫ>` секциясының параметрлері опция типіне байланысты:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 18.1818%;">
<col style="width: 45.4545%;">
<col style="width: 18.1818%;">
<col style="width: 18.1819%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Форматы</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-center valign-top" colspan="4"><p class="tableblock">**Өзгерту қадамы бар `integer` типті алдын ала төлемді опция**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`base`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік жоспардың құнына кіретін тарифтік опцияның стандартты мәнін анықтайды.

Стандартты мән — бұл пайдаланушы орната алатын минималды мән.

Егер параметр орнатылмаса, стандартты мән `0` тең</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cost`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опция мәнін өзгертуге болатын қадамның құнын анықтайды. Егер `0` көрсетілсе, опцияны өзгерту тегін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float64, >= 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unit`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Опцияны өзгерту қадамының параметрлерін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">`unit` секциясының параметрлері</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unit.size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опция мәнін өзгертуге болатын қадамның өлшемін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer, > 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unit.measurement`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unit.size` параметрінде көрсетілген қадамның өлшем бірліктерін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="4"><p class="tableblock">**`boolean` алдын ала төлемді ауыстырғыш-опция**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cost`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Опцияның құнын анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float64, >= 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-center valign-top" colspan="4"><p class="tableblock">**`integer` немесе `number` типті кейін төлемді опция**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`cost`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опция бірлігінің құнын анықтайды.

<warn>



Метрикаларды жинау [pull-модель](../../../manage-apps/concepts/about#billing_pull) бойынша жүргізілсе, құн Marketplace-ке есеп беру үшін [брокер әдісінде көрсетілген](../../../instructions/manage-saas-apps/saas-add) `price` мәніне сәйкес болуы тиіс.

</warn></p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">float64, >= 0</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unit`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Опцияны өзгерту қадамының параметрлерін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top" colspan="4"><p class="tableblock">`unit` секциясының параметрлері</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unit.size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Опцияны өзгерту қадамының өлшемін анықтайды. Мән `1` тең болуы тиіс</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">integer</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`unit.measurement`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Опцияның өлшем бірліктерін анықтайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string, 255 таңбаға дейін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

<info>



Marketplace-те сервисді тестілеу мен отладкалау үшін берілетін [бонустарды](../../../instructions/manage-saas-apps/saas-add#saas_test_marketplace) тиімді пайдалану үшін, сервис жарияланғанға дейін тарифтік жоспар мен оның опцияларының тесттік құнын көрсетіңіз.

</info>

### billing секциясын сипаттау мысалдары

<details>
<summary>Өзгерту қадамы бар integer типті тегін тарифтік опциясы бар billing секциясының мысалы</summary>


```json
"billing": {
  "cost": 2000,  // Тарифтік жоспардың құны
  "options": {
    "quantity": { // JSON файлындағы опция атауы
      "base": 25, // Опцияның стандартты мәні
      "cost": 0, // Опцияны өзгерту қадамының құны
      "unit": {
        "size": 100 // Опцияны өзгерту қадамы
      }
    }
  }
}
```

Төменде осы мысалдағы тарифтік жоспардың құны мен опцияның тарифтік жоспар конфигурациялау шеберінде қалай көрсетілетіні көрсетілген. Шеберде көрсетілетін опция атауы `schemas` секциясындағы `<ОПЦИЯ_АТЫ>.description` параметрімен анықталады. Бұл мысалда `quantity.description` мәні `Жүктелетін жинақтардың көлемі` болып табылады.

* Тарифтік жоспар параметрлерінде опция үшін стандартты мән таңдалған:

  <img src="../assets/Option_int_with_user_step_prepayed4.png" alt="" class="pp-img--align-left" width="90%" />

* Тарифтік жоспар параметрлерінде опция мәні стандартты мәнмен салыстырғанда 2 қадамға ұлғайтылған:

  <img src="../assets/Option_int_with_user_step_free_SaaS1.png" alt="" class="pp-img--align-left" width="90%" />

  Жоспардың құны өзгерген жоқ, себебі опция тегін.
</details>

<details>
<summary>Өзгерту қадамы бар integer типті алдын ала төлемді тарифтік опциясы бар billing секциясының мысалы</summary>


```json
"billing": {
  "cost": 2000, // Тарифтік жоспардың құны
  "options": {
    "quantity": { // JSON файлындағы опция атауы
      "base": 25, // Опцияның стандартты мәні
      "cost": 150, // Опцияны өзгерту қадамының құны
      "unit": {
        "size": 100 // Опцияны өзгерту қадамы
      }
    }
  }
}
```

Төменде осы мысалдағы тарифтік жоспардың құны мен опцияның тарифтік жоспар конфигурациялау шеберінде қалай көрсетілетіні көрсетілген. Шеберде көрсетілетін опция атауы `schemas` секциясындағы `<ОПЦИЯ_АТЫ>.description` параметрімен анықталады. Бұл мысалда `quantity.description` мәні `Жүктелетін жинақтардың көлемі` болып табылады.

* Тарифтік жоспар параметрлерінде опция үшін стандартты мән таңдалған:

  <img src="../assets/Option_int_with_user_step_prepayed4.png" alt="" class="pp-img--align-left" width="90%" />

* Тарифтік жоспар параметрлерінде алдын ала төлемді опцияның мәні стандартты мәнмен салыстырғанда 1 қадамға ұлғайтылған:

  <img src="../assets/Option_int_with_user_step_prepayed1.png" alt="" class="pp-img--align-left" width="90%" />

  Жоспардың құны алдын ала төлемді опция қадамының бағасына өсті.
</details>

<details>
<summary>Алдын ала төлемді boolean ауыстырғыш-тарифтік опциясы бар billing секциясының мысалы</summary>


```json
"billing": {
  "cost": 2000, // Тарифтік жоспардың құны
  "options": {
    "notifications": { // JSON файлындағы опция атауы
      "cost": 50 // Опцияның құны
    }
  }
}
```

Төменде осы мысалдағы тарифтік жоспардың құны мен опцияның тарифтік жоспар конфигурациялау шеберінде қалай көрсетілетіні көрсетілген. Шеберде көрсетілетін опция атауы `schemas` секциясындағы `<ОПЦИЯ_АТЫ>.description` параметрімен анықталады. Бұл мысалда `notifications.description` мәні `Жаңа есептер туралы хабарламалар` болып табылады.

<img src="../assets/option_bool_paid.png" alt="" class="pp-img--align-left" width="90%" />
</details>

<details>
<summary>Кейін төлемді сандық тарифтік опциясы бар billing секциясының мысалы</summary>


```json
"billing": {
  "cost": 0, // Тарифтік жоспардың құны
  "options": {
    "storage": { // JSON файлындағы опция атауы
      "cost": 7,
      "unit": {
      "size": 1,
      "measurement": "ГБ"
      }
    }
  }
}
```

Келтірілген мысалда тарифтік жоспар тегін, кейін төлемді `storage` тарифтік опциясының бірлігі 1 ГБ құрайды және оның құны 7 ақша бірлігі.

Тарифтік жоспар конфигурациялау шеберінің түрі суретте келтірілген. Шеберде көрсетілетін опция атауы `schemas` секциясындағы `<ОПЦИЯ_АТЫ>.description` параметрімен анықталады. Бұл мысалда `storage.description` мәні `Кибер Бэкап Облачный өнімдері үшін ДЦ Киберпротектте сақтау` болып табылады.

<img src="../assets/Option_postpayed_billing.png" alt="" class="pp-img--align-left" width="70%" />
</details>