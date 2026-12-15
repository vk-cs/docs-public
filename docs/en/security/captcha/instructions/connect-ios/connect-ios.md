# {heading(Connecting to a mobile application on iOS)[id=captcha-connect-ios]}

{include(/en/_includes/_translated_by_ai_en.md)}

1. Download the VK Капча SDK:

   {tabs}

   {tab(Swift Package Manager)}

   Add the library to the dependencies in the `Package.swift` file:

   ```swift
   dependencies: [
     .package(url: "https://github.com/VKCOM/vkid-captcha-ios-sdk", .upToNextMajor(from: "<VERSION>"))
   ]
   ```
   Here, `<VERSION>` is the version of the VK Капча SDK for iOS Swift Package Manager (`1.0.0`).

   {/tab}

   {tab(CocoaPods)}

   1. Add the library to the `Podfile` file:

      ```ruby
      pod 'VKCaptchaSDK', '~> <VERSION>', :source => 'https://github.com/VKCOM/vkid-captcha-ios-sdk.git'
      ```
      Here, `<VERSION>` is the version of the VK Капча SDK for iOS CocoaPods (`1.0.0`).

   1. Run the command in the directory containing the `Podfile`:

      ```console
      pod install --repo-update
      ```

   {/tab}

   {/tabs}

1. Get the captcha widget launch link from the {linkto(../connect-backend#captcha-connect-backend)[text=backend]}.

1. Create the captcha configuration. Use the {linkto(../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-init)[text=VKCaptchaConfiguration(url:theme:language:)]} configuration object.

1. Run the user verification with one of the SDK methods:

   - Displaying a visible captcha with UIKit: get the view controller with the {linkto(../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-show)[text=VKCaptcha.getCaptchaViewController(completion:)]} method and display it with UIKit.
   - Displaying a visible captcha with the SDK: call the {linkto(../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-open)[text=VKCaptcha.openCaptcha(presenter:completion:)]} method and pass a presenter object to it.
   - Invisible captcha: call the {linkto(../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-invisible)[text=VKCaptcha.openInvisibleCaptcha(presenter:completion:)]} method. The verification runs in the background. If the service considers the user suspicious, the VK Капча SDK automatically displays a visible captcha.

1. {linkto(../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-result)[text=Handle]} the captcha completion result:

   - If the method returned a successful captcha completion token, send it to the backend for validation.
   - If the user closed the captcha, nothing is sent to the backend. Determine what will happen in the frontend in this case.

Swift code examples:

{tabs}

{tab(Visible captcha: UIKit)}

```swift
import UIKit
import VKCaptchaSDK

final class ExampleViewController: UIViewController {
    private var activeCaptcha: VKCaptcha?

    func startCaptcha(url: URL) {
        guard activeCaptcha == nil else { return }

        let captcha = VKCaptcha(configuration: VKCaptchaConfiguration(url: url))
        activeCaptcha = captcha

        let controller = captcha.getCaptchaViewController { [weak self] result in
            self?.handleCaptchaResult(result)
        }
        present(controller, animated: true)
    }

    private func handleCaptchaResult(_ result: Result<String, Error>) {
        activeCaptcha = nil

        switch result {
        case .success(let token):
            repeatRequest(withCaptchaToken: token)
        case .failure(VKCaptchaResultError.cancel):
            break
        case .failure(let error):
            print(error.localizedDescription)
        }
    }

    private func repeatRequest(withCaptchaToken token: String) {
        // Repeat the original request to the backend, passing the token
    }
}
```

{/tab}

{tab(Visible captcha: SDK)}

```swift
import UIKit
import VKCaptchaSDK

final class ExampleViewController: UIViewController {
    private var activeCaptcha: VKCaptcha?

    func startCaptcha(url: URL) {
        guard activeCaptcha == nil else { return }

        let captcha = VKCaptcha(configuration: VKCaptchaConfiguration(url: url))
        activeCaptcha = captcha

        let presenter = VKCaptchaPresenterDefault(presentingViewController: self)
        captcha.openCaptcha(presenter: presenter) { [weak self] result in
            self?.handleCaptchaResult(result)
        }
    }

    private func handleCaptchaResult(_ result: Result<String, Error>) {
        activeCaptcha = nil

        switch result {
        case .success(let token):
            repeatRequest(withCaptchaToken: token)
        case .failure(VKCaptchaResultError.cancel):
            break
        case .failure(let error):
            print(error.localizedDescription)
        }
    }

    private func repeatRequest(withCaptchaToken token: String) {
        // Repeat the original request to the backend, passing the token
    }
}
```

{/tab}

{tab(Invisible captcha)}

```swift
import UIKit
import VKCaptchaSDK

final class ExampleViewController: UIViewController {
    private var activeCaptcha: VKCaptcha?

    func startCaptcha(url: URL) {
        guard activeCaptcha == nil else { return }

        let captcha = VKCaptcha(configuration: VKCaptchaConfiguration(url: url))
        activeCaptcha = captcha

        let presenter = VKCaptchaPresenterDefault(presentingViewController: self)
        captcha.openInvisibleCaptcha(presenter: presenter) { [weak self] result in
            self?.handleCaptchaResult(result)
        }
    }

    private func handleCaptchaResult(_ result: Result<String, Error>) {
        activeCaptcha = nil

        switch result {
        case .success(let token):
            repeatRequest(withCaptchaToken: token)
        case .failure(VKCaptchaResultError.cancel):
            break
        case .failure(let error):
            print(error.localizedDescription)
        }
    }

    private func repeatRequest(withCaptchaToken token: String) {
        // Repeat the original request to the backend, passing the token
    }
}
```

{/tab}

{/tabs}
