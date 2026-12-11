# {heading(Настройки кластера)[id=mk8s-settings]}

В кластерах Kubernetes в сервисе Managed Containers уже применены определенные настройки, перечисленные ниже.

## {heading(Режим работы kube-proxy)[id=mk8s-settings-kube-proxy-mode]}

Сетевой прокси Kubernetes выполняется на каждом узле, обеспечивая доступ к IP-адресам сервисов и других ресурсов Kubernetes.

Этот прокси может работать в [нескольких режимах](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-proxy/#options), они перечислены в описании настройки `--proxy-mode`. В кластерах Kubernetes в сервисе Managed Containers прокси работает в режиме `iptables`. Этот режим работы влияет:

- {linkto(../../../how-to-guides/load-balancer#mk8s-load-balancer)[text=на поведение балансировщиков нагрузки]};
- {linkto(../../../how-to-guides/dns/local-dns-cache#mk8s-local-dns-cache)[text=на поведение и настройки локального кеширующего DNS-сервера]}.

## {heading(Настройки лимитов для подов)[id=mk8s-settings-requests-and-limits]}

При работе с подами {linkto(../../../reference/resource-limiting#mk8s-resource-limiting)[text=рекомендуется указывать]} в их конфигурационных файлах параметры `requests` и `limits` для контейнеров, входящих в этот под.

Если эти параметры не указаны, в кластерах Kubernetes в сервисе Managed Containers для соответствующих контейнеров автоматически применяются значения:

- `requests`: 100m CPU и 64 МБ выделяемой памяти.
- `limits`: 500m CPU и 512 МБ выделяемой памяти.

Это позволяет избежать ситуации, когда некорректно работающий контейнер исчерпает все вычислительные ресурсы отдельного worker-узла или даже всего кластера.

## {heading(Преднастроенные шаблоны и ограничения Gatekeeper)[id=mk8s-settings-templates-and-limitations]}

В сервисе Managed Containers в кластерах Kubernetes действуют {linkto(../../security-policies#mk8s-security-policies-default)[text=политики безопасности по умолчанию]}, которые обеспечивают базовую защиту кластеров от нескольких распространенных уязвимостей. Политики по умолчанию можно {linkto(../../security-policies#mk8s-security-policies-management-console)[text=изменить или выключить через личный кабинет]}.

Подробнее об политиках и рекомендациях по работе с ними читайте в разделе {linkto(../../security-policies#mk8s-security-policies)[text=Политики безопасности]}.