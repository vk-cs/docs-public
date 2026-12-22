# CDN-ресурс {params[number=1;position=prefix;anchor=cdn-resource]}

CDN-ресурс — это логическая сущность [сервиса CDN](../../../../networks/cdn/concepts/about#cdn-about) от VK Cloud, которая содержит настройки распространения контента с [источников](../../../../networks/cdn/concepts/origin-groups#cdn-origin-groups) через CDN и позволяет изменять эти настройки.

Чтобы начать доставку контента пользователям через CDN, нужно [создать ресурс](../../../../networks/cdn/instructions/create-resource#cdn-create-resource). Во время создания можно настроить:

- доступность контента для пользователей и протокол взаимодействия ресурса с источником;
- конфигурацию источников и доменов;
- настройки шифрования с помощью SSL-сертификата.

После того как ресурс будет создан, вы также можете настроить:

- [взаимодействие с источником](../../../../networks/cdn/instructions/manage-cdn/origin-settings#cdn-origin-settings) — протокол взаимодействия, добавление и изменение источников контента, настройку заголовков Host и включение шилдинга;
- [кеширование](../../../../networks/cdn/instructions/manage-cdn/caching#cdn-caching);
- [HTTP-заголовки, HTTP-методы запросов и CORS](../../../../networks/cdn/instructions/manage-cdn/http-headers#cdn-http-headers);
- [управление контентом](../../../../networks/cdn/instructions/manage-cdn/content-settings#cdn-content-settings) — очистка и наполнение кеша ресурса, коды HTTP-ответов, сжатие контента и оптимизацию доставки больших файлов;
- [параметры безопасности](../../../../networks/cdn/instructions/manage-cdn/security#cdn-security) — политики доступа по странам, доменам и IP-адресам, а также используемые версии протокола TLS;
- [ограничение доступа к контенту](../../../../networks/cdn/instructions/manage-cdn/secure-token#cdn-secure-token) с помощью технологии Secure token.

## Статусы ресурса {params[number=1.1;position=prefix;anchor=cdn-resource-statuses]}

CDN-ресурс может быть в одном из статусов:

- `Активен` — контент доставляется конечным пользователям;
- `Приостановлен` — контент недоступен конечным пользователям.

Статус ресурса отображается в виде значка в списке CDN-ресурсов в [личном кабинете](https://mcs.mail.ru/app), с помощью которого вы можете самостоятельно [включить или отключить](../../../../networks/cdn/instructions/manage-cdn/enable-cdn#cdn-enable-cdn) CDN-ресурс.

CDN-ресурсы автоматически приостанавливаются, если значимое трафика не проходит через ресурс в течение определенного времени:

- менее 1 МБ трафика с момента создания, если ресурс создан менее 30 дней назад;
- менее 1 МБ трафика за последние 14 дней, если ресурс создан более 30 дней назад.

Приостановленный CDN-ресурс сохраняет свои настройки и его можно [включить](../../../../networks/cdn/instructions/manage-cdn/enable-cdn#cdn-enable-cdn) обратно.
