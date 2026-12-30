


<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

`display.yaml` конфигурациялық файлы тарифтік жоспардың сіздің қосымшаңыздың [тарифтік жоспарлар матрицасында](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/about#xaas_wizard) қалай көрсетілетінін сипаттайды.

Файлдың негізгі секциялары:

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
<th class="tableblock halign-left valign-top">Форматы</th>
<th class="tableblock halign-left valign-top">Міндетті</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`pages`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік жоспарды баптау шеберінің бірінші және соңғы беттерден басқа барлық [беттерін](#wizard_pages) сипаттайды.

Параметр көрсетілмесе, баптау шебері тек автоматты түрде қалыптастырылатын беттерден тұрады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`entities`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтеленетін [VK Cloud инфрақұрылым элементтерін](#wizard_entities) сипаттайды:

* ВМ;</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> жүктеме балансировщиктері;
* сыртқы IP-мекенжайлар.

Тарифтік жоспарды баптау шеберінде осы элементтердің құны көрсетіледі. Ол VK Cloud тарифтеріне сәйкес автоматты түрде есептеледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
</tr>
</tbody>
</table>

## Массив pages {params[anchor=wizard_pages]}




















Массив тарифтік жоспар үшін конфигурациялау шеберінің беттерін сипаттайды. Әр бетте тарифтік опциялардың бір немесе бірнеше тобы көрсетіледі. Беттердің максималды саны — 5.

<warn>



Жоспардың әрбір тарифтік опциясы тек бір ғана топқа кіруі тиіс.

</warn>

`pages` массивінің параметрлері:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Конфигурациялау шебері бетінің атауы, 32 таңбадан аспайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`groups`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Конфигурациялау шеберінің нақты бетінде көрсетілетін тарифтік опциялар топтары</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`groups.name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тарифтік опциялар тобының атауы, 255 таңбадан аспайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`groups.parameters`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Топқа кіретін тарифтік опциялардың атауларының тізімі.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тізім, тізім элементі — `string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`groups.parameters.name`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Осы опцияның YAML-файлының атауымен сәйкес келетін тарифтік опцияның атауы: `<ОПЦИЯ_АТЫ>`.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

Әдепкі бойынша тарифтік жоспарды конфигурациялау шеберінде `pages` массивінде көрсетілген тарифтік опциялар топтарының (`groups`) барлығы көрсетіледі. Шарттарға байланысты топтарды көрсету немесе жасыру үшін [when құрылымы](#when_construction) пайдаланылады.









Төменде осы мысалдан алынған тарифтік жоспарды баптау шеберінің қалай көрсетілетіні берілген.

<img src="/kz/tools-for-using-services/vendor-account/reference/ib-apps-reference/assets/Wizard_IB_page.png" alt="pic1" class="pp-img--align-left" width="90%" />

## Массив entities {params[anchor=wizard_entities]}





















Массив тарифтік жоспар шеңберінде тарифтелетін VK Cloud инфрақұрылымының элементтерін сипаттайды.

<warn>



[Terraform манифесттері](/kz/tools-for-using-services/vendor-account/reference/ib-apps-reference/tf-manifest) `entities` массивіндегі инфрақұрылым элементтерінің сипаттамасын қамтуы тиіс.

</warn>

Әдепкі бойынша тарифтік жоспарды конфигурациялау шеберінде `entities` массивінде сипатталған инфрақұрылымның барлық элементтерінің құны көрсетіледі. Шарттарға байланысты инфрақұрылым құнын көрсету немесе жасыру үшін [when құрылымы](#when_construction) пайдаланылады.

`entities` массивінің жалпы параметрлері:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`entity`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инфрақұрылым элементінің түрі:

* `vm` — ВМ.
* `load_balancing` — жүктеме балансирлеуші.
* `floating_ip` — сыртқы IP-мекенжай.</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`description`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Инфрақұрылым элементінің сипаттамасы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>

**Сервисті баптау** бетін тарифтік жоспарды конфигурациялау шеберінде сипаттау мысалы:

```yaml
pages:
- name: Сервисті баптау # Бет атауы
  groups:
  - name: Сервер # Тарифтік опциялар тобының атауы
    parameters:
    - name: network # Тарифтік опция атауы
    - name: vm
    - name: az

  - name: Жүйелік диск
    parameters:
    - name: volume_size
    - name: volume_type
```








### ВМ {params[anchor=IBdisplay_vm]}






















ВМ үшін `entities` массивінің параметрлері:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`count`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ саны, `const` немесе `param` параметрімен беріледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`count.const`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`count.param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Мәні ВМ санын анықтайтын тарифтік опцияның атауы (`<ОПЦИЯ_АТЫ>`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ түрі, `const` немесе `param` параметрімен беріледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor.const`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[ВМ конфигурациясы үлгісінің ID](/kz/tools-for-using-services/cli/openstack-cli#openstack-example)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`flavor.param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ түрін сипаттайтын тарифтік опцияның атауы (`<ОПЦИЯ_АТЫ>`): `datasource.type` = `flavor`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">ВМ дисктері. Әр диск `type` және `size` секцияларымен сипатталады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Массив</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline"), егер `pages` массивінде `datasource.type` = `volume_type` түріндегі опция көрсетілсе</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks.type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск түрі, `const` немесе `param` параметрімен беріледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks.type.const`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск түрі.

Мүмкін мәндер:

* `ceph-ssd` — SSD түріндегі диск.
* `ceph-hdd` — HDD түріндегі диск.
* `high-iops` — High-IOPS SSD түріндегі диск (жоғары өнімді SSD).</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks.type.param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск түрін сипаттайтын тарифтік опцияның атауы (`<ОПЦИЯ_АТЫ>`): `datasource.type` = `volume_type`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks.size`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск өлшемі, `const` немесе `param` параметрімен беріледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks.size.const`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Диск өлшемі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`disks.size.param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Мәні диск өлшемін анықтайтын тарифтік опцияның атауы (`<ОПЦИЯ_АТЫ>`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
</tbody>
</table>

<warn>



Егер тарифтік жоспардың `pages` массивінде диск түрін сипаттайтын `datasource` түріндегі тарифтік опция пайдаланылса, ВМ сипаттамасындағы `disks` массиві міндетті болып табылады.

</warn>

Тарифтік жоспарды конфигурациялау шебері үшін ВМ сипаттамасының мысалы:

```yaml
entities:
  - entity: vm
    description: Виртуалды машина
    count:
      const: 1
    flavor:
      param: ds-flavor # Тарифтік опция атауы
    disks:
      - type:
          param: root_type
        size:
          param: root_size
      - type:
          param: data_type
        size:
          param: data_size
```







Төменде осы мысалдан алынған инфрақұрылым құны туралы ақпараттың тарифтік жоспарды баптау шеберінде қалай көрсетілетіні берілген.

<img src="/kz/tools-for-using-services/vendor-account/reference/ib-apps-reference/assets/Wizard_IB_price.png" alt="pic1" class="pp-img--align-left" width="90%" />

### Жүктеме балансировщигі {params[anchor=IBdisplay_lb]}























Жүктеме балансирлеуші үшін `entities` массивінің параметрлері:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`count`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жүктеме балансирлеушілерінің саны, `const` немесе `param` параметрімен беріледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`count.const`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Балансирлеушілер саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`count.param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Мәні балансирлеушілер санын анықтайтын тарифтік опцияның атауы (`<ОПЦИЯ_АТЫ>`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
</tbody>
</table>

Тарифтік жоспарды конфигурациялау шебері үшін жүктеме балансирлеушінің сипаттамасының мысалы:

```yaml
entities:
  - entity: load_balancing
    count:
      param: number_balancing # Тарифтік опция атауы
```






### Сыртқы IP-мекенжай {params[anchor=IBdisplay_floating_ip]}
























Сыртқы IP-мекенжай үшін `entities` массивінің параметрлері:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`count`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сыртқы IP-мекенжайлардың саны, `const` немесе `param` параметрімен беріледі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Секция</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](/kz/assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`count.const`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сыртқы IP-мекенжайлар саны</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`integer`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`count.param`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Мәні сыртқы IP-мекенжайлар санын анықтайтын тарифтік опцияның атауы (`<ОПЦИЯ_АТЫ>`)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> —</p></td>
</tr>
</tbody>
</table>

Тарифтік жоспарды конфигурациялау шебері үшін сыртқы IP-мекенжайдың сипаттамасының мысалы:

```yaml
entities:
  - entity: floating_ip
    count:
      const: 1
```





## when құрылымы {params[anchor=when_construction]}

























`when` құрылымы тарифтік жоспар шеберін көрсету кезіндегі шартты тармақталуды басқарады. Ол мыналарды қамтиды:

* Шарт түрі:

  * `when.in` — `key` және `values` параметрлерінде берілген мәндердің теңдігін тексеру. `key` мәні `values` мәндерінің кем дегенде біреуіне тең болса, шарт орындалады.
  * `when.not_in` — `key` және `values` параметрлерінде берілген мәндердің тең еместігін тексеру. `key` мәні `values` мәндерінің ешқайсысына тең болмаса, шарт орындалады.

* Өлшемшарттар. `key` және `values` параметрлерінің бірімен беріледі:

  * `param` параметрі арқылы — нақты тарифтік опцияның мәнін пайдалану үшін.
  * `const` параметрі арқылы — тіркелген мәнді пайдалану үшін.

  `key` ішінде бір мән, `values` ішінде бір немесе бірнеше мән көрсетуге болады.

YAML форматындағы `when` құрылымы:

```yaml
when:
  in: # немесе not_in
    key:
      param: <ОПЦИЯ_АТЫ> # немесе const: <МӘН>
    values:
      - const: <МӘН>
      - param: <ОПЦИЯ_АТЫ>
      ...
```
Мұндағы:

* `<ОПЦИЯ_АТЫ>` — осы опцияның YAML-файлының атауымен сәйкес келетін тарифтік опцияның атауы.
* `<МӘН>` — тіркелген мән.

<warn>



[Terraform манифестеріндегі](/kz/tools-for-using-services/vendor-account/reference/ib-apps-reference/tf-manifest) ресурстар `when` құрылымдарында берілген шарттарды ескере отырып сипатталуы тиіс.

</warn>




### when құрылымы pages массивінде {params[anchor=IBdisplay_when_in_pages]}


























`pages` массивінде `when` құрылымы тарифтік жоспарды конфигурациялау шеберінде тарифтік опциялар тобын көрсету қажет пе екенін анықтайтын шартты беру үшін пайдаланылады.

<warn>



Топтарды көрсету шарттарында иерархияның тек бірінші деңгейіне қолдау көрсетіледі. Егер топта `when` құрылымы көрсетілсе, `parameters` массивінде тізілген осы топтың тарифтік опцияларын басқа топтардағы `when` құрылымында пайдалануға болмайды.

</warn>

Бір тарифтік опция әртүрлі топтардағы `when` құрылымдарында пайдаланылуы мүмкін. Тарифтік опцияның мәніне байланысты конфигурациялау шеберінде сол немесе басқа топтар көрсетіледі.

`when` құрылымы пайдаланылғанда, мына шарттар бір мезгілде орындалса, тарифтік опциялар топтары бар бет жасырылады:

* Бір бет шеңберінде барлық топтарда `when` құрылымы бар.
* Тарифтік жоспарды конфигурациялау шеберінде осы беттегі барлық топтардың шарттары орындалмайтындай тарифтік опция мәндері берілген.

`pages` массивінде `when` құрылымын пайдалану мысалы:

```yaml
pages:
- name: Бекап баптаулары # Бет атауы
  groups:
  - name: High-frequency бекап # Тарифтік опциялар тобының атауы
    parameters:
    - name: frequency_per_day # Тарифтік опция атауы
    when:
      in:
        key:
          param: backup_method # Тарифтік опция атауы
        values:
          - const: high-frequency
```

Бұл мысалда пайдаланушы конфигурациялау шеберінде `backup_method` тарифтік опциясы үшін `high-frequency` мәнін таңдаса, `frequency_per_day` тарифтік опциясы бар `High-frequency бекап` тобы көрсетіледі. Содан кейін пайдаланушы бекап жасау жиілігін таңдай алады.

`backup_method` тарифтік опциясы:

* басқа топтардағы `when` құрылымында пайдаланылуы мүмкін;
* басқа топтың `parameters` массивінде көрсетілуі тиіс.

`frequency_per_day` тарифтік опциясы басқа топтарда пайдаланылмауы мүмкін:

* `when` құрылымында — себебі шарттар иерархиясының тек бір деңгейіне қолдау көрсетіледі;
* `parameters` ішінде — себебі бір тарифтік опция тек бір топта ғана көрсетілуі мүмкін.



### when құрылымы entities массивінде {params[anchor=IBdisplay_when_in_entities]}



























`entities` массивінде `when` құрылымы `entities` массивінде сипатталған инфрақұрылым элементінің құнын тарифтік жоспарды конфигурациялау шеберінде көрсету қажет пе екенін анықтайтын шартты беру үшін пайдаланылады.

`entities` массивінде `when` құрылымын пайдалану мысалы:

```yaml
entities:
  - entity: vm
    description: alkair_software
    when:
      in:
        key:
          param: need_install_alkair_software # Тарифтік опция атауы
        values:
          - const: true
    flavor:
      const: 6a7a0690-943a-4921-936e-2849970ccfba # ВМ түрі (CPU, RAM). Бұл мысалда 2 CPU және 3 ГБ RAM бар ВМ
    count:
      const: 1
    disks:
      - type:
          const: high-iops # Диск түрі
        size:
          const: 500 # Диск өлшемі
```

Бұл мысалда Алькаир БҚ үшін ВМ құнын көрсету баптамасы берілген. Егер пайдаланушы `need_install_alkair_software` тарифтік опциясы үшін `true` мәнін таңдаса, тарифтік жоспарды конфигурациялау шеберінде `entities.entity` элементінде сипатталған ВМ құны көрсетіледі.


<img src="/kz/tools-for-using-services/vendor-account/reference/ib-apps-reference/assets/when_entities.png" alt="pic1" class="pp-img--align-left" width="90%" />