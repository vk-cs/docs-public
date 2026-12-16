# {heading(Веб-қосымшаларға арналған SDK анықтамалығы)[id=captcha-concepts-reference-sdk-web]}

{include(/kz/_includes/_translated_by_ai_kz.md)}

## {heading(Жүйелік талаптар)[id=reference-sdk-web-requirements]}

{include(../../../../../_includes/_captcha-requirements.md)[tags=captcha-req-browser]}

## {heading(Капчаны орнату)[id=reference-sdk-web-render]}

`captchaWidget.render()` әдісі капчаны бетке орнатады және капча қызметін іске қосады. Орнату әлі жалғасып жатқанда немесе капча орнатылып қойғанда әдісті қайта шақыру `already_initialized` қатесімен қабылданбайды. Келесі орнатудан алдын {linkto(#reference-sdk-web-destroy)[text=captchaWidget.destroy()]} әдісін шақырыңыз.

Әдісті шақыру мысалы:

```typescript
await captchaWidget.render({
   link: captchaLink,
   lang: 'ru',
   invisible: true,
});
```

Әдіс параметрлері:

[cols="3,2,5", options="header", width=100%]
|===
|Параметр
|Түрі
|Сипаттамасы

|`link` (міндетті)
|`string`
|Капча виджетін іске қосуға арналған сілтеме, {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]} әдісінің жауабындағы `link` параметрінде алынған. Сессиялық токен мен метадеректерді қамтиды:

- `domain` — капча қолданылатын домен;
- `session_token` — сессиялық токен;
- `variant` — капчаның көрсетілу түрі (`block` немесе `popup`)

|`invisible` (міндетті емес)
|`boolean`
|{linkto(../../about#captcha-about-types)[text=көрінбейтін капча]} белгісі. Мүмкін мәндер:

- `true` — көрінбейтін капча, тексеру фондық режимде жүреді және {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} әдісімен іске қосылады;
- `false` — көрінетін капча

|`hideFailureScreens` (міндетті емес)
|`boolean`
|Көрінбейтін капчаның тексеруі сәтсіз аяқталғанда қате туралы хабарламасы бар стандартты қалқымалы терезені жасыру белгісі. Параметр тек `invisible: true`мен бірге жұмыс істейді. Мүмкін мәндер:

- `true` — тексеру сәтсіз аяқталғанда терезе көрсетілмейді, ал себеп коды {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} әдісінің promise-объектісінің қабылданбауында және `captcha: check failed` оқиғасының `reason` өрісінде келеді;
- `false` — тексеру сәтсіз аяқталғанда пайдаланушыға қате туралы хабарламасы бар стандартты қалқымалы терезе көрсетіледі (әдепкі мән).

Параметр VK Капча SDK-да 2.1.0 нұсқасынан бастап қолжетімді. Толығырақ — {linkto(#reference-sdk-web-hide-failure-screens)[text=%text]} бөлімінде

|`container` (міндетті емес)
|`HTMLElement` \| `string`
|Капча ендірілетін HTML-элемент немесе CSS-селектор. Көрсетілмесе, капча {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} әдісі арқылы беттің үстінде қалқымалы терезеде көрсетіледі.

Егер CSS-селектор элементтерді таппаса, ендірілген капчаның орнына қалқымалы терезе көрсетіледі. Бұл қате емес

|`lang` (міндетті емес)
|`string`
|Капча тапсырмасының және деректерді өңдеу туралы хабарламаның локализация тілі. Көрсетілмесе, браузер тілі қолданылады. Егер браузер тілі қызметке белгісіз болса, тапсырма тілі серверде анықталады, ал хабарлама орыс тілінде көрсетіледі. Мүмкін мәндер:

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
- `zh` — қытайша

|`scheme` (міндетті емес)
|`string`
|Капча виджетінің түс схемасы. Мүмкін мәндер:

- `light` — ашық;
- `dark` — қараңғы.

Әдепкі бойынша капча интеграцияланған беттің немесе қосымшаның түс схемасына сәйкес келеді

|`notice` (міндетті емес)
|`object`
|Деректерді өңдеу туралы хабарлама параметрлері. Хабарлама тек `invisible: true` кезінде көрсетіледі. Хабарламадағы мәтінді мен сілтемені өзгертуге болмайды, себебі бұл заңды хабарлама

|`notice`.`position` (міндетті емес)
|`string`
|Хабарлама көрсетілетін беттің бұрышы. Мүмкін мәндер:

- `bottom-right` — төменгі оң жақ (әдепкі);
- `bottom-left` — төменгі сол жақ;
- `top-right` — жоғарғы оң жақ;
- `top-left` — жоғарғы сол жақ

|`notice`.`hidden` (міндетті емес)
|`boolean`
|Хабарламаны жасыру белгісі. Мүмкін мәндер:

- `true` — хабарлама жасырылған;
- `false` — хабарлама көрсетіледі (әдепкі).
Егер деректерді өңдеу туралы хабарлама жасырылған болса, өз хабарламаңызды қосыңыз

|`notice`.`draggable` (міндетті емес)
|`boolean`
|Хабарламаны экран жиегі бойымен жылжыту белгісі. Таңдалған орын осы доменде сақталады. Мүмкін мәндер:

- `true` — жылжытуға рұқсат етілген;
- `false` — жылжытуға тыйым салынған (әдепкі)

|`slowLoadAfter` (міндетті емес)
|`number`
|Капча виджеті әлі жүктелмеген оқиға жіберілетін уақыт, миллисекундпен. Әдепкі мәні — `10000`. Осы уақыт өткеннен кейін VK Капча SDK `captcha: load slow` оқиғасын жібереді. Оқиғаны жіберу капчаның жүктелуін тоқтатпайды
|===

Әдіс капча дайындығы бар promise-объектіні қайтарады:

```console
promise resolve
promise reject <ҚАТЕЛІК>
```

Қате кодтары:

[cols="3,7", options="header", width=100%]
|===
|Код
|Себебі

|`invalid_link`
|Капча виджетін іске қосу сілтемесінің қатесі

|`mount_failed`
|Капчаны бетке орнату мүмкін болмады

|`already_initialized`
|Осы виджет данасында капчаны орнату әлі жалғасып жатыр немесе капча орнатылып қойған. Әдісті қайта шақырар алдын {linkto(#reference-sdk-web-close)[text=captchaWidget.close()]} әдісінен кейін {linkto(#reference-sdk-web-destroy)[text=captchaWidget.destroy()]} әдісін шақырыңыз

|`failed`
|Капча қызметі қате туралы хабарлады

|`close`
|Пайдаланушы капчаны жапқан

|`destroyed`
|Капча {linkto(#reference-sdk-web-destroy)[text=captchaWidget.destroy()]} әдісімен беттен алынған
|===

## {heading(Пайдаланушыны тексеруді іске қосу)[id=reference-sdk-web-execute]}

`captchaWidget.execute()` әдісі:

- пайдаланушыны тексеруді іске қосады;
- егер {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} әдісінде көрсетілген болса, капчасы бар қалқымалы терезені көрсетеді;
- бэкендке беру үшін капчаны сәтті өткен токенін қайтарады.

Әдетте ол пайдаланушының мақсатты әрекетіне, мысалы, форманы жіберуге жауап ретінде іске қосылады, сонымен қатар оны капчаны бастаған бэкендтің жауабы бойынша да шақыруға болады.

Сәтті тексеруден кейін әдісті қайта шақыру `already_checked` қатесімен қабылданбайды. Сол жүктелуде келесі тексеруді бастау үшін:

- {linkto(#reference-sdk-web-destroy)[text=captchaWidget.destroy()]} әдісін шақырыңыз;
- капчаны {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} әдісімен қайтадан орнатыңыз, ол үшін {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]} әдісінің жауабындағы жаңа сілтемені қолданыңыз.

Терезесі жасырылған көрінбейтін капчаның сәтсіз тексеруін өңдеу тәртібі {linkto(#reference-sdk-web-hide-failure-screens)[text=%text]} бөлімінде сипатталған.

Әдісті шақыру мысалы:

```typescript
const successToken = await captchaWidget.execute();
```

`captchaWidget.execute()` әдісінің параметрлері:

[cols="3,2,5", options="header", width=100%]
|===
|Параметр
|Түрі
|Сипаттамасы

|`timeout` (міндетті емес)
|`number`
|Капча қызметінің жауабын күту уақыты, миллисекундпен. Әдепкі мәні — `10000`.

Есептеу әдіс шақырылған сәттен басталады. Егер капча әлі жүктеліп жатса, жүктелуді күту тайм-аутқа кіреді.

Тайм-аут аяқталғаннан кейін promise-объект `timeout` қатесімен қабылданбайды, бірақ капча бетте қалады: `captchaWidget.execute()` әдісінің келесі шақыруы капча жүктелген бойда капча қызметіне жіберіледі.

Егер капча көрінетін тапсырмаға айналса, тайм-аут алынады, пайдаланушы тапсырманы уақыт шектеусіз шешеді
|===

Әдіс тексеру нәтижесі бар promise-объектіні қайтарады:

```console
promise resolve <КАПЧАНЫ ӨТУ ТОКЕНІ>
promise reject <ҚАТЕЛІК>
```

Мұнда:

- `<КАПЧАНЫ ӨТУ ТОКЕНІ>` — пайдаланушы капчадан өткен жағдайдағы сәтті өту токені;
- `<ҚАТЕЛІК>` — қате коды.

Қате кодтары:

[cols="3,7", options="header", width=100%]
|===
|Код
|Себебі

|`not_initialized`
|{linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} әдісі шақырылмаған немесе қатемен аяқталған

|`not_passed`
|Пайдаланушы капчамен өзара әрекеттеспеген

|`timeout`
|Тексеруге жауап белгіленген уақытта келмеген

|`token_expired`
|Токеннің қолданылу мерзімі аяқталған

|`failed`
|Тексеру сәтсіз өткен немесе капча виджетінің қатесі

|`limit_reached`
|Көрінбейтін капчаның фондық тексеруі сәтсіз аяқталды: әрекеттер санының шегіне жетілді.

Код {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} әдісінде `hideFailureScreens` параметрі қосулы болғанда ғана қайтарылады. Толығырақ — {linkto(#reference-sdk-web-hide-failure-screens)[text=%text]} бөлімінде

|`server_error`
|Көрінбейтін капчаның фондық тексеруі сәтсіз аяқталды: капча қызметі тексеруді орындау кезінде қате қайтарды.

Код {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} әдісінде `hideFailureScreens` параметрі қосулы болғанда ғана қайтарылады. Толығырақ — {linkto(#reference-sdk-web-hide-failure-screens)[text=%text]} бөлімінде

|`blocked`
|Көрінбейтін капчаның фондық тексеруі сәтсіз аяқталды: сервис пайдаланушыны адам деп танымады және көрінетін тапсырманы ұсынбады.

Код {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} әдісінде `hideFailureScreens` параметрі қосулы болғанда ғана қайтарылады. Толығырақ — {linkto(#reference-sdk-web-hide-failure-screens)[text=%text]} бөлімінде

|`already_checked`
|Тексеру бұрыннан өтілген

|`close`
|Пайдаланушы капчаны жапқан

|`destroyed`
|Капча {linkto(#reference-sdk-web-destroy)[text=captchaWidget.destroy()]} әдісімен беттен алынған
|===

## {heading(Оқиғаларға жазылу)[id=reference-sdk-web-events-on]}

Оқиғаларға жазылу үшін `captchaWidget.on()` әдісі қолданылады. Оқиға атаулары `CaptchaPublicEvents` объектісінің қасиеттері ретінде қолжетімді.

Әдісті шақыру мысалы:

```typescript
import { CaptchaPublicEvents } from '@vkid/captcha';

captchaWidget.on(CaptchaPublicEvents.SUCCESS, () => setCanSubmit(true));
```

Жазылға болатын оқиғалар:

[cols="3,2,5", options="header", width=100%]
|===
|Оқиға
|Деректер
|Қашан жіберіледі

|`captcha: success`
|`{ token }`
|Тексеру өтілді. Ендірілген құсбелгіде — жалауша басылған сәтте

|`captcha: challenge visible`
|![](../../../../../assets/no.svg "inline")
|Көрінбейтін тексеру көрінетін тапсырмаға айналды

|`captcha: challenge hidden`
|![](../../../../../assets/no.svg "inline")
|Көрінетін тапсырма жиналды

|`captcha: check failed`
|`{ reason }`
|Көрінбейтін капчаның фондық тексеруі сәтсіз аяқталды, ал қате туралы хабарламасы бар стандартты қалқымалы терезе көрсетілмейді. Оқиға {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} әдісінде `hideFailureScreens` параметрі қосулы болғанда ғана жіберіледі. `reason` өрісінде {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} әдісінің promise-объектісі қабылданбаған сол код келеді

|`captcha: token expired`
|![](../../../../../assets/no.svg "inline")
|Токеннің қолданылу мерзімі аяқталды, оны бэкендке жіберу енді мағынасыз

|`captcha: load slow`
|`{ slowLoadAfter }`
|Капча виджетінің жүктелуі {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} әдісінде көрсетілген `slowLoadAfter` шегінен ұзаққа созылып жатыр. Бұл қате емес, капча жүктелуін жалғастырады
|===

{note:warn}
Оқиғаларға {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} әдісін шақырар алдында жазылыңыз, әйтпесе ерте оқиғалар жоғалады.
{/note}

Ескірген {linkto(#reference-sdk-web-show)[text=captchaWidget.show()]} әдісін қолданғанда оқиғалар жіберілмейді. Нәтиже тек әдістің promise-объектісі арқылы келеді.

## {heading(Оқиғалардан жазылудан бас тарту)[id=reference-sdk-web-events-off]}

Оқиғаларға жазылудан бас тарту үшін `captchaWidget.off()` әдісін қолданыңыз.

Әдісті шақыру мысалы:

```typescript
import { CaptchaPublicEvents } from '@vkid/captcha';

captchaWidget.off(CaptchaPublicEvents.SUCCESS, onSuccess);
```

{note:warn}
{linkto(#reference-sdk-web-events-on)[text=captchaWidget.on()]} әдісінде берген сол өңдеу функциясын беріңіз. Онсыз жазылудан бас тарту орындалмайды.
{/note}

## {heading(Көрінбейтін капчаның сәтсіз тексеруін өңдеу)[id=reference-sdk-web-hide-failure-screens]}

Әдепкі бойынша көрінбейтін капчаның фондық тексеруі сәтсіз аяқталғанда пайдаланушыға қате туралы хабарламасы бар стандартты қалқымалы терезе көрсетіледі. Оның орнына өз хабарламаңызды көрсету немесе өңдеудің өз сценарийін қолдану үшін `hideFailureScreens` параметрін {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} әдісінде `invisible: true`мен бірге қосыңыз.

Параметр қосулы кезде стандартты қалқымалы терезе төмендегі кестеде келтірілген үш жағдайда жасырылады. Сервис көрінетін тапсырма сұраса, терезе жасырылмайды. Терезе жасырылғанда {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} әдісінің promise-объектісі жол кодымен қабылданбайды, ал VK Капча SDK `captcha: check failed` оқиғасын `reason` өрісінде сол кодпен жібереді.

Қате кодтары:

[cols="3,7", options="header", width=100%]
|===
|Код
|Себебі

|`limit_reached`
|Әрекеттер санының шегіне жетілді

|`server_error`
|Капча қызметі тексеруді орындау кезінде қате қайтарды

|`blocked`
|Сервис пайдаланушыны адам деп танымады және көрінетін тапсырманы ұсынбады
|===

TypeScript-те жол кодтарының орнына `CaptchaCheckFailureReason` санауын (enum), ал оқиға атауының орнына `CaptchaPublicEvents.CHECK_FAILED` тұрақтысын қолдануға болады.

Тексеру өтілсе, {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} әдісі токен қайтарады. Сервис көрінетін тапсырма сұраса, VK Капча SDK оны ашады және дерексіз `captcha: challenge visible` оқиғасын жібереді, ал promise-объекті тапсырма нәтижесін күтуді жалғастырады. Параметр өшірулі кезде және көрінетін режимдерде бұрынғы әрекет қолданылады.

Сәтсіз тексеруді екі тәсілмен өңдеуге болады: {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} әдісінің promise-объектісі қабылданбауы арқылы немесе `captcha: check failed` оқиғасы арқылы.

Екі тәсілде де VK Капча SDK `Object.values` әдісін шақырады. Бұл әдіс жоқ браузерлерде, мысалы Google Chrome 52 және 53 нұсқаларында, VK Капча SDK жүктелгенше {linkto(../../../instructions/connect-web/connect-web-install#captcha-connect-web-install)[text=полифилл қосыңыз]}.

{linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} әдісінің promise-объектісі қабылданбауы арқылы өңдеу мысалы:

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

- Форманы жіберу өңдеушісі {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} шақырылғанға дейін қосылады. Капча дайын болмағанша немесе орнату қатемен аяқталса, форманы жіберу тоқтатылады.
- `showCaptchaFailure()` және `submitForm()` — қосымшаңыздың функциялары. `showCaptchaFailure()` орнату мен тексеру қателерін көрсетеді.
- `form` — қосымшаның HTML-формасы.
- `link` — бэкендтен алынған капчаны іске қосу сілтемесі.
- `submitForm()` форманы жібергеннен және мүмкін қателерді өңдегеннен кейін аяқталатын promise-объектісін қайтарады.
- `ready` флагы капча орнатылғанға дейін форманың жіберілмеуін қамтамасыз етеді.
- `submitting` флагы тексеру немесе форманы жіберу кезінде форманың қайта жіберілмеуін қамтамасыз етеді.
- `disposeCaptcha()` функциясы жіберу өңдеушісін алып тастайды және виджетті жояды. `disposed` флагы нәтиже оны шақырғаннан кейін келгенде қате көрсетілмеуін немесе токен жіберілмеуін қамтамасыз етеді.
- `catch` өңдеушісіне {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} әдісінің барлық қабылданбаулары түседі: сәтсіз тексерудің үш коды және қалған қате кодтары, мысалы `timeout`.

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

- Форманы жіберу өңдеушісі {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} шақырылғанға дейін қосылады. Капча дайын болмағанша немесе орнату қатемен аяқталса, форманы жіберу тоқтатылады.
- `showCaptchaFailure()`, `submitForm()` және `showCaptchaError()` — қосымшаңыздың функциялары.
- `form` — қосымшаның HTML-формасы.
- `link` — бэкендтен алынған капчаны іске қосу сілтемесі.
- `failureReasons` тізімінде сәтсіз тексерудің үш коды `CaptchaCheckFailureReason` санауының мәндері ретінде келтірілген.
- `ready`, `submitting` және `disposed` флагтары мен `disposeCaptcha()` функциясы бірінші мысалдағыдай жұмыс істейді.
- Тексеру сәтсіз аяқталғанда promise-объекті қабылданбайды, бірақ хабарламаны оқиғаға жазылу көрсетеді. Promise-объектінің қабылданбауын өңдемесеңіз, браузер `unhandledrejection` қатесі туралы хабарлайды. Орнату қателерін және {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} әдісінің қалған қателерін `showCaptchaError()` көрсетеді.
- `failureReasons` сүзгісі хабарлама екі рет көрсетілмеуі үшін қажет: сәтсіз тексерудің үш коды үшін оны оқиғаға жазылу көрсетеді, ал `catch` бұл кодтарды өткізіп жібереді.


Сәтсіз тексеруден кейін {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} әдісін сол жүктелуде қайта шақырғанда сол код қайтарылады, ал `captcha: check failed` оқиғасы қайта келеді. Бұл кезде жаңа тексеру сұрауы жіберілмейді. Пайдаланушыға тағы бір мүмкіндік беру үшін бэкендтен {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]} әдісімен жаңа сілтеме алыңыз және мысалдағы `disposeCaptcha()` функциясын шақырыңыз. Содан кейін жаңа виджет жасап, оны сол формаға орнатыңыз, ол үшін мысалды жаңа сілтемемен қайталаңыз. Бетті қайта жүктеудің қажеті жоқ.

## {heading(Капчаны жасыру)[id=reference-sdk-web-hide-popup]}

`captchaWidget.hidePopup()` әдісі тексеруді үзбестен капча виджетін жасырады. Қызмет жұмысын жалғастырады, виджетті қайта көрсету бірден орындалады. Әдіс жауапта ештеңе қайтармайды.

Әдісті шақыру мысалы:

```typescript
captchaWidget.hidePopup();
```

## {heading(Капчаны көрсету)[id=reference-sdk-web-show-popup]}

`captchaWidget.showPopup()` әдісі капча виджетін экранға қайтарады. Бұл кезде тексерудің өтуі мен күйі ысырылмайды. Әдіс жауапта ештеңе қайтармайды.

VK Капча SDK бұл әдісті көрінбейтін тексеру көрінетін тапсырмаға айналғанда автоматты түрде шақырады.

Әдісті шақыру мысалы:

```typescript
captchaWidget.showPopup();
```

## {heading(Капчаны жабу)[id=reference-sdk-web-close]}

`captchaWidget.close()` әдісі капча виджетін жабады. Әдіс жауапта ештеңе қайтармайды.

Әдісті шақыру мысалы:

```typescript
captchaWidget.close();
```

## {heading(Капчаны беттен алу)[id=reference-sdk-web-destroy]}

`captchaWidget.destroy()` әдісі капчаны беттен алып, виджетті бастапқы күйге қайтарады: одан кейін сол бет жүктелуінде келесі капчаны {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} әдісімен орнатуға болады. Әдіс жауапта ештеңе қайтармайды.

Әдіс экрандары бетті қайта жүктелмей ауысатын бір беттік қосымшаларға (SPA, Single Page Application) қажет. Бұл жағдайда капча экранның өмірлік циклына байланады: экран пайда болғанда {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} әдісі шақырылады, ал экраннан кеткенде форманы жіберу өңдеушісі (қоссаңыз) алынып тасталады және `captchaWidget.destroy()` шақырылады. Егер {linkto(#reference-sdk-web-hide-failure-screens)[text=%text]} бөліміндегі мысалдарды қолдансаңыз, экраннан кеткенде `disposeCaptcha()` шақырғаныңыз жеткілікті. Әр экранда өз капча-сессиясы және өз сілтемесі болады. Орнату әлі жалғасып жатқанда немесе капча орнатылып қойғанда сол виджет данасында {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} әдісін шақырсаңыз, promise-объекті `already_initialized` қатесімен қабылданбайды.

Әр экранға өз `CaptchaWidget` данасы қажет. Бетте бір уақытта капчаның тек бір данасы жұмыс істеуі керек. Экрандар арасында ауысқанда алдымен ағымдағы данада `captchaWidget.destroy()` әдісін шақырыңыз, содан кейін жаңа дананы жасап, орнатыңыз.

Келесі капчаға бэкендтен {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]} әдісімен жаңа сілтеме алуды ұсынамыз. Сілтемені келесі экранда {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} әдісін шақыратын сол кодта сұраңыз.

Promise-объектінің `destroyed` қатесімен қабылданбауын өңдеңіз. `captchaWidget.destroy()` әдісі {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} және {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} әдістерінің аяқталмаған promise-объектілерін `destroyed` қатесімен қабылданбайды етеді. React StrictMode режимінде әсер (эффект) әзірлеу режимінде екі рет орындалады, сондықтан {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} әдісінің алғашқы шақырылуы әрқашан қабылданбайды — консольде бұл өңделмеген promise-объект қабылданбауы ретінде көрінеді.

{linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} әдісін шақырар алдында экранның әлі белсенді екенін тексеріңіз. Сілтеме сұратылып, бэкенд жауап берген аралықта пайдаланушы экраннан кетуі мүмкін. Одан кейін шақырылған `captchaWidget.destroy()` ештеңе жасамайды, себебі капча әлі орнатылмаған, ал оның артынша шақырылған {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} әдісі оны тастап кетілген экранға орнатады.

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

## {heading(Капчаны пайдаланушыға көрсету)[id=reference-sdk-web-show]}

`captchaWidget.show()` әдісі капча виджетін веб-қосымшада пайдаланушыға көрсетеді және пайдаланушыны тексеру қажеттілігі туралы шешімді бэкенд қабылдайтын жағдайларда қолданылады. Капча виджеті қалқымалы терезеде (`iframe`) көрсетіледі.

Әдіс параметрлері:

[cols="3,2,5", options="header", width=100%]
|===
|Параметр
|Түрі
|Сипаттамасы

|`container` (міндетті)
|`HTMLElement`
|Капчасы бар виджетті көрсету қажет HTML-элемент

|`view` (міндетті)
|`string`
|Капча түрі. Мүмкін мәндер:

- `popup` — қалқымалы терезе;
- `block` — блок

|`link` (міндетті емес)
|`string`
|Капча виджетін іске қосуға арналған сілтеме, {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]} әдісінің жауабындағы `link` параметрінде алынған.

Ескірген `iframeSrc` параметрін ауыстырады. Екі параметрдің біреуі көрсетілуі керек.

|`iframeSrc` (міндетті емес)
|`string`
|Ескірген параметр, үйлесімділік үшін қалдырылған. Жаңа параметр — `link`. Екі параметрдің біреуі көрсетілуі керек.

Қосымшаңыздың фронтендіндегі виджетті іске қосу сілтемесі, {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]} әдісінің жауабындағы `link` параметрінде алынған. Сессиялық токен мен метадеректерді қамтиды:

- `domain` — капча қолданылатын домен;
- `session_token` — сессиялық токен;
- `variant` — капчаның көрсетілу түрі (`block` немесе `popup`)

|`captchaType` (міндетті емес)
|`string`
|Капча түрі. Мүмкін мәні — `type_1` (әдепкі)

|`autofocus` (міндетті емес)
|`boolean`
|Капчаның автофокус белгісі. Тек `view` аргументіндегі `block` мәні үшін қолданылады. Мүмкін мәндер:

- `true` — автофокус қосулы (әдепкі). Беттегі фокус капчасы бар веб-элементке ауыстырылады.
- `false` — автофокус өшірулі. Беттегі фокус капчасы бар веб-элемент пайда болғанға дейінгі орында қалады

|`scheme` (міндетті емес)
|`string`
|Капчасы бар виджеттің түс схемасы. Мүмкін мәндер:

- `light` — ашық;
- `dark` — қараңғы.

Әдепкі бойынша капча интеграцияланған беттің немесе қосымшаның түс схемасына сәйкес келеді

|`lang` (міндетті емес)
|`string`
|Локализация тілі. Көрсетілмесе, мән серверде анықталады. Мүмкін мәндер:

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
- `zh` — қытайша

|`onClose` (міндетті емес)
|`() => void`
|Капча жабылған туралы callback-хабарлама
|===

Әдіс капчаны өту нәтижесі бар promise-объектіні қайтарады:

```console
promise resolve <КАПЧАНЫ ӨТУ ТОКЕНІ>
promise reject <ҚАТЕЛІК>
```

Мұнда:

- `<КАПЧАНЫ ӨТУ ТОКЕНІ>` — пайдаланушы капчадан өткен жағдайдағы сәтті өту токені;
- `<ҚАТЕЛІК>` — пайдаланушы капча терезесін жапса, `close` қатесі.
