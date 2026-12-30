# Kubernetes Dashboard көмегімен кластерге қосылу {params[number=1;position=prefix;anchor=k8s-k8s-dashboard]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Kubernetes Dashboard — бұл Kubernetes кластерлеріне арналған әмбебап веб-интерфейс. Ол пайдаланушыларға кластердің өзін де, онда жұмыс істеп тұрған қолданбаларды да басқаруға мүмкіндік береді. Толығырақ [Kubernetes ресми құжаттамасында](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/).

Kubernetes Dashboard-қа қосылу тәсілі кластердің IP мекенжайына байланысты:

* Егер кластерге сыртқы IP мекенжайы тағайындалса, интернетке қолжетімділігі бар кез келген хосттан қосылуға болады.
* Егер кластерге тек ішкі IP мекенжайы тағайындалса, тек VK Cloud ішіндегі хосттан — кластермен бір ішкі желіде орналасқан виртуалды машинадан қосылуға болады.

Kubernetes Dashboard-қа қосылу үшін хостта браузер орнатылған болуы керек.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=k8s-k8s-dashboard-before-work]}

1. [Көз жеткізіңіз](../kubectl#k8s-kubectl-check-connection), `kubectl` көмегімен кластерге қосыла алатыныңызға.

1. Кластерге қосылу жоспарланып отырған хостта, егер `kauthproxy` утилитасы әлі орнатылмаған болса, оны орнатыңыз:

   1. [Релиздер бетінен](https://github.com/int128/kauthproxy/releases) қажетті нұсқадағы архивті жүктеп алыңыз:

      * Linux үшін: `kauthproxy_linux_....zip`;
      * macOS үшін: `kauthproxy_darwin_....zip`;
      * Windows үшін: `kauthproxy_windows_....zip`.

   1. Архивті ашыңыз.

   1. Орындалатын файлды `PATH` орта айнымалысында қамтылған директорияға, мысалы, мына жерге орналастырыңыз:

      * Linux/macOS үшін `/usr/local/bin`;
      * Windows үшін `C:\`.

## Кластерге қосылу {params[number=1.2;position=prefix;anchor=k8s-k8s-dashboard-connect-to-cluster]}

<tabs>
<tablist>
<tab>Kubernetes 1.23 және одан жоғары нұсқасы</tab>
<tab>Kubernetes 1.22 және одан төмен нұсқасы</tab>
</tablist>
<tabpanel>



1. Хостта терминалдың бөлек сессиясында мына пәрменді орындаңыз:

   ```console
   kauthproxy -n kubernetes-dashboard https://kubernetes-dashboard.svc
   ```

   <warn>

   

   Бұл терминал сессиясын жаппаңыз, әйтпесе Kubernetes Dashboard веб-интерфейсіне қолжетімділік жоғалады.

   

   </warn>

1. Егер ол kubeconfig конфигурация файлына жазылмаған болса, VK Cloud жеке кабинетінің құпиясөзін енгізіңіз.

   `kauthproxy` бұл құпиясөзді мезгіл-мезгіл қайта сұрап отырады.

   Браузер ашылады және сіз Kubernetes Dashboard веб-интерфейсіне бағытталасыз.

</tabpanel>
<tabpanel>



1. Secret алыңыз:

   1. Кластерге қосылатын пайдаланушы аккаунтымен VK Cloud [жеке кабинетіне](https://kz.cloud.vk.kz/app/) өтіңіз.
   1. Қажетті кластер орналасқан жобаны таңдаңыз.
   1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
   1. Қажетті кластер үшін ![](../../../../assets/more-icon.svg "inline") түймесін басып, **Kubernetes Dashboard-қа кіру үшін Secret алу** тармағын таңдаңыз.
   1. **Көшіру** түймесін басыңыз.

      Secret алмасу буферіне көшіріледі.

1. Хостта терминалдың бөлек сессиясында мына пәрменді орындаңыз:

   ```console
   kauthproxy -n kube-system https://kubernetes-dashboard.svc
   ```

   <warn>

   

   Бұл терминал сессиясын жаппаңыз, әйтпесе Kubernetes Dashboard веб-интерфейсіне қолжетімділік жоғалады.

   

   </warn>

   Браузер ашылады және сіз Kubernetes Dashboard авторизация бетіне бағытталасыз.

1. **Token** опциясын таңдап, бұрын көшірілген secret мәнін қойыңыз.

1. **Sign In** түймесін басыңыз.

   Kubernetes Dashboard веб-интерфейсі ашылады.

</tabpanel>
</tabs>
