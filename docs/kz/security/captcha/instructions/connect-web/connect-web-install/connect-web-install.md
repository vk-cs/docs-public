# {heading(VK Капча SDK орнату)[id=captcha-connect-web-install]}

{include(/kz/_includes/_translated_by_ai_kz.md)}

1. (Қалауыңыз бойынша) VK Капча SDK жүктелгенге дейін `Object.values` үшін [полифилл](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Global_Objects/Object/values) қосыңыз, егер {linkto(../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-render)[text=капчаны орнатқанда]} `hideFailureScreens` параметрін қолдансаңыз және бұл әдіс жоқ браузерлерді, мысалы Google Chrome 52 және 53 нұсқаларын, қолдауды қаласаңыз.

1. VK Капча SDK орнатыңыз:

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

   Скриптті беттің денесіне (body) орналастырыңыз. Скрипт жүктелгеннен кейін `window.vkidCaptcha` promise-объектісі `CaptchaWidget` класы мен `checkCaptchaError` функциясы бар объектіні қайтарады.

   `await window.vkidCaptcha` орындалғаннан кейін VK Капча SDK-ның барлық экспорттары `window.CaptchaSDK` объектісінде қолжетімді, соның ішінде `CaptchaPublicEvents.CHECK_FAILED` және `CaptchaCheckFailureReason`.

   {/tab}

   {/tabs}
