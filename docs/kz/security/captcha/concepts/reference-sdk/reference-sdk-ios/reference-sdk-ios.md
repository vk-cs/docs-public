# iOS үшін SDK анықтамалығы {params[number=1;position=prefix;anchor=captcha-concepts-reference-sdk-ios]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Жүйелік талаптар {params[number=1.1;position=prefix;anchor=reference-sdk-ios-requirements]}


- iOS 15-нұсқасы және одан жоғары;
- Xcode 16.2-нұсқасы және одан жоғары;
- Swift Package Manager 5.9-нұсқасы және одан жоғары;
- CocoaPods 1.9-нұсқасы және одан жоғары.

## Капчаны инициализациялау {params[number=1.2;position=prefix;anchor=reference-sdk-ios-init]}

Капчаны іске қосуға арналған сілтемені бэкендтен алыңыз. Егер API бастапқы сұрауға жауап ретінде капчадан өту талабын қайтарса, сол жауабындағы сілтемені пайдаланыңыз. Егер бэкенд дайын сілтемені қосымшаға жеке жіберсе, оны VK Капча SDK конфигурациясына беріңіз.

`VKCaptcha` нысанын `VKCaptchaConfiguration(url:theme:language:)` конфигурациясымен жасаңыз.

Конфигурация параметрлері:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Түрі</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`url` (міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`URL`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бэкендтен алынған, капчаны іске қосуға арналған сілтеме</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`theme` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CaptchaTheme`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капчаның түс схемасы. Мүмкін мәндер:

- `.light` — жарық;
- `.dark` — қараңғы;
- `.system` — жүйелік (әдепкі мән)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`language` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`CaptchaLanguage?`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча тапсырмасын локализациялау тілі. Әдепкі бойынша ағымдағы локальдің тілі қолданылады. Егер VK Капча SDK оны қолдамаса, ағылшын тілі қолданылады. Мүмкін мәндер:

- `.russian` — орыс;
- `.english` — ағылшын;
- `.ukrainian` — украин;
- `.spanish` — испан;
- `.german` — неміс;
- `.polish` — поляк;
- `.french` — француз;
- `.turkish` — түрік</p></td>
</tr>
</tbody>
</table>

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

## Капча контроллерін алу {params[number=1.3;position=prefix;anchor=reference-sdk-ios-show]}

`VKCaptcha.getCaptchaViewController(completion:)` әдісі `UIViewController` капча контроллерін қайтарады. Оны белсенді контроллерден UIKit құралдарымен көрсетіңіз.

Әдіс параметрлері:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Түрі</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`completion` (міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`(Result<String, Error>) -> Void`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капчадан өту нәтижесі бар кері шақыру функциясы (callback). Толығырақ — [Тексеру нәтижесін өңдеу](#reference-sdk-ios-result) бөлімінде</p></td>
</tr>
</tbody>
</table>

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

Қате кодтары [Тексеру нәтижесін өңдеу](#reference-sdk-ios-result) бөлімінде келтірілген.

## Көрсету объектісі арқылы капчаны ашу {params[number=1.4;position=prefix;anchor=reference-sdk-ios-open]}

`VKCaptcha.openCaptcha(presenter:completion:)` әдісі капчаны көрсету объектісі арқылы көрсетеді. `presenter` параметрінде ағымдағы экранның контроллерімен `VKCaptchaPresenterDefault(presentingViewController:)` беріңіз немесе өзіңіздің `VKCaptchaPresenter` объектіңізді жүзеге асырыңыз.

Әдіс параметрлері:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Түрі</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`presenter` (міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VKCaptchaPresenter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча экранын көрсететін және жабатын объект. Стандартты `VKCaptchaPresenterDefault` объектісі капчаны берілген контроллер үстінен модальды түрде көрсетеді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`completion` (міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`(Result<String, Error>) -> Void`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капчадан өту нәтижесі бар кері шақыру функциясы (callback). Толығырақ — [Тексеру нәтижесін өңдеу](#reference-sdk-ios-result) бөлімінде</p></td>
</tr>
</tbody>
</table>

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

Қате кодтары [Тексеру нәтижесін өңдеу](#reference-sdk-ios-result) бөлімінде келтірілген.

## Көрінбейтін тексеруді іске қосу {params[number=1.5;position=prefix;anchor=reference-sdk-ios-invisible]}

<info>


Әдіс VK Капча SDK-да 1.0.0 нұсқасынан бастап қолжетімді.

</info>

`VKCaptcha.openInvisibleCaptcha(presenter:completion:)` әдісі тексеруді фондық режимде ([көрінбейтін капча](../../about#captcha-about-types)) іске қосады. Егер сервис пайдаланушыны күдікті деп бағаласа, VK Капча SDK автоматты түрде көрінетін капчаны көрсетеді.

`VKCaptchaPresenterDefault(presentingViewController:)` объектісінде қосымшаның белсенді терезесінде әлдеқашан көрсетілген контроллерді беріңіз немесе өзіңіздің `VKCaptchaPresenter` объектіңізді жүзеге асырыңыз.

Әдіс параметрлері:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Түрі</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`presenter` (міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`VKCaptchaPresenter`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча экранын көрсететін және жабатын объект. Стандартты `VKCaptchaPresenterDefault` объектісі берілген контроллерде жасырын тексеруді іске қосады және, егер пайдаланушының қатысуы қажет болса, оның үстінен көрінетін капчаны көрсетеді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`completion` (міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`(Result<String, Error>) -> Void`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капчадан өту нәтижесі бар кері шақыру функциясы (callback). Толығырақ — [Тексеру нәтижесін өңдеу](#reference-sdk-ios-result) бөлімінде</p></td>
</tr>
</tbody>
</table>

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

Қате кодтары [Тексеру нәтижесін өңдеу](#reference-sdk-ios-result) бөлімінде келтірілген.

## Тексеру нәтижесін өңдеу {params[number=1.6;position=prefix;anchor=reference-sdk-ios-result]}

VK Капча SDK көрінетін және көрінбейтін капча үшін де `completion` арқылы `Result<String, Error>` түріндегі мәнді береді. `.success(token)` кезінде токенді қосымшаңыздың бэкендіне беріңіз, ол оны [GET /captchaNotRobot.validate](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) әдісімен валидацияласын.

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

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 70%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Қате `VKCaptchaResultError`</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`.cancel`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы капчаны жапты немесе қосымша тексеруді тоқтатты</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`.connection`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча бетін жүктеу, белсенді терезені табу немесе тапсырманы көрсету сәтсіз аяқталды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`.failed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тексеру сәтсіз аяқталды, бет қате қайтарды немесе осы данада көрінбейтін тексеру әлдеқашан іске қосылған</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`.tokenExpired`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сессия мерзімі өтті. Бэкендтен жаңа сілтеме алыңыз және тексеруді қайта іске қосыңыз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`.timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бетті жүктеуді немесе тексеру нәтижесін күтудің уақыты өтті</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`.unknown`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тексеру токенсіз және қате хабарламасыз аяқталды</p></td>
</tr>
</tbody>
</table>

Көрінбейтін капча үшін, егер бет жүктелмесе, VK Капча SDK `completion` арқылы `VKCaptchaResultError` емес, бетті жүктеудің бастапқы қатесін береді. Оны `case .failure(let error)` арқылы жалпы жағдайда өңдеңіз.

## Капчаны жабу {params[number=1.7;position=prefix;anchor=reference-sdk-ios-close]}

`VKCaptcha.closeCaptcha(animated:completion:)` әдісі көрінетін капчаны жабады немесе белсенді көрінбейтін тексеруді тоқтатады, тапсырма көрсетілмей тұрғанда да.

Әдіс параметрлері:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Параметр</th>
<th class="tableblock halign-left valign-top">Түрі</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`animated` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капчаны жабу анимациясының белгісі. Әдепкі мәні — `true`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`completion` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`() -> Void`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча жабылғаннан кейінгі кері шақыру функциясы (callback)</p></td>
</tr>
</tbody>
</table>

Әдісті шақыру мысалы:

```swift
private func closeCaptcha() {
    activeCaptcha?.closeCaptcha()
}
```
