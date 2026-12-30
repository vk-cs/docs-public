# Быстрый старт {params[number=1;position=prefix;anchor=mk8s-quick-start]}

Быстрый старт поможет вам начать работу с сервисом и познакомиться с его возможностями.

Пройдя все шаги быстрого старта, вы:

1. Создадите небольшой кластер Kubernetes.
1. Научитесь подключаться к нему.
1. Познакомитесь с Kubernetes и [аддонами для него](../concepts/addons-and-settings/addons#mk8s-addons):
   1. Подключите инструменты для управления и мониторинга.
   1. Загрузите Docker-образы в реестр Docker.
   1. Развернете простые приложения на основе загруженных образов, с возможностью использовать хранилище VK Object Storage.
   1. Предоставите доступ к развернутым приложениям с помощью Kgateway.
   1. Убедитесь, что эти приложения действительно работают.

<warn>


Работающий кластер Kubernetes потребляет вычислительные ресурсы.

После прохождения быстрого старта [остановите или удалите кластер](#mk8s-quick-start-delete-resources), если он вам больше не нужен.

</warn>

## 1. Создайте и настройте кластер

### 1.1. Создайте кластер

1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Выберите [проект](../../../tools-for-using-services/account/concepts/projects), где будет размещен кластер.
1. Перейдите в раздел **Кластеры Kubernetes** → **Кластеры Kubernetes**.
1. Если в выбранном проекте пока нет ни одного кластера, нажмите кнопку **Создать кластер**. Иначе нажмите кнопку **Добавить**.
1. Выберите опцию **Новое поколение** и нажмите кнопку **Продолжить**.

1. В блоке **Конфигурация** выберите последнюю из доступных версий Kubernetes.
1. Нажмите кнопку **Настроить** в блоке **Мастер узлы** и задайте:

   1. **Имя кластера:** например, `vk-cloud-k8s-quickstart`.
   1. **Тип кластера:** `Стандартный`.
   1. **Зона доступности:** `Москва (PA2)`.

      <info>

      
      Конфигурационные файлы для создания и настройки ресурсов в кластере рассчитаны на использование именно этой зоны.

      При выборе другой зоны скорректируйте конфигурационные файлы.
      

      </info>
   1. Другие настройки оставьте без изменений.

1. Нажмите кнопку **Настроить** в блоке **Сеть и настройки** и задайте:

   1. **Сеть:** `Создать новую сеть`.
   1. **Назначить внешний IP:** убедитесь, что эта опция выбрана.
   1. Другие настройки оставьте без изменений.

1. Нажмите кнопку **Настроить** в блоке **Группы узлов** и задайте:

   1. **Тип Node-узлов:** `STD3-4-4`.
   1. **Зона доступности:** `Москва (PA2)`.

      <info>

      
      Конфигурационные файлы для создания и настройки ресурсов в кластере рассчитаны на использование именно этой зоны.

      При выборе другой зоны скорректируйте конфигурационные файлы.
      

      </info>

   1. Другие настройки оставьте без изменений.

1. Нажмите кнопку **Создать**.

Дождитесь завершения создания кластера, этот процесс может занять длительное время.

### 1.2. Установите аддоны в кластер

<warn>


При установке аддона Docker Registry для него будет создан [стандартный балансировщик нагрузки](/ru/networks/balancing/concepts/about#balancing-load-balancer-types).

Использование балансировщика [тарифицируется](/ru/networks/vnet/tariffication).

</warn>

1. [Установите аддон](/ru/kubernetes/mk8s/instructions/addons/advanced-installation/install-advanced-registry) `docker-registry`.

   Запишите данные для доступа к реестру Docker.

1. [Установите аддон](/ru/kubernetes/mk8s/instructions/addons/advanced-installation/install-advanced-monitoring) `kube-prometheus-stack`.

   [Укажите](/ru/kubernetes/mk8s/instructions/addons/advanced-installation/install-advanced-monitoring#mk8s-install-advanced-monitoring-temp-password) пароль для доступа к веб-интерфейсу Grafana. Если не указать пароль, он будет сгенерирован автоматически и его нужно будет [получить](/ru/kubernetes/mk8s/instructions/addons/advanced-installation/install-advanced-monitoring#mk8s-install-advanced-monitoring-get-password) из секрета Kubernetes.

1. [Установите аддон](/ru/kubernetes/mk8s/instructions/addons/advanced-installation/install-advanced-kgateway) `kgateway` с параметрами по умолчанию.

Далее в командах и конфигурационных файлах для примера будут использоваться следующие значения. Замените их на актуальные для вас.

| Параметр                                                    | Значение                   |
| ----------------------------------------------------------- | -------------------------- |
| IP-адрес балансировщика нагрузки<br>для Kgateway            | `192.0.2.2`                |
| URL эндпоинта реестра Docker                                | `192.0.2.22:5000`          |
| Логин пользователя реестра Docker                           | `registry`                 |
| Пароль пользователя реестра Docker                          | `registry-password-123456` |
| Пароль пользователя `admin` для Grafana                     | `grafana-password-123456`  |

### 1.3. Настройте окружение для работы с кластером

Настройте хост, с которого вы будете работать с кластером.
Это может быть как реальный компьютер, так и виртуальная машина.

Установите на хост следующие инструменты:

- Браузер.
- Утилиту `kubectl`. Подробнее в разделе [Подключение к кластеру с помощью kubectl](/ru/kubernetes/mk8s/connect/kubectl#mk8s-kubectl-before-work) и [официальной документации](https://kubernetes.io/docs/tasks/tools/#kubectl).

  <warn>

  
  Загрузите версию `kubectl`, совпадающую с версией кластера, либо отличающуюся на одну минорную версию в любую сторону.

  Например, для кластера версии 1.32.1 подходит `kubectl` версий 1.31, 1.32 и 1.33.
  

  </warn>

- Утилиту `client-keystone-auth`. Подробнее в разделе [Подключение к кластеру с помощью kubectl](/ru/kubernetes/mk8s/connect/kubectl).
- Утилиту [curl](https://curl.se/download.html).
- [Docker Engine](https://docs.docker.com/engine/install/):
   - Для Windows и macOS: Docker Desktop.
   - Для Linux также рекомендуется Docker Desktop, однако вы можете установить и использовать Docker из командной строки.

## 2. Подключитесь к кластеру

1. Добавьте в личном кабинете роль **Администратор Kubernetes** для пользователя, от имени которого будет выполняться подключение к кластеру:

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится созданный ранее кластер.
   1. Перейдите в раздел **Управление доступами**.
   1. Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужного пользователя и выберите пункт **Редактировать**.
   1. Выберите роль **Администратор Kubernetes** из выпадающего списка.
   1. Сохраните изменения.

1. [Активируйте доступ по API](/ru/tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate) для этого пользователя.

1. Получите kubeconfig для кластера в [личном кабинете VK Cloud](https://msk.cloud.vk.ru/app/):

   1. Перейдите в раздел **Кластеры Kubernetes** → **Кластеры Kubernetes**.
   1. Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужного кластера и выберите пункт **Получить Kubeconfig для доступа к кластеру**.

1. Укажите путь к kubeconfig в переменной среды окружения `$KUBECONFIG`.  Переменная действует только в текущей сессии терминала.

   В приведенных ниже командах предполагается, что kubeconfig был загружен в директорию `~/Downloads` под именем `mycluster_kubeconfig.yaml`.

   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   export KUBECONFIG="$HOME/Downloads/mycluster_kubeconfig.yaml"
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   $env:KUBECONFIG = "$HOME\Downloads\mycluster_kubeconfig.yaml"
   ```

   
   
   </tabpanel>
   </tabs>

1. Проверьте, что `kubectl` может подключиться к кластеру:

   1. Выполните команду:

      ```console
      kubectl cluster-info
      ```

   1. Введите пароль пользователя от личного кабинета VK Cloud.

   Если кластер работает нормально и `kubectl` настроен на работу с ним, будет выведена похожая информация:

   ```text
   Kubernetes control plane is running at...
   CoreDNS is running at...

   To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
   ```

## 3. Получите доступ к средствам мониторинга кластера

В кластере был установлен аддон со [средствами мониторинга](/ru/kubernetes/mk8s/monitoring) на базе Prometheus и Grafana. 

1. Узнайте имя сервиса Grafana с помощью команды:

   ```console
   kubectl -n prometheus-monitoring get svc -l app.kubernetes.io/name=grafana
   ```

   В выводе команды будет имя сервиса Grafana в формате `<НАЗВАНИЕ_ПРИЛОЖЕНИЯ>-grafana`. Если название приложения было сгенерировано автоматически при установке через личный кабинет, имя сервиса будет иметь вид `addon-<ХЕШ>-grafana`, например, `addon-c01ea19419-grafana`.

1. Откройте доступ к Grafana извне через `port-forward`, используя имя сервиса:

   ```console
   kubectl -n prometheus-monitoring port-forward service/<ИМЯ_СЕРВИСА_GRAFANA> 8001:80
   ```

   <warn>

   
   - Не закрывайте эту сессию, иначе доступ к веб-интерфейсу Grafana пропадет.
   - Если порт `8001` уже используется другим приложением, скорректируйте команду, указав свободный порт.
   

   </warn>

1. Запустите веб-интерфейс Grafana:

   1. В браузере перейдите по URL `http://127.0.0.1:8001/`.
   1. Авторизуйтесь с помощью пары логин/пароль `admin`/`grafana-password-123456`.
   1. Если будет запрошена смена пароля, смените его.

1. Выберите в боковом меню **Dashboards → Browse** любой преднастроенный дашборд для получения информации о ресурсах кластера.

## 4. Загрузите нужные образы в реестр Docker {params[number=1.1;position=prefix;anchor=mk8s-quick-start-upload-to-registry]}

В кластере был установлен аддон [реестра Docker](/ru/kubernetes/mk8s/connect/docker-registry), в котором будут храниться Docker-образы.

<info>


Чтобы наиболее полно продемонстрировать возможности кластера, далее будет собран особый Docker-образ с веб-сервером NGINX.
Образ основан на plaintext-версии [демо-образа](https://github.com/nginxinc/NGINX-Demos/tree/master/nginx-hello-nonroot) от NGINX.

</info>

Чтобы поместить собственные образы в реестр Docker кластера:

1. Добавьте реестр Docker в список доверенных реестров:

   1. Добавьте в конфигурационный файл Docker `daemon.json` следующий параметр c URL эндпоинта реестра Docker:

      ```json
      {
        ...

        "insecure-registries": [
          "192.0.2.22:5000"
        ],

        ...
      }
      ```

      Расположение этого файла для разных инсталляций Docker Engine приведено в [официальной документации Docker](https://docs.docker.com/config/daemon/#configure-the-docker-daemon).

   1. Перезапустите Docker Engine.

      <tabs>
      <tablist>
      <tab>Linux</tab>
      <tab>Windows</tab>
      <tab>macOS</tab>
      </tablist>
      <tabpanel>
      
      

      Выполните одно из следующих действий:

      - Используйте одну из команд для перезапуска:

        ```console
        sudo systemd restart docker
        ```

        ```console
        sudo service docker restart
        ```

      - [Перезапустите Docker Engine](https://docs.docker.com/desktop/settings/linux/#docker-engine) из графического интерфейса Docker Desktop (если он установлен).

      
      
      </tabpanel>
      <tabpanel>
      
      

      [Перезапустите Docker Engine](https://docs.docker.com/desktop/settings/windows/#docker-engine) из графического интерфейса Docker Desktop.

      
      
      </tabpanel>
      <tabpanel>
      
      

      [Перезапустите Docker Engine](https://docs.docker.com/desktop/settings/mac/#docker-engine) из графического интерфейса Docker Desktop.

      
      
      </tabpanel>
      </tabs>

1. Соберите Docker-образ:

   1. Создайте директорию для файлов и перейдите в нее:

      <tabs>
      <tablist>
      <tab>Linux/macOS</tab>
      <tab>Windows</tab>
      </tablist>
      <tabpanel>
      
      

      ```console
      mkdir ~/image-build && cd ~/image-build
      ```

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      mkdir ~/image-build; cd ~/image-build
      ```

      
      
      </tabpanel>
      </tabs>

   1. Поместите в эту директорию следующие файлы:

      <details>
      <summary>Dockerfile</summary>


      ```ini
      FROM nginx:mainline-alpine

      RUN chmod -R a+w /var/cache/nginx/ \
              && touch /var/run/nginx.pid \
              && chmod a+w /var/run/nginx.pid \
              && rm /etc/nginx/conf.d/*

      COPY nginx-config.conf /etc/nginx/conf.d/
      USER nginx
      ```

      
      </details>

      <details>
      <summary>nginx-config.conf</summary>


      ```ini
      server {
          listen 8080;

          location / {

              set $k8s_pv "not present";

              if (-d /etc/nginx/k8s_demo_pv/) {
                set $k8s_pv "present";
              }

              default_type text/plain;
              expires -1;
              return 200 'Server address: $server_addr:$server_port\nServer name: $hostname\nDate: $time_local\nURI: $request_uri\nRequest ID: $request_id\nRemote address (Kgateway): $remote_addr\nX-Forwarded-For (Request source): $http_x_forwarded_for\n\nK8S Persistent Volume status: $k8s_pv\n';
          }
      }
      ```

      
      </details>

   1. Запустите сборку образа:

      ```console
      docker build . -t 192.0.2.22:5000/nginx-k8s-demo:latest
      ```

   Дождитесь завершения сборки образа.

1. Разместите собранный образ в реестре Docker:

   1. Выполните вход в реестр:

      ```console
      docker login 192.0.2.22:5000 --username registry --password registry-password-123456
      ```

   1. Запушьте образ в реестр:

      ```console
      docker push 192.0.2.22:5000/nginx-k8s-demo:latest
      ```

   1. Проверьте, что образ находится в реестре:

      ```console
      curl -k -X GET -u registry:registry-password-123456 https://192.0.2.22:5000/v2/_catalog
      ```

      Должна быть выведена похожая информация:

      ```text
      {"repositories":["nginx-k8s-demo"]}
      ```

   1. Создайте секрет Kubernetes, чтобы можно было получить доступ к загруженному образу из Kubernetes:

      ```console
      kubectl create secret docker-registry k8s-registry-creds --docker-server=192.0.2.22:5000 --docker-username=registry --docker-password=registry-password-123456
      ```

## 5. Разверните демоприложения

На основе загруженного в реестр Docker образа `nginx-k8s-demo` будет развернуто два приложения: `tea` и `coffee`.
Для каждого из приложений будут созданы:

- [Persistent Volume Claim](https://kubernetes.io/docs/concepts/storage/persistent-volumes/), чтобы внутрь приложения можно было монтировать тома с данными.
- [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/), в котором будут заданы:
   - Количество реплик.
   - Том для монтирования в под.
- [Service](https://kubernetes.io/docs/concepts/services-networking/service/) для обеспечения доступа к приложению. В дальнейшем Kgateway будет пересылать входящие запросы к этому Service.

Чтобы развернуть приложения:

1. Создайте директорию для файлов и перейдите в нее:

   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   mkdir ~/k8s-deployments && cd ~/k8s-deployments
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   mkdir ~/k8s-deployments; cd ~/k8s-deployments
   ```

   
   
   </tabpanel>
   </tabs>

1. Поместите в эту директорию следующие файлы:

   <details>
   <summary>deploy-coffee.yaml</summary>


   ```yaml
   kind: PersistentVolumeClaim
   apiVersion: v1
   metadata:
     name: k8s-demo-pvc-coffee
   spec:
     storageClassName: "csi-ceph-ssd-pa2"
     accessModes:
       - ReadWriteOnce
     resources:
       requests:
         storage: 1Gi

   ---
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: coffee
   spec:
     replicas: 3
     selector:
       matchLabels:
         app: coffee
     template:
       metadata:
         labels:
           app: coffee
       spec:
         volumes:
           - name: k8s-pv-coffee
             persistentVolumeClaim:
               claimName: k8s-demo-pvc-coffee
         imagePullSecrets:
           - name: k8s-registry-creds
         containers:
           - name: coffee
             image: 192.0.2.22:5000/nginx-k8s-demo:latest
             imagePullPolicy: Always
             ports:
               - containerPort: 8080
             volumeMounts:
               - name: k8s-pv-coffee
                 mountPath: /etc/nginx/k8s_demo_pv

   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: coffee-svc
   spec:
     ports:
       - port: 80
         targetPort: 8080
         protocol: TCP
         name: http
     selector:
       app: coffee
   ```

   
   </details>

   <details>
   <summary>deploy-tea.yaml</summary>


   ```yaml
   kind: PersistentVolumeClaim
   apiVersion: v1
   metadata:
     name: k8s-demo-pvc-tea
   spec:
     storageClassName: "csi-ceph-ssd-pa2"
     accessModes:
       - ReadWriteOnce
     resources:
       requests:
         storage: 1Gi

   ---
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: tea
   spec:
     replicas: 2
     selector:
       matchLabels:
         app: tea
     template:
       metadata:
         labels:
           app: tea
       spec:
         volumes:
           - name: k8s-pv-tea
             persistentVolumeClaim:
               claimName: k8s-demo-pvc-tea
         imagePullSecrets:
           - name: k8s-registry-creds
         containers:
           - name: tea
             image: 192.0.2.22:5000/nginx-k8s-demo:latest
             imagePullPolicy: Always
             ports:
               - containerPort: 8080
             volumeMounts:
               - name: k8s-pv-tea
                 mountPath: /etc/nginx/k8s_demo_pv

   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: tea-svc
   spec:
     ports:
       - port: 80
         targetPort: 8080
         protocol: TCP
         name: http
     selector:
       app: tea
   ```

   
   </details>

   <warn>

   
   Обратите внимание, что в конфигурационных файлах `deploy-coffee.yaml` и `deploy-tea.yaml` для Persistent Volume Claim указывается класс хранения, соответствующий зоне доступности узла (PA2), на котором планируется развернуть приложения.

   Попытка разместить на узле в одной зоне доступности приложение, к которому примонтирован том из другой зоны доступности, завершится неудачей.
   

   </warn>

1. Разверните приложения:

   ```console
   kubectl apply -f deploy-coffee.yaml -f deploy-tea.yaml
   ```

1. Проверьте корректность развертывания:

   <tabs>
   <tablist>
   <tab>Постоянных томов</tab>
   <tab>Рабочей нагрузки</tab>
   <tab>Сервисов</tab>
   </tablist>
   <tabpanel>
   
   

   Воспользуйтесь одним из способов:

   - `kubectl`: выполните команду.

     ```console
     kubectl get pv
     ```

   - Grafana: откройте дашборд **Kubernetes → Compute Resources → Persistent Volumes**.

   Будет видна информация о том, что присутствуют постоянные тома объемом 1 ГБ, созданные при помощи Persistent Volume Claim для deployments `tea` и `coffee`.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Воспользуйтесь одним из способов:

   - `kubectl`: выполните команду.

     ```console
     kubectl get deployment
     ```

   - Grafana: откройте дашборд **Kubernetes → Compute Resources → Namespace (Workloads)**.

   Будет видна информация о том, что есть deployment `coffee` из трех подов, и deployment `tea` из двух подов.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Воспользуйтесь одним из способов:

   В `kubectl` выполните команду:

     ```console
     kubectl get svc
     ```

   Будет видна информация о том, что есть два сервиса `coffee-svc` и `tea-svc` типа `ClusterIP`.

   
   
   </tabpanel>
   </tabs>

## 6. Настройте маршрутизацию для демоприложений

В кластере был установлен аддон [Kgateway](/ru/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-kgateway), позволяющий маршрутизировать входящие запросы пользователей к развернутым в кластере приложениям с помощью [Gateway API](https://gateway-api.sigs.k8s.io/).

<warn>


Для объекта Gateway будут созданы [стандартный балансировщик нагрузки](/ru/networks/balancing/concepts/about#balancing-load-balancer-types) и [Floating IP-адрес](/ru/networks/vnet/concepts/ips-and-inet#vnet-ips-and-inet-floating-ip).

Их использование [тарифицируется](/ru/networks/vnet/tariffication).

</warn>

Чтобы Kgateway маршрутизировал запросы к соответствующим ресурсам Service, через которые опубликованы демоприложения `tea` и `coffee`:

1. Поместите в директорию `~/k8s-deployments` следующие файлы:

   <details>
   <summary>deploy-gateway.yaml</summary>


   ```yaml
   apiVersion: gateway.networking.k8s.io/v1
   kind: Gateway
   metadata:
     name: cafe-gateway
   spec:
     gatewayClassName: kgateway
     listeners:
       - name: http
         protocol: HTTP
         port: 80
   ```

   
   </details>

   <details>
   <summary>deploy-httproute.yaml</summary>


   ```yaml
   apiVersion: gateway.networking.k8s.io/v1
   kind: HTTPRoute
   metadata:
     name: cafe-route
   spec:
     parentRefs:
       - name: cafe-gateway
     hostnames:
       - cafe.example.com
     rules:
       - matches:
           - path:
               type: PathPrefix
               value: /tea
         backendRefs:
           - name: tea-svc
             port: 80
       - matches:
           - path:
               type: PathPrefix
               value: /coffee
         backendRefs:
           - name: coffee-svc
             port: 80
   ```

   
   </details>

1. Разверните ресурсы [Gateway](https://gateway-api.sigs.k8s.io/reference/api-types/gateway/) и [HTTPRoute](https://gateway-api.sigs.k8s.io/reference/api-types/httproute/):

   ```console
   kubectl apply -f deploy-gateway.yaml -f deploy-httproute.yaml
   ```

   Kgateway создаст сервис типа `LoadBalancer`. VK Cloud автоматически создаст стандартный балансировщик нагрузки и назначит ему публичный Floating IP-адрес для приема трафика.

1. Проверьте корректность развертывания с помощью `kubectl`, выполнив команды:

   ```console
   kubectl get gateway cafe-gateway
   kubectl get httproute cafe-route
   ```

   Будет видна информация о том, что есть работающие ресурсы Gateway и HTTPRoute.

1. Подождите несколько минут, пока балансировщик нагрузки получит внешний IP-адрес, и выполните команду, чтобы его узнать:

   ```console
   kubectl get svc cafe-gateway
   ```

   Запишите значение `EXTERNAL-IP` для балансировщика нагрузки.

## 7. Проверьте работоспособность всех созданных ресурсов в кластере

Чтобы проверить работоспособность примера, выполните с помощью `curl` запросы к IP-адресу `192.0.2.2` балансировщика нагрузки. Связанный с балансировщиком Kgateway затем доставит эти запросы нужным приложениям.

Запросы:

<tabs>
<tablist>
<tab>Для приложения tea</tab>
<tab>Для приложения coffee</tab>
</tablist>
<tabpanel>



```console
curl --resolve cafe.example.com:80:192.0.2.2 http://cafe.example.com/tea
```

Должна быть выведена похожая информация:

```text
Server address: 10.100.109.3:8080
Server name: tea-8697dc7b86-s5vgn
Date: 24/Aug/2022:09:27:34 +0000
URI: /tea
Request ID: ed83bd555afd25c103bfa05ee12cbfff
Remote address (Kgateway): <IP_АДРЕС_KGATEWAY>
X-Forwarded-For (Request source): <IP_АДРЕС_ИСТОЧНИКА_ЗАПРОСА>

K8S Persistent Volume status: present
```

</tabpanel>
<tabpanel>



```console
curl --resolve cafe.example.com:80:192.0.2.2 http://cafe.example.com/coffee
```

Должна быть выведена похожая информация:

```text
Server address: 10.100.109.0:8080
Server name: coffee-5f48899848-4q97z
Date: 24/Aug/2022:09:35:57 +0000
URI: /coffee
Request ID: 35e93a2538be8843c1c1fcd65b5aac4c
Remote address (Kgateway): <IP_АДРЕС_KGATEWAY>
X-Forwarded-For (Request source): <IP_АДРЕС_ИСТОЧНИКА_ЗАПРОСА>

K8S Persistent Volume status: present
```

</tabpanel>
</tabs>

Такой результат демонстрирует, что:

1. Можно запускать приложения, использующие Docker-образы из кластерного реестра Docker.
1. Можно монтировать хранилище VK Cloud к подам с помощью Persistent Volume Claim.
1. Установленный в кластере Kgateway настроен корректно, так как маршрутизирует запросы к нужным приложениям.

## Удалите неиспользуемые ресурсы {params[number=1.2;position=prefix;anchor=mk8s-quick-start-delete-resources]}

Работающий кластер потребляет вычислительные ресурсы. Если они вам больше не нужны:

- [Остановите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-start-stop) кластер, чтобы воспользоваться им позже, или [удалите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) его навсегда.
- [Удалите](/ru/networks/balancing/instructions/manage-lb#balancing-manage-lb-delete) балансировщики нагрузки.


## Что дальше? {params[number=1.3;position=prefix;anchor=mk8s-quick-start-what-next]}

- [Познакомьтесь со сценариями использования](../how-to-guides#mk8s-how-to-guides) кластера.
- [Познакомьтесь с практическим руководством по работе с Kgateway](../how-to-guides/kgateway#mk8s-kgateway).
- [Познакомьтесь с концепциями](../concepts#mk8s-concepts) сервиса Managed Containers.
- [Познакомьтесь с подробными инструкциями](../connect#mk8s-connect) по подключению к кластеру.