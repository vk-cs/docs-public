# SDK reference for iOS {params[number=1;position=prefix;anchor=captcha-concepts-reference-sdk-ios]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## System requirements {params[number=1.1;position=prefix;anchor=reference-sdk-ios-requirements]}


- iOS version 15 and above;
- Xcode version 16.2 and above;
- Swift Package Manager version 5.9 and above;
- CocoaPods version 1.9 and above.

## Initialize the captcha {params[number=1.2;position=prefix;anchor=reference-sdk-ios-init]}

Get the link for launching the captcha from the backend. If the API returns a requirement to pass the captcha in the response to the original request, use the link from that response. If the backend passes a ready-made link to the application separately, pass it to the VK Капча SDK configuration.

Create a `VKCaptcha` object with the `VKCaptchaConfiguration(url:theme:language:)` configuration.

Configuration parameters:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`url` (required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`URL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Link for launching the captcha received from the backend</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`theme` (optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CaptchaTheme`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Color scheme of the captcha. Possible values:

- `.light` — light;
- `.dark` — dark;
- `.system` — system (default value)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`language` (optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CaptchaLanguage?`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Language for localizing the captcha task. By default, the language of the current locale is used. If the VK Капча SDK does not support it, English is used. Possible values:

- `.russian` — Russian;
- `.english` — English;
- `.ukrainian` — Ukrainian;
- `.spanish` — Spanish;
- `.german` — German;
- `.polish` — Polish;
- `.french` — French;
- `.turkish` — Turkish</p></td>
</tr>
</tbody>
</table>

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

## Get the captcha view controller {params[number=1.3;position=prefix;anchor=reference-sdk-ios-show]}

The `VKCaptcha.getCaptchaViewController(completion:)` method returns the captcha view controller `UIViewController`. Display it from the active view controller using UIKit.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`completion` (required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`(Result<String, Error>) -> Void`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Callback function with the captcha completion result. For details, see the [Handle the verification result](#reference-sdk-ios-result) section</p></td>
</tr>
</tbody>
</table>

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

Error codes are listed in the [Handle the verification result](#reference-sdk-ios-result) section.

## Open the captcha via a presenter {params[number=1.4;position=prefix;anchor=reference-sdk-ios-open]}

The `VKCaptcha.openCaptcha(presenter:completion:)` method displays the captcha via a presenter object. In the `presenter` parameter, pass `VKCaptchaPresenterDefault(presentingViewController:)` with the view controller of the current screen, or implement your own `VKCaptchaPresenter`.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`presenter` (required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VKCaptchaPresenter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Object that displays and closes the captcha screen. The standard `VKCaptchaPresenterDefault` object displays the captcha modally over the passed view controller</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`completion` (required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`(Result<String, Error>) -> Void`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Callback function with the captcha completion result. For details, see the [Handle the verification result](#reference-sdk-ios-result) section</p></td>
</tr>
</tbody>
</table>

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

Error codes are listed in the [Handle the verification result](#reference-sdk-ios-result) section.

## Run an invisible verification {params[number=1.5;position=prefix;anchor=reference-sdk-ios-invisible]}

<info>


The method is available in the VK Капча SDK starting from version 1.0.0.

</info>

The `VKCaptcha.openInvisibleCaptcha(presenter:completion:)` method runs the verification in the background ([invisible captcha](../../about#captcha-about-types)). If the service considers the user suspicious, the VK Капча SDK automatically displays a visible captcha.

Pass `VKCaptchaPresenterDefault(presentingViewController:)` with a view controller that is already displayed in the active window of the application, or implement your own `VKCaptchaPresenter`.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`presenter` (required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VKCaptchaPresenter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Object that displays and closes the captcha screen. The standard `VKCaptchaPresenterDefault` object runs the hidden verification in the passed view controller and, if user participation is required, displays a visible captcha over it</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`completion` (required)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`(Result<String, Error>) -> Void`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Callback function with the captcha completion result. For details, see the [Handle the verification result](#reference-sdk-ios-result) section</p></td>
</tr>
</tbody>
</table>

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

Error codes are listed in the [Handle the verification result](#reference-sdk-ios-result) section.

## Handle the verification result {params[number=1.6;position=prefix;anchor=reference-sdk-ios-result]}

The VK Капча SDK passes a value of the `Result<String, Error>` type to `completion` for both visible and invisible captchas. On `.success(token)`, pass the token to the backend of your application so that it validates it with the [GET /captchaNotRobot.validate](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) method.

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

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 70%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Code `VKCaptchaResultError`</th>
<th class="tableblock halign-left valign-top">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`.cancel`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The user closed the captcha or the application canceled the verification</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`.connection`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Failed to load the captcha page, find the active window, or display the task</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`.failed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The verification failed, the page returned an error, or an invisible verification is already running on this instance</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`.tokenExpired`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The session has expired. Get a new link from the backend and run the verification again</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`.timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The time allotted for loading the page or receiving the verification result has expired</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`.unknown`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">The verification completed without a token and without an error message</p></td>
</tr>
</tbody>
</table>

For the invisible captcha, if the page failed to load, the VK Капча SDK passes the original page load error to `completion` instead of `VKCaptchaResultError`. Handle it in the general case using `case .failure(let error)`.

## Close the captcha {params[number=1.7;position=prefix;anchor=reference-sdk-ios-close]}

The `VKCaptcha.closeCaptcha(animated:completion:)` method closes the visible captcha or cancels the active invisible verification, including before the task is displayed.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`animated` (optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Flag for the captcha closing animation. Default value is `true`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`completion` (optional)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`() -> Void`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Callback function called after the captcha is closed</p></td>
</tr>
</tbody>
</table>

Example of a method call:

```swift
private func closeCaptcha() {
    activeCaptcha?.closeCaptcha()
}
```
