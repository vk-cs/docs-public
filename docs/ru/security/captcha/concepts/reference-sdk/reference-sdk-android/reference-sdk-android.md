# {heading(Справочник SDK для Android)[id=captcha-concepts-reference-sdk-android]}

## {heading(Системные требования)[id=reference-sdk-android-requirements]}

{include(../../../../../_includes/_captcha-requirements.md)[tags=captcha-req-android]}

## {heading(Отобразить капчу)[id=reference-sdk-android-show]}

Метод `VKCaptcha.openCaptcha()` отображает капчу пользователю в Android-приложении. Капча отображается как `Activity` и интегрируется в навигацию приложения.

Параметры метода:

[cols="3,2,5", options="header", width=100%]
|===
|Параметр
|Тип
|Описание

|`domain` (обязательный)
|`String`
|Домен для получения токена после прохождения капчи. Должен соответствовать домену, указанному в `redirectUri`

|`redirectUri` (обязательный)
|`String`
|Ссылка для запуска виджета капчи во фронтенде вашего приложения, полученная в параметре `link` в ответе метода {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]}. Содержит сессионный токен и метаданные:

- `domain` — домен, на котором будет использована капча;
- `session_token` — сессионный токен;
- `variant` — вид отображения капчи (`block` или `popup`)

|`listener` (обязательный)
|`VKCaptchaResultListener`
|Обработчик, которому VK Капча SDK передает результат проверки. Подробнее — в разделе {linkto(#reference-sdk-android-result)[text=%text]}
|===

Пример вызова метода:

```kotlin
VKCaptcha.openCaptcha(
    domain = domain,
    redirectUri = captchaUrl,
    listener = listener,
)
```

## {heading(Запустить невидимую проверку)[id=reference-sdk-android-invisible]}

{note:info}
Метод доступен в VK Капча SDK начиная с версии 1.0.0.
{/note}

Метод `VKCaptcha.openInvisibleCaptcha()` запускает проверку в фоне ({linkto(../../about#captcha-about-types)[text=невидимая капча]}). Если сервис оценит пользователя как подозрительного, VK Капча SDK автоматически покажет видимую капчу.

Параметры метода:

[cols="3,2,5", options="header", width=100%]
|===
|Параметр
|Тип
|Описание

|`domain` (обязательный)
|`String`
|Домен для получения токена после прохождения капчи. Должен соответствовать домену, указанному в `redirectUri`

|`redirectUri` (обязательный)
|`String`
|Ссылка для запуска невидимой капчи, полученная от бэкенда. Должна использовать протокол HTTPS

|`listener` (обязательный)
|`VKCaptchaResultListener`
|Обработчик, которому VK Капча SDK передает результат проверки. Подробнее — в разделе {linkto(#reference-sdk-android-result)[text=%text]}
|===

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

Типы ошибок приведены в разделе {linkto(#reference-sdk-android-result)[text=%text]}.

## {heading(Обработать результат проверки)[id=reference-sdk-android-result]}

VK Капча SDK передает в `VKCaptchaResultListener.onResult()` значение типа `VKCaptchaResult` для видимой и невидимой капчи. При `VKCaptchaResult.Success` передайте токен бэкенду вашего приложения, чтобы он валидировал его методом {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.validate]}.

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

[cols="3,7", options="header", width=100%]
|===
|Тип `VKCaptchaError`
|Описание

|`NetworkError`
|Не удалось загрузить страницу капчи, например из-за ошибки сети или ошибки HTTP

|`IllegalArgumentError`
|Ошибка в переданных параметрах, например если ссылка для невидимой капчи использует протокол HTTP

|`Cancelled`
|Пользователь закрыл капчу или приложение отменило проверку

|`WebviewIsUpdatingError`
|Не удалось инициализировать Android System WebView, например во время его обновления

|`Failed`
|Сервис отклонил проверку или ее не удалось завершить, например из-за некорректного ответа страницы

|`TokenExpired`
|Сессия невидимой проверки истекла. Получите новую ссылку от бэкенда и запустите проверку снова

|`Timeout`
|Истекло время ожидания загрузки страницы, результата скрытой проверки или показа видимой капчи

|`AlreadyInProgress`
|VK Капча SDK отклонил вызов: невидимая проверка запущена во время активной капчи или другая капча запущена во время невидимой проверки
|===

## {heading(Закрыть капчу)[id=reference-sdk-android-close]}

Метод `VKCaptcha.closeCaptcha()` отменяет активную проверку. Если видимая капча уже открыта, метод закрывает ее.

При отмене VK Капча SDK передает в {linkto(#reference-sdk-android-result)[text=VKCaptchaResultListener.onResult()]} ошибку `VKCaptchaError.Cancelled`. Если пользователь или приложение закрывает экран с сообщением об ошибке невидимой проверки, VK Капча SDK возвращает `VKCaptchaError.Failed`.

Пример вызова метода:

```kotlin
VKCaptcha.closeCaptcha()
```

## {heading(Получить токен успешного прохождения капчи)[id=reference-sdk-android-token]}

Метод `VKCaptcha.getToken()` возвращает токен успешного прохождения капчи.

Пример вызова метода:

```kotlin
val token = VKCaptcha.getToken("<ДОМЕН>")
```

## {heading(Выбрать язык капчи)[id=reference-sdk-android-lang]}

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
