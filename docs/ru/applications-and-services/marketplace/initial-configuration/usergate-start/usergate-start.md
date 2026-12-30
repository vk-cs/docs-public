# Развертывание UserGate NGFW {params[number=1;position=prefix;anchor=marketplace-usergate-start]}

Вы можете настроить файервол нового поколения для защиты инфраструктуры от сетевых атак с помощью сервиса UserGate NGFW. Возможности сервиса:

- защита от атак;
- управление трафиком;
- аутентификация пользователей;
- блокировка вредоносного содержимого при просмотре внешних ресурсов интернета.

<details>
<summary>Рекомендуемые технические характеристики сервера для сервиса</summary>


<img src="./assets/usergate_vm_recommendation_table.png" alt="Рекомендуемые технические характеристики для сервиса" class="pp-img--align-left pp-img-noBorder" />

Чтобы создать ВМ, у которой более 24 CPU, обратитесь в [техническую поддержку](/ru/contacts).
</details>

Данная инструкция поможет развернуть сервис UserGate NGFW на ВМ в VK Cloud, подключиться к консоли UserGate NGFW и добавить новую сеть через консоль сервиса.

Используя сервис UserGate NGFW, вы соглашаетесь с лицензионными соглашениями сервисов [Marketplace](../../../../start/legal/offer/private-special-conditions/policy-marketplace) и [UserGate](https://www.usergate.com/ru/usergate-eula).

<warn>


UserGate NGFW предоставляется по модели BYOL (Bring Your Own Licence): самостоятельно приобретите [лицензию](https://www.usergate.com/ru/purchase) на использование сервиса.

</warn>

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=marketplace-usergate-start-prepare-step]}

1. [Зарегистрируйтесь](../../../../intro/onboarding/account/create-account#onboarding-create-account) в VK Cloud.
1. [Создайте](../../../../networks/vnet/instructions/net#vnet-net-add) сеть с доступом в интернет, если она не была создана ранее.
1. В [настройках подсети](../../../../networks/vnet/instructions/net#vnet-net-subnet-edit), где будет размещена ВМ с развернутым сервисом, отключите опцию **Приватный DNS**.
1. [Разверните](../../../../applications-and-services/marketplace/instructions/pr-instance-add#marketplace-pr-instance-add) сервис UserGate NGFW:

   - Выберите ранее созданные сеть с доступом в интернет и подсеть.
   - Остальные параметры выберите на свое усмотрение.

   После завершения установки на почту придет одноразовая ссылка на логин и пароль. Запишите их. Сервис будет развернут по адресу вида `https://<ВНЕШНИЙ_IP-АДРЕС_ВМ>:8001` (консоль UserGate).

1. (Опционально) Настройте промежуточный сервер (jump host) для ВМ сервиса, чтобы повысить безопасность работы.

## 1. Добавьте сеть в сервис {params[number=1.2;position=prefix;anchor=marketplace-usergate-start-add-check]}

<info>


По умолчанию UserGate NGFW создается с единственной сетью для подключения к MGMT-порту.

</info>

1. Перейдите в консоль UserGate напрямую по IP виртуальной машины или через промежуточный сервер.
1. На шаге выбора языка укажите **Русский**.
1. На шаге выбора часового пояса укажите **Europe/Moscow**.
1. Прочитайте и примите условия [лицензионного соглашения](https://www.usergate.com/ru/usergate-eula).
1. На шаге установки первого узла укажите логин и пароль, полученные после развертывания сервиса.
1. Нажмите кнопку **Старт**.

   Откроется дашборд консоли UserGate.

1. Перейдите в раздел **Настройки** → **Сеть** → **Интерфейсы**. Убедитесь, что в группе **Текущий узел** один сетевой адаптер (сеть, выбранная на этапе развертывания сервиса).
1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. Перейдите в раздел **Облачные вычисления** → **Виртуальные машины**.
1. Откройте страницу ВМ сервиса (обычно `<ID>usergate`), нажав на ее имя в списке.
1. Перейдите на вкладку **Сети**.
1. [Подключите](../../../../computing/iaas/instructions/vm/vm-add-net#iaas-vm-add-net-connect) нужную сеть к ВМ.
1. Перезагрузите ВМ [средствами VK Cloud](../../../../computing/iaas/instructions/vm/vm-manage#iaas-vm-manage-start-stop-restart) или через [консоль UserGate](https://docs.usergate.com/upravlenie-ustrojstvom_84.html#Операции_с_сервером).

## 2. Проверьте наличие добавленной сети {params[number=1.3;position=prefix;anchor=marketplace-usergate-start-check-net]}

1. Перейдите в консоль UserGate напрямую по IP виртуальной машины или через промежуточный сервер.
1. Перейдите в раздел **Настройки** → **Сеть** → **Интерфейсы**.
1. Убедитесь, что в группе **Текущий узел** появился новый сетевой адаптер. Он будет неактивным.

Для расширенной конфигурации сервиса используйте официальную инструкцию [UserGate NGFW](https://docs.usergate.com/usergate-7x-11).

<info>


Рекомендации по работе с сервисом:

- При настройке сетевого интерфейса используйте статическую адресацию: IP-адрес должен совпадать с адресом, назначенным для порта ВМ. Посмотреть адрес можно на странице ВМ на вкладке **Сети**.
- Если вы подключаетесь к [внешней сети](../../../../networks/vnet/concepts/net-types#vnet-net-types-external-net), настройте вручную IP-адреса в консоли UserGate. Воспользуйтесь реквизитами сети из раздела **Виртуальные сети** → **Сети**.

</info>

## Удалите неиспользуемые ресурсы {params[number=1.4;position=prefix;anchor=marketplace-usergate-start-delete]}

Работающая инфраструктура сервиса потребляет вычислительные ресурсы. Если она вам больше не нужна:

- [Удалите](../../../../applications-and-services/marketplace/instructions/pr-instance-manage#marketplace-pr-instance-manage-delete) инстанс сервиса UserGate NGFW.
- [Удалите](../../../../networks/vnet/instructions/net#vnet-net-delete) сеть, используемую для сервиса.
- [Удалите](../../../../networks/vnet/instructions/ip/floating-ip#vnet-floating-ip-delete) Floating IP-адрес, созданный во время развертывания сервиса.
