# {heading(Подключение к мобильному приложению на iOS)[id=captcha-connect-ios]}

1. Загрузите VK Капча SDK:

   {tabs}

   {tab(Swift Package Manager)}

   Добавьте библиотеку в зависимости в файле `Package.swift`:

   ```swift
   dependencies: [
     .package(url: "https://github.com/VKCOM/vkid-captcha-ios-sdk", .upToNextMajor(from: "<ВЕРСИЯ>"))
   ]
   ```
   Здесь `<ВЕРСИЯ>` — версия VK Капча SDK для iOS Swift Package Manager (`1.0.0`).

   {/tab}

   {tab(CocoaPods)}

   1. Добавьте библиотеку в файл `Podfile`:

      ```ruby
      pod 'VKCaptchaSDK', '~> <ВЕРСИЯ>', :source => 'https://github.com/VKCOM/vkid-captcha-ios-sdk.git'
      ```
      Здесь `<ВЕРСИЯ>` — версия VK Капча SDK для iOS CocoaPods (`1.0.0`).

   1. Выполните команду в директории с файлом `Podfile`:

      ```console
      pod install --repo-update
      ```

   {/tab}

   {/tabs}

1. Получите от {linkto(../connect-backend#captcha-connect-backend)[text=бэкенда]} ссылку для запуска виджета капчи.

1. Создайте конфигурацию капчи. Воспользуйтесь конфигурационным объектом {linkto(../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-init)[text=VKCaptchaConfiguration(url:theme:language:)]}.

1. Запустите проверку пользователя одним из методов SDK:

   - Отображение видимой капчи средствами UIKit: получите контроллер методом {linkto(../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-show)[text=VKCaptcha.getCaptchaViewController(completion:)]} и отобразите его средствами UIKit.
   - Отображение видимой капчи средствами SDK: вызовите метод {linkto(../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-open)[text=VKCaptcha.openCaptcha(presenter:completion:)]} и передайте ему объект показа.
   - Невидимая капча: вызовите метод {linkto(../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-invisible)[text=VKCaptcha.openInvisibleCaptcha(presenter:completion:)]}. Проверка пройдет в фоновом режиме. Если сервис оценит пользователя как подозрительного, VK Капча SDK автоматически покажет видимую капчу.

1. {linkto(../../concepts/reference-sdk/reference-sdk-ios#reference-sdk-ios-result)[text=Обработайте результат]} прохождения капчи:

   - Если метод вернул токен успешного прохождения капчи, отправьте его бэкенду для валидации.
   - Если пользователь закрыл капчу, бэкенду ничего не отправляется. Определите, что будет происходить во фронтенде в этом случае.

Примеры кода на Swift:

{tabs}

{tab(Видимая капча: UIKit)}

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

{/tab}

{tab(Видимая капча: SDK)}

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

{/tab}

{tab(Невидимая капча)}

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

{/tab}

{/tabs}