# vGPU: Виртуализация GPU {params[number=1;position=prefix;anchor=gpu-vgpu]}

Технология *vGPU* позволяет гипервизору использовать специальный драйвер, чтобы распределять ресурсы физического GPU между несколькими ВМ, которые поддерживают [Cloud GPU](../../../../computing/gpu/concepts/about#gpu-about).

Эта технология будет полезна для пользователей, которым не требуется полный ресурс физического GPU.

## Сравнение c физическими GPU {params[number=1.1;position=prefix;anchor=gpu-vgpu-comparison]}

<table class="tableblock frame-all grid-all stretch">
<colgroup>
<col style="width: 20%;">
<col style="width: 40%;">
<col style="width: 40%;">
</colgroup>
<thead>
<tr>
<th class="tableblock halign-left valign-top">Характеристика</th>
<th class="tableblock halign-left valign-top">Физический GPU</th>
<th class="tableblock halign-left valign-top">vGPU</th>
</tr>
</thead>
<tbody>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Гибкость и экономия</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Оплачивается полный ресурс физического GPU, нельзя уменьшить стоимость такой конфигурации за счет ограничения доступной мощности</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Есть конфигурации с меньшей стоимостью за счет частичного выделения ресурса физического GPU, позже эту конфигурацию можно поменять</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступная доля GPU на одной ВМ</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100% от общего ресурса физического GPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">До 100%, выделяется динамически согласно внутренним политикам распределения ресурсов физического GPU</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Доступная VRAM</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">100% от общего количества памяти физического GPU</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">До 100%, в зависимости от выбранного [профиля](#gpu-vgpu-profiles)</p></td>
</tr>
<tr>
<td class="tableblock halign-left valign-top"><p class="tableblock">Необходимые настройки ОС</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Достаточно установки графического драйвера</p></td>
<td class="tableblock halign-left valign-top"><p class="tableblock">Помимо установки драйвера, необходимо настроить ОС для работы с [сервером лицензирования](#gpu-vgpu-licensing)</p></td>
</tr>
</tbody>
</table>

## Профили {params[number=1.2;position=prefix;anchor=gpu-vgpu-profiles]}

Помимо стандартных характеристик (CPU, RAM и др.), в названии [шаблонов конфигураций ВМ с vGPU](../../../../computing/gpu/concepts/about#gpu-about-vgpu-flavors) также указывается *профиль vGPU*.

Профиль vGPU состоит из двух частей:

- Тип профиля — определяет, для каких задач будет использоваться GPU. Представляет собой букву латинского алфавита. В Cloud GPU используются универсальные профили серии Q. Они подходят для любых задач, в которых используется GPU, например для рендеринга интерфейсов приложений и сложных 3D проектов или для сложных вычислений (AI, ML, HPC) на базе CUDA.
- Количество видеопамяти (VRAM) — представляет собой число ГБ, которое доступно в рамках профиля.

Например, профиль vGPU с 2 ГБ VRAM будет называться `2Q`.

## Лицензирование {params[number=1.3;position=prefix;anchor=gpu-vgpu-licensing]}

Для работы vGPU требуется лицензия NVIDIA® vGPU Software. Cloud GPU использует лицензию NVIDIA® vGPU Virtual Workstation, созданную специально для профилей серии Q.

Проверка лицензии в VK Cloud выполняется через локальный NVIDIA® License Server. В зависимости от используемого образа ОС может потребоваться дополнительная настройка:

- Образ от VK Cloud: дополнительные действия не требуются, сервер лицензирования уже настроен.
- Собственный образ: необходима установка драйвера vGPU и настройка работы токена лицензирования. Воспользуйтесь инструкцией [для Windows](../../instructions/driver-install/vgpu-windows#gpu-instructions-driver-install-vgpu-windows) или [для Linux](../../instructions/driver-install/vgpu-linux#gpu-instructions-driver-install-vgpu-linux).

При неудачной проверке ВМ работает в пробном режиме до 20 минут.

