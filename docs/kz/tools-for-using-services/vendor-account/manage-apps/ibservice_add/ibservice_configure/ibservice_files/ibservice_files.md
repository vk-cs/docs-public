# Суретке негізделген қолданбаның конфигурациялық файлдарының тізімі {params[number=1;position=prefix;anchor=ibservice_files]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Брокерге арналған сервис конфигурациясы `YAML` және `MD` форматындағы файлдар арқылы сипатталады. YAML-файлдар белгілі бір құрылымға және сәйкес конфигурациялық файлдарды сипаттайтын бөлімдерде келтірілген параметрлерге ие болуы тиіс.

Келесі конфигурациялық файлдарды дайындаңыз:

1. [service.yaml файлы](../ibservice_param#ibservice_param).
1. [Файл full_description.md](../ibservice_full_description#ibservice_full_description).
1. Тарифтік опциялар файлдары `parameters/<OPTION_NAME>.yaml` (көбірек білу үшін — [plans/<PLAN_NAME>/plan.yaml](../ibopt_fill_in#IB_option_fill_in) бөлімінде).
1. Тарифтік жоспарлар файлдары [plan.yaml файлы](../ibplan#ibplan).
1. Әр тарифтік жоспар үшін тарифтік жоспарды конфигурациялау шеберінің файлдары [plans/<PLAN_NAME>/display.yaml](../ib_display#ib_display).