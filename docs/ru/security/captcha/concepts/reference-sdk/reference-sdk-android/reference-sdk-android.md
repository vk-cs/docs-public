# Справочник SDK для Android {params[number=1;position=prefix;anchor=captcha-concepts-reference-sdk-android]}

## Системные требования {params[number=1.1;position=prefix;anchor=reference-sdk-android-requirements]}


- Android версии 5.0 (API 21) и выше;
- Java версии 11 и выше;
- Kotlin версии 1.9.0 и выше.

## Отобразить капчу {params[number=1.2;position=prefix;anchor=reference-sdk-android-show]}

Метод `VKCaptcha.openCaptcha()` отображает капчу пользователю в Android-приложении. Капча отображается как `Activity` и интегрируется в навигацию приложения.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`domain` (обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`String`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Домен для получения токена после прохождения капчи. Должен соответствовать домену, указанному в `redirectUri`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`redirectUri` (обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`String`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ссылка для запуска виджета капчи во фронтенде вашего приложения, полученная в параметре `link` в ответе метода [GET /captchaNotRobot.createSession](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha). Содержит сессионный токен и метаданные:

- `domain` — домен, на котором будет использована капча;
- `session_token` — сессионный токен;
- `variant` — вид отображения капчи (`block` или `popup`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`listener` (обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VKCaptchaResultListener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обработчик, которому VK Капча SDK передает результат проверки. Подробнее — в разделе [Обработать результат проверки](#reference-sdk-android-result)</p></td>
</tr>
</tbody>
</table>

Пример вызова метода:

```kotlin
VKCaptcha.openCaptcha(
    domain = domain,
    redirectUri = captchaUrl,
    listener = listener,
)
```

## Запустить невидимую проверку {params[number=1.3;position=prefix;anchor=reference-sdk-android-invisible]}

<info>


Метод доступен в VK Капча SDK начиная с версии 1.0.0.

</info>

Метод `VKCaptcha.openInvisibleCaptcha()` запускает проверку в фоне ([невидимая капча](../../about#captcha-about-types)). Если сервис оценит пользователя как подозрительного, VK Капча SDK автоматически покажет видимую капчу.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`domain` (обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`String`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Домен для получения токена после прохождения капчи. Должен соответствовать домену, указанному в `redirectUri`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`redirectUri` (обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`String`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ссылка для запуска невидимой капчи, полученная от бэкенда. Должна использовать протокол HTTPS</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`listener` (обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VKCaptchaResultListener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обработчик, которому VK Капча SDK передает результат проверки. Подробнее — в разделе [Обработать результат проверки](#reference-sdk-android-result)</p></td>
</tr>
</tbody>
</table>

VK Капча SDK отводит 10 секунд на загрузку страницы и ожидание результата скрытой проверки. Отсчет времени останавливается, когда VK Капча SDK показывает видимую капчу или экран с сообщением об ошибке. Пользователь решает задание без ограничения по времени.

Вызовите метод из обработчика целевого действия, например отправки формы, и передайте ссылку для текущей проверки. Для новой проверки получите свежую ссылку от бэкенда.

Пример вызова метода:

```kotlin
fun startCaptcha(
    domain: String,
    captchaUrl: String,
    listener: VKCaptchaResultListener,
) {
    VKCaptcha.openInvisibleCaptcha(
        domain = domain,
        redirectUri = captchaUrl,
        listener = listener,
    )
}
```

Типы ошибок приведены в разделе [Обработать результат проверки](#reference-sdk-android-result).

## Обработать результат проверки {params[number=1.4;position=prefix;anchor=reference-sdk-android-result]}

VK Капча SDK передает в `VKCaptchaResultListener.onResult()` значение типа `VKCaptchaResult` для видимой и невидимой капчи. При `VKCaptchaResult.Success` передайте токен бэкенду вашего приложения, чтобы он валидировал его методом [GET /captchaNotRobot.validate](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha).

VK Капча SDK может вызвать `onResult()` в фоновом потоке. Если обработчик обновляет интерфейс, выполняйте обновление в главном потоке.

Пример обработки результата:

```kotlin
val listener = object : VKCaptchaResultListener {
    override fun onResult(result: VKCaptchaResult) {
        when (result) {
            is VKCaptchaResult.Success -> sendRequestWithToken(result.token)
            is VKCaptchaResult.Error -> {
                if (result.error !is VKCaptchaError.Cancelled) {
                    handleCaptchaError(result.error)
                }
            }
        }
    }
}
```

Здесь `sendRequestWithToken()` и `handleCaptchaError()` — методы вашего приложения.

`VKCaptchaResult.Success` содержит токен (`token: String`), а `VKCaptchaResult.Error` — ошибку (`error: VKCaptchaError`). Оба результата содержат поле `domain: String?`. При отмене проверки значение этого поля — `null`.

Типы ошибок:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 70%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Тип `VKCaptchaError`</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NetworkError`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Не удалось загрузить страницу капчи, например из-за ошибки сети или ошибки HTTP</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`IllegalArgumentError`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ошибка в переданных параметрах, например если ссылка для невидимой капчи использует протокол HTTP</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Cancelled`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пользователь закрыл капчу или приложение отменило проверку</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`WebviewIsUpdatingError`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Не удалось инициализировать Android System WebView, например во время его обновления</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Failed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис отклонил проверку или ее не удалось завершить, например из-за некорректного ответа страницы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`TokenExpired`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сессия невидимой проверки истекла. Получите новую ссылку от бэкенда и запустите проверку снова</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Истекло время ожидания загрузки страницы, результата скрытой проверки или показа видимой капчи</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AlreadyInProgress`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VK Капча SDK отклонил вызов: невидимая проверка запущена во время активной капчи или другая капча запущена во время невидимой проверки</p></td>
</tr>
</tbody>
</table>

## Закрыть капчу {params[number=1.5;position=prefix;anchor=reference-sdk-android-close]}

Метод `VKCaptcha.closeCaptcha()` отменяет активную проверку. Если видимая капча уже открыта, метод закрывает ее.

При отмене VK Капча SDK передает в [VKCaptchaResultListener.onResult()](#reference-sdk-android-result) ошибку `VKCaptchaError.Cancelled`. Если пользователь или приложение закрывает экран с сообщением об ошибке невидимой проверки, VK Капча SDK возвращает `VKCaptchaError.Failed`.

Пример вызова метода:

```kotlin
VKCaptcha.closeCaptcha()
```

## Получить токен успешного прохождения капчи {params[number=1.6;position=prefix;anchor=reference-sdk-android-token]}

Метод `VKCaptcha.getToken()` возвращает токен успешного прохождения капчи.

Пример вызова метода:

```kotlin
val token = VKCaptcha.getToken("<ДОМЕН>")
```

## Выбрать язык капчи {params[number=1.7;position=prefix;anchor=reference-sdk-android-lang]}

Метод `VKCaptcha.setLocale()` устанавливает язык локализации капчи. По умолчанию используется системный язык.

Возможные значения:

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
- `uz` — узбекский.

Пример вызова метода:

```kotlin
VKCaptcha.setLocale(Locale("ru"))
```
