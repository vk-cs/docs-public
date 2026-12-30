# Argo CD пайдалану {params[number=1;position=prefix;anchor=mk8s-argo-cd]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Argo CD](../../concepts/addons-and-settings/addons#mk8s-addons-argo-cd) аддонын қолданбаларды Git-репозиторийден кластерге GitOps тәсілімен орналастыру үшін пайдаланыңыз: Argo CD репозиторийді бақылайды және кластерді манифестерде сипатталған күйге автоматты түрде келтіреді.

Төменде VK Cloud [Қосымшалар дүкенінен](/kz/applications-and-services/marketplace/concepts/about) GitLab CE қалай орналастыру, репозиторийді Argo CD-ге қалай қосу, демо-қолданба қалай жасау және Git-тегі өзгерістердің кластерде автоматты түрде қолданылатынын қалай тексеру көрсетілген. Қосымша, Kgateway көмегімен қолданбаны жалпыға қолжетімді мекенжай бойынша ашуға болады.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-argo-cd-prepare]}

1. Егер әлі жасалмаған болса, `kubectl` утилитасын [орнатып, баптаңыз](../../connect/kubectl#mk8s-kubectl).
1. Жобада кластердің бір түйіні мен GitLab CE бар ВМ үшін [квоталар](../../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) жеткілікті екеніне көз жеткізіңіз.
1. Интернетке қолжетімділігі бар желіні [жасаңыз](../../../../networks/vnet/instructions/net#vnet-net-add). Онда кластер мен GitLab CE орналастырылады. Мысал ретінде `argocd-net` желісі пайдаланылады.
1. Осы желі үшін жасалған қосалқы желіні қажетті параметрлерді көрсете отырып, [өңдеңіз](../../../../networks/vnet/instructions/net#vnet-net-subnet-edit). Осы мысалда:

   - қосалқы желі атауы: `argocd-subnet`;
   - жеке DNS: өшірілген.

## 1. Кластер жасаңыз және Argo CD аддонын орнатыңыз {params[number=1.2;position=prefix;anchor=mk8s-argo-cd-cluster]}

1. Келесі параметрлермен кластерді [жасаңыз](../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2):

   - **Kubernetes нұсқасы**: тізімдегі өзекті нұсқа.
   - **Желі**: бұрын жасалған `argocd-net` желісі және `argocd-subnet` қосалқы желісі.
   - Worker-түйіндер тобы:

     - **Node-түйіндердің түрі**: `STD3-4-8` үлгісі.
     - **Диск өлшемі**: 50 ГБ.
     - **Node түйіндерінің саны**: 1.
     - Қалған параметрлерді әдепкі күйінде қалдырыңыз.

1. Кластер жасалып болғанша күтіңіз.
1. Әдепкі параметрлермен [Argo CD аддонын орнатыңыз](../../instructions/addons/advanced-installation/install-advanced-argo-cd#mk8s-install-advanced-argo-cd):

   - атаулар кеңістігі: `argocd`;
   - веб-интерфейс сервисінің атауы: `argocd-server`.

1. `kubectl` көмегімен кластерге [қосылыңыз](../../connect/kubectl#mk8s-kubectl-check-connection).

## 2. GitLab CE орналастырыңыз {params[number=1.3;position=prefix;anchor=mk8s-argo-cd-gitlab]}

1. Қосымшалар дүкенінен келесі сервер және қолжетімділік параметрлерімен [GitLab CE сервисін орналастырыңыз](../../../../applications-and-services/marketplace/initial-configuration/gitlab-start#gitlab-start):

   1. **Сервер параметрлері** қадамында көрсетіңіз:

      - **Виртуалды машина түрі**: 4 vCPU және 16 ГБ жедел жады бар үлгі.
      - **Желі**: кластер орналасқан желі (бұл мысалда — `argocd-net`).
      - **Жүйелік диск түрі** және **Жүйелік диск өлшемі**: әдепкі мәндерді қалдырыңыз.
      - **Диск түрі**: қолжетімдінің кез келгені.
      - **Деректер дискінің өлшемі**: 50 ГБ.

   1. **Қолжетімділік** қадамында **Домен, сертификат және публичный адрес** опциясын қосулы қалдырыңыз.

      Осылайша GitLab CE домендік атау мен сенімді сертификат алады, ал Argo CD сертификаттарды қосымша баптамай-ақ репозиторийге қосыла алады.

1. Сервис статусы **Қосымшалар дүкені → Менің қызметтерім** бөлімінде **Активный** болып өзгергенше күтіңіз. Осыдан кейін поштаға қолжетімділік деректеріне арналған бір реттік сілтемесі бар хат келеді.

   <info>

   
   GitLab CE ВМ-ге қарағанда ұзағырақ іске қосылады: сервис белсендірілгеннен кейінгі алғашқы бірнеше минутта веб-интерфейс `502` қатесімен жауап беруі мүмкін.
   

   </info>

1. Хаттағы сілтеме бойынша өтіңіз. Ашылған бетте қолжетімділік деректері көрсетіледі:

   - `productURL` — GitLab CE веб-интерфейсінің мекенжайы;
   - `gitlabUser` және `gitlabPassword` — GitLab CE әкімшісінің логині мен құпиясөзі.

   Бұл деректерді сақтаңыз: олар GitLab CE-ге кіру және репозиторийді Argo CD-ге қосу үшін қажет болады. Қолжетімділік деректері жоғалған жағдайда жаңаларын [генерациялаңыз](../../../../applications-and-services/marketplace/instructions/pr-instance-manage#marketplace-pr-instance-manage-update-access).

1. Браузерде `productURL` ашыңыз және `gitlabUser` логинімен және `gitlabPassword` құпиясөзімен GitLab CE-ге кіріңіз.

## 3. Манифестері бар репозиторий жасаңыз {params[number=1.4;position=prefix;anchor=mk8s-argo-cd-repo]}

1. GitLab CE-де `infra` жеке жобасын жасаңыз.
1. `main` тармағына жобаға келесі құрылымы бар демо-қолданбаны қосыңыз:

   ```text
   infra/
   └── apps/
       └── demo/
           ├── kustomization.yaml
           ├── configmap.yaml
           ├── deployment.yaml
           └── service.yaml
   ```

1. `apps/demo/kustomization.yaml` файлын жасаңыз. Онда Argo CD қолданбаны құрастыратын манифестер тізімі берілген:

   ```yaml
   apiVersion: kustomize.config.k8s.io/v1beta1
   kind: Kustomization

   resources:
     - configmap.yaml
     - deployment.yaml
     - service.yaml
   ```

1. Қолданба беретін беті бар `apps/demo/configmap.yaml` файлын жасаңыз:

   ```yaml
   apiVersion: v1
   kind: ConfigMap
   metadata:
     name: demo-content
   data:
     index.html: |
       <!doctype html>
       <title>demo</title>
       <h1>demo v1</h1>
       <p>Deployed by Argo CD from GitLab CE.</p>
   ```

1. `apps/demo/deployment.yaml` файлын жасаңыз. Ол қолданбаның іске қосылуын сипаттайды: `ConfigMap` ішіндегі бет қосылған NGINX веб-серверімен екі pod:

   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: demo
     labels:
       app: demo
   spec:
     replicas: 2
     selector:
       matchLabels:
         app: demo
     template:
       metadata:
         labels:
           app: demo
       spec:
         containers:
           - name: demo
             image: nginxinc/nginx-unprivileged:1.27-alpine
             ports:
               - containerPort: 8080
             resources:
               requests:
                 cpu: 10m
                 memory: 16Mi
               limits:
                 cpu: 100m
                 memory: 64Mi
             volumeMounts:
               - name: content
                 mountPath: /usr/share/nginx/html
         volumes:
           - name: content
             configMap:
               name: demo-content
   ```

1. `apps/demo/service.yaml` файлын жасаңыз. Ол қолданбаның кластер ішіндегі мекенжайын анықтайды: сервис `80` портына келетін трафикті қабылдайды және оны `app: demo` белгісі бар pod-тарға `8080` портына береді:

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: demo
   spec:
     selector:
       app: demo
     ports:
       - name: http
         port: 80
         targetPort: 8080
   ```

1. Манифест файлдарын `main` тармағына коммит жасаңыз.

Нәтижесінде репозиторийде демо-қолданба сипатталады: екі репликасы бар `Deployment`, оған қолжетімділік үшін сервис және қолданба беретін беті бар `ConfigMap`.

## 4. Deploy-токен жасаңыз {params[number=1.5;position=prefix;anchor=mk8s-argo-cd-token]}

Argo CD жеке репозиторийді оқи алуы үшін, ол үшін тек оқуға арналған токен жасаңыз:

1. GitLab CE-дегі `infra` жобасында **Settings → Repository → Deploy tokens** бөліміне өтіп, **Add token** түймесін басыңыз.
1. Токен параметрлерін көрсетіңіз:

   - **Name**: `argocd`.
   - **Username**: `argocd`.
   - **Expiration date**: бос қалдырыңыз.
   - **Scopes**: тек `read_repository` таңдаңыз.

1. **Create deploy token** түймесін басып, токенді көшіріп алыңыз.

   <warn>

   
   Токен тек бір рет көрсетіледі. Оны келесі қадамдарда пайдалану үшін сақтаңыз.
   

   </warn>

## 5. Argo CD веб-интерфейсін ашыңыз {params[number=1.6;position=prefix;anchor=mk8s-argo-cd-ui]}

Төмендегі пәрмендер `argocd` атаулар кеңістігін және `argocd-server` сервисін пайдаланады. Егер аддонды орнату кезінде бұл мәндер өзгертілген болса, пәрмендерді түзетіңіз.

`argocd-server` сервисінің түрі — `ClusterIP`: ол тек кластер ішінде қолжетімді, ал Argo CD аддоны оны интернетте жарияламайды. Веб-интерфейсті ашу үшін `port-forward` пайдаланыңыз: ол сервис портын сіздің компьютеріңізге бағыттайды, ал интерфейс `localhost` мекенжайы бойынша қолжетімді болады.

1. Argo CD веб-интерфейсіне қолжетімділікті ашыңыз:

   ```console
   kubectl -n argocd port-forward svc/argocd-server 8080:443
   ```

   <warn>

   
   Бұл сессияны жаппаңыз, әйтпесе Argo CD веб-интерфейсіне қолжетімділік жоғалады.
   

   </warn>

1. Терминалдың бөлек сессиясында әкімші құпиясөзін алыңыз:

   ```console
   kubectl -n argocd get secret argocd-initial-admin-secret \
     -o jsonpath='{.data.password}' | base64 -d; echo
   ```

1. Браузерде `https://localhost:8080` ашыңыз және `admin` логинімен және алынған құпиясөзбен Argo CD-ге кіріңіз.

   Браузер Argo CD-тің өзі қол қойған сертификаты туралы ескертеді.

1. Бетке өтуді растаңыз.

1. Әкімші құпиясөзін өзгертіңіз. Ол үшін Argo CD веб-интерфейсінде **User Info** бөліміне өтіп, **Update Password** түймесін басыңыз.

## 6. Репозиторийді Argo CD-ге қосыңыз {params[number=1.7;position=prefix;anchor=mk8s-argo-cd-connect-repo]}

1. Репозиторийді келесі тәсілдердің бірімен қосыңыз:

   <tabs>
   <tablist>
   <tab>Argo CD веб-интерфейсі</tab>
   <tab>kubectl</tab>
   </tablist>
   <tabpanel>
   
   

   1. Argo CD веб-интерфейсінде **Settings → Repositories** бөліміне өтіп, **Connect Repo** түймесін басыңыз.
   1. **Choose your connection method** өрісінде `VIA HTTPS` таңдаңыз.
   1. Қосылу параметрлерін көрсетіңіз:

      - **Type**: `git`.
      - **Project**: `default`.
      - **Repository URL**: `<GITLAB_МЕКЕНЖАЙЫ>/<GITLAB_ЛОГИНІ>/infra.git`, мұнда `<GITLAB_МЕКЕНЖАЙЫ>` және `<GITLAB_ЛОГИНІ>` — бұрын сақталған `productURL` және `gitlabUser` мәндері.
      - **Username**: `argocd`.
      - **Password**: [бұрын жасалған deploy-токен](#mk8s-argo-cd-token).

   1. **Connect** түймесін басыңыз.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Репозиторийге қосылу параметрлері бар құпия жасаңыз:

      ```console
      kubectl -n argocd create secret generic repo-infra \
        --from-literal=type=git \
        --from-literal=url=<GITLAB_МЕКЕНЖАЙЫ>/<GITLAB_ЛОГИНІ>/infra.git \
        --from-literal=username=argocd \
        --from-literal=password='<DEPLOY-ТОКЕН>'
      ```

      Мұнда:

      - `<GITLAB_МЕКЕНЖАЙЫ>` және `<GITLAB_ЛОГИНІ>` — бұрын сақталған `productURL` және `gitlabUser` мәндері;
      - `<DEPLOY-ТОКЕН>` — [бұрын жасалған deploy-токен](#mk8s-argo-cd-token).

   1. Құпияға Argo CD құпияда репозиторий деректері бар екенін анықтайтын белгі қосыңыз:

      ```console
      kubectl -n argocd label secret repo-infra \
        argocd.argoproj.io/secret-type=repository
      ```

   
   
   </tabpanel>
   </tabs>

1. Argo CD веб-интерфейсінде **Settings → Repositories** бөлімінде репозиторий үшін `Successful` статусы көрсетілгеніне көз жеткізіңіз.

## 7. Argo CD-де қолданба жасаңыз {params[number=1.8;position=prefix;anchor=mk8s-argo-cd-app]}

1. Репозиторий мен кластерді байланыстыратын `Application` нысаны үшін `application.yaml` манифест файлын жасаңыз:

   ```yaml
   apiVersion: argoproj.io/v1alpha1
   kind: Application
   metadata:
     name: demo
     namespace: argocd
   spec:
     project: default
     destination:
       server: https://kubernetes.default.svc
       namespace: demo
     source:
       repoURL: <GITLAB_МЕКЕНЖАЙЫ>/<GITLAB_ЛОГИНІ>/infra.git
       path: apps/demo
       targetRevision: HEAD
     syncPolicy:
       automated:
         prune: true
         selfHeal: true
       syncOptions:
         - CreateNamespace=true
   ```

   Мұнда:

   - `<GITLAB_МЕКЕНЖАЙЫ>` және `<GITLAB_ЛОГИНІ>` — бұрын сақталған `productURL` және `gitlabUser` мәндері.
   - `automated` — қолмен іске қоспай, кластерді репозиториймен автоматты түрде синхрондау режимі.
   - `prune: true` — Git-тен жойылған нысандарды кластерден жою.
   - `selfHeal: true` — кластерде қолмен өзгерістер жасалған кезде Git-тегі күйге қайтару.
   - `CreateNamespace=true` — `demo` атаулар кеңістігін автоматты түрде жасау.

1. Жасалған манифесті кластерде қолданыңыз:

   ```console
   kubectl apply -f application.yaml
   ```

Нәтижесінде Argo CD репозиторийдің `apps/demo` каталогын бақылай бастайды және бірнеше минут ішінде кластерде онда сипатталған нысандарды жасайды.

## 8. Қолданбаның жұмысын тексеріңіз {params[number=1.9;position=prefix;anchor=mk8s-argo-cd-check]}

1. Қолданба күйін тексеріңіз:

   ```console
   kubectl -n argocd get application demo \
     -o custom-columns=SYNC:.status.sync.status,HEALTH:.status.health.status
   ```

   Шығыста `Synced` және `Healthy` статустары болуы керек. Пәрмен шығысының мысалы:

   ```text
   SYNC     HEALTH
   Synced   Healthy
   ```

1. `demo` атаулар кеңістігінде қолданба нысандары жасалғанына көз жеткізіңіз:

   ```console
   kubectl -n demo get all
   ```

   Шығыста аттары `demo-` деп басталатын екі pod және `demo` сервисі болуы керек.

1. Терминалдың бөлек сессиясында `port-forward` арқылы қолданбаға қолжетімділікті ашыңыз:

   ```console
   kubectl -n demo port-forward deploy/demo 8081:8080
   ```

   <info>

   
   `prune` функциясын әрі қарай тексеру кезінде `demo` сервисі кластерден жойылады. Сондықтан байланыс сервиспен бірге үзілмеуі үшін `port-forward` сервисте емес, `Deployment` үшін орындалады.
   

   </info>

1. Браузерде `http://localhost:8081` ашыңыз. `demo v1` беті көрсетілуі керек.

## 9. Git-пен автоматты синхрондауды тексеріңіз {params[number=1.10;position=prefix;anchor=mk8s-argo-cd-gitops]}

1. GitLab CE-де `apps/demo/configmap.yaml` файлын өңдеңіз:

   1. `demo v1` мәтінін `demo v2` деп ауыстырыңыз.
   1. Өзгерістерге коммит жасаңыз.

   Кластермен әрекеттер қажет емес: Argo CD өзгерісті бірнеше минут ішінде анықтайды.

1. Argo CD жаңа ревизияны анықтағанын тексеріңіз:

   ```console
   kubectl -n argocd get application demo \
     -o jsonpath='{.status.sync.revision}{"\n"}'
   ```

   Пәрмен жаңа коммиттің толық идентификаторын шығарады. Ол GitLab CE-дегі коммиттің қысқа идентификаторынан басталуы керек. Егер бұрынғы ревизия шығарылса, пәрменді кейінірек қайталаңыз.

   <info>

   
   Әдепкі бойынша Argo CD репозиторийді үш минут сайын сұрайды. Синхрондау коммиттен кейін бірден іске қосылуы үшін GitLab CE-ден Argo CD-ге вебхукты баптаңыз. Толығырақ [Argo CD ресми құжаттамасында](https://argo-cd.readthedocs.io/en/stable/operator-manual/webhook/).
   

   </info>

1. Бұрын іске қосылған `port-forward` ашық қалдырып, қолданба бетін сұратыңыз:

   ```console
   curl -s http://localhost:8081/ | grep -o 'demo v[0-9]'
   ```

   Том мазмұны жаңарғанда, пәрмен шығысында `demo v2` жолы болады. Том `ConfigMap`-тен қосылған, ал kubelet мұндай томның мазмұнын кідіріспен жаңартады, сондықтан өзгерістен кейінгі алғашқы минуттарда шығыста бұрынғы `demo v1` жолы болуы мүмкін. Бұл жағдайда күтіп, пәрменді кейінірек қайталаңыз.

1. Кластердің өздігінен қалпына келуін — `selfHeal` функциясын тексеріңіз. Реплика санын қолмен өзгертіңіз:

   ```console
   kubectl -n demo scale deploy/demo --replicas=5
   ```

   Argo CD реплика санын Git-тегі `2` мәніне қайтарады: бұл кластердегі өзгеріске жауап, ол репозиторийді сұрауға тәуелді емес.

1. Нысандарды жоюды — `prune` функциясын тексеріңіз:

   1. Репозиторийден `apps/demo/service.yaml` файлын және `apps/demo/kustomization.yaml` файлынан `- service.yaml` жолын жойып, өзгерістерге коммит жасаңыз.
      Бірнеше минут ішінде Argo CD `demo` сервисін кластерден жояды.
   1. Файл мен жолды репозиторийге қайтарып, өзгерістерге коммит жасаңыз. Бірнеше минут ішінде Argo CD `demo` сервисін қайтадан өзі жасайды.

## 10. (Опционалды) Kgateway көмегімен қолданбаны жалпыға қолжетімді мекенжай бойынша ашыңыз {params[number=1.11;position=prefix;anchor=mk8s-argo-cd-kgateway]}

Қолданбаны тұрақты мекенжай бойынша ашу үшін [Kgateway](../../concepts/addons-and-settings/addons#mk8s-addons-kgateway) аддонын орнатыңыз. Бағыттауды `Gateway` және `HTTPRoute` нысандары сипаттайды. Оларды демо-қолданбасы бар репозиторийге қосасыз, ал Argo CD оларды қалған манифестер сияқты қолданады.

<warn>


`Gateway` нысаны үшін [стандартты жүктеме теңгергіші](../../../../networks/balancing/concepts/about#balancing-load-balancer-types) және [Floating IP-мекенжайы](../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip) жасалады. Оларды пайдалану [тарифтеледі](../../../../networks/vnet/tariffication#vnet-tariffication).

</warn>

1. Егер әлі жасалмаған болса, [Kgateway аддонын орнатыңыз](../../instructions/addons/advanced-installation/install-advanced-kgateway#mk8s-install-advanced-kgateway).
1. Репозиторийде `apps/demo/gateway.yaml` файлын жасаңыз. Ол трафиктің кіру нүктесін сипаттайды: `Gateway` нысаны `80` портына HTTP-сұрауларды қабылдайды және өзіне тек сол атаулар кеңістігінен келетін маршруттарға рұқсат береді:

   ```yaml
   apiVersion: gateway.networking.k8s.io/v1
   kind: Gateway
   metadata:
     name: demo-gw
   spec:
     gatewayClassName: kgateway
     listeners:
       - name: http
         protocol: HTTP
         port: 80
         allowedRoutes:
           namespaces:
             from: Same
   ```

   Kgateway `Gateway` үшін бөлек `Deployment` нысандарын және сол атаумен сервис жасайды. Сондықтан `Gateway` атауы осы атаулар кеңістігіндегі бар сервистің атауымен сәйкес келмеуі керек, әйтпесе Kgateway мұндай сервистің түрін `LoadBalancer` деп өзгертіп, оны өзінің еншілес нысаны етеді.

1. Репозиторийде `apps/demo/httproute.yaml` файлын жасаңыз. Ол бағыттау ережесін анықтайды: `HTTPRoute` нысаны `demo-gw` атауы бар `Gateway` нысанына байланған және барлық сұрауларды `demo` сервисіне `80` портына береді:

   ```yaml
   apiVersion: gateway.networking.k8s.io/v1
   kind: HTTPRoute
   metadata:
     name: demo
   spec:
     parentRefs:
       - name: demo-gw
     rules:
       - matches:
           - path:
               type: PathPrefix
               value: /
         backendRefs:
           - name: demo
             port: 80
   ```

   `hostnames` өрісі көрсетілмеген, сондықтан маршрут `Host` кез келген мәні бар сұрауларды қабылдайды.

1. Argo CD оларды қолданбаны құрастыруға қосуы үшін, жаңа файлдарды `apps/demo/kustomization.yaml` файлының `resources` тізіміне қосыңыз:

   ```yaml
   resources:
     - configmap.yaml
     - deployment.yaml
     - service.yaml
     - gateway.yaml
     - httproute.yaml
   ```

1. Өзгерістерге коммит жасаңыз.
1. Жүктеме теңгергішінің сыртқы IP-мекенжайын алыңыз:

   ```console
   kubectl -n demo get svc demo-gw \
     -o jsonpath='{.status.loadBalancer.ingress[0].ip}{"\n"}'
   ```

   Argo CD `Gateway` және `HTTPRoute` нысандарын бірнеше минуттан кейін қолданады, ал теңгергіш мекенжайды бірден алмайды. Егер шығыс бос болса, пәрменді кейінірек қайталаңыз.

1. Алынған IP-мекенжайға тестілік сұрау жіберіңіз:

   ```console
   curl -s http://<IP-МЕКЕНЖАЙ>/ | grep -o 'demo v[0-9]'
   ```

   Мұнда `<IP-МЕКЕНЖАЙ>` — алдыңғы қадамда алынған сыртқы IP-мекенжай.

   Сәтті жауап қолданбаның жалпыға қолжетімді мекенжай бойынша қолжетімді екенін және `Gateway` мен `HTTPRoute` қоса алғанда, барлық нысандар кластерге Git-тен жеткізілгенін білдіреді.

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.12;position=prefix;anchor=mk8s-argo-cd-delete]}

Жұмыс істеп тұрған кластер тарифтеледі және есептеу ресурстарын тұтынады. Егер Argo CD аддонының жұмысын тексеру үшін жасалған ресурстар сізге енді қажет болмаса, оларды жойыңыз:

1. Argo CD қолданбасын жойыңыз:

   ```console
   kubectl -n argocd delete application demo
   ```

1. `demo` атаулар кеңістігін және онымен байланысты ресурстарды жойыңыз. Егер Kgateway-мен опционалды қадам орындалса, жасалған жүктеме теңгергіші және Floating IP-мекенжайы да жойылады:

   ```console
   kubectl delete namespace demo
   ```

1. Егер GitLab CE сервисі енді қажет болмаса, оны [жойыңыз](../../../../applications-and-services/marketplace/instructions/pr-instance-manage#marketplace-pr-instance-manage-delete).


1. [Тоқтатыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) жасалған кластерді, оны кейінірек пайдалану үшін, немесе [жойыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) оны біржола.

1. Егер `argocd-net` желісі енді қажет болмаса, оны [жойыңыз](../../../../networks/vnet/instructions/net#vnet-net-delete).
