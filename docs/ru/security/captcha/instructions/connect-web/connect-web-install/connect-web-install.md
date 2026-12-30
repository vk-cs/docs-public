# Установка VK Капча SDK {params[number=1;position=prefix;anchor=captcha-connect-web-install]}

1. (Опционально) Подключите [полифилл](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Global_Objects/Object/values) для `Object.values` до загрузки VK Капча SDK, если при [монтировании капчи](../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-render) используете параметр `hideFailureScreens` и хотите поддерживать браузеры без этого метода, например Google Chrome версий 52 и 53.

1. Установите VK Капча SDK:

   <tabs>
   <tablist>
   <tab>npm</tab>
   <tab>yarn</tab>
   <tab>pnpm</tab>
   <tab>JS-скрипт</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   npm install @vkid/captcha
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   yarn add @vkid/captcha
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   pnpm add @vkid/captcha
   ```
   
   
   </tabpanel>
   <tabpanel>
   
   

   ```html
   <script src="https://static.vk.ru/captchaSDK/loader/2/umd/index.js"></script>
   ```

   Разместите скрипт в теле страницы. После загрузки скрипта promise-объект `window.vkidCaptcha` вернет объект с классом `CaptchaWidget` и функцией `checkCaptchaError`.

   После `await window.vkidCaptcha` все экспорты VK Капча SDK доступны в `window.CaptchaSDK`, включая `CaptchaPublicEvents.CHECK_FAILED` и `CaptchaCheckFailureReason`.

   
   
   </tabpanel>
   </tabs>
