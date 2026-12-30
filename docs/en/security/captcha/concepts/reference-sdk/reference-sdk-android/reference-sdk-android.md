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
<td class="tableblock halign-left valign-top"><p class="tableblock">`String`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Domain for receiving the token after completing the captcha. Must match the domain specified in `redirectUri`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`redirectUri` (required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`String`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Link for launching the captcha widget in your application's frontend, received in the `link` parameter in the response of the [GET /captchaNotRobot.createSession](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) method. Contains a session token and metadata:

- `domain` — domain where the captcha will be used;
- `session_token` — session token;
- `variant` — captcha display type (`block` or `popup`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`listener` (required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VKCaptchaResultListener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Handler to which VK Капча SDK passes the verification result. For details, see the [Handle the verification result](#reference-sdk-android-result) section</p></td>
</tr>
</tbody>
</table>

Example of the method call:

```kotlin
VKCaptcha.openCaptcha(
    domain = domain,
    redirectUri = captchaUrl,
    listener = listener,
)
```

## Run an invisible verification {params[number=1.3;position=prefix;anchor=reference-sdk-android-invisible]}

<info>


The method is available in VK Капча SDK starting from version 1.0.0.

</info>

The `VKCaptcha.openInvisibleCaptcha()` method runs the verification in the background ([invisible captcha](../../about#captcha-about-types)). If the service considers the user suspicious, VK Капча SDK automatically displays a visible captcha.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`String`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Domain for receiving the token after completing the captcha. Must match the domain specified in `redirectUri`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`redirectUri` (required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`String`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Link for launching the invisible captcha, received from the backend. Must use the HTTPS protocol</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`listener` (required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VKCaptchaResultListener`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Handler to which VK Капча SDK passes the verification result. For details, see the [Handle the verification result](#reference-sdk-android-result) section</p></td>
</tr>
</tbody>
</table>

VK Капча SDK allocates 10 seconds for loading the page and waiting for the result of the hidden verification. The countdown stops when VK Капча SDK displays a visible captcha or an error message screen. The user solves the task without a time limit.

Call the method from the handler of the target action, for example, submitting a form, and pass the link for the current verification. For a new verification, get a fresh link from the backend.

Example of the method call:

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

Error types are listed in the [Handle the verification result](#reference-sdk-android-result) section.

## Handle the verification result {params[number=1.4;position=prefix;anchor=reference-sdk-android-result]}

For both the visible and the invisible captcha, VK Капча SDK passes a `VKCaptchaResult` value to `VKCaptchaResultListener.onResult()`. When `VKCaptchaResult.Success` is received, pass the token to the backend of your application so that it validates the token with the [GET /captchaNotRobot.validate](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) method.

VK Капча SDK can call `onResult()` on a background thread. If the handler updates the interface, perform the update on the main thread.

Example of handling the result:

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

Here `sendRequestWithToken()` and `handleCaptchaError()` are the methods of your application.

`VKCaptchaResult.Success` contains the token (`token: String`), and `VKCaptchaResult.Error` contains the error (`error: VKCaptchaError`). Both results contain the `domain: String?` field. If the verification is canceled, the value of this field is `null`.

Error types:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 70%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">`VKCaptchaError` type</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`NetworkError`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Failed to load the captcha page, for example, due to a network error or an HTTP error</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`IllegalArgumentError`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Error in the passed parameters, for example, if the link for the invisible captcha uses the HTTP protocol</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Cancelled`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The user closed the captcha or the application canceled the verification</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`WebviewIsUpdatingError`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Failed to initialize Android System WebView, for example, while it is being updated</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Failed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The service rejected the verification, or the verification could not be completed, for example, due to an incorrect page response</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`TokenExpired`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The invisible verification session has expired. Get a new link from the backend and run the verification again</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`Timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The time allotted for loading the page, receiving the result of the hidden verification, or displaying the visible captcha has expired</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`AlreadyInProgress`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VK Капча SDK rejected the call: the invisible verification was started while another captcha was active, or another captcha was started during the invisible verification</p></td>
</tr>
</tbody>
</table>

## Close the captcha {params[number=1.5;position=prefix;anchor=reference-sdk-android-close]}

The `VKCaptcha.closeCaptcha()` method cancels the active verification. If the visible captcha is already open, the method closes it.

When the verification is canceled, VK Капча SDK passes the `VKCaptchaError.Cancelled` error to [VKCaptchaResultListener.onResult()](#reference-sdk-android-result). If the user or the application closes the error message screen of the invisible verification, VK Капча SDK returns `VKCaptchaError.Failed`.

Example of the method call:

```kotlin
VKCaptcha.closeCaptcha()
```

## Get the successful captcha completion token {params[number=1.6;position=prefix;anchor=reference-sdk-android-token]}

The `VKCaptcha.getToken()` method returns the token of successful captcha completion.

Example of the method call:

```kotlin
val token = VKCaptcha.getToken("<DOMAIN>")
```

## Select the captcha language {params[number=1.7;position=prefix;anchor=reference-sdk-android-lang]}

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
