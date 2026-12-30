# Error 451 when using CDN {params[number=1;position=prefix;anchor=cdn-error-451-problem]}



<info>


This article was translated with the help of artificial intelligence.

</info>

CDN resource returns error `451 Unavailable For Legal Reasons`.

Main causes of this error when using CDN:

- Blocking by regulatory decision. The domain or IP address of the origin is included in the registry of prohibited sites.
- Blocking of CDN resource. The domain or IP address of the CDN server is blocked.
- Violation of service usage rules. Content on the site violates the usage rules of the VK Cloud CDN service.

### Solution {params[anchor=cdn-error-451-problem-solution]}

Check the CDN resource settings:

1. [Go to](https://msk.cloud.vk.ru/app/) the VK Cloud management console.
1. [Select the project](/en/tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select).
1. Navigate to the **CDN** → **CDN resources** section.
1. Open the problematic CDN resource and make sure that:
   1. The origin is specified correctly.
   1. The resource domain name is accessible and not blocked.

If the problem persists, please contact [technical support](mailto:support@mcs.mail.ru).