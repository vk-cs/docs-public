


<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Marketplace image-based қосымшаларының инстанстары үшін SSL-сертификаттарын автоматты басқару жүйесін ұсынады. Жүйе [ivkcs_cert](/kz/tools-for-using-services/vendor-account/manage-apps/ivkcs/ivkcs_resources/ivkcs_cert) Terraform-ресурсіне негізделген.

Жүйенің мүмкіндіктері:

- image-based қосымшаның жеткізушісі көрсеткен домендер үшін SSL-сертификаттарын автоматты түрде жасау.
- SSL-сертификаттары мен олардың жеке кілттерін image-based қосымшалар инстанстарының ВМ-іне орналастыру.
- SSL-сертификаттар файлдарына және олардың жеке кілттеріне қолжетімділік құқықтарын баптау.
- SSL-сертификаттарының жеке кілттерін қауіпсіз сақтау.
- SSL-сертификаттарының қолданылу мерзімі бітпей тұрып оларды автоматты жаңарту.
- SSL-сертификаты жаңартылғаннан кейін пайдаланушы скрипттерін орындау.

Жүйе SSL-сертификаттарының өмірлік циклінің барлық кезеңдерін қамтамасыз етеді:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 50%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Өмірлік цикл кезеңі</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
<th class="tableblock halign-left valign-top">Сертификат статусы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жасау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жүйе сертификаттау орталығынан SSL-сертификат сұрайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`INITIAL`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Валидация сұрауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жүйе жеткізушіден доменге иелікті растауды сұрайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`REQUEST_VALIDATION`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Валидацияны күту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жүйе жеткізушіден растауды күтеді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`WAIT_VALIDATION`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Орналастыру және пайдалану</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">image-based қосымшаның инстансын орналастырғанда жүйе SSL-сертификаты мен оның кілтін жеткізуші көрсеткен директориядағы инстанс ВМ-іне сақтайды. Сертификат пайдалануға дайын</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`READY`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Мониторинг</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жүйе SSL-сертификатының қолданылу мерзімін бақылайды</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`READY` немесе `EXPIRE_SOON`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жаңарту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жүйе SSL-сертификатының қолданылу мерзімі бітпей тұрғанда, 30 күн бұрын оны жаңартуды орындайды. Жаңартудан кейін жеткізуші көрсеткен болса, жүйе пайдаланушы скриптін іске қосады</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`RENEW`</p></td>
</tr>
</tbody>
</table>

SSL-сертификатын жасау немесе жаңарту кезінде қате орын алса, SSL-сертификаты `FAILED` статусына өтеді.

[SSL-сертификаттарын пайдалану нұсқаулығында](/kz/tools-for-using-services/vendor-account/how-to-guides/ssl-cert-usage) SSL-сертификаттарын басқару жүйесін image-based қосымшаға қалай интеграциялау көрсетілген.