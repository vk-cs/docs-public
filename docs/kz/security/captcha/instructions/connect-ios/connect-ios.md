# iOS мобильді қосымшасына қосылу {params[number=1;position=prefix;anchor=captcha-connect-ios]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

1. VK Капча SDK жүктеп алыңыз:

   <tabs>
   <tablist>
   <tab>Swift Package Manager</tab>
   <tab>CocoaPods</tab>
   </tablist>
   <tabpanel>
   
   

   `Package.swift` файлында кітапхананы тәуелділіктерге қосыңыз:

   ```swift
   dependencies: [
     .package(url: "https://github.com/VKCOM/vkid-captcha-ios-sdk", .upToNextMajor(from: "<ВЕРСИЯ>"))
   ]
   ```
   Мұнда `<ВЕРСИЯ>` — iOS Swift Package Manager арналған VK Капча SDK нұсқасы (`1.0.0`).

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Кітапхананы `Podfile` файлына қосыңыз:

      ```ruby
      pod 'VKCaptchaSDK', '~> <ВЕРСИЯ>', :source => 'https://github.com/VKCOM/vkid-captcha-ios-sdk.git'
      ```
      Мұнда `<ВЕРСИЯ>` — iOS CocoaPods арналған VK Капча SDK нұсқасы (`1.0.0`).

   1. `Podfile` файлы орналасқан директорияда команданы орындаңыз:

      ```console
      pod install --repo-update
      ```

   
   
   </tabpanel>
   </tabs>

1. [Бэкендтен](../connect-backend#captcha-connect-backend) капча виджетін іске қосуға арналған сілтемені алыңыз.

1. Капча конфигурациясын жасаңыз. Ол үшін [VKCaptchaConfiguration(url:theme:language:)](../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-init) конфигурациялық нысанын пайдаланыңыз.

1. Пайдаланушыны тексеруді SDK әдістерінің бірімен іске қосыңыз:

   - Көрінетін капчаны UIKit арқылы көрсету: [VKCaptcha.getCaptchaViewController(completion:)](../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-show) әдісімен контроллерді алыңыз және оны UIKit арқылы көрсетіңіз.
   - Көрінетін капчаны SDK арқылы көрсету: [VKCaptcha.openCaptcha(presenter:completion:)](../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-open) әдісін шақырыңыз және оған көрсету объектісін беріңіз.
   - Көрінбейтін капча: [VKCaptcha.openInvisibleCaptcha(presenter:completion:)](../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-invisible) әдісін шақырыңыз. Тексеру фондық режимде өтеді. Егер сервис пайдаланушыны күдікті деп бағаласа, VK Капча SDK автоматты түрде көрінетін капчаны көрсетеді.

1. Капчадан өту [нәтижесін өңдеңіз](../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-result):

   - Егер әдіс капчадан сәтті өту токенін қайтарса, оны валидациялау үшін бэкендке жіберіңіз.
   - Егер пайдаланушы капчаны жапса, бэкендке ештеңе жіберілмейді. Бұл жағдайда фронтендте не болатынын анықтаңыз.

Swift тіліндегі код мысалдары:

<tabs>
<tablist>
<tab>Көрінетін капча: UIKit</tab>
<tab>Көрінетін капча: SDK</tab>
<tab>Көрінбейтін капча</tab>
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
        // Бастапқы сұрауды бэкендке token беріп қайталаңыз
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
        // Бастапқы сұрауды бэкендке token беріп қайталаңыз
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
        // Бастапқы сұрауды бэкендке token беріп қайталаңыз
    }
}
```

</tabpanel>
</tabs>
