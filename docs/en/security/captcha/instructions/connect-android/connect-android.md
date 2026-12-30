# Connecting to a mobile app on Android {params[number=1;position=prefix;anchor=captcha-connect-android]}



<info>


This article was translated with the help of artificial intelligence.

</info>

1. Download the VK Капча SDK:

   <tabs>
   <tablist>
   <tab>Maven</tab>
   </tablist>
   <tabpanel>
   
   

   1. Add the Maven repository to `dependencyResolutionManagement` or `settings.gradle.kts`:

      ```kotlin
      dependencyResolutionManagement {
          repositories {
              maven(url = "https://nexus-external.vkteam.ru/repository/maven/")
          }
      }
      ```

   1. Connect the library in the app module's `build.gradle.kts`:

      ```kotlin
      dependencies {
          implementation("com.vk.id.captcha:vkid-captcha:<VERSION>")
      }
      ```
      Here `<VERSION>` is the version of the VK Капча SDK for Android (`1.0.0`).

   1. In your app's `Android Manifest`, override the `authority` of the provider that initializes the SDK:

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

1. Get the link for launching the captcha widget from the [backend](../connect-backend#captcha-connect-backend).

1. (Optional) Configure the captcha localization language. Use the SDK method [VKCaptcha.setLocale()](../../concepts/reference-sdk/reference-sdk-android#reference-sdk-android-lang).

1. Run the user verification with one of the SDK methods:

   - For the visible captcha, call [VKCaptcha.openCaptcha()](../../concepts/reference-sdk/reference-sdk-android#reference-sdk-android-show).
   - For the invisible captcha, call [VKCaptcha.openInvisibleCaptcha()](../../concepts/reference-sdk/reference-sdk-android#reference-sdk-android-invisible). VK Капча SDK runs the verification in the background. If the service considers the user suspicious, VK Капча SDK automatically displays a visible captcha.

1. [Handle the result](../../concepts/reference-sdk/reference-sdk-android#reference-sdk-android-result) of the captcha completion:

   - If a successful captcha completion token is returned, send it to the backend for validation.

     <info>

     
     If you need to get the successful captcha completion token again, use the SDK method [VKCaptcha.getToken()](../../concepts/reference-sdk/reference-sdk-android#reference-sdk-android-token).
     

     </info>

   - If the user closed the captcha, the token is not sent to the backend. For the other errors, determine the handling in the application.

Example Kotlin code:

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

Here:

- One result handler is used for both the visible and the invisible captcha.
- `toDomain()` computes `domain` from the captcha link: it takes the protocol and host from the link. VK Капча SDK will return this domain together with the token after the captcha is completed.
- `sendRequestWithToken()` is a function of your application that sends the request with the token. If the backend required the captcha in response to the original request, repeat this request with the token.
- `handleCaptchaError()` is the error handler of your application.
