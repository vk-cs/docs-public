# kubectl көмегімен кластерге қосылу {params[number=1;position=prefix;anchor=k8s-kubectl]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


`kubectl` утилитасы Kubernetes кластерін пәрмен жолынан басқару бойынша барлық операциялар спектрін орындауға мүмкіндік береді. Толығырақ [Kubernetes ресми құжаттамасында](https://kubernetes.io/docs/reference/kubectl/).


Кластерге қосылу тәсілі оның IP мекенжайына байланысты:

* Егер кластерге сыртқы IP мекенжайы тағайындалса, оған интернетке қолжетімділігі бар кез келген хосттан қосылуға болады.
* Егер кластерге тек ішкі IP мекенжайы тағайындалса, оған тек VK Cloud ішіндегі хосттан — кластермен бір ішкі желіде орналасқан виртуалды машинадан қосылуға болады.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=k8s-kubectl-before-work]}

1. Кластерге қосылу жоспарланып отырған хостта, егер `kubectl` утилитасы әлі орнатылмаған болса, оны орнатыңыз.

   <warn>

   
   `kubectl` минорлық нұсқасы сіз қосылатын кластердің минорлық нұсқасынан бір бірліктен артық айырмашылығы жоқ екеніне көз жеткізіңіз. Мысалы, 1.32 нұсқасындағы `kubectl` 1.**31**, 1.**32** және 1.**33** нұсқаларындағы кластерлермен дұрыс жұмыс істейді.

   Толығырақ [Kubernetes ресми құжаттамасында](https://kubernetes.io/releases/version-skew-policy/#kubectl).
   

   </warn>
   


   <tabs>
   <tablist>
   <tab>Linux (curl)</tab>
   <tab>Linux (apt)</tab>
   <tab>Linux (yum)</tab>
   <tab>macOS (curl)</tab>
   <tab>macOS (Homebrew)</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

    1. `kubectl` утилитасының қажетті нұсқасын жүктеп алыңыз.

       1.33.0 нұсқасындағы кластермен үйлесімді `kubectl` утилитасын жүктеу пәрменінің мысалы:

       ```console
       curl -LO https://dl.k8s.io/release/v1.33.0/bin/linux/amd64/kubectl
       ```

    1. `kubectl` екілік файлын орындалатын етіңіз:

       ```console
       sudo chmod +x ./kubectl
       ```

    1. Бұл файлды `PATH` орта айнымалысында қамтылған директорияға, мысалы, `/usr/local/bin` ішіне орналастырыңыз:

       ```console
       sudo mv ./kubectl /usr/local/bin/kubectl
       ```

    1. Пәрменді орындап, `kubectl` нұсқасын тексеріңіз:

       ```console
       kubectl version
       ```

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. Kubernetes репозиторийін қосыңыз:

        1. `apt` пайдалану үшін қажетті бумаларды орнатыңыз:

           ```console
           sudo apt-get update
           sudo apt-get install -y apt-transport-https ca-certificates curl gnupg
           ```

        1. Репозиторий баптаулары бар файлды жасаңыз. 1.33.0 нұсқасындағы кластерлерге арналған пәрмендер мысалы:

           ```console
           curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.33/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
           sudo chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg
           echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.33/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
           sudo chmod 644 /etc/apt/sources.list.d/kubernetes.list
           ```

        1. Бумалар тізімін жаңартыңыз:

           ```console
           sudo apt-get update
           ```

    1. `kubectl` орнатыңыз:

       ```console
       sudo apt-get install -y kubectl
       ```

       <info>

       
       Орнатуға қолжетімді барлық нұсқалардың тізімін `sudo apt-cache policy kubectl` пәрмені арқылы алуға болады.
       

       </info>

    1. Пәрменді орындап, `kubectl` нұсқасын тексеріңіз:

       ```console
       kubectl version
       ```

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. Kubernetes репозиторийін қосыңыз. 1.33.0 нұсқасындағы кластерлерге арналған пәрмендер мысалы:

       ```console
       cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
       [kubernetes]
       name=Kubernetes
       baseurl=https://pkgs.k8s.io/core:/stable:/v1.33/rpm/
       enabled=1
       gpgcheck=1
       gpgkey=https://pkgs.k8s.io/core:/stable:/v1.33/rpm/repodata/repomd.xml.key
       EOF
       ```

    1. `kubectl` орнатыңыз:

       ```console
       sudo yum install -y kubectl
       ```

       <info>

       
       Орнатуға қолжетімді барлық нұсқалардың тізімін `yum --showduplicates list kubectl` пәрмені арқылы алуға болады.
       

       </info>

    1. Пәрменді орындап, `kubectl` нұсқасын тексеріңіз:

       ```console
       kubectl version
       ```

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. `kubectl` утилитасының қажетті нұсқасын жүктеп алыңыз.

       1.33.0 нұсқасындағы кластермен үйлесімді `kubectl` утилитасын жүктеу пәрмендерінің мысалдары:

       * Intel:

         ```console
         curl -LO https://dl.k8s.io/release/v1.33.0/bin/darwin/amd64/kubectl
         ```

       * Apple Silicon:

         ```console
         curl -LO https://dl.k8s.io/release/v1.33.0/bin/darwin/arm64/kubectl
         ```

    1. `kubectl` екілік файлын орындалатын етіңіз:

       ```console
       sudo chmod +x ./kubectl
       ```

    1. Бұл файлды `PATH` орта айнымалысында қамтылған директорияға, мысалы, `/usr/local/bin` ішіне орналастырыңыз:

       ```console
       sudo mv ./kubectl /usr/local/bin/kubectl
       ```

    1. Пәрменді орындап, `kubectl` нұсқасын тексеріңіз:

       ```console
       kubectl version
       ```

   
   
   </tabpanel>
   <tabpanel>
   
   

    1. Орнату пәрмендерінің бірін орындаңыз:

       ```console
       brew install kubectl
       ```

       Немесе:

       ```console
       brew install kubernetes-cli
       ```

    1. Пәрменді орындап, `kubectl` нұсқасын тексеріңіз:

       ```console
       kubectl version
       ```
   
   
   </tabpanel>
   <tabpanel>
   
   

    1. `kubectl` утилитасының қажетті нұсқасын жүктеп алыңыз.

       1.33.0 нұсқасындағы кластермен үйлесімді `kubectl` утилитасын жүктеу пәрменінің мысалы:

       ```console
       curl -LO https://dl.k8s.io/release/v1.33.0/bin/windows/amd64/kubectl.exe
       ```

    1. `PATH` орта айнымалысында `kubectl.exe` файлы жүктелген директорияны көрсетіңіз:

       1. **Бастау -> Бұл компьютер -> Қасиеттер -> Жүйенің қосымша параметрлері -> Орта айнымалылары -> Жүйелік айнымалылар** мәзір бөліміне өтіңіз.
       1. `kubectl.exe` файлы бар директорияға жолды қосып, `PATH` айнымалысының мәнін өзгертіңіз.

       <info>

       
       Docker Desktop for Windows `PATH` орта айнымалысына `kubectl` бағдарламасының өз нұсқасын қосады. Егер Docker Desktop орнатылған болса:

       * не жүктелген файлға жолды Docker Desktop орнатушысы қосқан жазбаның алдына қойыңыз;
       * не Docker Desktop-пен бірге жеткізілетін `kubectl` файлын жойыңыз.
       

       </info>

    1. Пәрменді орындап, `kubectl` нұсқасын тексеріңіз:

       ```console
       kubectl version
       ```

   
   
   </tabpanel>
   </tabs>
   


1. [Single Sign-On (SSO)](../../concepts/access-management#k8s-access-management) пайдаланып қосылу үшін қажет нәрсенің бәрін дайындаңыз.

    1. Кластерге қосылу жоспарланып отырған хостта, егер `client-keystone-auth` плагині әлі орнатылмаған болса, оны орнатыңыз:

       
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

    1. Сізде Kubernetes кластерлерімен жұмыс істеу үшін [қажетті рөл](../../../../access/iam/concepts/rolesandpermissions#iam-concepts-rolesandpermissions) бар екенін тексеріңіз. Мұндай рөл болмаса, жобаның иесінен немесе суперәкімшісінен оны сізге қосуды сұраңыз.
    1. [API арқылы қатынауды белсендіріңіз](../../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate).


## Кластерге қосылу {params[number=1.2;position=prefix;anchor=k8s-kubectl-connect]}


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

1. Конфигурация файлының жолын `$KUBECONFIG` орта айнымалысында көрсетіңіз:

   <tabs>
   <tablist>
   <tab>Linux (bash)/macOS (zsh)</tab>
   <tab>Windows (PowerShell)</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   export KUBECONFIG=/home/user/.kube/kubernetes-cluster-1234_kubeconfig.yaml
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   $env:KUBECONFIG = 'C:\Users\user\.kube\kubernetes-cluster-1234_kubeconfig.yaml'
   ```

   
   
   </tabpanel>
   </tabs>
      


## Кластерге қосылуды тексеру {params[number=1.3;position=prefix;anchor=k8s-kubectl-check-connection]}

<tabs>
<tablist>
<tab>Kubernetes 1.23 және одан жоғары нұсқасы</tab>
<tab>Kubernetes 1.22 және одан төмен нұсқасы</tab>
</tablist>
<tabpanel>



Хостта:

1. Пәрменді орындаңыз:

   ```console
   kubectl cluster-info
   ```

1. VK Cloud жеке кабинетіне арналған пайдаланушы құпиясөзін енгізіңіз.

   Бұл кластерге қосылған кезде [аутентификация](../../concepts/access-management#k8s-access-management) үшін қажет.

</tabpanel>
<tabpanel>



Хостта мына пәрменді орындаңыз:

```console
kubectl cluster-info
```

</tabpanel>
</tabs>

Егер кластер қалыпты жұмыс істеп тұрса және `kubectl` онымен жұмыс істеуге бапталған болса, ұқсас ақпарат шығарылады:

```text
Kubernetes control plane is running at...
CoreDNS is running at...
To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
```

