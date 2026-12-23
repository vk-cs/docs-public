# {heading(Android үшін SDK анықтамалығы)[id=captcha-concepts-reference-sdk-android]}

{include(/kz/_includes/_translated_by_ai_kz.md)}

## {heading(Жүйелік талаптар)[id=reference-sdk-android-requirements]}

{include(../../../../../_includes/_captcha-requirements.md)[tags=captcha-req-android]}

## {heading(Капчаны көрсету)[id=reference-sdk-android-show]}

`VKCaptcha.openCaptcha()` әдісі капчаны Android-қосымшасында пайдаланушыға көрсетеді. Капча `Activity` ретінде көрсетіледі және қосымшаның навигациясына интеграцияланады.

Әдіс параметрлері:

[cols="3,2,5", options="header", width=100%]
|===
|Параметр
|Түрі
|Сипаттамасы

|`domain` (міндетті)
|`String`
|Капчадан өткеннен кейін токен алу үшін домен. `redirectUri`-де көрсетілген доменге сәйкес болуы тиіс

|`redirectUri` (міндетті)
|`String`
|Қосымшаңыздың фронтендінде капча виджетін іске қосуға арналған сілтеме, {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]} әдісінің жауабындағы `link` параметрінде алынған. Сеанс токенін және метадеректерді қамтиды:

- `domain` — капча қолданылатын домен;
- `session_token` — сеанс токені;
- `variant` — капчаның көрсетілу түрі (`block` немесе `popup`)

|`listener` (міндетті)
|`VKCaptchaResultListener`
|VK Капча SDK тексеру нәтижесін жіберетін өңдеуші. Толығырақ — {linkto(#reference-sdk-android-result)[text=%text]} бөлімінде
|===

Әдісті шақыру мысалы:

```kotlin
VKCaptcha.openCaptcha(
    domain = domain,
    redirectUri = captchaUrl,
    listener = listener,
)
```

## {heading(Көрінбейтін тексеруді іске қосу)[id=reference-sdk-android-invisible]}

{note:info}
Әдіс VK Капча SDK-да 1.0.0 нұсқасынан бастап қолжетімді.
{/note}

`VKCaptcha.openInvisibleCaptcha()` әдісі тексеруді фондық режимде ({linkto(../../about#captcha-about-types)[text=көрінбейтін капча]}) іске қосады. Егер сервис пайдаланушыны күдікті деп бағаласа, VK Капча SDK автоматты түрде көрінетін капчаны көрсетеді.

Әдіс параметрлері:

[cols="3,2,5", options="header", width=100%]
|===
|Параметр
|Түрі
|Сипаттамасы

|`domain` (міндетті)
|`String`
|Капчадан өткеннен кейін токен алу үшін домен. `redirectUri`-де көрсетілген доменге сәйкес болуы тиіс

|`redirectUri` (міндетті)
|`String`
|Бэкендтен алынған, көрінбейтін капчаны іске қосуға арналған сілтеме. HTTPS протоколын пайдалануы тиіс

|`listener` (міндетті)
|`VKCaptchaResultListener`
|VK Капча SDK тексеру нәтижесін жіберетін өңдеуші. Толығырақ — {linkto(#reference-sdk-android-result)[text=%text]} бөлімінде
|===

VK Капча SDK бетті жүктеуге және жасырын тексеру нәтижесін күтуге 10 секунд бөледі. VK Капча SDK көрінетін капчаны немесе қате туралы хабарламасы бар экранды көрсеткенде уақыт есептеуі тоқтайды. Пайдаланушы тапсырманы уақыт шектеуінсіз шешеді.

Әдісті мақсатты әрекеттің, мысалы, форманы жіберу өңдеушісінен шақырыңыз және ағымдағы тексеру үшін сілтемені беріңіз. Жаңа тексеру үшін бэкендтен жаңа сілтеме алыңыз.

Әдісті шақыру мысалы:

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

Қате түрлері {linkto(#reference-sdk-android-result)[text=%text]} бөлімінде келтірілген.

## {heading(Тексеру нәтижесін өңдеу)[id=reference-sdk-android-result]}

VK Капча SDK көрінетін және көрінбейтін капча үшін `VKCaptchaResultListener.onResult()` әдісіне `VKCaptchaResult` түріндегі мән береді. `VKCaptchaResult.Success` алған кезде токенді қосымшаңыздың бэкендіне жіберіңіз, сонда ол токенді {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.validate]} әдісімен валидациялайды.

VK Капча SDK `onResult()` әдісін фондық ағында шақыруы мүмкін. Өңдеуші интерфейсті жаңартса, жаңартуды басты ағында орындаңыз.

Нәтижені өңдеу мысалы:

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

Мұнда `sendRequestWithToken()` мен `handleCaptchaError()` — қосымшаңыздың әдістері.

`VKCaptchaResult.Success` токенді (`token: String`), ал `VKCaptchaResult.Error` қатені (`error: VKCaptchaError`) қамтиды. Екі нәтиже де `domain: String?` өрісін қамтиды. Тексеру тоқтатылғанда бұл өрістің мәні — `null`.

Қате түрлері:

[cols="3,7", options="header", width=100%]
|===
|`VKCaptchaError` түрі
|Сипаттамасы

|`NetworkError`
|Капча бетін жүктеу мүмкін болмады, мысалы, желі қатесі немесе HTTP қатесі себебінен

|`IllegalArgumentError`
|Берілген параметрлердегі қате, мысалы, көрінбейтін капчаға арналған сілтеме HTTP протоколын пайдаланса

|`Cancelled`
|Пайдаланушы капчаны жапты немесе қосымша тексеруді тоқтатты

|`WebviewIsUpdatingError`
|Android System WebView инициализациялау мүмкін болмады, мысалы, ол жаңартылып жатқанда

|`Failed`
|Сервис тексеруді қабылдамады немесе оны аяқтау мүмкін болмады, мысалы, беттің дұрыс емес жауабы себебінен

|`TokenExpired`
|Көрінбейтін тексерудің сеанс мерзімі өтті. Бэкендтен жаңа сілтеме алыңыз және тексеруді қайта іске қосыңыз

|`Timeout`
|Бетті жүктеу, жасырын тексеру нәтижесін күту немесе көрінетін капчаны көрсету үшін берілген уақыт өтті

|`AlreadyInProgress`
|VK Капча SDK шақыруды қабылдамады: көрінбейтін тексеру белсенді капча кезінде іске қосылды немесе көрінбейтін тексеру кезінде басқа капча іске қосылды
|===

## {heading(Капчаны жабу)[id=reference-sdk-android-close]}

`VKCaptcha.closeCaptcha()` әдісі белсенді тексеруді тоқтатады. Егер көрінетін капча әлдеқашан ашық болса, әдіс оны жабады.

Тексеру тоқтатылғанда VK Капча SDK {linkto(#reference-sdk-android-result)[text=VKCaptchaResultListener.onResult()]} әдісіне `VKCaptchaError.Cancelled` қатесін жібереді. Егер пайдаланушы немесе қосымша көрінбейтін тексеруде қате туралы хабарламасы бар экранды жапса, VK Капча SDK `VKCaptchaError.Failed` қатесін қайтарады.

Әдісті шақыру мысалы:

```kotlin
VKCaptcha.closeCaptcha()
```

## {heading(Капчадан сәтті өту токенін алу)[id=reference-sdk-android-token]}

`VKCaptcha.getToken()` әдісі капчадан сәтті өту токенін қайтарады.

Әдісті шақыру мысалы:

```kotlin
val token = VKCaptcha.getToken("<ДОМЕН>")
```

## {heading(Капча тілін таңдау)[id=reference-sdk-android-lang]}

`VKCaptcha.setLocale()` әдісі капчаның локализация тілін орнатады. Әдепкі бойынша жүйелік тіл қолданылады.

Мүмкін мәндер:

- `ru` — орыс;
- `be` — белорус;
- `de` — неміс;
- `en` — ағылшын;
- `es` — испан;
- `fr` — француз;
- `kk` — қазақ;
- `pl` — поляк;
- `tr` — түрік;
- `uk` — украин;
- `uz` — өзбек.

Әдісті шақыру мысалы:

```kotlin
VKCaptcha.setLocale(Locale("ru"))
```
