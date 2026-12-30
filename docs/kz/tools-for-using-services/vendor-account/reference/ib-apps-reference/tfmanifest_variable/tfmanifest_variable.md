


<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Сервис ресурстарының конфигурациясына арналған кіріс айнымалылары шартты түрде арнайы, сыртқы және жергілікті болып бөлінеді.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 22.2222%;">
<col style="width: 55.5555%;">
<col style="width: 22.2223%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Топ</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Мүмкін түрлері</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Арнайы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Брокерден алынған деректерді пайдалануға мүмкіндік беретін айнымалылар.

Мынадай айнымалылар қолдау көрсетіледі:

* `instance_uuid` — сервистің орналастыру идентификаторы. iVK CS провайдерінің көпшілік ресурстарын сипаттауда қолданылады.
* `email` — сервисті қосқан пайдаланушының email.

Мұндай айнымалыларды манифесте жариялағанда, олардың мәнін Terraform автоматты түрде алады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сыртқы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік жоспарды конфигурациялау шеберінде бапталатын тарифтік опциялардың мәндерін орнатуға мүмкіндік беретін айнымалылар.

Айнымалының аты тарифтік опция YAML-файлының атына сәйкес болуы тиіс.

Манифесте жариялаудан бөлек, мұндай айнымалы:

* Өз YAML-файлында тарифтік опция ретінде сипатталған болуы тиіс.
* Тарифтік жоспарда көрсетілген болуы тиіс (`plans/<ЖОСПАР_АТЫ>/plan.yaml` файлы).
* Тарифтік жоспарды конфигурациялау шеберінде көрсетілген болуы тиіс (`plans/<ЖОСПАР_АТЫ>/display.yaml` файлы).

Сыртқы айнымалыға әдепкі мән орнатуға болады. Ол сыртқы мәнді алу мүмкін болмаған жағдайда қолданылады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`number`, `string`, `boolean`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жергілікті</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тек манифесте қолданылатын айнымалылар. Айнымалының мәні оны `default` аргументінде жариялағанда орнатылады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Terraform қолдайтын кез келген түрлер</p></td>
</tr>
</tbody>
</table>

<warn>



Айнымалының түрі оны `type` параметрінде жариялағанда көрсетілуі тиіс.

</warn>

Арнайы айнымалыларды жариялау мысалы:

```hcl

# Сервистің орналастыру идентификаторы
variable "instance_uuid" {
  type    = string
}

# Пайдаланушының email
variable "email" {
  type    = string
}
```

Сыртқы және жергілікті айнымалыларды жариялау мысалы:

```hcl

# ВМ жасалатын виртуалды желінің аты
variable "sub_network" {
  type    = string
  default = "test-net"
}

# ВМ үшін CPU саны
variable "flavor_vcpus" {
  type    = number
  default = 2
}
```

Кіріс айнымалыларын сипаттағанда `locals` блоктарын пайдалануға болады. Олар айнымалылардың мәндерін оларды жариялағанда, соның ішінде басқа жарияланған айнымалылардың мәндері арқылы есептеуге мүмкіндік береді. Мысал: [жергілікті айнымалы көмегімен хост атауын көрсету](../../../manage-apps/ivkcs/ivkcs_resources/ivkcs_agent_init#if-hosts-names-examples).