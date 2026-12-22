# SLA {params[number=1;position=prefix;anchor=support-sla]}

Время реакции и решения обращения зависит от срочности и влияния запроса на информационные ресурсы клиентов. Ниже приведены таблицы сроков ответа и решения всех видов обращений:

## Классификация инцидентов {params[number=1.1;position=prefix;anchor=support-sla-classification]}

### Таблица классификация инцидентов {params[number=1.1.1;position=prefix;anchor=support-sla-classification-table]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Степень важности инцидента</th>
<th class="tableblock halign-left valign-top"> Описание проблемы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Критический</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">* Бизнес-процессы Заказчика блокированы: сервисы не работают / не разворачиваются / работают в режиме существенной деградации.
* Обнаруженная проблема потенциально ставит под угрозу конфиденциальность, доступность и целостность информации Заказчика.
* Обнаруженная проблема приводит к нарушению требований законодательства в части защиты конфиденциальной информации.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Высокий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Бизнес-процессы заказчика функционируют с существенной деградацией: значительная деградация / замедление работы компонент и/или Сервисов.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Средний</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Бизнес-процессы заказчика функционируют штатно: незначительная деградация / замедление работы компонент или Сервисов.
Сервисы продолжают функционировать без ограничений.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Низкий</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Обнаружение ошибок и проблем, не приводящих к остановке или деградации работы компонент и Сервисов.</p></td>
</tr>
</tbody>
</table>

Типы обращений **Service Request** и **Request for Information** приравниваются к инцидентам низкой важности.

### Таблица описания запросов {params[number=1.1.2;position=prefix;anchor=support-sla-request]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Название</th>
<th class="tableblock halign-left valign-top"> Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Service Request</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Запросы на поддержку функционирования сервисов: создание/изменение/включение/выключение сервисов, настроек, сущностей.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Request for Information</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Консультация по настройкам и работе сервисов<br>в рамках технической поддержки.</p></td>
</tr>
</tbody>
</table>

### Время реакции {params[number=1.1.3;position=prefix;anchor=support-sla-reaction-time]}

Время реакции на обращение составляет не более 60 минут.

<info>



Отсчет времени реакции на обращение начинается с момента уведомления Заказчика о его регистрации и присвоении идентификационного номера до момента первого ответа от службы технической поддержки.

</info>

### Таблица статистики по решению {params[number=1.1.4;position=prefix;anchor=support-sla-stats]}

| Степень важности | Время выполнения|
|------------------|----------------------------------------------|
| Критический      | 95% обращений с критическим приоритетом решаются за 2ч.|
| Высокий          | 95% обращений с высоким приоритетом решаются за 12ч.|
| Средний          | 95% обращений с средним приоритетом решаются за 24ч.|
| Низкий           | 95% обращений с низким приоритетом решаются за 48ч.|

В таблице указаны астрономические часы.
