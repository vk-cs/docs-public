# Android SDK Reference {params[number=1;position=prefix;anchor=captcha-concepts-reference-sdk-android]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## System requirements {params[number=1.1;position=prefix;anchor=reference-sdk-android-requirements]}


- Android version 5.0 (API 21) and above;
- Java version 11 and above;
- Kotlin version 1.9.0 and above.

## Display the captcha {params[number=1.2;position=prefix;anchor=reference-sdk-android-show]}

The `VKCaptcha.openCaptcha()` method displays the captcha to the user in an Android application. The captcha is displayed as an `Activity` and integrates into the application's navigation.

Method parameters:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Parameter</th>
<th class="tableblock halign-left valign-top">Type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`domain` (required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Domain for receiving the token after completing the captcha. Must match the domain specified in `redirectUri`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`redirectUri` (required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Link for launching the captcha widget in your application's frontend, received in the `link` parameter in the response of the [GET /captchaNotRobot.createSession](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) method. Contains a session token and metadata:

- `domain` — domain where the captcha will be used;
- `session_token` — session token;
- `variant` — captcha display type (`block` or `popup`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`listener` (required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VKCaptchaResultListener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Callback function, called after the captcha is completed</p></td>
</tr>
</tbody>
</table>

Example of the method call:

```kotlin
VKCaptcha.openCaptcha(
domain = domain,
redirectUri = captchaUrl,
listener = listener
)
```

## Get the captcha completion result {params[number=1.3;position=prefix;anchor=reference-sdk-android-result]}

The `VKCaptchaResultListener` interface returns the captcha completion result.

Example:

```kotlin
interface VKCaptchaResultListener {
    fun onResult(result: VKCaptchaResult) {
        when (result) {
            is VKCaptchaResult.Success -> {
                val token = result.token
                repeatRequest(token)
            }
            is VKCaptchaResult.Error -> {
                // Handle the error or captcha closure
            }
        }
    }
}
```

Here:

- `VKCaptchaResult` — a sealed class with the captcha completion result:

  - `VKCaptchaResult.Success` returns the token of successful captcha completion (`token: String`) and the domain where the captcha was performed (`domain: String?`);
  - `VKCaptchaResult.Error` returns the error that occurred during the captcha completion (`error: VKCaptchaError`) and the domain where the captcha was performed (`domain: String?`).

- `VKCaptchaError` — a sealed class with the errors that occur during the captcha completion:

  - `NetworkError(message, error)` — network error;
  - `IllegalArgumentError(message)` — error in the passed parameters;
  - `Cancelled()` — the captcha was closed by the user;
  - `WebviewIsUpdatingError(message, error)` — error when updating System WebView.

## Close the captcha {params[number=1.4;position=prefix;anchor=reference-sdk-android-close]}

The `VKCaptcha.closeCaptcha()` method closes the captcha widget. It calls `onResult` with the `VKCaptchaError.Cancelled` error.

Example of the method call:

```kotlin
VKCaptcha.closeCaptcha()
```

## Get the successful captcha completion token {params[number=1.5;position=prefix;anchor=reference-sdk-android-token]}

The `VKCaptcha.getToken()` method returns the token of successful captcha completion.

Example of the method call:

```kotlin
val token = VKCaptcha.getToken("<DOMAIN>")
```

## Select the captcha language {params[number=1.6;position=prefix;anchor=reference-sdk-android-lang]}

The `VKCaptcha.setLocale()` method sets the captcha localization language. The system language is used by default.

Possible values:

- `ru` — Russian;
- `be` — Belarusian;
- `de` — German;
- `en` — English;
- `es` — Spanish;
- `fr` — French;
- `kk` — Kazakh;
- `pl` — Polish;
- `tr` — Turkish;
- `uk` — Ukrainian;
- `uz` — Uzbek.

Example of the method call:

```kotlin
VKCaptcha.setLocale(Locale("ru"))
```