


<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

`settings.yaml` файлы Terraform манифестінің орындалу параметрлерін қамтиды, ол сіздің қосымшаңыздың орналастырылуын сипаттайды.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 18.1818%;">
<col style="width: 45.4545%;">
<col style="width: 18.1818%;">
<col style="width: 18.1819%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Аты</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
<th class="tableblock halign-left valign-top">Әдепкі мән</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`preset`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пресет нұсқасы — Terraform манифесттеріне арналған провайдерлер жиыны. Мүмкін мәндер:

* `base_v2` — VK CS 0.5.5, iVK CS 1.0.1 бар тұрақты пресет.
* `base_v3` — VK CS 0.7.1, iVK CS 1.2.0 бар тұрақты пресет.
* `base_alpha` — қазіргі уақытта тестіленіп жатқан пресет.

Жаңа пресет нұсқалары пайда болғанда ескі нұсқалар қолдануға қолжетімді болып қалады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Соңғы тұрақты пресет</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`retry`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">
Terraform манифестінің бірінші орындалуы қатеден аяқталған жағдайда инфрақұрылымды қайта орналастыруды орындау керек пе, соны анықтайды. Қатенің мүмкін себептері:

* Манифесттегі синтаксистік немесе логикалық қателер.
* Бұлтты платформаға қолжетімділік жоқ.
* [Мониторинг]() барысында `health check` алынбады.
* Скрипттердің орындалуы қатеден аяқталды.

Мүмкін мәндер:

* `yes` — инфрақұрылымды қайта орналастыру әрекеттерін қосу.
* `no` — инфрақұрылымды қайта орналастыру әрекеттерін өшіру</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](/kz/assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`yes`</p></td>
</tr>
</tbody>
</table>

`settings.yaml` файлының мысалы:

```yaml
preset: base_v3
retry: no
```