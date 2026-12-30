# Вопросы и ответы {params[number=1;position=prefix;anchor=mk8s-faq]}

<details>
<summary>Как увеличить размер дисков на узлах кластера в личном кабинете?</summary>


Изменить размер диска для уже созданного worker-узла невозможно.

Чтобы увеличить доступное дисковое пространство:

1. [Создайте новую группу worker-узлов](https://cloud.vk.ru/docs/kubernetes/k8s/instructions/manage-node-group#add_group) с нужным размером диска.
1. Перенесите нагрузку на новую группу узлов. Подробнее в [официальной документации](https://kubernetes.io/docs/home/) Kubernetes.
1. Проверьте работоспособность сервисов.
1. [Удалите старую группу worker-узлов](https://cloud.vk.ru/docs/kubernetes/k8s/instructions/manage-node-group#udalit_gruppu_uzlov).
</details>

<details>
<summary>Можно ли отключить автоматическую подстановку ограничений для подов через Limit Range?</summary>


Limit Range — это политика, которая применяется при создании пода. Отключить ее нельзя, но вы можете [установить](../concepts/addons-and-settings/settings#mk8s-settings-requests-and-limits) собственные значения `requests` и `limits` в конфигурационных файлах контейнеров, входящих в под.
</details>

<details>
<summary>Есть ли возможность добавлять узлы с ОС Windows в управляемый кластер?</summary>


Добавление узлов на базе OC Windows не поддерживается.
</details>

<details>
<summary>Можно ли уменьшить размер кластера Kubernetes?</summary>


Да, можно. Для этого уменьшите количество узлов в группе через настройки кластера. Подробнее в разделе [Масштабирование узлов кластера](../instructions/scale#mk8s-instructions-scale).
</details>
