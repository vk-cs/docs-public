# Логтау агентін басқару {params[number=1;position=prefix;anchor=logging-manage-plugin]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Агентті қосу немесе өшіру {params[number=1.1;position=prefix;anchor=logging-plugin-on-off]}

1. [Қосылыңыз](/kz/computing/iaas/instructions/vm/vm-connect) виртуалды машинаға.
1. `vkcloudlogs-fluent-bit-plugin` плагині орнатылғанына [көз жеткізіңіз](../connect-plugin#logging-connect-plugin).

- Агентті қосу үшін келесі команданы орындаңыз:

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

- Агентті өшіру үшін келесі команданы орындаңыз:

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

## Қосымша мәтіндік файлдардан логтарды жинау агентін баптау {params[number=1.2;position=prefix;anchor=logging-configure-agent]}

1. Виртуалдық машинаға [Қосылыңыз](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect).
1. `vkcloudlogs-fluent-bit-plugin` плагині орнатылғанына [Көз жеткізіңіз](../connect-plugin#logging-connect-plugin).
1. `vkcloudlogs-fluent-bit.conf` файлын қажетті түрде түзетіңіз:

   - `[INPUT]` секциясында логтардың бастапқы файлына жолды `Path` параметрінде және тегті `Tag` параметрінде көрсетіңіз;
   - `[OUTPUT]` секциясында орнатылған тегті көрсетіңіз, жазбалар логтарға түсуі үшін.

   <details>
   <summary>/var/log/auth.log файлын қосу мысалы</summary>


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

   
   Логтарды жинау көзін жою үшін `vkcloudlogs-fluent-bit.conf` файлынан сәйкес жазбаларды алып тастаңыз.
   

   </info>

1. Агентті қайта іске қосыңыз:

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

## Агент пен плагинді жою {params[number=1.3;position=prefix;anchor=logging-plugin-delete]}

1. [Қосылыңыз](/kz/computing/iaas/instructions/vm/vm-connect) виртуалды машинаға.
1. Келесі команданы орындаңыз:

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