# {heading(iOS мобильді қосымшасына қосылу)[id=captcha-connect-ios]}

{include(/kz/_includes/_translated_by_ai_kz.md)}

1. VK Капча SDK жүктеп алыңыз:

   {tabs}

   {tab(Swift Package Manager)}

   `Package.swift` файлында кітапхананы тәуелділіктерге қосыңыз:

   ```swift
   dependencies: [
     .package(url: "https://github.com/VKCOM/vkid-captcha-ios-sdk", .upToNextMajor(from: "<ВЕРСИЯ>"))
   ]
   ```
   Мұнда `<ВЕРСИЯ>` — iOS Swift Package Manager арналған VK Капча SDK нұсқасы (`1.0.0`).

   {/tab}

   {tab(CocoaPods)}

   1. Кітапхананы `Podfile` файлына қосыңыз:

      ```ruby
      pod 'VKCaptchaSDK', '~> <ВЕРСИЯ>', :source => 'https://github.com/VKCOM/vkid-captcha-ios-sdk.git'
      ```
      Мұнда `<ВЕРСИЯ>` — iOS CocoaPods арналған VK Капча SDK нұсқасы (`1.0.0`).

   1. `Podfile` файлы орналасқан директорияда команданы орындаңыз:

      ```console
      pod install --repo-update
      ```

   {/tab}

   {/tabs}

1. {linkto(../connect-backend#captcha-connect-backend)[text=Бэкендтен]} капча виджетін іске қосуға арналған сілтемені алыңыз.

1. Капча конфигурациясын жасаңыз. Ол үшін {linkto(../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-init)[text=VKCaptchaConfiguration(url:theme:language:)]} конфигурациялық нысанын пайдаланыңыз.

1. Пайдаланушыны тексеруді SDK әдістерінің бірімен іске қосыңыз:

   - Көрінетін капчаны UIKit арқылы көрсету: {linkto(../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-show)[text=VKCaptcha.getCaptchaViewController(completion:)]} әдісімен контроллерді алыңыз және оны UIKit арқылы көрсетіңіз.
   - Көрінетін капчаны SDK арқылы көрсету: {linkto(../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-open)[text=VKCaptcha.openCaptcha(presenter:completion:)]} әдісін шақырыңыз және оған көрсету объектісін беріңіз.
   - Көрінбейтін капча: {linkto(../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-invisible)[text=VKCaptcha.openInvisibleCaptcha(presenter:completion:)]} әдісін шақырыңыз. Тексеру фондық режимде өтеді. Егер сервис пайдаланушыны күдікті деп бағаласа, VK Капча SDK автоматты түрде көрінетін капчаны көрсетеді.

1. Капчадан өту {linkto(../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-result)[text=нәтижесін өңдеңіз]}:

   - Егер әдіс капчадан сәтті өту токенін қайтарса, оны валидациялау үшін бэкендке жіберіңіз.
   - Егер пайдаланушы капчаны жапса, бэкендке ештеңе жіберілмейді. Бұл жағдайда фронтендте не болатынын анықтаңыз.

Swift тіліндегі код мысалдары:

{tabs}

{tab(Көрінетін капча: UIKit)}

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
        // Бастапқы сұрауды бэкендке token беріп қайталаңыз
    }
}
```

{/tab}

{tab(Көрінетін капча: SDK)}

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
        // Бастапқы сұрауды бэкендке token беріп қайталаңыз
    }
}
```

{/tab}

{tab(Көрінбейтін капча)}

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
        // Бастапқы сұрауды бэкендке token беріп қайталаңыз
    }
}
```

{/tab}

{/tabs}
