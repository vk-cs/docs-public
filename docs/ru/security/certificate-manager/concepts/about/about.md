# О сервисе {params[number=1;position=prefix;anchor=cm-about]}

Менеджер сертификатов — сервис для централизованного хранения [сертификатов](#cm-about-certificates) в безопасной и изолированной среде VK Cloud.

Сервис позволяет хранить TLS-сертификаты в одном месте с ключами и секретами, отслеживать срок их действия и выгружать для установки в приложения и сервисы. Менеджер сертификатов только хранит сертификаты: он не выпускает, не отзывает и не продлевает их.

Менеджер сертификатов доступен в проектах, где активирован KMS, подключать его отдельно не нужно. Права доступа к сертификатам общие с менеджерами секретов и ключей, подробнее — в разделе [Управление доступом](../iam-access#cm-concepts-iam). Действия с сертификатами, в том числе выгрузка приватного ключа, записываются в [Cloud Audit](../../../../monitoring-services/event-log#event-log).

## Сертификаты {params[number=1.1;position=prefix;anchor=cm-about-certificates]}

_Сертификат_ — корневой или промежуточный TLS-сертификат удостоверяющего центра (CA). Конечные сертификаты (leaf), например сертификат сайта, не поддерживаются.

Вместе с сертификатом можно хранить:

- _Цепочку сертификатов_ — сертификаты издателей, которые связывают сертификат с корневым.
- _Приватный ключ_ — ключ алгоритма RSA, ECDSA или Ed25519 без защиты паролем. Приватный ключ не отображается в личном кабинете, его можно только выгрузить.

Требования к загружаемым данным:

- Формат — PEM, расширение файлов — `.pem`, `.crt` или `.key`.
- Размер запроса — не больше 22 МиБ.
- Срок действия сертификата уже начался.

Для каждого сертификата отображаются субъект, издатель, серийный номер, контрольная сумма, даты начала и окончания срока действия, дата добавления, а также [статус срока действия](#cm-about-validity) и [статус доступности](#cm-about-availability).

Сертификатами можно [управлять](../../instructions/manage-certificate#cm-manage-certificate) через личный кабинет VK Cloud.

## Срок действия {params[number=1.2;position=prefix;anchor=cm-about-validity]}

Статус срока действия вычисляется по дате окончания срока действия сертификата.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Статус</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Актуальный`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">До окончания срока действия больше 14 дней</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Истекает`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">До окончания срока действия 14 дней или меньше. Отображается число оставшихся дней, например `Истекает через 5 д.`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Просрочен`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Срок действия закончился. Если он закончился больше суток назад, отображается число прошедших дней, например `Просрочен на 3 д.`</p></td>
</tr>
</tbody>
</table>

Других уведомлений об окончании срока действия нет. Чтобы продолжить пользоваться сертификатом, выпустите новый в своем удостоверяющем центре и [добавьте](../../instructions/manage-certificate#cm-certificate-add) его в менеджер.

## Статус доступности {params[number=1.3;position=prefix;anchor=cm-about-availability]}

Статус доступности показывает, можно ли просматривать и выгружать сертификат.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Статус</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Активен`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификат сохранен. Просмотр и выгрузка доступны</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`В процессе`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификат обрабатывается</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Удаляется`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификат удаляется</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Ошибка`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сертификат не удалось сохранить</p></td>
</tr>
</tbody>
</table>

Во всех статусах, кроме `Активен`, нельзя просмотреть содержимое сертификата и цепочки сертификатов и выгрузить их. Информация о сертификате (метаданные) доступна в любом статусе.

## Ошибки при добавлении сертификата {params[number=1.4;position=prefix;anchor=cm-about-errors]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 40%;">
<col style="width: 60%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Сообщение</th>
<th class="tableblock halign-left valign-top">Что сделать</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Можно импортировать только сертификаты удостоверяющего центра (CA)`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Загрузите корневой или промежуточный CA-сертификат</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Ключ не соответствует прикрепленному сертификату`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Загрузите приватный ключ, который относится к сертификату из блока **Сертификат**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Ключ защищён паролем. Снимите пароль.`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Снимите пароль с приватного ключа, например командой `openssl pkey -in <ЗАШИФРОВАННЫЙ_КЛЮЧ> -out <РАСШИФРОВАННЫЙ_КЛЮЧ>`, и загрузите ключ снова</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`В поле «Сертификат» должен быть нижний сертификат цепочки...`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Перенесите сертификаты издателей в блок **Цепочка сертификатов** или загрузите всю цепочку в блок **Сертификат**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Сертификаты не образуют одну цепочку...`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уберите из цепочки сертификаты, которые не связаны с остальными</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Срок действия сертификата ещё не начался...`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Загрузите сертификат после даты начала его действия</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Размер запроса превышает 22 МиБ...`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Уменьшите объем загружаемых данных</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Сертификат с таким именем уже есть`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Задайте другое имя сертификата</p></td>
</tr>
</tbody>
</table>
