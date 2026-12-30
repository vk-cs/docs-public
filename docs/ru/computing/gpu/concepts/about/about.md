# О сервисе {params[number=1;position=prefix;anchor=gpu-about]}

Cloud GPU — это облачный сервис, который предоставляет доступ к графическим процессорам (GPU) в формате готовых [шаблонов конфигураций](#gpu-about-flavors) с заданными параметрами производительности. GPU оптимизированы для параллельной обработки данных, что делает их эффективными для задач, требующих высокой вычислительной мощности: высокопроизводительных вычислений (HPC), машинного обучения, моделирования, обработки изображений и видео.

## Преимущества сервиса {params[number=1.1;position=prefix;anchor=gpu-about-advantages]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 33.3333%;">
<col style="width: 66.6667%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top"> Категория</th>
<th class="tableblock halign-left valign-top"> Описание</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Высокая производительность**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Ускорение вычисления для параллельных задач благодаря тысячам ядер.
1 GPU сервер эквивалентен до 100 CPU серверов по производительности для задач, требующих параллельной обработки</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Масштабируемость**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Динамическое изменение конфигурации GPU (количество, тип) в зависимости от нагрузки.
Тарификация по фактическому использованию ресурсов</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Доступность**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> Круглосуточный доступ к ресурсам.
Интеграция с API и другими сервисами VK Cloud для автоматизации процессов</p></td>
</tr>
</tbody>
</table>

## Для каких задач подходит сервис {params[number=1.2;position=prefix;anchor=gpu-about-task]}

- **Машинное обучение**: ускорение обучения и инференса глубоких нейронных сетей. Это позволяет обрабатывать большие объемы данных и сокращает время обучения моделей. Примеры: классификация изображений, обработка естественного языка, распознавание речи.

- **Высокопроизводительные вычисления (HPC)**: высокая производительность для научных исследований, моделирования и анализа данных. Примеры: моделирование физических процессов, анализ генома, прогнозирование погоды.

- **Рендеринг**: ускорение рендеринга графики, анимации и визуальных эффектов. Примеры: создание фильмов, анимация, архитектурная визуализация.

- **GPU-ускоренные вычисления**: решение задач, требующих высокой вычислительной мощности. Примеры: обработка больших данных, научные вычисления, финансовое моделирование.

- **Удаленная работа с видео и 3D-графикой**: высокая производительность для профессиональных приложений, работающих с видео и 3D-графикой. Примеры: видеомонтаж, 3D-моделирование, работа с CAD-системами.

## Шаблоны конфигураций {params[number=1.3;position=prefix;anchor=gpu-about-flavors]}

Решения Cloud GPU основаны на базе графических ускорителей NVIDIA® Tesla®.


В зависимости от бюджета и сложности задач, доступны разные варианты [шаблонов конфигураций](../../../../computing/iaas/concepts/vm/flavor#iaas-flavor) (flavors): с [выделенными GPU](#gpu-about-flavors) или на базе [технологии vGPU](#gpu-about-vgpu-flavors). Подробнее об отличиях — в [разделе о vGPU](../../../../computing/gpu/concepts/vgpu#gpu-vgpu).

### Выделенные GPU {params[number=1.3.1;position=prefix;anchor=gpu-about-flavors-model]}

Доступно подключение одного и более GPU. Весь ресурс графического ускорителя выделяется на одну ВМ.

Имя шаблона конфигурации строится следующим образом:

```plaintext
<КАТЕГОРИЯ_ВМ>-<ЧИСЛО_CPU>-<ОБЪЕМ_RAM>-<МОДЕЛЬ_GPU>-<КОЛИЧЕСТВО_GPU>
```

Суффикс `SXM4` в [названии шаблона конфигурации](../../../../computing/iaas/concepts/vm/flavor#iaas-flavor-vm-names) отображает формфактор и интерфейс подключения GPU NVIDIA.

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Модель GPU**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Конфигурация**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Параметры**</p></td>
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

### vGPU {params[number=1.3.2;position=prefix;anchor=gpu-about-vgpu-flavors]}

Доступно подключение не более одного GPU. Ресурс графического ускорителя распределяется с помощью [технологии vGPU](../../../../computing/gpu/concepts/vgpu#gpu-vgpu).

Имя шаблона конфигурации строится следующим образом:

```plaintext
<КАТЕГОРИЯ_ВМ>-<ЧИСЛО_CPU>-<ОБЪЕМ_RAM>-<МОДЕЛЬ_GPU>-<ПРОФИЛЬ_VGPU>
```

Здесь `<ПРОФИЛЬ_VGPU>` — количество VRAM в ГБ.

Для vGPU доступны только следующие конфигурации на основе графического ускорителя Tesla L4:

Для vGPU доступны только следующие конфигурации на основе графического ускорителя Tesla L4:

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Модель GPU**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Конфигурация**</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock"> **Параметры**</p></td>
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
