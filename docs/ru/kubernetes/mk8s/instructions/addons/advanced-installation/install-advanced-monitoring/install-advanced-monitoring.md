# Kube Prometheus Stack {params[number=1;position=prefix;anchor=mk8s-install-advanced-monitoring]}

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=mk8s-install-advanced-monitoring-prep]}


1. Ознакомьтесь с [системными требованиями](../../../../concepts/addons-and-settings/addons#k8s-addons-available) аддона, чтобы убедиться, что у вас достаточно ресурсов для его установки.

1. (Опционально) [Выполните ручное масштабирование](../../../scale#k8s-instructions-scale-vertical-worker-nodes) групп worker-узлов или [настройте автоматическое масштабирование](../../../scale#k8s-instructions-scale-horizontal-autoscaling-worker-nodes).

## Установка аддона {params[number=1.2;position=prefix;anchor=mk8s-install-advanced-monitoring-install]}

Для аддона [Kube Prometheus Stack](../../../../concepts/addons-and-settings/addons#mk8s-addons-kube-prometheus-stack) доступно [несколько вариантов установки](../../../../concepts/addons-and-settings/addons#mk8s-addons-install-features).

<tabs>
<tablist>
<tab>Стандартная установка</tab>
<tab>Установка на выделенные worker-узлы</tab>
<tab>Быстрая установка</tab>
</tablist>
<tabpanel>



1. Установите аддон:

   <tabs>
   <tablist>
   <tab>Личный кабинет</tab>
   </tablist>
   <tabpanel>
   
   

   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](../../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
   1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
   1. Нажмите на имя нужного кластера.
   1. Перейдите на вкладку **Аддоны**.
   1. Нажмите кнопку **Установить** на карточке аддона `kube-prometheus-stack` и нажмите кнопку **Установить аддон**.
   1. (Опционально) Отредактируйте:

      - название приложения;
      - название пространства имен, куда будет установлен аддон;
      - [код настройки аддона](#mk8s-install-advanced-monitoring-edit-code) (например, для установки временного пароля веб-интерфейса Grafana).

        <warn>

        
        Некорректно заданный код настройки может привести к ошибкам при установке или неработоспособности аддона.
        

        </warn>

   1. Нажмите кнопку **Установить аддон**.

      Начнется установка аддона в кластер. Этот процесс может занять длительное время.

   
   
   </tabpanel>
   </tabs>


1. (Опционально) [Измените размер диска Prometheus](#mk8s-install-advanced-monitoring-disk-change).
1. (Опционально) [Получите пароль для Grafana из секрета Kubernetes](#mk8s-install-advanced-monitoring-get-password).
1. (Опционально) [Подключитесь к веб-интерфейсу Grafana](../../../../connect/addons-ui#mk8s-addons-ui-web-ui), входящему в состав аддона Kube Prometheus Stack.

</tabpanel>
<tabpanel>



1. Подготовьте выделенную группу worker-узлов для установки аддона, если это еще не сделано:

   <tabs>
   <tablist>
   <tab>Личный кабинет</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](../../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
   1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
   1. Найдите в списке нужный кластер.

   1. Убедитесь, что в кластере есть выделенная группа worker-узлов, на которых будут размещаться аддоны.

      Если такой группы нет — [добавьте ее](../../../manage-node-group#mk8s-manage-node-group-add-group).

   1. [Задайте](../../../manage-node-group#mk8s-manage-node-group-labels-taints) для этой группы узлов, если это еще не сделано:

      - **Метку (label)**: ключ `addonNodes`, значение `dedicated`.
      - **Ограничение (taint)**: эффект `NoSchedule`, ключ `addonNodes`, значение `dedicated`.

   
   
   </tabpanel>
   </tabs>

1. Установите аддон:

   <tabs>
   <tablist>
   <tab>Личный кабинет</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](../../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
   1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
   1. Нажмите на имя нужного кластера.
   1. Перейдите на вкладку **Аддоны**.
   1. Нажмите кнопку **Установить** на карточке аддона `kube-prometheus-stack` и нажмите кнопку **Установить аддон**.
   1. (Опционально) Отредактируйте:

      - название приложения;
      - название пространства имен, куда будет установлен аддон;
      - [код настройки аддона](#mk8s-install-advanced-monitoring-edit-code) (например, для установки временного пароля веб-интерфейса Grafana).

   1. Задайте нужные исключения (tolerations) и селекторы узлов (nodeSelector) в коде настройки аддона:

      <tabs>
      <tablist>
      <tab>Исключения</tab>
      <tab>Селекторы узлов</tab>
      </tablist>
      <tabpanel>
      
      
            
      ```yaml
      tolerations:
        - key: "addonNodes"
          operator: "Equal"
          value: "dedicated"
          effect: "NoSchedule"
      ```

      Задайте это исключение для полей:

      - `grafana.tolerations`;
      - `alertmanager.alertmanagerSpec.tolerations`;
      - `prometheusOperator.tolerations`;
      - `prometheusOperator.admissionWebhooks.patch.tolerations`;
      - `prometheus.prometheusSpec.tolerations`;
      - `kube-state-metrics.tolerations`.

      
      
      </tabpanel>
      <tabpanel>
      
      
      
      ```yaml
      nodeSelector:
        addonNodes: dedicated
      ```

      Задайте этот селектор для полей:

      - `grafana.nodeSelector`;
      - `alertmanager.alertmanagerSpec.nodeSelector`;
      - `prometheusOperator.nodeSelector`;
      - `prometheusOperator.admissionWebhooks.patch.nodeSelector`;
      - `prometheus.prometheusSpec.nodeSelector`;
      - `kube-state-metrics.nodeSelector`.

      
      
      </tabpanel>
      </tabs>

      <warn>

      
      Некорректно заданный код настройки может привести к ошибкам при установке или неработоспособности аддона.
      

      </warn>

   1. Нажмите кнопку **Установить аддон**.

      Начнется установка аддона в кластер. Этот процесс может занять длительное время.

   
   
   </tabpanel>
   </tabs>


1. (Опционально) [Измените размер диска Prometheus](#mk8s-install-advanced-monitoring-disk-change).
1. (Опционально) [Получите пароль для Grafana из секрета Kubernetes](#mk8s-install-advanced-monitoring-get-password).
1. (Опционально) [Подключитесь к веб-интерфейсу Grafana](../../../../connect/addons-ui#mk8s-addons-ui-web-ui), входящему в состав аддона Kube Prometheus Stack.

</tabpanel>
<tabpanel>



<info>


При быстрой установке код настройки аддона не редактируется. Будет создан секрет Kubernetes, содержащий постоянный пароль для входа в веб-интерфейс Grafana.

Если это вам не подходит, выполните **стандартную установку** или **установку на выделенные worker-узлы**.

</info>

1. Установите аддон:

   <tabs>
   <tablist>
   <tab>Личный кабинет</tab>
   </tablist>
   <tabpanel>
   
   
      
   1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
   1. [Выберите проект](../../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
   1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
   1. Нажмите на имя нужного кластера.
   1. Перейдите на вкладку **Аддоны**.
   1. Нажмите кнопку **Установить** на карточке аддона `kube-prometheus-stack` и нажмите кнопку **Установить аддон**.
   1. (Опционально) Отредактируйте:

      - название приложения;
      - название пространства имен, куда будет установлен аддон;

   1. Нажмите кнопку **Установить аддон**.

      Начнется установка аддона в кластер. Этот процесс может занять длительное время.

   
   
   </tabpanel>
   </tabs>


1. (Опционально) [Измените размер диска Prometheus](#mk8s-install-advanced-monitoring-disk-change).
1. (Опционально) [Получите пароль для Grafana из секрета Kubernetes](#mk8s-install-advanced-monitoring-get-password).
1. (Опционально) [Подключитесь к веб-интерфейсу Grafana](../../../../connect/addons-ui#mk8s-addons-ui-web-ui), входящему в состав аддона Kube Prometheus Stack.

</tabpanel>
</tabs>

## Редактирование кода настройки аддона при установке {params[number=1.3;position=prefix;anchor=mk8s-install-advanced-monitoring-edit-code]}

Редактирование кода аддона применимо для стандартной установки и установки на выделенные worker-узлы. Полный код настройки аддона вместе с описанием полей доступен на [GitHub](https://github.com/prometheus-community/helm-charts/blob/main/charts/kube-prometheus-stack/values.yaml).

### Установка временного пароля для веб-интерфейса Grafana {params[number=1.3.1;position=prefix;anchor=mk8s-install-advanced-monitoring-temp-password]}

При установке аддона с параметрами по умолчанию будет создан секрет Kubernetes, содержащий постоянный пароль для входа в веб-интерфейс Grafana.

Также при установке аддона можно указать временный пароль пользователя. В этом случае первый вход в веб-интерфейс Grafana выполняется в этим паролем, затем будет предложено его сменить. Для этого измените значение поля в коде настройки аддона:

```yaml
grafana:
  adminPassword: "<ВРЕМЕННЫЙ_ПАРОЛЬ>"
```

Значение этого поля действует только при установке аддона. Если изменить его у уже установленного аддона, секрет Kubernetes обновится, но пароль для входа в Grafana не изменится: пользователь `admin` хранится в базе Grafana на PVC и не перезаписывается при обновлении. В этом случае пароль из секрета может не подойти для входа.

Чтобы сменить пароль на уже установленном аддоне, [задайте](#mk8s-install-advanced-monitoring-reset-password) новый пароль с помощью команды сброса или [переустановите](#mk8s-install-advanced-monitoring-reinstall) аддон с удалением PVC Grafana.

После редактирования кода [продолжите установку аддона](#mk8s-install-advanced-monitoring-install).

## Дополнительные действия с аддоном {params[number=1.4;position=prefix;anchor=mk8s-install-advanced-monitoring-additional]}

### Изменение размера диска Prometheus {params[number=1.4.1;position=prefix;anchor=mk8s-install-advanced-monitoring-disk-change]}

На диске Prometheus хранятся данные мониторинга кластера. Если для них недостаточно места, или вы хотите увеличить производительность диска Prometheus, увеличьте размер диска.

<tabs>
<tablist>
<tab>Личный кабинет</tab>
</tablist>
<tabpanel>



1. [Перейдите](https://msk.cloud.vk.ru/app/) в личный кабинет VK Cloud.
1. [Выберите проект](../../../../../../tools-for-using-services/account/instructions/project-settings/manage#tools-account-project-select), где находится нужный кластер.
1. Перейдите в раздел **Кластеры Kubernetes → Кластеры Kubernetes**.
1. Нажмите на имя нужного кластера.
1. Перейдите на вкладку **Аддоны**.
1. Нажмите ![](../../../../../../assets/more-icon.svg "inline") для аддона `kube-prometheus-stack` и выберите пункт **Изменить размер диска Prometheus**.
1. Задайте нужный размер диска. Операция работает только в сторону увеличения.
1. Нажмите кнопку **Подтвердить**.

</tabpanel>
</tabs>

### Получение пароля для Grafana из секрета Kubernetes {params[number=1.4.2;position=prefix;anchor=mk8s-install-advanced-monitoring-get-password]}

Если аддон был установлен без указания временного пароля, значение пароля для входа в веб-интерфейс Grafana можно получить из секрета Kubernetes. Если после установки аддона значение `grafana.adminPassword` изменялось, пароль в секрете может не совпадать с паролем для входа в Grafana.

<tabs>
<tablist>
<tab>Headlamp</tab>
<tab>kubectl</tab>
</tablist>
<tabpanel>



1. [Подключитесь к кластеру](../../../../connect/headlamp#mk8s-headlamp) с помощью Headlamp, если он установлен.
1. Перейдите в раздел меню **Конфигурация → Секреты**.
1. Найдите в списке секрет Grafana и нажмите на его имя. 

   Секрет находится в пространстве имен, в котором установлен аддон (по умолчанию — `prometheus-monitoring`). Его имя формируется на основе названия приложения: `<НАЗВАНИЕ_ПРИЛОЖЕНИЯ>-grafana`. Если аддон был установлен через личный кабинет и название приложения было сгенерировано автоматически, имя секрета будет иметь вид `addon-<ХЕШ>-grafana`.

1. В блоке **Данные** нажмите на иконку глаза. 
   
   Будет отображен пароль.

</tabpanel>
<tabpanel>



1. [Убедитесь](../../../../connect/kubectl#mk8s-kubectl-check-connection), что вы можете подключиться к кластеру с помощью `kubectl`.

1. Узнайте имя секрета Grafana:

   ```console
   kubectl -n <ПРОСТРАНСТВО_ИМЕН> get secret -l app.kubernetes.io/name=grafana
   ```

   Здесь `<ПРОСТРАНСТВО_ИМЕН>` — пространство имен, в котором установлен аддон. По умолчанию — `prometheus-monitoring`.

   В выводе команды будет имя секрета Grafana. Оно формируется на основе названия приложения, например `myapp-grafana`. Если аддон был установлен через личный кабинет и название приложения было сгенерировано автоматически, имя будет иметь вид `addon-a0b1c2d3f4-grafana`.

1. Получите пароль для входа в Grafana из секрета Kubernetes:

   <tabs>
   <tablist>
   <tab>Windows (PowerShell)</tab>
   <tab>Linux (bash)/macOS (zsh)</tab>
   </tablist>
   <tabpanel>
   
   
      
   ```console
   $ENCODED = kubectl -n <ПРОСТРАНСТВО_ИМЕН> get secret <ИМЯ_СЕКРЕТА_GRAFANA> -o jsonpath='{.data.admin-password}'; `
   [System.Text.Encoding]::Utf8.GetString([System.Convert]::FromBase64String($ENCODED)) | Write-Output
   ```

   
   
   </tabpanel>
   <tabpanel>
   
   
   
   ```console
   kubectl -n <ПРОСТРАНСТВО_ИМЕН> get secret <ИМЯ_СЕКРЕТА_GRAFANA> -o jsonpath='{.data.admin-password}' | base64 --decode
   ```

   
   
   </tabpanel>
   </tabs>

   Здесь:

   - `<ПРОСТРАНСТВО_ИМЕН>` — пространство имен, в котором установлен аддон.
   - `<ИМЯ_СЕКРЕТА_GRAFANA>` — имя секрета из вывода предыдущей команды.

</tabpanel>
</tabs>

### Сброс пароля для Grafana {params[number=1.4.3;position=prefix;anchor=mk8s-install-advanced-monitoring-reset-password]}

Если пароль для входа в веб-интерфейс Grafana утерян или не подходит (например, пароль в секрете Kubernetes не совпадает с фактическим), вы можете задать новый пароль.

1. Получите имя пода Grafana:

   ```console
   kubectl -n <ПРОСТРАНСТВО_ИМЕН> get pod -l app.kubernetes.io/name=grafana
   ```

   Здесь `<ПРОСТРАНСТВО_ИМЕН>` — пространство имен, в котором установлен аддон. По умолчанию — `prometheus-monitoring`.

1. Сбросьте пароль, выполнив команду внутри пода Grafana:

   ```console
   kubectl -n <ПРОСТРАНСТВО_ИМЕН> exec <ИМЯ_ПОДА_GRAFANA> -- sh -c "grafana cli --debug admin reset-admin-password <НОВЫЙ_ПАРОЛЬ>"
   ```

   Здесь:

   - `<ПРОСТРАНСТВО_ИМЕН>` — пространство имен, в котором установлен аддон.
   - `<ИМЯ_ПОДА_GRAFANA>` — имя пода из вывода предыдущей команды.
   - `<НОВЫЙ_ПАРОЛЬ>` — новый пароль для входа в Grafana.

   Если пароль успешно сброшен, в выводе команды будет сообщение `Admin password changed successfully ✔`.

### Переустановка аддона с удалением PVC Grafana {params[number=1.4.4;position=prefix;anchor=mk8s-install-advanced-monitoring-reinstall]}

Этот способ позволяет задать пароль Grafana через поле `grafana.adminPassword` в коде настройки аддона.

<warn>


Вместе с PVC Grafana будут удалены данные, которые хранятся в базе Grafana: пользовательские дашборды, источники данных и другие настройки, внесенные через веб-интерфейс.

</warn>

1. [Удалите аддон](../../manage-addons#mk8s-manage-addons-delete) `kube-prometheus-stack`.
1. Проверьте, остался ли PVC Grafana:

   ```console
   kubectl -n <ПРОСТРАНСТВО_ИМЕН> get pvc -l app.kubernetes.io/name=grafana
   ```

   Здесь `<ПРОСТРАНСТВО_ИМЕН>` — пространство имен, в котором был установлен аддон. По умолчанию — `prometheus-monitoring`.

1. Если PVC остался, удалите его:

   ```console
   kubectl -n <ПРОСТРАНСТВО_ИМЕН> delete pvc <ИМЯ_PVC_GRAFANA>
   ```

   Здесь:

   - `<ПРОСТРАНСТВО_ИМЕН>` — пространство имен, в котором был установлен аддон.
   - `<ИМЯ_PVC_GRAFANA>` — имя PVC из вывода предыдущей команды.

1. Установите аддон заново и [задайте нужный пароль](#mk8s-install-advanced-monitoring-temp-password) в коде настройки.