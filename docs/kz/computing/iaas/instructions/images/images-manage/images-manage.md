# Образдарды басқару {params[number=1;position=prefix;anchor=iaas-images-manage]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Образ — орнатылған операциялық жүйесі немесе басқа деректері бар виртуалды дискіні қамтитын файл. Образдар бұлтта виртуалды машиналарды жасау үшін қолданылады.

## Образды жасау {params[number=1.1;position=prefix;anchor=iaas-images-manage-create]}

VK Cloud қолданыстағы виртуалды машинаның дискісінен образ жасауға мүмкіндік береді.

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. [Образын жасау керек ВМ-ді тоқтатыңыз](../../../instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart).
1. **Бұлтты есептеулер → Образдар** бөліміне өтіңіз.
1. **Жасау** батырмасын басыңыз.
1. Образ параметрлерін орнатыңыз:

    - **Дереккөз**: **Диск** тармағын таңдаңыз.
    - **Дискіні таңдаңыз**: қолданыстағы виртуалды машинаның дискін таңдаңыз.
    - **Образ атауы**: образ атауын көрсетіңіз.

1. **Образ жасау** батырмасын басыңыз.

</tabpanel>
<tabpanel>



<warn>



Образ жасауға арналған диск виртуалды машинадан ажыратылған болуы және `available` мәртебесіне ие болуы керек.

</warn>

1. Дискінің `ID` мәнін алыңыз:

   ```console
   openstack volume list
   ```

1. Образ жасаңыз:

   ```console
   openstack image create --volume <ID_ДИСКА> <ИМЯ_ОБРАЗА>
   ```

1. Образдың жасалғанын тексеріңіз:

   ```console
   openstack image list --name <ИМЯ_ОБРАЗА>
   ```

   Сәтті жасалған образ `active` мәртебесіне ие болуы керек.

</tabpanel>
</tabs>

## Образды импорттау {params[number=1.2;position=prefix;anchor=iaas-images-manage-import]}

VK Cloud операциялық жүйелер бойынша [кейбір шектеулері](/kz/computing/iaas/concepts/oper-system) бар виртуалды машиналардың жеке образдарын жүктеп алуды қолдайды.

<warn>


Тек RAW форматындағы образдарға қолдау көрсетіледі. Егер образыңыз басқа форматта болса, [оны түрлендіріңіз](../../../how-to-guides/packer#iaas-packer-convert-image).

</warn>

Образды импорттаудың ұсынылатын тәсілі — CLI пайдалану.

Жүктелетін файлдың өлшемі [шектеулі](/kz/tools-for-using-services/account/concepts/quotasandlimits#include-quotasandlimits-images-volumes).

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. **Бұлтты есептеулер → Образдар** бөліміне өтіңіз.
1. **Жасау** батырмасын басыңыз.
1. Импорт параметрлерін орнатыңыз:

    - **Дереккөз**: **Файл** тармағын таңдаңыз.
    - **Файлды таңдаңыз**: RAW форматындағы образ файлын жүктеңіз.
    - **Образ атауы**: образ атауын көрсетіңіз.

1. **Образ жасау** батырмасын басыңыз.

</tabpanel>
<tabpanel>



Образды импорттау командасының параметрлері резервтік көшіруді қолдау қажеттілігіне байланысты:

- Қолдау қажет болмаса, пәрменді орындаңыз:

  ```console
  openstack image create --private --container-format bare --disk-format raw --property store=s3 --file <ФАЙЛ_ОБРАЗА> <ИМЯ_ОБРАЗА>
  ```

- Қолдау қажет болса, жоғарыдағы пәрменге `--property hw_qemu_guest_agent=yes --property os_require_quiesce=yes` параметрлерін қосыңыз.

</tabpanel>
</tabs>

## Образды экспорттау {params[number=1.3;position=prefix;anchor=iaas-images-manage-export]}

<tabs>
<tablist>
<tab>OpenStack CLI</tab>
<tab>cURL</tab>
</tablist>
<tabpanel>



1. Тізімнен образдың `ID` мәнін және диск пішімін `Disk Format` алыңыз:

   ```console
   openstack image list --long
   ```

1. Образды экспорттаңыз:

   ```console
   openstack image save --file <ИМЯ_ФАЙЛА>.<ФОРМАТ_ОБРАЗА> <ID_ОБРАЗА>
   ```

Егер экспортталған образ RAW форматында болмаса және оны VK Cloud платформасында ВМ жасау үшін пайдалануды жоспарласаңыз, [образды түрлендіріңіз](../../../how-to-guides/packer#iaas-packer-convert-image).

</tabpanel>
<tabpanel>



1. `X-Auth-Token` қатынау токенін [алыңыз](/kz/tools-for-using-services/api/rest-api/case-keystone-token).
1. Қажетті образдың `id` және `disk_format` мәндерін алыңыз:

   ```console
   curl -H "X-Auth-Token:<ТОКЕН>" "https://infra.mail.ru:9292/v2/images"
   ```

1. Образды жүктеп алыңыз:

   ```console
   curl -H "X-Auth-Token:<ТОКЕН>" "https://infra.mail.ru:9292/v2/images/<ID_ОБРАЗА>/file" --output <ИМЯ_ФАЙЛА>.<ФОРМАТ_ОБРАЗА>
   ```

Егер экспортталған образ RAW форматында болмаса және оны VK Cloud платформасында ВМ жасау үшін пайдалануды жоспарласаңыз, [образды түрлендіріңіз](../../../how-to-guides/packer#iaas-packer-convert-image).

</tabpanel>
</tabs>

## Образдың көріну мәртебесін өзгерту {params[number=1.4;position=prefix;anchor=iaas-images-manage-status-edit]}

Образдың көріну мәртебесін өзгерту образға бірнеше жобадан қол жеткізуге мүмкіндік береді. Образға бірнеше жобада ортақ қолжетімділік виртуалды машиналарды өрістетуді жеделдетуге мүмкіндік береді.

VK Cloud сервисінде пайдаланушыларға образдардың төменде келтірілген көріну мәртебелері қолжетімді. төменде. 

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 75%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Мәртебе</th>
<th class="tableblock halign-left valign-top"> Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `private`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Тек жеке қолжетімділікке арналған образ</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> `shared`</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Образды бірнеше жобада пайдалануға болады</p></td>
</tr>
</tbody>
</table>

Әдепкі бойынша барлық образдар `private` мәртебесіне ие. Образды басқа жобалармен бөлісу үшін:

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. **Бұлтты есептеулер → Образдар** бөліміне өтіңіз.
1. Қажетті образ үшін ![ ](/kz/assets/more-icon.svg "inline") батырмасын басып, **Образмен бөлісу** тармағын таңдаңыз.
1. Ашылған терезеде образбен бөлісу қажет жоба түрін таңдаңыз:

    - **Менің жобаларым**: сіз иесі болып табылатын жобалармен образбен бөлісуге мүмкіндік береді.

      Егер осы түр таңдалса, **Жоба ID** өрісінде тізімнен `mcsNNNNNNNNNN` түріндегі [жобаның бірегей идентификаторын (PID)](/kz/tools-for-using-services/account/instructions/project-settings/manage#project-pid-view) таңдаңыз. Бірнеше жобаны қосуға болады.

    - **Басқа жобалар**: образбен барлық қалған жобалармен бөлісуге мүмкіндік береді.

      Егер осы түр таңдалса, **OpenStack-тағы жоба ID** өрісінде `exampled4ef0547e5b222f445` түріндегі [Project ID](https://cloud.vk.ru/docs/tools-for-using-services/api/rest-api/endpoints#rest-api-endpoints-get-project-id) көрсетіңіз, ол жобаның бірегей идентификаторымен сәйкес келмейді. Бірнеше жобаны қосуға болады.

1. **Қолжетімділікке рұқсат беру** батырмасын басыңыз.

</tabpanel>
<tabpanel>



1. Тізімнен образдың `ID` мәнін алыңыз:

   ```console
   openstack image list
   ```

1. Жеке образ туралы толық ақпаратты көрсетіңіз:

   ```console
   openstack image show <ID_ОБРАЗА>
   ```

   Образдың көріну мәртебесі `visibility` жолында көрсетіледі.

1. Образ мәртебесін өзгертіңіз:

   ```console
   openstack image set --shared <ID_ОБРАЗА>
   ```

1. Образды жобаға қосыңыз:

   ```console
   openstack image add project <ID_ОБРАЗА> <ID_ПРОЕКТА>
   ```

1. Образдың жобаға қосылғанын растаңыз. Ол үшін қабылдаушы жобаның пайдаланушысы келесі пәрменді орындауы керек:

   ```console
   openstack image set --accept <ID_ОБРАЗА>
   ```

Образға қолжетімділігі бар жобаларды көру үшін пәрменді орындаңыз:

```console
openstack image member list <ID_ОБРАЗА>
```

</tabpanel>
</tabs>

## Образды жою {params[number=1.5;position=prefix;anchor=iaas-images-manage-delete]}

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>OpenStack CLI</tab>
</tablist>
<tabpanel>



1. [Өтіңіз](https://kz.cloud.vk.kz/app/) VK Cloud жеке кабинетіне.
1. **Бұлтты есептеулер → Образдар** бөліміне өтіңіз.
1. Қажетті образ үшін келесі әрекеттердің бірін орындаңыз:

    - Жалауша арқылы образды таңдаңыз, содан кейін **Жою** батырмасын басыңыз.
    - Қажетті образ үшін ![ ](/kz/assets/more-icon.svg "inline") батырмасын басып, **Образды жою** тармағын таңдаңыз.

1. **Растау** батырмасын басыңыз.

</tabpanel>
<tabpanel>



Жобаларға тіркелмеген образды жою үшін:

```console
openstack image delete <ID_ОБРАЗА>
```

Образды жобадан жою үшін:

```console
openstack image remove project <ID_ОБРАЗА> <ID_ПРОЕКТА>
```

</tabpanel>
</tabs>
