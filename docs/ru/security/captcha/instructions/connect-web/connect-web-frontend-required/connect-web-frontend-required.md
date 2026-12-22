# Показ капчи по запросу фронтенда {params[number=1;position=prefix;anchor=captcha-connect-web-frontend-first]}

1. [Установите](../connect-web-install#captcha-connect-web-install) VK Капча SDK.

1. Добавьте во фронтенд импорт класса `CaptchaWidget` и объекта `CaptchaPublicEvents`:

   <tabs>
   <tablist>
   <tab>npm, yarn, pnpm</tab>
   <tab>JS-скрипт</tab>
   </tablist>
   <tabpanel>
   
   
   ```typescript
   import { CaptchaPublicEvents, CaptchaWidget } from "@vkid/captcha"; 
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   
   ```javascript
   await window.vkidCaptcha;
   const { CaptchaPublicEvents, CaptchaWidget } = window.CaptchaSDK;
   ```
   
   
   </tabpanel>
   </tabs>

1. Создайте экземпляр виджета капчи:

   ```typescript
   const captchaWidget = new CaptchaWidget();
   ```

1. Подпишитесь на события с помощью метода SDK [captchaWidget.on()](../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-events-on).

   <tabs>
   <tablist>
   <tab>Невидимая капча</tab>
   <tab>Встроенная капча</tab>
   <tab>Всплывающее окно</tab>
   </tablist>
   <tabpanel>
   
   

   Если сервис оценит пользователя как подозрительного, невидимая капча будет автоматически заменена на видимую. При этом VK Капча SDK отправит событие `captcha: challenge visible`, а после прохождения капчи — `captcha: challenge hidden`.

   Пример:

   ```typescript
   captchaWidget.on(CaptchaPublicEvents.SUCCESS, onSuccess);
   captchaWidget.on(CaptchaPublicEvents.CHALLENGE_VISIBLE, onChallengeVisible);
   captchaWidget.on(CaptchaPublicEvents.CHALLENGE_HIDDEN, onChallengeHidden);
   captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   Если капча встроена на страницу, пользователю нужно пройти ее до целевого действия, поэтому кнопка целевого действия должна быть заблокирована до получения события `captcha: success`.

   Пример:

   ```typescript
   captchaWidget.on(CaptchaPublicEvents.SUCCESS, () => setCanSubmit(true));
   captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   Пример:

   ```typescript
   captchaWidget.on(CaptchaPublicEvents.SUCCESS, onSuccess);
   captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);
   ```

   
   
   </tabpanel>
   </tabs>

1. Получите от [бэкенда](../../connect-backend#captcha-connect-backend) ссылку для запуска виджета капчи.

1. Монтируйте капчу на страницу. Воспользуйтесь методом SDK [captchaWidget.render()](../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-render).

   <tabs>
   <tablist>
   <tab>Невидимая капча</tab>
   <tab>Встроенная капча</tab>
   <tab>Всплывающее окно</tab>
   </tablist>
   <tabpanel>
   
   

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

      <warn>

      
      Если вы скрыли уведомление от VK Капча SDK, добавьте для пользователя собственное уведомление.
      

      </warn>

   1. (Опционально) Чтобы при неуспешной фоновой проверке показать пользователю собственное сообщение вместо стандартного всплывающего окна, добавьте в вызов [captchaWidget.render()](../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-render) параметр `hideFailureScreens` со значением `true`. Тогда при неуспешной проверке promise-объект метода [captchaWidget.execute()](../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-execute) отклонится с кодом причины, а VK Капча SDK отправит тот же код в событии `captcha: check failed`. Если сервис запросит видимое задание, оно откроется как обычно.

   
   
   </tabpanel>
   <tabpanel>
   
   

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

   
   
   </tabpanel>
   <tabpanel>
   
   

   Параметры `container` и `invisible` не указывайте.

   Пример:

   ```typescript
   await captchaWidget.render({
      link,
      lang: 'ru'
   });
   ```

   Капча будет смонтирована на страницу, но не видна пользователю до вызова целевого действия.

   
   
   </tabpanel>
   </tabs>

1. На целевом действии вызовите метод SDK [captchaWidget.execute()](../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-execute).

   Метод вернет promise-объект с результатом прохождения капчи: токен успешного прохождения капчи или ошибку. Дождитесь результата с помощью `await` в блоке `try`.

1. Обработайте результат прохождения капчи:

   - Если promise-объект содержит токен успешного прохождения капчи, отправьте его бэкенду для валидации.
   - Если promise-объект отклонен, `await` отдаст ошибку. Обработайте ее. Коды ошибок описаны в статье [Справочник SDK для веб-приложений](../../../concepts/reference-sdk/reference-sdk-web#captcha-concepts-reference-sdk-web).
   - (Опционально) [Обработайте неуспешную проверку невидимой капчи](../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-hide-failure-screens), если в методе `captchaWidget.render()` указали параметр `hideFailureScreens` со значением `true`.

1. (Опционально) Для одностраничного приложения (SPA, Single Page Application), где экраны сменяются без перезагрузки страницы, используйте метод SDK [captchaWidget.destroy()](../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-destroy), чтобы убрать предыдущую капчу со страницы.

Примеры кода на TypeScript:

<tabs>
<tablist>
<tab>Невидимая капча</tab>
<tab>Встроенная капча</tab>
<tab>Всплывающее окно</tab>
</tablist>
<tabpanel>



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

</tabpanel>
<tabpanel>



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

</tabpanel>
<tabpanel>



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

</tabpanel>
</tabs>

Здесь `showCaptchaError(reason)` — функция вашего приложения, которая показывает пользователю сообщение об ошибке проверки. Пока идет проверка капчи или отправка данных на бэкенд, `onSubmit` пропускает повторные вызовы.