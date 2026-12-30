# Подключение к веб-интерфейсам аддонов {params[number=1;position=prefix;anchor=k8s-addons-ui]}

У некоторых [аддонов](../../concepts/addons-and-settings/addons#k8s-addons), которые можно [установить](../../instructions/addons/manage-addons#k8s-manage-addons) в кластер, есть веб-интерфейс. Способ подключения к веб-интерфейсу зависит от IP-адреса кластера:

- Если кластеру назначен внешний IP-адрес, то можно подключиться с любого хоста, имеющего доступ в интернет.
- Если кластеру назначен только внутренний IP-адрес, то можно подключиться только с хоста в VK Cloud — виртуальной машины, которая находится в той же подсети, что и кластер.

Для подключения на хосте должен быть установлен браузер.

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=k8s-addons-ui-before-work]}

1. На хосте, с которого планируется подключаться к веб-интерфейсу аддона, [убедитесь](../kubectl#k8s-kubectl-check-connection), что вы можете подключаться к кластеру с помощью `kubectl`.

1. На этом же хосте установите `kauthproxy`, если утилита еще не установлена:

   1. Загрузите архив нужной версии со [страницы релизов](https://github.com/int128/kauthproxy/releases):

      - для Linux: `kauthproxy_linux_....zip`;
      - для macOS: `kauthproxy_darwin_....zip`;
      - для Windows: `kauthproxy_windows_....zip`.

   1. Распакуйте архив.

   1. Поместите исполняемый файл в директорию, которая содержится в переменной окружения `PATH`, например:

      - для Linux и macOS: в `/usr/local/bin`;
      - для Windows: в `C:\`.

## Подключение к веб-интерфейсу аддона {params[number=1.2;position=prefix;anchor=k8s-addons-ui-web-ui]}

<tabs>
<tablist>
<tab>Jaeger</tab>
<tab>Kiali</tab>
<tab>Kube Prometheus Stack (Grafana)</tab>
</tablist>
<tabpanel>



1. [Убедитесь](../../instructions/addons/manage-addons#k8s-manage-addons-view), что аддон `jaeger` [установлен](../../instructions/addons/advanced-installation/install-advanced-jaeger#k8s-install-advanced-jaeger) в кластере.
1. На хосте в отдельной сессии терминала выполните команду:

   ```console
   kauthproxy -n jaeger http://jaeger-query.svc
   ```

   Если при добавлении аддона были выбраны имя сервиса, отличное от `jaeger`, или пространство имен, отличное от `jaeger`, скорректируйте команду.

   Откроется браузер, и вы будете направлены в веб-интерфейс Query UI. Веб-интерфейс доступен только по HTTP.

   <warn>

   
   Не закрывайте эту сессию терминала, иначе доступ к веб-интерфейсу пропадет.
   

   </warn>

</tabpanel>
<tabpanel>



Kiali — веб-интерфейс для работы с Istio. Чтобы подключиться к нему:

1. [Убедитесь](../../instructions/addons/manage-addons#k8s-manage-addons-view), что аддон `kiali` [установлен](../../instructions/addons/advanced-installation/install-advanced-kiali#k8s-install-advanced-kiali) в кластере.
1. На хосте в отдельной сессии терминала выполните команду:

   ```console
   kauthproxy -n istio-system https://kiali.svc
   ```

   Если при добавлении аддона были выбраны имя сервиса, отличное от `kiali`, или пространство имен, отличное от `istio-system`, скорректируйте команду.

   Откроется браузер, и вы будете направлены в веб-интерфейс Kiali. Подробнее о работе с Kiali в [официальной документации](https://kiali.io/docs/features/).

   <warn>

   
   Не закрывайте эту сессию терминала, иначе доступ к веб-интерфейсу Kiali пропадет.
   

   </warn>

</tabpanel>
<tabpanel>



В состав аддона Kube Prometheus Stack входит [Grafana](https://grafana.com/) — инструмент для визуализации метрик и состояния кластера. Чтобы подключиться к нему: 

1. [Убедитесь](../../instructions/addons/manage-addons#k8s-manage-addons-view), что аддон `kube-prometheus-stack` [установлен](../../instructions/addons/advanced-installation/install-advanced-monitoring#k8s-install-advanced-monitoring) в кластере.
1. На хосте в отдельной сессии терминала выполните команду:
   
   ```console
   kubectl -n <ПРОСТРАНСТВО_ИМЕН> port-forward service/kube-prometheus-stack-grafana 8001:80
   ``` 
   Здесь `<ПРОСТРАНСТВО_ИМЕН>` — название пространства имен, куда установлен аддон.
1. Откройте в браузере адрес http://127.0.0.1:8001.

</tabpanel>
</tabs>