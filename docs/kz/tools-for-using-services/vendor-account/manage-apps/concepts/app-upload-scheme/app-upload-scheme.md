


<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Marketplace-тегі image-based қосымшасының сервистік пакетін жүктеу Infra API сервисі арқылы орналастыру жүйесімен жүзеге асырылады. Процесске VK Cloud платформасының келесі компоненттері қатысады:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 28.5714%;">
<col style="width: 71.4286%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">Сипаттамасы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Infra API</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Image-based қосымшаларын орналастыру үшін marketplace пен VK Cloud платформасының интеграция нүктесі болып табылады. Infra API сервистік пакетті жүктеп жатқан немесе сервис инстансын орналастырып жатқан пайдаланушы деректерін тексереді. Сәтті тексеруден кейін Infra API Terraform манифестінде сипатталған ресурстарды жасау үшін сервистер аралық өзара әрекеттесуге қол жеткізеді. Infra API орналастыру жүйесімен және конфигурацияларды басқару сервисімен өзара әрекеттеседі</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Орналастыру жүйесі (Deployment system)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VK Cloud-та ВМ-де image-based қосымшасын орналастыруды қамтамасыз етеді. Сервисдің инфрақұрылымы мен ПО-сын басқарады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Image-based брокер</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервис инстансының өмірлік циклін басқарады, тенанттарды қамтиды. Тенанттар бір поставщиктің (`vendor`) image-based қосымшаларын біріктіреді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Конфигурацияларды басқару сервисі (Configuration system)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Келесілер сақталатын сервер:

* Terraform манифесттерінде сипатталған конфигурация.
* Скрипттердің орындалу нәтижелері.
* Сервис инстансының ағымдағы конфигурациясы.

ВМ-ге орнатылатын агенттің өзекті нұсқасына қол жеткізуді қамтамасыз етеді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Marketplace агенті (Agent)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервисді орналастыру процесінде ВМ-ге орнатылатын бағдарламалық қамтамасыз ету. Толығырақ — [Marketplace агенті](/kz/tools-for-using-services/vendor-account/manage-apps/concepts/vendor-preconditions/ib_image_agent) бөлімінде</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Сервистік пакет (VK Cloud product package)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">YAML-файлдары мен Terraform манифесттерінің құрылымдалған жиынтығы</p></td>
</tr>
</tbody>
</table>

Төменде image-based қосымшасын жүктеу процесінде аталған компоненттердің өзара әрекеттесу схемасы келтірілген.

<img src="../../assets/IB_upload.png" alt="pic1" class="pp-img--align-left pp-img-noBorder" />

Схемада `NameSpace_test` және `NameSpace_public` — Marketplace-тің тесттік және ашық атау кеңістіктері. Әрбір сервис үшін олар поставщик Marketplace-тен жүктеуге дайындалу кезінде алатын сервистік кілтте беріледі