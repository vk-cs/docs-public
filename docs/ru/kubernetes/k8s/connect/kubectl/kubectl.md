# Подключение к кластеру с помощью kubectl {params[number=1;position=prefix;anchor=k8s-kubectl]}

Утилита `kubectl` позволяет выполнять весь спектр операций по управлению кластером Kubernetes из командной строки. Подробнее в [официальной документации Kubernetes](https://kubernetes.io/docs/reference/kubectl/).


Способ подключения к кластеру зависит от его IP-адреса:

* Если кластеру назначен внешний IP-адрес, можно подключиться к нему с любого хоста, имеющего доступ в интернет.
* Если кластеру назначен только внутренний IP-адрес, то можно подключиться к нему только с хоста в VK Cloud — виртуальной машины, которая находится в той же подсети, что и кластер.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=k8s-kubectl-before-work]}

1. На хосте, с которого планируется подключаться к кластеру, установите `kubectl`, если утилита еще не установлена.

   <warn>

   
   Убедитесь, что минорная версия `kubectl` отличается не более чем на единицу от минорной версии кластера, к которому вы подключаетесь. Например, `kubectl` версии 1.32 корректно работает с кластерами версий 1.**31**, 1.**32** и 1.**33**.

   Подробнее в [официальной документации Kubernetes](https://kubernetes.io/releases/version-skew-policy/#kubectl).
   

   </warn>
   


   <tabs>
   <tablist>
   <tab>Linux (curl)</tab>
   <tab>Linux (apt)</tab>
   <tab>Linux (yum)</tab>
   <tab>macOS (curl)</tab>
   <tab>macOS (Homebrew)</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

    1. Загрузите нужную версию `kubectl`.

       Пример команды для загрузки утилиты `kubectl`, совместимой с кластером версии 1.33.0:

       ```console
       curl -LO https://dl.k8s.io/release/v1.33.0/bin/linux/amd64/kubectl
       ```

    1. Сделайте двоичный файл `kubectl` исполняемым:

       ```console
       sudo chmod +x ./kubectl
       ```

    1. Поместите этот файл в директорию, которая содержится в переменной окружения `PATH`, например, в `/usr/local/bin`:

       ```console
       sudo mv ./kubectl /usr/local/bin/kubectl
       ```

    1. Проверьте версию `kubectl`, выполнив команду:

       ```console
       kubectl version
       ```

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. Подключите репозиторий Kubernetes:

        1. Установите пакеты, необходимые для использования `apt`:

           ```console
           sudo apt-get update
           sudo apt-get install -y apt-transport-https ca-certificates curl gnupg
           ```

        1. Создайте файл с настройками репозитория. Пример команд для кластеров версии 1.33.0:

           ```console
           curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.33/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
           sudo chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg
           echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.33/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
           sudo chmod 644 /etc/apt/sources.list.d/kubernetes.list
           ```

        1. Обновите список пакетов:

           ```console
           sudo apt-get update
           ```

    1. Установите `kubectl`:

       ```console
       sudo apt-get install -y kubectl
       ```

       <info>

       
       Получить список всех доступных для установки версий можно с помощью команды `sudo apt-cache policy kubectl`.
       

       </info>

    1. Проверьте версию `kubectl`, выполнив команду:

       ```console
       kubectl version
       ```

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. Подключите репозиторий Kubernetes. Пример команд для кластеров версии 1.33.0:

       ```console
       cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
       [kubernetes]
       name=Kubernetes
       baseurl=https://pkgs.k8s.io/core:/stable:/v1.33/rpm/
       enabled=1
       gpgcheck=1
       gpgkey=https://pkgs.k8s.io/core:/stable:/v1.33/rpm/repodata/repomd.xml.key
       EOF
       ```

    1. Установите `kubectl`:

       ```console
       sudo yum install -y kubectl
       ```

       <info>

       
       Получить список всех доступных для установки версий можно с помощью команды `yum --showduplicates list kubectl`.
       

       </info>

    1. Проверьте версию `kubectl`, выполнив команду:

       ```console
       kubectl version
       ```

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. Загрузите нужную версию `kubectl`.

       Примеры команд для загрузки утилиты `kubectl`, совместимой с кластером версии 1.33.0:

       * Intel:

         ```console
         curl -LO https://dl.k8s.io/release/v1.33.0/bin/darwin/amd64/kubectl
         ```

       * Apple Silicon:

         ```console
         curl -LO https://dl.k8s.io/release/v1.33.0/bin/darwin/arm64/kubectl
         ```

    1. Сделайте двоичный файл `kubectl` исполняемым:

       ```console
       sudo chmod +x ./kubectl
       ```

    1. Поместите этот файл в директорию, которая содержится в переменной окружения `PATH`, например, в `/usr/local/bin`:

       ```console
       sudo mv ./kubectl /usr/local/bin/kubectl
       ```

    1. Проверьте версию `kubectl`, выполнив команду:

       ```console
       kubectl version
       ```

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. Выполните одну из команд установки:

       ```console
       brew install kubectl
       ```

       Или:

       ```console
       brew install kubernetes-cli
       ```

    1. Проверьте версию `kubectl`, выполнив команду:

       ```console
       kubectl version
       ```
   
   
   </tabpanel>
   <tabpanel>
   
   

    1. Загрузите нужную версию `kubectl`.

       Пример команды для загрузки утилиты `kubectl`, совместимой с кластером версии 1.33.0:

       ```console
       curl -LO https://dl.k8s.io/release/v1.33.0/bin/windows/amd64/kubectl.exe
       ```

    1. В переменной окружения `PATH` укажите директорию, куда был загружен файл `kubectl.exe`:

       1. Перейдите в раздел меню **Пуск -> Этот компьютер -> Свойства -> Дополнительные параметры системы -> Переменные среды -> Системные переменные**.
       1. Измените значение переменной `PATH`, добавив путь к директории с файлом `kubectl.exe`.

       <info>

       
       Docker Desktop for Windows добавляет собственную версию `kubectl` в переменную окружения `PATH`. Если установлен Docker Desktop:

       * либо укажите путь к загруженному файлу перед записью, добавленной установщиком Docker Desktop;
       * либо удалите `kubectl`, поставляемый вместе с Docker Desktop.
       

       </info>

    1. Проверьте версию `kubectl`, выполнив команду:

       ```console
       kubectl version
       ```

   
   
   </tabpanel>
   </tabs>
   


1. Подготовьте все необходимое для подключения с использованием [Single Sign-On (SSO)](../../concepts/access-management#k8s-access-management).

    1. На хосте, с которого планируется подключаться к кластеру, установите `client-keystone-auth`, если плагин еще не установлен:

       
       <tabs>
       <tablist>
       <tab>Linux (bash)</tab>
       <tab>macOS (zsh)</tab>
       <tab>Windows (PowerShell)</tab>
       </tablist>
       <tabpanel>
       
       
       
       1. Установите пакеты `zip` и `unzip`, если они не установлены:
       
          ```console
          sudo apt install zip unzip
          ```
       
       1. В терминале выполните команду:
       
          ```console
          curl -sSL \
            https://hub.mcs.mail.ru/repository/client-keystone-auth/latest/linux/client-install.sh \
          | bash
          ```
       
          Начнется установка утилиты `keystone-auth`.
       
       1. Если вы используете командную оболочку, отличную от `bash`, добавьте путь до утилиты в переменную окружения `PATH`.
       
       1. Перезапустите командную оболочку или выполните команду `source`.
       
          Подсказка с нужными командами будет выведена после окончания установки.
       
       
       
       </tabpanel>
       <tabpanel>
       
       
       
       1. В терминале выполните команду:
       
          ```console
          curl -sSL \
            https://hub.mcs.mail.ru/repository/client-keystone-auth/latest/linux/client-install.sh \
          | bash
          ```
       
          Начнется установка утилиты `keystone-auth`.
       
       1. Если вы используете командную оболочку, отличную от `zsh`, добавьте путь до утилиты в переменную окружения `PATH`.
       
       1. Перезапустите командную оболочку или выполните команду `source`.
       
          Подсказка с нужными командами будет выведена после окончания установки.
       
       
       
       </tabpanel>
       <tabpanel>
       
       
       
       1. В PowerShell выполните команду:
       
          ```console
          iex (New-Object System.Net.WebClient).DownloadString( `
          'https://hub.mcs.mail.ru/repository/client-keystone-auth/latest/windows/client-install.ps1' `
          )
       
          ```
       
          Начнется установка утилиты `keystone-auth`.
       
       1. Подтвердите добавление директории с утилитой в переменную окружения `PATH`, введя `Y` в ответ на запрос:
       
          ```text
          Add client-keystone-auth installation dir to your PATH? [Y/n]
          ```
       
       
       
       </tabpanel>
       </tabs>

    1. Проверьте, что у вас есть [необходимая роль](../../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions) для работы с кластерами Kubernetes. Если такой роли нет, попросите владельца или суперадминистратора проекта добавить ее вам.
    1. [Активируйте](../../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate) доступ по API.


## Подключение к кластеру {params[number=1.2;position=prefix;anchor=k8s-kubectl-connect]}


Выполните действия на хосте, с которого планируется подключаться к кластеру:

1. Загрузите файл конфигурации кластера:

    1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud под аккаунтом пользователя, который будет подключаться к кластеру.
    1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
    1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
    1. Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужного кластера и выберите пункт **Получить Kubeconfig для доступа к кластеру**.

   Файл конфигурации автоматически создается для каждого нового кластера и имеет имя в формате `<ИМЯ_КЛАСТЕРА>_kubeconfig.yaml`.

   Далее предполагается, что загруженный файл имеет имя `kubernetes-cluster-1234_kubeconfig.yaml` и находится в директории `C:\Users\user\.kube` (для Windows) или `/home/user/.kube` (для Linux и macOS). Скорректируйте приведенные ниже команды при необходимости.

1. Файл конфигурации содержит чувствительную информацию, которая не должна быть доступна другим пользователям. Ограничьте права доступа к этому файлу:

   <tabs>
   <tablist>
   <tab>Linux (bash)/macOS (zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo chmod 0600 /home/user/.kube/kubernetes-cluster-1234_kubeconfig.yaml
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   icacls.exe 'C:\Users\user\.kube\kubernetes-cluster-1234_kubeconfig.yaml' `
     /c /t `
     /Inheritance:d `
     /Remove:g BUILTIN\Administrators Everyone Users `
     /Grant:r ${env:UserName}:RW
   ```

   
   
   </tabpanel>
   </tabs>

1. Укажите путь к файлу конфигурации в переменной среды окружения `$KUBECONFIG`:

   <tabs>
   <tablist>
   <tab>Linux (bash)/macOS (zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   export KUBECONFIG=/home/user/.kube/kubernetes-cluster-1234_kubeconfig.yaml
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   $env:KUBECONFIG = 'C:\Users\user\.kube\kubernetes-cluster-1234_kubeconfig.yaml'
   ```

   
   
   </tabpanel>
   </tabs>
      


## Проверка подключения к кластеру {params[number=1.3;position=prefix;anchor=k8s-kubectl-check-connection]}

<tabs>
<tablist>
<tab>Версия Kubernetes 1.23 и выше</tab>
<tab>Версия Kubernetes 1.22 и ниже</tab>
</tablist>
<tabpanel>



На хосте:

1. Выполните команду:

   ```console
   kubectl cluster-info
   ```

1. Введите пароль пользователя от личного кабинета VK Cloud.

   Это необходимо для [аутентификации](../../concepts/access-management#k8s-access-management) при подключении к кластеру.

</tabpanel>
<tabpanel>



Выполните команду на хосте:

```console
kubectl cluster-info
```

</tabpanel>
</tabs>

Если кластер работает нормально и `kubectl` настроен на работу с ним, будет выведена похожая информация:

```text
Kubernetes control plane is running at...
CoreDNS is running at...
To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
```
