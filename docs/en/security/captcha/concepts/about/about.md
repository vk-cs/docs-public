# About the service {params[number=1;position=prefix;anchor=captcha-concepts-about]}



<info>


This article was translated with the help of artificial intelligence.

</info>


VK Капча is a service that determines in real time whether an application user is human. The service protects key user interaction points — authorization, registration, API endpoints — from automated attacks. Such attacks include:
- mass registration of fake accounts;
- brute force password attacks;
- automated message submission via web forms;
- content scraping;
- application-level DDoS attacks.

The service filters out bots and verifies legitimate users with minimal involvement on their part. The service infrastructure includes SDKs for web applications, iOS, and Android, as well as a backend API. Verification can be initiated either by the backend or by the application frontend.


The VK Капча service is [deployed from Marketplace](/en/applications-and-services/marketplace/initial-configuration/captcha-start#captcha-start) to a VK Cloud project. After the deployment, a message with the `service_token` service token for accessing VK Капча will be sent to the email address linked to VK Cloud.

## How the service works {params[number=1.1;position=prefix;anchor=captcha-about-how-it-works]}

The service supports two integration scenarios: [backend-initiated verification](#captcha-about-backend-first) and [frontend-initiated verification](#captcha-about-frontend-first).

### Backend-initiated captcha {params[number=1.1.1;position=prefix;anchor=captcha-about-backend-first]}

This is a scenario for services where the backend decides whether verification is needed: the user performs an action, the backend responds that a captcha is required, and the frontend starts verification in the handler for that response. After successful verification, the action request is sent to the backend again, but with a token of successful captcha completion.

<img src="./assets/captcha-about-backend-first.png" alt="How the service works: backend-initiated captcha" class="pp-img--align-center pp-img-noBorder" />

1. The user performs an action in the application.

1. The application frontend sends a request to perform this action to the backend.

1. The application backend checks whether a captcha needs to be shown for this request. If it does, the backend calls the [VK Капча API](../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) to create a captcha session.

1. The VK Капча service returns a link for launching the captcha widget on the application frontend.

1. The application backend sends the received link to the frontend.

1. The application frontend passes the link to the [VK Капча SDK](../reference-sdk#captcha-concepts-reference-sdk) to display the captcha widget to the user.

1. The [VK Капча SDK](../reference-sdk#captcha-concepts-reference-sdk) displays the captcha widget to the user.

1. The user completes the verification. While the captcha is being completed, the service analyzes the user's behavior and evaluates the [user trust level](#captcha-about-trust-score) (trust score).

1. After successful captcha completion, the [VK Капча SDK](../reference-sdk#captcha-concepts-reference-sdk) returns the `success-token` to the frontend — a cryptographically secured token confirming that the user has passed the verification. If the user fails the captcha, an error is returned instead of the token.

1. The application frontend sends a repeated request to the backend to perform the user action, containing the `success-token`.

1. The application backend sends the `success-token` to the [VK Капча API](../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) for verification.

1. The VK Капча service confirms the token validity.

1. The application backend processes the original user action and sends the result to the frontend.

1. The user is shown the result of the action execution.

### Frontend-initiated captcha {params[number=1.1.2;position=prefix;anchor=captcha-about-frontend-first]}

This is a scenario for services where the frontend starts verification: the link for launching the captcha widget is obtained in advance, before the user's target action. Verification is performed before the action request is sent, so the token is sent along with that request right away — no repeated request is required. This scenario is available only for web applications and supports the [invisible captcha](#captcha-about-types).

<img src="./assets/captcha-about-frontend-first.png" alt="How the service works: frontend-initiated captcha" class="pp-img--align-center pp-img-noBorder" width="70%" />

1. The application backend calls the [VK Капча API](../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) to create a captcha session.

1. The VK Капча service returns a link for launching the captcha widget to the backend.

1. The application backend sends the received link to the frontend.

1. The application frontend passes the link to the [VK Капча SDK](../reference-sdk#captcha-concepts-reference-sdk), which mounts the captcha widget on the page. For the invisible captcha, verification runs in the background.

1. The user performs the target action.

1. The user completes the verification. While the captcha is being completed, the service analyzes the user's behavior and evaluates the [user trust level](#captcha-about-trust-score) (trust score).

1. After successful captcha completion, the [VK Капча SDK](../reference-sdk#captcha-concepts-reference-sdk) returns the `success-token` to the frontend — a cryptographically secured token confirming that the user has passed the verification. If the user fails the captcha, an error is returned instead of the token.

1. The application frontend sends a request to the backend to perform the user action, containing the `success-token`.

1. The application backend sends the `success-token` to the [VK Капча API](../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha) for verification.

1. The VK Капча service confirms the token validity.

1. The application backend processes the user action and sends the result to the frontend.

1. The user is shown the result of the action execution.

## Captcha types {params[number=1.2;position=prefix;anchor=captcha-about-types]}

The VK Капча service offers _visible_ and _invisible_ captchas.

_The invisible captcha_ allows verifying the user in the background. If the service considers the user suspicious, the invisible captcha will be automatically replaced with a visible one.

The invisible captcha is available in mobile apps on iOS and Android. In a web application, it is available in the [frontend-initiated captcha](#captcha-about-frontend-first) scenario.

_The visible captcha_ works both in the [frontend-initiated captcha](#captcha-about-frontend-first) scenario and in the [backend-initiated captcha](#captcha-about-backend-first) scenario. Three types of visible captcha are available:

- Checkbox — one-click confirmation. Minimal interaction, suitable for most scenarios.
- Slider — a visual task on an image grid that requires human perception and logic.
- Sound — an audio task: listen to an audio track and enter the recognized word.

The visible captcha type can be specified when creating a captcha session, or it can be selected automatically based on the user trust level assessment. With automatic captcha selection, if the service considers the user trusted, a checkbox captcha will be offered. Otherwise, the service escalates the difficulty and offers a slider captcha or an audio captcha.

## User trust level {params[number=1.3;position=prefix;anchor=captcha-about-trust-score]}

The VK Капча service determines the user trust level in real time by combining several groups of signals:

- Behavioral signals.

  ML models analyze user behavior: cursor trajectories, click patterns, reaction speed, chronology and sequence of actions. Based on this data, a digital user profile (fingerprint) is formed that persists between sessions. Bots imitating a human leave characteristic attributes that the ML model recognizes.

- Intensity and environment signals.

  The service examines the intensity of user requests and the execution environment on the user side: device characteristics, browser configuration, available APIs. By analyzing the collected data, the service detects an automated environment: headless browsers, emulators, virtual machine farms.

The final trust level assessment determines the [captcha type](#captcha-about-types) that the user needs to complete.

## System requirements {params[number=1.4;position=prefix;anchor=captcha-about-requirements]}


Supported browsers:

- Google Chrome version 52 and above;
- Microsoft Edge version 79 and above;
- Firefox version 57 and above;
- Safari version 11 and above;
- Opera version 39 and above;
- Yandex Browser version 16.9 and above.

<info>


Internet Explorer browser is not supported.

</info>

iOS:


- iOS version 15 and above;
- Xcode version 16.2 and above;
- Swift Package Manager version 5.9 and above;
- CocoaPods version 1.9 and above.

Android:


- Android version 5.0 (API 21) and above;
- Java version 11 and above;
- Kotlin version 1.9.0 and above.

## Feedback {params[number=1.5;position=prefix;anchor=captcha-about-feedback]}

If you have any remaining questions about the service operation or suggestions for its development, email us at [captcha@corp.vk.com](mailto:captcha@corp.vk.com).