# Headlamp арқылы кластерге қосылу {params[number=1;position=prefix;anchor=mk8s-headlamp]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Headlamp](https://headlamp.dev/) — бұл Managed Containers қызметіндегі Kubernetes кластерлерін басқаруға арналған графикалық интерфейс (GUI). Headlamp — Lens-тің заманауи және икемді баламасы, ол кластердің ресурстарын `kubectl` қолмен енгізген командаșыз браузерде немесе жергілікті қосымшада қарауға және өңдеуге мүмкіндік береді.

Headlamp-ті екі тәсілмен орнатуға болады:

- Тікелей кластерге ([In-cluster](https://headlamp.dev/docs/latest/installation/in-cluster/) режимі). Бұл режимде Headlamp Kubernetes кластеріне бір под түрінде орнатылады. Бұл подтың ішінде Headlamp Kubernetes API проксиі ретінде жұмыс істейді: браузер Headlamp-ке жүгінеді, ал ол Kubernetes API-серверіне жүгінеді. Бұл режимде әр пайдаланушының құрылғысына қосымша орнатудың қажеті жоқ, пайдаланушылар тобы үшін кластерге орталықтандырылған қолжетімділікті конфигурациялауға болады.

- Жергілікті түрде өз компьютеріңізге қосымша ретінде ([Desktop](https://headlamp.dev/docs/latest/installation/desktop/) режимі). Бұл режимде Headlamp іске қосылғанда фонахта жергілікті Headlamp сервері де, қосымша терезесі түріндегі веб-интерфейс де іске қосылады. Бұл режим өнімділігі жоғарырақ және кластермен жеке жұмыс істеуге ең қолайлы.

Толығырақ [Headlamp ресми құжаттамасында](https://headlamp.dev/docs/latest/).

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-headlamp-in-cluster-prep]}

<tabs>
<tablist>
<tab>Кластерге орнату</tab>
<tab>Жергілікті орнату</tab>
</tablist>
<tabpanel>



1. Егер әлі жасалмаса, [кластерді жасаңыз](../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2).
1. [`kubectl` көмегімен кластерге қосыла алатыныңызға көз жеткізіңіз](../kubectl#mk8s-kubectl-check-connection).
1. Кластерге қосылуды жоспарлап отырған хостта `kauthproxy` утилитасы әлі орнатылмаған болса, оны орнатыңыз:

    1. Қажетті нұсқаның архивін [релиздер бетінен](https://github.com/int128/kauthproxy/releases) жүктеңіз:

        * Linux үшін: `kauthproxy_linux_....zip`;
        * macOS үшін: `kauthproxy_darwin_....zip`;
        * Windows үшін: `kauthproxy_windows_....zip`.

    1. Архивті ашыңыз.

    1. Орындалатын файлды `PATH` орта айнымалысына кіретін директорияға орналастырыңыз, мысалы:

        * Linux және macOS үшін: `/usr/local/bin` ішіне;
        * Windows үшін: `C:\` ішіне.

1. Кластерге қосылуды жоспарлап отырған хостта, егер әлі жасалмаса, [Helm клиентін орнатыңыз](../../install-tools/helm#mk8s-helm).

</tabpanel>
<tabpanel>



1. Егер әлі жасалмаса, [кластерді жасаңыз](../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2).
1. [API арқылы қолжетімділік іске қосылғанына көз жеткізіңіз](../../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate).
1. [Single Sign-On (SSO)](../../concepts/access-management#mk8s-access-management) қолданып кластерге қосылу үшін `client-keystone-auth` плагинін орнатыңыз:

   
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

</tabpanel>
</tabs>

## Headlamp-ті орнату {params[number=1.2;position=prefix;anchor=mk8s-headlamp-install]}

<tabs>
<tablist>
<tab>Кластерге орнату</tab>
<tab>Жергілікті орнату</tab>
</tablist>
<tabpanel>



1. Headlamp репозиторийін қосыңыз:

   ```console
   helm repo add headlamp https://kubernetes-sigs.github.io/headlamp/
   helm repo update
   ```

1. `headlamp` атау кеңістігін жасаңыз және оған Headlamp-ті орнатыңыз:

   ```console
   helm install my-headlamp headlamp/headlamp --namespace headlamp --create-namespace
   ```

1. Headlamp орнатылған под іске қосылғанына көз жеткізіңіз:

   ```console
   kubectl get pods -n headlamp
   ```

   Команда шығысында подтың статусы `Running` болуы керек.

Кластерге Headlamp орнатудың басқа тәсілдері [ресми құжаттамада](https://headlamp.dev/docs/latest/installation/in-cluster/) қолжетімді.

</tabpanel>
<tabpanel>



[Ресми құжаттамада](https://headlamp.dev/docs/latest/installation/desktop/) сипатталған тәсілдердің бірімен Headlamp-ті құрылғыңызға орнатыңыз.

</tabpanel>
</tabs>

## Кластерге қосылу {params[number=1.3;position=prefix;anchor=mk8s-headlamp-in-cluster-connect]}

<tabs>
<tablist>
<tab>Кластерге орнату</tab>
<tab>Жергілікті орнату</tab>
</tablist>
<tabpanel>



1. Хостта терминалдың бөлек сессиясында команданы орындаңыз:

   ```console
   kauthproxy -n headlamp http://my-headlamp.svc
   ```

   Бұл терминал сессиясын жаппаңыз, әйтпесе Headlamp веб-интерфейсіне қолжетімділік жоғалады.

1. Егер ол `kubeconfig` конфигурация файлына жазылмаса, VK Cloud жеке кабинетінің құпиясөзін енгізіңіз. `kauthproxy` бұл құпиясөзді мерзімді түрде қайта сұрайды.

Қосылғаннан кейін Headlamp веб-интерфейсі ашылады.

</tabpanel>
<tabpanel>



   


1. Кластерге қолжетімділіктің құпиясөзін тәсілдердің бірімен көрсетіңіз:

   <tabs>
   <tablist>
   <tab>kubeconfig</tab>
   <tab>Уақытша орта айнымалысы</tab>
   <tab>Тұрақты орта айнымалысы</tab>
   </tablist>
   <tabpanel>
   
   

   Бұл тәсіл нақты бір кластерге қосылу үшін құпиясөзді көрсетуге мүмкіндік береді.

   Кластердің конфигурация файлында құпиясөзді көрсетіңіз:

    1. `config.yaml` файлын ашыңыз.
    1. `#` белгісін жойып, жолдардағы түсіндірмесізді алыңыз:

       ```yaml
       # - name: "OS_PASSWORD"

#  value: "put your password here"
       ```
    1. VK Cloud жеке кабинетіне авторизацияланғанда пайдаланатын құпиясөзді көрсетіңіз.

   
   
   </tabpanel>
   <tabpanel>
   
   

   Бұл тәсіл терминал сессиясында құпиясөзді көрсетуге мүмкіндік береді. Құпиясөзді бірнеше кластерге қосылу үшін пайдалануға болады, бірақ тек сессия жұмыс істеп тұрған уақытта.

   Терминал сессиясын ашып, консольде құпиясөзді көрсетіңіз:

   <tabs>
   <tablist>
   <tab>Windows</tab>
   <tab>Linux</tab>
   </tablist>
   <tabpanel>
   
   

      ```console
      $env:OS_PASSWORD = "<ҚҰПИЯСӨЗ>"
      ```

   Мұнда `<ҚҰПИЯСӨЗ>` — VK Cloud жеке кабинетіне авторизациялану үшін сіздің құпиясөзіңіз.

   
   
   </tabpanel>
   <tabpanel>
   
   

      ```console
      export OS_PASSWORD=<ҚҰПИЯСӨЗ>
      ```

   Мұнда `<ҚҰПИЯСӨЗ>` — VK Cloud жеке кабинетіне авторизациялану үшін сіздің құпиясөзіңіз.

   
   
   </tabpanel>
   </tabs>

   
   
   </tabpanel>
   <tabpanel>
   
   

   Бұл тәсіл пайдаланушының тұрақты айнымалыларында құпиясөзді көрсетуге мүмкіндік береді. Құпиясөзді бірнеше кластерге қосылу үшін, терминал сессиясына тәуелсіз, пайдалануға болады.

   <tabs>
   <tablist>
   <tab>Windows</tab>
   <tab>Linux</tab>
   <tab>macOS</tab>
   </tablist>
   <tabpanel>
   
   

    1. Кластерге қосылуды жоспарлап отырған хостта **Пуск** → **Параметрлер** бөлімін ашыңыз.
    1. Іздеу жолынан **Ағымдағы пайдаланушының орта айнымалыларын өзгерту** опциясын таңдаңыз.
    1. **Пайдаланушының орта айнымалылары** терезесінде жаңа айнымалыны қосыңыз:

        * **Аты**: `OS_PASSWORD`;
        * **Мәні**: VK Cloud жеке кабинетіне авторизациялану үшін сіздің құпиясөзіңіз.

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. `~/.bashrc` файлын ашыңыз.
    1. Файлға жолды қосыңыз:

       ```console
       export OS_PASSWORD=<ҚҰПИЯСӨЗ> 
       ```

       Мұнда `<ҚҰПИЯСӨЗ>` — VK Cloud жеке кабинетіне авторизациялану үшін сіздің құпиясөзіңіз.

    1. Өзгерістерді сақтаңыз.

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. `.bashrc` немесе `.zshrc` файлын ашыңыз.
    1. Файлға жолды қосыңыз:

       ```console
       export OS_PASSWORD=<ҚҰПИЯСӨЗ> 
       ```

       Мұнда `<ҚҰПИЯСӨЗ>` — VK Cloud жеке кабинетіне авторизациялану үшін сіздің құпиясөзіңіз.

    1. Өзгерістерді сақтаңыз.

   
   
   </tabpanel>
   </tabs>

   
   
   </tabpanel>
   </tabs>

1. Headlamp қосымшасын іске қосыңыз. Онда бұрын жүктеп алған конфигурация файлы бар кластердің беті автоматты түрде ашылады. Егер бірненде көп кластерді көрсетсеңіз, қажеттісін қолмен таңдаңыз.

</tabpanel>
</tabs>