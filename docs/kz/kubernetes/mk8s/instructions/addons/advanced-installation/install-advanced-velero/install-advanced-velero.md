# Velero {params[number=1;position=prefix;anchor=mk8s-install-advanced-velero]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Дайындық қадамдар {params[number=1.1;position=prefix;anchor=mk8s-install-advanced-velero-prep]}


1. Аддонды орнату үшін жеткілікті ресурстарыңыз бар екеніне көз жеткізу мақсатында оның [жүйелік талаптарымен](/kz/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) танысыңыз.

1. (Қосымша) worker-түйіндер топтарын [қолмен масштабтауды орындаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-vertical-worker-nodes) немесе [автоматты масштабтауды баптаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-horizontal-autoscaling-worker-nodes).

1. Velero жасайтын резервтік көшірмелер сақталатын [VK Object Storage](../../../../../../storage/s3/concepts/about#s3-concepts-about) қызметінде қойманы дайындаңыз. Ол үшін:
   1. `Hotbox` сақтау класымен [бакет жасаңыз](../../../../../../storage/s3/instructions/buckets/create-bucket#s3-instructions-create-bucket).
   1. VK Object Storage қызметінде [аккаунт жасаңыз](../../../../../../storage/s3/instructions/access-management/access-keys#s3-instructions-access-keys-new-account-access-key) және құпия кілтті (**Secret Key**) мен кілт идентификаторын (**Access Key ID**) өз құрылғыңызда сақтаңыз.

   Аддонды орнату кезінде осы деректерді пайдаланыңыз.

## Аддонды орнату {params[number=1.2;position=prefix;anchor=mk8s-install-advanced-velero-install]}

[Velero](../../../../concepts/addons-and-settings/addons#mk8s-addons-velero) аддоны үшін [орнатудың бірнеше нұсқасы](../../../../concepts/addons-and-settings/addons#mk8s-addons-install-features) қолжетімді.

<tabs>
<tablist>
<tab>Стандартты орнату</tab>
<tab>Арнайы worker-түйіндерге орнату</tab>
</tablist>
<tabpanel>



1. Аддонды орнатыңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

    1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app/).
    1. Қажетті кластер орналасқан жобаны таңдаңыз.
    1. **Кластеры Kubernetes → Кластеры Kubernetes** бөліміне өтіңіз.
    1. Қажетті кластердің атауын басыңыз.
    1. **Аддоны** қойындысына өтіңіз.
    1. `velero` аддонының карточкасындағы **Установить** түймесін басып, **Установить аддон** түймесін басыңыз.

   
   
   1. Қажет болса, өзгертіңіз:
   
      - таңдалған нұсқаны;
      - қолданба атауын;
      - аддон орнатылатын атаулар кеңістігінің атауын.
          
   1. Жасалатын резервтік көшірмелерді VK Object Storage қызметінде сақтау үшін аддон кодын баптаңыз. Ол үшін мына параметрлерді қосыңыз:
   
      <table class="tableblock frame-all grid-all stretch">
      <colgroup>
      <col style="width: 50%;">
      <col style="width: 50%;">
      </colgroup>
      <thead>
      <tr>
      <th class="tableblock halign-left valign-top">Параметр</th>
      <th class="tableblock halign-left valign-top">Мәні
      </th>
      </tr>
      </thead>
      <tbody>
      <tr>
      <td class="tableblock halign-left valign-top"><p class="tableblock">`bucket`, `configuration` блогы</p></td>
      <td class="tableblock halign-left valign-top"><p class="tableblock">Жасалған бакеттің атауы
      </p></td>
      </tr>
      <tr>
      <td class="tableblock halign-left valign-top"><p class="tableblock">`aws_access_key_id`, `credentials` блогы</p></td>
      <td class="tableblock halign-left valign-top"><p class="tableblock">VK Object Storage аккаунтының кілт идентификаторы (`Access Key ID`)
      </p></td>
      </tr>
      <tr>
      <td class="tableblock halign-left valign-top"><p class="tableblock">`aws_secret_access_key`, `credentials` блогы</p></td>
      <td class="tableblock halign-left valign-top"><p class="tableblock">VK Object Storage аккаунтының құпия кілті (`Secret Key`)</p></td>
      </tr>
      </tbody>
      </table>
      
   1. Қажет болса, аддонды баптау кодына қосымша өзгерістер [енгізіңіз](#k8s-install-advanced-velero-edit-code).
   
      <warn>

      
      Баптау коды дұрыс көрсетілмесе, орнату кезінде қателер туындауы немесе аддонның жұмыс істемеуі мүмкін.
      

      </warn>
   
   
   
   

    1. **Установить аддон** түймесін басыңыз.

       Аддонның кластерге орнатылуы басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   </tabs>




1. Аддонның VK Object Storage қоймасының дұрыс баптауларымен орнатылғанына көз жеткізіңіз:

   1. `kubectl` көмегімен кластерге [қосылыңыз](../../../../connect/kubectl#k8s-kubectl).
   1. Velero орналасқан подтың іске қосылғанына мына команда көмегімен көз жеткізіңіз:
      
      ```console
      kubectl -n velero get pods 
      ```
   
      Команда шығысында под күйі `Running` болуы тиіс.
   
   1. Көрсетілген VK Object Storage қоймасы Velero үшін қолжетімді екеніне мына команда көмегімен көз жеткізіңіз:
      
      ```console
      kubectl -n velero get backupstoragelocations 
      ```
      
      Команда шығысында `PHASE` бағанында көрсетілетін конфигурация күйі `Available` болуы тиіс.

1. (Қалауыңыз бойынша) [Velero ресми құжаттамасымен танысыңыз](https://velero.io/docs/main/).
1. (Қалауыңыз бойынша) [Velero-мен жұмыс істеу бойынша практикалық нұсқаулықтармен танысыңыз](../../../../how-to-guides/managed-velero#k8s-how-to-velero-managed).

</tabpanel>
<tabpanel>



1. Аддонды орнатуға арналған арнайы worker-түйіндер тобын дайындаңыз, егер бұл әлі жасалмаған болса:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

    1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app/).
    1. Қажетті кластер орналасқан жобаны таңдаңыз.
    1. **Кластеры Kubernetes → Кластеры Kubernetes** бөліміне өтіңіз.
    1. Тізімнен қажетті кластерді табыңыз.

    1. Кластерде аддондар орналасатын арнайы worker-түйіндер тобы бар екеніне көз жеткізіңіз.

       Мұндай топ болмаса, [оны қосыңыз](../../../manage-node-group#mk8s-manage-node-group-add-group).

    1. Егер бұл әлі жасалмаған болса, осы түйіндер тобы үшін мыналарды [орнатыңыз](../../../manage-node-group#mk8s-manage-node-group-labels-taints):

        - Белгі (label): кілті `addonNodes`, мәні `dedicated`.
        - Шектеу (taint): эффектісі `NoSchedule`, кілті `addonNodes`, мәні `dedicated`.

   
   
   </tabpanel>
   </tabs>

1. Аддонды орнатыңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

    1. VK Cloud жеке кабинетына [өтіңіз](https://kz.cloud.vk.kz/app/).
    1. Қажетті кластер орналасқан жобаны таңдаңыз.
    1. **Кластеры Kubernetes → Кластеры Kubernetes** бөліміне өтіңіз.
    1. Қажетті кластердің атауын басыңыз.
    1. **Аддоны** қойындысына өтіңіз.
    1. `velero` аддонының карточкасындағы **Установить** түймесін басып, **Установить аддон** түймесін басыңыз.

    
    
    1. Қажет болса, өзгертіңіз:
    
       - таңдалған нұсқаны;
       - қолданба атауын;
       - аддон орнатылатын атаулар кеңістігінің атауын.
           
    1. Жасалатын резервтік көшірмелерді VK Object Storage қызметінде сақтау үшін аддон кодын баптаңыз. Ол үшін мына параметрлерді қосыңыз:
    
       <table class="tableblock frame-all grid-all stretch">
       <colgroup>
       <col style="width: 50%;">
       <col style="width: 50%;">
       </colgroup>
       <thead>
       <tr>
       <th class="tableblock halign-left valign-top">Параметр</th>
       <th class="tableblock halign-left valign-top">Мәні</th>
       </tr>
       </thead>
       <tbody>
       <tr>
       <td class="tableblock halign-left valign-top"><p class="tableblock">`bucket`, `configuration` блогы</p></td>
       <td class="tableblock halign-left valign-top"><p class="tableblock">Жасалған бакеттің атауы</p></td>
       </tr>
       <tr>
       <td class="tableblock halign-left valign-top"><p class="tableblock">`aws_access_key_id`, `credentials` блогы</p></td>
       <td class="tableblock halign-left valign-top"><p class="tableblock">VK Object Storage аккаунтының кілт идентификаторы (`Access Key ID`)</p></td>
       </tr>
       <tr>
       <td class="tableblock halign-left valign-top"><p class="tableblock">`aws_secret_access_key`, `credentials` блогы</p></td>
       <td class="tableblock halign-left valign-top"><p class="tableblock">VK Object Storage аккаунтының құпия кілті (`Secret Key`)</p></td>
       </tr>
       </tbody>
       </table>
       
    1. Қажет болса, аддонды баптау кодына қосымша өзгерістер [енгізіңіз](#k8s-install-advanced-velero-edit-code).
    
       <warn>

       
       Баптау коды дұрыс көрсетілмесе, орнату кезінде қателер туындауы немесе аддонның жұмыс істемеуі мүмкін.
       

       </warn>
    
    
    
    

    1. Аддонды баптау кодында қажетті шектеулерді (tolerations) және түйіндерді таңдаушыларды (nodeSelector) орнатыңыз:

       <tabs>
       <tablist>
       <tab>Шектеулер</tab>
       <tab>Түйіндерді таңдаушылар</tab>
       </tablist>
       <tabpanel>
       
       

       ```yaml
       tolerations:
         - key: "addonNodes"
           operator: "Equal"
           value: "dedicated"
           effect: "NoSchedule"
       ```

       Бұл шектеуді `tolerations` өрісіне орнатыңыз.

       
       
       </tabpanel>
       <tabpanel>
       
       

       ```yaml
       nodeSelector:
         addonNodes: dedicated
       ```

       Бұл таңдаушыны `nodeSelector` өрісіне орнатыңыз.

       
       
       </tabpanel>
       </tabs>

    1. **Установить аддон** түймесін басыңыз.

       Аддонның кластерге орнатылуы басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   </tabs>




1. Аддонның VK Object Storage қоймасының дұрыс баптауларымен орнатылғанына көз жеткізіңіз:

   1. `kubectl` көмегімен кластерге [қосылыңыз](../../../../connect/kubectl#k8s-kubectl).
   1. Velero орналасқан подтың іске қосылғанына мына команда көмегімен көз жеткізіңіз:
      
      ```console
      kubectl -n velero get pods 
      ```
   
      Команда шығысында под күйі `Running` болуы тиіс.
   
   1. Көрсетілген VK Object Storage қоймасы Velero үшін қолжетімді екеніне мына команда көмегімен көз жеткізіңіз:
      
      ```console
      kubectl -n velero get backupstoragelocations 
      ```
      
      Команда шығысында `PHASE` бағанында көрсетілетін конфигурация күйі `Available` болуы тиіс.

1. (Қалауыңыз бойынша) [Velero ресми құжаттамасымен танысыңыз](https://velero.io/docs/main/).
1. (Қалауыңыз бойынша) [Velero-мен жұмыс істеу бойынша практикалық нұсқаулықтармен танысыңыз](../../../../how-to-guides/managed-velero#k8s-how-to-velero-managed).

</tabpanel>
</tabs>

## Орнату кезінде аддонды баптау кодын өңдеу {params[number=1.3;position=prefix;anchor=mk8s-install-advanced-velero-edit-code]}

Аддон кодын өңдеу стандартты орнатуға және арнайы worker-түйіндерге орнатуға қолданылады.

Аддонды баптаудың толық коды өрістер сипаттамасымен бірге [GitHub](https://github.com/vmware-tanzu/helm-charts/blob/velero-12.1.0/charts/velero/values.yaml) сайтында қолжетімді.

Кодты өңдегеннен кейін аддонды орнатуды жалғастырыңыз.