# telegraf және оның плагиндерін басқару {params[number=1;position=prefix;anchor=monitoring-telegraf-manage]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Агент күйін қарау {params[number=1.1;position=prefix;anchor=monitoring-telegraf-status]}

1. [telegraf мониторинг агенті орнатылғанына көз жеткізіңіз](../mon-setup-current#monitoring-mon-setup-current).
1. [Қосылыңыз](/kz/computing/iaas/instructions/vm/vm-connect) виртуалды машинаға.
1. Команданы орындаңыз:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   systemctl -l status telegraf
   ```

   
   
   </tabpanel>
   </tabs>

## Агентті қосу немесе өшіру {params[number=1.2;position=prefix;anchor=monitoring-telegraf-on-off]}

1. [telegraf мониторинг агенті орнатылғанына көз жеткізіңіз](../mon-setup-current#monitoring-mon-setup-current).
1. [Қосылыңыз](/kz/computing/iaas/instructions/vm/vm-connect) виртуалды машинаға.

- Агентті қосу үшін команданы орындаңыз:

  <tabs>
  <tablist>
  <tab>Linux</tab>
  </tablist>
  <tabpanel>
  
  

  ```console
  sudo systemctl start telegraf
  ```

  
  
  </tabpanel>
  </tabs>

- Агентті өшіру үшін команданы орындаңыз:

  <tabs>
  <tablist>
  <tab>Linux</tab>
  </tablist>
  <tabpanel>
  
  

  ```console
  sudo systemctl stop telegraf
  ```

  
  
  </tabpanel>
  </tabs>

## Метрикаларды қосу немесе өшіру {params[number=1.3;position=prefix;anchor=monitoring-telegraf-metrics]}

1. [telegraf мониторинг агенті орнатылғанына көз жеткізіңіз](../mon-setup-current#monitoring-mon-setup-current).
1. [Қосылыңыз](/kz/computing/iaas/instructions/vm/vm-connect) виртуалды машинаға.
1. `/etc/telegraf/telegraf.conf` файлын тауып, оған өзгерістер енгізіңіз: мониторинг параметрлерін қосыңыз немесе жойыңыз.

   Linux-та CPU мониторингіне арналған мысал:

   ```ini
   [[inputs.cpu]]
     percpu = false
     totalcpu = true
     collect_cpu_time = true
     report_active = false
     fieldpass = ["usage_user", "usage_system", "usage_iowait", "usage_irq", "usage_guest", "time_idle"]
   ```

1. Жаңа конфигурацияны мына команда арқылы қолданыңыз:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo systemctl reload telegraf.service
   ```

   
   
   </tabpanel>
   </tabs>

## Қосымша метрикаларды баптау үшін плагинді қосу немесе өшіру {params[number=1.4;position=prefix;anchor=monitoring-telegraf-plugin]}

1. [telegraf мониторинг агенті орнатылғанына көз жеткізіңіз](../mon-setup-current#monitoring-mon-setup-current).
1. [Қосылыңыз](/kz/computing/iaas/instructions/vm/vm-connect) виртуалды машинаға.
1. `/etc/telegraf/telegraf.conf` файлын тауып, оған өзгерістер енгізіңіз: [қажетті плагинді](https://github.com/influxdata/telegraf/blob/master/docs/CONFIGURATION.md#input-plugins) қосыңыз немесе жойыңыз.

   Linux-та `mysql` плагинін қосудың мысалы:

   ```ini
   [[inputs.mysql]]
     servers = ["tcp(127.0.0.1:3306)/"]
     metric_version = 2
   ```

1. Жаңа конфигурацияны мына команда арқылы қолданыңыз:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo systemctl reload telegraf.service
   ```

   
   
   </tabpanel>
   </tabs>

## Агент логтарын қарау {params[number=1.5;position=prefix;anchor=monitoring-telegraf-logs]}

1. [telegraf мониторинг агенті орнатылғанына көз жеткізіңіз](../mon-setup-current#monitoring-mon-setup-current).
1. [Қосылыңыз](/kz/computing/iaas/instructions/vm/vm-connect) виртуалды машинаға.
1. Команданы орындаңыз:

   <tabs>
   <tablist>
   <tab>Linux</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   journalctl -u telegraf
   ```

   
   
   </tabpanel>
   </tabs>

## Агентті жою {params[number=1.6;position=prefix;anchor=monitoring-telegraf-delete]}

1. [telegraf мониторинг агенті орнатылғанына көз жеткізіңіз](../mon-setup-current#monitoring-mon-setup-current).
1. [Қосылыңыз](/kz/computing/iaas/instructions/vm/vm-connect) виртуалды машинаға.
1. Команданы орындаңыз:

   <tabs>
   <tablist>
   <tab>CentOS 7.X</tab>
   <tab>CentOS 8.X, RedOS 7, AlmaLinux 9</tab>
   <tab>Ubuntu 22.X, AltLinux Server</tab>
   <tab>Astra Linux</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo yum erase telegraf
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo dnf remove telegraf
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo apt-get remove telegraf
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo apt remove telegraf
   ```

   
   
   </tabpanel>
   </tabs>
