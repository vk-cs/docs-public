# Процессор буындары {params[number=1;position=prefix;anchor=iaas-cpu-generation]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Виртуалдық машинаның өнімділігі ол орналасқан хосттың ресурстарына байланысты. VK Cloud әртүрлі өнімділік деңгейіндегі ВМ конфигурациялауға мүмкіндік беретін серверлік жабдықты ұсынады.

VK Cloud платформасында ВМ орналастыру үшін келесі процессорлар пайдаланылады:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 42.8571%;">
<col style="width: 42.8571%;">
<col style="width: 14.2858%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Процессор</th>
<th class="tableblock halign-left valign-top">Процессор түрі және буыны</th>
<th class="tableblock halign-left valign-top">Қолжетімділік</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz <br> Intel(R) Xeon(R) Gold 6238R CPU @ 2.20GHz</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel Cascade Lake (Intel Xeon Gen 2)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әдепкі бойынша</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel Xeon Gold 6338 @ 2.0GHz <br> Intel Xeon Platinum 8380 CPU @ 2.3GHz</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel Ice Lake (Intel Xeon Gen 3)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әдепкі бойынша</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Intel(R) Xeon(R) Gold 6230 CPU @ 2.10GHz <br> (Turbo Boost режимінде 3.40GHz) <br> Intel(R) Xeon(R) Gold 6238R CPU @ 2.20GHz <br> (Turbo Boost режимінде 3.70GHz) <br> Intel(R) Xeon(R) Platinum 8380 CPU @ 2.30GHz <br> (Turbo Boost режимінде 3.40GHz)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоғары өнімді процессорлар</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау бойынша</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">AMD EPYC 7662</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тек GPU бар кейбір виртуалдық машиналар үшін</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сұрау бойынша</p></td>
</tr>
</tbody>
</table>

Әдепкі бойынша қолжетімді конфигурациялар стандартты процессорлары бар серверлерде ВМ жасауға мүмкіндік береді.

Жоғары өнімді процессорларға қолжетімділік алу үшін [техникалық қолдау көрсету қызметіне](/kz/contacts) жүгініңіз. Жоғары өнімді процессоры бар виртуалдық машинаның құны әр сұрау үшін жеке есептеледі.

ВМ орналасқан процессор буыны виртуалдық машинаның [конфигурация шаблонымен](../../vm/flavor#iaas-flavor) (flavor) анықталады. Жоғары өнімді CPU бар шаблондар сұрау бойынша қолжетімді және ВМ конфигурациясын жасау кезінде немесе өзгерту кезінде таңдалады.