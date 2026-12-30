# Деректер қабатының аудит плагині {params[number=1;position=prefix;anchor=event-log-audit-plugin]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Cloud Audit сервисінде деректер қабатының (data plane) логтарды жіберуі `vkcloudaudit-fluent-bit-plugin` журналдау плагині көмегімен қосылады және бапталады. Ол [Fluent Bit](https://docs.fluentbit.io/manual) сервисі ұсынатын [Golang-плагиндер интерфейсімен](https://docs.fluentbit.io/manual/development/golang-output-plugins) жұмыс істейді.

Деректер қабаты үшін оқиға көздерінің мысалдары:

- Kubernetes (Kubernetes auditing);
- Операциялық жүйе (auditd қызметі).

Кейбір көздерден, мысалы Kubernetes, оқиғаларды жинау аудит сервисіне бұрыннан интеграцияланған.
Басқа кез келген көздерді қоса аласыз, плагинді өз бетінше [орнатып, баптау](../../instructions/connect-plugin#event-log-connect-plugin) арқылы.

## Плагин авторизациясының параметрлері {params[number=1.1;position=prefix;anchor=event-log-auth-parameters]}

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
<th class="tableblock halign-left valign-top"> Сипаттамасы</th>
<th class="tableblock halign-left valign-top"> Қай жерде табуға болады</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `auth_type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Аутентификация түрі:

- `keystone`;
- `disabled`.

Әдепкі: `keystone`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><!--- no ---!></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `auth_url`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Keystone сервисінің эндпоинті</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [VK Cloud жеке кабинетіндегі](https://kz.cloud.vk.kz/app/any/project/keys) Auth URL параметрі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `auth_timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Қолданбаның пайдаланушы деректерін тексеру кезінде аутентификация сервисінен жауап күтетін максималды уақыты.

Әдепкі: `5s`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"><!--- no ---!></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `project_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Логтар жазылатын VK Cloud жобасының идентификаторы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [VK Cloud жеке кабинетіндегі](https://kz.cloud.vk.kz/app/any/project/keys) Project ID параметрі.

Мысал: `a1b2c3d4e5f6g7h8i9a1b2c3d4e5f6g7`

`mcs1234567890` түріндегі Project Name-мен шатастырмаңыз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `user_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Логтар жазылатын пайдаланушының ID-сы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> <!--- no ---></p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `user_name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Логтар жазылатын пайдаланушының логині</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> [VK Cloud жеке кабинетіндегі](https://kz.cloud.vk.kz/app/any/project/keys) Username параметрі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `password`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Логтар жазылатын пайдаланушының құпиясөзі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `user_name` үшін VK Cloud жеке кабинетіне кіру құпиясөзі қолданылады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `key_file`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `user_id` және `password` мәндерін қамтитын JSON-файл</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> <!--- no ---></p></td>
</tr>
</tbody>
</table>

Пайдаланушы деректемелерін көрсетудің рұқсат етілген нұсқалары:

- `user_id` және `password`;
- `key_file`;
- `user_name` және `password` (мысалы, VK Cloud жеке кабинетіне кіру үшін сіздің логиніңіз бен құпиясөзіңіз).

## Плагинді баптау параметрлері {params[number=1.2;position=prefix;anchor=event-log-conf-parameters]}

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
<th class="tableblock halign-left valign-top"> Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `server_host`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Аудит деректерін алуға арналған API эндпоинті:

- `https://kz.cloud.vk.kz/audit/c2s` — Москва аймағы үшін;
- `https://kz.cloud.vk.kz/audit/c2s` — Қазақстан аймағы үшін</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `source_id`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Аудит оқиғалары көзі идентификаторы (мысалы, Cloud Databases сервисі үшін `databases`). Пайдаланушы қояды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Сұрауды күтудің ең ұзақ уақыты. Әдепкі бойынша: `5s`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `idle_timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Белсенді емес keepalive-қосылымы жабылатын уақыт. Әдепкі бойынша: `1s`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `max_conns`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Қосылымдардың ең көп саны. Әдепкі бойынша: `512`</p></td>
</tr>
</tbody>
</table>