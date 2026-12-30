# Справочник SDK для веб-приложений {params[number=1;position=prefix;anchor=captcha-concepts-reference-sdk-web]}

## Системные требования {params[number=1.1;position=prefix;anchor=reference-sdk-web-requirements]}


Поддерживаемые браузеры:

- Google Chrome версии 52 и выше;
- Microsoft Edge версии 79 и выше;
- Firefox версии 57 и выше;
- Safari версии 11 и выше;
- Opera версии 39 и выше;
- Яндекс Браузер версии 16.9 и выше.

<info>


Браузер Internet Explorer не поддерживается.

</info>

## Смонтировать капчу {params[number=1.2;position=prefix;anchor=reference-sdk-web-render]}

Метод `captchaWidget.render()` монтирует капчу на страницу и запускает сервис капчи. Если монтаж еще идет или капча уже была смонтирована, повторный вызов метода отклоняется с ошибкой `already_initialized`. Перед следующим монтажом вызовите [captchaWidget.destroy()](#reference-sdk-web-destroy).

Пример вызова метода:

```typescript
await captchaWidget.render({
   link: captchaLink,
   lang: 'ru',
   invisible: true,
});
```

Параметры метода:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`link` (обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ссылка для запуска виджета капчи, полученная в параметре `link` в ответе метода [GET /captchaNotRobot.createSession](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha). Содержит сессионный токен и метаданные:

- `domain` — домен, на котором будет использована капча;
- `session_token` — сессионный токен;
- `variant` — вид отображения капчи (`block` или `popup`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`invisible` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Признак [невидимой капчи](../../about#captcha-about-types). Возможные значения:

- `true` — невидимая капча, проверка идет в фоновом режиме и запускается методом [captchaWidget.execute()](#reference-sdk-web-execute);
- `false` — видимая капча</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`hideFailureScreens` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Признак скрытия стандартного всплывающего окна с сообщением об ошибке при неуспешной проверке невидимой капчи. Параметр работает только вместе с `invisible: true`. Возможные значения:

- `true` — при неуспешной проверке окно не показывается, а код причины приходит в отклонении promise-объекта метода [captchaWidget.execute()](#reference-sdk-web-execute) и в поле `reason` события `captcha: check failed`;
- `false` — при неуспешной проверке пользователь видит стандартное всплывающее окно с сообщением об ошибке (по умолчанию).

Параметр доступен в VK Капча SDK начиная с версии 2.1.0. Подробнее — в разделе [Обработать неуспешную проверку невидимой капчи](#reference-sdk-web-hide-failure-screens)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`container` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HTMLElement` \| `string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">HTML-элемент или CSS-селектор, в который встраивается капча. Если не указан, капча отображается во всплывающем окне поверх страницы с помощью метода [captchaWidget.execute()](#reference-sdk-web-execute).

Если CSS-селектор не найдет элементов, вместо встроенной капчи отобразится всплывающее окно. Это не является ошибкой</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`lang` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Язык локализации задания капчи и уведомления об обработке данных. Если не указан, используется язык браузера. Если язык браузера сервису не знаком, язык задания будет определен на сервере, а уведомление отобразится на русском. Возможные значения:

- `ru` — русский;
- `be` — белорусский;
- `de` — немецкий;
- `en` — английский;
- `es` — испанский;
- `fr` — французский;
- `kk` — казахский;
- `pl` — польский;
- `tr` — турецкий;
- `uk` — украинский;
- `uz` — узбекский;
- `zh` — китайский</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`scheme` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Цветовая схема виджета капчи. Возможные значения:

- `light` — светлая;
- `dark` — темная.

По умолчанию соответствует цветовой схеме страницы или приложения, куда интегрирована капча</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`notice` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`object`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Настройки уведомления об обработке данных. Уведомление отображается только при `invisible: true`. Текст и ссылку в уведомлении изменить нельзя, так как это юридическое уведомление</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`notice`.`position` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Угол страницы, в котором отображается уведомление. Возможные значения:

- `bottom-right` — снизу справа (по умолчанию);
- `bottom-left` — снизу слева;
- `top-right` — сверху справа;
- `top-left` — сверху слева</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`notice`.`hidden` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Признак скрытия уведомления. Возможные значения:

- `true` — уведомление скрыто;
- `false` — уведомление отображается (по умолчанию).
Если уведомление об обработке данных скрыто, добавьте свое уведомление</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`notice`.`draggable` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Признак перетаскивания уведомления вдоль края экрана. Выбранное место запоминается на этом домене. Возможные значения:

- `true` — перетаскивание разрешено;
- `false` — перетаскивание запрещено (по умолчанию)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`slowLoadAfter` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`number`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время в миллисекундах, по истечении которого отправляется событие, что виджет капчи еще не загрузился. Значение по умолчанию — `10000`. По истечении этого времени VK Капча SDK отправляет событие `captcha: load slow`. Отправка события не прерывает загрузку капчи</p></td>
</tr>
</tbody>
</table>

Метод возвращает promise-объект с готовностью капчи:

```console
promise resolve
promise reject <ОШИБКА>
```

Коды ошибок:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 70%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Причина</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`invalid_link`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка ссылки для запуска виджета капчи</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mount_failed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Не удалось монтировать капчу на страницу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`already_initialized`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Монтаж капчи на этом экземпляре виджета еще идет или капча уже была смонтирована. После [captchaWidget.close()](#reference-sdk-web-close) перед повторным вызовом метода вызовите [captchaWidget.destroy()](#reference-sdk-web-destroy)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`failed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис капчи сообщил об ошибке</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`close`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пользователь закрыл капчу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`destroyed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча снята со страницы методом [captchaWidget.destroy()](#reference-sdk-web-destroy)</p></td>
</tr>
</tbody>
</table>

## Запустить проверку пользователя {params[number=1.3;position=prefix;anchor=reference-sdk-web-execute]}

Метод `captchaWidget.execute()`:

- запускает проверку пользователя;
- отображает всплывающее окно с капчей, если это задано методом [captchaWidget.render()](#reference-sdk-web-render);
- возвращает токен успешного прохождения капчи для передачи бэкенду.

Обычно метод запускается в ответ на целевое действие пользователя, например отправку формы, но может быть вызван и по ответу бэкенда, инициировавшего капчу.

После успешной проверки повторный вызов метода отклоняется с ошибкой `already_checked`. Чтобы запустить следующую проверку на той же загрузке страницы:

- вызовите [captchaWidget.destroy()](#reference-sdk-web-destroy);
- смонтируйте капчу заново методом [captchaWidget.render()](#reference-sdk-web-render) с новой ссылкой из ответа метода [GET /captchaNotRobot.createSession](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha).

Порядок обработки неуспешной проверки невидимой капчи со скрытым окном описан в разделе [Обработать неуспешную проверку невидимой капчи](#reference-sdk-web-hide-failure-screens).

Пример вызова метода:

```typescript
const successToken = await captchaWidget.execute();
```

Параметры метода `captchaWidget.execute()`:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timeout` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`number`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тайм-аут ожидания ответа от сервиса капчи в миллисекундах. Значение по умолчанию — `10000`.

Отсчет начинается с момента вызова метода. Если капча еще загружается, ожидание загрузки входит в тайм-аут.

По истечении тайм-аута promise-объект отклоняется с ошибкой `timeout`, но капча остается на странице: следующий вызов метода `captchaWidget.execute()` уйдет в сервис капчи, как только капча загрузится.

Если капча развернулась в видимое задание, тайм-аут снимается, пользователь решает задание без ограничения по времени</p></td>
</tr>
</tbody>
</table>

Метод возвращает promise-объект с результатом проверки:

```console
promise resolve <ТОКЕН_ПРОХОЖДЕНИЯ_КАПЧИ>
promise reject <ОШИБКА>
```

Здесь:

- `<ТОКЕН_ПРОХОЖДЕНИЯ_КАПЧИ>` — токен успешного прохождения капчи, если пользователь прошел капчу;
- `<ОШИБКА>` — код ошибки.

Коды ошибок:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 70%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Причина</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`not_initialized`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Метод [captchaWidget.render()](#reference-sdk-web-render) не вызывали или он завершился ошибкой</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`not_passed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пользователь не взаимодействовал с капчей</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ответ на проверку не пришел за отведенное время</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`token_expired`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время действия токена истекло</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`failed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Проверка провалена или ошибка виджета капчи</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`limit_reached`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Фоновая проверка невидимой капчи завершилась неуспешно: исчерпан лимит попыток.

Код возвращается, только если в методе [captchaWidget.render()](#reference-sdk-web-render) включен параметр `hideFailureScreens`. Подробнее — в разделе [Обработать неуспешную проверку невидимой капчи](#reference-sdk-web-hide-failure-screens)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`server_error`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Фоновая проверка невидимой капчи завершилась неуспешно: сервис капчи вернул ошибку при выполнении проверки.

Код возвращается, только если в методе [captchaWidget.render()](#reference-sdk-web-render) включен параметр `hideFailureScreens`. Подробнее — в разделе [Обработать неуспешную проверку невидимой капчи](#reference-sdk-web-hide-failure-screens)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`blocked`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Фоновая проверка невидимой капчи завершилась неуспешно: сервис не признал пользователя человеком и не предложил видимое задание.

Код возвращается, только если в методе [captchaWidget.render()](#reference-sdk-web-render) включен параметр `hideFailureScreens`. Подробнее — в разделе [Обработать неуспешную проверку невидимой капчи](#reference-sdk-web-hide-failure-screens)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`already_checked`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Проверка уже пройдена</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`close`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пользователь закрыл капчу</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`destroyed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча снята со страницы методом [captchaWidget.destroy()](#reference-sdk-web-destroy)</p></td>
</tr>
</tbody>
</table>

## Подписаться на события {params[number=1.4;position=prefix;anchor=reference-sdk-web-events-on]}

Для подписки на события используется метод `captchaWidget.on()`. Имена событий доступны как свойства объекта `CaptchaPublicEvents`.

Пример вызова метода:

```typescript
import { CaptchaPublicEvents } from '@vkid/captcha';

captchaWidget.on(CaptchaPublicEvents.SUCCESS, () => setCanSubmit(true));
```

События, на которые можно подписаться:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Событие</th>
<th class="tableblock halign-left valign-top">Данные</th>
<th class="tableblock halign-left valign-top">Когда отправляется</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`captcha: success`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`{ token }`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Проверка пройдена. Во встроенном чекбоксе — в момент нажатия флажка</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`captcha: challenge visible`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Невидимая проверка развернулась в видимое задание</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`captcha: challenge hidden`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Видимое задание свернуто</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`captcha: check failed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`{ reason }`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Фоновая проверка невидимой капчи завершилась неуспешно, а стандартное всплывающее окно с сообщением об ошибке не показано. Событие отправляется, только если в методе [captchaWidget.render()](#reference-sdk-web-render) включен параметр `hideFailureScreens`. В `reason` приходит тот же код, которым отклонился promise-объект метода [captchaWidget.execute()](#reference-sdk-web-execute)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`captcha: token expired`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Время действия токена истекло, отправлять его бэкенду уже бессмысленно</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`captcha: load slow`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`{ slowLoadAfter }`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Загрузка виджета капчи идет дольше порога `slowLoadAfter`, указанного в методе [captchaWidget.render()](#reference-sdk-web-render). Это не ошибка, капча продолжает грузиться</p></td>
</tr>
</tbody>
</table>

<warn>


Подписывайтесь на события до вызова метода [captchaWidget.render()](#reference-sdk-web-render), иначе ранние события потеряются.

</warn>

При использовании устаревшего метода [captchaWidget.show()](#reference-sdk-web-show) события не отправляются. Результат приходит только promise-объектом метода.

## Отписаться от событий {params[number=1.5;position=prefix;anchor=reference-sdk-web-events-off]}

Чтобы отменить подписку на события, используйте метод `captchaWidget.off()`.

Пример вызова метода:

```typescript
import { CaptchaPublicEvents } from '@vkid/captcha';

captchaWidget.off(CaptchaPublicEvents.SUCCESS, onSuccess);
```

<warn>


Передавайте ту же функцию-обработчик, что и в методе [captchaWidget.on()](#reference-sdk-web-events-on). Без нее подписка не отменяется.

</warn>

## Обработать неуспешную проверку невидимой капчи {params[number=1.6;position=prefix;anchor=reference-sdk-web-hide-failure-screens]}

По умолчанию, когда фоновая проверка невидимой капчи завершается неуспешно, пользователь видит стандартное всплывающее окно с сообщением об ошибке. Чтобы показать вместо него собственное сообщение или применить свой сценарий обработки, включите параметр `hideFailureScreens` в методе [captchaWidget.render()](#reference-sdk-web-render) вместе с `invisible: true`.

При включенном параметре стандартное всплывающее окно скрывается в трех случаях, перечисленных в таблице ниже. Окно не скрывается, если сервис запросил видимое задание. Если окно скрыто, promise-объект метода [captchaWidget.execute()](#reference-sdk-web-execute) отклоняется строковым кодом, а VK Капча SDK отправляет событие `captcha: check failed` с тем же кодом в поле `reason`.

Коды ошибок:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 70%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Причина</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`limit_reached`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Исчерпан лимит попыток</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`server_error`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис капчи вернул ошибку при выполнении проверки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`blocked`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис не признал пользователя человеком и не предложил видимое задание</p></td>
</tr>
</tbody>
</table>

В TypeScript вместо строковых кодов можно использовать перечисление `CaptchaCheckFailureReason`, а вместо имени события — `CaptchaPublicEvents.CHECK_FAILED`.

Если проверка пройдена, метод [captchaWidget.execute()](#reference-sdk-web-execute) вернет токен. Если сервис запрашивает видимое задание, VK Капча SDK откроет его и отправит событие `captcha: challenge visible` без данных, а promise-объект продолжит ждать результата задания. При выключенном параметре и в видимых режимах действует прежнее поведение.

Обработать неуспешную проверку можно двумя способами: через отклонение promise-объекта метода [captchaWidget.execute()](#reference-sdk-web-execute) или через событие `captcha: check failed`.

При обоих способах VK Капча SDK вызывает метод `Object.values`. В браузерах без этого метода, например в Google Chrome версий 52 и 53, подключите полифилл до [загрузки VK Капча SDK](../../../instructions/connect-web/connect-web-install#captcha-connect-web-install).

Пример обработки через отклонение promise-объекта метода [captchaWidget.execute()](#reference-sdk-web-execute):

```typescript
import { CaptchaWidget } from '@vkid/captcha';

const captchaWidget = new CaptchaWidget();
let disposed = false;
let ready = false;
let submitting = false;

async function onSubmit(event: Event) {
    event.preventDefault();
    if (!ready || submitting) {
        return;
    }
    submitting = true;
    try {
        const token = await captchaWidget.execute().catch((reason: unknown) => {
            if (!disposed) {
                showCaptchaFailure(reason);
            }
        });
        if (!disposed && token !== undefined) {
            await submitForm(token);
        }
    } finally {
        submitting = false;
    }
}

form.addEventListener('submit', onSubmit);

function disposeCaptcha() {
    disposed = true;
    form.removeEventListener('submit', onSubmit);
    captchaWidget.destroy();
}

try {
    await captchaWidget.render({ link, invisible: true, hideFailureScreens: true });
    ready = true;
} catch (reason) {
    if (!disposed) {
        showCaptchaFailure(reason);
    }
}
```

Здесь:

- Обработчик отправки подключается до вызова [captchaWidget.render()](#reference-sdk-web-render). Пока капча не готова или монтаж завершился ошибкой, отправка формы отменяется.
- `showCaptchaFailure()` и `submitForm()` — функции вашего приложения. `showCaptchaFailure()` показывает ошибки монтажа и проверки.
- `form` — HTML-форма приложения.
- `link` — ссылка для запуска капчи, полученная от бэкенда.
- `submitForm()` возвращает promise-объект, который завершается после отправки формы и обработки возможных ошибок.
- Флаг `ready` не дает отправить форму, пока капча не смонтирована.
- Флаг `submitting` не дает отправить форму повторно, пока идет проверка или отправка формы.
- Функция `disposeCaptcha()` снимает обработчик отправки и удаляет виджет. Флаг `disposed` не дает показать ошибку или отправить токен, если результат пришел после ее вызова.
- В обработчик `catch` попадают все отклонения метода [captchaWidget.execute()](#reference-sdk-web-execute): три кода неуспешной проверки и остальные коды ошибок, например `timeout`.

Пример обработки через событие `captcha: check failed`:

```typescript
import { CaptchaCheckFailureReason, CaptchaPublicEvents, CaptchaWidget } from '@vkid/captcha';

const captchaWidget = new CaptchaWidget();
const failureReasons = new Set<unknown>([
    CaptchaCheckFailureReason.LIMIT_REACHED,
    CaptchaCheckFailureReason.SERVER_ERROR,
    CaptchaCheckFailureReason.BLOCKED,
]);

let disposed = false;
let ready = false;
let submitting = false;

captchaWidget.on(CaptchaPublicEvents.CHECK_FAILED,
    ({ reason }: { reason: CaptchaCheckFailureReason }) => {
        if (!disposed) {
            showCaptchaFailure(reason);
        }
    }
);

async function onSubmit(event: Event) {
    event.preventDefault();
    if (!ready || submitting) {
        return;
    }
    submitting = true;
    try {
        const token = await captchaWidget.execute().catch((reason: unknown) => {
            if (!disposed && !failureReasons.has(reason)) {
                showCaptchaError(reason);
            }
        });
        if (!disposed && token !== undefined) {
            await submitForm(token);
        }
    } finally {
        submitting = false;
    }
}

form.addEventListener('submit', onSubmit);

function disposeCaptcha() {
    disposed = true;
    form.removeEventListener('submit', onSubmit);
    captchaWidget.destroy();
}

try {
    await captchaWidget.render({ link, invisible: true, hideFailureScreens: true });
    ready = true;
} catch (reason) {
    if (!disposed) {
        showCaptchaError(reason);
    }
}
```

Здесь:

- Обработчик отправки подключается до вызова [captchaWidget.render()](#reference-sdk-web-render). Пока капча не готова или монтаж завершился ошибкой, отправка формы отменяется.
- `showCaptchaFailure()`, `submitForm()` и `showCaptchaError()` — функции вашего приложения.
- `form` — HTML-форма приложения.
- `link` — ссылка для запуска капчи, полученная от бэкенда.
- В `failureReasons` перечислены три кода неуспешной проверки значениями перечисления `CaptchaCheckFailureReason`.
- Флаги `ready`, `submitting` и `disposed` и функция `disposeCaptcha()` работают так же, как в первом примере.
- При неуспешной проверке promise-объект отклоняется, но сообщение показывает подписка на событие. Без обработки отклонения promise-объекта браузер сообщит об ошибке `unhandledrejection`. Ошибки монтажа и остальные ошибки метода [captchaWidget.execute()](#reference-sdk-web-execute) показывает `showCaptchaError()`.
- Фильтр `failureReasons` нужен, чтобы сообщение не показалось дважды: для трех кодов неуспешной проверки его показывает подписка на событие, а `catch` эти коды пропускает.


После неуспешной проверки повторный вызов метода [captchaWidget.execute()](#reference-sdk-web-execute) на той же загрузке страницы вернет тот же код, а событие `captcha: check failed` придет снова. Новый запрос проверки при этом не отправится. Чтобы дать пользователю еще одну попытку, получите у бэкенда свежую ссылку методом [GET /captchaNotRobot.createSession](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) и вызовите `disposeCaptcha()` из примера. Затем создайте новый виджет и смонтируйте его на той же форме, повторив пример с новой ссылкой. Перезагружать страницу не нужно.

## Скрыть капчу {params[number=1.7;position=prefix;anchor=reference-sdk-web-hide-popup]}

Метод `captchaWidget.hidePopup()` скрывает виджет капчи, не прерывая проверку. Сервис продолжает работать, повторный показ виджета мгновенный. Метод ничего не возвращает в ответе.

Пример вызова метода:

```typescript
captchaWidget.hidePopup();
```

## Показать капчу {params[number=1.8;position=prefix;anchor=reference-sdk-web-show-popup]}

Метод `captchaWidget.showPopup()` возвращает виджет капчи на экран. Прохождение и состояние проверки при этом не сбрасываются. Метод ничего не возвращает в ответе.

VK Капча SDK вызывает этот метод автоматически при переходе невидимой проверки в видимое задание.

Пример вызова метода:

```typescript
captchaWidget.showPopup();
```

## Закрыть капчу {params[number=1.9;position=prefix;anchor=reference-sdk-web-close]}

Метод `captchaWidget.close()` закрывает виджет капчи. Метод ничего не возвращает в ответе.

Пример вызова метода:

```typescript
captchaWidget.close();
```

## Снять капчу со страницы {params[number=1.10;position=prefix;anchor=reference-sdk-web-destroy]}

Метод `captchaWidget.destroy()` убирает капчу со страницы и возвращает виджет в исходное состояние: после него на той же загрузке страницы можно смонтировать следующую капчу методом [captchaWidget.render()](#reference-sdk-web-render). Метод ничего не возвращает в ответе.

Метод нужен одностраничным приложениям (SPA, Single Page Application), где экраны сменяются без перезагрузки страницы. В этом случае капча привязывается к жизненному циклу экрана: при появлении экрана вызывается метод [captchaWidget.render()](#reference-sdk-web-render), при уходе с экрана снимается обработчик отправки формы, если вы его добавляли, и вызывается `captchaWidget.destroy()`. Если вы используете примеры из раздела [Обработать неуспешную проверку невидимой капчи](#reference-sdk-web-hide-failure-screens), при уходе с экрана достаточно вызвать `disposeCaptcha()`. У каждого экрана своя капча-сессия и своя ссылка. Если вызвать [captchaWidget.render()](#reference-sdk-web-render) у того же экземпляра виджета, пока монтаж еще идет или капча уже смонтирована, promise-объект отклоняется с ошибкой `already_initialized`.

Каждому экрану нужен свой экземпляр `CaptchaWidget`. Одновременно на странице должен работать только один экземпляр капчи. При переходе между экранами сначала вызовите `captchaWidget.destroy()` на текущем экземпляре, а затем создайте и смонтируйте новый.

Для следующей капчи рекомендуем получить у бэкенда свежую ссылку методом [GET /captchaNotRobot.createSession](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha). Запрашивайте ссылку в том же коде, который вызывает [captchaWidget.render()](#reference-sdk-web-render) на следующем экране.

Обрабатывайте отклонение promise-объекта с ошибкой `destroyed`. Метод `captchaWidget.destroy()` отклоняет незавершенные promise-объекты методов [captchaWidget.render()](#reference-sdk-web-render) и [captchaWidget.execute()](#reference-sdk-web-execute) с ошибкой `destroyed`. В React StrictMode эффект в режиме разработки выполняется дважды, поэтому первый вызов [captchaWidget.render()](#reference-sdk-web-render) отклоняется всегда — в консоли это выглядит как необработанное отклонение promise-объекта.

Перед вызовом [captchaWidget.render()](#reference-sdk-web-render) проверяйте, что экран еще активен. Между запросом ссылки и ответом бэкенда пользователь может уйти с экрана. Вызванный после этого `captchaWidget.destroy()` ничего не сделает, потому что капча еще не смонтирована, а вызванный следом [captchaWidget.render()](#reference-sdk-web-render) смонтирует ее на покинутом экране.

О снятии капчи VK Капча SDK событий не отправляет.

Пример вызова метода:

```typescript
let captchaWidget: CaptchaWidget | undefined;
let isScreenActive = false;

// Экран появился. В React — эффект компонента, в котором стоит капча
async function mountCaptcha() {
    isScreenActive = true;
    captchaWidget = new CaptchaWidget();
    captchaWidget.on(CaptchaPublicEvents.SUCCESS, onSuccess);
    const { link } = await api.post('/api/captcha/session', { client });
    // Пользователь мог уйти с экрана, пока бэкенд отвечал
    if (!isScreenActive) {
        return;
    }
    // Уход с экрана до загрузки отклоняет promise-объект кодом destroyed
    await captchaWidget.render({ link, lang: 'ru', invisible: true }).catch(handleRenderError);
}

// Уход с экрана. В React — функция очистки того же эффекта
function unmountCaptcha() {
    isScreenActive = false;
    captchaWidget?.destroy();
}
```

## Отобразить капчу {params[number=1.11;position=prefix;anchor=reference-sdk-web-show]}

Метод `captchaWidget.show()` отображает виджет капчи пользователю в веб-приложении и используется в случаях, когда решение о необходимости проверки пользователя принимает бэкенд. Виджет капчи отображается во всплывающем окне (`iframe`).

Параметры метода:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`container` (обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HTMLElement`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">HTML-элемент, в котором нужно отобразить виджет с капчей</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`view` (обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Вид капчи. Возможные значения:

- `popup` — всплывающее окно;
- `block` — блок</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`link` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ссылка для запуска виджета капчи, полученная в параметре `link` в ответе метода [GET /captchaNotRobot.createSession](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha).

Заменяет устаревший параметр `iframeSrc`. Должен быть указан один из двух параметров.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`iframeSrc` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Устаревший параметр, оставлен для совместимости. Новый параметр — `link`. Должен быть указан один из двух параметров.

Ссылка для запуска виджета во фронтенде вашего приложения, полученная в параметре `link` в ответе метода [GET /captchaNotRobot.createSession](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha). Содержит сессионный токен и метаданные:

- `domain` — домен, на котором будет использована капча;
- `session_token` — сессионный токен;
- `variant` — вид отображения капчи (`block` или `popup`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`captchaType` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тип капчи. Возможное значение — `type_1` (по умолчанию)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`autofocus` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Признак автофокусировки капчи. Используется только для значения `block` в аргументе `view`. Возможные значения:

- `true` — автофокус включен (по умолчанию). Фокус на странице будет перемещен на веб-элемент с капчей.
- `false` — автофокус отключен. Фокус на странице останется на том же месте, где и был до появления веб-элемента с капчей</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`scheme` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Цветовая схема виджета с капчей. Возможные значения:

- `light` — светлая;
- `dark` — темная.

По умолчанию соответствует цветовой схеме страницы или приложения, куда интегрирована капча</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`lang` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Язык локализации. Если не указан, значение будет определено на сервере. Возможные значения:

- `ru` — русский;
- `be` — белорусский;
- `de` — немецкий;
- `en` — английский;
- `es` — испанский;
- `fr` — французский;
- `kk` — казахский;
- `pl` — польский;
- `tr` — турецкий;
- `uk` — украинский;
- `uz` — узбекский;
- `zh` — китайский</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`onClose` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`() => void`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Callback-уведомление о закрытии капчи</p></td>
</tr>
</tbody>
</table>

Метод возвращает promise-объект с результатом прохождения капчи:

```console
promise resolve <ТОКЕН_ПРОХОЖДЕНИЯ_КАПЧИ>
promise reject <ОШИБКА>
```

Здесь:

- `<ТОКЕН_ПРОХОЖДЕНИЯ_КАПЧИ>` — токен успешного прохождения капчи, если пользователь прошел капчу;
- `<ОШИБКА>` — ошибка `close`, если пользователь закрыл окно капчи.
