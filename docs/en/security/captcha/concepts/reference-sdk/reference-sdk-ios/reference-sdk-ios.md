# {heading(SDK reference for iOS)[id=captcha-concepts-reference-sdk-ios]}

{include(/en/_includes/_translated_by_ai_en.md)}

## {heading(System requirements)[id=reference-sdk-ios-requirements]}

{include(../../../../../_includes/_captcha-requirements.md)[tags=captcha-req-ios]}

## {heading(Initialize the captcha)[id=reference-sdk-ios-init]}

Get the link for launching the captcha from the backend. If the API returns a requirement to pass the captcha in the response to the original request, use the link from that response. If the backend passes a ready-made link to the application separately, pass it to the VK Капча SDK configuration.

Create a `VKCaptcha` object with the `VKCaptchaConfiguration(url:theme:language:)` configuration.

Configuration parameters:

[cols="2,2,2,4", options="header", width=100%]
|===
|Parameter
|Required
|Type
|Description

|`url`
|![](../../../../../assets/check.svg "inline")
|`URL`
|Link for launching the captcha received from the backend

|`theme`
|![](../../../../../assets/no.svg "inline")
|`CaptchaTheme`
|Color scheme of the captcha. Possible values:

- `.light` — light;
- `.dark` — dark;
- `.system` — system (default value)

|`language`
|![](../../../../../assets/no.svg "inline")
|`CaptchaLanguage?`
|Language for localizing the captcha task. By default, the language of the current locale is used. If the VK Капча SDK does not support it, English is used. Possible values:

- `.russian` — Russian;
- `.english` — English;
- `.ukrainian` — Ukrainian;
- `.spanish` — Spanish;
- `.german` — German;
- `.polish` — Polish;
- `.french` — French;
- `.turkish` — Turkish
|===

Example of creating the configuration:

```swift
import VKCaptchaSDK

private var activeCaptcha: VKCaptcha?

private func prepareCaptcha(url: URL) -> VKCaptcha? {
    guard activeCaptcha == nil else { return nil }

    let configuration = VKCaptchaConfiguration(url: url, theme: .dark, language: .russian)
    let captcha = VKCaptcha(configuration: configuration)
    activeCaptcha = captcha
    return captcha
}
```

Here, the `activeCaptcha` property holds the captcha instance until the result is received. Launch and close the captcha on the main thread.

## {heading(Get the captcha view controller)[id=reference-sdk-ios-show]}

The `VKCaptcha.getCaptchaViewController(completion:)` method returns the captcha view controller `UIViewController`. Display it from the active view controller using UIKit.

Method parameters:

[cols="2,2,2,4", options="header", width=100%]
|===
|Parameter
|Required
|Type
|Description

|`completion`
|![](../../../../../assets/check.svg "inline")
|`(Result<String, Error>) -> Void`
|Callback function with the captcha completion result. For details, see the {linkto(#reference-sdk-ios-result)[text=%text]} section
|===

Example of a method call:

```swift
private func showCaptcha(url: URL) {
    guard let captcha = prepareCaptcha(url: url) else { return }

    let captchaViewController = captcha.getCaptchaViewController { [weak self] result in
        self?.handleCaptchaResult(result)
    }
    present(captchaViewController, animated: true)
}
```

Error codes are listed in the {linkto(#reference-sdk-ios-result)[text=%text]} section.

## {heading(Open the captcha via a presenter)[id=reference-sdk-ios-open]}

The `VKCaptcha.openCaptcha(presenter:completion:)` method displays the captcha via a presenter object. In the `presenter` parameter, pass `VKCaptchaPresenterDefault(presentingViewController:)` with the view controller of the current screen, or implement your own `VKCaptchaPresenter`.

Method parameters:

[cols="2,2,2,4", options="header", width=100%]
|===
|Parameter
|Required
|Type
|Description

|`presenter`
|![](../../../../../assets/check.svg "inline")
|`VKCaptchaPresenter`
|Object that displays and closes the captcha screen. The standard `VKCaptchaPresenterDefault` object displays the captcha modally over the passed view controller

|`completion`
|![](../../../../../assets/check.svg "inline")
|`(Result<String, Error>) -> Void`
|Callback function with the captcha completion result. For details, see the {linkto(#reference-sdk-ios-result)[text=%text]} section
|===

Example of a method call:

```swift
private func openCaptcha(url: URL) {
    guard let captcha = prepareCaptcha(url: url) else { return }

    let presenter = VKCaptchaPresenterDefault(presentingViewController: self)
    captcha.openCaptcha(presenter: presenter) { [weak self] result in
        self?.handleCaptchaResult(result)
    }
}
```

Error codes are listed in the {linkto(#reference-sdk-ios-result)[text=%text]} section.

## {heading(Run an invisible verification)[id=reference-sdk-ios-invisible]}

{note:info}
The method is available in the VK Капча SDK starting from version 1.0.0.
{/note}

The `VKCaptcha.openInvisibleCaptcha(presenter:completion:)` method runs the verification in the background ({linkto(../../about#captcha-about-types)[text=invisible captcha]}). If the service considers the user suspicious, the VK Капча SDK automatically displays a visible captcha.

Pass `VKCaptchaPresenterDefault(presentingViewController:)` with a view controller that is already displayed in the active window of the application, or implement your own `VKCaptchaPresenter`.

Method parameters:

[cols="2,2,2,4", options="header", width=100%]
|===
|Parameter
|Required
|Type
|Description

|`presenter`
|![](../../../../../assets/check.svg "inline")
|`VKCaptchaPresenter`
|Object that displays and closes the captcha screen. The standard `VKCaptchaPresenterDefault` object runs the hidden verification in the passed view controller and, if user participation is required, displays a visible captcha over it

|`completion`
|![](../../../../../assets/check.svg "inline")
|`(Result<String, Error>) -> Void`
|Callback function with the captcha completion result. For details, see the {linkto(#reference-sdk-ios-result)[text=%text]} section
|===

The VK Капча SDK allocates 10 seconds for the page to load, then 10 seconds to wait for the result of the hidden verification. If the service requests a visible captcha and it is displayed to the user, the countdown stops: the user solves the task without a time limit, and the `.timeout` error will not occur.

Example of a method call:

```swift
private func checkCaptcha(url: URL) {
    guard let captcha = prepareCaptcha(url: url) else { return }

    let presenter = VKCaptchaPresenterDefault(presentingViewController: self)
    captcha.openInvisibleCaptcha(presenter: presenter) { [weak self] result in
        self?.handleCaptchaResult(result)
    }
}
```

Error codes are listed in the {linkto(#reference-sdk-ios-result)[text=%text]} section.

## {heading(Handle the verification result)[id=reference-sdk-ios-result]}

The VK Капча SDK passes a value of the `Result<String, Error>` type to `completion` for both visible and invisible captchas. On `.success(token)`, pass the token to the backend of your application so that it validates it with the {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.validate]} method.

If the verification is canceled, the token is not passed to the backend. For other errors, define the handling in your application.

Example of handling the result:

```swift
private func handleCaptchaResult(_ result: Result<String, Error>) {
    activeCaptcha = nil

    switch result {
    case .success(let token):
        repeatRequest(withCaptchaToken: token)
    case .failure(VKCaptchaResultError.cancel):
        break
    case .failure(let error):
        handleCaptchaError(error)
    }
}
```

Here, `handleCaptchaError(_:)` and `repeatRequest(withCaptchaToken:)` are methods of your application.

Error codes:

[cols="3,7", options="header", width=100%]
|===
|Code `VKCaptchaResultError`
|Description

|`.cancel`
|The user closed the captcha or the application canceled the verification

|`.connection`
|Failed to load the captcha page, find the active window, or display the task

|`.failed`
|The verification failed, the page returned an error, or an invisible verification is already running on this instance

|`.tokenExpired`
|The session has expired. Get a new link from the backend and run the verification again

|`.timeout`
|The time allotted for loading the page or receiving the verification result has expired

|`.unknown`
|The verification completed without a token and without an error message
|===

For the invisible captcha, if the page failed to load, the VK Капча SDK passes the original page load error to `completion` instead of `VKCaptchaResultError`. Handle it in the general case using `case .failure(let error)`.

## {heading(Close the captcha)[id=reference-sdk-ios-close]}

The `VKCaptcha.closeCaptcha(animated:completion:)` method closes the visible captcha or cancels the active invisible verification, including before the task is displayed.

Method parameters:

[cols="2,2,2,4", options="header", width=100%]
|===
|Parameter
|Required
|Type
|Description

|`animated`
|![](../../../../../assets/no.svg "inline")
|`boolean`
|Flag for the captcha closing animation. Default value is `true`

|`completion`
|![](../../../../../assets/no.svg "inline")
|`() -> Void`
|Callback function called after the captcha is closed
|===

Example of a method call:

```swift
private func closeCaptcha() {
    activeCaptcha?.closeCaptcha()
}
```
