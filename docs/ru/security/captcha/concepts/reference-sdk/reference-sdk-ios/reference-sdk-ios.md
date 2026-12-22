# Справочник SDK для iOS {params[number=1;position=prefix;anchor=captcha-concepts-reference-sdk-ios]}

## Системные требования {params[number=1.1;position=prefix;anchor=reference-sdk-ios-requirements]}


- iOS версии 15 и выше;
- Xcode версии 16.2 и выше;
- Swift Package Manager версии 5.9 и выше;
- CocoaPods версии 1.9 и выше.

## Инициализировать капчу {params[number=1.2;position=prefix;anchor=reference-sdk-ios-init]}

Получите ссылку для запуска капчи от бэкенда. Если API возвращает требование пройти капчу в ответ на исходный запрос, используйте ссылку из этого ответа. Если бэкенд передает приложению готовую ссылку отдельно, передайте ее в конфигурацию VK Капча SDK.

Создайте объект `VKCaptcha` с конфигурацией `VKCaptchaConfiguration(url:theme:language:)`.

Параметры конфигурации:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`url` (обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`URL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ссылка для запуска капчи, полученная от бэкенда</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`theme` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CaptchaTheme`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Цветовая тема капчи. Возможные значения:

- `.light` — светлая;
- `.dark` — темная;
- `.system` — системная (значение по умолчанию)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`language` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CaptchaLanguage?`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Язык локализации задания капчи. По умолчанию используется язык текущей локали. Если VK Капча SDK его не поддерживает, используется английский. Возможные значения:

- `.russian` — русский;
- `.english` — английский;
- `.ukrainian` — украинский;
- `.spanish` — испанский;
- `.german` — немецкий;
- `.polish` — польский;
- `.french` — французский;
- `.turkish` — турецкий</p></td>
</tr>
</tbody>
</table>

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

## Получить контроллер капчи {params[number=1.3;position=prefix;anchor=reference-sdk-ios-show]}

Метод `VKCaptcha.getCaptchaViewController(completion:)` возвращает контроллер капчи `UIViewController`. Покажите его из активного контроллера средствами UIKit.

Параметры метода:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`completion` (обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`(Result<String, Error>) -> Void`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Функция обратного вызова (callback) с результатом прохождения капчи. Подробнее — в разделе [Обработать результат проверки](#reference-sdk-ios-result)</p></td>
</tr>
</tbody>
</table>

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

Коды ошибок приведены в разделе [Обработать результат проверки](#reference-sdk-ios-result).

## Открыть капчу через объект показа {params[number=1.4;position=prefix;anchor=reference-sdk-ios-open]}

Метод `VKCaptcha.openCaptcha(presenter:completion:)` показывает капчу через объект показа. В параметре `presenter` можно передать `VKCaptchaPresenterDefault(presentingViewController:)` с контроллером текущего экрана или реализовать свой `VKCaptchaPresenter`.

Параметры метода:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`presenter` (обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VKCaptchaPresenter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объект, который показывает и закрывает экран капчи. Стандартный объект `VKCaptchaPresenterDefault` показывает капчу модально поверх переданного контроллера</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`completion` (обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`(Result<String, Error>) -> Void`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Функция обратного вызова (callback) с результатом прохождения капчи. Подробнее — в разделе [Обработать результат проверки](#reference-sdk-ios-result)</p></td>
</tr>
</tbody>
</table>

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

Коды ошибок приведены в разделе [Обработать результат проверки](#reference-sdk-ios-result).

## Запустить невидимую проверку {params[number=1.5;position=prefix;anchor=reference-sdk-ios-invisible]}

<info>


Метод доступен в VK Капча SDK начиная с версии 1.0.0.

</info>

Метод `VKCaptcha.openInvisibleCaptcha(presenter:completion:)` запускает проверку в фоне ([невидимая капча](../../about#captcha-about-types)). Если сервис оценит пользователя как подозрительного, VK Капча SDK автоматически покажет видимую капчу.

Передайте `VKCaptchaPresenterDefault(presentingViewController:)` с контроллером, который уже отображается в активном окне приложения, или реализуйте свой `VKCaptchaPresenter`.

Параметры метода:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`presenter` (обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VKCaptchaPresenter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Объект, который показывает и закрывает экран капчи. Стандартный объект `VKCaptchaPresenterDefault` запускает скрытую проверку в переданном контроллере и, если требуется участие пользователя, показывает видимую капчу поверх него</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`completion` (обязательный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`(Result<String, Error>) -> Void`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Функция обратного вызова (callback) с результатом прохождения капчи. Подробнее — в разделе [Обработать результат проверки](#reference-sdk-ios-result)</p></td>
</tr>
</tbody>
</table>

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

Коды ошибок приведены в разделе [Обработать результат проверки](#reference-sdk-ios-result).

## Обработать результат проверки {params[number=1.6;position=prefix;anchor=reference-sdk-ios-result]}

VK Капча SDK передает в `completion` значение типа `Result<String, Error>` и для видимой, и для невидимой капчи. При `.success(token)` передайте токен бэкенду вашего приложения, чтобы он валидировал его методом [GET /captchaNotRobot.validate](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha).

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

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 70%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код `VKCaptchaResultError`</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`.cancel`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пользователь закрыл капчу или приложение отменило проверку</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`.connection`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Не удалось загрузить страницу капчи, найти активное окно или показать задание</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`.failed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Проверка завершилась отказом, страница вернула ошибку или на этом экземпляре уже запущена невидимая проверка</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`.tokenExpired`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сессия истекла. Получите новую ссылку от бэкенда и запустите проверку снова</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`.timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Истекло время ожидания загрузки страницы или результата проверки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`.unknown`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Проверка завершилась без токена и без сообщения об ошибке</p></td>
</tr>
</tbody>
</table>

Для невидимой капчи, если страница не загрузилась, VK Капча SDK передает в `completion` исходную ошибку загрузки страницы, а не `VKCaptchaResultError`. Обрабатывайте ее в общем случае с помощью `case .failure(let error)`.

## Закрыть капчу {params[number=1.7;position=prefix;anchor=reference-sdk-ios-close]}

Метод `VKCaptcha.closeCaptcha(animated:completion:)` закрывает видимую капчу или отменяет активную невидимую проверку, в том числе до показа задания.

Параметры метода:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Тип</th>
<th class="tableblock halign-left valign-top">Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`animated` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Признак анимации закрытия капчи. Значение по умолчанию — `true`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`completion` (опциональный)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`() -> Void`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Функция обратного вызова (callback) после закрытия капчи</p></td>
</tr>
</tbody>
</table>

Пример вызова метода:

```swift
private func closeCaptcha() {
    activeCaptcha?.closeCaptcha()
}
```