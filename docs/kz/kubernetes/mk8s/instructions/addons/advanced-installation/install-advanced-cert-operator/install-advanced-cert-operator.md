# Cert-operator {params[number=1;position=prefix;anchor=mk8s-install-advanced-cert-operator]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-install-advanced-cert-operator-prep]}


1. Аддонды орнату үшін жеткілікті ресурстарыңыз бар екеніне көз жеткізу мақсатында оның [жүйелік талаптарымен](/kz/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-available) танысыңыз.

1. (Қосымша) worker-түйіндер топтарын [қолмен масштабтауды орындаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-vertical-worker-nodes) немесе [автоматты масштабтауды баптаңыз](/kz/kubernetes/mk8s/instructions/scale#mk8s-instructions-scale-horizontal-autoscaling-worker-nodes).

## Аддонды орнату {params[number=1.2;position=prefix;anchor=mk8s-install-advanced-cert-operator-install]}

[cert-operator](../../../../concepts/addons-and-settings/addons#mk8s-addons-cert-operator) аддоны кластердің әр worker-түйінінде бір подты іске қосады және оларда CA-сертификаттарды синхрондайды. [Стандартты және жылдам орнату](../../../../concepts/addons-and-settings/addons#mk8s-addons-install-features) қолжетімді.

<tabs>
<tablist>
<tab>Стандартты орнату</tab>
<tab>Жылдам орнату</tab>
</tablist>
<tabpanel>



1. Аддонды орнатыңыз:

   <tabs>
   <tablist>
   <tab>Жеке кабинет</tab>
   </tablist>
   <tabpanel>
   
   

    1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
    1. Қажетті кластер орналасқан жобаны таңдаңыз.
    1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
    1. Қажетті кластердің атауын басыңыз.
    1. **Аддондар** қойындысына өтіңіз.
    1. `cert-operator` аддонының карточкасындағы **Орнату** батырмасын, содан кейін **Аддонды орнату** батырмасын басыңыз.
    1. (Қосымша) Мыналарды өңдеңіз:

        - таңдалған нұсқаны;
        - қолданба атауын;
        - аддон орнатылатын атаулар кеңістігінің атауын (әдепкіде `cert-operator`);
        - [аддонды баптау кодын](#mk8s-install-advanced-cert-operator-edit-code).

          <warn>

          
          Қате берілген баптау коды орнату кезінде қателерге немесе аддонның жұмыс істемеуіне әкелуі мүмкін.
          

          </warn>

    1. **Аддонды орнату** батырмасын басыңыз.

       Кластерге аддонды орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   </tabs>

1. (Қосымша) [cert-operator-мен жұмыс істеу жөніндегі практикалық нұсқаулықпен танысыңыз](../../../../how-to-guides/cert-operator#mk8s-cert-operator).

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
   
   

    1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
    1. Қажетті кластер орналасқан жобаны таңдаңыз.
    1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
    1. Қажетті кластердің атауын басыңыз.
    1. **Аддондар** қойындысына өтіңіз.
    1. `cert-operator` аддонының карточкасындағы **Орнату** батырмасын, содан кейін **Аддонды орнату** батырмасын басыңыз.
    1. (Қосымша) Мыналарды өңдеңіз:

        - таңдалған нұсқаны;
        - қолданба атауын;
        - аддон орнатылатын атаулар кеңістігінің атауын (әдепкіде `cert-operator`).

    1. **Аддонды орнату** батырмасын басыңыз.

       Кластерге аддонды орнату басталады. Бұл процесс ұзақ уақыт алуы мүмкін.

   
   
   </tabpanel>
   </tabs>

1. (Қосымша) [cert-operator-мен жұмыс істеу жөніндегі практикалық нұсқаулықпен танысыңыз](../../../../how-to-guides/cert-operator#mk8s-cert-operator).

</tabpanel>
</tabs>

## Орнату кезінде аддонды баптау кодын өңдеу {params[number=1.3;position=prefix;anchor=mk8s-install-advanced-cert-operator-edit-code]}

Аддон кодын өңдеу тек стандартты орнатуға қолданылады.

Кодта `reconcileInterval` параметрін өзгертуге болады. Бұл — аддон кластердің worker-түйіндеріндегі CA-сертификаттарды синхрондайтын аралық. Оның әдепкі мәні — `30s`.

Аддон подтарының қалған параметрлері (`tolerations`, `nodeSelector`, `affinity`, `priorityClassName` және басқалары) басқа Kubernetes ресурстары сияқты стандартты тәсілмен беріледі. Аддонның CA-сертификаттарды синхрондайтын түйіндер тізімін шектеу үшін `nodeSelector`, `affinity` немесе `tolerations` пайдаланыңыз.

Кодты өңдегеннен кейін аддонды орнатуды жалғастырыңыз.
