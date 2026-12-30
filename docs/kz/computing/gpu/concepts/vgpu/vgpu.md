# vGPU: GPU виртуализациясы {params[number=1;position=prefix;anchor=gpu-vgpu]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

*vGPU* технологиясы гипервизорға арнайы драйверді пайдаланып, [Cloud GPU](../../../../computing/gpu/concepts/about#gpu-about) қолдайтын бірнеше ВМ арасында физикалық GPU ресурстарын бөлуге мүмкіндік береді.

Бұл технология физикалық GPU толық ресурсы қажет емес пайдаланушылар үшін пайдалы болады.

## Физикалық GPU-мен салыстыру {params[number=1.1;position=prefix;anchor=gpu-vgpu-comparison]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Сипаттама</th>
<th class="tableblock halign-left valign-top">Физикалық GPU</th>
<th class="tableblock halign-left valign-top">vGPU</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Икемділік және үнемдеу</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Физикалық GPU толық ресурсы төленеді, мұндай конфигурацияның құнын қолжетімді қуатты шектеу есебінен азайту мүмкін емес</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Физикалық GPU ресурсын ішінара бөлу есебінен құны төмен конфигурациялар бар, кейін бұл конфигурацияны өзгертуге болады</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Бір ВМ үшін қолжетімді GPU үлесі</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Физикалық GPU жалпы ресурсының 100%-ы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100%-ға дейін, физикалық GPU ресурстарын бөлудің ішкі саясаттарына сәйкес динамикалық түрде бөлінеді</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қолжетімді VRAM</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Физикалық GPU жадтың жалпы көлемінің 100%-ы</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Таңдалған [профильге](#gpu-vgpu-profiles) байланысты 100%-ға дейін</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Қажетті ОС баптаулары</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Графикалық драйверді орнату жеткілікті</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Драйверді орнатудан бөлек, [лицензиялау серверімен](#gpu-vgpu-licensing) жұмыс істеу үшін ОС-ты баптау қажет</p></td>
</tr>
</tbody>
</table>

## Профильдер {params[number=1.2;position=prefix;anchor=gpu-vgpu-profiles]}

Стандартты сипаттамалардан (CPU, RAM және т.б.) бөлек, [vGPU бар ВМ конфигурациялары қалыптарының](../../../../computing/gpu/concepts/about#gpu-about-vgpu-flavors) атауында *vGPU профилі* де көрсетіледі.

vGPU профилі екі бөліктен тұрады:

* Профиль түрі — GPU қандай міндеттер үшін пайдаланылатынын анықтайды. Латын әліпбиінің әрпі түрінде беріледі. Cloud GPU-де Q сериясындағы әмбебап профильдер қолданылады. Олар GPU пайдаланылатын кез келген міндеттерге жарайды, мысалы, қолданбалар интерфейстерін және күрделі 3D жобаларды рендерлеу үшін немесе CUDA негізіндегі күрделі есептеулер (AI, ML, HPC) үшін.
* Бейнежад көлемі (VRAM) — профиль шеңберінде қолжетімді болатын ГБ санын білдіреді.

Мысалы, 2 ГБ VRAM бар vGPU профилі `2Q` деп аталады.

## Лицензиялау {params[number=1.3;position=prefix;anchor=gpu-vgpu-licensing]}

vGPU жұмысы үшін NVIDIA® vGPU Software лицензиясы қажет. Cloud GPU Q сериясындағы профильдер үшін арнайы жасалған NVIDIA® vGPU Virtual Workstation лицензиясын пайдаланады.

VK Cloud-та лицензияны тексеру жергілікті NVIDIA® License Server арқылы орындалады. Пайдаланылатын ОС образына байланысты қосымша баптау қажет болуы мүмкін:

- VK Cloud образы: қосымша әрекеттер қажет емес, лицензиялау сервері әлдеқашан бапталған.
- Жеке образ: vGPU драйверін орнату және лицензиялау токенінің жұмысын баптау қажет. [Windows үшін](../../instructions/driver-install/vgpu-windows#gpu-instructions-driver-install-vgpu-windows) немесе [Linux үшін](../../instructions/driver-install/vgpu-linux#gpu-instructions-driver-install-vgpu-linux) нұсқаулықты пайдаланыңыз.

Тексеру сәтсіз болған жағдайда, ВМ сынақ режимінде 20 минутқа дейін жұмыс істейді.
