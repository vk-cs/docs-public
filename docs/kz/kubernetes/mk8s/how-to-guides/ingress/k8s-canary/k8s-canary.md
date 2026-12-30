# Canary Deployment Ingress баптауы {params[number=1;position=prefix;anchor=mk8s-k8s-canary]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Бұл мақала Kubernetes кластерін жайып орналастыруға және онда [Canary Deployment](https://kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/annotations/#canary) баптауға Nginx Ingress Annotations көмегімен көмектеседі: echo-сервер үшін Canary Deployment сценарийін орындауға және трафиктің конфигурациялық файлға сәйкес бөлінетініне көз жеткізуге мүмкіндік береді.

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-k8s-canary-prepare]}


1. [Жасаңыз](/kz/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) Kubernetes кластерін өзекті нұсқада, егер бұл әлі жасалмаған болса.
1. `kubectl` көмегімен кластерге [қосылыңыз](../../../connect/kubectl#mk8s-kubectl).
1. Тесттік қосымша жасаңыз:

   1. Жоба үшін жаңа аттар кеңістігін жасаңыз:

      ```console
      kubectl create ns echo-production
      ```

   1. Мысалы, [http-svc](https://raw.githubusercontent.com/kubernetes/ingress-nginx/master/docs/examples/http-svc.yaml) манифесі негізінде Kubernetes ресурсін жасаңыз:

   ```console
   kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/master/docs/examples/http-svc.yaml -n echo-production
   ```

## 1. Ingress ресурсін жасаңыз {params[number=1.2;position=prefix;anchor=mk8s-k8s-canary-create-ingress]}

1. `http-svc.ingress` манифест файлын келесі мазмұнмен жасаңыз:

   <details>
   <summary>http-svc.ingress</summary>


   ```yaml
    apiVersion: extensions/v1beta1
    kind: Ingress
    metadata:
      name: http-svc
      annotations:
        kubernetes.io/ingress.class: nginx
    spec:
      rules:
      - host: echo.com
        http:
          paths:
          - backend:
              serviceName: http-svc
              servicePort: 80
    ```

   
   </details>

1. Манифесті кластерде қолданыңыз:

   ```console
   kubectl apply -f http-svc.ingress -n echo-production
   ```

   Нәтижесінде қосымша жасалады және сервер `echo.com` адресінен келетін барлық сұрауларға жауап бере бастайды.

## 2. Жайып орналастырылған қосымшаның көшірмесін жасаңыз {params[number=1.3;position=prefix;anchor=mk8s-k8s-canary-create-copy-app]}

1. Қосымша үшін аттар кеңістігінің Canary-нұсқасын жасаңыз:

   ```console
   kubectl create ns echo-canary
   ```

1. Қосымшаның Canary-нұсқасын жайып орналастырыңыз:

   ```console
   kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/master/docs/examples/http-svc.yaml -n echo-canary
   ```

1. Ingress конфигурация файлының Canary-нұсқасын жасаңыз:

   <details>
   <summary>http-svc.ingress.canary</summary>


   ```yaml
   apiVersion: extensions/v1beta1
   kind: Ingress
   metadata:
     name: http-svc
     annotations:
       kubernetes.io/ingress.class: nginx
       nginx.ingress.kubernetes.io/canary: "true"
       nginx.ingress.kubernetes.io/canary-weight: "10"
   spec:
     rules:
     - host: echo.com
       http:
         paths:
         - backend:
             serviceName: http-svc
             servicePort: 80
   ```

   Кейбір параметрлердің түсіндірмесі:

   - `nginx.ingress.kubernetes.io/canary: "true"` — Kubernetes бұл Ingress-ті дербес ретінде қарастырмайды және оны негізгі Ingress-пен байланыстыра отырып, Canary ретінде белгілейді.
   - `nginx.ingress.kubernetes.io/canary-weight: "10"` — барлық сұраулардың шамамен 10%-ы Canary-ге түседі.

   
   </details>

1. Манифесті кластерде қолданыңыз:

   ```console
   kubectl apply -f http-svc.ingress.canary -n echo-canary
   ```

<!-- раскомментировать только с заменой Kubernetes Dashboard на Headlamp и заменить соответствующие шаги проверки

## 3. Трафиктің бөлінуінің жұмысқа қабілеттілігін тексеріңіз {params[number=1.4;position=prefix;anchor=mk8s-k8s-canary-check-traffic]}

1. Kubernetes Dashboard көмегімен кластерге [қосылыңыз](/kz/kubernetes/k8s/connect/k8s-dashboard#mk8s-k8s-dashboard).
1. **Namespaces** бөліміне өтіңіз.
1. **Namespace** сүзгісін `All` мәніне ауыстырыңыз.
1. Бүйірлік мәзірдің төменгі бөлігінде **Ingresses** таңдаңыз.

   Барлық қолжетімді Ingresses тізімі көрсетіледі.

1. `http-svc` үшін **Endpoints** бағанында бір IP-мекенжай көрсетілгеніне көз жеткізіңіз.
1. Орнатылған конфигурацияға сәйкес сұраулардың бөлінуін `count.rb` скриптін орындап тексеріңіз:

   <details>
   <summary>count.rb</summary>


   ```ruby
   counts = Hash.new(0)
   1000.times do
     output = \`curl -s -H "Host: echo.com" http://<внешний_ip_адрес> | grep 'pod namespace'\`
     counts[output.strip.split.last] += 1
   end
   puts counts
   ```

   
   </details>

   ```console
   ruby count.rb
   ```

Сәтті нәтиженің мысалы:

```console
{"echo-production"=>896, "echo-canary"=>104}
```
-->

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.5;position=prefix;anchor=mk8s-k8s-canary-delete]}


Жұмыс істеп тұрған кластер тарификацияланады және есептеу ресурстарын тұтынады. Егер сіз кластерді тестілеу мақсатында жасап, ол енді қажет болмаса:

- [тоқтатыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) оны кейінірек пайдалану үшін;
- [жойыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) оны біржола.

