# Кластер баптаулары {params[number=1;position=prefix;anchor=mk8s-settings]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Managed Containers кластерлерінде төменде келтірілген белгілі бір баптаулар әлдеқашан қолданылған.

## kube-proxy жұмыс режимі {params[number=1.1;position=prefix;anchor=mk8s-settings-kube-proxy-mode]}

Kubernetes желілік проксиі әрбір торапта орындалып, сервистер мен басқа Kubernetes ресурстарының IP мекенжайларына қатынасуын қамтамасыз етеді.

Бұл прокси [бірнеше режимде](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-proxy/#options) жұмыс істей алады, олар `--proxy-mode` баптауының сипаттамасында келтірілген. Managed Containers кластерлерінде прокси `iptables` режимінде жұмыс істейді. Бұл жұмыс режимі мыналарға әсер етеді:

- [жүктеме теңгергіштерінің әрекетіне](../../../how-to-guides/load-balancer#mk8s-load-balancer);
- [жергілікті кэштейтін DNS-сервердің әрекеті мен баптауларына](../../../how-to-guides/dns/local-dns-cache#mk8s-local-dns-cache).

## Подтар үшін лимиттер баптаулары {params[number=1.2;position=prefix;anchor=mk8s-settings-requests-and-limits]}

Подтармен жұмыс істегенде, олардың конфигурациялық файлдарында осы подқа кіретін контейнерлер үшін `requests` және `limits` параметрлерін [көрсету ұсынылады](../../../reference/resource-limiting#mk8s-resource-limiting).

Егер бұл параметрлер көрсетілмесе, Managed Containers кластерлерінде тиісті контейнерлер үшін келесі мәндер автоматты түрде қолданылады:

- `requests`: 100m CPU және 64 МБ бөлінетін жад.
- `limits`: 500m CPU және 512 МБ бөлінетін жад.

Бұл дұрыс жұмыс істемейтін контейнердің жеке worker-тораптың немесе тіпті бүкіл кластердің барлық есептеу ресурстарын сарқып қою жағдайын болдырмауға мүмкіндік береді.

## Gatekeeper алдын ала бапталған үлгілері мен шектеулері {params[number=1.3;position=prefix;anchor=mk8s-settings-templates-and-limitations]}

Managed Containers сервисінде Kubernetes кластерлерінде бірнеше кең таралған осалдықтан кластерлерді негізгі қорғауды қамтамасыз ететін [әдепкі қауіпсіздік саясаттары](../../security-policies#mk8s-security-policies-default) қолданылады. Әдепкі саясаттарды [жеке кабинет арқылы өзгертуге немесе өшіруге](../../security-policies#mk8s-security-policies-management-console) болады.

Саясаттар және олармен жұмыс істеу жөніндегі ұсынымдар туралы толығырақ [Қауіпсіздік саясаттары](../../security-policies#mk8s-security-policies) бөлімінен оқыңыз.
