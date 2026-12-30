# API арқылы рұқсатты басқару {params[number=1;position=prefix;anchor=rest-api-enable]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

VK Cloud жүйесімен публичтік API және OpenStack CLI, Terraform, kubectl сияқты қосымша құралдар арқылы жұмыс істеу үшін API арқылы рұқсатты белсендіру қажет.

## API арқылы рұқсатты белсендіру {params[number=1.1;position=prefix;anchor=rest-api-enable-activate]}

1. Егер бұрын жасалмаса, [сервислік есептік жазбаны жасаңыз](../../../../access/iam/instructions/service-account-manage#service-account-create).
1. Егер бұрын алынбаса, API-ға қолжетімділік алыңыз:

   1. [OpenStack RC-файлды жүктеп алыңыз](../../../../access/iam/instructions/service-account-manage#service-account-download-rc-file).
   1. [СУЗ көмегімен OpenStack CLI-де авторизацияланңыз](../../../../access/iam/instructions/service-account-manage#service-account-authorize).

1. Беттың жоғарғы жағындағы пайдаланушы атын басып, API арқылы рұқсатты келесі тәсілдердің бірімен қосыңыз:

      <tabs>
      <tablist>
      <tab>Жоба баптаулары</tab>
      <tab>Аккаунт баптаулары</tab>
      </tablist>
      <tabpanel>
      
      

      1. Ашылмалы тізімнен **Жоба баптаулары** опциясын таңдаңыз.
      1. **API арқылы қолжетімділік** қойындысында **API арқылы қолжетімділікті белсендіру** түймесін басыңыз.

      
      
      </tabpanel>
      <tabpanel>
      
      

      1. Ашылмалы тізімнен **Аккаунт баптаулары** опциясын таңдаңыз.
      1. VK Cloud аккаунтының **Қауіпсіздік** бөліміне өтіңіз.
      1. **Қосымша рұқсаттар** блогында **API арқылы қолжетімділік** опциясын қосыңыз.

      
      
      </tabpanel>
      </tabs>

## API арқылы рұқсатты өшіру {params[number=1.2;position=prefix;anchor=rest-api-enable-deactivate]}

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. Беттың жоғарғы жағындағы пайдаланушы атын басып, **Аккаунт баптаулары** опциясын таңдаңыз.
1. **Қауіпсіздік** бөлімінде **API арқылы қолжетімділік** опциясын өшіріңіз.