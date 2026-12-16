# {heading(Installing VK Капча SDK)[id=captcha-connect-web-install]}

{include(/en/_includes/_translated_by_ai_en.md)}

1. (Optional) Connect a [polyfill](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Global_Objects/Object/values) for `Object.values` before loading VK Капча SDK, if you use the `hideFailureScreens` parameter when {linkto(../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-render)[text=mounting the captcha]} and want to support browsers without this method, such as Google Chrome versions 52 and 53.

1. Install VK Капча SDK:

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

   {tab(JS script)}

   ```html
   <script src="https://static.vk.ru/captchaSDK/loader/2/umd/index.js"></script>
   ```

   Place the script in the body of the page. After the script is loaded, the `window.vkidCaptcha` promise object will return an object with the `CaptchaWidget` class and the `checkCaptchaError` function.

   After `await window.vkidCaptcha`, all VK Капча SDK exports are available in `window.CaptchaSDK`, including `CaptchaPublicEvents.CHECK_FAILED` and `CaptchaCheckFailureReason`.

   {/tab}

   {/tabs}
