# Трафикті шектеу {params[number=1;position=prefix;anchor=vnet-traffic-limiting]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## IP Source Guard пайдалану {params[number=1.1;position=prefix;anchor=vnet-traffic-limiting-source-guard]}

OpenStack порттары үшін [IP Source Guard](../../../../networks/vnet/instructions/source-guard#vnet-source-guard) пайдаланатын IP-адрестер тізімін көрсетуге болады.
Порт арқылы тек көзінің IP-мекенжайы осы тізімде бар трафик қана өтеді. Бұл IP-мекенжайды ауыстыру шабуылдарынан қорғануға көмектеседі.

Мысалы, мыналарға рұқсат беруге болады:

- OpenStack портын пайдаланатын виртуалды машинадан келетін трафикке ғана.
- Виртуалды машина арқылы өтетін бүкіл трафикке (`0.0.0.0/0`). Бұл виртуалды машина трафикті өңдеуге қатысып, желінің аралық торабы болған кезде (мысалы, маршрутизатор, файервол немесе VPN-шлюз) пайдалы болуы мүмкін.

## Қауіпсіздік топтарын пайдалану {params[number=1.2;position=prefix;anchor=vnet-traffic-limiting-secgroups]}

Қауіпсіздік топтары инстанстар порттарына тағайындалады және виртуалды желілердегі трафикті шектейді. Бұл топтар кіріс және шығыс трафикті өңдеу ережелерін қамтиды және «рұқсат етілмегеннің бәріне тыйым салынады» қағидаты бойынша жұмыс істейді.

Жеке кабинетте мәндерді жасау кезінде әр портқа қауіпсіздік тобы тағайындалады. Бұл платформа ішіндегі трафик қауіпсіздігін қамтамасыз етеді.

Келесі порттар үшін қауіпсіздік тобы автоматты түрде тағайындалады:

- Виртуалды машиналар порттары — әдепкі қауіпсіздік тобы.
- Қызметтік порттар (мысалы, маршрутизатор немесе жүктеме теңгергіші үшін) — әдепкі қауіпсіздік тобы.
- PaaS-сервистерінің инстанстары — автоматты түрде жасалатын арнайы қауіпсіздік топтары.

Виртуалды машиналар порттарына, соның ішінде PaaS-сервистері инстанстарына бірнеше қауіпсіздік тобын тағайындауға болады. Сіз басқа алдын ала бапталған топтарды пайдалана аласыз немесе өз топтарыңызды жасай аласыз.

OpenStack CLI және Terraform порттарды басқарудың кеңірек мүмкіндіктерін ұсынады: кез келген порттарға өз қауіпсіздік топтарыңызды тағайындай аласыз немесе тіпті портты қауіпсіздік тобынсыз жасай және пайдалана аласыз.

## default қауіпсіздік тобы {params[number=1.3;position=prefix;anchor=vnet-traffic-limiting-default-sg]}

Әдепкі бойынша жоба ішінде тек `default` қауіпсіздік тобы ғана қолжетімді. Бұл топ келесі трафикке рұқсат береді:

- Дәл осындай қауіпсіздік тобы бапталған басқа порттардан келетін барлық кіріс трафик. Бұл ереже VK Cloud ішіндегі мәндер арасында деректер алмасуды қамтамасыз етеді.
- Барлық шығыс трафик.

Мысалы, осы қауіпсіздік тобы бар ВМ-ге VK Cloud ішінен, соның ішінде VNC-консоль арқылы немесе бұлт ішіндегі `default` тобы қосылған басқа ВМ-ден қосыла аласыз. Бірақ ол сыртқы желіге қосылып, жария IP-мекенжайы болса да, оған SSH арқылы қосыла алмайсыз.

`default` тобы жеке кабинетте, OpenStack CLI және Terraform арқылы қолжетімді.

## Алдын ала бапталған қауіпсіздік топтары {params[number=1.4;position=prefix;anchor=vnet-traffic-limiting-preset-sg]}

Жеке кабинетте сіз алдын ала бапталған қауіпсіздік топтарын келесі ережелермен пайдалана аласыз.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 16.6666%;">
<col style="width: 33.3333%;">
<col style="width: 50.0001%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Топ атауы</th>
<th class="tableblock halign-left valign-top">Сипаттама</th>
<th class="tableblock halign-left valign-top">Ереже</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**ssh**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">SSH-трафикке рұқсат береді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кез келген IP-адрестерден TCP `22` портына кіріс трафикке рұқсат етілген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**ssh+www**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">SSH және HTTP(S)-трафикке рұқсат береді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кез келген IP-адрестерден TCP порттарына кіріс трафикке рұқсат етілген:

- `22`
- `80`
- `443`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**rdp**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">RDP-трафикке рұқсат береді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кез келген IP-адрестерден TCP `3389` портына кіріс трафикке рұқсат етілген</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**rdp+www**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">RDP және HTTP(S)-трафикке рұқсат береді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кез келген IP-адрестерден TCP порттарына кіріс трафикке рұқсат етілген:

- `3389`
- `80`
- `443`</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">**all** (**Барлығына рұқсат етілген**)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бүкіл трафикке рұқсат береді</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кез келген IP-адрестерден келетін кез келген кіріс трафикке рұқсат етілген</p></td>
</tr>
</tbody>
</table>

Алдын ала бапталған қауіпсіздік тобын пайдалану үшін, осы топпен [ВМ жасаңыз](../../../../computing/iaas/instructions/vm/vm-create#iaas-vm-create). Осыдан кейін топ жоба ішінде пайда болады және ВМ жойылғаннан кейін де қолжетімді болады.

ВМ-ге тағайындауға болатын алдын ала бапталған қауіпсіздік топтары ОС образына байланысты:

- ОС Linux бар ВМ үшін мына топтар қолжетімді: **ssh**, **ssh+www**, **all** (**Барлығына рұқсат етілген**).
- ОС Windows бар ВМ үшін мына топтар қолжетімді: **rdp**, **rdp+www**, **all** (**Барлығына рұқсат етілген**).

<info>


OpenStack CLI және Terraform арқылы жұмыс істегенде алдын ала бапталған топтар жоқ. Осындай ережелері бар топтарды өзіңіз жасап, пайдалана аласыз.

</info>

## Пайдаланушылық қауіпсіздік топтары {params[number=1.5;position=prefix;anchor=vnet-traffic-limiting-custom-sg]}

Трафикті шектеудің кез келген басқа түрлерін жасай аласыз. Ол үшін белгілі бір ережелері бар қауіпсіздік топтарын [жасаңыз](../../../../networks/vnet/instructions/secgroups#vnet-secgroups-add) және оларды инстанстар порттарына [тағайындаңыз](../../../../networks/vnet/instructions/secgroups#vnet-secgroups-instance-add-sg).

Пайдаланушылық қауіпсіздік топтары дұрыс жұмыс істеуі үшін:

- Не оларға тек кіріс қана емес, шығыс ережелерін де баптаңыз.
- Не оларды кез келген шығыс трафикке рұқсат беретін әдепкі қауіпсіздік тобымен бірге қолданыңыз.

Пайдаланушылық қауіпсіздік топтарын басқару жеке кабинетте, OpenStack CLI немесе Terraform арқылы қолжетімді.

Жеке кабинетте [алдын ала бапталған топтардағыдай](#vnet-traffic-limiting-preset-sg) атаулармен топтар жасауға болмайды. Бұл топтарды жобаға тек ВМ жасау арқылы ғана қоса аласыз. OpenStack CLI және Terraform арқылы мұндай шектеулер жоқ: осындай атаулары бар қауіпсіздік топтарын жасап, оларды жоба ішінде пайдалана аласыз.
