# VK Капча SDK орнату {params[number=1;position=prefix;anchor=captcha-connect-web-install]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

1. (Қалауыңыз бойынша) VK Капча SDK жүктелгенге дейін `Object.values` үшін [полифилл](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Global_Objects/Object/values) қосыңыз, егер [капчаны орнатқанда](../../../concepts/reference-sdk/reference-sdk-web#reference-sdk-web-render) `hideFailureScreens` параметрін қолдансаңыз және бұл әдіс жоқ браузерлерді, мысалы Google Chrome 52 және 53 нұсқаларын, қолдауды қаласаңыз.

1. VK Капча SDK орнатыңыз:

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

   Скриптті беттің денесіне (body) орналастырыңыз. Скрипт жүктелгеннен кейін `window.vkidCaptcha` promise-объектісі `CaptchaWidget` класы мен `checkCaptchaError` функциясы бар объектіні қайтарады.

   `await window.vkidCaptcha` орындалғаннан кейін VK Капча SDK-ның барлық экспорттары `window.CaptchaSDK` объектісінде қолжетімді, соның ішінде `CaptchaPublicEvents.CHECK_FAILED` және `CaptchaCheckFailureReason`.

   
   
   </tabpanel>
   </tabs>
