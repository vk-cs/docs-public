# Android үшін SDK анықтамалығы {params[number=1;position=prefix;anchor=captcha-concepts-reference-sdk-android]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Жүйелік талаптар {params[number=1.1;position=prefix;anchor=reference-sdk-android-requirements]}


- Android 5.0-нұсқасы (API 21) және одан жоғары;
- Java 11-нұсқасы және одан жоғары;
- Kotlin 1.9.0-нұсқасы және одан жоғары.

## Капчаны көрсету {params[number=1.2;position=prefix;anchor=reference-sdk-android-show]}

`VKCaptcha.openCaptcha()` әдісі капчаны Android-қосымшасында пайдаланушыға көрсетеді. Капча `Activity` ретінде көрсетіледі және қосымшаның навигациясына интеграцияланады.

Әдіс параметрлері:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Түрі</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`domain` (міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`String`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капчадан өткеннен кейін токен алу үшін домен. `redirectUri`-де көрсетілген доменге сәйкес болуы тиіс</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`redirectUri` (міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`String`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қосымшаңыздың фронтендінде капча виджетін іске қосуға арналған сілтеме, [GET /captchaNotRobot.createSession](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) әдісінің жауабындағы `link` параметрінде алынған. Сеанс токенін және метадеректерді қамтиды:

- `domain` — капча қолданылатын домен;
- `session_token` — сеанс токені;
- `variant` — капчаның көрсетілу түрі (`block` немесе `popup`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`listener` (міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VKCaptchaResultListener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VK Капча SDK тексеру нәтижесін жіберетін өңдеуші. Толығырақ — [Тексеру нәтижесін өңдеу](#reference-sdk-android-result) бөлімінде</p></td>
</tr>
</tbody>
</table>

Әдісті шақыру мысалы:

```kotlin
VKCaptcha.openCaptcha(
    domain = domain,
    redirectUri = captchaUrl,
    listener = listener,
)
```

## Көрінбейтін тексеруді іске қосу {params[number=1.3;position=prefix;anchor=reference-sdk-android-invisible]}

<info>


Әдіс VK Капча SDK-да 1.0.0 нұсқасынан бастап қолжетімді.

</info>

`VKCaptcha.openInvisibleCaptcha()` әдісі тексеруді фондық режимде ([көрінбейтін капча](../../about#captcha-about-types)) іске қосады. Егер сервис пайдаланушыны күдікті деп бағаласа, VK Капча SDK автоматты түрде көрінетін капчаны көрсетеді.

Әдіс параметрлері:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Түрі</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`domain` (міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`String`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капчадан өткеннен кейін токен алу үшін домен. `redirectUri`-де көрсетілген доменге сәйкес болуы тиіс</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`redirectUri` (міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`String`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бэкендтен алынған, көрінбейтін капчаны іске қосуға арналған сілтеме. HTTPS протоколын пайдалануы тиіс</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`listener` (міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VKCaptchaResultListener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VK Капча SDK тексеру нәтижесін жіберетін өңдеуші. Толығырақ — [Тексеру нәтижесін өңдеу](#reference-sdk-android-result) бөлімінде</p></td>
</tr>
</tbody>
</table>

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

Қате түрлері [Тексеру нәтижесін өңдеу](#reference-sdk-android-result) бөлімінде келтірілген.

## Тексеру нәтижесін өңдеу {params[number=1.4;position=prefix;anchor=reference-sdk-android-result]}

VK Капча SDK көрінетін және көрінбейтін капча үшін `VKCaptchaResultListener.onResult()` әдісіне `VKCaptchaResult` түріндегі мән береді. `VKCaptchaResult.Success` алған кезде токенді қосымшаңыздың бэкендіне жіберіңіз, сонда ол токенді [GET /captchaNotRobot.validate](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) әдісімен валидациялайды.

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

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 70%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">`VKCaptchaError` түрі</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NetworkError`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча бетін жүктеу мүмкін болмады, мысалы, желі қатесі немесе HTTP қатесі себебінен</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`IllegalArgumentError`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Берілген параметрлердегі қате, мысалы, көрінбейтін капчаға арналған сілтеме HTTP протоколын пайдаланса</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Cancelled`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы капчаны жапты немесе қосымша тексеруді тоқтатты</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`WebviewIsUpdatingError`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Android System WebView инициализациялау мүмкін болмады, мысалы, ол жаңартылып жатқанда</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Failed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис тексеруді қабылдамады немесе оны аяқтау мүмкін болмады, мысалы, беттің дұрыс емес жауабы себебінен</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`TokenExpired`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Көрінбейтін тексерудің сеанс мерзімі өтті. Бэкендтен жаңа сілтеме алыңыз және тексеруді қайта іске қосыңыз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бетті жүктеу, жасырын тексеру нәтижесін күту немесе көрінетін капчаны көрсету үшін берілген уақыт өтті</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AlreadyInProgress`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VK Капча SDK шақыруды қабылдамады: көрінбейтін тексеру белсенді капча кезінде іске қосылды немесе көрінбейтін тексеру кезінде басқа капча іске қосылды</p></td>
</tr>
</tbody>
</table>

## Капчаны жабу {params[number=1.5;position=prefix;anchor=reference-sdk-android-close]}

`VKCaptcha.closeCaptcha()` әдісі белсенді тексеруді тоқтатады. Егер көрінетін капча әлдеқашан ашық болса, әдіс оны жабады.

Тексеру тоқтатылғанда VK Капча SDK [VKCaptchaResultListener.onResult()](#reference-sdk-android-result) әдісіне `VKCaptchaError.Cancelled` қатесін жібереді. Егер пайдаланушы немесе қосымша көрінбейтін тексеруде қате туралы хабарламасы бар экранды жапса, VK Капча SDK `VKCaptchaError.Failed` қатесін қайтарады.

Әдісті шақыру мысалы:

```kotlin
VKCaptcha.closeCaptcha()
```

## Капчадан сәтті өту токенін алу {params[number=1.6;position=prefix;anchor=reference-sdk-android-token]}

`VKCaptcha.getToken()` әдісі капчадан сәтті өту токенін қайтарады.

Әдісті шақыру мысалы:

```kotlin
val token = VKCaptcha.getToken("<ДОМЕН>")
```

## Капча тілін таңдау {params[number=1.7;position=prefix;anchor=reference-sdk-android-lang]}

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
