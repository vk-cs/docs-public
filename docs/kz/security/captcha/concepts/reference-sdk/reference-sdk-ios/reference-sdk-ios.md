# {heading(iOS үшін SDK анықтамалығы)[id=captcha-concepts-reference-sdk-ios]}

{include(/kz/_includes/_translated_by_ai_kz.md)}

## {heading(Жүйелік талаптар)[id=reference-sdk-ios-requirements]}

{include(../../../../../_includes/_captcha-requirements.md)[tags=captcha-req-ios]}

## {heading(Капчаны инициализациялау)[id=reference-sdk-ios-init]}

Капчаны іске қосуға арналған сілтемені бэкендтен алыңыз. Егер API бастапқы сұрауға жауап ретінде капчадан өту талабын қайтарса, сол жауабындағы сілтемені пайдаланыңыз. Егер бэкенд дайын сілтемені қосымшаға жеке жіберсе, оны VK Капча SDK конфигурациясына беріңіз.

`VKCaptcha` нысанын `VKCaptchaConfiguration(url:theme:language:)` конфигурациясымен жасаңыз.

Конфигурация параметрлері:

[cols="2,2,2,4", options="header", width=100%]
|===
|Параметр
|Міндетті
|Түрі
|Сипаттамасы

|`url`
|![](../../../../../assets/check.svg "inline")
|`URL`
|Бэкендтен алынған, капчаны іске қосуға арналған сілтеме

|`theme`
|![](../../../../../assets/no.svg "inline")
|`CaptchaTheme`
|Капчаның түс схемасы. Мүмкін мәндер:

- `.light` — жарық;
- `.dark` — қараңғы;
- `.system` — жүйелік (әдепкі мән)

|`language`
|![](../../../../../assets/no.svg "inline")
|`CaptchaLanguage?`
|Капча тапсырмасын локализациялау тілі. Әдепкі бойынша ағымдағы локальдің тілі қолданылады. Егер VK Капча SDK оны қолдамаса, ағылшын тілі қолданылады. Мүмкін мәндер:

- `.russian` — орыс;
- `.english` — ағылшын;
- `.ukrainian` — украин;
- `.spanish` — испан;
- `.german` — неміс;
- `.polish` — поляк;
- `.french` — француз;
- `.turkish` — түрік
|===

Конфигурацияны жасау мысалы:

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

Мұнда `activeCaptcha` қасиеті нәтиже алынғанға дейін капча данасын ұстап тұрады. Капчаны негізгі ағында (main thread) іске қосыңыз және жабыңыз.

## {heading(Капча контроллерін алу)[id=reference-sdk-ios-show]}

`VKCaptcha.getCaptchaViewController(completion:)` әдісі `UIViewController` капча контроллерін қайтарады. Оны белсенді контроллерден UIKit құралдарымен көрсетіңіз.

Әдіс параметрлері:

[cols="2,2,2,4", options="header", width=100%]
|===
|Параметр
|Міндетті
|Түрі
|Сипаттамасы

|`completion`
|![](../../../../../assets/check.svg "inline")
|`(Result<String, Error>) -> Void`
|Капчадан өту нәтижесі бар кері шақыру функциясы (callback). Толығырақ — {linkto(#reference-sdk-ios-result)[text=%text]} бөлімінде
|===

Әдісті шақыру мысалы:

```swift
private func showCaptcha(url: URL) {
    guard let captcha = prepareCaptcha(url: url) else { return }

    let captchaViewController = captcha.getCaptchaViewController { [weak self] result in
        self?.handleCaptchaResult(result)
    }
    present(captchaViewController, animated: true)
}
```

Қате кодтары {linkto(#reference-sdk-ios-result)[text=%text]} бөлімінде келтірілген.

## {heading(Көрсету объектісі арқылы капчаны ашу)[id=reference-sdk-ios-open]}

`VKCaptcha.openCaptcha(presenter:completion:)` әдісі капчаны көрсету объектісі арқылы көрсетеді. `presenter` параметрінде ағымдағы экранның контроллерімен `VKCaptchaPresenterDefault(presentingViewController:)` беріңіз немесе өзіңіздің `VKCaptchaPresenter` объектіңізді жүзеге асырыңыз.

Әдіс параметрлері:

[cols="2,2,2,4", options="header", width=100%]
|===
|Параметр
|Міндетті
|Түрі
|Сипаттамасы

|`presenter`
|![](../../../../../assets/check.svg "inline")
|`VKCaptchaPresenter`
|Капча экранын көрсететін және жабатын объект. Стандартты `VKCaptchaPresenterDefault` объектісі капчаны берілген контроллер үстінен модальды түрде көрсетеді

|`completion`
|![](../../../../../assets/check.svg "inline")
|`(Result<String, Error>) -> Void`
|Капчадан өту нәтижесі бар кері шақыру функциясы (callback). Толығырақ — {linkto(#reference-sdk-ios-result)[text=%text]} бөлімінде
|===

Әдісті шақыру мысалы:

```swift
private func openCaptcha(url: URL) {
    guard let captcha = prepareCaptcha(url: url) else { return }

    let presenter = VKCaptchaPresenterDefault(presentingViewController: self)
    captcha.openCaptcha(presenter: presenter) { [weak self] result in
        self?.handleCaptchaResult(result)
    }
}
```

Қате кодтары {linkto(#reference-sdk-ios-result)[text=%text]} бөлімінде келтірілген.

## {heading(Көрінбейтін тексеруді іске қосу)[id=reference-sdk-ios-invisible]}

{note:info}
Әдіс VK Капча SDK-да 1.0.0 нұсқасынан бастап қолжетімді.
{/note}

`VKCaptcha.openInvisibleCaptcha(presenter:completion:)` әдісі тексеруді фондық режимде ({linkto(../../about#captcha-about-types)[text=көрінбейтін капча]}) іске қосады. Егер сервис пайдаланушыны күдікті деп бағаласа, VK Капча SDK автоматты түрде көрінетін капчаны көрсетеді.

`VKCaptchaPresenterDefault(presentingViewController:)` объектісінде қосымшаның белсенді терезесінде әлдеқашан көрсетілген контроллерді беріңіз немесе өзіңіздің `VKCaptchaPresenter` объектіңізді жүзеге асырыңыз.

Әдіс параметрлері:

[cols="2,2,2,4", options="header", width=100%]
|===
|Параметр
|Міндетті
|Түрі
|Сипаттамасы

|`presenter`
|![](../../../../../assets/check.svg "inline")
|`VKCaptchaPresenter`
|Капча экранын көрсететін және жабатын объект. Стандартты `VKCaptchaPresenterDefault` объектісі берілген контроллерде жасырын тексеруді іске қосады және, егер пайдаланушының қатысуы қажет болса, оның үстінен көрінетін капчаны көрсетеді

|`completion`
|![](../../../../../assets/check.svg "inline")
|`(Result<String, Error>) -> Void`
|Капчадан өту нәтижесі бар кері шақыру функциясы (callback). Толығырақ — {linkto(#reference-sdk-ios-result)[text=%text]} бөлімінде
|===

VK Капча SDK беттің жүктелуіне 10 секунд, содан кейін жасырын тексеру нәтижесін күтуге 10 секунд бөледі. Егер сервис көрінетін капчаны сұраса және ол пайдаланушыға көрсетілсе, уақыт есептеуі тоқтайды: пайдаланушы тапсырманы уақыт шектеуінсіз шешеді, `.timeout` қатесі орын алмайды.

Әдісті шақыру мысалы:

```swift
private func checkCaptcha(url: URL) {
    guard let captcha = prepareCaptcha(url: url) else { return }

    let presenter = VKCaptchaPresenterDefault(presentingViewController: self)
    captcha.openInvisibleCaptcha(presenter: presenter) { [weak self] result in
        self?.handleCaptchaResult(result)
    }
}
```

Қате кодтары {linkto(#reference-sdk-ios-result)[text=%text]} бөлімінде келтірілген.

## {heading(Тексеру нәтижесін өңдеу)[id=reference-sdk-ios-result]}

VK Капча SDK көрінетін және көрінбейтін капча үшін де `completion` арқылы `Result<String, Error>` түріндегі мәнді береді. `.success(token)` кезінде токенді қосымшаңыздың бэкендіне беріңіз, ол оны {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.validate]} әдісімен валидацияласын.

Тексеру тоқтатылғанда токен бэкендке берілмейді. Қалған қателер үшін қосымшада өңдеуді анықтаңыз.

Нәтижені өңдеу мысалы:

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

Мұнда `handleCaptchaError(_:)` және `repeatRequest(withCaptchaToken:)` — қосымшаңыздың әдістері.

Қате кодтары:

[cols="3,7", options="header", width=100%]
|===
|Қате `VKCaptchaResultError`
|Сипаттамасы

|`.cancel`
|Пайдаланушы капчаны жапты немесе қосымша тексеруді тоқтатты

|`.connection`
|Капча бетін жүктеу, белсенді терезені табу немесе тапсырманы көрсету сәтсіз аяқталды

|`.failed`
|Тексеру сәтсіз аяқталды, бет қате қайтарды немесе осы данада көрінбейтін тексеру әлдеқашан іске қосылған

|`.tokenExpired`
|Сессия мерзімі өтті. Бэкендтен жаңа сілтеме алыңыз және тексеруді қайта іске қосыңыз

|`.timeout`
|Бетті жүктеуді немесе тексеру нәтижесін күтудің уақыты өтті

|`.unknown`
|Тексеру токенсіз және қате хабарламасыз аяқталды
|===

Көрінбейтін капча үшін, егер бет жүктелмесе, VK Капча SDK `completion` арқылы `VKCaptchaResultError` емес, бетті жүктеудің бастапқы қатесін береді. Оны `case .failure(let error)` арқылы жалпы жағдайда өңдеңіз.

## {heading(Капчаны жабу)[id=reference-sdk-ios-close]}

`VKCaptcha.closeCaptcha(animated:completion:)` әдісі көрінетін капчаны жабады немесе белсенді көрінбейтін тексеруді тоқтатады, тапсырма көрсетілмей тұрғанда да.

Әдіс параметрлері:

[cols="2,2,2,4", options="header", width=100%]
|===
|Параметр
|Міндетті
|Түрі
|Сипаттамасы

|`animated`
|![](../../../../../assets/no.svg "inline")
|`boolean`
|Капчаны жабу анимациясының белгісі. Әдепкі мәні — `true`

|`completion`
|![](../../../../../assets/no.svg "inline")
|`() -> Void`
|Капча жабылғаннан кейінгі кері шақыру функциясы (callback)
|===

Әдісті шақыру мысалы:

```swift
private func closeCaptcha() {
    activeCaptcha?.closeCaptcha()
}
```
