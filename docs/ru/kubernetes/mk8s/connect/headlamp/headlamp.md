# Подключение к кластеру с помощью Headlamp {params[number=1;position=prefix;anchor=mk8s-headlamp]}

[Headlamp](https://headlamp.dev/) — это графический интерфейс (GUI) для управления кластерами Kubernetes в сервисе Managed Containers. Headlamp является более современным и гибким аналогом Lens, который позволяет просматривать и редактировать ресурсы кластера в браузере или локальном приложении без ручных команд `kubectl`.

Вы можете установить Headlamp двумя способами:

- Напрямую в кластер (режим [In-cluster](https://headlamp.dev/docs/latest/installation/in-cluster/)). В этом режиме Headlamp устанавливается в кластер Kubernetes в виде одного пода. Внутри этого пода Headlamp работает как прокси к Kubernetes API: браузер обращается к Headlamp, который обращается к API-серверу Kubernetes. В этом режиме вы можете настроить централизованный доступ к кластеру для группы пользователей без необходимости устанавливать приложение на устройство каждого из них.

- Локально на свой компьютер в качестве приложения (режим [Desktop](https://headlamp.dev/docs/latest/installation/desktop/)). В этом режиме при запуске Headlamp также фоново запускается локальный сервер Headlamp и веб-интерфейс в виде окна приложения. Этот режим отличается большей производительностью и лучше всего подходит для индивидуальной работы с кластером.

Подробнее в [официальной документации Headlamp](https://headlamp.dev/docs/latest/).

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mk8s-headlamp-in-cluster-prep]}

<tabs>
<tablist>
<tab>Установка в кластер</tab>
<tab>Локальная установка</tab>
</tablist>
<tabpanel>



1. [Создайте](../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) кластер, если это еще не сделано.
1. [Убедитесь](../kubectl#mk8s-kubectl-check-connection), что вы можете подключаться к кластеру с помощью `kubectl`.
1. На хосте, с которого планируется подключаться к кластеру, установите `kauthproxy`, если утилита еще не установлена:

    1. Загрузите архив нужной версии со [страницы релизов](https://github.com/int128/kauthproxy/releases):

        * для Linux: `kauthproxy_linux_....zip`;
        * для macOS: `kauthproxy_darwin_....zip`;
        * для Windows: `kauthproxy_windows_....zip`.

    1. Распакуйте архив.

    1. Поместите исполняемый файл в директорию, которая содержится в переменной окружения `PATH`, например:

        * для Linux и macOS: в `/usr/local/bin` ;
        * для Windows: в `C:\`.

1. На хосте, с которого планируется подключаться к кластеру, [установите клиент Helm](../../install-tools/helm#mk8s-helm), если это еще не сделано.

</tabpanel>
<tabpanel>



1. [Создайте](../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) кластер, если это еще не сделано.
1. [Убедитесь](../../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate), что активирован доступ по API.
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

</tabpanel>
</tabs>

## Установка Headlamp {params[number=1.2;position=prefix;anchor=mk8s-headlamp-install]}

<tabs>
<tablist>
<tab>Установка в кластер</tab>
<tab>Локальная установка</tab>
</tablist>
<tabpanel>



1. Добавьте репозиторий Headlamp:

   ```console
   helm repo add headlamp https://kubernetes-sigs.github.io/headlamp/
   helm repo update
   ```

1. Создайте пространство имен `headlamp` и установите в него Headlamp:

   ```console
   helm install my-headlamp headlamp/headlamp --namespace headlamp --create-namespace
   ```

1. Убедитесь, что под, на котором установился Headlamp, запущен:

   ```console
   kubectl get pods -n headlamp
   ```

   В выводе команды статус пода должен быть `Running`.

Другие способы установки Headlamp в кластер доступны в [официальной документации](https://headlamp.dev/docs/latest/installation/in-cluster/).

</tabpanel>
<tabpanel>



Установите Headlamp на свое устройство одним из способов, описанных в [официальной документации](https://headlamp.dev/docs/latest/installation/desktop/).

</tabpanel>
</tabs>

## Подключение к кластеру {params[number=1.3;position=prefix;anchor=mk8s-headlamp-in-cluster-connect]}

<tabs>
<tablist>
<tab>Установка в кластер</tab>
<tab>Локальная установка</tab>
</tablist>
<tabpanel>



1. На хосте в отдельной сессии терминала выполните команду:

   ```console
   kauthproxy -n headlamp http://my-headlamp.svc
   ```

   Не закрывайте эту сессию терминала, иначе доступ к веб-интерфейсу Headlamp пропадет.

1. Введите пароль от личного кабинета VK Cloud, если он не вписан в файл конфигурации `kubeconfig`. `kauthproxy` будет периодически повторно запрашивать этот пароль.

После подключения откроется веб-интерфейс Headlamp.

</tabpanel>
<tabpanel>



   

Выполните действия на хосте, с которого планируется подключаться к кластеру:

1. Загрузите файл конфигурации кластера:

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud под аккаунтом пользователя, который будет подключаться к кластеру.
   1. [Выберите проект](../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
   1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
   1. Нажмите ![ ](/ru/assets/more-icon.svg "inline") для нужного кластера и выберите пункт **Получить Kubeconfig для доступа к кластеру**.

      Файл конфигурации автоматически создается для каждого нового кластера. 

   1. Переименуйте скачанный файл в `config.yaml` и расположите его в директории:
   
      - для Windows: `C:\Users\user\.kube`;
      - для Linux и macOS: `/home/user/.kube`. 
   
      Если вы хотите использовать другую директорию или указать конфигурационные файлы для нескольких кластеров, воспользуйтесь [инструкцией от Headlamp](https://headlamp.dev/docs/latest/installation/desktop/#use-a-non-default-kube-config-file).

1. Файл конфигурации содержит чувствительную информацию, которая не должна быть доступна другим пользователям. Ограничьте права доступа к этому файлу:

   <tabs>
   <tablist>
   <tab>Linux (bash)/macOS (zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo chmod 0600 /home/user/.kube/config.yaml
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   icacls.exe 'C:\Users\user\.kube\config.yaml' `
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

    1. Откройте файл `config.yaml`.
    1. Снимите комментарий со строк, удалив `#`:

       ```yaml
       # - name: "OS_PASSWORD"
       #  value: "put your password here"
       ```
    1. Укажите тот пароль, который используете для авторизации в личном кабинете VK Cloud.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Этот способ позволяет указать пароль в сессии терминала. Пароль может использоваться для подключения к нескольким кластерам, но только на время работы сессии.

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
   <tab>macOS</tab>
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
   
    1. Сохраните изменения.

   
   
   </tabpanel>
   </tabs>

   
   
   </tabpanel>
   </tabs>

1. Запустите приложение Headlamp. В нем автоматически откроется страница кластера, файл конфигурации которого вы скачали ранее. Если вы указали больше одного кластера, выберите нужный вручную.

</tabpanel>
</tabs>
