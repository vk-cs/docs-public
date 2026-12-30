# Управление агентом логирования {params[number=1;position=prefix;anchor=logging-manage-plugin]}

## Включение или отключение агента {params[number=1.1;position=prefix;anchor=logging-plugin-on-off]}

1. [Подключитесь](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect) к виртуальной машине.
1. [Убедитесь](../connect-plugin#logging-connect-plugin), что у вас установлен плагин `vkcloudlogs-fluent-bit-plugin`.

- Чтобы включить агент, выполните команду:

  <tabs>
  <tablist>
  <tab>Linux</tab>
  </tablist>
  <tabpanel>
  
  

  ```console
  sudo systemctl enable vkcloudlogs-fluent-bit.service
  sudo systemctl start vkcloudlogs-fluent-bit.service
  ```

  
  
  </tabpanel>
  </tabs>

- Чтобы отключить агент, выполните команду:

  <tabs>
  <tablist>
  <tab>Linux</tab>
  </tablist>
  <tabpanel>
  
  

  ```console
  sudo systemctl stop vkcloudlogs-fluent-bit.service
  sudo systemctl disable vkcloudlogs-fluent-bit.service
  ```

  
  
  </tabpanel>
  </tabs>

## Настройка агента для сбора логов из дополнительных текстовых файлов {params[number=1.2;position=prefix;anchor=logging-configure-agent]}

1. [Подключитесь](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect) к виртуальной машине.
1. [Убедитесь](../connect-plugin#logging-connect-plugin), что у вас установлен плагин `vkcloudlogs-fluent-bit-plugin`.
1. Скорректируйте файл `vkcloudlogs-fluent-bit.conf` нужным образом:

   - в секции `[INPUT]` укажите путь к файлу-источнику логов в параметре `Path` и тег в параметре `Tag`;
   - в секции `[OUTPUT]` укажите установленный тег, чтобы записи попадали в логи.

   <details>
   <summary>Пример подключения файла /var/log/auth.log</summary>


   ```ini
   [INPUT]
      Name             tail
      Path             /var/log/auth.log
      Skip_Empty_Lines On
      Tag              vkcloudlogs.tail.auth.log

   [OUTPUT]
      Name              vkcloudlogs
      Match             vkcloudlogs.tail.*
      auth_url          https://infra.mail.ru/infra/identity/v3/
      server_host_port  cloudlogs.mcs.mail.ru:443
      user_id           user1
      password          pwd12345
      project_id        XXXX000XXXX00
   ```
   


   
   </details>

   <info>

   
   Чтобы удалить источник сбора логов, уберите соответствующие записи из файла `vkcloudlogs-fluent-bit.conf`.
   

   </info>

1. Перезапустите агент:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo systemctl restart vkcloudlogs-fluent-bit.service
   ```

   
   
   </tabpanel>
   </tabs>

## Удаление агента и плагина {params[number=1.3;position=prefix;anchor=logging-plugin-delete]}

1. [Подключитесь](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect) к виртуальной машине.
1. Выполните команду:

   <tabs>
   <tablist>
   <tab>CentOS 7.X, CentOS 8.X, RedOS 7, AlmaLinux 9</tab>
   <tab>Ubuntu 22.X, Astra Linux</tab>
   <tab>AltLinux Server</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo yum remove vkcloudlogs-fluent-bit-plugin.x86_64
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo apt remove vkcloudlogs-fluent-bit-plugin
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo apt-get remove vkcloudlogs-fluent-bit-plugin
   ```

   
   
   </tabpanel>
   </tabs>
