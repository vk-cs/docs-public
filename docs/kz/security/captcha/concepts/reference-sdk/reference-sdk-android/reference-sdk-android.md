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
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капчадан өткеннен кейін токен алу үшін домен. `redirectUri`-де көрсетілген доменге сәйкес болуы тиіс</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`redirectUri` (міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қосымшаңыздың фронтендінде капча виджетін іске қосуға арналған сілтеме, [GET /captchaNotRobot.createSession](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) әдісінің жауабындағы `link` параметрінде алынған. Сеанс токенін және метадеректерді қамтиды:

- `domain` — капча қолданылатын домен;
- `session_token` — сеанс токені;
- `variant` — капчаның көрсетілу түрі (`block` немесе `popup`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`listener` (міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VKCaptchaResultListener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кері байланыс функциясы (callback), капчадан өту аяқталғаннан кейін шақырылады</p></td>
</tr>
</tbody>
</table>

Әдісті шақыру мысалы:

```kotlin
VKCaptcha.openCaptcha(
domain = domain,
redirectUri = captchaUrl,
listener = listener
)
```

## Капчадан өту нәтижесін алу {params[number=1.3;position=prefix;anchor=reference-sdk-android-result]}

`VKCaptchaResultListener` интерфейсі капчадан өту нәтижесін қайтарады.

Мысал:

```kotlin
interface VKCaptchaResultListener {
    fun onResult(result: VKCaptchaResult) {
        when (result) {
            is VKCaptchaResult.Success -> {
                val token = result.token
                repeatRequest(token)
            }
            is VKCaptchaResult.Error -> {
                // Қатені немесе капчаны жабуды өңдеу
            }
        }
    }
}
```

Мұнда:

- `VKCaptchaResult` — капчадан өту нәтижесі бар sealed-клас:

  - `VKCaptchaResult.Success` капчадан сәтті өту токенін (`token: String`) және капча орындалған доменді (`domain: String?`) қайтарады;
  - `VKCaptchaResult.Error` капчадан өту кезінде орын алған қатені (`error: VKCaptchaError`) және капча орындалған доменді (`domain: String?`) қайтарады.

- `VKCaptchaError` — капчадан өту кезінде орын алатын қателері бар sealed-клас:

  - `NetworkError(message, error)` — желі қатесі;
  - `IllegalArgumentError(message)` — берілген параметрлердегі қате;
  - `Cancelled()` — капчаны пайдаланушы жаып тастаған;
  - `WebviewIsUpdatingError(message, error)` — System WebView жаңарту кезіндегі қате.

## Капчаны жабу {params[number=1.4;position=prefix;anchor=reference-sdk-android-close]}

`VKCaptcha.closeCaptcha()` әдісі капча виджетін жабады. Ол `VKCaptchaError.Cancelled` қатесімен `onResult` шақырады.

Әдісті шақыру мысалы:

```kotlin
VKCaptcha.closeCaptcha()
```

## Капчадан сәтті өту токенін алу {params[number=1.5;position=prefix;anchor=reference-sdk-android-token]}

`VKCaptcha.getToken()` әдісі капчадан сәтті өту токенін қайтарады.

Әдісті шақыру мысалы:

```kotlin
val token = VKCaptcha.getToken("<ДОМЕН>")
```

## Капча тілін таңдау {params[number=1.6;position=prefix;anchor=reference-sdk-android-lang]}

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