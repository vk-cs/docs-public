# Использование Argo CD {params[number=1;position=prefix;anchor=mk8s-argo-cd]}

Используйте аддон [Argo CD](../../concepts/addons-and-settings/addons#mk8s-addons-argo-cd), чтобы разворачивать приложения в кластере из Git-репозитория по подходу GitOps: Argo CD отслеживает репозиторий и автоматически приводит кластер в состояние, описанное в манифестах.

Далее показано, как развернуть GitLab CE из [Магазина приложений](../../../../applications-and-services/marketplace/concepts/about#marketplace-about) VK Cloud, подключить репозиторий к Argo CD, создать демоприложение и проверить, что изменения в Git применяются в кластере автоматически. Дополнительно можно открыть приложение по публичному адресу с помощью Kgateway.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mk8s-argo-cd-prepare]}

1. [Установите и настройте](../../connect/kubectl#mk8s-kubectl) `kubectl`, если это еще не сделано.
1. Убедитесь, что в проекте достаточно [квот](../../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) для одного узла кластера и ВМ с GitLab CE.
1. [Создайте](../../../../networks/vnet/instructions/net#vnet-net-add) сеть с доступом в интернет. В ней будут размещены кластер и GitLab CE. Для примера используется сеть `argocd-net`.
1. [Отредактируйте](../../../../networks/vnet/instructions/net#vnet-net-subnet-edit) созданную для этой сети подсеть, указав необходимые параметры. В этом примере:

   - имя подсети: `argocd-subnet`;
   - приватный DNS: отключен.

## 1. Создайте кластер и установите аддон Argo CD {params[number=1.2;position=prefix;anchor=mk8s-argo-cd-cluster]}

1. [Создайте](../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) кластер со следующими параметрами:

   - **Версия Kubernetes**: актуальная из списка.
   - **Сеть**: сеть `argocd-net` и подсеть `argocd-subnet`, созданные ранее.
   - Группа worker-узлов:

     - **Тип Node-узлов**: шаблон `STD3-4-8`.
     - **Размер диска**: 50 ГБ.
     - **Количество узлов Node**: 1. 
     - Остальные параметры оставьте по умолчанию.

1. Дождитесь окончания создания кластера.
1. [Установите аддон Argo CD](../../instructions/addons/advanced-installation/install-advanced-argo-cd#mk8s-install-advanced-argo-cd) с параметрами по умолчанию:

   - пространство имен: `argocd`;
   - название сервиса веб-интерфейса: `argocd-server`.

1. [Подключитесь](../../connect/kubectl#mk8s-kubectl-check-connection) к кластеру при помощи `kubectl`.

## 2. Разверните GitLab CE {params[number=1.3;position=prefix;anchor=mk8s-argo-cd-gitlab]}

1. [Разверните сервис GitLab CE](../../../../applications-and-services/marketplace/initial-configuration/gitlab-start#gitlab-start) из Магазина приложений со следующими параметрами сервера и доступа:

   1. На шаге **Параметры сервера** укажите:

      - **Тип виртуальной машины**: шаблон с 4 vCPU и 16 ГБ оперативной памяти.
      - **Сеть**: сеть, в которой находится кластер (в этом примере — `argocd-net`).
      - **Тип системного диска** и **Размер системного диска**: оставьте значения по умолчанию.
      - **Тип диска**: любой из доступных.
      - **Размер диска данных**: 50 ГБ.

   1. На шаге **Доступ** оставьте включенной опцию **Домен, сертификат и публичный адрес**.

      Так GitLab CE получит доменное имя и доверенный сертификат, и Argo CD сможет подключиться к репозиторию без дополнительной настройки сертификатов.

1. Дождитесь, пока статус сервиса в разделе **Магазин приложений → Мои сервисы** сменится на **Активный**. После этого на почту придет письмо с одноразовой ссылкой на данные для доступа.

   <info>

   
   GitLab CE запускается дольше, чем ВМ: первые несколько минут после активации сервиса веб-интерфейс может отвечать ошибкой `502`.
   

   </info>

1. Перейдите по ссылке из письма. На открывшейся странице отображаются данные для доступа:

   - `productURL` — адрес веб-интерфейса GitLab CE;
   - `gitlabUser` и `gitlabPassword` — логин и пароль администратора GitLab CE.

   Сохраните эти данные: они понадобятся для входа в GitLab CE и для подключения репозитория к Argo CD. Если данные для доступа утрачены, [сгенерируйте](../../../../applications-and-services/marketplace/instructions/pr-instance-manage#marketplace-pr-instance-manage-update-access) новые.

1. Откройте `productURL` в браузере и войдите в GitLab CE с логином `gitlabUser` и паролем `gitlabPassword`.

## 3. Создайте репозиторий с манифестами {params[number=1.4;position=prefix;anchor=mk8s-argo-cd-repo]}

1. В GitLab CE создайте приватный проект `infra`.
1. В ветке `main` добавьте в проект демоприложение со следующей структурой:

   ```text
   infra/
   └── apps/
       └── demo/
           ├── kustomization.yaml
           ├── configmap.yaml
           ├── deployment.yaml
           └── service.yaml
   ```

1. Создайте файл `apps/demo/kustomization.yaml`. В нем перечислены манифесты, из которых Argo CD соберет приложение:

   ```yaml
   apiVersion: kustomize.config.k8s.io/v1beta1
   kind: Kustomization

   resources:
     - configmap.yaml
     - deployment.yaml
     - service.yaml
   ```

1. Создайте файл `apps/demo/configmap.yaml` со страницей, которую будет отдавать приложение:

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

1. Создайте файл `apps/demo/deployment.yaml`. Он описывает запуск приложения: два пода с веб-сервером NGINX, в которые подключена страница из `ConfigMap`:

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

1. Создайте файл `apps/demo/service.yaml`. Он задает адрес приложения внутри кластера: сервис принимает трафик на порт `80` и передает его подам с меткой `app: demo` на порт `8080`:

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

1. Сделайте коммит файлов манифестов в ветку `main`.

В результате в репозитории будет описано демоприложение: `Deployment` с двумя репликами, сервис для доступа к нему и `ConfigMap` со страницей, которую приложение будет отдавать.

## 4. Создайте deploy-токен {params[number=1.5;position=prefix;anchor=mk8s-argo-cd-token]}

Чтобы Argo CD мог читать приватный репозиторий, создайте для него токен только на чтение:

1. В проекте `infra` в GitLab CE перейдите в раздел **Settings → Repository → Deploy tokens** и нажмите кнопку **Add token**.
1. Укажите параметры токена:

   - **Name**: `argocd`.
   - **Username**: `argocd`.
   - **Expiration date**: оставьте пустым.
   - **Scopes**: выберите только `read_repository`.

1. Нажмите кнопку **Create deploy token** и скопируйте токен.

   <warn>

   
   Токен отображается только один раз. Сохраните его, чтобы использовать на следующих шагах.
   

   </warn>

## 5. Откройте веб-интерфейс Argo CD {params[number=1.6;position=prefix;anchor=mk8s-argo-cd-ui]}

Команды ниже используют пространство имен `argocd` и сервис `argocd-server`. Если при установке аддона эти значения были изменены, скорректируйте команды.

Сервис `argocd-server` имеет тип `ClusterIP`: он доступен только внутри кластера, и аддон Argo CD не публикует его в интернете. Чтобы открыть веб-интерфейс, используйте `port-forward`: он пробросит порт сервиса на ваш компьютер, и интерфейс будет доступен по адресу `localhost`.

1. Откройте доступ к веб-интерфейсу Argo CD:

   ```console
   kubectl -n argocd port-forward svc/argocd-server 8080:443
   ```

   <warn>

   
   Не закрывайте эту сессию, иначе доступ к веб-интерфейсу Argo CD пропадет.
   

   </warn>

1. В отдельной сессии терминала получите пароль администратора:

   ```console
   kubectl -n argocd get secret argocd-initial-admin-secret \
     -o jsonpath='{.data.password}' | base64 -d; echo
   ```

1. Откройте в браузере `https://localhost:8080` и войдите в Argo CD с логином `admin` и полученным паролем.

   Браузер предупредит о самоподписанном сертификате Argo CD. 

1. Подтвердите переход на страницу.

1. Смените пароль администратора. Для этого в веб-интерфейсе Argo CD перейдите в раздел **User Info** и нажмите кнопку **Update Password**.

## 6. Подключите репозиторий к Argo CD {params[number=1.7;position=prefix;anchor=mk8s-argo-cd-connect-repo]}

1. Подключите репозиторий одним из способов:

   <tabs>
   <tablist>
   <tab>Веб-интерфейс Argo CD</tab>
   <tab>kubectl</tab>
   </tablist>
   <tabpanel>
   
   

   1. В веб-интерфейсе Argo CD перейдите в раздел **Settings → Repositories** и нажмите кнопку **Connect Repo**.
   1. В поле **Choose your connection method** выберите `VIA HTTPS`.
   1. Укажите параметры подключения:

      - **Type**: `git`.
      - **Project**: `default`.
      - **Repository URL**: `<АДРЕС_GITLAB>/<ЛОГИН_GITLAB>/infra.git`, где `<АДРЕС_GITLAB>` и `<ЛОГИН_GITLAB>` — значения `productURL` и `gitlabUser`, сохраненные ранее.
      - **Username**: `argocd`.
      - **Password**: [deploy-токен, созданный ранее](#mk8s-argo-cd-token).

   1. Нажмите кнопку **Connect**.

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Создайте секрет с параметрами подключения к репозиторию:

      ```console
      kubectl -n argocd create secret generic repo-infra \
        --from-literal=type=git \
        --from-literal=url=<АДРЕС_GITLAB>/<ЛОГИН_GITLAB>/infra.git \
        --from-literal=username=argocd \
        --from-literal=password='<DEPLOY-ТОКЕН>'
      ```

      Здесь:

      - `<АДРЕС_GITLAB>` и `<ЛОГИН_GITLAB>` — значения `productURL` и `gitlabUser`, сохраненные ранее;
      - `<DEPLOY-ТОКЕН>` — [deploy-токен, созданный ранее](#mk8s-argo-cd-token).

   1. Добавьте секрету метку, по которой Argo CD определяет, что секрет содержит данные репозитория:

      ```console
      kubectl -n argocd label secret repo-infra \
        argocd.argoproj.io/secret-type=repository
      ```

   
   
   </tabpanel>
   </tabs>

1. Убедитесь, что в веб-интерфейсе Argo CD в разделе **Settings → Repositories** у репозитория отображается статус `Successful`.

## 7. Создайте приложение в Argo CD {params[number=1.8;position=prefix;anchor=mk8s-argo-cd-app]}

1. Создайте файл манифеста `application.yaml` для объекта `Application`, который связывает репозиторий и кластер:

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
       repoURL: <АДРЕС_GITLAB>/<ЛОГИН_GITLAB>/infra.git
       path: apps/demo
       targetRevision: HEAD
     syncPolicy:
       automated:
         prune: true
         selfHeal: true
       syncOptions:
         - CreateNamespace=true
   ```

   Здесь:

   - `<АДРЕС_GITLAB>` и `<ЛОГИН_GITLAB>` — значения `productURL` и `gitlabUser`, сохраненные ранее.
   - `automated` — режим автоматической синхронизации кластера с репозиторием, без ручного запуска.
   - `prune: true` — удаление из кластера объектов, которые удалены из Git.
   - `selfHeal: true` — возврат к состоянию из Git при ручных изменениях в кластере.
   - `CreateNamespace=true` — автоматическое создание пространства имен `demo`.

1. Примените созданный манифест в кластере:

   ```console
   kubectl apply -f application.yaml
   ```

В результате Argo CD начнет следить за каталогом `apps/demo` репозитория и в течение нескольких минут создаст в кластере описанные в нем объекты.

## 8. Проверьте работу приложения {params[number=1.9;position=prefix;anchor=mk8s-argo-cd-check]}

1. Проверьте состояние приложения:

   ```console
   kubectl -n argocd get application demo \
     -o custom-columns=SYNC:.status.sync.status,HEALTH:.status.health.status
   ```

   В выводе должны быть статусы `Synced` и `Healthy`. Пример вывода команды:

   ```text
   SYNC     HEALTH
   Synced   Healthy
   ```

1. Убедитесь, что в пространстве имен `demo` созданы объекты приложения:

   ```console
   kubectl -n demo get all
   ```

   В выводе должны быть два пода, имена которых начинаются с `demo-`, и сервис `demo`.

1. Откройте доступ к приложению через `port-forward` в отдельном терминале:

   ```console
   kubectl -n demo port-forward deploy/demo 8081:8080
   ```

   <info>

   
   При дальнейшей проверке функции `prune` сервис `demo` будет удален из кластера. Поэтому чтобы соединение не оборвалось вместе с сервисом, `port-forward` выполняется на `Deployment`, а не на сервис.
   

   </info>

1. Откройте в браузере `http://localhost:8081`. Должна отобразиться страница `demo v1`.

## 9. Проверьте автоматическую синхронизацию с Git {params[number=1.10;position=prefix;anchor=mk8s-argo-cd-gitops]}

1. В GitLab CE отредактируйте файл `apps/demo/configmap.yaml`: 

   1. Замените `demo v1` на `demo v2`.
   1. Сделайте коммит изменений.

   Действий с кластером не требуется: Argo CD обнаружит изменение в течение нескольких минут.

1. Проверьте, что Argo CD обнаружил новую ревизию:

   ```console
   kubectl -n argocd get application demo \
     -o jsonpath='{.status.sync.revision}{"\n"}'
   ```

   Команда выведет полный идентификатор нового коммита. Он должен начинаться с короткого идентификатора коммита в GitLab CE. Если выводится прежняя ревизия, повторите команду позже.

   <info>

   
   По умолчанию Argo CD опрашивает репозиторий раз в три минуты. Чтобы синхронизация запускалась сразу после коммита, настройте вебхук из GitLab CE в Argo CD. Подробнее в [официальной документации Argo CD](https://argo-cd.readthedocs.io/en/stable/operator-manual/webhook/).
   

   </info>

1. Оставьте открытым `port-forward`, запущенный ранее, и запросите страницу приложения:

   ```console
   curl -s http://localhost:8081/ | grep -o 'demo v[0-9]'
   ```

   Когда содержимое тома обновится, в выводе команды будет строка `demo v2`. Том подключен из `ConfigMap`, а kubelet обновляет содержимое такого тома с задержкой, поэтому в первые минуты после изменения в выводе может быть прежняя строка `demo v1`. В этом случае подождите и повторите команду позже.

1. Проверьте самовосстановление кластера — функция `selfHeal`. Измените количество реплик вручную:

   ```console
   kubectl -n demo scale deploy/demo --replicas=5
   ```

   Argo CD вернет количество реплик к значению `2` из Git: это реакция на изменение в кластере, она не зависит от опроса репозитория.

1. Проверьте удаление объектов — функция `prune`:

   1. Удалите из репозитория файл `apps/demo/service.yaml` и строку `- service.yaml` из `apps/demo/kustomization.yaml`, затем сделайте коммит изменений.
      В течение нескольких минут Argo CD удалит сервис `demo` из кластера.
   1. Верните файл и строку в репозиторий и сделайте коммит изменений. В течение нескольких минут Argo CD сам создаст сервис `demo` заново.

## 10. (Опционально) Откройте приложение по публичному адресу с помощью Kgateway {params[number=1.11;position=prefix;anchor=mk8s-argo-cd-kgateway]}

Чтобы открыть приложение по постоянному адресу, установите аддон [Kgateway](../../concepts/addons-and-settings/addons#mk8s-addons-kgateway). Маршрутизацию описывают объекты `Gateway` и `HTTPRoute`. Вы добавите их в репозиторий с демоприложением, и Argo CD применит их так же, как остальные манифесты.

<warn>


Для объекта `Gateway` будут созданы [стандартный балансировщик нагрузки](../../../../networks/balancing/concepts/about#balancing-load-balancer-types) и [Floating IP-адрес](../../../../networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip). Их использование [тарифицируется](../../../../networks/vnet/tariffication#vnet-tariffication).

</warn>

1. [Установите аддон Kgateway](../../instructions/addons/advanced-installation/install-advanced-kgateway#mk8s-install-advanced-kgateway), если это еще не сделано.
1. Создайте в репозитории файл `apps/demo/gateway.yaml`. Он описывает точку входа для трафика: объект `Gateway` принимает HTTP-запросы на порт `80` и допускает к себе только маршруты из того же пространства имен:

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

   Kgateway создает для `Gateway` отдельные объекты `Deployment` и сервис с тем же именем. Поэтому имя `Gateway` не должно совпадать с именем существующего сервиса в этом пространстве имен, иначе Kgateway изменит тип такого сервиса на `LoadBalancer` и сделает его своим дочерним объектом.

1. Создайте в репозитории файл `apps/demo/httproute.yaml`. Он задает правило маршрутизации: объект `HTTPRoute` привязан к объекту `Gateway` с именем `demo-gw` и передает все запросы сервису `demo` на порт `80`:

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

   Поле `hostnames` не задано, поэтому маршрут принимает запросы с любым значением `Host`.

1. Добавьте новые файлы в список `resources` файла `apps/demo/kustomization.yaml`, чтобы Argo CD включил их в сборку приложения:

   ```yaml
   resources:
     - configmap.yaml
     - deployment.yaml
     - service.yaml
     - gateway.yaml
     - httproute.yaml
   ```

1. Сделайте коммит изменений.
1. Получите внешний IP-адрес балансировщика нагрузки:

   ```console
   kubectl -n demo get svc demo-gw \
     -o jsonpath='{.status.loadBalancer.ingress[0].ip}{"\n"}'
   ```

   Argo CD применит объекты `Gateway` и `HTTPRoute` через несколько минут, а балансировщик получит адрес не сразу. Если в выводе пусто, повторите команду позже.

1. Отправьте тестовый запрос на полученный IP-адрес:

   ```console
   curl -s http://<IP-АДРЕС>/ | grep -o 'demo v[0-9]'
   ```

   Здесь `<IP-АДРЕС>` — внешний IP-адрес, полученный на предыдущем шаге.

   Успешный ответ означает, что приложение доступно по публичному адресу, а все объекты, включая `Gateway` и `HTTPRoute`, доставлены в кластер из Git.

## Удалите неиспользуемые ресурсы {params[number=1.12;position=prefix;anchor=mk8s-argo-cd-delete]}

Работающий кластер тарифицируется и потребляет вычислительные ресурсы. Если ресурсы, созданные для проверки работы аддона Argo CD, вам больше не нужны, удалите их:

1. Удалите приложение Argo CD:

   ```console
   kubectl -n argocd delete application demo
   ```

1. Удалите пространство имен `demo` и связанные с ним ресурсы. Если выполнялся опциональный шаг с Kgateway, будут также удалены созданные балансировщик нагрузки и Floating IP-адрес:

   ```console
   kubectl delete namespace demo
   ```

1. [Удалите](../../../../applications-and-services/marketplace/instructions/pr-instance-manage#marketplace-pr-instance-manage-delete) сервис GitLab CE, если он больше не нужен.


1. [Остановите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) созданный кластер, чтобы воспользоваться им позже, или [удалите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) его навсегда.
1. [Удалите](../../../../networks/vnet/instructions/net#vnet-net-delete) сеть `argocd-net`, если она больше не нужна.
