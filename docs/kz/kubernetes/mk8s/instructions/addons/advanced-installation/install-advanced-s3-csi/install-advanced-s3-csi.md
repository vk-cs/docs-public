# Container Storage Interface (CSI) S3 үшін {params[number=1;position=prefix;anchor=mk8s-install-advanced-s3-csi]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-install-advanced-s3-csi-prep]}


1. Аддонды орнату үшін жеткілікті ресурстарыңыз бар екеніне көз жеткізу мақсатында оның [жүйелік талаптарымен](/kz/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) танысыңыз.

1. (Қосымша) worker-түйіндер топтарын [қолмен масштабтауды орындаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-vertical-worker-nodes) немесе [автоматты масштабтауды баптаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-horizontal-autoscaling-worker-nodes).
1. [Жасаңыз](/kz/storage/s3/instructions/access-management/access-keys) тіркелгі VK Cloud және құрылғыда кілт идентификаторын сақтаңыз (**Access Key ID**) және құпия кілт (**Secret Key**). Қосымшаны орнатқан кезде осы мәндерді қолданыңыз, сонда ол қажетті VK Object Storage жадына қол жеткізе алады.

   Егер сіз басқа S3 үйлесімді жадты пайдаланғыңыз келсе, провайдеріңізден оған ұқсас авторизация деректерін алыңыз.

## Аддонды орнату {params[number=1.2;position=prefix;anchor=mk8s-install-advanced-s3-csi-install]}

[S3-CSI](/kz/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-s3) аддоны үшін [орнатудың бірнеше нұсқасы](../../../../concepts/addons-and-settings/addons#mk8s-addons-install-features) қолжетімді.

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
    1. Қажетті кластер орналасқан жобаны таңдаңыз.
    1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
    1. Қажетті кластердің атауын басыңыз.
    1. **Аддондар** қойындысына өтіңіз.
    1. `s3-csi` аддонының карточкасындағы **Орнату** түймесін, содан кейін **Аддонды орнату** түймесін басыңыз.

    
    1. Қажет болса өңдеңіз:
    
       - таңдалған нұсқа;
       - қолданба атауы;
       - қосымша орнатылатын имен кеңістігінің атауы.
    
    1. S3 үйлесімді жадымен жұмыс істеу үшін аддон кодын орнатыңыз. Ол үшін `secret` блогына қажетті мәндерді қосыңыз:
       
       ```console
       secret:
        ...
        # S3 Access Key ID
        accessKey: "<ACCESS_KEY_ID>"
        # S3 Secret Key
        secretKey: "<SECRET_KEY>"
        # The endpoint of the S3 service to be used. You can provide a custom S3 endpoint address.
        # Defaults to the VK Object Storage URL.
        endpoint: "{{ <URL_ҚОЙМАЛАР> }}"
        # The S3 service region to be used.
        region: "<АЙМАҚ>"
       ```
       Мұнда: 
       
       - `<ACCESS_KEY_ID>` және `<SECRET_KEY>` — Vk Cloud Storage есептік жазбасын жасау кезінде алынған мәндер.
       - `<URL_ҚОЙМАЛАР>` — S3 үйлесімді API сақтау нүктесі. Егер сіз Vk Cloud Storage қолдансаңыз, бұл параметрді көрсетудің қажеті жоқ, себебі ол әдепкі бойынша орнатылады.
       - `<АЙМАҚ>` — нысанды сақтау аймағы. Егер сіз VK Cloud Storage қолдансаңыз, бұл параметрді көрсетудің қажеті жоқ. Басқа нысан қоймалары үшін бұл параметр жеткізушінің ресми құжаттамасында міндетті екенін тексеріңіз.
    
    1. Қажет болса [енгізіңіз](#k8s-install-advanced-s3-csi-edit-code) қосымшаның теңшелім кодына қосымша өзгерістер.
    
       <warn>

       
       Дұрыс орнатылмаған теңшеу коды қондырманы орнату немесе дұрыс жұмыс істемеу кезінде қателіктерге әкелуі мүмкін.
       

       </warn>

    1. **Аддонды орнату** түймесін басыңыз.

       Кластерге аддонды орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   </tabs>

1. (Қосымша) [S3-CSI ресми құжаттамасымен танысыңыз](https://github.com/yandex-cloud/k8s-csi-s3/blob/master/README.md).

</tabpanel>
<tabpanel>



1. Егер әлі жасалмаған болса, аддонды орнату үшін бөлінген worker-түйіндер тобын дайындаңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
    1. Қажетті кластер орналасқан жобаны таңдаңыз.
    1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
    1. Тізімнен қажетті кластерді табыңыз.

    1. Кластерде аддондар орналастырылатын бөлінген worker-түйіндер тобы бар екеніне көз жеткізіңіз.

       Егер мұндай топ болмаса — оны [қосыңыз](../../../manage-node-group#mk8s-manage-node-group-add-group).

    1. Егер әлі жасалмаған болса, осы түйіндер тобы үшін [орнатыңыз](../../../manage-node-group#mk8s-manage-node-group-labels-taints):

        - Белгі (label): `addonNodes` кілті, `dedicated` мәні.
        - Шектеу (taint): `NoSchedule` әсері, `addonNodes` кілті, `dedicated` мәні.

   
   
   </tabpanel>
   </tabs>

1. Аддонды орнатыңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
    1. Қажетті кластер орналасқан жобаны таңдаңыз.
    1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
    1. Қажетті кластердің атауын басыңыз.
    1. **Аддондар** қойындысына өтіңіз.
    1. `s3-csi` аддонының карточкасындағы **Орнату** түймесін, содан кейін **Аддонды орнату** түймесін басыңыз.

   
   1. Қажет болса өңдеңіз:
   
      - таңдалған нұсқа;
      - қолданба атауы;
      - қосымша орнатылатын имен кеңістігінің атауы.
   
   1. S3 үйлесімді жадымен жұмыс істеу үшін аддон кодын орнатыңыз. Ол үшін `secret` блогына қажетті мәндерді қосыңыз:
      
      ```console
      secret:
       ...
       # S3 Access Key ID
       accessKey: "<ACCESS_KEY_ID>"
       # S3 Secret Key
       secretKey: "<SECRET_KEY>"
       # The endpoint of the S3 service to be used. You can provide a custom S3 endpoint address.
       # Defaults to the VK Object Storage URL.
       endpoint: "{{ <URL_ҚОЙМАЛАР> }}"
       # The S3 service region to be used.
       region: "<АЙМАҚ>"
      ```
      Мұнда: 
      
      - `<ACCESS_KEY_ID>` және `<SECRET_KEY>` — Vk Cloud Storage есептік жазбасын жасау кезінде алынған мәндер.
      - `<URL_ҚОЙМАЛАР>` — S3 үйлесімді API сақтау нүктесі. Егер сіз Vk Cloud Storage қолдансаңыз, бұл параметрді көрсетудің қажеті жоқ, себебі ол әдепкі бойынша орнатылады.
      - `<АЙМАҚ>` — нысанды сақтау аймағы. Егер сіз VK Cloud Storage қолдансаңыз, бұл параметрді көрсетудің қажеті жоқ. Басқа нысан қоймалары үшін бұл параметр жеткізушінің ресми құжаттамасында міндетті екенін тексеріңіз.
   
   1. Қажет болса [енгізіңіз](#k8s-install-advanced-s3-csi-edit-code) қосымшаның теңшелім кодына қосымша өзгерістер.
   
      <warn>

      
      Дұрыс орнатылмаған теңшеу коды қондырманы орнату немесе дұрыс жұмыс істемеу кезінде қателіктерге әкелуі мүмкін.
      

      </warn>

    1. Аддонды баптау кодында қажетті ерекшеліктерді (tolerations) және түйін селекторларын (nodeSelector) орнатыңыз:

       <tabs>
       <tablist>
       <tab>Ерекшеліктер</tab>
       <tab>Түйін селекторлары</tab>
       </tablist>
       <tabpanel>
       
       

       ```yaml
       tolerations:
         - key: "addonNodes"
           operator: "Equal"
           value: "dedicated"
           effect: "NoSchedule"
       ```

       Бұл ерекшелікті `tolerations` өрісі үшін орнатыңыз.

       
       
       </tabpanel>
       <tabpanel>
       
       

       ```yaml
       nodeSelector:
         addonNodes: dedicated
       ```

       Бұл селекторды `nodeSelector` өрісі үшін орнатыңыз.

       
       
       </tabpanel>
       </tabs>

    1. **Аддонды орнату** түймесін басыңыз.

       Кластерге аддонды орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   </tabs>

1. (Қосымша) [S3-CSI ресми құжаттамасымен танысыңыз](https://github.com/yandex-cloud/k8s-csi-s3/blob/master/README.md).

</tabpanel>
<tabpanel>



<info>


Жылдам орнату кезінде аддонды баптау коды өңделмейді.

Егер бұл сізге сәйкес келмесе, **стандартты орнатуды** немесе **бөлінген worker-түйіндерге орнатуды** орындаңыз.

</info>

1. Аддонды орнатыңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

    1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
    1. Қажетті кластер орналасқан жобаны таңдаңыз.
    1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
    1. Қажетті кластердің атауын басыңыз.
    1. **Аддондар** қойындысына өтіңіз.
    1. `s3-csi` аддонының карточкасындағы **Орнату** түймесін, содан кейін **Аддонды орнату** түймесін басыңыз.
    1. Қажет болса, келесілерді өңдеңіз:

        - таңдалған нұсқаны;
        - қолданба атауын;
        - аддон орнатылатын атаулар кеңістігінің атауын.

    1. **Аддонды орнату** түймесін басыңыз.

       Кластерге аддонды орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   </tabs>

1. (Қосымша) [S3-CSI ресми құжаттамасымен танысыңыз](https://github.com/yandex-cloud/k8s-csi-s3/blob/master/README.md).

</tabpanel>
</tabs>

## Орнату кезінде аддонды баптау кодын өңдеу {params[number=1.3;position=prefix;anchor=mk8s-install-advanced-s3-csi-edit-code]}

Аддон кодын өңдеу стандартты орнату және бөлінген worker-түйіндерге орнату үшін қолданылады.

Өрістер сипаттамасымен бірге аддонды баптаудың толық коды [GitHub](https://github.com/yandex-cloud/k8s-csi-s3/blob/master/deploy/helm/csi-s3/values.yaml) сайтында қолжетімді.

Кодты өңдегеннен кейін аддонды орнатуды жалғастырыңыз.