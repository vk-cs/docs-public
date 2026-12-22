# Сервистік тіркелгілер {params[number=1;position=prefix;anchor=iam-concepts-service-accounts]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Сервистік тіркелгілер (СТЗ) — программаларға арналған арнайы тіркелгілер. СТЗ атынан программалар VK Cloud ресурстарын басқара алады және адамның қатысуынсыз бір-бірімен өзара әрекеттесе алады. СТЗ мұндай өзара әрекеттестікті автоматтандыруға көмектеседі.

СТЗ логин мен құпиясөз арқылы API және CLI-де авторизациядан өтуге мүмкіндік береді. СТЗ көмегімен VK Cloud жеке кабинетінде авторизациялануға болмайды.

Программалардың VK Cloud ресурстарына қол жеткізуі СТЗ-ге тағайындалған рөл шегімен шектеледі. СТЗ-ге `Жоба иесі` рөлінен басқа [кез келген пайдаланушы рөлін](../rolesandpermissions#iam-concepts-rolesandpermissions) тағайындауға болады.

Жобадағы рөліне байланысты пайдаланушы жеке кабинетте мыналарды орындай алады:

- СТЗ [жасау](../../instructions/service-account-manage#service-account-create);
- жобаның СТЗ тізімін [қарау](../../instructions/service-account-manage#service-account-view-list);
- СТЗ карточкасын [қарау](../../instructions/service-account-manage#service-account-view-card);
- API пайдалану үшін қажетті OpenStack RC-файлды өз құрылғысына [жүктеп алу](../../instructions/service-account-manage#service-account-download-rc-file);
- СТЗ атынан API-ге қол жеткізу үшін ортаны [баптау](../../instructions/service-account-manage#service-account-authorize);
- СТЗ [жою](../../instructions/service-account-manage#service-account-delete).

Осындай әрекеттерді [API арқылы](../../../../tools-for-using-services/api/api-spec/api-service-users#api-spec-service-users) да орындауға болады.

Жобадағы рөлге байланысты СТЗ басқару құқықтары:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 33.3333%;">
<col style="width: 33.3334%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Рөлдер</th>
<th class="tableblock halign-left valign-top">СТЗ жасау және жою</th>
<th class="tableblock halign-left valign-top">СТЗ тізімін және карточкаларын қарау, OpenStack RC-файлды жүктеп алу</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоба иесі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Суперәкімші</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушылар әкімшісі (IAM)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Жоба әкімшісі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бақылаушы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> ![](../../../../assets/check.svg "inline")</p></td>
</tr>
</tbody>
</table>

Жобадағы барлық СТЗ тізімі жеке кабинеттің **Қол жеткізулерді басқару** бөлімінде **Сервистік пайдаланушылар** қойындысында қолжетімді. Бұл қойынды жоғарыдағы кестедегі рөлі бар пайдаланушылар үшін ғана және поштасы мен телефон нөмірі расталған пайдаланушылар үшін ғана көрсетіледі.

Жобада 300-ге дейін СТЗ жасауға болады.