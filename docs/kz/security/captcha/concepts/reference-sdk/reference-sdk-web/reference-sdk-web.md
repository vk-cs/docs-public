# Веб-қосымшаларға арналған SDK анықтамалығы {params[number=1;position=prefix;anchor=captcha-concepts-reference-sdk-web]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Жүйелік талаптар {params[number=1.1;position=prefix;anchor=reference-sdk-web-requirements]}


Қолдау көрсетілетін браузерлер:

- Google Chrome 52-нұсқасы және одан жоғары;
- Microsoft Edge 79-нұсқасы және одан жоғары;
- Firefox 57-нұсқасы және одан жоғары;
- Safari 11-нұсқасы және одан жоғары;
- Opera 39-нұсқасы және одан жоғары;
- Яндекс Браузер 16.9-нұсқасы және одан жоғары.

<info>


Internet Explorer браузеріне қолдау көрсетілмейді.

</info>

## Капчаны орнату {params[number=1.2;position=prefix;anchor=reference-sdk-web-render]}

`captchaWidget.render()` әдісі капчаны бетке орнатады және капча қызметін іске қосады. Орнату әлі жалғасып жатқанда немесе капча орнатылып қойғанда әдісті қайта шақыру `already_initialized` қатесімен қабылданбайды. Келесі орнатудан алдын [captchaWidget.destroy()](#reference-sdk-web-destroy) әдісін шақырыңыз.

Әдісті шақыру мысалы:

```typescript
await captchaWidget.render({
   link: captchaLink,
   lang: 'ru',
   invisible: true,
});
```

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`link` (міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча виджетін іске қосуға арналған сілтеме, [GET /captchaNotRobot.createSession](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) әдісінің жауабындағы `link` параметрінде алынған. Сессиялық токен мен метадеректерді қамтиды:

- `domain` — капча қолданылатын домен;
- `session_token` — сессиялық токен;
- `variant` — капчаның көрсетілу түрі (`block` немесе `popup`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`invisible` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[көрінбейтін капча](../../about#captcha-about-types) белгісі. Мүмкін мәндер:

- `true` — көрінбейтін капча, тексеру фондық режимде жүреді және [captchaWidget.execute()](#reference-sdk-web-execute) әдісімен іске қосылады;
- `false` — көрінетін капча</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`hideFailureScreens` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Көрінбейтін капчаның тексеруі сәтсіз аяқталғанда қате туралы хабарламасы бар стандартты қалқымалы терезені жасыру белгісі. Параметр тек `invisible: true`мен бірге жұмыс істейді. Мүмкін мәндер:

- `true` — тексеру сәтсіз аяқталғанда терезе көрсетілмейді, ал себеп коды [captchaWidget.execute()](#reference-sdk-web-execute) әдісінің promise-объектісінің қабылданбауында және `captcha: check failed` оқиғасының `reason` өрісінде келеді;
- `false` — тексеру сәтсіз аяқталғанда пайдаланушыға қате туралы хабарламасы бар стандартты қалқымалы терезе көрсетіледі (әдепкі мән).

Параметр VK Капча SDK-да 2.1.0 нұсқасынан бастап қолжетімді. Толығырақ — [Көрінбейтін капчаның сәтсіз тексеруін өңдеу](#reference-sdk-web-hide-failure-screens) бөлімінде</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`container` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HTMLElement` \| `string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча ендірілетін HTML-элемент немесе CSS-селектор. Көрсетілмесе, капча [captchaWidget.execute()](#reference-sdk-web-execute) әдісі арқылы беттің үстінде қалқымалы терезеде көрсетіледі.

Егер CSS-селектор элементтерді таппаса, ендірілген капчаның орнына қалқымалы терезе көрсетіледі. Бұл қате емес</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`lang` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча тапсырмасының және деректерді өңдеу туралы хабарламаның локализация тілі. Көрсетілмесе, браузер тілі қолданылады. Егер браузер тілі қызметке белгісіз болса, тапсырма тілі серверде анықталады, ал хабарлама орыс тілінде көрсетіледі. Мүмкін мәндер:

- `ru` — орысша;
- `be` — беларусша;
- `de` — немісше;
- `en` — ағылшынша;
- `es` — испанша;
- `fr` — французша;
- `kk` — қазақша;
- `pl` — поляқша;
- `tr` — түрікше;
- `uk` — украинша;
- `uz` — өзбекше;
- `zh` — қытайша</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`scheme` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча виджетінің түс схемасы. Мүмкін мәндер:

- `light` — ашық;
- `dark` — қараңғы.

Әдепкі бойынша капча интеграцияланған беттің немесе қосымшаның түс схемасына сәйкес келеді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`notice` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`object`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Деректерді өңдеу туралы хабарлама параметрлері. Хабарлама тек `invisible: true` кезінде көрсетіледі. Хабарламадағы мәтінді мен сілтемені өзгертуге болмайды, себебі бұл заңды хабарлама</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`notice`.`position` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Хабарлама көрсетілетін беттің бұрышы. Мүмкін мәндер:

- `bottom-right` — төменгі оң жақ (әдепкі);
- `bottom-left` — төменгі сол жақ;
- `top-right` — жоғарғы оң жақ;
- `top-left` — жоғарғы сол жақ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`notice`.`hidden` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Хабарламаны жасыру белгісі. Мүмкін мәндер:

- `true` — хабарлама жасырылған;
- `false` — хабарлама көрсетіледі (әдепкі).
Егер деректерді өңдеу туралы хабарлама жасырылған болса, өз хабарламаңызды қосыңыз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`notice`.`draggable` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Хабарламаны экран жиегі бойымен жылжыту белгісі. Таңдалған орын осы доменде сақталады. Мүмкін мәндер:

- `true` — жылжытуға рұқсат етілген;
- `false` — жылжытуға тыйым салынған (әдепкі)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`slowLoadAfter` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`number`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча виджеті әлі жүктелмеген оқиға жіберілетін уақыт, миллисекундпен. Әдепкі мәні — `10000`. Осы уақыт өткеннен кейін VK Капча SDK `captcha: load slow` оқиғасын жібереді. Оқиғаны жіберу капчаның жүктелуін тоқтатпайды</p></td>
</tr>
</tbody>
</table>

Әдіс капча дайындығы бар promise-объектіні қайтарады:

```console
promise resolve
promise reject <ҚАТЕЛІК>
```

Қате кодтары:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 70%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Себебі</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`invalid_link`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча виджетін іске қосу сілтемесінің қатесі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`mount_failed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капчаны бетке орнату мүмкін болмады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`already_initialized`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Осы виджет данасында капчаны орнату әлі жалғасып жатыр немесе капча орнатылып қойған. Әдісті қайта шақырар алдын [captchaWidget.close()](#reference-sdk-web-close) әдісінен кейін [captchaWidget.destroy()](#reference-sdk-web-destroy) әдісін шақырыңыз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`failed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча қызметі қате туралы хабарлады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`close`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы капчаны жапқан</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`destroyed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча [captchaWidget.destroy()](#reference-sdk-web-destroy) әдісімен беттен алынған</p></td>
</tr>
</tbody>
</table>

## Пайдаланушыны тексеруді іске қосу {params[number=1.3;position=prefix;anchor=reference-sdk-web-execute]}

`captchaWidget.execute()` әдісі:

- пайдаланушыны тексеруді іске қосады;
- егер [captchaWidget.render()](#reference-sdk-web-render) әдісінде көрсетілген болса, капчасы бар қалқымалы терезені көрсетеді;
- бэкендке беру үшін капчаны сәтті өткен токенін қайтарады.

Әдетте ол пайдаланушының мақсатты әрекетіне, мысалы, форманы жіберуге жауап ретінде іске қосылады, сонымен қатар оны капчаны бастаған бэкендтің жауабы бойынша да шақыруға болады.

Сәтті тексеруден кейін әдісті қайта шақыру `already_checked` қатесімен қабылданбайды. Сол жүктелуде келесі тексеруді бастау үшін:

- [captchaWidget.destroy()](#reference-sdk-web-destroy) әдісін шақырыңыз;
- капчаны [captchaWidget.render()](#reference-sdk-web-render) әдісімен қайтадан орнатыңыз, ол үшін [GET /captchaNotRobot.createSession](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) әдісінің жауабындағы жаңа сілтемені қолданыңыз.

Терезесі жасырылған көрінбейтін капчаның сәтсіз тексеруін өңдеу тәртібі [Көрінбейтін капчаның сәтсіз тексеруін өңдеу](#reference-sdk-web-hide-failure-screens) бөлімінде сипатталған.

Әдісті шақыру мысалы:

```typescript
const successToken = await captchaWidget.execute();
```

`captchaWidget.execute()` әдісінің параметрлері:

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`timeout` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`number`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча қызметінің жауабын күту уақыты, миллисекундпен. Әдепкі мәні — `10000`.

Есептеу әдіс шақырылған сәттен басталады. Егер капча әлі жүктеліп жатса, жүктелуді күту тайм-аутқа кіреді.

Тайм-аут аяқталғаннан кейін promise-объект `timeout` қатесімен қабылданбайды, бірақ капча бетте қалады: `captchaWidget.execute()` әдісінің келесі шақыруы капча жүктелген бойда капча қызметіне жіберіледі.

Егер капча көрінетін тапсырмаға айналса, тайм-аут алынады, пайдаланушы тапсырманы уақыт шектеусіз шешеді</p></td>
</tr>
</tbody>
</table>

Әдіс тексеру нәтижесі бар promise-объектіні қайтарады:

```console
promise resolve <КАПЧАНЫ ӨТУ ТОКЕНІ>
promise reject <ҚАТЕЛІК>
```

Мұнда:

- `<КАПЧАНЫ ӨТУ ТОКЕНІ>` — пайдаланушы капчадан өткен жағдайдағы сәтті өту токені;
- `<ҚАТЕЛІК>` — қате коды.

Қате кодтары:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 70%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Себебі</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`not_initialized`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[captchaWidget.render()](#reference-sdk-web-render) әдісі шақырылмаған немесе қатемен аяқталған</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`not_passed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы капчамен өзара әрекеттеспеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`timeout`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тексеруге жауап белгіленген уақытта келмеген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`token_expired`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Токеннің қолданылу мерзімі аяқталған</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`failed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тексеру сәтсіз өткен немесе капча виджетінің қатесі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`limit_reached`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Көрінбейтін капчаның фондық тексеруі сәтсіз аяқталды: әрекеттер санының шегіне жетілді.

Код [captchaWidget.render()](#reference-sdk-web-render) әдісінде `hideFailureScreens` параметрі қосулы болғанда ғана қайтарылады. Толығырақ — [Көрінбейтін капчаның сәтсіз тексеруін өңдеу](#reference-sdk-web-hide-failure-screens) бөлімінде</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`server_error`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Көрінбейтін капчаның фондық тексеруі сәтсіз аяқталды: капча қызметі тексеруді орындау кезінде қате қайтарды.

Код [captchaWidget.render()](#reference-sdk-web-render) әдісінде `hideFailureScreens` параметрі қосулы болғанда ғана қайтарылады. Толығырақ — [Көрінбейтін капчаның сәтсіз тексеруін өңдеу](#reference-sdk-web-hide-failure-screens) бөлімінде</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`blocked`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Көрінбейтін капчаның фондық тексеруі сәтсіз аяқталды: сервис пайдаланушыны адам деп танымады және көрінетін тапсырманы ұсынбады.

Код [captchaWidget.render()](#reference-sdk-web-render) әдісінде `hideFailureScreens` параметрі қосулы болғанда ғана қайтарылады. Толығырақ — [Көрінбейтін капчаның сәтсіз тексеруін өңдеу](#reference-sdk-web-hide-failure-screens) бөлімінде</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`already_checked`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тексеру бұрыннан өтілген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`close`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пайдаланушы капчаны жапқан</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`destroyed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча [captchaWidget.destroy()](#reference-sdk-web-destroy) әдісімен беттен алынған</p></td>
</tr>
</tbody>
</table>

## Оқиғаларға жазылу {params[number=1.4;position=prefix;anchor=reference-sdk-web-events-on]}

Оқиғаларға жазылу үшін `captchaWidget.on()` әдісі қолданылады. Оқиға атаулары `CaptchaPublicEvents` объектісінің қасиеттері ретінде қолжетімді.

Әдісті шақыру мысалы:

```typescript
import { CaptchaPublicEvents } from '@vkid/captcha';

captchaWidget.on(CaptchaPublicEvents.SUCCESS, () => setCanSubmit(true));
```

Жазылға болатын оқиғалар:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 20%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Оқиға</th>
<th class="tableblock halign-left valign-top">Деректер</th>
<th class="tableblock halign-left valign-top">Қашан жіберіледі</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`captcha: success`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`{ token }`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тексеру өтілді. Ендірілген құсбелгіде — жалауша басылған сәтте</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`captcha: challenge visible`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Көрінбейтін тексеру көрінетін тапсырмаға айналды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`captcha: challenge hidden`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Көрінетін тапсырма жиналды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`captcha: check failed`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`{ reason }`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Көрінбейтін капчаның фондық тексеруі сәтсіз аяқталды, ал қате туралы хабарламасы бар стандартты қалқымалы терезе көрсетілмейді. Оқиға [captchaWidget.render()](#reference-sdk-web-render) әдісінде `hideFailureScreens` параметрі қосулы болғанда ғана жіберіледі. `reason` өрісінде [captchaWidget.execute()](#reference-sdk-web-execute) әдісінің promise-объектісі қабылданбаған сол код келеді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`captcha: token expired`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Токеннің қолданылу мерзімі аяқталды, оны бэкендке жіберу енді мағынасыз</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`captcha: load slow`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`{ slowLoadAfter }`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча виджетінің жүктелуі [captchaWidget.render()](#reference-sdk-web-render) әдісінде көрсетілген `slowLoadAfter` шегінен ұзаққа созылып жатыр. Бұл қате емес, капча жүктелуін жалғастырады</p></td>
</tr>
</tbody>
</table>

<warn>


Оқиғаларға [captchaWidget.render()](#reference-sdk-web-render) әдісін шақырар алдында жазылыңыз, әйтпесе ерте оқиғалар жоғалады.

</warn>

Ескірген [captchaWidget.show()](#reference-sdk-web-show) әдісін қолданғанда оқиғалар жіберілмейді. Нәтиже тек әдістің promise-объектісі арқылы келеді.

## Оқиғалардан жазылудан бас тарту {params[number=1.5;position=prefix;anchor=reference-sdk-web-events-off]}

Оқиғаларға жазылудан бас тарту үшін `captchaWidget.off()` әдісін қолданыңыз.

Әдісті шақыру мысалы:

```typescript
import { CaptchaPublicEvents } from '@vkid/captcha';

captchaWidget.off(CaptchaPublicEvents.SUCCESS, onSuccess);
```

<warn>


[captchaWidget.on()](#reference-sdk-web-events-on) әдісінде берген сол өңдеу функциясын беріңіз. Онсыз жазылудан бас тарту орындалмайды.

</warn>

## Көрінбейтін капчаның сәтсіз тексеруін өңдеу {params[number=1.6;position=prefix;anchor=reference-sdk-web-hide-failure-screens]}

Әдепкі бойынша көрінбейтін капчаның фондық тексеруі сәтсіз аяқталғанда пайдаланушыға қате туралы хабарламасы бар стандартты қалқымалы терезе көрсетіледі. Оның орнына өз хабарламаңызды көрсету немесе өңдеудің өз сценарийін қолдану үшін `hideFailureScreens` параметрін [captchaWidget.render()](#reference-sdk-web-render) әдісінде `invisible: true`мен бірге қосыңыз.

Параметр қосулы кезде стандартты қалқымалы терезе төмендегі кестеде келтірілген үш жағдайда жасырылады. Сервис көрінетін тапсырма сұраса, терезе жасырылмайды. Терезе жасырылғанда [captchaWidget.execute()](#reference-sdk-web-execute) әдісінің promise-объектісі жол кодымен қабылданбайды, ал VK Капча SDK `captcha: check failed` оқиғасын `reason` өрісінде сол кодпен жібереді.

Қате кодтары:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 30%;">
<col style="width: 70%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Код</th>
<th class="tableblock halign-left valign-top">Себебі</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`limit_reached`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Әрекеттер санының шегіне жетілді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`server_error`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча қызметі тексеруді орындау кезінде қате қайтарды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`blocked`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис пайдаланушыны адам деп танымады және көрінетін тапсырманы ұсынбады</p></td>
</tr>
</tbody>
</table>

TypeScript-те жол кодтарының орнына `CaptchaCheckFailureReason` санауын (enum), ал оқиға атауының орнына `CaptchaPublicEvents.CHECK_FAILED` тұрақтысын қолдануға болады.

Тексеру өтілсе, [captchaWidget.execute()](#reference-sdk-web-execute) әдісі токен қайтарады. Сервис көрінетін тапсырма сұраса, VK Капча SDK оны ашады және дерексіз `captcha: challenge visible` оқиғасын жібереді, ал promise-объекті тапсырма нәтижесін күтуді жалғастырады. Параметр өшірулі кезде және көрінетін режимдерде бұрынғы әрекет қолданылады.

Сәтсіз тексеруді екі тәсілмен өңдеуге болады: [captchaWidget.execute()](#reference-sdk-web-execute) әдісінің promise-объектісі қабылданбауы арқылы немесе `captcha: check failed` оқиғасы арқылы.

Екі тәсілде де VK Капча SDK `Object.values` әдісін шақырады. Бұл әдіс жоқ браузерлерде, мысалы Google Chrome 52 және 53 нұсқаларында, VK Капча SDK жүктелгенше [полифилл қосыңыз](../../../instructions/connect-web/connect-web-install#captcha-connect-web-install).

[captchaWidget.execute()](#reference-sdk-web-execute) әдісінің promise-объектісі қабылданбауы арқылы өңдеу мысалы:

```typescript
import { CaptchaWidget } from '@vkid/captcha';

const captchaWidget = new CaptchaWidget();
let disposed = false;
let ready = false;
let submitting = false;

async function onSubmit(event: Event) {
    event.preventDefault();
    if (!ready || submitting) {
        return;
    }
    submitting = true;
    try {
        const token = await captchaWidget.execute().catch((reason: unknown) => {
            if (!disposed) {
                showCaptchaFailure(reason);
            }
        });
        if (!disposed && token !== undefined) {
            await submitForm(token);
        }
    } finally {
        submitting = false;
    }
}

form.addEventListener('submit', onSubmit);

function disposeCaptcha() {
    disposed = true;
    form.removeEventListener('submit', onSubmit);
    captchaWidget.destroy();
}

try {
    await captchaWidget.render({ link, invisible: true, hideFailureScreens: true });
    ready = true;
} catch (reason) {
    if (!disposed) {
        showCaptchaFailure(reason);
    }
}
```

Мұнда:

- Форманы жіберу өңдеушісі [captchaWidget.render()](#reference-sdk-web-render) шақырылғанға дейін қосылады. Капча дайын болмағанша немесе орнату қатемен аяқталса, форманы жіберу тоқтатылады.
- `showCaptchaFailure()` және `submitForm()` — қосымшаңыздың функциялары. `showCaptchaFailure()` орнату мен тексеру қателерін көрсетеді.
- `form` — қосымшаның HTML-формасы.
- `link` — бэкендтен алынған капчаны іске қосу сілтемесі.
- `submitForm()` форманы жібергеннен және мүмкін қателерді өңдегеннен кейін аяқталатын promise-объектісін қайтарады.
- `ready` флагы капча орнатылғанға дейін форманың жіберілмеуін қамтамасыз етеді.
- `submitting` флагы тексеру немесе форманы жіберу кезінде форманың қайта жіберілмеуін қамтамасыз етеді.
- `disposeCaptcha()` функциясы жіберу өңдеушісін алып тастайды және виджетті жояды. `disposed` флагы нәтиже оны шақырғаннан кейін келгенде қате көрсетілмеуін немесе токен жіберілмеуін қамтамасыз етеді.
- `catch` өңдеушісіне [captchaWidget.execute()](#reference-sdk-web-execute) әдісінің барлық қабылданбаулары түседі: сәтсіз тексерудің үш коды және қалған қате кодтары, мысалы `timeout`.

`captcha: check failed` оқиғасы арқылы өңдеу мысалы:

```typescript
import { CaptchaCheckFailureReason, CaptchaPublicEvents, CaptchaWidget } from '@vkid/captcha';

const captchaWidget = new CaptchaWidget();
const failureReasons = new Set<unknown>([
    CaptchaCheckFailureReason.LIMIT_REACHED,
    CaptchaCheckFailureReason.SERVER_ERROR,
    CaptchaCheckFailureReason.BLOCKED,
]);

let disposed = false;
let ready = false;
let submitting = false;

captchaWidget.on(CaptchaPublicEvents.CHECK_FAILED,
    ({ reason }: { reason: CaptchaCheckFailureReason }) => {
        if (!disposed) {
            showCaptchaFailure(reason);
        }
    }
);

async function onSubmit(event: Event) {
    event.preventDefault();
    if (!ready || submitting) {
        return;
    }
    submitting = true;
    try {
        const token = await captchaWidget.execute().catch((reason: unknown) => {
            if (!disposed && !failureReasons.has(reason)) {
                showCaptchaError(reason);
            }
        });
        if (!disposed && token !== undefined) {
            await submitForm(token);
        }
    } finally {
        submitting = false;
    }
}

form.addEventListener('submit', onSubmit);

function disposeCaptcha() {
    disposed = true;
    form.removeEventListener('submit', onSubmit);
    captchaWidget.destroy();
}

try {
    await captchaWidget.render({ link, invisible: true, hideFailureScreens: true });
    ready = true;
} catch (reason) {
    if (!disposed) {
        showCaptchaError(reason);
    }
}
```

Мұнда:

- Форманы жіберу өңдеушісі [captchaWidget.render()](#reference-sdk-web-render) шақырылғанға дейін қосылады. Капча дайын болмағанша немесе орнату қатемен аяқталса, форманы жіберу тоқтатылады.
- `showCaptchaFailure()`, `submitForm()` және `showCaptchaError()` — қосымшаңыздың функциялары.
- `form` — қосымшаның HTML-формасы.
- `link` — бэкендтен алынған капчаны іске қосу сілтемесі.
- `failureReasons` тізімінде сәтсіз тексерудің үш коды `CaptchaCheckFailureReason` санауының мәндері ретінде келтірілген.
- `ready`, `submitting` және `disposed` флагтары мен `disposeCaptcha()` функциясы бірінші мысалдағыдай жұмыс істейді.
- Тексеру сәтсіз аяқталғанда promise-объекті қабылданбайды, бірақ хабарламаны оқиғаға жазылу көрсетеді. Promise-объектінің қабылданбауын өңдемесеңіз, браузер `unhandledrejection` қатесі туралы хабарлайды. Орнату қателерін және [captchaWidget.execute()](#reference-sdk-web-execute) әдісінің қалған қателерін `showCaptchaError()` көрсетеді.
- `failureReasons` сүзгісі хабарлама екі рет көрсетілмеуі үшін қажет: сәтсіз тексерудің үш коды үшін оны оқиғаға жазылу көрсетеді, ал `catch` бұл кодтарды өткізіп жібереді.


Сәтсіз тексеруден кейін [captchaWidget.execute()](#reference-sdk-web-execute) әдісін сол жүктелуде қайта шақырғанда сол код қайтарылады, ал `captcha: check failed` оқиғасы қайта келеді. Бұл кезде жаңа тексеру сұрауы жіберілмейді. Пайдаланушыға тағы бір мүмкіндік беру үшін бэкендтен [GET /captchaNotRobot.createSession](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) әдісімен жаңа сілтеме алыңыз және мысалдағы `disposeCaptcha()` функциясын шақырыңыз. Содан кейін жаңа виджет жасап, оны сол формаға орнатыңыз, ол үшін мысалды жаңа сілтемемен қайталаңыз. Бетті қайта жүктеудің қажеті жоқ.

## Капчаны жасыру {params[number=1.7;position=prefix;anchor=reference-sdk-web-hide-popup]}

`captchaWidget.hidePopup()` әдісі тексеруді үзбестен капча виджетін жасырады. Қызмет жұмысын жалғастырады, виджетті қайта көрсету бірден орындалады. Әдіс жауапта ештеңе қайтармайды.

Әдісті шақыру мысалы:

```typescript
captchaWidget.hidePopup();
```

## Капчаны көрсету {params[number=1.8;position=prefix;anchor=reference-sdk-web-show-popup]}

`captchaWidget.showPopup()` әдісі капча виджетін экранға қайтарады. Бұл кезде тексерудің өтуі мен күйі ысырылмайды. Әдіс жауапта ештеңе қайтармайды.

VK Капча SDK бұл әдісті көрінбейтін тексеру көрінетін тапсырмаға айналғанда автоматты түрде шақырады.

Әдісті шақыру мысалы:

```typescript
captchaWidget.showPopup();
```

## Капчаны жабу {params[number=1.9;position=prefix;anchor=reference-sdk-web-close]}

`captchaWidget.close()` әдісі капча виджетін жабады. Әдіс жауапта ештеңе қайтармайды.

Әдісті шақыру мысалы:

```typescript
captchaWidget.close();
```

## Капчаны беттен алу {params[number=1.10;position=prefix;anchor=reference-sdk-web-destroy]}

`captchaWidget.destroy()` әдісі капчаны беттен алып, виджетті бастапқы күйге қайтарады: одан кейін сол бет жүктелуінде келесі капчаны [captchaWidget.render()](#reference-sdk-web-render) әдісімен орнатуға болады. Әдіс жауапта ештеңе қайтармайды.

Әдіс экрандары бетті қайта жүктелмей ауысатын бір беттік қосымшаларға (SPA, Single Page Application) қажет. Бұл жағдайда капча экранның өмірлік циклына байланады: экран пайда болғанда [captchaWidget.render()](#reference-sdk-web-render) әдісі шақырылады, ал экраннан кеткенде форманы жіберу өңдеушісі (қоссаңыз) алынып тасталады және `captchaWidget.destroy()` шақырылады. Егер [Көрінбейтін капчаның сәтсіз тексеруін өңдеу](#reference-sdk-web-hide-failure-screens) бөліміндегі мысалдарды қолдансаңыз, экраннан кеткенде `disposeCaptcha()` шақырғаныңыз жеткілікті. Әр экранда өз капча-сессиясы және өз сілтемесі болады. Орнату әлі жалғасып жатқанда немесе капча орнатылып қойғанда сол виджет данасында [captchaWidget.render()](#reference-sdk-web-render) әдісін шақырсаңыз, promise-объекті `already_initialized` қатесімен қабылданбайды.

Әр экранға өз `CaptchaWidget` данасы қажет. Бетте бір уақытта капчаның тек бір данасы жұмыс істеуі керек. Экрандар арасында ауысқанда алдымен ағымдағы данада `captchaWidget.destroy()` әдісін шақырыңыз, содан кейін жаңа дананы жасап, орнатыңыз.

Келесі капчаға бэкендтен [GET /captchaNotRobot.createSession](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) әдісімен жаңа сілтеме алуды ұсынамыз. Сілтемені келесі экранда [captchaWidget.render()](#reference-sdk-web-render) әдісін шақыратын сол кодта сұраңыз.

Promise-объектінің `destroyed` қатесімен қабылданбауын өңдеңіз. `captchaWidget.destroy()` әдісі [captchaWidget.render()](#reference-sdk-web-render) және [captchaWidget.execute()](#reference-sdk-web-execute) әдістерінің аяқталмаған promise-объектілерін `destroyed` қатесімен қабылданбайды етеді. React StrictMode режимінде әсер (эффект) әзірлеу режимінде екі рет орындалады, сондықтан [captchaWidget.render()](#reference-sdk-web-render) әдісінің алғашқы шақырылуы әрқашан қабылданбайды — консольде бұл өңделмеген promise-объект қабылданбауы ретінде көрінеді.

[captchaWidget.render()](#reference-sdk-web-render) әдісін шақырар алдында экранның әлі белсенді екенін тексеріңіз. Сілтеме сұратылып, бэкенд жауап берген аралықта пайдаланушы экраннан кетуі мүмкін. Одан кейін шақырылған `captchaWidget.destroy()` ештеңе жасамайды, себебі капча әлі орнатылмаған, ал оның артынша шақырылған [captchaWidget.render()](#reference-sdk-web-render) әдісі оны тастап кетілген экранға орнатады.

VK Капча SDK капчаның алынғаны туралы оқиға жібермейді.

Әдісті шақыру мысалы:

```typescript
let captchaWidget: CaptchaWidget | undefined;
let isScreenActive = false;

// Экран пайда болды. React-те — капча орналасқан компоненттің әсері
async function mountCaptcha() {
    isScreenActive = true;
    captchaWidget = new CaptchaWidget();
    captchaWidget.on(CaptchaPublicEvents.SUCCESS, onSuccess);
    const { link } = await api.post('/api/captcha/session', { client });
    // Пайдаланушы бэкенд жауап бергенше экраннан кетуі мүмкін еді
    if (!isScreenActive) {
        return;
    }
    // Жүктелер алдында экраннан кету promise-объектіні destroyed кодымен қабылданбайды етеді
    await captchaWidget.render({ link, lang: 'ru', invisible: true }).catch(handleRenderError);
}

// Экраннан кету. React-те — сол әсерді тазарту функциясы
function unmountCaptcha() {
    isScreenActive = false;
    captchaWidget?.destroy();
}
```

## Капчаны пайдаланушыға көрсету {params[number=1.11;position=prefix;anchor=reference-sdk-web-show]}

`captchaWidget.show()` әдісі капча виджетін веб-қосымшада пайдаланушыға көрсетеді және пайдаланушыны тексеру қажеттілігі туралы шешімді бэкенд қабылдайтын жағдайларда қолданылады. Капча виджеті қалқымалы терезеде (`iframe`) көрсетіледі.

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
<td class="tableblock halign-left valign-top"><p class="tableblock">`container` (міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`HTMLElement`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капчасы бар виджетті көрсету қажет HTML-элемент</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`view` (міндетті)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча түрі. Мүмкін мәндер:

- `popup` — қалқымалы терезе;
- `block` — блок</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`link` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча виджетін іске қосуға арналған сілтеме, [GET /captchaNotRobot.createSession](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) әдісінің жауабындағы `link` параметрінде алынған.

Ескірген `iframeSrc` параметрін ауыстырады. Екі параметрдің біреуі көрсетілуі керек.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`iframeSrc` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Ескірген параметр, үйлесімділік үшін қалдырылған. Жаңа параметр — `link`. Екі параметрдің біреуі көрсетілуі керек.

Қосымшаңыздың фронтендіндегі виджетті іске қосу сілтемесі, [GET /captchaNotRobot.createSession](../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) әдісінің жауабындағы `link` параметрінде алынған. Сессиялық токен мен метадеректерді қамтиды:

- `domain` — капча қолданылатын домен;
- `session_token` — сессиялық токен;
- `variant` — капчаның көрсетілу түрі (`block` немесе `popup`)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`captchaType` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча түрі. Мүмкін мәні — `type_1` (әдепкі)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`autofocus` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`boolean`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капчаның автофокус белгісі. Тек `view` аргументіндегі `block` мәні үшін қолданылады. Мүмкін мәндер:

- `true` — автофокус қосулы (әдепкі). Беттегі фокус капчасы бар веб-элементке ауыстырылады.
- `false` — автофокус өшірулі. Беттегі фокус капчасы бар веб-элемент пайда болғанға дейінгі орында қалады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`scheme` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капчасы бар виджеттің түс схемасы. Мүмкін мәндер:

- `light` — ашық;
- `dark` — қараңғы.

Әдепкі бойынша капча интеграцияланған беттің немесе қосымшаның түс схемасына сәйкес келеді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`lang` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`string`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Локализация тілі. Көрсетілмесе, мән серверде анықталады. Мүмкін мәндер:

- `ru` — орысша;
- `be` — беларусша;
- `de` — немісше;
- `en` — ағылшынша;
- `es` — испанша;
- `fr` — французша;
- `kk` — қазақша;
- `pl` — поляқша;
- `tr` — түрікше;
- `uk` — украинша;
- `uz` — өзбекше;
- `zh` — қытайша</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">`onClose` (міндетті емес)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">`() => void`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Капча жабылған туралы callback-хабарлама</p></td>
</tr>
</tbody>
</table>

Әдіс капчаны өту нәтижесі бар promise-объектіні қайтарады:

```console
promise resolve <КАПЧАНЫ ӨТУ ТОКЕНІ>
promise reject <ҚАТЕЛІК>
```

Мұнда:

- `<КАПЧАНЫ ӨТУ ТОКЕНІ>` — пайдаланушы капчадан өткен жағдайдағы сәтті өту токені;
- `<ҚАТЕЛІК>` — пайдаланушы капча терезесін жапса, `close` қатесі.
