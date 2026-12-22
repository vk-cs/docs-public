# Жылдам бастау {params[number=1;position=prefix;anchor=mlflowdeploy-quickstart]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Жылдам бастау MLflow Deploy сервисімен жұмысты бастауға және оның мүмкіндіктерімен танысуға көмектеседі.

Жылдам бастау қадамдарының барлығын орындап шыққаннан кейін, сіз MLflow Deploy инстансын жасап, оған қосылуды үйренесіз.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mlflowdeploy-quickstart-before]}

<info>



MLflow Deploy инстансы тек MLflow инстансымен бірге ғана жасалуы мүмкін.

</info>

1. Егер бұл бұрын жасалмаған болса, MLflow инстансын [жасаңыз](../../mlflow/quick-start#mlp-mlflow-quickstart-1_create_mlflow).
1. Келесіні сақтап қойыңыз:

    - MLflow инстансының атауын және ол қосылған желінің атауын;
    - MLflow инстансы әкімшісінің тіркелгі деректерін.

    Бұл деректер кейін қажет болады.

## 1. MLflow Deploy инстансын жасаңыз {params[number=1.2;position=prefix;anchor=mlflowdeploy-quickstart-1_create-instance]}

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. **ML Platform** бөліміне өтіңіз.
1. **MLflow Deploy** картасындағы **Инстанс жасау** батырмасын басыңыз.
1. **Конфигурация** қадамында MLflow Deploy инстансы қосылатын MLflow инстансын таңдаңыз.
1. Қалған параметрлерді әдепкі мәндерінде қалдырыңыз. **Келесі қадам** батырмасын басыңыз.
1. **Желіні таңдау** қадамында таңдалған MLflow инстансы қосылған желіні таңдаңыз.
1. **Инстанс жасау** батырмасын басыңыз.
1. Инстанстың жасалуын күтіңіз. Әдетте бұл 10–15 минутты алады. Инстанс жасалғаннан кейін оның сипаттамалары бар бет ашылады.

## 2. Инстансқа қосылыңыз {params[number=1.3;position=prefix;anchor=mlflowdeploy-quickstart-2_connect-instance]}

1. Жасалған инстанс үшін **DNS-аты** бағанындағы сілтемені басыңыз.
1. MLflow инстансы әкімшісінің тіркелгі деректерін пайдаланып, MLflow Deploy инстансында авторизациядан өтіңіз.

MLflow Deploy инстансының жұмыс үстелі ашылады.

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.4;position=prefix;anchor=mlflowdeploy-quickstart-delete_unused]}

MLflow Deploy инстанстары тарификацияланады. Егер инстанс енді сізге қажет болмаса, оны [жойыңыз](../instructions/manage#mlflowdeploy-instructions-manage-delete).
