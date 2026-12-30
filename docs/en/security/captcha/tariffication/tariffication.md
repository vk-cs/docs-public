# Tariffication {params[number=1;position=prefix;anchor=captcha-tariffication]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## About tariffication {params[number=1.1;position=prefix;anchor=captcha-tariffication-about]}

Tariffication follows the "pay as you go" principle: you pay only for successfully completed captchas.

Tariffication details:

- The reporting period is a month tied to the date when the service was connected. The start and end of the period correspond to 00:00 Moscow time (UTC+3).
- Captchas are paid in packs of 1,000. A partial paid pack is rounded up to a full one. When the next pack is reached, its cost is charged.
- The pricing is tiered: the pack price depends on the number of successfully passed verifications in the reporting period.

  - The first 25,000 are not charged.
  - From 25,001 to 200,000 are charged at the full pack price.
  - Over 200,000 are charged at the reduced pack price. The reduced price applies only to the volume above 200,000.

For example, for 50,000 successfully passed user verifications, 25 packs are charged at the full price; for 201,000 — 175 packs at the full price and 1 pack at the reduced price.

In the Marketplace, the service is connected under a postpaid tariff plan: the cost is calculated based on the actual number of successful verifications in the reporting period and is debited from the project account. For details, see [Marketplace tariffication](../../../applications-and-services/marketplace/tariffication#marketplace-tariffication-about).

## Charged {params[number=1.2;position=prefix;anchor=captcha-tariffication-yes]}

Each successfully passed user verification after which the service issued a `success_token` token.

## Not charged {params[number=1.3;position=prefix;anchor=captcha-tariffication-no]}

- Creating a captcha session and displaying the task to the user.
- Verifications without a `success_token`, when the user did not pass the captcha or the token was not issued. Within one captcha session, only the verification with an issued token is counted.
- Validation of the `success_token` token with the [GET /captchaNotRobot.validate](../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) method.
- The first 25,000 successfully passed user verifications in the reporting period.
- Requests from IP addresses and CIDRs added to the exceptions. For them, the verification is not performed, and the captcha is considered passed.
- Requests in test mode.

To test the service for free, pass the `Captcha-Test` header with the value `true` when calling the [GET /captchaNotRobot.createSession](../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) method. In test mode, all captcha completion attempts are considered successful, and requests are not charged.

<warn>


Test mode is intended only for verifying the integration of your application with the service. Do not use the `Captcha-Test` header in a production environment — in this mode, VK Капча does not protect against automated attacks.

</warn>
