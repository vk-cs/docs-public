# Jaeger пайдалану {params[number=1;position=prefix;anchor=mk8s-jaeger]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Kubernetes кластерлеріндегі [Jaeger](https://www.jaegertracing.io/) аддонының жұмысын [HotROD](https://github.com/jaegertracing/jaeger/tree/main/examples/hotrod) пайдалану мысалында зерттеңіз — Jaeger үшін ресми демо-қосымша. HotROD бірнеше микросервистерден тұрады, олардың көмегімен сіз [OpenTelemetry SDK](https://opentelemetry.io/) арқылы Jaeger-де сұраулар трассировкаларын генерациялап, көре аласыз.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-jaeger-prepare]}


1. [Жасаңыз](/kz/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) Kubernetes кластерін өзекті нұсқада, егер бұл әлі жасалмаған болса.
1. Егер бұл әлі жасалмаған болса, [`kubectl` орнатып, баптаңыз](../../connect/kubectl#mk8s-kubectl).
1. `kubectl` көмегімен кластерге [қосылыңыз](../../connect/kubectl#mk8s-kubectl-check-connection).
1. Егер бұл әлі жасалмаған болса, [Jaeger аддонын орнатыңыз](../../instructions/addons/advanced-installation/install-advanced-jaeger#mk8s-install-advanced-jaeger).

## 1. HotROD үшін қосымша жасаңыз {params[number=1.2;position=prefix;anchor=mk8s-jaeger-app]}

1. `example-hotrod` сынақ қосымшасының ресурстары орналасатын `example-hotrod` атаулар кеңістігін жасаңыз:

   ```console
   kubectl create ns example-hotrod
   ```

1. `example-hotrod` қосымшасы үшін манифест файлын және қосымшаға қатынау үшін сервисті жасаңыз.

   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: example-hotrod
     namespace: example-hotrod
   spec:
     replicas: 1
     selector:
       matchLabels:
         app: example-hotrod
     template:
       metadata:
         labels:
           app: example-hotrod
      spec:
        containers:
          - name: hotrod
            image: jaegertracing/example-hotrod:latest
            ports:
              - containerPort: 8080
            env:
              - name: OTEL_EXPORTER_OTLP_ENDPOINT
                value: "http://jaeger-collector.jaeger.svc.cluster.local:4317"
              - name: OTEL_EXPORTER_OTLP_PROTOCOL
                value: "grpc"
              - name: OTEL_SERVICE_NAME
                value: "hotrod"
   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: example-hotrod
     namespace: example-hotrod
   spec:
     selector:
       app: example-hotrod
     ports: 
       - name: http 
         port: 8080 
         targetPort: 8080

   ```

   Мұнда:

    - `OTEL_EXPORTER_OTLP_ENDPOINT` — [OTLP](https://opentelemetry.io/docs/specs/otlp/) форматында қосымшаның телеметрия деректерін (трассировкалар, метрикалар, логтар) жіберуге арналған эндпоинт. Jaeger бэкендіне қосылу үшін пайдаланылады.
    - `OTEL_EXPORTER_OTLP_PROTOCOL` — деректерді беру протоколы, әдепкі бойынша `grpc`.

   Осы параметрлер туралы толығырақ [OpenTelemetry ресми құжаттамасында](https://opentelemetry.io/docs/languages/sdk-configuration/otlp-exporter/).

1. Барлық қажетті ресурстарды жасау үшін құрылған манифесті кластерде қолданыңыз:

   ```console
   kubectl apply -f example-hotrod.yaml
   ```

Осы манифест жұмысының нәтижесінде `example-hotrod` қосымшасы бар pod іске қосылады, ол сервистер арасындағы HTTP-сұрауларды симуляциялайды, трассировкаларды автоматты түрде генерациялайды және оларды OTLP арқылы Jaeger-ге жібереді.

## 2. Жүктемені генерациялаңыз және сұраулар трассировкаларын алыңыз {params[number=1.3;position=prefix;anchor=mk8s-jaeger-check]}

1. `port-forward` арқылы HotROD қосымшасының веб-интерфейсін іске қосыңыз:

   ```console
   kubectl -n example-hotrod port-forward svc/example-hotrod 8080:8080
   ```

   Kubernetes сіздің жергілікті компьютеріңіз бен кластердегі `example-hotrod` сервисі арасында қосылым жасайды.

1. Браузерде HotROD веб-интерфейсіне өтіңіз:

   ```console
   http://localhost:8080
   ```

1. HotROD веб-интерфейсіндегі кез келген әрекет батырмасын басыңыз. Бұл Jaeger-ге автоматты түрде жіберілетін сұраулар тізбегі мен трассировкаларды генерациялайды.

1. `port-forward` арқылы трассировкаларды көруге арналған Jaeger веб-интерфейсі Query UI-ді іске қосыңыз:

   ```console
   kubectl -n jaeger port-forward svc/jaeger-query 8000:80
   ```

1. Браузерде Query UI интерфейсіне өтіп, генерацияланған трассировкаларды қараңыз:

   ```console
   http://localhost:8000
   ```

   Мұнда мыналар қолжетімді болады:

    - барлық трассировкалар тізімі;
    - сұрауды орындау ұзақтығы;
    - спандар (spans);
    - қателер мен тайм-ауттар.

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.4;position=prefix;anchor=mk8s-jaeger-delete]}

Жұмыс істеп тұрған кластер тарификацияланады және есептеу ресурстарын тұтынады. Егер Jaeger аддонының жұмысын тексеру үшін жасалған Kubernetes ресурстары сізге енді қажет болмаса, оларды жойыңыз:

1. `example-hotrod` атаулар кеңістігін және онымен байланысты ресурстарды жойыңыз:

   ```console
   kubectl delete ns example-hotrod
   ```


1. [Тоқтатыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) жасалған кластерді, оны кейінірек пайдалану үшін, немесе [жойыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) оны біржола.

