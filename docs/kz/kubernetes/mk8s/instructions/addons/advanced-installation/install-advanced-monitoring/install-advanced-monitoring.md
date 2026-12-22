
## Аддонды орнату {params[anchor=mk8s-install-advanced-monitoring-install]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Kube Prometheus Stack](../../../../concepts/addons-and-settings/addons#mk8s-addons-kube-prometheus-stack) аддонына [бірнеше орнату нұсқасы](../../../../concepts/addons-and-settings/addons#mk8s-addons-install-features)` қолжетімді.

<tabs>
<tablist>
<tab>Стандартты орнату</tab>
<tab>Бөлінген worker-түйіндерге орнату</tab>
<tab>Жедел орнату</tab>
</tablist>
<tabpanel>



1. Аддонды орнатыңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

   1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app/).
   1. Қажетті кластер орналасқан жобаны таңдаңыз.
   1. **Кластеры Kubernetes → Кластеры Kubernetes** бөліміне өтіңіз.
   1. Қажетті кластердің атауын басыңыз.
   1. **Аддоны** қойындысына өтіңіз.
   1. `kube-prometheus-stack` аддонының карточкасындағы **Установить** түймесін басып, **Установить аддон** түймесін басыңыз.
   1. (Қалауыңыз бойынша) Өңдеңіз:

      - қолданбаның атауын;
      - аддон орнатылатын namespace атауын;
      - [аддонды баптау кодын](#mk8s-install-advanced-monitoring-edit-code) (мысалы, Grafana веб-интерфейсінің уақытша паролін орнату үшін).

        <warn>

        
        Дұрыс берілмеген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.
        

        </warn>

   1. **Установить аддон** түймесін басыңыз.

      Аддонның кластерге орнатылуы басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   </tabs>


1. (Опционалды) [Prometheus дискісінің өлшемін өзгертіңіз](#mk8s-install-advanced-monitoring-disk-change).
1. (Опционалды) [Grafana үшін құпиясөзді Kubernetes секретінен алыңыз](#mk8s-install-advanced-monitoring-get-password).
1. (Опционалды) [Grafana веб-интерфейсіне қосылыңыз](../../../../connect/addons-ui#mk8s-addons-ui-web-ui) Kube Prometheus Stack аддонының құрамына кіреді.

</tabpanel>
<tabpanel>



1. Аддонды орнату үшін бөлінген worker-түйіндер тобын дайындаңыз, егер бұл әлі жасалмаған болса:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

   1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app/).
   1. Қажетті кластер орналасқан жобаны таңдаңыз.
   1. **Кластеры Kubernetes → Кластеры Kubernetes** бөліміне өтіңіз.
   1. Тізімнен қажетті кластерді тауып алыңыз.

   1. Кластерде аддондар орналастырылатын бөлінген worker-түйіндер тобы бар екеніне көз жеткізіңіз.

      Мұндай топ болмаса — [оны қосыңыз](../../../manage-node-group#mk8s-manage-node-group-add-group).

   1. Егер бұл әлі жасалмаған болса, осы түйіндер тобына [беріңіз](../../../manage-node-group#mk8s-manage-node-group-labels-taints):

      - **Метку (label)**: кілті `addonNodes`, мәні `dedicated`.
      - **Ограничение (taint)**: эффекті `NoSchedule`, кілті `addonNodes`, мәні `dedicated`.

   
   
   </tabpanel>
   </tabs>

1. Аддонды орнатыңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

   1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app/).
   1. Қажетті кластер орналасқан жобаны таңдаңыз.
   1. **Кластеры Kubernetes → Кластеры Kubernetes** бөліміне өтіңіз.
   1. Қажетті кластердің атауын басыңыз.
   1. **Аддоны** қойындысына өтіңіз.
   1. `kube-prometheus-stack` аддонының карточкасындағы **Установить** түймесін басып, **Установить аддон** түймесін басыңыз.
   1. (Қалауыңыз бойынша) Өңдеңіз:

      - қолданбаның атауын;
      - аддон орнатылатын namespace атауын;
      - [аддонды баптау кодын](#mk8s-install-advanced-monitoring-edit-code) (мысалы, Grafana веб-интерфейсінің уақытша паролін орнату үшін).

   1. Аддонды баптау кодында қажетті tolerations және nodeSelector элементтерін беріңіз:

      <tabs>
      <tablist>
      <tab>Тolerations</tab>
      <tab>NodeSelector</tab>
      </tablist>
      <tabpanel>
      
      

      ```yaml
      tolerations:
        - key: "addonNodes"
          operator: "Equal"
          value: "dedicated"
          effect: "NoSchedule"
      ```

      Бұл toleration-ды келесі өрістерге беріңіз:

      - `grafana.tolerations`;
      - `alertmanager.alertmanagerSpec.tolerations`;
      - `prometheusOperator.tolerations`;
      - `prometheusOperator.admissionWebhooks.patch.tolerations`;
      - `prometheus.prometheusSpec.tolerations`;
      - `kube-state-metrics.tolerations`.

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```yaml
      nodeSelector:
        addonNodes: dedicated
      ```

      Бұл nodeSelector-ді келесі өрістерге беріңіз:

      - `grafana.nodeSelector`;
      - `alertmanager.alertmanagerSpec.nodeSelector`;
      - `prometheusOperator.nodeSelector`;
      - `prometheusOperator.admissionWebhooks.patch.nodeSelector`;
      - `prometheus.prometheusSpec.nodeSelector`;
      - `kube-state-metrics.nodeSelector`.

      
      
      </tabpanel>
      </tabs>

      <warn>

      
      Дұрыс берілмеген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.
      

      </warn>

   1. **Установить аддон** түймесін басыңыз.

      Аддонның кластерге орнатылуы басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   </tabs>


1. (Опционалды) [Prometheus дискісінің өлшемін өзгертіңіз](#mk8s-install-advanced-monitoring-disk-change).
1. (Опционалды) [Grafana үшін құпиясөзді Kubernetes секретінен алыңыз](#mk8s-install-advanced-monitoring-get-password).
1. (Опционалды) [Grafana веб-интерфейсіне қосылыңыз](../../../../connect/addons-ui#mk8s-addons-ui-web-ui) Kube Prometheus Stack аддонының құрамына кіреді.

</tabpanel>
<tabpanel>



<info>


Жедел орнату кезінде аддонды баптау коды өңделмейді. Grafana веб-интерфейсіне кіру үшін тұрақты пароль бар Kubernetes құпиясы (secret) жасалады.

Егер бұл сізге сай болмаса, **стандартты орнатуды** немесе **бөлінген worker-түйіндерге орнатуды** орындаңыз.

</info>

1. Аддонды орнатыңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

   1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app/).
   1. Қажетті кластер орналасқан жобаны таңдаңыз.
   1. **Кластеры Kubernetes → Кластеры Kubernetes** бөліміне өтіңіз.
   1. Қажетті кластердің атауын басыңыз.
   1. **Аддоны** қойындысына өтіңіз.
   1. `kube-prometheus-stack` аддонының карточкасындағы **Установить** түймесін басып, **Установить аддон** түймесін басыңыз.
   1. (Қалауыңыз бойынша) Өңдеңіз:

      - қолданбаның атауын;
      - аддон орнатылатын namespace атауын;

   1. **Установить аддон** түймесін басыңыз.

      Аддонның кластерге орнатылуы басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   </tabs>


1. (Опционалды) [Prometheus дискісінің өлшемін өзгертіңіз](#mk8s-install-advanced-monitoring-disk-change).
1. (Опционалды) [Grafana үшін құпиясөзді Kubernetes секретінен алыңыз](#mk8s-install-advanced-monitoring-get-password).
1. (Опционалды) [Grafana веб-интерфейсіне қосылыңыз](../../../../connect/addons-ui#mk8s-addons-ui-web-ui) Kube Prometheus Stack аддонының құрамына кіреді.

</tabpanel>
</tabs>

## Орнату кезінде аддонды баптау кодын өңдеу {params[anchor=mk8s-install-advanced-monitoring-edit-code]}

Аддон кодын өңдеу стандартты орнату және бөлінген worker-түйіндерге орнату үшін қолданылады. Аддонды баптаудың толық коды өрістер сипаттамасымен бірге [GitHub](https://github.com/prometheus-community/helm-charts/blob/main/charts/kube-prometheus-stack/values.yaml) сайтында қолжетімді.

### Grafana веб-интерфейсі үшін уақытша парольді орнату {params[anchor=mk8s-install-advanced-monitoring-temp-password]}

Аддонды әдепкі параметрлермен орнатқанда Grafana веб-интерфейсіне кіру үшін тұрақты пароль бар Kubernetes құпиясы (secret) жасалады.

Сондай-ақ аддонды орнату кезінде пайдаланушының уақытша паролін көрсетуге болады. Бұл жағдайда Grafana веб-интерфейсіне алғашқы кіру осы парольмен орындалады, содан кейін оны өзгерту ұсынылады. Мұның үшін аддонды баптау кодындағы өрістің мәнін өзгертіңіз:

```yaml
grafana:
  adminPassword: "<УАҚЫТША_ПАРОЛЬ>"
```

Бұл өрістің мәні аддонды орнату кезінде ғана әрекет етеді. Егер оны орнатылған аддонда өзгертсеңіз, Kubernetes құпиясы жаңартылады, бірақ Grafana-ға кіру паролі өзгермейді: `admin` пайдаланушысы Grafana базасында PVC-де сақталады және жаңарту кезінде қайта жазыла бермейді. Бұл жағдайда құпиядағы пароль кіруге жарамауы мүмкін.

Орнатылған аддондағы парольді өзгерту үшін [жаңа парольді](#mk8s-install-advanced-monitoring-reset-password)` қалпына келтіру командасы арқылы беріңіз немесе Grafana PVC-сін жойып, [аддонды қайта орнатыңыз](#mk8s-install-advanced-monitoring-reinstall).

Кодты өңдегеннен кейін [аддонды орнатуды жалғастырыңыз](#mk8s-install-advanced-monitoring-install).

## Аддонмен қосымша әрекеттер {params[anchor=mk8s-install-advanced-monitoring-additional]}

### Prometheus дискісінің өлшемін өзгерту {params[anchor=mk8s-install-advanced-monitoring-disk-change]}

Prometheus дискісінде кластердің мониторинг деректері сақталады. Егер оларға орын жетіспесе немесе Prometheus дискісінің өнімділігін арттырғыңыз келсе, дискінің өлшемін ұлғайтыңыз.

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
</tablist>
<tabpanel>



1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app/).
1. Қажетті кластер орналасқан жобаны таңдаңыз.
1. **Кластеры Kubernetes → Кластеры Kubernetes** бөліміне өтіңіз.
1. Қажетті кластердің атауын басыңыз.
1. **Аддоны** қойындысына өтіңіз.
1. `kube-prometheus-stack` аддоны үшін ![](../../../../../../assets/more-icon.svg "inline") басып, **Изменить размер диска Prometheus** тармағын таңдаңыз.
1. Қажетті дискі өлшемін беріңіз. Операция тек ұлғайту бағытында ғана жұмыс істейді.
1. **Подтвердить** түймесін басыңыз.

</tabpanel>
</tabs>

### Grafana паролін Kubernetes құпиясынан алу {params[anchor=mk8s-install-advanced-monitoring-get-password]}

Егер аддон уақытша пароль көрсетілмей орнатылған болса, Grafana веб-интерфейсіне кіру паролінің мәнін Kubernetes құпиясынан алуға болады. Егер аддон орнатылғаннан кейін `grafana.adminPassword` мәні өзгертілген болса, құпиядағы пароль Grafana-ға кіру паролімен сәйкес келмеуі мүмкін.

<tabs>
<tablist>
<tab>Headlamp</tab>
<tab>kubectl</tab>
</tablist>
<tabpanel>



1. Егер орнатылған болса, Headlamp көмегімен [кластерге қосылыңыз](../../../../connect/headlamp#mk8s-headlamp).
1. **Конфигурация → Секреты** мәзір бөліміне өтіңіз.
1. Тізімнен Grafana құпиясын тауып, оның атауын басыңыз. 

   Құпия аддон орнатылған namespace-те орналасқан (әдепкі бойынша — `prometheus-monitoring`). Оның атауы қолданбаның атауы негізінде қалыптасады: `<ҚОЛДАНБА_АТАУЫ>-grafana`. Егер аддон жеке кабинет арқылы орнатылған және қолданбаның атауы автоматты түрде жасалған болса, құпияның атауы `addon-<ХЕШ>-grafana` түрінде болады.

1. **Данные** блогында көз белгісін басыңыз. 

   Пароль көрсетіледі.

</tabpanel>
<tabpanel>



1. `kubectl` көмегімен кластерге қосыла алатыныңызға [көз жеткізіңіз](../../../../connect/kubectl#mk8s-kubectl-check-connection).

1. Grafana құпиясының атауын анықтаңыз:

   ```console
   kubectl -n <NAMESPACE> get secret -l app.kubernetes.io/name=grafana
   ```

   Мұнда `<NAMESPACE>` — аддон орнатылған namespace. Әдепкі бойынша — `prometheus-monitoring`.

   Команданың шығысында Grafana құпиясының атауы болады. Ол қолданбаның атауы негізінде қалыптасады, мысалы `myapp-grafana`. Егер аддон жеке кабинет арқылы орнатылған және қолданбаның атауы автоматты түрде жасалған болса, атау `addon-a0b1c2d3f4-grafana` түрінде болады.

1. Kubernetes құпиясынан Grafana-ға кіру паролін алыңыз:

   <tabs>
   <tablist>
   <tab>Windows (PowerShell)</tab>
   <tab>Linux (bash)/macOS (zsh)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   $ENCODED = kubectl -n <NAMESPACE> get secret <GRAFANA_ҚУПИЯСЫНЫҢ_АТАУЫ> -o jsonpath='{.data.admin-password}'; `
   [System.Text.Encoding]::Utf8.GetString([System.Convert]::FromBase64String($ENCODED)) | Write-Output
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   kubectl -n <NAMESPACE> get secret <GRAFANA_ҚУПИЯСЫНЫҢ_АТАУЫ> -o jsonpath='{.data.admin-password}' | base64 --decode
   ```

   
   
   </tabpanel>
   </tabs>

   Мұнда:

   - `<NAMESPACE>` — аддон орнатылған namespace.
   - `<GRAFANA_ҚУПИЯСЫНЫҢ_АТАУЫ>` — алдыңғы команда шығысындағы құпияның атауы.

</tabpanel>
</tabs>

### Grafana паролін қалпына келтіру {params[anchor=mk8s-install-advanced-monitoring-reset-password]}

Егер Grafana веб-интерфейсіне кіру паролі жоғалған немесе жарамаса (мысалы, Kubernetes құпиясындағы пароль нақты парольмен сәйкес келмесе), жаңа пароль беруге болады.

1. Grafana подының атауын алыңыз:

   ```console
   kubectl -n <NAMESPACE> get pod -l app.kubernetes.io/name=grafana
   ```

   Мұнда `<NAMESPACE>` — аддон орнатылған namespace. Әдепкі бойынша — `prometheus-monitoring`.

1. Grafana подының ішінде команданы орындап, парольді қалпына келтіріңіз:

   ```console
   kubectl -n <NAMESPACE> exec <GRAFANA_ПОДЫНЫҢ_АТАУЫ> -- sh -c "grafana cli --debug admin reset-admin-password <ЖАҢА_ПАРОЛЬ>"
   ```

   Мұнда:

   - `<NAMESPACE>` — аддон орнатылған namespace.
   - `<GRAFANA_ПОДЫНЫҢ_АТАУЫ>` — алдыңғы команда шығысындағы подтың атауы.
   - `<ЖАҢА_ПАРОЛЬ>` — Grafana-ға кірудің жаңа паролі.

   Егер пароль сәтті қалпына келтірілсе, команда шығысында `Admin password changed successfully ✔` хабарламасы болады.

### Grafana PVC-сін жойып, аддонды қайта орнату {params[anchor=mk8s-install-advanced-monitoring-reinstall]}

Бұл әдіс Grafana паролін аддонды баптау кодындағы `grafana.adminPassword` өрісі арқылы беруге мүмкіндік береді.

<warn>


Grafana PVC-сімен бірге Grafana базасында сақталған деректер жойылады: пайдаланушылық дашбордтар, деректер көздері және веб-интерфейс арқылы енгізілген басқа баптаулар.

</warn>

1. `kube-prometheus-stack` аддонын [жойыңыз](../../manage-addons#mk8s-manage-addons-delete).
1. Grafana PVC-сінің қалғанын тексеріңіз:

   ```console
   kubectl -n <NAMESPACE> get pvc -l app.kubernetes.io/name=grafana
   ```

   Мұнда `<NAMESPACE>` — аддон орнатылған namespace. Әдепкі бойынша — `prometheus-monitoring`.

1. Егер PVC қалған болса, оны жойыңыз:

   ```console
   kubectl -n <NAMESPACE> delete pvc <GRAFANA_PVC_АТАУЫ>
   ```

   Мұнда:

   - `<NAMESPACE>` — аддон орнатылған namespace.
   - `<GRAFANA_PVC_АТАУЫ>` — алдыңғы команда шығысындағы PVC атауы.

1. Аддонды қайта орнатыңыз және баптау кодында [қажетті парольді беріңіз](#mk8s-install-advanced-monitoring-temp-password).