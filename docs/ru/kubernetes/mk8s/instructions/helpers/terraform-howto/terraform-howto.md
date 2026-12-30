# Использование Terraform {params[number=1;position=prefix;anchor=mk8s-terraform-howto]}

## Как начать пользоваться Terraform {params[number=1.1;position=prefix;anchor=mk8s-terraform-howto-begin]}

1. [Установите Terraform и настройте окружение](../../../../../tools-for-using-services/terraform/quick-start#terraform-quick-start), если это еще не сделано.
1. [Создайте](../../create-cluster/create-terraform#mk8s-create-terraform) новый кластер с одной или несколькими группами worker-узлов.
1. Управляйте созданными ресурсами с помощью Terraform.

Подробная информация о работе с сервисом Managed Containers приведена в [документации Terraform-провайдера](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs).

## Особенности использования Terraform для управления сервисом Managed Containers {params[number=1.2;position=prefix;anchor=mk8s-terraform-howto-features]}

- Некоторые операции с кластером выполняются только в [личном кабинете](../../../../../tools-for-using-services/account#tools-account). Для каждой операции в [пошаговых инструкциях](../../../instructions#mk8s-instructions) указано, можно ли ее выполнить также с помощью Terraform.

- Изменение некоторых параметров уже существующего кластера приведет к созданию **нового кластера**. В документации сервиса Managed Containers приводятся только те операции, которые можно выполнить над существующим кластером, не создавая при этом новый.

  Подробнее в [документации Terraform-провайдера](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_cluster.md#argument-reference).

- Если изменить в личном кабинете настройки кластера, который управляется с помощью Terraform, то эти изменения не будут отражены в конфигурационном файле Terraform.

  В этом случае текущая конфигурация Terraform устареет, и ее применение с помощью `terraform apply` приведет к откату сделанных настроек или даже к неработоспособности кластера.

  Чтобы снова управлять таким кластером с помощью Terraform:

  1. Обновите локальное состояние инфраструктуры (хранится в файле с расширением `.tfstate`):

     1. Выполните команду:

        ```console
        terraform apply -refresh-only
        ```

        Вам будет предложено ознакомиться с изменениями в инфраструктуре, которыми будет перезаписано локальное состояние.

     1. Если вас устраивают эти изменения, подтвердите их.

  1. Актуализируйте файл конфигурации, чтобы он соответствовал состоянию Terraform. Эта процедура подробно описана в разделе [Create configuration](https://learn.hashicorp.com/tutorials/terraform/state-import?in=terraform/state#create-configuration) документации Terraform.