# {heading(Справочник SDK для iOS)[id=captcha-concepts-reference-sdk-ios]}

## {heading(Системные требования)[id=reference-sdk-ios-requirements]}

{include(../../../../../_includes/_captcha-requirements.md)[tags=captcha-req-ios]}

## {heading(Инициализировать капчу)[id=reference-sdk-ios-init]}

Получите ссылку для запуска капчи от бэкенда. Если API возвращает требование пройти капчу в ответ на исходный запрос, используйте ссылку из этого ответа. Если бэкенд передает приложению готовую ссылку отдельно, передайте ее в конфигурацию VK Капча SDK.

Создайте объект `VKCaptcha` с конфигурацией `VKCaptchaConfiguration(url:theme:language:)`.

Параметры конфигурации:

[cols="2,2,2,4", options="header", width=100%]
|===
|Параметр
|Обязательный
|Тип
|Описание

|`url`
|![](../../../../../assets/check.svg "inline")
|`URL`
|Ссылка для запуска капчи, полученная от бэкенда

|`theme`
|![](../../../../../assets/no.svg "inline")
|`CaptchaTheme`
|Цветовая тема капчи. Возможные значения:

- `.light` — светлая;
- `.dark` — темная;
- `.system` — системная (значение по умолчанию)

|`language`
|![](../../../../../assets/no.svg "inline")
|`CaptchaLanguage?`
|Язык локализации задания капчи. По умолчанию используется язык текущей локали. Если VK Капча SDK его не поддерживает, используется английский. Возможные значения:

- `.russian` — русский;
- `.english` — английский;
- `.ukrainian` — украинский;
- `.spanish` — испанский;
- `.german` — немецкий;
- `.polish` — польский;
- `.french` — французский;
- `.turkish` — турецкий
|===

Пример вызова конфигурации:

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

Здесь свойство `activeCaptcha` удерживает экземпляр капчи до получения результата. Запускайте капчу и закрывайте ее в главном потоке.

## {heading(Получить контроллер капчи)[id=reference-sdk-ios-show]}

Метод `VKCaptcha.getCaptchaViewController(completion:)` возвращает контроллер капчи `UIViewController`. Покажите его из активного контроллера средствами UIKit.

Параметры метода:

[cols="2,2,2,4", options="header", width=100%]
|===
|Параметр
|Обязательный
|Тип
|Описание

|`completion`
|![](../../../../../assets/check.svg "inline")
|`(Result<String, Error>) -> Void`
|Функция обратного вызова (callback) с результатом прохождения капчи. Подробнее — в разделе {linkto(#reference-sdk-ios-result)[text=%text]}
|===

Пример вызова метода:

```swift
private func showCaptcha(url: URL) {
    guard let captcha = prepareCaptcha(url: url) else { return }

    let captchaViewController = captcha.getCaptchaViewController { [weak self] result in
        self?.handleCaptchaResult(result)
    }
    present(captchaViewController, animated: true)
}
```

Коды ошибок приведены в разделе {linkto(#reference-sdk-ios-result)[text=%text]}.

## {heading(Открыть капчу через объект показа)[id=reference-sdk-ios-open]}

Метод `VKCaptcha.openCaptcha(presenter:completion:)` показывает капчу через объект показа. В параметре `presenter` можно передать `VKCaptchaPresenterDefault(presentingViewController:)` с контроллером текущего экрана или реализовать свой `VKCaptchaPresenter`.

Параметры метода:

[cols="2,2,2,4", options="header", width=100%]
|===
|Параметр
|Обязательный
|Тип
|Описание

|`presenter`
|![](../../../../../assets/check.svg "inline")
|`VKCaptchaPresenter`
|Объект, который показывает и закрывает экран капчи. Стандартный объект `VKCaptchaPresenterDefault` показывает капчу модально поверх переданного контроллера

|`completion`
|![](../../../../../assets/check.svg "inline")
|`(Result<String, Error>) -> Void`
|Функция обратного вызова (callback) с результатом прохождения капчи. Подробнее — в разделе {linkto(#reference-sdk-ios-result)[text=%text]}
|===

Пример вызова метода:

```swift
private func openCaptcha(url: URL) {
    guard let captcha = prepareCaptcha(url: url) else { return }

    let presenter = VKCaptchaPresenterDefault(presentingViewController: self)
    captcha.openCaptcha(presenter: presenter) { [weak self] result in
        self?.handleCaptchaResult(result)
    }
}
```

Коды ошибок приведены в разделе {linkto(#reference-sdk-ios-result)[text=%text]}.

## {heading(Запустить невидимую проверку)[id=reference-sdk-ios-invisible]}

{note:info}
Метод доступен в VK Капча SDK начиная с версии 1.0.0.
{/note}

Метод `VKCaptcha.openInvisibleCaptcha(presenter:completion:)` запускает проверку в фоне ({linkto(../../about#captcha-about-types)[text=невидимая капча]}). Если сервис оценит пользователя как подозрительного, VK Капча SDK автоматически покажет видимую капчу.

Передайте `VKCaptchaPresenterDefault(presentingViewController:)` с контроллером, который уже отображается в активном окне приложения, или реализуйте свой `VKCaptchaPresenter`.

Параметры метода:

[cols="2,2,2,4", options="header", width=100%]
|===
|Параметр
|Обязательный
|Тип
|Описание

|`presenter`
|![](../../../../../assets/check.svg "inline")
|`VKCaptchaPresenter`
|Объект, который показывает и закрывает экран капчи. Стандартный объект `VKCaptchaPresenterDefault` запускает скрытую проверку в переданном контроллере и, если требуется участие пользователя, показывает видимую капчу поверх него

|`completion`
|![](../../../../../assets/check.svg "inline")
|`(Result<String, Error>) -> Void`
|Функция обратного вызова (callback) с результатом прохождения капчи. Подробнее — в разделе {linkto(#reference-sdk-ios-result)[text=%text]}
|===

VK Капча SDK отводит по 10 секунд на загрузку страницы, затем на ожидание результата скрытой проверки. Если сервис запросил видимую капчу и она показана пользователю, отсчет времени останавливается: пользователь решает задание без ограничения по времени, ошибка `.timeout` при этом не возникнет.

Пример вызова метода:

```swift
private func checkCaptcha(url: URL) {
    guard let captcha = prepareCaptcha(url: url) else { return }

    let presenter = VKCaptchaPresenterDefault(presentingViewController: self)
    captcha.openInvisibleCaptcha(presenter: presenter) { [weak self] result in
        self?.handleCaptchaResult(result)
    }
}
```

Коды ошибок приведены в разделе {linkto(#reference-sdk-ios-result)[text=%text]}.

## {heading(Обработать результат проверки)[id=reference-sdk-ios-result]}

VK Капча SDK передает в `completion` значение типа `Result<String, Error>` и для видимой, и для невидимой капчи. При `.success(token)` передайте токен бэкенду вашего приложения, чтобы он валидировал его методом {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.validate]}.

При отмене проверки токен бэкенду не передается. Для остальных ошибок определите обработку в приложении.

Пример обработки результата:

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

Здесь `handleCaptchaError(_:)` и `repeatRequest(withCaptchaToken:)` — методы вашего приложения.

Коды ошибок:

[cols="3,7", options="header", width=100%]
|===
|Код `VKCaptchaResultError`
|Описание

|`.cancel`
|Пользователь закрыл капчу или приложение отменило проверку

|`.connection`
|Не удалось загрузить страницу капчи, найти активное окно или показать задание

|`.failed`
|Проверка завершилась отказом, страница вернула ошибку или на этом экземпляре уже запущена невидимая проверка

|`.tokenExpired`
|Сессия истекла. Получите новую ссылку от бэкенда и запустите проверку снова

|`.timeout`
|Истекло время ожидания загрузки страницы или результата проверки

|`.unknown`
|Проверка завершилась без токена и без сообщения об ошибке
|===

Для невидимой капчи, если страница не загрузилась, VK Капча SDK передает в `completion` исходную ошибку загрузки страницы, а не `VKCaptchaResultError`. Обрабатывайте ее в общем случае с помощью `case .failure(let error)`.

## {heading(Закрыть капчу)[id=reference-sdk-ios-close]}

Метод `VKCaptcha.closeCaptcha(animated:completion:)` закрывает видимую капчу или отменяет активную невидимую проверку, в том числе до показа задания.

Параметры метода:

[cols="2,2,2,4", options="header", width=100%]
|===
|Параметр
|Обязательный
|Тип
|Описание

|`animated`
|![](../../../../../assets/no.svg "inline")
|`boolean`
|Признак анимации закрытия капчи. Значение по умолчанию — `true`

|`completion`
|![](../../../../../assets/no.svg "inline")
|`() -> Void`
|Функция обратного вызова (callback) после закрытия капчи
|===

Пример вызова метода:

```swift
private func closeCaptcha() {
    activeCaptcha?.closeCaptcha()
}
```