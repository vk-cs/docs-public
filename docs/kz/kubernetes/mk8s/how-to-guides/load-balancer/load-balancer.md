# Жүктеме теңгергіштерін пайдалану {params[number=1;position=prefix;anchor=mk8s-load-balancer]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

`spec.type: LoadBalancer` түріндегі барлық Kubernetes сервистері үшін VK Cloud платформасы берілген мінез-құлыққа сәйкес келетін TCP жүктеме теңгергішін автоматты түрде жасай алады.

<warn>


Жаяту кезінде әр сервис үшін [стандартты жүктеме теңгергіші](../../../../networks/balancing/concepts/about#balancing-load-balancer-types) жасалады.

Жүктеме теңгергіштерін пайдалану [тарификацияланады](../../../../networks/vnet/tariffication#vnet-tariffication).

</warn>

Теңгергіш:

- Интернеттен қолжетімді жария IP мекенжайына немесе интернеттен қолжетімсіз жеке IP мекенжайына ие бола алады. IP мекенжайын теңгергішке қолмен немесе автоматты түрде тағайындауға болады.

- Қосылымдарды қолданба даналары арасында теңгерудің әртүрлі алгоритмдерін қолдана алады:

  - Репликаны кездейсоқ таңдау (әдепкі бойынша).

    Теңгергіш осылай жұмыс істейді, себебі Managed Containers кластерлеріндегі `kube-proxy` [`iptables`](../../concepts/addons-and-settings/settings#mk8s-settings-kube-proxy-mode) режимінде жұмыс істейді.
    Толығырақ [Kubernetes ресми құжаттамасында](https://kubernetes.io/docs/concepts/services-networking/service/#proxy-mode-iptables).

  - Репликаны нақты IP мекенжайына бекіту.

    Бұл жағдайда теңгергіш бірінші сұрау келген IP мекенжайына қолданбаның нақты бір репликасын бекітеді. Бұл реплика қолжетімді болып тұрғанша, осы мекенжайдан келетін барлық сұраулар соған жіберіледі.

- Тек белгілі бір IP мекенжайларынан қолжеткізуге рұқсат бере алады.

- [Аймақтық теңгергішті](../../concepts/network#mk8s-network-regional-loadbalancer) пайдалана отырып, бірнеше [қолжетімділік аймағында](../../../../start/concepts/architecture#architecture-az) бір мезгілде жұмыс істей алады.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-load-balancer-prepare]}


1. [Жасаңыз](/kz/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) Kubernetes кластерін өзекті нұсқада, егер бұл әлі жасалмаған болса.
1. [`kubectl` көмегімен кластерге қосыла алатыныңызға көз жеткізіңіз](../../connect/kubectl#mk8s-kubectl).

## 1. Қолданба жасаңыз {params[number=1.2;position=prefix;anchor=mk8s-load-balancer-create-app]}

Бұл қолданбаға сұрауларды жүктеме теңгергіші өңдейді. Теңгергіштің жұмысын көрсету үшін қолданба екі репликадан тұратын StatefulSet түрінде жайылады. Бұл жағдайда қолданбаның барлық подтары нөмірленеді, сондықтан теңгергіш сұрауды қай репликаға бағыттайтынын оңай анықтауға болады.

Осындай қолданбаны жасау үшін:

1. Манифест файлын жасаңыз:

   <details>
   <summary>coffee.yaml</summary>


   ```yaml
   apiVersion: apps/v1
   kind: StatefulSet
   metadata:
     name: coffee
   spec:
     serviceName: coffee 
     replicas: 2
     selector:
       matchLabels:
         app: coffee
     template:
       metadata:
         labels:
           app: coffee
       spec:
         containers:
         - name: coffee
           image: nginxdemos/nginx-hello:plain-text
           ports:
           - containerPort: 8080
   ```

   
   </details>

1. Манифест негізінде Kubernetes ресурс жасаңыз:

   ```console
   kubectl apply -f coffee.yaml
   ```

## 2. Жүктеме теңгергіштерін жасаңыз {params[number=1.3;position=prefix;anchor=mk8s-load-balancer-create-balancer]}

Жайылған `coffee` қолданбасына қызмет көрсететін әртүрлі мінез-құлықтағы бірнеше жүктеме теңгергішін жасаңыз.

Төмендегі қойындыларда теңгергіштерді жасаудың әртүрлі сценарийлері сипатталған:

- 1-сценарий — статикалық жария мекенжайды қолмен тағайындау және репликаны кездейсоқ таңдау.
- 2-сценарий — динамикалық жария мекенжайды автоматты түрде тағайындау және репликаны бекіту.
- 3-сценарий — динамикалық жария мекенжайды автоматты түрде тағайындау, репликаны кездейсоқ таңдау, қолжеткізуді шектеу.
- 4-сценарий — динамикалық жеке мекенжайды автоматты түрде тағайындау және репликаны кездейсоқ таңдау.
- 5-сценарий — [аймақтық теңгергіштерді](../../concepts/network#mk8s-network-regional-loadbalancer) пайдалану (яғни бірнеше қолжетімділік аймағындағы теңгергіштер).

<tabs>
<tablist>
<tab>1-сценарий</tab>
<tab>2-сценарий</tab>
<tab>3-сценарий</tab>
<tab>4-сценарий</tab>
<tab>5-сценарий</tab>
</tablist>
<tabpanel>



1. Теңгергішке тағайындау керек жария IP мекенжайын таңдаңыз немесе жаңасын жасаңыз. Мұны [VK Cloud жеке кабинетінде](../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-add) жасауға болады.

   IP мекенжайына ішкі IP мекенжайы байланыстырылмаған болуы керек.

1. `lb-static-public-ip.yaml` манифест файлын жасаңыз.

   `spec.loadBalancerIP` параметрінде таңдалған IP мекенжайын көрсетіңіз.

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: coffee-svc-public-static-ip
   spec:
     type: LoadBalancer
     loadBalancerIP: <ТАҢДАЛҒАН_IP_МЕКЕНЖАЙЫ>
     ports:
     - port: 80
       targetPort: 8080
       protocol: TCP
       name: http
     selector:
       app: coffee
   ```

1. Манифест негізінде Kubernetes ресурс жасаңыз:

   ```console
   kubectl apply -f lb-static-public-ip.yaml
   ```

1. Сервистің күйін келесі командамен мезгіл-мезгіл тексеріп отырыңыз:

   ```console
   kubectl get svc coffee-svc-public-static-ip
   ```

   Сервиске қолмен берілген статикалық жария IP мекенжайы тағайындалғанша күтіңіз: кестедегі `EXTERNAL-IP` бағанында `<pending>` орнына IP мекенжайы пайда болады.

</tabpanel>
<tabpanel>



1. `lb-session-affinity.yaml` манифест файлын жасаңыз.

   `spec.sessionAffinity` параметрінде `ClientIP` мәнін көрсетіңіз. Ол пайдаланушы сессиясын нақты бір репликаға бекітуге жауап береді.

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: coffee-svc-session-affinity
   spec:
     type: LoadBalancer
     sessionAffinity: ClientIP
     ports:
     - port: 80
       targetPort: 8080
       protocol: TCP
       name: http
     selector:
       app: coffee
   ```

1. Манифест негізінде Kubernetes ресурс жасаңыз:

   ```console
   kubectl apply -f lb-session-affinity.yaml
   ```

1. Сервистің күйін келесі командамен мезгіл-мезгіл тексеріп отырыңыз:

   ```console
   kubectl get svc coffee-svc-session-affinity
   ```

   Сервиске динамикалық жария IP мекенжайы автоматты түрде тағайындалғанша күтіңіз: кестедегі `EXTERNAL-IP` бағанында `<pending>` орнына IP мекенжайы пайда болады.

</tabpanel>
<tabpanel>



1. Қолданбаға қолжеткізуге рұқсат етілуі тиіс хост үшін жария IP мекенжайын анықтаңыз.

   Мысалы, келесі команданы орындаңыз:

   ```console
   curl icanhazip.com
   ```

1. `lb-restrict-access-by-ip.yaml` манифест файлын жасаңыз.

   `spec.loadBalancerSourceRanges` параметрінде рұқсат етілген қолжеткізу үшін `IP-мекенжай/префикс` форматындағы IP мекенжайларының тізімін көрсетіңіз. Басқа IP мекенжайларынан қолжеткізуге тыйым салынады.

   Алдыңғы қадамда алынған IP мекенжайын көрсетіңіз:

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: coffee-svc-restrict-access-by-ip
   spec:
     type: LoadBalancer
     loadBalancerSourceRanges: 
       - <ЖАРИЯ_IP_МЕКЕНЖАЙЫ>/32
     ports:
     - port: 80
       targetPort: 8080
       protocol: TCP
       name: http
     selector:
       app: coffee
   ```

1. Манифест негізінде Kubernetes ресурс жасаңыз:

   ```console
   kubectl apply -f lb-restrict-access-by-ip.yaml
   ```

1. Сервистің күйін келесі командамен мезгіл-мезгіл тексеріп отырыңыз:

   ```console
   kubectl get svc coffee-svc-restrict-access-by-ip
   ```

   Сервиске динамикалық жария IP мекенжайы автоматты түрде тағайындалғанша күтіңіз: кестедегі `EXTERNAL-IP` бағанында `<pending>` орнына IP мекенжайы пайда болады.

</tabpanel>
<tabpanel>



1. `lb-private-ip.yaml` манифест файлын жасаңыз.

   Сервис метадеректерінде `service.beta.kubernetes.io/openstack-internal-load-balancer: "true"` аннотациясын көрсетіңіз. Бұл аннотация жеке IP мекенжайы бар жүктеме теңгергішін жасауға жауап береді.

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: coffee-svc-private-ip
     annotations:
       service.beta.kubernetes.io/openstack-internal-load-balancer: "true"
   spec:
     type: LoadBalancer
     ports:
     - port: 80
       targetPort: 8080
       protocol: TCP
       name: http
     selector:
       app: coffee
   ```

1. Манифест негізінде Kubernetes ресурс жасаңыз:

   ```console
   kubectl apply -f lb-private-ip.yaml
   ```

1. Сервистің күйін келесі командамен мезгіл-мезгіл тексеріп отырыңыз:

   ```console
   kubectl get svc coffee-svc-private-ip
   ```

   Сервиске жеке IP мекенжайы тағайындалғанша күтіңіз: кестедегі `EXTERNAL-IP` бағанында `<pending>` орнына IP мекенжайы пайда болады.

</tabpanel>
<tabpanel>



<warn>


Аймақтық жүктеме теңгергіші тек [SDN Sprut-та](../../../../networks/vnet/concepts/sdn#vnet-sdn-sprut) жұмыс істейді.

</warn>

1. `lb-regional.yaml` манифест файлын жасаңыз.

   Сервис метадеректерінде қажетті [қолжетімділік аймақтарын](../../../../start/concepts/architecture#architecture-az) үтір арқылы көрсете отырып, `loadbalancer.openstack.org/availability-zones` аннотациясын көрсетіңіз (кемінде 2, көбі 3).

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: coffee-svc-regional
     annotations:
       loadbalancer.openstack.org/availability-zones: <ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ_1>,<ҚОЛЖЕТІМДІЛІК_АЙМАҒЫ_2>
   spec:
     type: LoadBalancer
     ports:
     - port: 80
       targetPort: 8080
       protocol: TCP
       name: http
     selector:
       app: coffee
   ```

1. Манифест негізінде Kubernetes ресурс жасаңыз:

   ```console
   kubectl apply -f lb-regional.yaml
   ```

   Нәтижесінде көрсетілген әрбір қолжетімділік аймағында біреуден [аймақтық жүктеме теңгергіштері](../../concepts/network#mk8s-network-regional-loadbalancer) жасалады. Олар аймақтардың бірі қолжетімсіз болған жағдайда да қолданбаның қолжетімді болып қалуы үшін қажет.

1. Сервистің күйін келесі командамен мезгіл-мезгіл тексеріп отырыңыз:

   ```console
   kubectl get svc coffee-svc-regional
   ```

   Сервиске [Anycast IP мекенжайы](../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-anycast-ip) автоматты түрде тағайындалғанша күтіңіз: кестедегі `EXTERNAL-IP` бағанында `<pending>` орнына IP мекенжайы пайда болады.

</tabpanel>
</tabs>

Сервистер мен жүктеме теңгергіштері туралы толығырақ [Kubernetes ресми құжаттамасында](https://kubernetes.io/docs/concepts/services-networking/).

## 3. Жүктеме теңгергіштерінің жұмысын тексеріңіз {params[number=1.4;position=prefix;anchor=mk8s-load-balancer-check]}

Төмендегі қойындыларда жүктеме теңгергіштерінің жұмысын тексерудің әртүрлі сценарийлері сипатталған:

- 1-сценарий — статикалық жария мекенжайы бар және репликаны кездейсоқ таңдайтын теңгергіш.
- 2-сценарий — динамикалық жария мекенжайы бар және репликаны бекітетін теңгергіш.
- 3-сценарий — динамикалық жария мекенжайы бар, репликаны кездейсоқ таңдайтын және қолжеткізуді шектейтін теңгергіш.
- 4-сценарий — динамикалық жеке мекенжайы бар және репликаны кездейсоқ таңдайтын теңгергіш.
- 5-сценарий — [аймақтық теңгергіштер](../../concepts/network#mk8s-network-regional-loadbalancer) (яғни бірнеше қолжетімділік аймағындағы теңгергіштер).

<tabs>
<tablist>
<tab>1-сценарий</tab>
<tab>2-сценарий</tab>
<tab>3-сценарий</tab>
<tab>4-сценарий</tab>
<tab>5-сценарий</tab>
</tablist>
<tabpanel>



1. Теңгергішке тағайындалған IP мекенжайын алыңыз:

   ```console
   kubectl get svc coffee-svc-public-static-ip
   ```

   Қажетті мекенжай кестедегі `EXTERNAL-IP` бағанында орналасқан.

1. Қолданбаға жүктеме теңгергіші арқылы бірнеше рет сұрау орындаңыз:
   ```console
   curl http://<теңгергіштің IP мекенжайы>
   ```

   Әртүрлі подтар жауап беруі мүмкін: `coffee-0` да, `coffee-1` де. Мұндай мінез-құлық теңгергіштің сұрауларды қолданбаның кездейсоқ репликаларына жіберетінін білдіреді.

</tabpanel>
<tabpanel>



1. Теңгергішке тағайындалған IP мекенжайын алыңыз:

   ```console
   kubectl get svc coffee-svc-session-affinity
   ```

   Қажетті мекенжай кестедегі `EXTERNAL-IP` бағанында орналасқан.

1. Қолданбаға жүктеме теңгергіші арқылы бірнеше рет сұрау орындаңыз:

   ```console
   curl http://<теңгергіштің IP мекенжайы>
   ```

   Барлық сұрауларға таңдалған бір под жауап береді: `coffee-0` немесе `coffee-1`. Мұндай мінез-құлық теңгергіштің нақты IP мекенжайынан келетін сұрауларды қолданбаның бір ғана репликасына жіберетінін білдіреді.

</tabpanel>
<tabpanel>



1. Теңгергішке тағайындалған IP мекенжайын алыңыз:

   ```console
   kubectl get svc coffee-svc-restrict-access-by-ip
   ```

   Қажетті мекенжай кестедегі `EXTERNAL-IP` бағанында орналасқан.

1. Қолданбаға жүктеме теңгергіші арқылы бірнеше рет сұрау орындаңыз (қолжеткізуге рұқсат етілген IP мекенжайынан):

   ```console
   curl http://<теңгергіштің IP мекенжайы>
   ```

   Әртүрлі подтар жауап беруі мүмкін: `coffee-0` да, `coffee-1` де. Мұндай мінез-құлық теңгергіштің сұрауларды қолданбаның кездейсоқ репликаларына жіберетінін білдіреді.

1. Басқа IP мекенжайы бар хосттан осындай сұрау орындап көріңіз. Сұрау сәтсіз аяқталады.

</tabpanel>
<tabpanel>



1. Теңгергішке тағайындалған IP мекенжайын алыңыз:

   ```console
   kubectl get svc coffee-svc-private-ip
   ```

   Қажетті мекенжай кестедегі `EXTERNAL-IP` бағанында орналасқан.

1. IP мекенжайы теңгергіш орналасқан сол ішкі желіде [Linux виртуалды машинасын жасаңыз](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create).

1. Осы виртуалды машинаға [SSH арқылы қосылыңыз](../../../../computing/iaas/instructions/vm/vm-connect/vm-connect-nix#iaas-vm-connect-nix).

1. Қолданбаға жүктеме теңгергіші арқылы бірнеше рет сұрау орындаңыз:
   ```console
   curl http://<теңгергіштің IP мекенжайы>
   ```

   Әртүрлі подтар жауап беруі мүмкін: `coffee-0` да, `coffee-1` де. Мұндай мінез-құлық теңгергіштің сұрауларды қолданбаның кездейсоқ репликаларына жіберетінін білдіреді.

</tabpanel>
<tabpanel>



1. Теңгергішке тағайындалған IP мекенжайын алыңыз:

   ```console
   kubectl get svc coffee-svc-regional
   ```

   Қажетті мекенжай кестедегі `EXTERNAL-IP` бағанында орналасқан.

1. Қолданбаға жүктеме теңгергіші арқылы бірнеше рет сұрау орындаңыз:

   ```console
   curl http://<ТЕҢГЕРГІШТІҢ_IP_МЕКЕНЖАЙЫ>
   ```

   Әртүрлі подтар жауап беруі мүмкін: `coffee-0` да, `coffee-1` де. Мұндай мінез-құлық теңгергіштің сұрауларды қолданбаның кездейсоқ репликаларына жіберетінін білдіреді.

   Қолданба аймақтық теңгергішке тағайындалған бір Anycast IP мекенжайы бойынша қолжетімді. Таңдалған аймақтардың бірі қолжетімсіз болса, трафик автоматты түрде басқа аймақтарға қайта бағытталады, ал қолданба жауап беруін жалғастырады. Толығырақ [Аймақтық жүктеме теңгергіштері](../../concepts/network#mk8s-network-regional-loadbalancer) бөлімінде.

</tabpanel>
</tabs>

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.5;position=prefix;anchor=mk8s-load-balancer-delete]}

Жұмыс істеп тұрған кластер тарификацияланады және есептеу ресурстарын тұтынады. Егер жүктеме теңгергіштерінің жұмысын тексеру үшін жасалған Kubernetes ресурстары сізге енді қажет болмаса, оларды жойыңыз:

1. Жасалған сервистер мен StatefulSet-ті жойыңыз:

   <warn>

   

   Сервистермен бірге оларға сәйкес келетін теңгергіштер де жойылады. Бұл процесс ұзақ уақыт алуы мүмкін.

   

   </warn>

   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   kubectl delete svc coffee-svc-public-static-ip
   kubectl delete svc coffee-svc-session-affinity
   kubectl delete svc coffee-svc-restrict-access-by-ip
   kubectl delete svc coffee-svc-private-ip
   kubectl delete svc coffee-svc-regional
   kubectl delete statefulset coffee

   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   kubectl delete svc coffee-svc-public-static-ip; `
   kubectl delete svc coffee-svc-session-affinity; `
   kubectl delete svc coffee-svc-restrict-access-by-ip; `
   kubectl delete svc coffee-svc-private-ip; `
   kubectl delete svc coffee-svc-regional; `
   kubectl delete statefulset coffee
   ```

   
   
   </tabpanel>
   </tabs>

1. `coffee-svc-public-static-ip` сервисіне тағайындалған статикалық жария IP мекенжайын [жойыңыз](../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-delete).

1. `coffee-svc-regional` сервисіне тағайындалған Anycast IP мекенжайын [жойыңыз](../../../../networks/vnet/instructions/ip/anycast-ip#vnet-anycast-ip-delete).


1. [Тоқтатыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) жасалған кластерді, оны кейінірек пайдалану үшін, немесе [жойыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) оны біржола.

