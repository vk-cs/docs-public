# Terraform пайдалану {params[number=1;position=prefix;anchor=mk8s-terraform-howto]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

## Terraform пайдалануды қалай бастау керек {params[number=1.1;position=prefix;anchor=mk8s-terraform-howto-begin]}

1. [Terraform орнатып, ортаны баптаңыз](../../../../../tools-for-using-services/terraform/quick-start), егер бұл әлі жасалмаса.
1. [Бір немесе бірнеше worker-түйіндер топтары бар](../../create-cluster/create-terraform#mk8s-create-terraform) жаңа кластер [құрыңыз](../../create-cluster/create-terraform#mk8s-create-terraform).
1. Жасалған ресурстарды Terraform көмегімен басқарыңыз.

Managed Containers сервисімен жұмыс туралы толық ақпарат [Terraform провайдерінің құжаттамасында](https://github.com/vk-cs/terraform-provider-vkcs/tree/master/docs) келтірілген.

## Managed Containers сервисін басқару үшін Terraform пайдаланудың ерекшеліктері {params[number=1.2;position=prefix;anchor=mk8s-terraform-howto-features]}

- Кластермен кейбір операциялар тек [жеке кабинетте](../../../../../tools-for-using-services/account#tools-account) орындалады. Әр операция үшін [қадамдық нұсқаулықтарда](../../../instructions#mk8s-instructions) оны Terraform көмегімен де орындауға болатыны көрсетілген.

- Бар кластердің кейбір параметрлерін өзгерту **жаңа кластердің** жасалуына әкеледі. Managed Containers сервисінің құжаттамасында жаңа кластер құрмай, бар кластерге орындауға болатын операциялар ғана келтірілген.

  Толығырақ [Terraform провайдерінің құжаттамасында](https://github.com/vk-cs/terraform-provider-vkcs/blob/master/docs/resources/kubernetes_cluster.md#argument-reference).

- Егер Terraform көмегімен басқарылатын кластердің баптауларын жеке кабинетте өзгертсеңіз, бұл өзгерістер Terraform конфигурация файлында көрсетілмейді.

  Бұл жағдайда ағымдағы Terraform конфигурациясы ескіреді, ал оны `terraform apply` көмегімен қолдану жасалған баптаулардың кері қайтарылуына немесе тіпті кластердің жұмысқа жарамсыз болуына әкеледі.

  Мұндай кластерді қайтадан Terraform көмегімен басқару үшін:

  1. Инфрақұрылымның жергілікті күйін жаңартыңыз (ол `.tfstate` кеңейтімі бар файлда сақталады):

     1. Команданы орындаңыз:

        ```console
        terraform apply -refresh-only
        ```

        Сізге жергілікті күй үстінен қайта жазылатын инфрақұрылымдағы өзгерістермен танысу ұсынылады.

     1. Егер бұл өзгерістер сізге сәйкес келсе, оларды растаңыз.

  1. Terraform күйіне сәйкес келуі үшін конфигурация файлын өзектілендіріңіз. Бұл процедура Terraform құжаттамасындағы [Create configuration](https://learn.hashicorp.com/tutorials/terraform/state-import?in=terraform/state#create-configuration) бөлімінде толық сипатталған.
