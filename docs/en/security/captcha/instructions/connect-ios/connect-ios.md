# Connecting to a mobile application on iOS {params[number=1;position=prefix;anchor=captcha-connect-ios]}



<info>


This article was translated with the help of artificial intelligence.

</info>

1. Download the VK Капча SDK:

   <tabs>
   <tablist>
   <tab>Swift Package Manager</tab>
   <tab>CocoaPods</tab>
   </tablist>
   <tabpanel>
   
   

   Add the library to the dependencies in the `Package.swift` file:

   ```swift
   dependencies: [
     .package(url: "https://github.com/VKCOM/vkid-captcha-ios-sdk", .upToNextMajor(from: "<VERSION>"))
   ]
   ```
   Here, `<VERSION>` is the version of the VK Капча SDK for iOS Swift Package Manager (`1.0.0`).

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Add the library to the `Podfile` file:

      ```ruby
      pod 'VKCaptchaSDK', '~> <VERSION>', :source => 'https://github.com/VKCOM/vkid-captcha-ios-sdk.git'
      ```
      Here, `<VERSION>` is the version of the VK Капча SDK for iOS CocoaPods (`1.0.0`).

   1. Run the command in the directory containing the `Podfile`:

      ```console
      pod install --repo-update
      ```

   
   
   </tabpanel>
   </tabs>

1. Get the captcha widget launch link from the [backend](../connect-backend#captcha-connect-backend).

1. Create the captcha configuration. Use the [VKCaptchaConfiguration(url:theme:language:)](../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-init) configuration object.

1. Run the user verification with one of the SDK methods:

   - Displaying a visible captcha with UIKit: get the view controller with the [VKCaptcha.getCaptchaViewController(completion:)](../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-show) method and display it with UIKit.
   - Displaying a visible captcha with the SDK: call the [VKCaptcha.openCaptcha(presenter:completion:)](../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-open) method and pass a presenter object to it.
   - Invisible captcha: call the [VKCaptcha.openInvisibleCaptcha(presenter:completion:)](../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-invisible) method. The verification runs in the background. If the service considers the user suspicious, the VK Капча SDK automatically displays a visible captcha.

1. [Handle](../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-result) the captcha completion result:

   - If the method returned a successful captcha completion token, send it to the backend for validation.
   - If the user closed the captcha, nothing is sent to the backend. Determine what will happen in the frontend in this case.

Swift code examples:

<tabs>
<tablist>
<tab>Visible captcha: UIKit</tab>
<tab>Visible captcha: SDK</tab>
<tab>Invisible captcha</tab>
</tablist>
<tabpanel>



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

</tabpanel>
<tabpanel>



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

</tabpanel>
<tabpanel>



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

</tabpanel>
</tabs>
