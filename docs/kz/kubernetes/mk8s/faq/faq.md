# Сұрақтар мен жауаптар {params[number=1;position=prefix;anchor=mk8s-faq]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

<details>
<summary>Жеке кабинетте кластер түйіндеріндегі дискілердің өлшемін қалай үлкейтуге болады?</summary>


Бұрыннан жасалған worker-түйін үшін диск өлшемін өзгерту мүмкін емес.

Қолжетімді дискілік кеңістікті ұлғайту үшін:

1. [Қажетті диск өлшемі бар жаңа worker-түйіндер тобын жасаңыз](https://cloud.vk.ru/docs/kubernetes/k8s/instructions/manage-node-group#add_group).
1. Жүктемені жаңа түйіндер тобына көшіріңіз. Толығырақ Kubernetes [ресми құжаттамасында](https://kubernetes.io/docs/home/) берілген.
1. Сервистердің жұмысқа қабілеттілігін тексеріңіз.
1. [Ескі worker-түйіндер тобын жойыңыз](https://cloud.vk.ru/docs/kubernetes/k8s/instructions/manage-node-group#udalit_gruppu_uzlov).
</details>

<details>
<summary>Kubernetes сервисінің жүктеме теңгергіші клиенттердің IP мекенжайларын ала ала ма?</summary>


Иә, ала алады.

[ingress-nginx](../instructions/addons/advanced-installation/install-advanced-ingress#mk8s-install-advanced-ingress) аддонын пайдаланыңыз. Аддонды орнату кезінде бұл баптау әдепкі бойынша қосылады.

Егер сіз ingress-nginx аддонын орнатпай-ақ Ingress NGINX компонентін пайдалансаңыз, Ingress конфигурациясында (ConfigMap) `use-proxy-protocol` аннотациясын қолданыңыз:

```console
annotations:
     nginx.ingress.kubernetes.io/use-proxy-protocol: "true"
```

`use-proxy-protocol` аннотациясы proxy protocol-ды қосады. Бұл прокси-серверлер мен жүктеме теңгергіштері арқылы берілетін клиенттердің IP мекенжайларын алуға мүмкіндік береді.
</details>

<details>
<summary>Limit Range арқылы подтар үшін шектеулерді автоматты түрде қоюды өшіруге бола ма?</summary>


Limit Range — под жасалған кезде қолданылатын саясат. Оны өшіру мүмкін емес, бірақ сіз [контейнерлердің](../concepts/addons-and-settings/settings#mk8s-settings-requests-and-limits) конфигурация файлдарында `requests` және `limits` мәндерін өзіңіз орната аласыз.
</details>

<details>
<summary>Басқарылатын кластерге Windows ОЖ негізіндегі түйіндерді қосуға бола ма?</summary>


Windows ОЖ негізіндегі түйіндерді қосуға қолдау көрсетілмейді.
</details>
