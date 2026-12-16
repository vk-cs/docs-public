# {heading(Справочник SDK для веб-приложений)[id=captcha-concepts-reference-sdk-web]}

## {heading(Системные требования)[id=reference-sdk-web-requirements]}

{include(../../../../../_includes/_captcha-requirements.md)[tags=captcha-req-browser]}

## {heading(Смонтировать капчу)[id=reference-sdk-web-render]}

Метод `captchaWidget.render()` монтирует капчу на страницу и запускает сервис капчи. Если монтаж еще идет или капча уже была смонтирована, повторный вызов метода отклоняется с ошибкой `already_initialized`. Перед следующим монтажом вызовите {linkto(#reference-sdk-web-destroy)[text=captchaWidget.destroy()]}.

Пример вызова метода:

```typescript
await captchaWidget.render({
   link: captchaLink,
   lang: 'ru',
   invisible: true,
});
```

Параметры метода:

[cols="3,2,5", options="header", width=100%]
|===
|Параметр
|Тип
|Описание

|`link` (обязательный)
|`string`
|Ссылка для запуска виджета капчи, полученная в параметре `link` в ответе метода {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]}. Содержит сессионный токен и метаданные:

- `domain` — домен, на котором будет использована капча;
- `session_token` — сессионный токен;
- `variant` — вид отображения капчи (`block` или `popup`)

|`invisible` (опциональный)
|`boolean`
|Признак {linkto(../../about#captcha-about-types)[text=невидимой капчи]}. Возможные значения:

- `true` — невидимая капча, проверка идет в фоновом режиме и запускается методом {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]};
- `false` — видимая капча

|`hideFailureScreens` (опциональный)
|`boolean`
|Признак скрытия стандартного всплывающего окна с сообщением об ошибке при неуспешной проверке невидимой капчи. Параметр работает только вместе с `invisible: true`. Возможные значения:

- `true` — при неуспешной проверке окно не показывается, а код причины приходит в отклонении promise-объекта метода {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} и в поле `reason` события `captcha: check failed`;
- `false` — при неуспешной проверке пользователь видит стандартное всплывающее окно с сообщением об ошибке (по умолчанию).

Параметр доступен в VK Капча SDK начиная с версии 2.1.0. Подробнее — в разделе {linkto(#reference-sdk-web-hide-failure-screens)[text=%text]}

|`container` (опциональный)
|`HTMLElement` \| `string`
|HTML-элемент или CSS-селектор, в который встраивается капча. Если не указан, капча отображается во всплывающем окне поверх страницы с помощью метода {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]}.

Если CSS-селектор не найдет элементов, вместо встроенной капчи отобразится всплывающее окно. Это не является ошибкой

|`lang` (опциональный)
|`string`
|Язык локализации задания капчи и уведомления об обработке данных. Если не указан, используется язык браузера. Если язык браузера сервису не знаком, язык задания будет определен на сервере, а уведомление отобразится на русском. Возможные значения:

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
- `zh` — китайский

|`scheme` (опциональный)
|`string`
|Цветовая схема виджета капчи. Возможные значения:

- `light` — светлая;
- `dark` — темная.

По умолчанию соответствует цветовой схеме страницы или приложения, куда интегрирована капча

|`notice` (опциональный)
|`object`
|Настройки уведомления об обработке данных. Уведомление отображается только при `invisible: true`. Текст и ссылку в уведомлении изменить нельзя, так как это юридическое уведомление

|`notice`.`position` (опциональный)
|`string`
|Угол страницы, в котором отображается уведомление. Возможные значения:

- `bottom-right` — снизу справа (по умолчанию);
- `bottom-left` — снизу слева;
- `top-right` — сверху справа;
- `top-left` — сверху слева

|`notice`.`hidden` (опциональный)
|`boolean`
|Признак скрытия уведомления. Возможные значения:

- `true` — уведомление скрыто;
- `false` — уведомление отображается (по умолчанию).
Если уведомление об обработке данных скрыто, добавьте свое уведомление

|`notice`.`draggable` (опциональный)
|`boolean`
|Признак перетаскивания уведомления вдоль края экрана. Выбранное место запоминается на этом домене. Возможные значения:

- `true` — перетаскивание разрешено;
- `false` — перетаскивание запрещено (по умолчанию)

|`slowLoadAfter` (опциональный)
|`number`
|Время в миллисекундах, по истечении которого отправляется событие, что виджет капчи еще не загрузился. Значение по умолчанию — `10000`. По истечении этого времени VK Капча SDK отправляет событие `captcha: load slow`. Отправка события не прерывает загрузку капчи
|===

Метод возвращает promise-объект с готовностью капчи:

```console
promise resolve
promise reject <ОШИБКА>
```

Коды ошибок:

[cols="3,7", options="header", width=100%]
|===
|Код
|Причина

|`invalid_link`
|Ошибка ссылки для запуска виджета капчи

|`mount_failed`
|Не удалось монтировать капчу на страницу

|`already_initialized`
|Монтаж капчи на этом экземпляре виджета еще идет или капча уже была смонтирована. После {linkto(#reference-sdk-web-close)[text=captchaWidget.close()]} перед повторным вызовом метода вызовите {linkto(#reference-sdk-web-destroy)[text=captchaWidget.destroy()]}

|`failed`
|Сервис капчи сообщил об ошибке

|`close`
|Пользователь закрыл капчу

|`destroyed`
|Капча снята со страницы методом {linkto(#reference-sdk-web-destroy)[text=captchaWidget.destroy()]}
|===

## {heading(Запустить проверку пользователя)[id=reference-sdk-web-execute]}

Метод `captchaWidget.execute()`:

- запускает проверку пользователя;
- отображает всплывающее окно с капчей, если это задано методом {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]};
- возвращает токен успешного прохождения капчи для передачи бэкенду.

Обычно метод запускается в ответ на целевое действие пользователя, например отправку формы, но может быть вызван и по ответу бэкенда, инициировавшего капчу.

После успешной проверки повторный вызов метода отклоняется с ошибкой `already_checked`. Чтобы запустить следующую проверку на той же загрузке страницы:

- вызовите {linkto(#reference-sdk-web-destroy)[text=captchaWidget.destroy()]};
- смонтируйте капчу заново методом {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} с новой ссылкой из ответа метода {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]}.

Порядок обработки неуспешной проверки невидимой капчи со скрытым окном описан в разделе {linkto(#reference-sdk-web-hide-failure-screens)[text=%text]}.

Пример вызова метода:

```typescript
const successToken = await captchaWidget.execute();
```

Параметры метода `captchaWidget.execute()`:

[cols="3,2,5", options="header", width=100%]
|===
|Параметр
|Тип
|Описание

|`timeout` (опциональный)
|`number`
|Тайм-аут ожидания ответа от сервиса капчи в миллисекундах. Значение по умолчанию — `10000`.

Отсчет начинается с момента вызова метода. Если капча еще загружается, ожидание загрузки входит в тайм-аут.

По истечении тайм-аута promise-объект отклоняется с ошибкой `timeout`, но капча остается на странице: следующий вызов метода `captchaWidget.execute()` уйдет в сервис капчи, как только капча загрузится.

Если капча развернулась в видимое задание, тайм-аут снимается, пользователь решает задание без ограничения по времени
|===

Метод возвращает promise-объект с результатом проверки:

```console
promise resolve <ТОКЕН_ПРОХОЖДЕНИЯ_КАПЧИ>
promise reject <ОШИБКА>
```

Здесь:

- `<ТОКЕН_ПРОХОЖДЕНИЯ_КАПЧИ>` — токен успешного прохождения капчи, если пользователь прошел капчу;
- `<ОШИБКА>` — код ошибки.

Коды ошибок:

[cols="3,7", options="header", width=100%]
|===
|Код
|Причина

|`not_initialized`
|Метод {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} не вызывали или он завершился ошибкой

|`not_passed`
|Пользователь не взаимодействовал с капчей

|`timeout`
|Ответ на проверку не пришел за отведенное время

|`token_expired`
|Время действия токена истекло

|`failed`
|Проверка провалена или ошибка виджета капчи

|`limit_reached`
|Фоновая проверка невидимой капчи завершилась неуспешно: исчерпан лимит попыток.

Код возвращается, только если в методе {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} включен параметр `hideFailureScreens`. Подробнее — в разделе {linkto(#reference-sdk-web-hide-failure-screens)[text=%text]}

|`server_error`
|Фоновая проверка невидимой капчи завершилась неуспешно: сервис капчи вернул ошибку при выполнении проверки.

Код возвращается, только если в методе {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} включен параметр `hideFailureScreens`. Подробнее — в разделе {linkto(#reference-sdk-web-hide-failure-screens)[text=%text]}

|`blocked`
|Фоновая проверка невидимой капчи завершилась неуспешно: сервис не признал пользователя человеком и не предложил видимое задание.

Код возвращается, только если в методе {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} включен параметр `hideFailureScreens`. Подробнее — в разделе {linkto(#reference-sdk-web-hide-failure-screens)[text=%text]}

|`already_checked`
|Проверка уже пройдена

|`close`
|Пользователь закрыл капчу

|`destroyed`
|Капча снята со страницы методом {linkto(#reference-sdk-web-destroy)[text=captchaWidget.destroy()]}
|===

## {heading(Подписаться на события)[id=reference-sdk-web-events-on]}

Для подписки на события используется метод `captchaWidget.on()`. Имена событий доступны как свойства объекта `CaptchaPublicEvents`.

Пример вызова метода:

```typescript
import { CaptchaPublicEvents } from '@vkid/captcha';

captchaWidget.on(CaptchaPublicEvents.SUCCESS, () => setCanSubmit(true));
```

События, на которые можно подписаться:

[cols="3,2,5", options="header", width=100%]
|===
|Событие
|Данные
|Когда отправляется

|`captcha: success`
|`{ token }`
|Проверка пройдена. Во встроенном чекбоксе — в момент нажатия флажка

|`captcha: challenge visible`
|![](../../../../../assets/no.svg "inline")
|Невидимая проверка развернулась в видимое задание

|`captcha: challenge hidden`
|![](../../../../../assets/no.svg "inline")
|Видимое задание свернуто

|`captcha: check failed`
|`{ reason }`
|Фоновая проверка невидимой капчи завершилась неуспешно, а стандартное всплывающее окно с сообщением об ошибке не показано. Событие отправляется, только если в методе {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} включен параметр `hideFailureScreens`. В `reason` приходит тот же код, которым отклонился promise-объект метода {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]}

|`captcha: token expired`
|![](../../../../../assets/no.svg "inline")
|Время действия токена истекло, отправлять его бэкенду уже бессмысленно

|`captcha: load slow`
|`{ slowLoadAfter }`
|Загрузка виджета капчи идет дольше порога `slowLoadAfter`, указанного в методе {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]}. Это не ошибка, капча продолжает грузиться
|===

{note:warn}
Подписывайтесь на события до вызова метода {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]}, иначе ранние события потеряются.
{/note}

При использовании устаревшего метода {linkto(#reference-sdk-web-show)[text=captchaWidget.show()]} события не отправляются. Результат приходит только promise-объектом метода.

## {heading(Отписаться от событий)[id=reference-sdk-web-events-off]}

Чтобы отменить подписку на события, используйте метод `captchaWidget.off()`.

Пример вызова метода:

```typescript
import { CaptchaPublicEvents } from '@vkid/captcha';

captchaWidget.off(CaptchaPublicEvents.SUCCESS, onSuccess);
```

{note:warn}
Передавайте ту же функцию-обработчик, что и в методе {linkto(#reference-sdk-web-events-on)[text=captchaWidget.on()]}. Без нее подписка не отменяется.
{/note}

## {heading(Обработать неуспешную проверку невидимой капчи)[id=reference-sdk-web-hide-failure-screens]}

По умолчанию, когда фоновая проверка невидимой капчи завершается неуспешно, пользователь видит стандартное всплывающее окно с сообщением об ошибке. Чтобы показать вместо него собственное сообщение или применить свой сценарий обработки, включите параметр `hideFailureScreens` в методе {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} вместе с `invisible: true`.

При включенном параметре стандартное всплывающее окно скрывается в трех случаях, перечисленных в таблице ниже. Окно не скрывается, если сервис запросил видимое задание. Если окно скрыто, promise-объект метода {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} отклоняется строковым кодом, а VK Капча SDK отправляет событие `captcha: check failed` с тем же кодом в поле `reason`.

Коды ошибок:

[cols="3,7", options="header", width=100%]
|===
|Код
|Причина

|`limit_reached`
|Исчерпан лимит попыток

|`server_error`
|Сервис капчи вернул ошибку при выполнении проверки

|`blocked`
|Сервис не признал пользователя человеком и не предложил видимое задание
|===

В TypeScript вместо строковых кодов можно использовать перечисление `CaptchaCheckFailureReason`, а вместо имени события — `CaptchaPublicEvents.CHECK_FAILED`.

Если проверка пройдена, метод {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} вернет токен. Если сервис запрашивает видимое задание, VK Капча SDK откроет его и отправит событие `captcha: challenge visible` без данных, а promise-объект продолжит ждать результата задания. При выключенном параметре и в видимых режимах действует прежнее поведение.

Обработать неуспешную проверку можно двумя способами: через отклонение promise-объекта метода {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} или через событие `captcha: check failed`.

При обоих способах VK Капча SDK вызывает метод `Object.values`. В браузерах без этого метода, например в Google Chrome версий 52 и 53, подключите полифилл до {linkto(../../../instructions/connect-web/connect-web-install#captcha-connect-web-install)[text=загрузки VK Капча SDK]}.

Пример обработки через отклонение promise-объекта метода {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]}:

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

- Обработчик отправки подключается до вызова {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]}. Пока капча не готова или монтаж завершился ошибкой, отправка формы отменяется.
- `showCaptchaFailure()` и `submitForm()` — функции вашего приложения. `showCaptchaFailure()` показывает ошибки монтажа и проверки.
- `form` — HTML-форма приложения.
- `link` — ссылка для запуска капчи, полученная от бэкенда.
- `submitForm()` возвращает promise-объект, который завершается после отправки формы и обработки возможных ошибок.
- Флаг `ready` не дает отправить форму, пока капча не смонтирована.
- Флаг `submitting` не дает отправить форму повторно, пока идет проверка или отправка формы.
- Функция `disposeCaptcha()` снимает обработчик отправки и удаляет виджет. Флаг `disposed` не дает показать ошибку или отправить токен, если результат пришел после ее вызова.
- В обработчик `catch` попадают все отклонения метода {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]}: три кода неуспешной проверки и остальные коды ошибок, например `timeout`.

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

- Обработчик отправки подключается до вызова {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]}. Пока капча не готова или монтаж завершился ошибкой, отправка формы отменяется.
- `showCaptchaFailure()`, `submitForm()` и `showCaptchaError()` — функции вашего приложения.
- `form` — HTML-форма приложения.
- `link` — ссылка для запуска капчи, полученная от бэкенда.
- В `failureReasons` перечислены три кода неуспешной проверки значениями перечисления `CaptchaCheckFailureReason`.
- Флаги `ready`, `submitting` и `disposed` и функция `disposeCaptcha()` работают так же, как в первом примере.
- При неуспешной проверке promise-объект отклоняется, но сообщение показывает подписка на событие. Без обработки отклонения promise-объекта браузер сообщит об ошибке `unhandledrejection`. Ошибки монтажа и остальные ошибки метода {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} показывает `showCaptchaError()`.
- Фильтр `failureReasons` нужен, чтобы сообщение не показалось дважды: для трех кодов неуспешной проверки его показывает подписка на событие, а `catch` эти коды пропускает.


После неуспешной проверки повторный вызов метода {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} на той же загрузке страницы вернет тот же код, а событие `captcha: check failed` придет снова. Новый запрос проверки при этом не отправится. Чтобы дать пользователю еще одну попытку, получите у бэкенда свежую ссылку методом {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]} и вызовите `disposeCaptcha()` из примера. Затем создайте новый виджет и смонтируйте его на той же форме, повторив пример с новой ссылкой. Перезагружать страницу не нужно.

## {heading(Скрыть капчу)[id=reference-sdk-web-hide-popup]}

Метод `captchaWidget.hidePopup()` скрывает виджет капчи, не прерывая проверку. Сервис продолжает работать, повторный показ виджета мгновенный. Метод ничего не возвращает в ответе.

Пример вызова метода:

```typescript
captchaWidget.hidePopup();
```

## {heading(Показать капчу)[id=reference-sdk-web-show-popup]}

Метод `captchaWidget.showPopup()` возвращает виджет капчи на экран. Прохождение и состояние проверки при этом не сбрасываются. Метод ничего не возвращает в ответе.

VK Капча SDK вызывает этот метод автоматически при переходе невидимой проверки в видимое задание.

Пример вызова метода:

```typescript
captchaWidget.showPopup();
```

## {heading(Закрыть капчу)[id=reference-sdk-web-close]}

Метод `captchaWidget.close()` закрывает виджет капчи. Метод ничего не возвращает в ответе.

Пример вызова метода:

```typescript
captchaWidget.close();
```

## {heading(Снять капчу со страницы)[id=reference-sdk-web-destroy]}

Метод `captchaWidget.destroy()` убирает капчу со страницы и возвращает виджет в исходное состояние: после него на той же загрузке страницы можно смонтировать следующую капчу методом {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]}. Метод ничего не возвращает в ответе.

Метод нужен одностраничным приложениям (SPA, Single Page Application), где экраны сменяются без перезагрузки страницы. В этом случае капча привязывается к жизненному циклу экрана: при появлении экрана вызывается метод {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]}, при уходе с экрана снимается обработчик отправки формы, если вы его добавляли, и вызывается `captchaWidget.destroy()`. Если вы используете примеры из раздела {linkto(#reference-sdk-web-hide-failure-screens)[text=%text]}, при уходе с экрана достаточно вызвать `disposeCaptcha()`. У каждого экрана своя капча-сессия и своя ссылка. Если вызвать {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} у того же экземпляра виджета, пока монтаж еще идет или капча уже смонтирована, promise-объект отклоняется с ошибкой `already_initialized`.

Каждому экрану нужен свой экземпляр `CaptchaWidget`. Одновременно на странице должен работать только один экземпляр капчи. При переходе между экранами сначала вызовите `captchaWidget.destroy()` на текущем экземпляре, а затем создайте и смонтируйте новый.

Для следующей капчи рекомендуем получить у бэкенда свежую ссылку методом {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]}. Запрашивайте ссылку в том же коде, который вызывает {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} на следующем экране.

Обрабатывайте отклонение promise-объекта с ошибкой `destroyed`. Метод `captchaWidget.destroy()` отклоняет незавершенные promise-объекты методов {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} и {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} с ошибкой `destroyed`. В React StrictMode эффект в режиме разработки выполняется дважды, поэтому первый вызов {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} отклоняется всегда — в консоли это выглядит как необработанное отклонение promise-объекта.

Перед вызовом {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} проверяйте, что экран еще активен. Между запросом ссылки и ответом бэкенда пользователь может уйти с экрана. Вызванный после этого `captchaWidget.destroy()` ничего не сделает, потому что капча еще не смонтирована, а вызванный следом {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} смонтирует ее на покинутом экране.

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

## {heading(Отобразить капчу)[id=reference-sdk-web-show]}

Метод `captchaWidget.show()` отображает виджет капчи пользователю в веб-приложении и используется в случаях, когда решение о необходимости проверки пользователя принимает бэкенд. Виджет капчи отображается во всплывающем окне (`iframe`).

Параметры метода:

[cols="3,2,5", options="header", width=100%]
|===
|Параметр
|Тип
|Описание

|`container` (обязательный)
|`HTMLElement`
|HTML-элемент, в котором нужно отобразить виджет с капчей

|`view` (обязательный)
|`string`
|Вид капчи. Возможные значения:

- `popup` — всплывающее окно;
- `block` — блок

|`link` (опциональный)
|`string`
|Ссылка для запуска виджета капчи, полученная в параметре `link` в ответе метода {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]}.

Заменяет устаревший параметр `iframeSrc`. Должен быть указан один из двух параметров.

|`iframeSrc` (опциональный)
|`string`
|Устаревший параметр, оставлен для совместимости. Новый параметр — `link`. Должен быть указан один из двух параметров.

Ссылка для запуска виджета во фронтенде вашего приложения, полученная в параметре `link` в ответе метода {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]}. Содержит сессионный токен и метаданные:

- `domain` — домен, на котором будет использована капча;
- `session_token` — сессионный токен;
- `variant` — вид отображения капчи (`block` или `popup`)

|`captchaType` (опциональный)
|`string`
|Тип капчи. Возможное значение — `type_1` (по умолчанию)

|`autofocus` (опциональный)
|`boolean`
|Признак автофокусировки капчи. Используется только для значения `block` в аргументе `view`. Возможные значения:

- `true` — автофокус включен (по умолчанию). Фокус на странице будет перемещен на веб-элемент с капчей.
- `false` — автофокус отключен. Фокус на странице останется на том же месте, где и был до появления веб-элемента с капчей

|`scheme` (опциональный)
|`string`
|Цветовая схема виджета с капчей. Возможные значения:

- `light` — светлая;
- `dark` — темная.

По умолчанию соответствует цветовой схеме страницы или приложения, куда интегрирована капча

|`lang` (опциональный)
|`string`
|Язык локализации. Если не указан, значение будет определено на сервере. Возможные значения:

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
- `zh` — китайский

|`onClose` (опциональный)
|`() => void`
|Callback-уведомление о закрытии капчи
|===

Метод возвращает promise-объект с результатом прохождения капчи:

```console
promise resolve <ТОКЕН_ПРОХОЖДЕНИЯ_КАПЧИ>
promise reject <ОШИБКА>
```

Здесь:

- `<ТОКЕН_ПРОХОЖДЕНИЯ_КАПЧИ>` — токен успешного прохождения капчи, если пользователь прошел капчу;
- `<ОШИБКА>` — ошибка `close`, если пользователь закрыл окно капчи.
