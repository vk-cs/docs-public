# Логтау плагині {params[number=1;position=prefix;anchor=logging-logging-plugin]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Пайдаланушы қолданбаларының логтарын Cloud Logging сервисіне жіберу `vkcloudlogs-fluent-bit-plugin` логтау плагині арқылы қосылып, бапталады. Ол [Fluent Bit](https://docs.fluentbit.io/manual) сервисі ұсынатын [Golang-плагиндеріне](https://docs.fluentbit.io/manual/development/golang-output-plugins) арналған интерфейспен жұмыс істейді.

## Плагиннің авторизация параметрлері {params[number=1.1;position=prefix;anchor=logging-auth-parameters]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 33.3333%;">
<col style="width: 33.3335%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Міндетті</th>
<th class="tableblock halign-left valign-top"> Сипаттама</th>
<th class="tableblock halign-left valign-top"> Қайдан табуға болады</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `auth_url`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Keystone сервисінің эндпоинті</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> VK Cloud [жеке кабинетінде](https://kz.cloud.vk.kz/app/any/project/keys) орналасқан Auth URL параметрі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `project_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Логтар жазылатын VK Cloud жобасының идентификаторы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> VK Cloud [жеке кабинетінде](https://kz.cloud.vk.kz/app/any/project/keys) орналасқан Project ID параметрі.

Мысал: `a1b2c3d4e5f6g7h8i9a1b2c3d4e5f6g7`

`mcs1234567890` түріндегі Project Name-пен шатастырмаңыз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `user_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Логтар кімнің атынан жазылатын болса, сол пайдаланушының ID-і</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> VK Cloud жеке кабинетінде [Есептік деректерді генерациялау](https://kz.cloud.vk.kz/app/services/monitoring/logging/settings) қойындысында жасалады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `user_name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Логтар кімнің атынан жазылатын болса, сол пайдаланушының логині</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> VK Cloud [жеке кабинетінде](https://kz.cloud.vk.kz/app/any/project/keys) орналасқан Username параметрі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `password`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Логтар кімнің атынан жазылатын болса, сол пайдаланушының құпиясөзі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `user_id` үшін құпиясөз VK Cloud жеке кабинетінде [Есептік деректерді генерациялау](https://kz.cloud.vk.kz/app/services/monitoring/logging/settings) қойындысында жасалады.

`user_name` үшін VK Cloud жеке кабинетіне кіруге арналған құпиясөз қолданылады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `key_file`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Құрамында `user_id` және `password` мәндері бар JSON файлы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> <!--- no ---!></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `internal`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Сервистердің техникалық логтарын жазу қосыла ма, соны көрсететін параметр:

* `true` — қосылған;
* `false` — өшірілген.

Әдепкі бойынша: `true`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> <!--- no ---!></p></td>
</tr>
</tbody>
</table>

Пайдаланушының есептік деректерін көрсетудің рұқсат етілген нұсқалары:

- `user_id` және `password`;
- `key_file`;
- `user_name` және `password` (мысалы, VK Cloud жеке кабинетіне кіруге арналған логиніңіз бен құпиясөзіңіз).

<warn>



Cloud Logging сервисі үшін генерацияланған аккаунттарда тек логтарды жазу құқығы бар. Сондықтан оларды пайдаланып авторизациялау қауіпсіздеу нұсқа ретінде ұсынылады.

</warn>

## Плагин конфигурациясының параметрлері {params[number=1.2;position=prefix;anchor=logging-conf-parameters]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 20%;">
<col style="width: 60%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Параметр</th>
<th class="tableblock halign-left valign-top"> Міндетті</th>
<th class="tableblock halign-left valign-top"> Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `server_host_port`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Cloud Logging сервисінің адресі (`cloudlogs.mcs.mail.ru:443`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `service_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Логтау жүйесіндегі сервис идентификаторы:

* `databases` — Cloud Databases сервисі.
* `containers` — Managed Containers сервисі.

Көрсетілмесе, `default` мәні беріледі.

Қажет болса, жеке идентификаторларыңызды [техникалық қолдау](/kz/contacts) арқылы немесе бөлімнің **Мониторинг → Логтау** баптауларындағы **Өзге ресурстар** [қойындысында](https://kz.cloud.vk.kz/app/services/monitoring/logging/settings) өзіңіз жасай аласыз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `group_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Логтар тобының идентификаторы. Әдепкі бойынша: Fluent Bit жүйесінде оқиғаға тағайындалған [Tag](https://docs.fluentbit.io/manual/concepts/key-concepts#tag) параметрінің мәні</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `group_id_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Логтар тобының идентификаторы бар параметрдің атауы. `group_id` параметрі көрсетілмесе қолданылады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `stream_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Логтар көзінің идентификаторы, мысалы, инстанс идентификаторы (`instance_id`) немесе ВМ (`vm_id`). Әдепкі бойынша: бос мән</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `stream_id_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Логтар көзінің идентификаторы бар параметрдің атауы. `stream_id` параметрі көрсетілмесе қолданылады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `message_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Әрбір лог жазбасына қосылатын хабарлама бар параметрдің атауы. Әдепкі бойынша: `message`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `level_key`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Логтау деңгейінің мәні бар параметрдің атауы. Әдепкі бойынша: `level`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `default_level`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Логтау деңгейінің мәні. `level_key` ішінде берілген атауы бар параметр көрсетілмесе қолданылады. Әдепкі бойынша: `debug`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `default_payload`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Әрбір лог жазбасының `payload` өрісіне қосылатын кілт/мән жұптары бар JSON форматындағы жол.

Мысал: `{"tag": "example", "case": 3}`

Әдепкі бойынша: бос жол</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `tls_on`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `server_host_port` адресі үшін TLS протоколы қосылған-қосылмағанын көрсететін параметр:

* `true` — қосылған;
* `false` — өшірілген.

Әдепкі бойынша: `true`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `tls_verify`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `server_host_port` адресі үшін TLS сертификатын тексеру қосылған-қосылмағанын көрсететін параметр:

* `true` — қосылған;
* `false` — өшірілген.

Әдепкі бойынша: `true`</p></td>
</tr>
</tbody>
</table>

Авторизация және конфигурация параметрлері арқылы плагинді баптау мысалдары [Плагинді орнату](../../instructions/connect-plugin#logging-connect-plugin) және [Логтау агентін басқару](../../instructions/manage-vkcloudlogs-plugin#logging-manage-plugin) бөлімдерінде келтірілген.
