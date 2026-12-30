# Collecting diagnostic data with hw-bundle-util {params[number=1;position=prefix;anchor=bare-metal-instructions-hw-bundle-util]}



<info>


This article was translated with the help of artificial intelligence.

</info>

The [hw-bundle-util utility](../../concepts/hw-bundle-util#bare-metal-concepts-hw-bundle-util) is used to collect diagnostic data from a Bare Metal server.

1. Install the missing packages with the [auxiliary utilities](../../concepts/hw-bundle-util#bare-metal-concepts-hw-bundle-util-collect) that `hw-bundle-util` uses:

   <tabs>
   <tablist>
   <tab>Red Hat Enterprise Linux</tab>
   <tab>Ubuntu/Debian</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   sudo dnf install -y dmidecode ethtool bind-utils smartmontools rasdaemon edac-utils
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   sudo apt update && \
   sudo apt install -y dmidecode ethtool dnsutils smartmontools rasdaemon edac-utils
   ```

   
   
   </tabpanel>
   </tabs>

1. Download and unpack the archive with the utility, and then make the file executable. Select the command for your server architecture:

   <tabs>
   <tablist>
   <tab>amd64</tab>
   <tab>arm64</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   curl -fLO https://bm-hw-testing-util-art.hb.ru-msk.vkcloud-storage.ru/hw-bundle-util/latest/hw-bundle-util_linux_amd64.tar.gz && \
   tar -xvf ./hw-bundle-util_linux_amd64.tar.gz && \
   chmod +x ./hw-bundle-util
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   curl -fLO https://bm-hw-testing-util-art.hb.ru-msk.vkcloud-storage.ru/hw-bundle-util/latest/hw-bundle-util_linux_arm64.tar.gz && \
   tar -xvf ./hw-bundle-util_linux_arm64.tar.gz && \
   chmod +x ./hw-bundle-util
   ```

   
   
   </tabpanel>
   </tabs>

1. Run `hw-bundle-util` with the required [parameters](../../concepts/hw-bundle-util#bare-metal-concepts-hw-bundle-util-launch). If it is run without additional parameters, the `bmaas-bundle.tar.gz` archive is created next to the `hw-bundle-util` executable file. If such a file already exists, it is overwritten.

   To get the most complete diagnostic data, it is recommended to run `hw-bundle-util` with superuser privileges using the `sudo` command:

   ```console
   sudo ./hw-bundle-util
   ```

1. Wait for `hw-bundle-util` to finish.
1. Check the [return code](../../concepts/hw-bundle-util#bare-metal-concepts-hw-bundle-util-exit-codes):

   ```console
   echo $?
   ```

   If all data is collected successfully, the output contains the code `0`.

1. Check the resulting report. To do this, unpack the report archive:

   ```console
   tar -xvf bmaas-bundle.tar.gz
   ```

1. Check the required files. For detailed information about the report contents, see [Report contents](../../concepts/hw-bundle-util#bare-metal-concepts-hw-bundle-util-report).
