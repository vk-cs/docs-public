# cert-operator пайдалану {params[number=1;position=prefix;anchor=mk8s-cert-operator]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Өздігінен қол қойылған сертификаттары бар контейнер тізілімдерінен образдарды жүктеу үшін [cert-operator](../../concepts/addons-and-settings/addons#mk8s-addons-cert-operator) аддонын пайдаланыңыз. Аддон тізілімге сенімді өзі қамтамасыз етеді.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-cert-operator-prepare]}


1. [Жасаңыз](/kz/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) Kubernetes кластерін өзекті нұсқада, егер бұл әлі жасалмаған болса.
1. `kubectl` көмегімен кластерге [қосыла алатыныңызға көз жеткізіңіз](../../connect/kubectl#mk8s-kubectl).
1. Егер бұл әлі жасалмаған болса, [cert-operator аддонын орнатыңыз](../../instructions/addons/advanced-installation/install-advanced-cert-operator#mk8s-install-advanced-cert-operator).
1. Тізілімнің CA-сертификатын PEM пішімінде дайындаңыз. Тізбек қажет болса, бірнеше сертификатты қатарынан біріктіріңіз.

   Аддон тек CA-сертификаттармен және олардың тізбектерімен жұмыс істейді. Клиенттік сертификаттар, жабық кілттер және өзара TLS аутентификациясы (mutual TLS, mTLS) пайдаланылмайды.

## 1. RegistryCertificate объектін жасаңыз {params[number=1.2;position=prefix;anchor=mk8s-cert-operator-create]}

1. Тізілімнің CA-сертификатын сипаттайтын `RegistryCertificate` түріндегі объект — `registry-certificate.yaml` манифестін жасаңыз:

   ```yaml
   apiVersion: crio.registry/v1alpha1
   kind: RegistryCertificate
   metadata:
     name: <ОБЪЕКТ_АТАУЫ>
   spec:
     host: <ТІЗІЛІМ_МЕКЕНЖАЙЫ>
     certificate: |
       -----BEGIN CERTIFICATE-----
       <СЕРТИФИКАТ_МАЗМҰНЫ>
       -----END CERTIFICATE-----
   ```

   Мұнда:

   - `<ОБЪЕКТ_АТАУЫ>` — кез келген бірегей атау. Объект бүкіл кластерге қатысты, сондықтан атаулар кеңістігі көрсетілмейді.
   - `<ТІЗІЛІМ_МЕКЕНЖАЙЫ>` — тізілімнің `host[:port]` пішіміндегі мекенжайы, мысалы, `registry.example.com:5000`.

      Тізілімнің бір мекенжайы үшін бірнеше объект жасалса, әліпби бойынша бірінші объект қолданылады. Объектідегі тізілім мекенжайы қате болса, объект қолданылмайды.

   - `<СЕРТИФИКАТ_МАЗМҰНЫ>` — CA-сертификаттың мазмұны.

      Объектідегі сертификат қате болса, ол қолданылмайды. Егер осы тізілім үшін бұрын CA-сертификат қолданылған болса, ол өзгеріссіз қалады.

1. Жасалған манифесті кластерде қолданыңыз:

   ```console
   kubectl apply -f registry-certificate.yaml
   ```

   Аддон CA-сертификатты барлық worker-түйіндерге тасымалдайды. Әдепкіде бұл 30 секундтан аспайды. Кейінірек объектідегі CA-сертификатты өзгертсеңіз, аддон түйіндердегі бұрынғы сертификатты жаңасымен ауыстырады.

## 2. Аддон жұмысын тексеріңіз {params[number=1.3;position=prefix;anchor=mk8s-cert-operator-check]}

Аддонның CA-сертификатты қолданғанына мына команданы орындау арқылы көз жеткізіңіз:

```console
kubectl describe regcert <ОБЪЕКТ_АТАУЫ>
```

Әр worker-түйін үшін CA-сертификатты қолдану күйі `State` өрісінде көрсетіледі:

- `Synced` — CA-сертификат қолданылды.
- `Failed` — CA-сертификат қолданылмады. Себебі `Message` өрісінде көрсетілген.

`cert-operator` көмегімен CA-сертификаттарды қолданудың ерекшеліктері мен шектеулері туралы толығырақ [Аддондар](../../concepts/addons-and-settings/addons#mk8s-addons-cert-operator) бөлімінен оқыңыз.

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.4;position=prefix;anchor=mk8s-cert-operator-delete]}

Жұмыс істеп тұрған кластер тарифтеледі және есептеу ресурстарын тұтынады. Егер cert-operator аддонының жұмысын тексеру үшін жасалған Kubernetes ресурстары енді қажет болмаса, оларды жойыңыз:

1. `RegistryCertificate` объектін жойыңыз:

   ```console
   kubectl delete regcert <ОБЪЕКТ_АТАУЫ>
   ```

   Аддон CA-сертификатты worker-түйіндерден жояды. Нәтижесінде CA-сертификат қолданылмайды, ал тізілім сенімді болудан қалады.

1. (Қосымша) [Аддонды жойыңыз](../../instructions/addons/manage-addons#mk8s-manage-addons-delete).

   Түйіндерге бұрыннан жазылған CA-сертификаттар қалады, бірақ `RegistryCertificate` объектілерін синхрондау тоқтайды. Синхрондауды жалғастыру үшін аддонды қайта [орнату](../../instructions/addons/advanced-installation/install-advanced-cert-operator#mk8s-install-advanced-cert-operator) қажет болады.


1. [Тоқтатыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) жасалған кластерді, оны кейінірек пайдалану үшін, немесе [жойыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) оны біржола.

