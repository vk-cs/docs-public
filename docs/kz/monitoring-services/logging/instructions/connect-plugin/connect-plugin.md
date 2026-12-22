# Плагинді орнату {params[number=1;position=prefix;anchor=logging-connect-plugin]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

1. ВМ-ге [Fluent Bit](https://docs.fluentbit.io/manual/installation/linux/ubuntu) 2.1.9 нұсқасын орнатыңыз:

   ```console
   curl https://cloudlogging.hb.ru-msk.vkcloud-storage.ru/fluent-bit-install-scripts/install.sh | FLUENT_BIT_RELEASE_VERSION=2.1.9 sh
   ```

1. `vkcloudlogs-fluent-bit-plugin` плагинін орнатыңыз.

   <tabs>
   <tablist>
   <tab>РЕД ОС 7.3, CentOS 7.X, CentOS 8.X, AlmaLinux 9.X</tab>
   <tab>Ubuntu 22.X, Ubuntu 24.X, Astra Linux SE 1.7.X</tab>
   <tab>AltLinux Server p10</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo rpm -i https://cloudlogging.hb.ru-msk.vkcloud-storage.ru/vkcloudlogs-fluent-bit-plugin/vkcloudlogs-fluent-bit-plugin-0.1.3-1.x86_64.rpm
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   curl -sSLo vkcloudlogs-fluent-bit-plugin_0.1.3_amd64.deb https://cloudlogging.hb.ru-msk.vkcloud-storage.ru/vkcloudlogs-fluent-bit-plugin/vkcloudlogs-fluent-bit-plugin_0.1.3_amd64.deb
   sudo dpkg -i vkcloudlogs-fluent-bit-plugin_0.1.3_amd64.deb
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo apt-get install https://cloudlogging.hb.ru-msk.vkcloud-storage.ru/vkcloudlogs-fluent-bit-plugin/vkcloudlogs-fluent-bit-plugin-0.1.3-1.x86_64.rpm
   ```

   
   
   </tabpanel>
   </tabs>

   Орнатудан кейін `vkcloudlogs-fluent-bit.service` логтерді жинау агенті пайда болады. Әдепкі бойынша ол өшірулі.

   <info>

   
   `vkcloudlogs-fluent-bit.service` агенті мына файлдармен жұмыс істейді:

   - `/etc/vkcloudlogs-fluent-bit-plugin/vkcloudlogs-fluent-bit.conf` — логтеу көздерінің сипаттамалары мен тағайындалу жолдары бар агенттің негізгі конфигурация файлы. Толығырақ [Логтау плагині](../../concepts/logging-plugin#logging-logging-plugin) бөлімінде және [Fluent Bit ресми құжаттамасында](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit/classic-mode).
   - `/etc/vkcloudlogs-fluent-bit-plugin/vkcloudlogs-fluent-bit-plugins.conf` — плагинді қосу конфигурациясы.
   

   </info>

1. Логтерді Cloud Logging сервисіне жіберу үшін плагинді баптаңыз.

   1. Сіздің жобаңыз үшін плагиннің авторизация параметрлерін [біліп алыңыз](../../concepts/logging-plugin#logging-auth-parameters).
   1. Плагиннің қосу параметрлерін `vkcloudlogs-fluent-bit.conf` файлында көрсетіңіз:

      <details>
      <summary>vkcloudlogs-fluent-bit.conf</summary>


      Осы мысалда `ssh.service` (секция `[INPUT]`) деректерін Cloud Logging сервисіне (секция `[OUTPUT]`) логтеу бапталады.

      ```conf
      [INPUT]
         Name            systemd
         Systemd_Filter  _SYSTEMD_UNIT=ssh.service
         Lowercase       On
         Read_From_Tail  On
         Tag             system.*

      [OUTPUT]
         Name              vkcloudlogs
         Match             system.*
         auth_url          <ЭНДПОИНТ_KEYSTONE>
         project_id        <PID_ПРОЕКТА>
         server_host_port  <АДРЕС_СЕРВИСА>
         user_id           <ID_ПОЛЬЗОВАТЕЛЯ>
         password          <ПАРОЛЬ_ПОЛЬЗОВАТЕЛЯ>
      ```

      
      </details>

1. Логтерді жинау агентін `vkcloudlogs-fluent-bit.service` қосыңыз, команданы орындай отырып:

   ```console
   sudo systemctl enable vkcloudlogs-fluent-bit.service
   sudo systemctl start vkcloudlogs-fluent-bit.service
   ```

1. Деректер жиналу үшін бірнеше минут күтіңіз.
1. VK Cloud **Мониторинг** → **Логирование** бөлімінде [жеке кабинетте](https://kz.cloud.vk.kz/app/services/monitoring/logging) логтердің бар екенін тексеріңіз.