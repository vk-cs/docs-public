# Helm орнату {params[number=1;position=prefix;anchor=mk8s-helm]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Helm](https://helm.sh/docs/) — Kubernetes үшін танымал пакет менеджері, оны қолданбаларды жылдам орнату және жаңарту үшін `kubectl` үстіндегі қондырма ретінде пайдалануға болады.

## Орнату {params[number=1.1;position=prefix;anchor=mk8s-helm-install]}

1. [Көз жеткізіңіз](../../connect/kubectl#mk8s-kubectl-check-connection), Helm клиенті орнатылатын хосттан кластерге `kubectl` көмегімен қосыла алатыныңызға.
1. [Helm ресми құжаттамасында](https://helm.sh/docs/intro/install/) сипатталған тәсілдердің кез келгенімен хостқа Helm клиентін орнатыңыз.

   Пайдалануды жоспарлап отырған кластермен үйлесімді Helm-нің ең өзекті нұсқасын таңдаңыз. Helm және Kubernetes нұсқаларының үйлесімділік кестесі [Helm ресми құжаттамасында](https://helm.sh/docs/topics/version_skew/#supported-version-skew) берілген.

1. Қажет болса, орнату кезінде жасалмаған болса, Helm орындалатын файлына дейінгі жолды `PATH` орта айнымалысына қосыңыз.

1. Келесі команданы орындап, Helm-нің қажетті нұсқасы орнатылғанына көз жеткізіңіз:

   ```console
   helm version
   ```

## Жұмысқа қабілеттілігін тексеру {params[number=1.2;position=prefix;anchor=mk8s-helm-check]}

1. Bitnami репозиторийінен NGINX орнатыңыз:

   <tabs>
   <tablist>
   <tab>Windows (PowerShell)</tab>
   <tab>Linux (bash)/macOS (zsh)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   helm repo add bitnami https://charts.bitnami.com/bitnami; `
   helm repo update; `
   helm install demo-helm-nginx bitnami/nginx
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   helm repo add bitnami https://charts.bitnami.com/bitnami
   helm repo update
   helm install demo-helm-nginx bitnami/nginx

   ```

   
   
   </tabpanel>
   </tabs>

1. Келесі команданы орындап, NGINX подының жұмысқа қабілеттілігін тексеріңіз:

   ```console
   kubectl get pods
   ```

   Команда шығысында `demo-helm-nginx-...` поды `Running` күйінде болуы керек.

   Шығыс мысалы:

   ```text
   NAME                               READY   STATUS    RESTARTS   AGE
   demo-helm-nginx-...                1/1     Running   0          ...
   ```

1. Helm көмегімен орнатылған NGINX-ті жойып, Bitnami репозиторийін өшіріңіз:

   <tabs>
   <tablist>
   <tab>Windows (PowerShell)</tab>
   <tab>Linux (bash)/macOS (zsh)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   helm uninstall demo-helm-nginx; `
   helm repo remove bitnami
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   helm uninstall demo-helm-nginx
   helm repo remove bitnami

   ```

   
   
   </tabpanel>
   </tabs>

## Жою {params[number=1.3;position=prefix;anchor=mk8s-helm-delete]}

1. Helm клиентінің орындалатын файлын жойыңыз.

1. Қажет болса, `PATH` орта айнымалысынан Helm-ге қатысты жазбаларды жойыңыз.

1. Қажет болса, Helm жасаған директориялар мен файлдарды жойыңыз:

   - Кэш директориясы: `$XDG_CACHE_HOME` орта айнымалысына сәйкес келеді.
   - Конфигурация файлдары директориясы: `$XDG_CONFIG_HOME` орта айнымалысына сәйкес келеді.
   - Деректер директориясы: `$XDG_DATA_HOME` орта айнымалысына сәйкес келеді.

   Әртүрлі операциялық жүйелер үшін осы айнымалыларға сәйкес келетін директориялар [Helm ресми құжаттамасында](https://helm.sh/docs/faq/uninstalling/) берілген.
