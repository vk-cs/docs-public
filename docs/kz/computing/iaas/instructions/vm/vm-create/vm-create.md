# ВМ құру {params[number=1;position=prefix;anchor=iaas-vm-create]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Cloud Servers қызметінде виртуалды машиналарды жеке кабинет арқылы, OpenStack CLI немесе Terraform арқылы құруға болады. Виртуалды машинаны Terraform көмегімен құру үшін [Terraform бөліміндегі нұсқаулықты](../../../../../tools-for-using-services/terraform/how-to-guides/iaas/create#terraform-iaas-create) пайдаланыңыз.

VK Cloud командасы кейбір ОС-ның бейнелерін дайындаған. Дайын бейнелер тізімі жеке кабинетте [жаңа виртуалды машинаны құру терезесінде](https://kz.cloud.vk.kz/app/services/infra/servers/add) қолжетімді. Сонымен қатар, ОС бейнесін өз бетінше [импорттауға](../../../../../computing/iaas/instructions/images/images-manage#iaas-images-manage-import) болады.

<info>


ВМ параметрлерін баптау мүмкіндігі әр түрлі операциялық жүйелер үшін өзгеше болуы мүмкін.

</info>

ВМ құру үшін:

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. Шоттың балансы оң екенін және қалаған конфигурациядағы виртуалды машинаны құруға [квоталар](../../../../../tools-for-using-services/account/concepts/quotasandlimits#tools-account-concepts-quotasandlimits) жеткілікті екенін тексеріңіз.
1. **Облачные вычисления** → **Виртуальные машины** бөліміне өтіңіз.
1. **Создать инстанс** немесе **Добавить** түймесін басыңыз.

    - **Операциялық жүйе**: [операциялық жүйе нұсқасын](../../../concepts/oper-system) немесе бұрын VK Cloud ішінде [жасаған](../../images/images-manage#iaas-images-manage-create) не [импорттаған](../../images/images-manage#iaas-images-manage-import) образды таңдаңыз.
    - **Виртуалды машина санаты**: ВМ-нің алдын ала орнатылған конфигурацияларының [санатын](../../../concepts/vm/flavor#iaas-flavor-vm-categories) таңдаңыз.
    - **Виртуалды машина түрі**: ВМ-нің алдын ала орнатылған конфигурациясын таңдаңыз.

</tabpanel>
<tabpanel>



1. OpenStack CLI жұмысына дайындалыңыз:

    1. Ағымдағы пайдаланушы үшін API арқылы қолжетімділікті [белсендіріңіз](/kz/tools-for-using-services/api/rest-api/enable-api).
    1. OpenStack клиентінің [орнатылғанына](/kz/tools-for-using-services/cli/openstack-cli#tools-cli-openstack) көз жеткізіп, жобада [аутентификациядан өтіңіз](/kz/tools-for-using-services/cli/openstack-cli#openstack-authorize).

   

1. Деректерді жинаңыз:

   1. Қолжетімді ВМ түрлерінің тізімін алыңыз және қажетті идентификаторды сақтаңыз:

      ```console
      openstack flavor list
      ```

   1. Қолжетімді ВМ бейнелерінің тізімін алыңыз және қажетті идентификаторды сақтаңыз:

       ```console
       openstack image list
       ```

       Бейнені аты бойынша табу үшін фильтрді пайдаланыңыз:

       ```console
       openstack image list | grep -i <БЕЙНЕ_АТЫНЫҢ_БӨЛІГІ>
       ```

       Мысалы, Astra Linux бейнесін іздеу үшін:

       ```console
       openstack image list | grep -i alse
       ```

   1. Қауіпсіздік топтарының тізімін алыңыз:

      ```console
      openstack security group list
      ```

      - Linux ВМ құрып, оған SSH арқылы қосылу үшін `ssh` немесе `ssh+www` тобының идентификаторын сақтаңыз.
      - Windows ВМ құрып, оған RDP арқылы қосылу үшін `rdp` немесе `rdp+www` тобының идентификаторын сақтаңыз.

      Желілік қолжетімділік ережелерін баптау туралы толығырақ [Қауіпсіздік топтары](../../../../../networks/vnet/instructions/secgroups#vnet-secgroups) бөлімінде.

   1. Қолжетімді желілердің тізімін алыңыз және қажетті идентификаторды сақтаңыз:

      ```console
      openstack network list
      ```

      - Егер `ext-net` желісі таңдалса, виртуалды машинаға сыртқы IP-мекенжай автоматты түрде тағайындалады.
      - Егер жеке желі таңдалса, виртуалды машина құрылғаннан кейін оған [Floating IP-мекенжайын тағайындауға](../../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip) болады.

   1. Қолжетімді кілттік жұптардың тізімін алыңыз және қажетті кілттік жұптың атын сақтаңыз:

      ```console
      openstack keypair list
      ```

      Жаңа кілттік жұп құру үшін:

      1. Кілтті генерациялаңыз:

         ```console
         ssh-keygen -t rsa -b 2048 -f ~/.ssh/my_key -N ""
         ```

      1. Кілтті жүктеңіз:

         ```console
         openstack keypair create --public-key ~/.ssh/my_key.pub --type ssh <КІЛТТІК_ЖҰПТЫҢ_АТЫ>
         ```

1. Жүктеу дисін құрыңыз:

   ```console
   openstack volume create root-volume --size <ДИСК_КӨЛЕМІ> --image <БЕЙНЕ_ID> --availability-zone MS1 --bootable
   ```

   Мұнда:

   - `<ДИСК_КӨЛЕМІ>` — дискінің ГБ шамасындағы өлшемі.

     Максимальді өлшем шектелген. Толығырақ — [Квоталар және лимиттер](../../../../../tools-for-using-services/account/concepts/quotasandlimits#quotasandlimits-images-volumes-no-quotas-limits) бөлімінде.
     

   - `<БЕЙНЕ_ID>` — бұрын алынған бейненің идентификаторы.

1. ВМ құрыңыз:

   ```console
   openstack server create <ВМ_АТЫ> \
                           --volume <ДИСК_ID> \
                           --network <ЖЕЛІ_ID> \
                           --flavor <КОНФИГУРАЦИЯ_ҮЛГІСІ_ID> \
                           --security-group <ҚАУІПСІЗДІК_ТОБЫ> \
                           --key-name <КІЛТТІК_ЖҰПТЫҢ_АТЫ> \
                           --availability-zone <ҚОЛЖЕТІМДІЛІК_ЗОНАСЫ>
   ```

   <warn>

   
   Егер `--network` опциясында сыртқы желі (`ext-net`) көрсетілсе, ВМ құру командасына `--use-config-drive` опциясын қосыңыз.
   

   </warn>

   Виртуалды машина құрылғаннан кейін ол туралы ақпарат көрсетіледі. `adminPass` өрісін тауып, оның мәнін сақтаңыз. Ол VNC консолі арқылы серверге кіру үшін қажет болады.

1. Құрылған ВМ күйін тексеріңіз:

   ```console
   openstack server list
   ```

   Құрылған машина қолжетімді ВМ тізімінде пайда болуы және `ACTIVE` статусқа ие болуы тиіс.

<info>


CLI арқылы ВМ құрудың кейбір ерекшеліктері:

- Қолжетімділік зонасы көрсетілмесе, кездейсоқ бірі таңдалады.
- Диск көрсетілмесе, «эфемерді диск» (шектеулері бар) құрылады.

</info>

</tabpanel>
</tabs>