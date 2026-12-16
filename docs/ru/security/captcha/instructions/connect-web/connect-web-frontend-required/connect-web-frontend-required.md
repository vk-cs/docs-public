# {heading(Показ капчи по запросу фронтенда)[id=captcha-connect-web-frontend-first]}

1. {linkto(../connect-web-install#captcha-connect-web-install)[text=Установите]} VK Капча SDK.

1. Добавьте во фронтенд импорт класса `CaptchaWidget` и объекта `CaptchaPublicEvents`:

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

1. Создайте экземпляр виджета капчи:

   ```typescript
   const captchaWidget = new CaptchaWidget();
   ```

1. Подпишитесь на события с помощью метода SDK {linkto(../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-events-on)[text=captchaWidget.on()]}.

   {tabs}

   {tab(Невидимая капча)}

   Если сервис оценит пользователя как подозрительного, невидимая капча будет автоматически заменена на видимую. При этом VK Капча SDK отправит событие `captcha: challenge visible`, а после прохождения капчи — `captcha: challenge hidden`.

   Пример:

   ```typescript
   captchaWidget.on(CaptchaPublicEvents.SUCCESS, onSuccess);
   captchaWidget.on(CaptchaPublicEvents.CHALLENGE_VISIBLE, onChallengeVisible);
   captchaWidget.on(CaptchaPublicEvents.CHALLENGE_HIDDEN, onChallengeHidden);
   captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);
   ```

   {/tab}

   {tab(Встроенная капча)}

   Если капча встроена на страницу, пользователю нужно пройти ее до целевого действия, поэтому кнопка целевого действия должна быть заблокирована до получения события `captcha: success`.

   Пример:

   ```typescript
   captchaWidget.on(CaptchaPublicEvents.SUCCESS, () => setCanSubmit(true));
   captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);
   ```

   {/tab}

   {tab(Всплывающее окно)}

   Пример:

   ```typescript
   captchaWidget.on(CaptchaPublicEvents.SUCCESS, onSuccess);
   captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);
   ```

   {/tab}

   {/tabs}

1. Получите от {linkto(../../connect-backend#captcha-connect-backend)[text=бэкенда]} ссылку для запуска виджета капчи.

1. Монтируйте капчу на страницу. Воспользуйтесь методом SDK {linkto(../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-render)[text=captchaWidget.render()]}.

   {tabs}
   
   {tab(Невидимая капча)}

   1. В параметре `invisible` укажите значение `true`.

      Пример:
   
      ```typescript
      await captchaWidget.render({
         link,
         lang: 'ru',
         invisible: true,
         notice: { position: 'bottom-left', draggable: true },
      });
      ```

      Для невидимой капчи VK Капча SDK отобразит пользователю автоматическое уведомление об обработке данных.

      {note:warn}
      Если вы скрыли уведомление от VK Капча SDK, добавьте для пользователя собственное уведомление.
      {/note}

   1. (Опционально) Чтобы при неуспешной фоновой проверке показать пользователю собственное сообщение вместо стандартного всплывающего окна, добавьте в вызов {linkto(../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-render)[text=captchaWidget.render()]} параметр `hideFailureScreens` со значением `true`. Тогда при неуспешной проверке promise-объект метода {linkto(../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-execute)[text=captchaWidget.execute()]} отклонится с кодом причины, а VK Капча SDK отправит тот же код в событии `captcha: check failed`. Если сервис запросит видимое задание, оно откроется как обычно.

   {/tab}

   {tab(Встроенная капча)}

   В параметре `container` укажите HTML-элемент или CSS-селектор, в который нужно встроить виджет капчи.

   Пример:

   ```typescript
   await captchaWidget.render({
      link,
      lang: 'ru',
      container: '<ЭЛЕМЕНТ_ДЛЯ_ВСТРАИВАНИЯ_КАПЧИ>'
   });
   ```

   Если CSS-селектор не найдет элементов, вместо встроенной капчи отобразится всплывающее окно. Это не считается ошибкой.

   {/tab}

   {tab(Всплывающее окно)}

   Параметры `container` и `invisible` не указывайте.

   Пример:

   ```typescript
   await captchaWidget.render({
      link,
      lang: 'ru'
   });
   ```

   Капча будет смонтирована на страницу, но не видна пользователю до вызова целевого действия.

   {/tab}

   {/tabs}

1. На целевом действии вызовите метод SDK {linkto(../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-execute)[text=captchaWidget.execute()]}.

   Метод вернет promise-объект с результатом прохождения капчи: токен успешного прохождения капчи или ошибку. Дождитесь результата с помощью `await` в блоке `try`.

1. Обработайте результат прохождения капчи:

   - Если promise-объект содержит токен успешного прохождения капчи, отправьте его бэкенду для валидации.
   - Если promise-объект отклонен, `await` отдаст ошибку. Обработайте ее. Коды ошибок описаны в статье {linkto(../../../concepts/reference-sdk/reference-sdk-web#captcha-concepts-reference-sdk-web)[text=%text]}.
   - (Опционально) {linkto(../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-hide-failure-screens)[text=Обработайте неуспешную проверку невидимой капчи]}, если в методе `captchaWidget.render()` указали параметр `hideFailureScreens` со значением `true`.

1. (Опционально) Для одностраничного приложения (SPA, Single Page Application), где экраны сменяются без перезагрузки страницы, используйте метод SDK {linkto(../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-destroy)[text=captchaWidget.destroy()]}, чтобы убрать предыдущую капчу со страницы.

Примеры кода на TypeScript:

{tabs}

{tab(Невидимая капча)}

```typescript
import { CaptchaPublicEvents, CaptchaWidget } from '@vkid/captcha';

const captchaWidget = new CaptchaWidget();

// Подписки ставим до монтажа, чтобы не потерять ранние события
captchaWidget.on(CaptchaPublicEvents.SUCCESS, onSuccess);
captchaWidget.on(CaptchaPublicEvents.CHALLENGE_VISIBLE, onChallengeVisible);
captchaWidget.on(CaptchaPublicEvents.CHALLENGE_HIDDEN, onChallengeHidden);
captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);

// Монтаж капчи на страницу
const { link } = await api.post('/api/captcha/session');
await captchaWidget.render({
   link,
   lang: 'ru',
   invisible: true,
   notice: { position: 'bottom-left', draggable: true },
});

// Целевое действие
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

{tab(Встроенная капча)}

```typescript
import { CaptchaPublicEvents, CaptchaWidget } from '@vkid/captcha';

const captchaWidget = new CaptchaWidget();

// Подписки ставим до монтажа, чтобы не потерять ранние события
captchaWidget.on(CaptchaPublicEvents.SUCCESS, () => setCanSubmit(true));
captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);

// На странице работает одна капча. Перед следующим монтажом вызовите captchaWidget.destroy().
const { link } = await api.post('/api/captcha/session');
await captchaWidget.render({
   link,
   lang: 'ru',
   container: '<ЭЛЕМЕНТ_ДЛЯ_ВСТРАИВАНИЯ_КАПЧИ>'
});

// Целевое действие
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

{tab(Всплывающее окно)}

```typescript
import { CaptchaPublicEvents, CaptchaWidget } from '@vkid/captcha';

const captchaWidget = new CaptchaWidget();

// Подписки ставим до монтажа, чтобы не потерять ранние события
captchaWidget.on(CaptchaPublicEvents.SUCCESS, onSuccess);
captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);

// На странице работает одна капча. Перед следующим монтажом вызовите captchaWidget.destroy().
const { link } = await api.post('/api/captcha/session');
await captchaWidget.render({
   link,
   lang: 'ru'
});

// Целевое действие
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

Здесь `showCaptchaError(reason)` — функция вашего приложения, которая показывает пользователю сообщение об ошибке проверки. Пока идет проверка капчи или отправка данных на бэкенд, `onSubmit` пропускает повторные вызовы.