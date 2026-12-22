#  settings.yaml файлы {params[number=1;position=prefix;anchor=tf_manifest_settings]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

`settings.yaml` файлында [1 кестеде](#tab_setting) келтірілген параметрлерді көрсетіңіз.

<info>



Егер сервистік пакетте `settings.yaml` файлы болмаса, Terraform манифесттеріне параметрлердің әдепкі мәндері қолданылады.

</info>

<div class="pp-caption-block pp-caption-block--right pp-caption-block--above">
<div id="tab_setting" class="pp-caption-block__anchor"></div>
<div class="pp-caption pp-caption--right pp-caption--above">1 кесте — settings.yaml файлындағы параметрлер</div>
<div class="pp-caption-block__content">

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
<th class="tableblock halign-left valign-top">Міндетті</th>
<th class="tableblock halign-left valign-top">Әдепкі мәні</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">preset</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Пресет нұсқасы — Terraform манифесттеріне арналған провайдерлер жиынтығы. Мүмкін мәндер:

* `base_v2` — VK CS 0.5.5, iVK CS 1.0.1 бар тұрақты пресет.
* `base_v3` — VK CS 0.7.1, iVK CS 1.2.0 бар тұрақты пресет.
* `base_alpha` — қазіргі уақытта тестіленіп жатқан пресет.

Жаңа пресет нұсқалары пайда болғанда, ескі нұсқаларды пайдалану мүмкіндігі сақталады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Соңғы тұрақты пресет</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">retry</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Алғашқы Terraform манифестінің орындалуы қатеге ұшыраған жағдайда инфрақұрылымды қайта орналастыру қажет пе екенін анықтайды. Қатенің мүмкін себептері:

* Манифесттегі синтаксистік немесе логикалық қателер.
* Бұлтты платформаға қолжетімділік жоқ.
* Мониторинг барысында `health check` алынбады (толығырақ — [Мониторинг](../tf_manifest_monitoring/#tf_manifest_monitoring) бөлімінде).
* Скрипттердің орындалуы қатеге ұшырады.

Мүмкін мәндер:

* `yes` — инфрақұрылымды қайта орналастыру әрекеттерін қосу.
* `no` — инфрақұрылымды қайта орналастыру әрекеттерін өшіру</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`yes`</p></td>
</tr>
</tbody>
</table>

</div>
</div>

<div class="pp-caption-block pp-caption-block--left pp-caption-block--above">
<div class="pp-caption pp-caption--left pp-caption--above">`settings.yaml` файлының мысалы</div>
<div class="pp-caption-block__content">

```yaml
preset: base_v3
retry: no
```

</div>
</div>