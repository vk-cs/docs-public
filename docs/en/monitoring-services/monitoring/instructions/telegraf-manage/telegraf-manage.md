# Managing telegraf and its plugins {params[number=1;position=prefix;anchor=monitoring-telegraf-manage]}



<info>


This article was translated with the help of artificial intelligence.

</info>

## Viewing agent status {params[number=1.1;position=prefix;anchor=monitoring-telegraf-status]}

1. [Make sure](../mon-setup-current#monitoring-mon-setup-current), that the telegraf monitoring agent is installed.
1. [Connect](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect) to the virtual machine.
1. Run the command:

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

## Enabling or disabling the agent {params[number=1.2;position=prefix;anchor=monitoring-telegraf-on-off]}

1. [Make sure](../mon-setup-current#monitoring-mon-setup-current), that the telegraf monitoring agent is installed.
1. [Connect](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect) to the virtual machine.

- To enable the agent, run the command:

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

- To disable the agent, run the command:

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

## Enabling or disabling metrics {params[number=1.3;position=prefix;anchor=monitoring-telegraf-metrics]}

1. [Make sure](../mon-setup-current#monitoring-mon-setup-current), that the telegraf monitoring agent is installed.
1. [Connect](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect) to the virtual machine.
1. Find and edit the file `/etc/telegraf/telegraf.conf`: add or remove the parameters for monitoring.

   Example for CPU monitoring in Linux:

   ```ini
   [[inputs.cpu]]
     percpu = false
     totalcpu = true
     collect_cpu_time = true
     report_active = false
     fieldpass = ["usage_user", "usage_system", "usage_iowait", "usage_irq", "usage_guest", "time_idle"]
   ```

1. Apply the new configuration using the command:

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

## Enabling or disabling the plugin for configuring additional metrics {params[number=1.4;position=prefix;anchor=monitoring-telegraf-plugin]}

1. [Make sure](../mon-setup-current#monitoring-mon-setup-current), that the telegraf monitoring agent is installed.
1. [Connect](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect) to the virtual machine.
1. Find and edit the file `/etc/telegraf/telegraf.conf`: add or remove the [desired plugin](https://github.com/influxdata/telegraf/blob/master/docs/CONFIGURATION.md#input-plugins).

   Example of adding the `mysql` plugin in Linux:

   ```ini
   [[inputs.mysql]]
     servers = ["tcp(127.0.0.1:3306)/"]
     metric_version = 2
   ```

1. Apply the new configuration using the command:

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

## Viewing agent logs {params[number=1.5;position=prefix;anchor=monitoring-telegraf-logs]}

1. [Make sure](../mon-setup-current#monitoring-mon-setup-current), that the telegraf monitoring agent is installed.
1. [Connect](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect) to the virtual machine.
1. Run the command:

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

## Deleting the agent {params[number=1.6;position=prefix;anchor=monitoring-telegraf-delete]}

1. [Make sure](../mon-setup-current#monitoring-mon-setup-current), that the telegraf monitoring agent is installed.
1. [Connect](../../../../computing/iaas/instructions/vm/vm-connect#iaas-vm-connect) to the virtual machine.
1. Run the command:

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