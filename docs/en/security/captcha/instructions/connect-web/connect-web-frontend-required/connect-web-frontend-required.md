# Showing the captcha upon frontend request {params[number=1;position=prefix;anchor=captcha-connect-web-frontend-first]}



<info>


This article was translated with the help of artificial intelligence.

</info>

1. [Install](../connect-web-install#captcha-connect-web-install) VK Капча SDK.

1. Add the import of the `CaptchaWidget` class and the `CaptchaPublicEvents` object to the frontend:

   <tabs>
   <tablist>
   <tab>npm, yarn, pnpm</tab>
   <tab>JS script</tab>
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

1. Create an instance of the captcha widget:

   ```typescript
   const captchaWidget = new CaptchaWidget();
   ```

1. Subscribe to events using the SDK method [captchaWidget.on()](../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-events-on).

   <tabs>
   <tablist>
   <tab>Invisible captcha</tab>
   <tab>Embedded captcha</tab>
   <tab>Popup window</tab>
   </tablist>
   <tabpanel>
   
   

   If the service considers the user suspicious, the invisible captcha will be automatically replaced with a visible one. In this case, VK Капча SDK will send the `captcha: challenge visible` event, and after the captcha is completed — the `captcha: challenge hidden` event.

   Example:

   ```typescript
   captchaWidget.on(CaptchaPublicEvents.SUCCESS, onSuccess);
   captchaWidget.on(CaptchaPublicEvents.CHALLENGE_VISIBLE, onChallengeVisible);
   captchaWidget.on(CaptchaPublicEvents.CHALLENGE_HIDDEN, onChallengeHidden);
   captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   If the captcha is embedded in the page, the user needs to complete it before the target action, so the target action button must be blocked until the `captcha: success` event is received.

   Example:

   ```typescript
   captchaWidget.on(CaptchaPublicEvents.SUCCESS, () => setCanSubmit(true));
   captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   Example:

   ```typescript
   captchaWidget.on(CaptchaPublicEvents.SUCCESS, onSuccess);
   captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);
   ```

   
   
   </tabpanel>
   </tabs>

1. Get the captcha widget launch link from the [backend](../../connect-backend#captcha-connect-backend).

1. Mount the captcha on the page. Use the SDK method [captchaWidget.render()](../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-render).

   <tabs>
   <tablist>
   <tab>Invisible captcha</tab>
   <tab>Embedded captcha</tab>
   <tab>Popup window</tab>
   </tablist>
   <tabpanel>
   
   

   1. Set the `invisible` parameter to `true`.

      Example:
   
      ```typescript
      await captchaWidget.render({
         link,
         lang: 'ru',
         invisible: true,
         notice: { position: 'bottom-left', draggable: true },
      });
      ```

      For the invisible captcha, VK Капча SDK will display an automatic data processing notification to the user.

      <warn>

      
      If you have hidden the VK Капча SDK notification, add your own notification for the user.
      

      </warn>

   1. (Optional) To show the user your own message instead of the standard popup window when the background check is unsuccessful, add the `hideFailureScreens` parameter with the `true` value to the [captchaWidget.render()](../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-render) call. Then, when the check is unsuccessful, the promise object of the [captchaWidget.execute()](../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-execute) method will be rejected with a reason code, and VK Капча SDK will send the same code in the `captcha: check failed` event. If the service requests a visible task, it will open as usual.

   
   
   </tabpanel>
   <tabpanel>
   
   

   In the `container` parameter, specify the HTML element or CSS selector to embed the captcha widget into.

   Example:

   ```typescript
   await captchaWidget.render({
      link,
      lang: 'ru',
      container: '<ELEMENT_FOR_EMBEDDING_CAPTCHA>'
   });
   ```

   If the CSS selector does not find any elements, a popup window will be displayed instead of the embedded captcha. This is not considered an error.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Do not specify the `container` and `invisible` parameters.

   Example:

   ```typescript
   await captchaWidget.render({
      link,
      lang: 'ru'
   });
   ```

   The captcha will be mounted on the page, but it will not be visible to the user until the target action is called.

   
   
   </tabpanel>
   </tabs>

1. Call the SDK method [captchaWidget.execute()](../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-execute) on the target action.

   The method will return a promise object with the captcha completion result: a successful captcha completion token or an error. Wait for the result using `await` in a `try` block.

1. Process the captcha completion result:

   - If the promise object contains a successful captcha completion token, send it to the backend for validation.
   - If the promise object is rejected, `await` will throw an error. Handle it. Error codes are described in the article [SDK reference for web applications](../../../concepts/reference-sdk/reference-sdk-web#captcha-concepts-reference-sdk-web).
   - (Optional) [Handle an unsuccessful invisible captcha check](../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-hide-failure-screens), if you specified the `hideFailureScreens` parameter with the `true` value in the `captchaWidget.render()` method.

1. (Optional) For a single-page application (SPA, Single Page Application), where screens change without reloading the page, use the SDK method [captchaWidget.destroy()](../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-destroy) to remove the previous captcha from the page.

TypeScript code examples:

<tabs>
<tablist>
<tab>Invisible captcha</tab>
<tab>Embedded captcha</tab>
<tab>Popup window</tab>
</tablist>
<tabpanel>



```typescript
import { CaptchaPublicEvents, CaptchaWidget } from '@vkid/captcha';

const captchaWidget = new CaptchaWidget();

// Set up subscriptions before mounting to avoid losing early events
captchaWidget.on(CaptchaPublicEvents.SUCCESS, onSuccess);
captchaWidget.on(CaptchaPublicEvents.CHALLENGE_VISIBLE, onChallengeVisible);
captchaWidget.on(CaptchaPublicEvents.CHALLENGE_HIDDEN, onChallengeHidden);
captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);

// Mounting the captcha on the page
const { link } = await api.post('/api/captcha/session');
await captchaWidget.render({
   link,
   lang: 'ru',
   invisible: true,
   notice: { position: 'bottom-left', draggable: true },
});

// Target action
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

// Set up subscriptions before mounting to avoid losing early events
captchaWidget.on(CaptchaPublicEvents.SUCCESS, () => setCanSubmit(true));
captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);

// Only one captcha works on the page. Before the next mounting, call captchaWidget.destroy().
const { link } = await api.post('/api/captcha/session');
await captchaWidget.render({
   link,
   lang: 'ru',
   container: '<ELEMENT_FOR_EMBEDDING_CAPTCHA>'
});

// Target action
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

// Set up subscriptions before mounting to avoid losing early events
captchaWidget.on(CaptchaPublicEvents.SUCCESS, onSuccess);
captchaWidget.on(CaptchaPublicEvents.TOKEN_EXPIRED, onTokenExpired);

// Only one captcha works on the page. Before the next mounting, call captchaWidget.destroy().
const { link } = await api.post('/api/captcha/session');
await captchaWidget.render({
   link,
   lang: 'ru'
});

// Target action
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

Here, `showCaptchaError(reason)` is a function of your application that shows the user an error message about the check. While the captcha check or sending data to the backend is in progress, `onSubmit` skips repeated calls.
