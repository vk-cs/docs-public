# Список конфигурационных файлов image-based приложения {params[number=1;position=prefix;anchor=ibservice_files]}

Конфигурация сервиса для брокера описывается с помощью файлов формата `YAML` и `MD`. YAML-файлы должны иметь определенную структуру и параметры, которые приведены в разделах с описанием соответствующих конфигурационных файлов.

Подготовьте следующие конфигурационные файлы:

1. [Файл service.yaml](../ibservice_param#ibservice_param).
1. [Файл full_description.md](../ibservice_full_description#ibservice_full_description).
1. Файлы тарифных опций `parameters/<OPTION_NAME>.yaml` (подробнее — в разделе [plans/<PLAN_NAME>/plan.yaml](../ibopt_fill_in#IB_option_fill_in)).
1. Файлы тарифных планов [Файл plan.yaml](../ibplan#ibplan).
1. Файлы мастера конфигурации тарифного плана для каждого тарифного плана [plans/<PLAN_NAME>/display.yaml](../ib_display#ib_display).
