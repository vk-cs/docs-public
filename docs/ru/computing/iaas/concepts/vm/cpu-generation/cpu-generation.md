# Поколения процессоров {params[number=1;position=prefix;anchor=iaas-cpu-generation]}

Производительность виртуальной машины зависит от ресурсов хоста, на котором она размещена. VK Cloud предоставляет серверное оборудование, которое позволяет сконфигурировать ВМ разных уровней производительности.

В VK Cloud для размещения ВМ используются процессоры:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 42.8571%;">
<col style="width: 42.8571%;">
<col style="width: 14.2858%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Процессор</th>
<th class="tableblock halign-left valign-top">Тип и поколение процессора</th>
<th class="tableblock halign-left valign-top">Доступность</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz <br> Intel(R) Xeon(R) Gold 6238R CPU @ 2.20GHz</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel Cascade Lake (Intel Xeon Gen 2)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">По умолчанию</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel Xeon Gold 6338 @ 2.0GHz <br> Intel Xeon Platinum 8380 CPU @ 2.3GHz</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel Ice Lake (Intel Xeon Gen 3)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">По умолчанию</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz <br> (3.40GHz в Turbo Boost) <br> Intel(R) Xeon(R) Gold 6238R CPU @ 2.20GHz <br> (3.70GHz в Turbo Boost) <br> Intel(R) Xeon(R) Platinum 8380 CPU @ 2.30GHz <br> (3.40GHz в Turbo Boost)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Высокопроизводительные процессоры</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">По запросу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">AMD EPYC 7662</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Только для некоторых виртуальных машин с GPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">По запросу</p></td>
</tr>
</tbody>
</table>

Конфигурации, доступные по умолчанию, позволяют создавать ВМ на серверах со стандартными процессорами.

Для получения доступа к высокопроизводительным процессорам обратитесь в [техническую поддержку](/ru/contacts). Стоимость виртуальной машины с высокопроизводительным процессором рассчитывается индивидуально для каждого запроса.


Поколение процессора, на котором размещается ВМ, определяется [шаблоном конфигурации](../../vm/flavor#iaas-flavor) (flavor) виртуальной машины. Шаблоны с высокопроизводительными CPU доступны по запросу и выбираются при создании или изменении конфигурации ВМ.