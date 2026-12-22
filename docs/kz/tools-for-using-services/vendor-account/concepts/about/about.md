


<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Шешім ұсынушылар — бұл VK Cloud ортасында орналастыруға арналған дайын бағдарламалық өнімдер мен қызметтер ұсынатын компаниялар және әзірлеушілер.

VK Cloud *Жеткізуші кабинеті* — [қосымшалар дүкеніндегі](/kz/applications-and-services/marketplace/concepts/about) қызмет жеткізушілеріне арналған бөлек құрал, ол мыналарды жасауға мүмкіндік береді:

* жаңа қызметтер қосуды;
* бар қызметтерді жаңартуды;
* қызметтерді мұрағатқа жылжытуды;
* негізгі метрикалар бойынша статистиканы қарауды;
* қызметтерді пайдалану туралы есептерді жүктеуді.

Жеткізуші үшін аталған мүмкіндіктерге қолжетімділік [рөлдік модельмен](#xaas_vendor_roles) анықталған.

Жеткізуші кабинеті арқылы қосылған қызметтер бұлттық платформаның жеке кабинетындағы **Қосымшалар дүкені** бөлімінде көрсетіледі.

## Пайдаланушы рөлдері {params[anchor=xaas_vendor_roles]}

 Тағайындалған рөліне қарай жеткізушілер кабинеттің әр түрлі бөлімдеріне қолжетімділік алады:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6669%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Бөлім</th>
<th class="tableblock halign-left valign-top"> Әзірлеуші</th>
<th class="tableblock halign-left valign-top"> Биллинг әкімшісі</th>
<th class="tableblock halign-left valign-top"> Әкімші</th>
<th class="tableblock halign-left valign-top"> Суперәкімші</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Ақпараттық тақта</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Қызметтерді басқару</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Пайдаланушыларды басқару</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Есептер</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

Басқа жеткізуші-пайдаланушылардың рөлін өзгертуге әкімшілік рөлі болғанда ғана болады:
- `Суперәкімші` рөлі бар жеткізуші-пайдаланушылар басқаларға кез келген рөлді тағайындай алады.
- `Әкімші` рөлі бар жеткізуші-пайдаланушылар басқаларға тек `Әзірлеуші` және `Әкімші` рөлдерін ғана тағайындай алады.