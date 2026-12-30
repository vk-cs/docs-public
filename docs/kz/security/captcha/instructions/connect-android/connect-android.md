# Android мобильді қосымшасына қосылу {params[number=1;position=prefix;anchor=captcha-connect-android]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

1. VK Капча SDK жүктеп алыңыз:

   <tabs>
   <tablist>
   <tab>Maven</tab>
   </tablist>
   <tabpanel>
   
   

   1. `dependencyResolutionManagement` немесе `settings.gradle.kts` ішіне Maven репозиторийін қосыңыз:

      ```kotlin
      dependencyResolutionManagement {
          repositories {
              maven(url = "https://nexus-external.vkteam.ru/repository/maven/")
          }
      }
      ```

   1. Қосымша модулінің `build.gradle.kts` файлында кітапхананы қосыңыз:

      ```kotlin
      dependencies {
          implementation("com.vk.id.captcha:vkid-captcha:<ВЕРСИЯ>")
      }
      ```
      Мұнда `<ВЕРСИЯ>` — Android үшін VK Капча SDK нұсқасы (`1.0.0`).

   1. Қосымшаңыздың `Android Manifest` файлында SDK-ны инициализациялайтын провайдердің `authority` мәнін қайта анықтаңыз:

      ```xml
      <application>
          <provider
              android:name="com.vk.id.captcha.init.SdkInitContentProvider"
              android:authorities="your.unique.authority"
              android:exported="false"
              tools:replace="authorities" />
      </application>
      ```

   
   
   </tabpanel>
   </tabs>

1. [бэкендтен](../connect-backend#captcha-connect-backend) капча виджетін іске қосуға арналған сілтемені алыңыз.

1. (Қалауыңыз бойынша) Капча локализациясының тілін баптаңыз. Бұл үшін SDK-ның [VKCaptcha.setLocale()](../../concepts/reference-sdk/reference-sdk-android#reference-sdk-android-lang) әдісін пайдаланыңыз.

1. Пайдаланушыны тексеруді SDK әдістерінің бірімен іске қосыңыз:

   - Көрінетін капча үшін [VKCaptcha.openCaptcha()](../../concepts/reference-sdk/reference-sdk-android#reference-sdk-android-show) әдісін шақырыңыз.
   - Көрінбейтін капча үшін [VKCaptcha.openInvisibleCaptcha()](../../concepts/reference-sdk/reference-sdk-android#reference-sdk-android-invisible) әдісін шақырыңыз. VK Капча SDK тексеруді фондық режимде іске қосады. Егер сервис пайдаланушыны күдікті деп бағаласа, VK Капча SDK автоматты түрде көрінетін капчаны көрсетеді.

1. Капчадан өту [нәтижесін өңдеңіз](../../concepts/reference-sdk/reference-sdk-android#reference-sdk-android-result):

   - Егер капчадан сәтті өту токені қайтарылса, оны валидациялау үшін бэкендке жіберіңіз.

     <info>

     
     Егер капчадан сәтті өту токенін қайта алу қажет болса, SDK-ның [VKCaptcha.getToken()](../../concepts/reference-sdk/reference-sdk-android#reference-sdk-android-token) әдісін пайдаланыңыз.
     

     </info>

   - Егер пайдаланушы капчаны жапса, токен бэкендке жіберілмейді. Басқа қателер үшін өңдеуді қосымшада анықтаңыз.

Kotlin тіліндегі код мысалы:

```kotlin
import android.net.Uri
import com.vk.id.captcha.api.VKCaptcha
import com.vk.id.captcha.api.data.VKCaptchaError
import com.vk.id.captcha.api.data.VKCaptchaResult
import com.vk.id.captcha.api.listener.VKCaptchaResultListener

class CaptchaHandler(
    private val sendRequestWithToken: (String) -> Unit,
    private val handleCaptchaError: (VKCaptchaError) -> Unit,
) {
    private val listener = object : VKCaptchaResultListener {
        override fun onResult(result: VKCaptchaResult) {
            when (result) {
                is VKCaptchaResult.Success -> sendRequestWithToken(result.token)
                is VKCaptchaResult.Error -> {
                    if (result.error !is VKCaptchaError.Cancelled) {
                        handleCaptchaError(result.error)
                    }
                }
            }
        }
    }

    fun showCaptcha(captchaUrl: String) {
        VKCaptcha.openCaptcha(
            domain = captchaUrl.toDomain(),
            redirectUri = captchaUrl,
            listener = listener,
        )
    }

    fun openInvisibleCaptcha(captchaUrl: String) {
        VKCaptcha.openInvisibleCaptcha(
            domain = captchaUrl.toDomain(),
            redirectUri = captchaUrl,
            listener = listener,
        )
    }

    private fun String.toDomain(): String {
        val uri = Uri.parse(this)
        return "${uri.scheme}://${uri.host}"
    }
}
```

Мұнда:

- Бір нәтиже өңдеушісі көрінетін және көрінбейтін капча үшін пайдаланылады.
- `toDomain()` `domain` мәнін капча сілтемесінен есептейді: одан протокол мен хостты алады. Бұл доменді VK Капча SDK капчадан өткеннен кейін токенмен бірге қайтарады.
- `sendRequestWithToken()` — токенмен сұрауды жіберетін қосымшаңыздың функциясы. Егер бэкенд бастапқы сұрауға жауап ретінде капчаны талап етсе, бұл сұрауды токенмен қайталаңыз.
- `handleCaptchaError()` — қосымшаңыздың қателерді өңдеушісі.
