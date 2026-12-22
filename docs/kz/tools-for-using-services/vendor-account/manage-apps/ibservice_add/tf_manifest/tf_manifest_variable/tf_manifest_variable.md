# Ресурстар конфигурациясына арналған кіріс айнымалылары {params[number=1;position=prefix;anchor=tf_manifest_variable]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Ресурстар конфигурациясына арналған кіріс айнымалыларын сипаттаңыз. Айнымалыларды шартты түрде [1 кестеде](#tab_tf_variables) келтірілген топтарға бөлуге болады.

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_tf_variables" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">1 кесте — Terraform айнымалылары</div>
<div class="pp-caption-block__content">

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
<td class="tableblock halign-left valign-top"><p class="tableblock">
Брокерден алынған деректерді пайдалануға мүмкіндік беретін айнымалылар.

Келесі айнымалылар қолдау көрсетіледі:

* `instance_uuid` — сервисдің орналастыру идентификаторы. iVK CS провайдерінің ресурстарының көпшілігін сипаттауда қолданылады.
* `email` — сервисті қосқан пайдаланушының email атауы.

Мұндай айнымалыларды манифестте жариялағанда, олардың мәнін Terraform автоматты түрде алады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">string</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сыртқы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тарифтік жоспарды конфигурациялау шеберінде бапталатын тарифтік опциялардың мәндерін беруге мүмкіндік беретін айнымалылар.

Айнымалының атауы тарифтік опцияның YAML-файлының атауына сәйкес болуы тиіс.

Манифестте мұндай айнымалыны жариялаудан бөлек, ол мыналарда көрсетілуі тиіс:

* Өз YAML-файлында тарифтік опция ретінде сипатталған.
* Тарифтік жоспарда көрсетілген (`plans/<PLAN_NAME>/plan.yaml` файлы).
* Тарифтік жоспарды конфигурациялау шеберінде көрсетілген (`plans/<PLAN_NAME>/display.yaml` файлы).

Сыртқы айнымалы үшін әдепкі мәнді беруге болады. Ол сыртқы мәнді алу мүмкін болмағанда қолданылады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">number, string, boolean</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жергілікті</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Тек манифестте қолданылатын айнымалылар. Айнымалыны жариялағанда `default` аргументінде мәнді көрсетіңіз</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Terraform қолдайтын түрлер</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<warn>



Айнымалыны жариялағанда `type` параметрінде түрін көрсетіңіз.

</warn>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Арнайы айнымалыларды жариялау мысалы</div>
<div class="pp-caption-block__content">

```hcl

# Сервисдің орналастыру идентификаторы
variable "instance_uuid" {
  type    = string
}

# Пайдаланушының email атауы
variable "email" {
  type    = string
}
```

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">Сыртқы және жергілікті айнымалыларды жариялау мысалы</div>
<div class="pp-caption-block__content">

```hcl

# ВМ жасалатын виртуалды желінің атауы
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

</div>
</div>

Кіріс айнымалыларын сипаттағанда `locals` блоктарын пайдалануға болады. Олардың көмегімен есептеулерді, соның ішінде басқа жарияланған айнымалылар негізіндегі есептеулерді қолдана отырып, айнымалыларды беруге болады.