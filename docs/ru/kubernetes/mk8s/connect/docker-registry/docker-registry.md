# Подключение к реестру Docker {params[number=1;position=prefix;anchor=mk8s-docker-registry]}

Вы можете подключиться к реестру Docker, если в кластере установлен соответствующий [аддон](../../concepts/addons-and-settings/addons#mk8s-addons).

При [установке](../../instructions/addons/advanced-installation/install-advanced-registry#mk8s-install-advanced-registry) аддона для него создается стандартный балансировщик нагрузки с Floating IP-адресом. Поэтому к реестру Docker можно подключиться с любого хоста, имеющего доступ в интернет.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mk8s-docker-registry-before-work]}

1. [Убедитесь](../../instructions/addons/manage-addons#mk8s-manage-addons-view), что аддон реестра Docker (`docker-registry`) установлен в кластере.
1. [Убедитесь](../kubectl#mk8s-kubectl-check-connection), что вы можете подключаться к кластеру с помощью `kubectl`.
1. [Получите данные](../../instructions/addons/advanced-installation/install-advanced-registry#mk8s-install-advanced-registry-connect) для доступа к реестру Docker.

## Подключение к реестру Docker {params[number=1.2;position=prefix;anchor=mk8s-docker-registry-connect]}

На хосте, с которого планируется подключаться к реестру:

1. [Установите Docker Engine](https://docs.docker.com/engine/install/), если он еще не установлен. Доступны на выбор либо Docker Desktop, либо серверный вариант Docker Engine без графического интерфейса.

   Docker Engine должен быть установлен на хосте, с которого будет использоваться реестр. Дальнейшие шаги выполняйте на этом хосте.

1. Добавьте реестр Docker в список доверенных реестров:

   1. Добавьте в конфигурационный файл Docker `daemon.json` параметр `insecure-registries` с адресом эндпоинта реестра Docker.

      Адрес задается в формате `<IP_АДРЕС_РЕЕСТРА_DOCKER>:<ПОРТ_РЕЕСТРА_DOCKER>`.

      ```json
      {
        ...

        "insecure-registries": [
          "192.0.2.2:5000"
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
      
      

      * Для серверного варианта Docker Engine выполните одну из команд для перезапуска:

        ```console
        sudo systemd restart docker
        ```

        ```console
        sudo service docker restart
        ```

      * Для Docker Desktop воспользуйтесь [графическим интерфейсом](https://docs.docker.com/desktop/settings/linux/#docker-engine).

      
      
      </tabpanel>
      <tabpanel>
      
      

      Воспользуйтесь [графическим интерфейсом](https://docs.docker.com/desktop/settings/mac/#docker-engine) Docker Desktop.

      
      
      </tabpanel>
      <tabpanel>
      
      

      Воспользуйтесь [графическим интерфейсом](https://docs.docker.com/desktop/settings/mac/#docker-engine) Docker Desktop.

      
      
      </tabpanel>
      </tabs>

1. Войдите в реестр:

   ```console
   docker login <IP_АДРЕС_РЕЕСТРА_DOCKER>:<ПОРТ_РЕЕСТРА_DOCKER> --username <ЛОГИН_ДЛЯ_РЕЕСТРА_DOCKER>
   ```

   Введите пароль для реестра Docker.

Теперь вы можете выполнять любые операции с реестром, например, пушить туда Docker-образы.

Подробнее о работе с реестром в [официальной документации Docker](https://docs.docker.com/desktop/).

## Использование реестра Docker в кластере Kubernetes {params[number=1.3;position=prefix;anchor=mk8s-docker-registry-using]}

Чтобы разворачивать рабочие нагрузки (workloads) в кластере, используя образы из реестра Docker:

1. Создайте секрет `k8s-registry-creds`, содержащий в себе данные для доступа к реестру.

   Если не указывать параметр `--namespace`, то секрет будет создан в пространстве имен (namespace) по умолчанию (`default`).

   <warn>

   
   Секрет должен располагаться в том же пространстве имен, в котором планируется развернуть рабочую нагрузку.
   

   </warn>

   <tabs>
   <tablist>
   <tab>Linux (bash) / macOS (zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   kubectl create secret docker-registry k8s-registry-creds \ 
     --docker-server=<IP_АДРЕС_РЕЕСТРА_DOCKER>:5000 \
     --docker-username=<ЛОГИН> \
     --docker-password=<ПАРОЛЬ> \
     --namespace=<ПРОСТРАНСТВО_ИМЕН>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   kubectl create secret docker-registry k8s-registry-creds ` 
     --docker-server=<IP_АДРЕС_РЕЕСТРА_DOCKER>:5000 `
     --docker-username=<ЛОГИН> `
     --docker-password=<ПАРОЛЬ> `
     --namespace=<ПРОСТРАНСТВО_ИМЕН>
   ```

   
   
   </tabpanel>
   </tabs>

1. Укажите в манифесте для рабочей нагрузки:

   * Имя созданного секрета в параметре `imagePullSecrets`.

   * Путь к образу из реестра в параметре `containers.image`.

     Путь задается в формате `<IP_АДРЕС_РЕЕСТРА_DOCKER>:5000/<ДИРЕКТОРИЯ_С_ОБРАЗОМ>/<ИМЯ_ОБРАЗА>:<ТЕГ>`.

   Примеры манифестов:

   <tabs>
   <tablist>
   <tab>Pod</tab>
   <tab>Deployment</tab>
   <tab>ReplicaSet</tab>
   <tab>StatefulSet</tab>
   <tab>DaemonSet</tab>
   <tab>Job</tab>
   <tab>CronJob</tab>
   </tablist>
   <tabpanel>
   
   

   ```yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: my-app
   spec:
     imagePullSecrets:
     - name: k8s-registry-creds
     containers:
     - name: my-app
       image: <IP_АДРЕС_РЕЕСТРА_DOCKER>:5000/<ДИРЕКТОРИЯ_С_ОБРАЗОМ>/<ИМЯ_ОБРАЗА>:<ТЕГ>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: my-app
   spec:
     template:
       spec:
         imagePullSecrets:
         - name: k8s-registry-creds
         containers:
         - name: my-app
           image: <IP_АДРЕС_РЕЕСТРА_DOCKER>:5000/<ДИРЕКТОРИЯ_С_ОБРАЗОМ>/<ИМЯ_ОБРАЗА>:<ТЕГ>
   
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```yaml
   apiVersion: apps/v1
   kind: ReplicaSet
   metadata:
     name: my-app
   spec:
     template:
       spec:
         imagePullSecrets:
         - name: k8s-registry-creds
         containers:
         - name: my-app
           image: <IP_АДРЕС_РЕЕСТРА_DOCKER>:5000/<ДИРЕКТОРИЯ_С_ОБРАЗОМ>/<ИМЯ_ОБРАЗА>:<ТЕГ>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```yaml
   apiVersion: apps/v1
   kind: StatefulSet
   metadata:
     name: my-app
   spec:
     template:
       spec:
         imagePullSecrets:
         - name: k8s-registry-creds
         containers:
         - name: my-app
           image: <IP_АДРЕС_РЕЕСТРА_DOCKER>:5000/<ДИРЕКТОРИЯ_С_ОБРАЗОМ>/<ИМЯ_ОБРАЗА>:<ТЕГ>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```yaml
   apiVersion: apps/v1
   kind: DaemonSet
   metadata:
     name: my-app
   spec:
     template:
       spec:
         imagePullSecrets:
         - name: k8s-registry-creds
         containers:
         - name: my-app
           image: <IP_АДРЕС_РЕЕСТРА_DOCKER>:5000/<ДИРЕКТОРИЯ_С_ОБРАЗОМ>/<ИМЯ_ОБРАЗА>:<ТЕГ>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```yaml
   apiVersion: batch/v1
   kind: Job
   metadata:
     name: my-app
   spec:
     template:
       spec:
         imagePullSecrets:
         - name: k8s-registry-creds
         containers:
         - name: my-app
           image: <IP_АДРЕС_РЕЕСТРА_DOCKER>:5000/<ДИРЕКТОРИЯ_С_ОБРАЗОМ>/<ИМЯ_ОБРАЗА>:<ТЕГ>
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```yaml
   apiVersion: batch/v1
   kind: CronJob
   metadata:
     name: my-app
   spec:
     jobTemplate:
       spec:
         template:
           spec:
             imagePullSecrets:
             - name: k8s-registry-creds
             containers:
             - name: my-app
               image: <IP_АДРЕС_РЕЕСТРА_DOCKER>:5000/<ДИРЕКТОРИЯ_С_ОБРАЗОМ>/<ИМЯ_ОБРАЗА>:<ТЕГ>
   ```

   
   
   </tabpanel>
   </tabs>