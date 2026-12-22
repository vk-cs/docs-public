# Рөлдік басқару қолжеткізу моделі {params[number=1;position=prefix;anchor=iam-concepts-rolesandpermissions]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Жоба](../../../../tools-for-using-services/account/concepts/projects#tools-account-concepts-projects) құрылғаннан кейін бірден онда тек бір ғана пайдаланушы болады — оның иесі. Бұл пайдаланушы басқа қатысушыларды жобаға [шақыра](../../../../tools-for-using-services/account/instructions/project-settings/invite#tools-account-project-invite) алады, оларға рөлдер мен рұқсаттар тағайындайды. Рөлдер мен рұқсаттар пайдаланушының жеке кабинет функционалдығымен және бұлттық сервистермен жұмыс істеу кезінде қолжетімді құқықтарын анықтайды.

*Рөл* — бұл VK Cloud ресурстарымен операцияларды орындауға арналған рұқсаттардың белгілі бір жиынтығы.

*Рұқсат* пайдаланушыға белгілі бір сервисте немесе компонентте тек бір ғана операцияны орындауға мүмкіндік береді.

Рөлдер мен рұқсаттардың толық тізімімен анықтамалықтарда таныса аласыз:

- [Рөлдер анықтамалығы](../roles-reference#iam-roles-reference).
- [Рұқсаттар анықтамалығы](../permissions-reference#iam-permissions-reference).

Әрбір рөл мен рұқсатта мыналар бар:

- жеке кабинеттегі атауы, ол графиктік интерфейс арқылы рөлді тағайындау немесе жою үшін қолданылады;
- техникалық атауы, ол жобаны және сервистерді [API](../../../../tools-for-using-services/api#tools-api) және [Terraform](../../../../tools-for-using-services/terraform#tools-terraform) арқылы басқару үшін қолданылады.

<details>
<summary>Мысалдар</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 50%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Жеке кабинеттегі атауы</th>
<th class="tableblock halign-left valign-top"> Техникалық атауы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жоба иесі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `mcs_owner`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Биллинг әкімшісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `mcs_admin_billing`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Домен топтарын басқару</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `domain_groups_modify`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Kafka инстансының қасиетін қарау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `dp_kafka_instances_view`</p></td>
</tr>
</tbody>
</table>
</details>

Бір пайдаланушы бірнеше жобаның қатысушысы бола алады және оларда әртүрлі рөлдер мен рұқсаттарға ие бола алады. Бір қатысушыға бір жобада бірнеше рөлдер мен рұқсаттар тағайындалуы мүмкін, бұл жағдайда құқықтар жинақталады.

Пайдаланушылардан басқа, жобаға бағдарламалар мен сервистер арасындағы өзара әрекеттесуге арналған [сервистік есептік жазбалар](../service-accounts#iam-concepts-service-accounts) (СЕЖ) да қосылуы мүмкін. СЕЖ үшін `Жоба иесі` рөлінен басқа кез келген рөлдер мен рұқсаттар тағайындалады.

Жоба қатысушыларының тізімін және оларға тағайындалған рөлдер мен рұқсаттарды жеке кабинеттің **Қолжетімділікті басқару** бетінде [көруге](../../instructions/access-manage#iam-access-manage) болады.
