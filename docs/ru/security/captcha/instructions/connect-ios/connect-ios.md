# Подключение к мобильному приложению на iOS {params[number=1;position=prefix;anchor=captcha-connect-ios]}

1. Загрузите VK Капча SDK:

   <tabs>
   <tablist>
   <tab>Swift Package Manager</tab>
   <tab>CocoaPods</tab>
   </tablist>
   <tabpanel>
   
   

   Добавьте библиотеку в зависимости в файле `Package.swift`:

   ```swift
   dependencies: [
     .package(url: "https://github.com/VKCOM/vkid-captcha-ios-sdk", .upToNextMajor(from: "<ВЕРСИЯ>"))
   ]
   ```
   Здесь `<ВЕРСИЯ>` — версия VK Капча SDK для iOS Swift Package Manager (`1.0.0`).

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Добавьте библиотеку в файл `Podfile`:

      ```ruby
      pod 'VKCaptchaSDK', '~> <ВЕРСИЯ>', :source => 'https://github.com/VKCOM/vkid-captcha-ios-sdk.git'
      ```
      Здесь `<ВЕРСИЯ>` — версия VK Капча SDK для iOS CocoaPods (`1.0.0`).

   1. Выполните команду в директории с файлом `Podfile`:

      ```console
      pod install --repo-update
      ```

   
   
   </tabpanel>
   </tabs>

1. Получите от [бэкенда](../connect-backend#captcha-connect-backend) ссылку для запуска виджета капчи.

1. Создайте конфигурацию капчи. Воспользуйтесь конфигурационным объектом [VKCaptchaConfiguration(url:theme:language:)](../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-init).

1. Запустите проверку пользователя одним из методов SDK:

   - Отображение видимой капчи средствами UIKit: получите контроллер методом [VKCaptcha.getCaptchaViewController(completion:)](../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-show) и отобразите его средствами UIKit.
   - Отображение видимой капчи средствами SDK: вызовите метод [VKCaptcha.openCaptcha(presenter:completion:)](../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-open) и передайте ему объект показа.
   - Невидимая капча: вызовите метод [VKCaptcha.openInvisibleCaptcha(presenter:completion:)](../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-invisible). Проверка пройдет в фоновом режиме. Если сервис оценит пользователя как подозрительного, VK Капча SDK автоматически покажет видимую капчу.

1. [Обработайте результат](../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-result) прохождения капчи:

   - Если метод вернул токен успешного прохождения капчи, отправьте его бэкенду для валидации.
   - Если пользователь закрыл капчу, бэкенду ничего не отправляется. Определите, что будет происходить во фронтенде в этом случае.

Примеры кода на Swift:

<tabs>
<tablist>
<tab>Видимая капча: UIKit</tab>
<tab>Видимая капча: SDK</tab>
<tab>Невидимая капча</tab>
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
        // Повторите исходный запрос к бэкенду, передав token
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
        // Повторите исходный запрос к бэкенду, передав token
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
        // Повторите исходный запрос к бэкенду, передав token
    }
}
```

</tabpanel>
</tabs>