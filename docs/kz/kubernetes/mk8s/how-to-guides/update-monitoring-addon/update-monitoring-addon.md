# Kube Prometheus Stack аддонын жаңарту {params[number=1;position=prefix;anchor=mk8s-update-monitoring-addon]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Managed Containers сервисінде жасайтын Kubernetes кластерлерінде [Kube Prometheus Stack](../../concepts/versions/components#mk8s-components) аддонының [бірнеше нұсқасы](../../concepts/addons-and-settings/addons#mk8s-addons-kube-prometheus-stack) қолжетімді. Бұл аддонды VK Cloud құралдарымен жаңарту қолжетімсіз, бірақ аддонды қолмен жаңартуға болады.

Kube Prometheus Stack аддонын `36.2.0` нұсқасынан `54.2.2` нұсқасына жаңарту үшін аддонның ағымдағы нұсқасын жойып, содан кейін жаңа нұсқасын орнату қажет. Сондықтан жаңарту процесі аддонның ағымдағы нұсқасының ортасын сақтап, кейін оны аддонның жаңа нұсқасымен қайта пайдалану үшін дайындауды қамтиды.

<warn>



Төменде аддон тек осы аддонға қатысты Kubernetes ресурстарын ғана қамтитын аттар кеңістігінде (мысалы, `kube-prometheus-stack`) орнатылған деп болжанады.

Егер аттар кеңістігінде басқа Kubernetes ресурстары да болса, командалар мен скриптті аддонға қатысы жоқ ресурстарға әсер етпейтіндей етіп түзетіңіз.

</warn>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-update-monitoring-addon-prepare]}

1. Егер Managed Containers сервисінде жаңарту қажет Kube Prometheus Stack аддоны бар бұрыннан бар Kubernetes кластері болса, бұл қадамды өткізіп жіберіңіз.

   Әйтпесе, аддонды жаңарту орындалатын тестілік кластер жасаңыз:

   1. [`1.26.5` нұсқасындағы Kubernetes кластерін жасаңыз](../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2).

      Кластерді жасау кезінде **Сыртқы IP тағайындау** опциясын таңдаңыз. Кластердің қалған параметрлерін өз қалауыңыз бойынша таңдаңыз.

   1. [Кластерге](../../instructions/addons/advanced-installation/install-advanced-monitoring#mk8s-install-advanced-monitoring) `36.2.0` нұсқасындағы Kube Prometheus Stack аддонын [орнатыңыз](../../instructions/addons/advanced-installation/install-advanced-monitoring#mk8s-install-advanced-monitoring).

      Аддонды **жылдам орнатуды** орындаңыз (аддон баптауының кодын өңдеусіз).

1. `kubectl` көмегімен кластерге қосыла алатыныңызға [көз жеткізіңіз](../../connect/kubectl#mk8s-kubectl).

   Қосылу үшін VK Cloud жеке кабинетінен жүктелген кластер конфигурациясы файлын (kubeconfig) пайдаланыңыз.

1. Аддонның қолжетімді және жұмыс істеп тұрғанын тексеріңіз. Ол үшін [Grafana веб-интерфейсіне қол жеткізіңіз](../../monitoring#mk8s-monitoring-connect-grafana).

   <warn>

   

   Grafana-ға кіру құпиясөзін, тіпті ол Kubernetes құпиясы түрінде сақталса да, жазып алыңыз. Аддонды жаңарту барысында аддон мен құпия орналасқан аттар кеңістігі барлық мазмұнымен бірге жойылады.

   

   </warn>

1. Егер утилита әлі орнатылмаған болса, Helm `3.0.0` немесе одан жоғары нұсқасын [орнатыңыз](../../install-tools/helm#mk8s-helm).

   Орнату үшін кластермен [үйлесімді](https://helm.sh/docs/topics/version_skew/) Helm нұсқасын таңдаңыз.

1. Кластер үшін kubeconfig-ті көрсететін орта айнымалысын орнатыңыз. Бұл аддонды жаңарту кезінде `kubectl` және `helm` құралдарымен жұмыс істеуді жеңілдетеді.

   kubeconfig файлдарыңызға дейінгі жол төмендегі мысалдан өзгеше болуы мүмкін.

   <tabs>
   <tablist>
   <tab>Linux (bash)/macOS (zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   export KUBECONFIG="/home/user/.kube/kubernetes-cluster-1234_kubeconfig.yaml"
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   $Env:KUBECONFIG="C:\Users\user\.kube\kubernetes-cluster-1234_kubeconfig.yaml"
   ```

   
   
   </tabpanel>
   </tabs>

## 1. Аддонды жаңарту үшін қажетті ақпаратты алыңыз {params[number=1.2;position=prefix;anchor=mk8s-update-monitoring-addon-get-info]}

1. [Аддон баптау кодын өңдеу режиміне өтіңіз](../../instructions/addons/manage-addons#mk8s-manage-addons).

   Аддонның баптау кодын өзгертпеңіз.

   Келесі мәліметтерді жазыңыз:

   - Қолданба атауы. Оны білу үшін команданы орындап, `NAME` бағанындағы атауын табыңыз:

     ```console
     helm list -n <НЕСІМ_КЕҢІСТІГІ>
     ```

     Егер аддон жеке кабинет арқылы орнатылған болса және қолданба атауы өзгертілмеген болса, ол `addon-<ХЕШ>` түрінде болады.
   - Несім кеңістігінің атауы (әдепкі бойынша `prometheus-monitoring`).
   - Аддонның толық баптау коды.

1. Осы қолданба мен несім кеңістігінің атауларын көрсететін орта айнымалыларын қойыңыз. Бұл аддонды жаңарту кезіндегі кейінгі жұмысты жеңілдетеді.

   Сіздің айнымалыларыңыздың мәндері төмендегі мысалдан ерекшеленуі мүмкін.

   <tabs>
   <tablist>
   <tab>Linux (bash)/macOS (zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   export CHART_NAME="<ҚОЛДАНБА_АТАУЫ>"
   export NAMESPACE="prometheus-monitoring"

   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   $CHART_NAME="<ҚОЛДАНБА_АТАУЫ>"
   $NAMESPACE="prometheus-monitoring"
   ```

   
   
   </tabpanel>
   </tabs>

1. Аддон пайдаланатын [Persistent Volume Claims (PVCs) және тұрақты томдар (persistent volumes, PVs)](../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs) туралы ақпаратты алыңыз. Олар жиналатын метрикаларды, сондай-ақ аддонның жұмысы үшін қажетті басқа деректерді сақтау үшін пайдаланылады.

   ```console
   kubectl -n $NAMESPACE get pvc
   ```

   Команда нәтижесінде PVCs (`NAME`) тізімі және оларға сәйкес PVs (`VOLUMES`) томдардың өлшемі (`CAPACITY`) көрсетіле отырып болады. Бұл ақпаратты жазыңыз, ол кейін қажет болады. Grafana үшін PVC атауы қолданба атауынан басталады (төмендегі мысалда — `kube-prometheus-stack`).

   <details>
   <summary>Команда нәтижесінің ішінара мысалы</summary>


   ```text
   NAME                                                                             STATUS   VOLUME                                     CAPACITY   ...
   alertmanager-prometheus-alertmanager-db-alertmanager-prometheus-alertmanager-0   Bound    pvc-XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX   1Gi        ...
   kube-prometheus-stack-grafana                                                    Bound    pvc-YYYYYYYY-YYYY-YYYY-YYYY-YYYYYYYYYYYY   1Gi        ...
   prometheus-prometheus-prometheus-db-prometheus-prometheus-prometheus-0           Bound    pvc-ZZZZZZZZ-ZZZZ-ZZZZ-ZZZZ-ZZZZZZZZZZZZ   10Gi       ... 
   ```

   
   </details>

## 2. Аддон ортасын жаңартуға дайындаңыз {params[number=1.3;position=prefix;anchor=mk8s-update-monitoring-addon-prepare-env]}

Егер сақтау класына қатысты өзгерістер аддонды баптау кодына енгізілмесе, әдепкі бойынша аддонға арналған томдар [босату саясатын](../../reference/pvs-and-pvcs#mk8s-pvs-and-pvcs) `Retain` қолдана отырып жасалады. Сондықтан аддонды жай ғана жойсаңыз, деректері бар тұрақты томдар жойылады. Бұл аддон жұмыс істеген уақыт ішінде жиналған метрикалардың, сондай-ақ аддонның жұмысына қажет басқа деректердің жоғалуына әкеледі.

Бұған қоса, аддон пайдаланатын келесі Kubernetes ресурстары да аддонның жаңа нұсқасын орнатуға кедергі келтіруі мүмкін:

- Аддонның жұмысына қажет Custom Resource Definitions (CRDs) жиынтығы.
- Аддонға тұрақты томдарды пайдалануға мүмкіндік беретін Persistent Volume Claims (PVCs) жиынтығы.

Аддонды жаңартпас бұрын, ол пайдаланатын тұрақты томдарды жойылудан қорғаңыз, сондай-ақ төменде келтірілген тәсілдердің бірімен аталған Kubernetes ресурстарын жойыңыз.
