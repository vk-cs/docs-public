# {heading(Фронтенд сұрауы бойынша капча көрсету)[id=captcha-connect-web-frontend-first]}

{include(/kz/_includes/_translated_by_ai_kz.md)}

1. {linkto(../connect-web-install#captcha-connect-web-install)[text=Орнатыңыз]} VK Капча SDK.

1. Фронтендке `CaptchaWidget` класын және `CaptchaPublicEvents` объектісін импорттау қосыңыз:

   {tabs}

   {tab(npm, yarn, pnpm)}
   ```typescript
   import { CaptchaPublicEvents, CaptchaWidget } from "@vkid/captcha";
   ```
   {/tab}

   {tab(JS-скрипт)}
   ```javascript
   await window.vkidCaptcha;
   const { CaptchaPublicEvents, CaptchaWidget } = window.CaptchaSDK;
   ```
   {/tab}

   {/tabs}

1. Капча виджетінің данасын жасаңыз:

   ```typescript
   const captchaWidget = new CaptchaWidget();
   ```

1. SDK әдісі {linkto(../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-events-on)[text=captchaWidget.on()]} көмегімен оқиғаларға жазылыңыз.

   {tabs}

   {tab(Көрінбейтін капча)}

   Сервис пайдаланушыны күдікті деп бағаласа, көрінбейтін капча автоматты түрде көрінетін капчамен ауыстырылады. Бұл ретте VK Капча SDK `captcha: challenge visible` оқиғасын, ал капчадан өткеннен кейін — `captcha: challenge hidden` оқиғасын жібереді.

   Мысал:

   ```typescript
   captchaWidget.on(CaptchaPublicEvents.SUCCESS, onSuccess);
   captchaWidget.on(CaptchaPublicEvents.CHALLENGE_VISIBLE, onChallengeVisible);
   captchaWidget.on(CaptchaPublicEvents.CHALLENGE_HIDDEN, onChallengeHidden);
   captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);
   ```

   {/tab}

   {tab(Кірістірілген капча)}

   Капча бетке кірістірілген болса, пайдаланушы оны мақсатты әрекетке дейін өтуі керек, сондықтан мақсатты әрекет түймесі `captcha: success` оқиғасын алғанға дейін блокталған болуы тиіс.

   Мысал:

   ```typescript
   captchaWidget.on(CaptchaPublicEvents.SUCCESS, () => setCanSubmit(true));
   captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);
   ```

   {/tab}

   {tab(Қалқымалы терезе)}

   Мысал:

   ```typescript
   captchaWidget.on(CaptchaPublicEvents.SUCCESS, onSuccess);
   captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);
   ```

   {/tab}

   {/tabs}

1. {linkto(../../connect-backend#captcha-connect-backend)[text=Бэкендтен]} капча виджітін іске қосу сілтемесін алыңыз.

1. Капчаны бетке монтаждаңыз. SDK әдісі {linkto(../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-render)[text=captchaWidget.render()]} қолданыңыз.

   {tabs}
   
   {tab(Көрінбейтін капча)}

   1. `invisible` параметрінде `true` мәнін көрсетіңіз.

      Мысал:
   
      ```typescript
      await captchaWidget.render({
         link,
         lang: 'ru',
         invisible: true,
         notice: { position: 'bottom-left', draggable: true },
      });
      ```

      Көрінбейтін капча үшін VK Капча SDK пайдаланушыға деректерді өңдеу туралы автоматты хабарлама көрсетеді.

      {note:warn}
      Егер VK Капча SDK хабарламасын жасырсаңыз, пайдаланушыға өз хабарламаңызды қосыңыз.
      {/note}

   1. (Қалауыңыз бойынша) Фондық тексеру сәтсіз аяқталғанда пайдаланушыға стандартты қалқымалы терезенің орнына өз хабарламаңызды көрсету үшін {linkto(../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-render)[text=captchaWidget.render()]} шақыруына `hideFailureScreens` параметрін `true` мәнімен қосыңыз. Сонда тексеру сәтсіз аяқталғанда {linkto(../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-execute)[text=captchaWidget.execute()]} әдісінің promise-объектісі себеп кодымен қабылданбайды, ал VK Капча SDK сол кодты `captcha: check failed` оқиғасында жібереді. Сервис көрінетін тапсырма сұраса, ол әдеттегідей ашылады.

   {/tab}

   {tab(Кірістірілген капча)}

   `container` параметрінде капча виджетін кірістіру қажет HTML-элементті немесе CSS-селекторды көрсетіңіз.

   Мысал:

   ```typescript
   await captchaWidget.render({
      link,
      lang: 'ru',
      container: '<КАПЧА_КІРІСТІРІЛЕТІН_ЭЛЕМЕНТ>'
   });
   ```

   Егер CSS-селектор элементтерді таппаса, кірістірілген капча орнына қалқымалы терезе көрсетіледі. Бұл қате саналмайды.

   {/tab}

   {tab(Қалқымалы терезе)}

   `container` және `invisible` параметрлерін көрсетпеңіз.

   Мысал:

   ```typescript
   await captchaWidget.render({
      link,
      lang: 'ru'
   });
   ```

   Капча бетке монтаждалады, бірақ мақсатты әрекет шақырылғанға дейін пайдаланушыға көрінбейді.

   {/tab}

   {/tabs}

1. Мақсатты әрекетте SDK әдісі {linkto(../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-execute)[text=captchaWidget.execute()]} шақырыңыз.

   Әдіс капчадан өту нәтижесі бар promise-объектіні қайтарады: капчаны сәтті өту токенін немесе қатені. Нәтижені `try` блогында `await` арқылы күтіңіз.

1. Капчадан өту нәтижесін өңдеңіз:

   - Егер promise-объектіде капчаны сәтті өту токені болса, оны валидациялау үшін бэкендке жіберіңіз.
   - Promise-объекті қабылданбаса, `await` қате қайтарады. Оны өңдеңіз. Қате кодтары {linkto(../../../concepts/reference-sdk/reference-sdk-web#captcha-concepts-reference-sdk-web)[text=%text]} мақаласында сипатталған.
   - (Қалауыңыз бойынша) {linkto(../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-hide-failure-screens)[text=Көрінбейтін капчаның сәтсіз тексеруін өңдеңіз]}, егер `captchaWidget.render()` әдісінде `hideFailureScreens` параметрін `true` мәнімен көрсетсеңіз.

1. (Қалауыңыз бойынша) Бет қайта жүктелмей экрандар ауысатын бір беттік қосымша (SPA, Single Page Application) үшін алдыңғы капчаны беттен алу үшін SDK әдісі {linkto(../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-destroy)[text=captchaWidget.destroy()]} қолданыңыз.

TypeScript тіліндегі код мысалдары:

{tabs}

{tab(Көрінбейтін капча)}

```typescript
import { CaptchaPublicEvents, CaptchaWidget } from '@vkid/captcha';

const captchaWidget = new CaptchaWidget();

// Жазылу монтажқа дейін қоямыз, ерте оқиғаларды жоғалтпау үшін
captchaWidget.on(CaptchaPublicEvents.SUCCESS, onSuccess);
captchaWidget.on(CaptchaPublicEvents.CHALLENGE_VISIBLE, onChallengeVisible);
captchaWidget.on(CaptchaPublicEvents.CHALLENGE_HIDDEN, onChallengeHidden);
captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);

// Капчаны бетке монтаждау
const { link } = await api.post('/api/captcha/session');
await captchaWidget.render({
   link,
   lang: 'ru',
   invisible: true,
   notice: { position: 'bottom-left', draggable: true },
});

// Мақсатты әрекет
let submitting = false;

async function onSubmit({ login, password }: Credentials) {
   if (submitting) {
      return;
   }
   submitting = true;
   try {
      let captchaToken: string;
      try {
         captchaToken = await captchaWidget.execute();
      } catch (reason) {
         showCaptchaError(reason);
         return;
      }
      await api.post('/api/login', { login, password, captchaToken });
   } finally {
      submitting = false;
   }
}
```

{/tab}

{tab(Кірістірілген капча)}

```typescript
import { CaptchaPublicEvents, CaptchaWidget } from '@vkid/captcha';

const captchaWidget = new CaptchaWidget();

// Жазылу монтажқа дейін қоямыз, ерте оқиғаларды жоғалтпау үшін
captchaWidget.on(CaptchaPublicEvents.SUCCESS, () => setCanSubmit(true));
captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);

// Бетте бір капча жұмыс істейді. Келесі монтаждан алдын captchaWidget.destroy() әдісін шақырыңыз.
const { link } = await api.post('/api/captcha/session');
await captchaWidget.render({
   link,
   lang: 'ru',
   container: '<КАПЧА_КІРІСТІРІЛЕТІН_ЭЛЕМЕНТ>'
});

// Мақсатты әрекет
let submitting = false;

async function onSubmit({ login, password }: Credentials) {
   if (submitting) {
      return;
   }
   submitting = true;
   try {
      let captchaToken: string;
      try {
         captchaToken = await captchaWidget.execute();
      } catch (reason) {
         showCaptchaError(reason);
         return;
      }
      await api.post('/api/login', { login, password, captchaToken });
   } finally {
      submitting = false;
   }
}
```

{/tab}

{tab(Қалқымалы терезе)}

```typescript
import { CaptchaPublicEvents, CaptchaWidget } from '@vkid/captcha';

const captchaWidget = new CaptchaWidget();

// Жазылу монтажқа дейін қоямыз, ерте оқиғаларды жоғалтпау үшін
captchaWidget.on(CaptchaPublicEvents.SUCCESS, onSuccess);
captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);

// Бетте бір капча жұмыс істейді. Келесі монтаждан алдын captchaWidget.destroy() әдісін шақырыңыз.
const { link } = await api.post('/api/captcha/session');
await captchaWidget.render({
   link,
   lang: 'ru'
});

// Мақсатты әрекет
let submitting = false;

async function onSubmit({ login, password }: Credentials) {
   if (submitting) {
      return;
   }
   submitting = true;
   try {
      let captchaToken: string;
      try {
         captchaToken = await captchaWidget.execute();
      } catch (reason) {
         showCaptchaError(reason);
         return;
      }
      await api.post('/api/login', { login, password, captchaToken });
   } finally {
      submitting = false;
   }
}
```

{/tab}

{/tabs}

Мұнда `showCaptchaError(reason)` — тексеру қатесі туралы хабарламаны пайдаланушыға көрсететін қосымшаңыздың функциясы. Капча тексеріліп жатқанда немесе деректер бэкендке жіберіліп жатқанда `onSubmit` қайта шақыруларды өткізіп жібереді.
