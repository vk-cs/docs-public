# Lens көмегімен кластерге қосылу {params[number=1;position=prefix;anchor=mk8s-lens]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Lens](https://k8slens.dev/) — Kubernetes кластерлерін визуализациялау және мониторинг жүргізуге арналған платформа. Ол кластерге қатысты ресурстардың, оқиғалардың, метрикалардың және басқа да деректердің күйін көруге арналған ыңғайлы интерфейс ұсынады.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-lens-before-work]}

1. Қосылу қажет Kubernetes кластерін [жасаңыз](../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) немесе [жеке кабинеттегі](https://kz.cloud.vk.kz/app/) **Kubernetes кластерлері → Kubernetes кластерлері** бетінде тізімнен қажетті кластерді таңдаңыз.
1. Кластерге қосылу жоспарланып отырған хостта, егер Lens әлі орнатылмаған болса, [Lens орнатыңыз](https://docs.lenshq.io/k8slens/getting-started/install-lens/).
1. [API арқылы қолжетімділік белсендірілгеніне](../../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate) көз жеткізіңіз.
1. [Single Sign-On (SSO)](../../concepts/access-management#mk8s-access-management) арқылы кластерге қосылу үшін `client-keystone-auth` плагинін орнатыңыз:

   
   <tabs>
   <tablist>
   <tab>Linux (bash)</tab>
   <tab>macOS (zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   
   
   1. `zip` және `unzip` пакеттері орнатылмаған болса, оларды орнатыңыз:
   
      ```console
      sudo apt install zip unzip
      ```
   
   1. Терминалда келесі пәрменді орындаңыз:
   
      ```console
      curl -sSL \
        https://hub.mcs.mail.ru/repository/client-keystone-auth/latest/linux/client-install.sh \
      | bash
      ```
   
      `keystone-auth` утилитасын орнату басталады.
   
   1. Егер `bash`-тен өзгеше командалық қабықты пайдалансаңыз, утилитаға дейінгі жолды `PATH` орта айнымалысына қосыңыз.
   
   1. Командалық қабықты қайта іске қосыңыз немесе `source` пәрменін орындаңыз.
   
      Қажетті пәрмендер бойынша нұсқау орнату аяқталғаннан кейін көрсетіледі.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. Терминалда келесі пәрменді орындаңыз:
   
      ```console
      curl -sSL \
        https://hub.mcs.mail.ru/repository/client-keystone-auth/latest/linux/client-install.sh \
      | bash
      ```
   
      `keystone-auth` утилитасын орнату басталады.
   
   1. Егер `zsh`-тен өзгеше командалық қабықты пайдалансаңыз, утилитаға дейінгі жолды `PATH` орта айнымалысына қосыңыз.
   
   1. Командалық қабықты қайта іске қосыңыз немесе `source` пәрменін орындаңыз.
   
      Қажетті пәрмендер бойынша нұсқау орнату аяқталғаннан кейін көрсетіледі.
   
   
   
   </tabpanel>
   <tabpanel>
   
   
   
   1. PowerShell ішінде келесі пәрменді орындаңыз:
   
      ```console
      iex (New-Object System.Net.WebClient).DownloadString( `
      'https://hub.mcs.mail.ru/repository/client-keystone-auth/latest/windows/client-install.ps1' `
      )
   
      ```
   
      `keystone-auth` утилитасын орнату басталады.
   
   1. Сұрауға жауап ретінде `Y` енгізіп, утилита директориясын `PATH` орта айнымалысына қосуды растаңыз:
   
      ```text
      Add client-keystone-auth installation dir to your PATH? [Y/n]
      ```
   
   
   
   </tabpanel>
   </tabs>

## Кластерге қосылу {params[number=1.2;position=prefix;anchor=mk8s-lens-connect]}


Кластерге қосылу жоспарланып отырған хостта мына әрекеттерді орындаңыз:

1. Кластердің конфигурация файлын жүктеп алыңыз:

    1. Кластерге қосылатын пайдаланушы аккаунтымен [VK Cloud жеке кабинетіне](https://kz.cloud.vk.kz/app/) өтіңіз.
    1. Қажетті кластер орналасқан жобаны таңдаңыз.
    1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
    1. Қажетті кластер үшін ![ ](/kz/assets/more-icon.svg "inline") батырмасын басып, **Кластерге қол жеткізу үшін Kubeconfig алу** тармағын таңдаңыз.

   Конфигурация файлы әрбір жаңа кластер үшін автоматты түрде жасалады және `<кластер атауы>_kubeconfig.yaml` пішіміндегі атауға ие болады.

   Бұдан әрі жүктеп алынған файлдың атауы `kubernetes-cluster-1234_kubeconfig.yaml` және ол `C:\Users\user\.kube` директориясында (Windows үшін) немесе `/home/user/.kube` директориясында (Linux және macOS үшін) орналасқан деп есептеледі. Қажет болса, төменде келтірілген командаларды түзетіңіз.   

1. Конфигурация файлында басқа пайдаланушыларға қолжетімді болмауы тиіс сезімтал ақпарат бар. Сондықтан осы файлға қол жеткізу құқықтарын шектеңіз:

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


1. Кластерге қолжеткізу үшін құпиясөзді мына тәсілдердің бірімен көрсетіңіз:

   <tabs>
   <tablist>
   <tab>kubeconfig</tab>
   <tab>Уақытша орта айнымалысы</tab>
   <tab>Тұрақты орта айнымалысы</tab>
   </tablist>
   <tabpanel>
   
   

   Бұл тәсіл белгілі бір кластерге қосылу үшін құпиясөзді көрсетуге мүмкіндік береді.

   Құпиясөзді кластер конфигурациясы файлында көрсетіңіз:

      1. `kubernetes-cluster-1234_kubeconfig.yaml` файлын ашыңыз.
      1. Келесі жолдардан комментарийді алып тастаңыз:

         ```yaml
         #- name: "OS_PASSWORD"
         #  value: "put your password here"
         ```
      1. VK Cloud жеке кабинетінде авторизациядан өтуге арналған құпиясөзіңізді көрсетіңіз.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Бұл тәсіл құпиясөзді терминал сессиясында көрсетуге мүмкіндік береді. Құпиясөз бірнеше кластер үшін пайдаланылуы мүмкін, бірақ тек сессия жұмыс істеп тұрған уақытта ғана.

   Терминал сессиясын ашып, консольде құпиясөзді көрсетіңіз:

      <tabs>
      <tablist>
      <tab>Windows</tab>
      <tab>Linux</tab>
      </tablist>
      <tabpanel>
      
      

      ```console
      $env:OS_PASSWORD = "<ПАРОЛЬ>"
      ```

      Мұнда `<ПАРОЛЬ>` — VK Cloud жеке кабинетінде авторизациядан өтуге арналған құпиясөзіңіз.

      
      
      </tabpanel>
      <tabpanel>
      
      

      ```console
      export OS_PASSWORD=<ПАРОЛЬ>
      ```

      Мұнда `<ПАРОЛЬ>` — VK Cloud жеке кабинетінде авторизациядан өтуге арналған құпиясөзіңіз.

      
      
      </tabpanel>
      </tabs>

   
   
   </tabpanel>
   <tabpanel>
   
   

   Бұл тәсіл құпиясөзді пайдаланушының тұрақты айнымалыларында көрсетуге мүмкіндік береді. Құпиясөз бірнеше кластерге қосылу үшін терминал сессиясына қарамастан пайдаланылуы мүмкін.

      <tabs>
      <tablist>
      <tab>Windows</tab>
      <tab>Linux</tab>
      <tab>MacOS</tab>
      </tablist>
      <tabpanel>
      
      

      1. Кластерге қосылу жоспарланып отырған хостта **Бастау** → **Параметрлер** тармағын ашыңыз.
      1. Іздеу жолағында **Ағымдағы пайдаланушының орта айнымалыларын өзгерту** тармағын таңдаңыз. 
      1. **Пайдаланушының орта айнымалылары** терезесінде жаңа айнымалыны қосыңыз:

         * **Атауы**: `OS_PASSWORD`;
         * **Мәні**: VK Cloud жеке кабинетінде авторизациядан өтуге арналған құпиясөзіңіз.

      
      
      </tabpanel>
      <tabpanel>
      
      

      1. `~/.bashrc` файлын ашыңыз.
      1. Файлға мына жолды қосыңыз:

         ```console
         export OS_PASSWORD=<ПАРОЛЬ> 
         ```

         Мұнда `<ПАРОЛЬ>` — VK Cloud жеке кабинетінде авторизациядан өтуге арналған құпиясөзіңіз.

      1. Өзгерістерді сақтаңыз.

      
      
      </tabpanel>
      <tabpanel>
      
      

      1. `.bashrc` немесе `.zshrc` файлын ашыңыз.
      1. Файлға мына жолды қосыңыз:

         ```console
         export OS_PASSWORD=<ПАРОЛЬ> 
         ```

         Мұнда `<ПАРОЛЬ>` — VK Cloud жеке кабинетінде авторизациядан өтуге арналған құпиясөзіңіз.

      
      
      </tabpanel>
      </tabs>

   
   
   </tabpanel>
   </tabs>

1. Lens іске қосып, **Catalog** бөліміне өтіңіз.

   <warn>

   

   Егер сіз құпиясөзді уақытша орта айнымалыларына қосқан болсаңыз, онда Lens бағдарламасын сол терминал сессиясынан `lens-desktop` пәрменімен іске қосу керек.

   

   </warn>

1. Кластерге мына тәсілдердің бірімен қосылыңыз:

   * Егер kubeconfig сақталатын директориямен синхрондау бапталған болса, кластер тізімге автоматты түрде қосылады.
   * Егер синхрондау бапталмаған болса: kubeconfig-пен синхрондауды іске қосып, VK Cloud жеке кабинетінен бұрын жүктелген файлды таңдаңыз. 

Қосылғаннан кейін кластер беті ашылады.
