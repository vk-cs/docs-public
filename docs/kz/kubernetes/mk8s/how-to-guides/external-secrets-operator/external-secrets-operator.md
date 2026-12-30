# Пайдалану External Secrets Operator {params[number=1;position=prefix;anchor=mk8s-external-secrets-operator]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[External Secrets Operator](../../concepts/addons-and-settings/addons#mk8s-addons-eso) аддонын қолданып, VK Cloud [құпия менеджері](/kz/security/secret-manager/concepts/about#sm-about "change-lang") сақталған Kubernetes секреттерімен синхронизацияны баптаңыз.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-eso-prepare]}

1. [Жоқ болса](../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) жаңа нұсқасы бар кластер жасаңыз.
1. Кластерге `kubectl` арқылы қосыла алатыныңызға көз [жеткізіңіз](../../connect/kubectl#mk8s-kubectl).
1. [External Secrets Operator аддонын орнатыңыз](../../instructions/addons/advanced-installation/install-advanced-eso#mk8s-install-advanced-eso), егер бұрын жасалмаған болса.
1. [API арқылы қолжетімділікті қосыңыз](../../../../tools-for-using-services/api/rest-api/enable-api#rest-api-enable-activate), егер бұрын жасалмаған болса.

## 1. Секрет менеджерінде секрет жасаңыз {params[number=1.2;position=prefix;anchor=mk8s-eso-kms]}

VK Cloud құпия менеджерінде құпия [жасаңыз](/kz/security/secret-manager/instructions/manage-secret#sm-manage-create "change-lang") және оған ерікті кілттерді қосыңыз. Әрі қарай, мысал үшін `external-secret` идентификаторы бар құпия қолданылады.

## 2. Kubernetes секретін жасаңыз {params[number=1.3;position=prefix;anchor=mk8s-eso-create]}

1. `external-secrets-operator` namespace жасаңыз, егер бұрын жасалмаған болса:

   ```console
   kubectl create namespace external-secrets-operator
   ```

1. VK Cloud секреттер менеджеріне қол жеткізу паролін сақтайтын `password.yaml` манифестін жасаңыз:

   ```yaml
   apiVersion: v1
   kind: Secret
   metadata:
     name: password
     namespace: external-secrets-operator
   type: Opaque
   data:
     password: <ПАРОЛЬ_ОТ_ЛК>
   ```

   Мұнда `<ПАРОЛЬ_ОТ_ЛК>` — VK Cloud жеке кабинетіңіздің паролі base64 кодтауымен.

1. Жасалған манифестті кластерде қолданыңыз:

   ```console
   kubectl apply -f password.yaml
   ```

## 3. SecretStore жасаңыз {params[number=1.4;position=prefix;anchor=mk8s-eso-store]}

1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Беттің басындағы пайдаланушы атына басып, **Жоба параметрлері** таңдаңыз.
1. **API арқылы қолжетімділік** бетіне өтіп, келесі мәндерді көшіріп алыңыз:

    - **Project ID**;
    - **User Domain Name**;
    - **Username**.

1. `secretstore.yaml` манифестін жасаңыз — `SecretStore` типті объект, бұл VK Cloud секреттер менеджеріне қалай қосылу керектігін сипаттайды:

   ```yaml
   apiVersion: external-secrets.io/v1
   kind: SecretStore
   metadata:
     name: secret-store
     namespace: external-secrets-operator
   spec:
     provider:
       vk:
         projectID: <PROJECT_ID>
         url: <BASE_URL>
         auth:
           domain: <USER_DOMAIN_NAME>
           username: <USERNAME>
           password:
             key: password
             name: password
      ```

   Мұнда:

    - `<PROJECT_ID>`, `<USER_DOMAIN_NAME>` және `<USERNAME>` — жоба параметрлерінен көшіріп алған мәндеріңіз.
    - `<BASE_URL>` — аймаққа байланысты [мекенжай](../../../../tools-for-using-services/account/concepts/regions#tools-account-concepts-regions):
        - `https://msk.cloud.vk.ru` Мәскеу аймағы үшін;
        - `https://kz.cloud.vk.kz` Қазақстан аймағы үшін.

1. Жасалған манифестті кластерде қолданыңыз:

   ```console
   kubectl apply -f secretstore.yaml
   ```

## 4. ExternalSecret жасаңыз {params[number=1.5;position=prefix;anchor=mk8s-eso-external]}

1. `externalsecret.yaml` манифестін жасаңыз — `ExternalSecret` типті объект, бұл секретті қай `SecretStore`-дан жүктеу керектігін және оны қалай жаңарту керектігін сипаттайды:

   ```yaml
   apiVersion: external-secrets.io/v1
   kind: ExternalSecret
   metadata:
     name: external-secret
     namespace: external-secrets-operator
   spec:
     refreshInterval: 5m
     secretStoreRef:
       name: secret-store
       kind: SecretStore
     target:
       name: external-secret
       creationPolicy: Owner
     data:
       - secretKey: <ИМЯ_КЛЮЧА_В_СЕКРЕТЕ>
         remoteRef:
           key: "<ID_СЕКРЕТА>"
           property: <КЛЮЧ_СЕКРЕТА>
   ```   

   Мұнда:

    - `<ИМЯ_КЛЮЧА_В_СЕКРЕТЕ>` — жасалатын Kubernetes секретіндегі кілт аты. Мысалы: `password`.
    - `<ID_СЕКРЕТА>` — VK Cloud секреттер менеджерінде бұрын [жасаған](#mk8s-eso-kms) секретіңіздің идентификаторы. Міндетті түрде қос тырнақшаға алу керек: `""`.
    - `<КЛЮЧ_СЕКРЕТА>` — VK Cloud секреттер менеджеріндегі секреттегі кілт, оның мәнін Kubernetes секретімен синхронизациялау қажет.

   Мысалы, VK Cloud секреттер менеджерінде `external-secret` идентификаторы бар секретте мынадай жұптар сақталады: `key1: value1`, `key2: value2`, `key3: value3`. Егер Kubernetes секретінде `value2` мәні жаңартылсын деп қаласаңыз, `property` өрісіне `key2` жазыңыз:

   ```yaml
   key: external-secret
   property: key2
   ```

1. Жасалған манифестті кластерде қолданыңыз:

   ```console
   kubectl apply -f externalsecret.yaml
   ```

Kubernetes-те `external-secret` аты бар жаңа `Secret` типті объект жасалады. Аддон әр бес минут сайын VK Cloud секреттер менеджеріндегі секреттегі көрсетілген өрістің мәнін тексереді. Егер мән өзгерсе, аддон оны автоматты түрде Kubernetes секретінде жаңартады.

## 5. Барлық секрет кілттерін синхронизациялау үшін ExternalSecret жасаңыз {params[number=1.6;position=prefix;anchor=mk8s-eso-secrets-all]}

1. `externalsecretall.yaml` манифестін жасаңыз. Оның көмегімен VK Cloud секреттер менеджерінде жасаған секретіңізден барлық жұп мәндерді синхронизациялай аласыз.

   ```yaml
   apiVersion: external-secrets.io/v1
   kind: ExternalSecret
   metadata:
     name: external-secret-all
     namespace: external-secrets-operator
   spec:
     refreshInterval: 5m
     secretStoreRef:
       name: secret-store
       kind: SecretStore
     target:
       name: external-secret-all
       creationPolicy: Owner
     dataFrom:
       - extract:
           key: "<ID_СЕКРЕТА>"
   ```

1. Жасалған манифестті кластерде қолданыңыз:

   ```console
   kubectl apply -f externalsecretall.yaml
   ```

Kubernetes-те `external-secret-all` аты бар жаңа `Secret` типті объект жасалады. Аддон әр бес минут сайын VK Cloud секреттер менеджеріндегі секреттің барлық кілттерінің мәнін тексереді. Егер олардың мәндері өзгерсе, аддон оларды автоматты түрде Kubernetes секретінде жаңартады.

## 6. Аддон жұмысын тексеріңіз {params[number=1.7;position=prefix;anchor=mk8s-eso-check]}

1. External Secrets Operator секреттерді синхронизалағанын мына командамен тексеріңіз:

   ```console
   kubectl -n external-secrets-operator get secret
   ```

   Команда шығысында бұрын жасалған `external-secret` және `external-secret-all` аты бар секреттер болуы керек:

   ```text
   NAME                       TYPE     DATA    AGE
   external-secret            Opaque   1       ...
   external-secret-all        Opaque   2       ...
   external-secrets-webhook   Opaque   4       ...
   password                   Opaque   1       ...
   ```

1. Құпияларда қажетті деректер бар екеніне көз жеткізіңіз:

   ```console
   kubectl -n external-secrets-operator get secret external-secret -o yaml
   kubectl -n external-secrets-operator get secret external-secret-all -o yaml
   ``` 

## Қолданылмайтын ресурстарды жойыңыз {params[number=1.8;position=prefix;anchor=mk8s-eso-delete]}

Жұмыс істеп тұрған кластер тарификацияланады және есептеу ресурстарын тұтынады. Егер External Secrets Operator аддонының жұмысын тексеру үшін жасалған Kubernetes ресурстары сізге қажет болмаса, оларды жойыңыз:

1. `external-secrets-operator` namespace және оған байланысты ресурстарды жойыңыз:

   ```console
   kubectl delete namespace external-secrets-operator
   ```


1. [Тоқтатыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) жасалған кластерді, оны кейінірек пайдалану үшін, немесе [жойыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) оны біржола.
