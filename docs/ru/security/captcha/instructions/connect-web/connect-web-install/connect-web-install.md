# {heading(Установка VK Капча SDK)[id=captcha-connect-web-install]}

1. (Опционально) Подключите [полифилл](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Global_Objects/Object/values) для `Object.values` до загрузки VK Капча SDK, если при {linkto(../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-render)[text=монтировании капчи]} используете параметр `hideFailureScreens` и хотите поддерживать браузеры без этого метода, например Google Chrome версий 52 и 53.

1. Установите VK Капча SDK:

   {tabs}

   {tab(npm)}

   ```console
   npm install @vkid/captcha
   ```
   {/tab}

   {tab(yarn)}

   ```console
   yarn add @vkid/captcha
   ```
   {/tab}

   {tab(pnpm)}

   ```console
   pnpm add @vkid/captcha
   ```
   {/tab}

   {tab(JS-скрипт)}

   ```html
   <script src="https://static.vk.ru/captchaSDK/loader/2/umd/index.js"></script>
   ```

   Разместите скрипт в теле страницы. После загрузки скрипта promise-объект `window.vkidCaptcha` вернет объект с классом `CaptchaWidget` и функцией `checkCaptchaError`.

   После `await window.vkidCaptcha` все экспорты VK Капча SDK доступны в `window.CaptchaSDK`, включая `CaptchaPublicEvents.CHECK_FAILED` и `CaptchaCheckFailureReason`.

   {/tab}

   {/tabs}
