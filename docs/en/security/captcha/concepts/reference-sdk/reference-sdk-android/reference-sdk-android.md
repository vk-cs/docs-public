# {heading(Android SDK Reference)[id=captcha-concepts-reference-sdk-android]}

{include(/en/_includes/_translated_by_ai_en.md)}

## {heading(System requirements)[id=reference-sdk-android-requirements]}

{include(../../../../../_includes/_captcha-requirements.md)[tags=captcha-req-android]}

## {heading(Display the captcha)[id=reference-sdk-android-show]}

The `VKCaptcha.openCaptcha()` method displays the captcha to the user in an Android application. The captcha is displayed as an `Activity` and integrates into the application's navigation.

Method parameters:

[cols="3,2,5", options="header", width=100%]
|===
|Parameter
|Type
|Description

|`domain` (required)
|`String`
|Domain for receiving the token after completing the captcha. Must match the domain specified in `redirectUri`

|`redirectUri` (required)
|`String`
|Link for launching the captcha widget in your application's frontend, received in the `link` parameter in the response of the {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]} method. Contains a session token and metadata:

- `domain` — domain where the captcha will be used;
- `session_token` — session token;
- `variant` — captcha display type (`block` or `popup`)

|`listener` (required)
|`VKCaptchaResultListener`
|Handler to which VK Капча SDK passes the verification result. For details, see the {linkto(#reference-sdk-android-result)[text=%text]} section
|===

Example of the method call:

```kotlin
VKCaptcha.openCaptcha(
    domain = domain,
    redirectUri = captchaUrl,
    listener = listener,
)
```

## {heading(Run an invisible verification)[id=reference-sdk-android-invisible]}

{note:info}
The method is available in VK Капча SDK starting from version 1.0.0.
{/note}

The `VKCaptcha.openInvisibleCaptcha()` method runs the verification in the background ({linkto(../../about#captcha-about-types)[text=invisible captcha]}). If the service considers the user suspicious, VK Капча SDK automatically displays a visible captcha.

Method parameters:

[cols="3,2,5", options="header", width=100%]
|===
|Parameter
|Type
|Description

|`domain` (required)
|`String`
|Domain for receiving the token after completing the captcha. Must match the domain specified in `redirectUri`

|`redirectUri` (required)
|`String`
|Link for launching the invisible captcha, received from the backend. Must use the HTTPS protocol

|`listener` (required)
|`VKCaptchaResultListener`
|Handler to which VK Капча SDK passes the verification result. For details, see the {linkto(#reference-sdk-android-result)[text=%text]} section
|===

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

Error types are listed in the {linkto(#reference-sdk-android-result)[text=%text]} section.

## {heading(Handle the verification result)[id=reference-sdk-android-result]}

For both the visible and the invisible captcha, VK Капча SDK passes a `VKCaptchaResult` value to `VKCaptchaResultListener.onResult()`. When `VKCaptchaResult.Success` is received, pass the token to the backend of your application so that it validates the token with the {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.validate]} method.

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

[cols="3,7", options="header", width=100%]
|===
|`VKCaptchaError` type
|Description

|`NetworkError`
|Failed to load the captcha page, for example, due to a network error or an HTTP error

|`IllegalArgumentError`
|Error in the passed parameters, for example, if the link for the invisible captcha uses the HTTP protocol

|`Cancelled`
|The user closed the captcha or the application canceled the verification

|`WebviewIsUpdatingError`
|Failed to initialize Android System WebView, for example, while it is being updated

|`Failed`
|The service rejected the verification, or the verification could not be completed, for example, due to an incorrect page response

|`TokenExpired`
|The invisible verification session has expired. Get a new link from the backend and run the verification again

|`Timeout`
|The time allotted for loading the page, receiving the result of the hidden verification, or displaying the visible captcha has expired

|`AlreadyInProgress`
|VK Капча SDK rejected the call: the invisible verification was started while another captcha was active, or another captcha was started during the invisible verification
|===

## {heading(Close the captcha)[id=reference-sdk-android-close]}

The `VKCaptcha.closeCaptcha()` method cancels the active verification. If the visible captcha is already open, the method closes it.

When the verification is canceled, VK Капча SDK passes the `VKCaptchaError.Cancelled` error to {linkto(#reference-sdk-android-result)[text=VKCaptchaResultListener.onResult()]}. If the user or the application closes the error message screen of the invisible verification, VK Капча SDK returns `VKCaptchaError.Failed`.

Example of the method call:

```kotlin
VKCaptcha.closeCaptcha()
```

## {heading(Get the successful captcha completion token)[id=reference-sdk-android-token]}

The `VKCaptcha.getToken()` method returns the token of successful captcha completion.

Example of the method call:

```kotlin
val token = VKCaptcha.getToken("<DOMAIN>")
```

## {heading(Select the captcha language)[id=reference-sdk-android-lang]}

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
