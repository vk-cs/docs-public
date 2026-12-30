# Installing VK Капча SDK {params[number=1;position=prefix;anchor=captcha-connect-web-install]}



<info>


This article was translated with the help of artificial intelligence.

</info>

1. (Optional) Connect a [polyfill](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Global_Objects/Object/values) for `Object.values` before loading VK Капча SDK, if you use the `hideFailureScreens` parameter when [mounting the captcha](../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-render) and want to support browsers without this method, such as Google Chrome versions 52 and 53.

1. Install VK Капча SDK:

   <tabs>
   <tablist>
   <tab>npm</tab>
   <tab>yarn</tab>
   <tab>pnpm</tab>
   <tab>JS script</tab>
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

   Place the script in the body of the page. After the script is loaded, the `window.vkidCaptcha` promise object will return an object with the `CaptchaWidget` class and the `checkCaptchaError` function.

   After `await window.vkidCaptcha`, all VK Капча SDK exports are available in `window.CaptchaSDK`, including `CaptchaPublicEvents.CHECK_FAILED` and `CaptchaCheckFailureReason`.

   
   
   </tabpanel>
   </tabs>
