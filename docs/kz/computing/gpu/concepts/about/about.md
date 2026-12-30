# Қызмет туралы {params[number=1;position=prefix;anchor=gpu-about]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Cloud GPU — бұл өнімділіктің берілген параметрлері бар дайын [конфигурация үлгілері](#gpu-about-flavors) форматында графикалық процессорларға (GPU) қол жеткізуді ұсынатын бұлттық сервис. GPU деректерді параллель өңдеуге оңтайландырылған, бұл оларды жоғары есептеу қуатын қажет ететін тапсырмалар үшін тиімді етеді: жоғары өнімді есептеулер (HPC), машиналық оқыту, модельдеу, кескіндер мен бейнені өңдеу.

## Қызметтің артықшылықтары {params[number=1.1;position=prefix;anchor=gpu-about-advantages]}


<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Санат</th>
<th class="tableblock halign-left valign-top"> Сипаттама</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Жоғары өнімділік**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Мыңдаған ядролардың арқасында параллель тапсырмалар үшін есептеулерді жеделдету. 
1 GPU сервері параллель өңдеуді қажет ететін тапсырмалар үшін өнімділігі бойынша 100 CPU серверіне дейін баламалы</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Масштабталу**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Жүктемеге байланысты GPU конфигурациясын (саны, түрі) динамикалық өзгерту. 
Ресурстарды нақты пайдалану бойынша тарификация</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Қолжетімділік**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Ресурстарға тәулік бойы қол жеткізу. 
Процестерді автоматтандыру үшін API және VK Cloud-тың басқа сервистерімен интеграция</p></td>
</tr>
</tbody>
</table>

## Қызмет қандай тапсырмаларға сай келеді {params[number=1.2;position=prefix;anchor=gpu-about-task]}

- **Машиналық оқыту**: терең нейрондық желілерді оқыту мен инференсті жеделдету. Бұл үлкен көлемдегі деректерді өңдеуге мүмкіндік береді және модельдерді оқыту уақытын қысқартады. Мысалдар: кескіндерді жіктеу, табиғи тілді өңдеу, сөйлеуді тану.

- **Жоғары өнімді есептеулер (HPC)**: ғылыми зерттеулер, модельдеу және деректерді талдау үшін жоғары өнімділік. Мысалдар: физикалық процестерді модельдеу, геномды талдау, ауа райын болжау.

- **Рендеринг**: графиканы, анимацияны және визуалдық әсерлерді рендерлеуді жеделдету. Мысалдар: фильмдер жасау, анимация, сәулеттік визуализация.

- **GPU-жеделдетілген есептеулер**: жоғары есептеу қуатын қажет ететін тапсырмаларды шешу. Мысалдар: үлкен деректерді өңдеу, ғылыми есептеулер, қаржылық модельдеу.

- **Бейне және 3D-графикамен қашықтан жұмыс істеу**: бейне және 3D-графикамен жұмыс істейтін кәсіби қолданбалар үшін жоғары өнімділік. Мысалдар: бейнемонтаж, 3D-модельдеу, CAD-жүйелерімен жұмыс.

## Конфигурация үлгілері {params[number=1.3;position=prefix;anchor=gpu-about-flavors]}

Cloud GPU шешімдері NVIDIA® Tesla® графикалық үдеткіштерінің базасында құрылған. 


Бюджет пен тапсырмалардың күрделілігіне байланысты әртүрлі нұсқалар <!---[конфигурация үлгілері](../../../../computing/iaas/concepts/vm/flavor#)--> (flavors) қолжетімді: [бөлінген GPU](#gpu-about-flavors) бар немесе [vGPU технологиясы](#gpu-about-vgpu-flavors) негізінде. Айырмашылықтар туралы толығырақ — [vGPU туралы бөлімде](../../../../computing/gpu/concepts/vgpu#gpu-vgpu).

### Бөлінген GPU {params[number=1.3.1;position=prefix;anchor=gpu-about-flavors-model]}

Бір және одан да көп GPU қосуға болады. Графикалық үдеткіштің бүкіл ресурсы бір ВМ-ге бөлінеді.

Конфигурация үлгісінің атауы келесі түрде құралады:

```plaintext
<КАТЕГОРИЯ_ВМ>-<ЧИСЛО_CPU>-<ОБЪЕМ_RAM>-<МОДЕЛЬ_GPU>-<КОЛИЧЕСТВО_GPU>
```

[конфигурация үлгісінің атауындағы](../../../../computing/iaas/concepts/vm/flavor#flavor_names) `SXM4` жұрнағы NVIDIA GPU қосылу форм-факторы мен интерфейсін көрсетеді.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **GPU моделі**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Конфигурация**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Параметрлер**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla V100</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU1-16-48-V100-1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 16 vCPU, 48 ГБ RAM, 1x V100</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla V100</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU1-32-96-V100-2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 32 vCPU, 96 ГБ RAM, 2x V100</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla V100</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU1-64-192-V100-4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 64 vCPU, 192 ГБ RAM, 4x V100</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla V100S</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU2-24-72-V100S-1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 24 vCPU, 72 ГБ RAM, 1x V100S</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla V100S</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU2-48-144-V100S-2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 48 vCPU, 144 ГБ RAM, 2x V100S</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla V100S</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU2-96-288-V100S-4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 96 vCPU, 288 ГБ RAM, 4x V100S</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla A100 40GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU1A-32-96-A100-1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 32 vCPU, 96 ГБ RAM, 1x A100 40GB</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla A100 40GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU1A-64-192-A100-2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 64 vCPU, 192 ГБ RAM, 2x A100 40GB</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla A100 40GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU1A-128-384-A100-4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 128 vCPU, 384 ГБ RAM, 4x A100 40GB</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla A100 80GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU3-32-192-A100x80-1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 32 vCPU, 192 ГБ RAM, 1x A100 80GB</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla A100 80GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU2-64-384-A100x80-2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 64 vCPU, 384 ГБ RAM, 2x A100 80GB</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla A100 80GB</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU3-112-768-A100x80-4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 112 vCPU, 768 ГБ RAM, 4x A100 80GB</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla A100 80GB SXM4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU3-32-192-A100x80-sxm4-1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 32 vCPU, 192 ГБ RAM, 1x A100 80GB SXM4</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla A100 80GB SXM4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU3-64-384-A100x80-sxm4-2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 64 vCPU, 384 ГБ RAM, 2x A100 80GB SXM4</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla A100 80GB SXM4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU3-112-768-A100x80-sxm4-4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 112 vCPU, 768 ГБ RAM, 4x A100 80GB SXM4</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla L4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU2-16-72-L4-1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 16 vCPU, 72 ГБ RAM, 1x L4</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla L4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU2-32-144-L4-2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 32 vCPU, 144 ГБ RAM, 2x L4</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla L4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU2-64-288-L4-4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 64 vCPU, 288 ГБ RAM, 4x L4</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla L40S</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU3-16-112-L40S-1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 16 vCPU, 112 ГБ RAM, 1x L40S</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla L40S</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU3-32-224-L40S-2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 32 vCPU, 224 ГБ RAM, 2x L40S</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla L40S</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU3-64-448-L40S-4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 64 vCPU, 448 ГБ RAM, 4x L40S</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla A30</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU2-12-112-A30-1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 12 vCPU, 112 ГБ RAM, 1x A30</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla A30</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU2-24-224-A30-2</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 24 vCPU, 224 ГБ RAM, 2x A30</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla A30</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU2-48-448-A30-4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 48 vCPU, 448 ГБ RAM, 4x A30</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla H200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU-44-256-H200-1</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 44 vCPU, 256 ГБ RAM, 1x H200</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla H200</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> GPU-240-2048-H200-8</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 240 vCPU, 2048 ГБ RAM, 8x H200</p></td>
</tr>
</tbody>
</table>

### vGPU үлгілері {params[number=1.3.2;position=prefix;anchor=gpu-about-vgpu-flavors]}

Бір GPU-ден артық қоспауға болады. Графикалық үдеткіштің ресурсы [vGPU технологиясы](../../../../computing/gpu/concepts/vgpu#gpu-vgpu) арқылы бөлінеді.

Конфигурация үлгісінің атауы келесі түрде құралады:

```plaintext
<КАТЕГОРИЯ_ВМ>-<ЧИСЛО_CPU>-<ОБЪЕМ_RAM>-<МОДЕЛЬ_GPU>-<ПРОФИЛЬ_VGPU>
```

Мұнда `<ПРОФИЛЬ_VGPU>` — ГБ-тағы VRAM көлемі.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **vGPU моделі**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Конфигурация**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Параметрлер**</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla L4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> vGPU-2-8-L4-1Q</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 vCPU, 8 ГБ RAM, 1024 МБ VRAM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla L4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> vGPU-2-8-L4-2Q</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 2 vCPU, 8 ГБ RAM, 2048 МБ VRAM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla L4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> vGPU-4-8-L4-2Q</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 vCPU, 8 ГБ RAM, 2048 МБ VRAM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla L4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> vGPU-4-16-L4-4Q</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 4 vCPU, 16 ГБ RAM, 4096 МБ VRAM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla L4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> vGPU-8-16-L4-8Q</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 8 vCPU, 16 ГБ RAM, 8192 МБ VRAM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla L4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> vGPU-16-32-L4-12Q</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 16 vCPU, 32 ГБ RAM, 12288 МБ VRAM</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Tesla L4</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> vGPU-32-64-L4-24Q</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> 32 vCPU, 64 ГБ RAM, 24576 МБ VRAM</p></td>
</tr>
</tbody>
</table>
