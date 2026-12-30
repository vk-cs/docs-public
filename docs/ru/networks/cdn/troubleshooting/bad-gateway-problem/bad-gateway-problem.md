# Ошибка 502 при обращении к ресурсу {params[number=1;position=prefix;anchor=vnet-bad-gateway-problem]}

При обращении к ресурсу CDN возникает ошибка `502 Bad Gateway`.

Эта ошибка означает, что CDN-сервер не смог получить корректный ответ от вашего источника.

### Решение {params[anchor=vnet-bad-gateway-problem-resolve]}

1. Проверьте доступность источника из интернета. Убедитесь, что со стороны источника доступ к IP-адресам CDN-серверов VK Cloud не ограничивается. Обратитесь в [техническую поддержку](/ru/contacts), чтобы получить актуальный список IP-адресов.
1. [Убедитесь](../../../../networks/cdn/instructions/manage-cdn/origin-settings#cdn-origin-settings-data-source), что в настройках CDN указан верный IP-адрес или домен источника. 
1. [Проверьте](../../../../networks/cdn/instructions/manage-cdn/http-headers#cdn-http-headers-add-request) настройки заголовка Host (он должен соответствовать тому, что ожидает ваш веб-сервер). 
1. Проверьте файервол на источнике.

Если проблема сохраняется, обратитесь в [техническую поддержку](/ru/contacts).
