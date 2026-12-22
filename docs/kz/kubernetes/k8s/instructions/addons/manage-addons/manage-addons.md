# Аддондарды басқару {params[number=1;position=prefix;anchor=k8s-manage-addons]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Managed Containers сервисінің Kubernetes кластерлеріне арналған [аддондарын](../../../concepts/addons-and-settings/addons#k8s-addons) [Terraform көмегімен кластерді құру кезінде](../../create-cluster/create-terraform#k8s-create-terraform) де, бұрыннан бар кластерге де орнатуға болады. Орнатылған аддондарды қарауға және жоюға болады.

## Аддондарды қарау {params[number=1.1;position=prefix;anchor=k8s-manage-addons-view]}

### Орнатуға қолжетімді аддондар {params[number=1.1.1;position=prefix;anchor=k8s-manage-addons-available]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>Terraform</tab>
</tablist>
<tabpanel>



1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. Қажетті кластер орналасқан жобаны таңдаңыз.
1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
1. Қажетті кластердің атауын басыңыз.
1. **Аддондар** қойындысына өтіңіз.

   Егер кластерде әлі орнатылған аддондар болмаса, қолжетімді аддондардың карточкалары осы қойындыдағы **Қолжетімді аддондар** блогында көрсетіледі.
   Егер кластерде орнатылған аддондар бар болса, **Аддон қосу** батырмасын басып, қолжетімді аддондардың карточкаларын қараңыз.

1. Аддон туралы толық ақпаратты көру үшін аддон карточкасындағы ![Ақпарат](./assets/info_icon.svg "inline") белгішесін басыңыз.

</tabpanel>
<tabpanel>



1. Егер бұл әлі жасалмаса, [Terraform орнатып, ортаны баптаңыз](../../../../../tools-for-using-services/terraform/quick-start).
1. Terraform конфигурациялық файлын жасап, [vkcs_kubernetes_addons](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addons.md) блогында кластер ID-сін көрсетіңіз.
1. `vkcs_kubernetes_addons` дереккөзі үшін конфигурацияны келесі пәрменмен қолданыңыз:

   ```console
   terraform apply -target="data.vkcs_kubernetes_addons.<имя ресурса кластера в файле конфигурации Terraform>"
   ```

1. Келесі пәрменді орындаңыз:

   ```console
   terraform state show data.vkcs_kubernetes_addons.<имя ресурса кластера в файле конфигурации Terraform>
   ```

1. Пәрмен шығысындағы қолжетімді ақпаратты қараңыз.

</tabpanel>
</tabs>

### Орнатылған аддондар {params[number=1.1.2;position=prefix;anchor=k8s-manage-addons-installed]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>Terraform</tab>
</tablist>
<tabpanel>



1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. Қажетті кластер орналасқан жобаны таңдаңыз.
1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
1. Қажетті кластердің атауын басыңыз.
1. **Аддондар** қойындысына өтіңіз.

   Орнатылған аддондар кестеде тізімделеді. Сондай-ақ кестеде мыналар көрсетіледі:

   - Аддон күйі туралы ақпарат: `Устанавливается`, `Установлено`, `Ошибка`, `Удаляется`.
   - Аддон туралы қосымша ақпарат.

</tabpanel>
<tabpanel>



1. Егер бұл әлі жасалмаса, [Terraform орнатып, ортаны баптаңыз](../../../../../tools-for-using-services/terraform/quick-start).
1. Terraform конфигурациялық файлын жасап, [vkcs_kubernetes_addon](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/data-sources/kubernetes_addon.md) блогында кластер ID-сін көрсетіңіз.
1. `vkcs_kubernetes_addon` дереккөзі үшін конфигурацияны келесі пәрменмен қолданыңыз:

   ```console
   terraform apply -target="data.vkcs_kubernetes_addon.<имя ресурса кластера в файле конфигурации Terraform>"
   ```

1. Келесі пәрменді орындаңыз:

   ```console
   terraform state show data.vkcs_kubernetes_addon.<имя ресурса кластера в файле конфигурации Terraform>
   ```

1. Пәрмен шығысындағы қолжетімді ақпаратты қараңыз.

</tabpanel>
</tabs>

## Аддонды орнату {params[number=1.2;position=prefix;anchor=k8s-manage-addons-install]}

<warn>



Docker Registry және Ingress NGINX аддондарын орнату кезінде олар үшін [стандартты жүктеме теңгергіштері](../../../../../networks/balancing/concepts/about#balancing-load-balancer-types) құрылады.

Теңгергіштерді пайдалану [тарифтеледі](../../../../../networks/vnet/tariffication#vnet-tariffication).

</warn>

Аддондарды орнату процедурасы [тиісті бөлімде](../advanced-installation#k8s-advanced-installation) қарастырылған.

## Аддон кодын өңдеу {params[number=1.3;position=prefix;anchor=k8s-manage-addons-edit-code]}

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
1. Қажетті аддон үшін ![](../../../../../assets/more-icon.svg "inline") басып, **Өңдеу** тармағын таңдаңыз.
1. Аддонды баптау кодына қажетті өзгерістерді енгізіңіз.
1. **Баптауларды өзгерту** батырмасын басыңыз.
1. Ашылған терезеде операцияның орындалуын растаңыз.

</tabpanel>
</tabs>

Егер өңдеу қате аяқталса:

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
</tablist>
<tabpanel>



1. [орнатылған аддондардың](#k8s-manage-addons-installed) жалпы тізімінде **Өңдеуді қайталау** батырмасын басыңыз.
1. Ақаулықты жою нұсқаларының бірін таңдаңыз:

   - **Қалпына келтіру**: аддонның соңғы баптауларына өзгерістер енгізу.
   - **Қалпына түсіру**: аддон параметрлерін соңғы жұмыс күйіне дейін қалпына түсіру.

1. Ашылған терезеде аддон баптауларына қажетті өзгерістерді енгізіңіз.
1. **Баптауларды өзгерту** батырмасын басыңыз.
1. Ашылған терезеде операцияның орындалуын растаңыз.

</tabpanel>
</tabs>

## Аддон нұсқасын жаңарту {params[number=1.4;position=prefix;anchor=k8s-manage-addons-update]}

Тек аддон нұсқасын арттыру қолжетімді. Кейбір аддондарды жаңарту үшін алдымен алдыңғы нұсқасын жою қажет.

Барлық аддондарды VK Cloud интерфейстері арқылы жаңартуға болмайды. [Kube Prometheus Stack](../../../concepts/addons-and-settings/addons#k8s-addons) аддонын тек қолмен [жаңартуға](../../../how-to-guides/update-monitoring-addon#k8s-update-monitoring-addon) болады.

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
</tablist>
<tabpanel>



1. VK Cloud жеке кабинетіне [өтіңіз](https://mcs.mail.ru/app/).
1. Қажетті кластер орналасқан жобаны таңдаңыз.
1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
1. Қажетті кластердің атауын басыңыз.
1. **Аддондар** қойындысына өтіңіз.
1. Қажетті аддон үшін ![](../../../../../assets/more-icon.svg "inline") басып, **Жаңарту** тармағын таңдаңыз.
1. Ашылған терезеде өзгерістермен танысыңыз.
1. (Опционалды) Аддонмен үйлесімді болуы үшін кластер нұсқасын [жаңартыңыз](../../update#k8s-update).
1. Аддон баптауларына қажетті өзгерістерді енгізіңіз.
1. **Жаңарту** батырмасын басыңыз.

</tabpanel>
</tabs>

Егер жаңарту қате аяқталса:

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
</tablist>
<tabpanel>



1. [орнатылған аддондардың](#k8s-manage-addons-installed) жалпы тізімінде **Жаңартуды қайталау** батырмасын басыңыз.
1. Ақаулықты жою нұсқаларының бірін таңдаңыз:

   - **Қалпына келтіру**: аддонды жаңартудың соңғы баптауларына өзгерістер енгізу.
   - **Қалпына түсіру**: аддонды жаңарту параметрлерін соңғы жұмыс күйіне дейін қалпына түсіру.

1. Ашылған терезеде аддон баптауларына қажетті өзгерістерді енгізіңіз.
1. **Жаңарту** батырмасын басыңыз.

</tabpanel>
</tabs>

## Аддонды жою {params[number=1.5;position=prefix;anchor=k8s-manage-addons-delete]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>Terraform</tab>
</tablist>
<tabpanel>



Бұл топтық операция: қажет болса, құсбелгілердің көмегімен бірден бірнеше аддонды жоюға болады.

Аддонды жою үшін:

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. Қажетті кластер орналасқан жобаны таңдаңыз.
1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
1. Қажетті кластердің атауын басыңыз.
1. **Аддондар** қойындысына өтіңіз.
1. Егер сіз External Secrets Operator қосымшасын жойғыңыз келсе, алдын-ала қадамдарды орындаңыз:
   1. Кластерге `kubectl` арқылы қосыла алатыныңызға көз [жеткізіңіз](../../../connect/kubectl#k8s-kubectl).
   1. Барлық имен кеңістігінен аддонның Custom Resource Definitions (CRD) қатысты барлық жасалған ресурс даналарын жойыңыз:

      ```console
      kubectl -n <КЕҢІСТІК_АТАУЫ> delete <РЕСУРС_ТҮРІ> <ДАНА_АТАУЫ>
      ```

      Мұнда:

      - `<КЕҢІСТІК_АТАУЫ>` — құрылған ресурс данасы орналасқан имен кеңістігі.
      - `<РЕСУРС_ТҮРІ>` — қосымша үшін жасалған ресурс түрі. Мысалдар: `ExternalSecret`, `SecretStore`, `ClusterSecretStore`.
      - `<ДАНА_АТАУЫ>` — жойғыңыз келетін дананың аты.

      Толығырақ ресми құжаттамада [External Secrets Operator](https://external-secrets.io/v2.5.0/introduction/getting-started/#uninstalling).

1. Қажетті аддон үшін келесі әрекеттердің бірін орындаңыз:

   - Құсбелгінің көмегімен аддонды таңдап, содан кейін **Жою** батырмасын басыңыз.
   - Қажетті аддон үшін ![](../../../../../assets/more-icon.svg "inline") басып, **Аддонды жою** тармағын таңдаңыз.

1. Жоюды растаңыз.

</tabpanel>
<tabpanel>



1. Егер бұл әлі жасалмаса, [Terraform орнатып, ортаны баптаңыз](../../../../../tools-for-using-services/terraform/quick-start).
1. Terraform конфигурациялық файлында жойылатын аддондар бар блокты өшіріңіз немесе түсініктемеге айналдырыңыз.
1. Жоспарланған өзгерістермен танысыңыз:

   ```console
   terraform plan
   ```

1. Өзгерістерді қолданыңыз:

   ```console
   terraform apply
   ```

</tabpanel>
</tabs>

<warn>


Қосымша үшін жасалған тұрақты көлемдер (PV) автоматты түрде жойылмайды, өйткені оларда қажетті деректер қалуы мүмкін. Қажет болса, оларды [томдарды босату саясаты](../../../concepts/storage#k8s-storage-reclaim-policies) арқылы өзіңіз алып тастаңыз.

</warn>