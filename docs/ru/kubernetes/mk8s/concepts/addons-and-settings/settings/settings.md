# Настройки кластера {params[number=1;position=prefix;anchor=mk8s-settings]}

В кластерах Kubernetes в сервисе Managed Containers уже применены определенные настройки, перечисленные ниже.

## Режим работы kube-proxy {params[number=1.1;position=prefix;anchor=mk8s-settings-kube-proxy-mode]}

Сетевой прокси Kubernetes выполняется на каждом узле, обеспечивая доступ к IP-адресам сервисов и других ресурсов Kubernetes.

Этот прокси может работать в [нескольких режимах](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-proxy/#options), они перечислены в описании настройки `--proxy-mode`. В кластерах Kubernetes в сервисе Managed Containers прокси работает в режиме `iptables`. Этот режим работы влияет:

- [на поведение балансировщиков нагрузки](../../../how-to-guides/load-balancer#mk8s-load-balancer);
- [на поведение и настройки локального кеширующего DNS-сервера](../../../how-to-guides/dns/local-dns-cache#mk8s-local-dns-cache).

## Настройки лимитов для подов {params[number=1.2;position=prefix;anchor=mk8s-settings-requests-and-limits]}

При работе с подами [рекомендуется указывать](../../../reference/resource-limiting#mk8s-resource-limiting) в их конфигурационных файлах параметры `requests` и `limits` для контейнеров, входящих в этот под.

Если эти параметры не указаны, в кластерах Kubernetes в сервисе Managed Containers для соответствующих контейнеров автоматически применяются значения:

- `requests`: 100m CPU и 64 МБ выделяемой памяти.
- `limits`: 500m CPU и 512 МБ выделяемой памяти.

Это позволяет избежать ситуации, когда некорректно работающий контейнер исчерпает все вычислительные ресурсы отдельного worker-узла или даже всего кластера.

## Преднастроенные шаблоны и ограничения Gatekeeper {params[number=1.3;position=prefix;anchor=mk8s-settings-templates-and-limitations]}

В сервисе Managed Containers в кластерах Kubernetes действуют [политики безопасности по умолчанию](../../security-policies#mk8s-security-policies-default), которые обеспечивают базовую защиту кластеров от нескольких распространенных уязвимостей. Политики по умолчанию можно [изменить или выключить через личный кабинет](../../security-policies#mk8s-security-policies-management-console).

Подробнее об политиках и рекомендациях по работе с ними читайте в разделе [Политики безопасности](../../security-policies#mk8s-security-policies).