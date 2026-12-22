# Подключение к мобильному приложению на Android {params[number=1;position=prefix;anchor=captcha-connect-android]}

1. Загрузите VK Капча SDK:

   <tabs>
   <tablist>
   <tab>Maven</tab>
   </tablist>
   <tabpanel>
   
   

   1. Добавьте репозиторий Maven в `dependencyResolutionManagement` или `settings.gradle.kts`:

      ```kotlin
      dependencyResolutionManagement {
          repositories {
              maven(url = "https://artifactory-external.vkpartner.ru/artifactory/vkid-sdk-android/")
          }
      }
      ```

   1. Подключите библиотеку в `build.gradle.kts` модуля приложения:

      ```kotlin
      dependencies {
          implementation("com.vk.id.captcha:vkid-captcha:<ВЕРСИЯ>")
      }
      ```
      Здесь `<ВЕРСИЯ>` — версия VK Капча SDK для Android (`1.0.0`).

   1. В `Android Manifest` вашего приложения переопределите `authority` провайдера, который инициализирует SDK:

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

1. Получите от [бэкенда](../connect-backend#captcha-connect-backend) ссылку для запуска виджета капчи.

1. (Опционально) Настройте язык локализации капчи. Воспользуйтесь методом SDK [VKCaptcha.setLocale()](../../concepts/reference-sdk/reference-sdk-android#reference-sdk-android-lang).

1. Запустите проверку пользователя одним из методов SDK:

   - Для видимой капчи вызовите [VKCaptcha.openCaptcha()](../../concepts/reference-sdk/reference-sdk-android#reference-sdk-android-show).
   - Для невидимой капчи вызовите [VKCaptcha.openInvisibleCaptcha()](../../concepts/reference-sdk/reference-sdk-android#reference-sdk-android-invisible). VK Капча SDK запускает проверку в фоновом режиме. Если сервис оценит пользователя как подозрительного, VK Капча SDK автоматически покажет видимую капчу.

1. [Обработайте результат](../../concepts/reference-sdk/reference-sdk-android#reference-sdk-android-result) прохождения капчи:

   - Если вернулся токен успешного прохождения капчи, отправьте его бэкенду для валидации.

     <info>

     
     Если нужно получить токен успешного прохождения капчи повторно, используйте метод SDK [VKCaptcha.getToken()](../../concepts/reference-sdk/reference-sdk-android#reference-sdk-android-token).
     

     </info>

   - Если пользователь закрыл капчу, токен бэкенду не отправляется. Для остальных ошибок определите обработку в приложении.

Пример кода на Kotlin:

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

Здесь:

- Один обработчик результата используется как для видимой, так и для невидимой капчи.
- `toDomain()` вычисляет `domain` из ссылки на капчу: берет из нее протокол и хост. Этот домен VK Капча SDK вернет вместе с токеном после прохождения капчи.
- `sendRequestWithToken()` — функция вашего приложения, которая отправляет запрос с токеном. Если бэкенд потребовал капчу в ответ на исходный запрос, повторите этот запрос с токеном.
- `handleCaptchaError()` — обработчик ошибок вашего приложения.
