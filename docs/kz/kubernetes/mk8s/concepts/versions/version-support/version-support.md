# Kubernetes нұсқаларын қолдау саясаты {params[number=1;position=prefix;anchor=mk8s-version-support]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>



Қазіргі уақытта VK Cloud жүйесіндегі Kubernetes aaS сервисінде Kubernetes-тің келесі нұсқалары қолжетімді:

- 1.36.5
- 1.35.6
- 1.34.2
- 1.33.3







<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


[Жаңа кластерді құру](../../../instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) кезінде Kubernetes-тің соңғы қолжетімді нұсқасын таңдаңыз. Мүмкіндік болса, [қолданыстағы кластерлерді](../../../instructions/update#mk8s-update) соңғы қолжетімді нұсқаға дейін жаңартыңыз.




Егер кластер Kubernetes-тің ескірген нұсқасын пайдаланса, оның дұрыс жұмысына кепілдік берілмейді. Қандай да бір мәселелер туындаған жағдайда техникалық қолдау қызметі оларды шешуге көмектесе алмайды.






<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


## Kubernetes нұсқаларын қолдау {params[number=1.1;position=prefix;anchor=mk8s-version-support-list]}





Kubernetes нұсқалары VK Cloud жүйесіндегі Kubernetes aaS сервисінде релиз күні шыққан сәттен бастап 14 ай бойы қолдау көрсетіледі.

Kubernetes нұсқасын қолдау тоқтатылғанға дейін 30 күн бұрын пайдаланушылар бұл туралы электрондық пошта арқылы және жеке кабинеттегі хабарландырулар орталығында хабарлама алады.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 25%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Kubernetes нұсқасы</th>
<th class="tableblock halign-left valign-top">Ресми релиз күні</th>
<th class="tableblock halign-left valign-top">VK релизіндегі Kubernetes aaS</th>
<th class="tableblock halign-left valign-top">VK релизіндегі Kubernetes aaS қолдауының аяқталуы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.36.5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">22.04.2026</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">22.12.2026</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">22.02.2028</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.35.6</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">17.12.2025</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">27.08.2026</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">27.10.2027</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">27.08.2025</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10.02.2026</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10.04.2027</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.33.x</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">15.05.2025</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">20.10.2025</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">20.12.2026</p></td>
</tr>
</tbody>
</table>

<details>
<summary>Алдыңғы нұсқалар</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 20%;">
<col style="width: 20%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Kubernetes нұсқасы</th>
<th class="tableblock halign-left valign-top">Ресми релиз күні</th>
<th class="tableblock halign-left valign-top">VK релизіндегі Kubernetes aaS</th>
<th class="tableblock halign-left valign-top">VK релизіндегі Kubernetes aaS қолдауының аяқталуы</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.32.x</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">12.12.2024</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">28.05.2025</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">03.10.2026</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.31.x</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10.12.2024</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">17.02.2025</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">03.10.2026</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.30.x</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10.09.2024</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10.12.2024</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">10.02.2026</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1.29.x</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 17.07.2024</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 30.08.2024</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 30.10.2025</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1.28.x</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 16.04.2024</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 30.06.2024</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 30.08.2025</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1.27.x</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 13.09.2023</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 11.12.2023</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 11.02.2025</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1.26.x</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 17 мая 2023</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 14.08.2023</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 17.10.2024</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1.25.x</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 17.05.2023</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 14.06.2023</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 14.08.2024</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1.24.x</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 8.12.2022</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 06.03.2023</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 06.05.2024</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1.23.x</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 13.04.2022</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 15.08.2022</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 15.10.2023</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1.22.x</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 19.01.022</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 18.02.2022</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 18.04.2023</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1.21.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 8 апреля 2021</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 12.10.2021</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 12.12.2022</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1.20.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 8.12.2020</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 01.03.2021</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 01.05.2022</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1.19.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 26.08.2020</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 23.12.2020</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 23.02.2022</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1.18.12</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 23.03.2020</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 23.12.2020</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 23.02.2022</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 1.17.8</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 9.12.2019</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 09.08.2020</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 09.12.2021</p></td>
</tr>
</tbody>
</table>
</details>





<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


Нұсқалар өзгерістерінің тарихын [Kubernetes нұсқаларының тарихы](#mk8s-version-support-version-history) бөлімінен көруге болады.

## Kubernetes нұсқаларында сервис функцияларын қолдау {params[number=1.2;position=prefix;anchor=mk8s-version-support-features-list]}






Жаңа функциялар функция мен нұсқаның үйлесімсіздігі жағдайларын қоспағанда, Kubernetes-тің барлық нұсқаларына қосылады.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6666%;">
<col style="width: 16.6669%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Атауы</th>
<th class="tableblock halign-left valign-top">1.36.х–1.27.x</th>
<th class="tableblock halign-left valign-top">1.26.x–1.24.x</th>
<th class="tableblock halign-left valign-top">1.23.x–1.21.4</th>
<th class="tableblock halign-left valign-top">1.20.x–1.17.x</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Тораптар топтарын масштабтау баптаулары</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кілттік жұпты жарамсыз ету</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Prometheus дискінің өлшемін өзгерту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Master виртуалды машинасының түрін өзгерту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластер нұсқасын жаңарту</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Белгілер мен шектеулер</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">AlmaLinux жүйесіндегі кластер тораптары</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">VK Cloud бұлтының IAM-пен интеграциясы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластердің master-тораптарын автоматты масштабтау</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">GPU қолдауы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/check.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
</tbody>
</table>




<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


## Kubernetes нұсқаларының тарихы {params[number=1.3;position=prefix;anchor=mk8s-version-support-version-history]}







<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Kubernetes нұсқасы</th>
<th class="tableblock halign-left valign-top">Kubernetes-тегі өзгерістер</th>
<th class="tableblock halign-left valign-top">Kubernetes aaS сервисіндегі өзгерістер</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.36.5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes v1.36: ハル (Haru)](https://kubernetes.io/blog/2026/04/22/kubernetes-v1-36-release/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.35.6</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes v1.35: Timbernetes](https://kubernetes.io/blog/2025/12/17/kubernetes-v1-35-release/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Обновление пакетов:

- CoreDNS 1.14.6 нұсқасына жаңартылды..
- Helm3.21.3 нұсқасына жаңартылды..
- Metrics Server 0.9.0 нұсқасына жаңартылды.</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.34.2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes v1.34: Of Wind and Will (O' WaW)](https://kubernetes.io/blog/2025/08/27/kubernetes-v1-34-release/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.33.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes v1.33: Octarine](https://kubernetes.io/blog/2025/04/23/kubernetes-v1-33-release/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пакеттерді жаңарту:

- CoreDNS 1.12.3 нұсқасына жаңартылды.
- Calico 3.30.2 нұсқасына жаңартылды.
- Helm 3.18.4 нұсқасына жаңартылды</p></td>
</tr>
</tbody>
</table>

<details>
<summary>Алдыңғы нұсқалар</summary>


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 25%;">
<col style="width: 25%;">
<col style="width: 50%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Kubernetes нұсқасы</th>
<th class="tableblock halign-left valign-top">Kubernetes-тегі өзгерістер</th>
<th class="tableblock halign-left valign-top">Kubernetes aaS сервисіндегі өзгерістер</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.32.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes v1.32: Penelope](https://kubernetes.io/blog/2024/12/11/kubernetes-v1-32-release/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.31.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes v1.31: Elli](https://kubernetes.io/blog/2024/08/13/kubernetes-v1-31-release/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Kubernetes кластерлерінде GPU пайдалануға және оны басқаруға мүмкіндік қосылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.30.5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes v1.30: Uwubernetes](https://kubernetes.io/blog/2024/04/17/kubernetes-v1-30-release/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.29.7</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes v1.29: Mandala](https://kubernetes.io/blog/2023/12/13/kubernetes-v1-29-release/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.28.9</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes v1.28: Planternetes](https://kubernetes.io/blog/2023/08/15/kubernetes-v1-28-release/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.27.6</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes v1.27: Chill Vibes](https://kubernetes.io/blog/2023/04/11/kubernetes-v1-27-release/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластердің master-тораптарын автоматты масштабтау іске асырылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.26.5</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes v1.26: Electrifying](https://kubernetes.io/blog/2022/12/09/kubernetes-v1-26-release/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Пакеттерді жаңарту:

- Calico 3.26.1 нұсқасына жаңартылды.
- Helm 3.12.2 нұсқасына жаңартылды.
- Gatekeeper 3.12.0 нұсқасына жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.25.1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes v1.25: Combiner](https://kubernetes.io/blog/2022/08/23/kubernetes-v1-25-release/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">![](../../../../../assets/no.svg "inline")</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.24.9</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes 1.24: Stargazer](https://kubernetes.io/blog/2022/05/03/kubernetes-1-24-release-announcement/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Calico 3.25.0 нұсқасына жаңартылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.23.6</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes 1.23: The Next Frontier](https://kubernetes.io/blog/2021/12/07/kubernetes-1-23-release-announcement/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">VK Cloud бұлтының IAM-пен интеграциясы қосылды</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.22.6</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes 1.22: Reaching New Peaks](https://kubernetes.io/blog/2021/08/04/kubernetes-1-22-release-announcement/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластер тораптарында [AlmaLinux](https://wiki.almalinux.org) 9-нұсқадағы операциялық жүйесі пайдаланылады.

Әдепкі бойынша аттар кеңістіктері (namespace) үшін тұтынылатын есептеу ресурстарына ([limit ranges](https://kubernetes.io/docs/concepts/policy/limit-range/)) шектеу орнатылады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.21.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes 1.21: Power to the Community](https://kubernetes.io/blog/2021/04/08/kubernetes-1-21-release-announcement/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластер тораптарында [AlmaLinux](https://wiki.almalinux.org) 8-нұсқадағы операциялық жүйесі пайдаланылады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">1.20.4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">[Kubernetes 1.20: The Raddest Release](https://kubernetes.io/blog/2020/12/08/kubernetes-1-20-release-announcement/)</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Кластердің [орындау ортасы](https://kubernetes.io/docs/setup/production-environment/container-runtimes/) (runtime) [CRI-O](https://cri-o.io/) ортасына ауыстырылды.

[Логтарды сақтау пішімі](../../../../../cases/cases-logs/case-fluent-bit) өзгертілді</p></td>
</tr>
</tbody>
</table>
</details>



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>
