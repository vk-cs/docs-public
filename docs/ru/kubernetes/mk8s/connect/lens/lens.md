# Подключение к кластеру с помощью Lens {params[number=1;position=prefix;anchor=mk8s-lens]}

[Lens](https://k8slens.dev/) — это платформа для визуализации и мониторинга Kubernetes кластеров.  Она предоставляет удобный интерфейс для просмотра состояния ресурсов, событий, метрик и других данных, связанных с кластером.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mk8s-lens-before-work]}

1. [Создайте](../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) кластер Kubernetes, к которому нужно подключиться, или выберите нужный кластер из списка в [личном кабинете](https://msk.cloud.vk.ru/app/) на странице **Кластеры Kubernetes → Кластеры Kubernetes**.
1. На хосте, с которого планируется подключаться к кластеру, [установите Lens](https://docs.lenshq.io/k8slens/getting-started/install-lens/), если этого еще не сделано.
1. Убедитесь, что [активирован доступ по API](../../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate).
1. Установите плагин `client-keystone-auth` для подключения к кластеру с использованием [Single Sign-On (SSO)](../../concepts/access-management#mk8s-access-management):

   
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

## Подключение к кластеру {params[number=1.2;position=prefix;anchor=mk8s-lens-connect]}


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


1. Укажите пароль для доступа к кластеру одним из способов:

   <tabs>
   <tablist>
   <tab>kubeconfig</tab>
   <tab>Временная переменная окружения</tab>
   <tab>Постоянная переменная окружения</tab>
   </tablist>
   <tabpanel>
   
   

   Этот способ позволяет указать пароль для подключения к конкретному кластеру.

   Укажите пароль в файле конфигурации кластера:

      1. Откройте файл `kubernetes-cluster-1234_kubeconfig.yaml`.
      1. Снимите комментарий со строк, удалив `#`:

         ```yaml
         #- name: "OS_PASSWORD"
         #  value: "put your password here"
         ```
      1. Укажите тот пароль, который используете для авторизации в личном кабинете VK Cloud.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   Этот способ позволяет указать пароль в сессии терминала. Пароль может использоваться к нескольким кластерам, но только на время работы сессии.
   
   Откройте сессию терминала и укажите пароль в консоли:
      
      <tabs>
      <tablist>
      <tab>Windows</tab>
      <tab>Linux</tab>
      </tablist>
      <tabpanel>
      
      
   
      ```console
      $env:OS_PASSWORD = "<ПАРОЛЬ>"
      ```
   
      Здесь `<ПАРОЛЬ>` — ваш пароль для авторизации в личном кабинете VK Cloud.

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      export OS_PASSWORD=<ПАРОЛЬ>
      ```

      Здесь `<ПАРОЛЬ>` — ваш пароль для авторизации в личном кабинете VK Cloud.

      
      
      </tabpanel>
      </tabs>
   
   
   
   </tabpanel>
   <tabpanel>
   
   

   Этот способ позволяет указать пароль в постоянных переменных пользователя. Пароль может использоваться для подключения к нескольким кластерам, независимо от сессии терминала.

      <tabs>
      <tablist>
      <tab>Windows</tab>
      <tab>Linux</tab>
      <tab>MacOS</tab>
      </tablist>
      <tabpanel>
      
      

      1. На хосте, с которого планируется подключение к кластеру, откройте **Пуск** → **Параметры**.
      1. Выберите в строке поиска **Изменение переменных среды текущего пользователя**. 
      1. В окне **Переменные среды пользователя** добавьте новую переменную:
   
         * **Имя**: `OS_PASSWORD`;
         * **Значение**: ваш пароль для авторизации в личном кабинете VK Cloud.
   
      
      
      </tabpanel>
      <tabpanel>
      
      
   
      1. Откройте файл `~/.bashrc`.
      1. Добавьте в файл строку:
      
         ```console
         export OS_PASSWORD=<ПАРОЛЬ> 
         ```

         Здесь `<ПАРОЛЬ>` — ваш пароль для авторизации в личном кабинете VK Cloud.
      
      1. Сохраните изменения.

      
      
      </tabpanel>
      <tabpanel>
      
      

      1. Откройте файл `.bashrc` или `.zshrc`.
      1. Добавьте в файл строку:

         ```console
         export OS_PASSWORD=<ПАРОЛЬ> 
         ```

         Здесь `<ПАРОЛЬ>` — ваш пароль для авторизации в личном кабинете VK Cloud.
      
      
      
      </tabpanel>
      </tabs>

   
   
   </tabpanel>
   </tabs>

1. Запустите Lens и перейдите в раздел **Catalog**.

   <warn>

   
   Если вы добавили пароль во временные переменные окружения, то запускать Lens нужно из той же сессии терминала командой `lens-desktop`.
   

   </warn>
   
1. Подключитесь к кластеру одним из способов:

   * Если настроена синхронизация с директорией, где хранится kubeconfig, кластер будет автоматически добавлен в список.
   * Если синхронизация не настроена: запустите синхронизацию с kubeconfig и выберите файл, загруженный ранее из личного кабинета VK Cloud. 

После подключения откроется страница кластера.