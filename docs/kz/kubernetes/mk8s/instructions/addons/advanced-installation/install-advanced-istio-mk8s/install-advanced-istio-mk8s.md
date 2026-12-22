# Istio {params[number=1;position=prefix;anchor=mk8s-install-advanced-istio-mk8s]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Дайындық қадамдар {params[number=1.1;position=prefix;anchor=mk8s-install-advanced-istio-mk8s-prepare]}


1. Аддонды орнату үшін жеткілікті ресурстарыңыз бар екеніне көз жеткізу мақсатында оның [жүйелік талаптарымен](/kz/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) танысыңыз.

1. (Қосымша) worker-түйіндер топтарын [қолмен масштабтауды орындаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-vertical-worker-nodes) немесе [автоматты масштабтауды баптаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-horizontal-autoscaling-worker-nodes).

## Аддонды орнату {params[number=1.2;position=prefix;anchor=mk8s-install-advanced-istio-mk8s-install]}

[Istio](/kz/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-istio) аддоны үшін [бірнеше орнату нұсқасы](../../../../concepts/addons-and-settings/addons#mk8s-addons-install-features) қолжетімді.

<tabs>
<tablist>
<tab>Стандартты орнату</tab>
<tab>Бөлінген worker-түйіндерге орнату</tab>
<tab>Жылдам орнату</tab>
</tablist>
<tabpanel>



1. Аддонды орнатыңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   
    1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
    1. Қажетті кластер бар жобаны таңдаңыз.
    1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
    1. Қажетті кластердің атын басыңыз.
    1. **Аддондар** қойындысына өтіңіз.
    1. `istio` аддонының карточкасындағы **Орнату** батырмасын, содан кейін **Аддонды орнату** батырмасын басыңыз.
    1. Қажет болса, [аддонды баптау кодын](#mk8s-install-advanced-istio-mk8s-edit) өңдеңіз (мысалы, аддонның жұмыс режимін өзгерту үшін).

       <warn>

       
       Дұрыс көрсетілмеген баптау коды орнату кезінде қателіктерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.
       

       </warn>

    1. **Аддонды орнату** батырмасын басыңыз.

       Кластерге аддон орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   </tabs>

1. (Қосымша) [Аддонмен жұмыс істеу бойынша Istio ресми құжаттамасымен танысыңыз](https://istio.io/latest/docs/).

</tabpanel>
<tabpanel>



1. Егер бұл әлі жасалмаған болса, аддонды орнату үшін worker-түйіндердің бөлінген тобын дайындаңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
    1. Қажетті кластер бар жобаны таңдаңыз.
    1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
    1. Тізімнен қажетті кластерді тауып алыңыз.

    1. Кластерде аддондар орналастырылатын worker-түйіндердің бөлінген тобы бар екеніне көз жеткізіңіз.

       Егер мұндай топ болмаса — [оны қосыңыз](../../../manage-node-group#mk8s-manage-node-group-add-group).

    1. Егер бұл әлі жасалмаған болса, осы түйіндер тобы үшін [келесілерді көрсетіңіз](../../../manage-node-group#mk8s-manage-node-group-labels-taints):

        - Белгіні (label): `addonNodes` кілті, `dedicated` мәні.
        - Шектеуді (taint): `NoSchedule` эффектісі, `addonNodes` кілті, `dedicated` мәні.

   
   
   </tabpanel>
   </tabs>

1. Аддонды орнатыңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
    1. Қажетті кластер бар жобаны таңдаңыз.
    1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
    1. Қажетті кластердің атын басыңыз.
    1. **Аддондар** қойындысына өтіңіз.
    1. `istio` аддонының карточкасындағы **Орнату** батырмасын, содан кейін **Аддонды орнату** батырмасын басыңыз.
    1. Қажет болса, [аддонды баптау кодын](#mk8s-install-advanced-istio-mk8s-edit) өңдеңіз (мысалы, аддонның жұмыс режимін өзгерту үшін).

       <warn>

       
       Дұрыс көрсетілмеген баптау коды орнату кезінде қателіктерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.
       

       </warn>

    1. Қажетті компоненттер үшін аддонды баптау кодында қажетті төзімділіктерді (tolerations) және түйін селекторларын (nodeSelector) көрсетіңіз:

       <tabs>
       <tablist>
       <tab>Төзімділіктер</tab>
       <tab>Түйін селекторлары</tab>
       </tablist>
       <tabpanel>
       
       
       `pilot` компоненті үшін `tolerations` блогінің мысалы:
       ```yaml
       pilot:
         enabled: true
         k8s:
           replicaCount: 2
           imagePullPolicy: "IfNotPresent"
           tolerations:
             - key: "addonNodes"
               operator: "Equal"
               value: "dedicated"
               effect: "NoSchedule"
           nodeSelector: {}
           resources:
             requests:
               cpu: 250m
               memory: 512Mi
       ```

       
       
       </tabpanel>
       <tabpanel>
       
       
       `pilot` компоненті үшін `nodeSelector` блогінің мысалы:

       ```yaml
       pilot:
         enabled: true
         k8s:
           replicaCount: 2
           imagePullPolicy: "IfNotPresent"
           tolerations:
           # - key: "Key"
           #   operator: "Exists"
           #   value: "Value"
           #   effect: "NoSchedule"
           nodeSelector:
             addonNodes: dedicated
           resources:
             requests:
               cpu: 250m
               memory: 512Mi
       ```

       
       
       </tabpanel>
       </tabs>

    1. **Аддонды орнату** батырмасын басыңыз.

       Кластерге аддон орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   </tabs>

1. (Қосымша) [Аддонмен жұмыс істеу бойынша Istio ресми құжаттамасымен танысыңыз](https://istio.io/latest/docs/).

</tabpanel>
<tabpanel>



<info>


Жылдам орнату кезінде аддонды баптау коды өңделмейді.

</info>

1. Аддонды орнатыңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
    1. Қажетті кластер бар жобаны таңдаңыз.
    1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
    1. Қажетті кластердің атын басыңыз.
    1. **Аддондар** қойындысына өтіңіз.
    1. `istio` аддонының карточкасындағы **Орнату** батырмасын, содан кейін **Аддонды орнату** батырмасын басыңыз.
    1. Параметрлерді өзгертпей, **Аддонды орнату** батырмасын басыңыз.

       Кластерге аддон орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   </tabs>

1. (Қосымша) [Аддонмен жұмыс істеу бойынша Istio ресми құжаттамасымен танысыңыз](https://istio.io/latest/docs/).

</tabpanel>
</tabs>

## Орнату кезінде аддонды баптау кодын өңдеу {params[number=1.3;position=prefix;anchor=mk8s-install-advanced-istio-mk8s-edit]}

Аддонды баптаудың толық коды өрістер сипаттамасымен бірге [Istio ресми құжаттамасында](https://istio.io/latest/docs/reference/config/istio.operator.v1alpha1/) қолжетімді.

Аддон үшін сервис торында ([service mesh](https://istio.io/latest/about/service-mesh/#what-is-a-service-mesh)) под арасындағы трафикті ұстау мен бағдарлау әдістерін анықтайтын екі жұмыс режимі қолжетімді:

- `default`: классикалық sidecar-архитектураны қолданатын жұмыс режимі. Istio әр подға `istio-proxy` қосымша контейнерін енгізеді, ол қолданба трафикін ұстайды, шифрлайды және бағдарлайды. Под деңгейіндегі ұстау `iptables` көмегімен орындалады.
- `ambient` (әдепкі бойынша): sidecar-контейнерлерсіз, кластер түйіндері деңгейіндегі жұмыс режимі. Ядро деңгейіндегі трафикті ұстау eBPF көмегімен орындалады. Ұсталған пакеттер `ztunnel` компонентіне беріледі, ол кластердің әрбір түйінінде жұмыс істейді, шифрлауды және L4-бағдарлауды қамтамасыз етеді. L7 деңгейіндегі саясаттарды баптау үшін қосымша [waypoint-проксиді](https://istio.io/latest/docs/ambient/usage/waypoint/) баптауға болады.

Өзара TLS (mTLS) негізіндегі шифрлау екі режимде де қолданылады.

Режимке байланысты сервис торына аддонның жұмыс істеуі үшін қажетті компоненттер жиынтығы орнатылады. Бұл компоненттер `spec.components` блогінде `enabled: true` мәнімен көрсетілген. `ambient` режимінде жұмыс істеу үшін `base`, `pilot`, `cni` және `ztunnel` компоненттері қажет — олар қосылып тұр және оларды өшіруге болмайды. Қалған компоненттер қосымша. Компоненттер туралы толығырақ [Istio ресми құжаттамасында](https://istio.io/latest/docs/setup/additional-setup/config-profiles/#deployment-profiles).

`ambient` орнына `default` режимін қолдану үшін:

1. `spec.profile` өрісінде `default` мәнін көрсетіңіз:

   ```yaml
   ...
   kind: IstioOperator
   spec:
     profile: default
   ...
   ```

1. `spec.components` блогінде келесіні көрсетіңіз:

    - `base` және `pilot` компоненттері үшін: `enabled: true`.
    - `ztunnel` компоненті үшін: `enabled: false`.
    - Қалған компоненттер қосымша.

   `spec.components` блогінің өңделген мысалы:

   ```yaml
   components:
   base:
    enabled: true
    k8s:
      imagePullPolicy: "IfNotPresent"
      tolerations: []
      # - key: "Key"
      #   operator: "Exists"
      #   effect: "NoSchedule"

   pilot:
    enabled: true
    k8s:
      replicaCount: 2
      imagePullPolicy: "IfNotPresent"
      tolerations: []
      # - key: "Key"
      #   operator: "Exists"
      #   value: "Value"
      #   effect: "NoSchedule"
      nodeSelector: {}
      resources:
        requests:
          cpu: 250m
          memory: 512Mi

   ztunnel:
    enabled: false
    k8s:
      imagePullPolicy: "IfNotPresent"
      tolerations: []
        # - key: "Key"
        #   operator: "Exists"
        #   value: "Value"
        #   effect: "NoSchedule"
      nodeSelector: {}
      resources:
        requests:
          cpu: 250m
          memory: 512Mi

   ```

Кодты өңдеуден кейін аддонды орнатуды жалғастырыңыз.