# Топтағы түйіндерді резервтеу {params[number=1;position=prefix;anchor=mk8s-autoscaling-placeholder]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>


Кластерде ресурстар таусылған кезде [автоматты масштабтау агенті (Cluster Autoscaler)](/kz/kubernetes/mk8s/concepts/cluster-autoscaler) жаңа торап жасап, оны кластерге қосады. Бұл 4–7 минутты алады, осы уақыт ішінде қолданбаңыз трафикке шамадан тыс жүктелуі мүмкін.

Масштабтау уақытын қысқарту үшін ресурстарды алдын ала бөлуді (overprovisioning) баптаңыз. Бұл жоғары басымдықтағы тапсырмаларды күту кезінде тораптарда ресурстарды резервтеуге мүмкіндік береді.

<details>
<summary>Ресурстарды алдын ала бөлу механизмі</summary>


1. Төмен басымдыққа ие [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) объектісі жасалады.
1. Тораптардағы ресурстарды пайдалана отырып, резервтік подтар автоматты түрде іске қосылады.
1. Жоғары басымдықтағы подтар пайда болған кезде, олар тораптардан төмен басымдықтағы подтарды ығыстырады.
1. Автоматты масштабтау агенті ығыстырылған төмен басымдықтағы подтарды өңдеу үшін қосымша тораптарды сұратады.
</details>


Төменде кластер конфигурациясына ресурстарды алдын ала бөлу баптауын қалай қосуға болатыны көрсетіледі. Бұл мысалда баптау бөлек файлда сипатталып, `kubectl` көмегімен қолданылады. 

<info>



Егер сіз Helm, Kustomize немесе басқа конфигурация менеджерлерін қолдансаңыз, онда әрекеттер тізбегі мен баптауларды қолдану пәрмендері өзгеше болады.

</info>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-autoscaling-placeholder-prepare]}


1. [Жасаңыз](/kz/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) Kubernetes кластерін өзекті нұсқада, егер бұл әлі жасалмаған болса.
1. Егер бұл әлі жасалмаса, `kubectl` утилитасын [орнатып, баптаңыз](../../connect/kubectl#mk8s-kubectl).
1. `kubectl` көмегімен кластерге [қосылыңыз](../../connect/kubectl#mk8s-kubectl-check-connection).
1. Масштабталатын түйіннің CPU және RAM деректерін дайындаңыз:

   1. Кластерге қосылу сессиясы ашылған терминалда мына пәрменді орындаңыз:

      ```console
      kubectl get nodes -o wide
      ```

      Жауапта кластер түйіндерінің тізімі қайтарылады. worker-түйіннің атауын сақтап қойыңыз.

   1. worker-түйіннің толық сипаттамасын алыңыз. Пәрменді орындаңыз:

      ```console
      kubectl describe node <ИМЯ_WORKER-УЗЛА>
      ```

      Жауапта түйіннің толық сипаттамасы қайтарылады. `Allocatable` параметрінен `cpu` және `memory` мәндерін табыңыз. Осы мәндерді сақтап қойыңыз. Бұл мысалда `cpu: 940m` және `memory: 1454740Ki` мәндері қолданылады.

## 1. Кластерге бос под қосуды баптаңыз {params[number=1.2;position=prefix;anchor=mk8s-autoscaling-placeholder-set]}

1. Компьютеріңізде `placeholder.yaml` файлын жасаңыз.
1. Оған мына мазмұнды қосып, сақтаңыз:

   ```yaml

   apiVersion: scheduling.k8s.io/v1
   kind: PriorityClass
   metadata:
     name: overprovisioning
   value: -10
   globalDefault: false
   description: "Priority class used by overprovisioning."

   ---
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: overprovisioning
     namespace: default
   spec:
     replicas: 1
     selector:
       matchLabels:
         run: overprovisioning
     template:
       metadata:
         labels:
           run: overprovisioning
       spec:
         priorityClassName: overprovisioning
         terminationGracePeriodSeconds: 0
         containers:
           - name: reserve-resources
             image: registry.k8s.io/pause:3.9
             resources:
               requests:
                 cpu: 940m
                 memory: 1454740Ki
               limits:
                 cpu: 940m
                 memory: 1454740Ki
   ```

   Мұнда:

   - `PriorityClass`: подтардың приоритетін анықтайды. `value: -10` қосылған подқа төмен приоритет тағайындайды. Жоғары приоритеті бар подтар қолжетімді болғанда, олар төмен приоритеті бар подтарды ығыстырып, түйіндерге орналастырылады.
   - `Deployment`: резервтік ресурстар жасайтын подтардың орналастырылуын қамтамасыз етеді.
   - `cpu`: осы параметрде `requests` және `limits` блоктары үшін бұрын алған worker-түйін шаблонының бірдей CPU мәндерін көрсетіңіз. Осы мысалда — `940m`.
   - `memory`: осы параметрде `requests` және `limits` блоктары үшін бұрын алған worker-түйін шаблонының бірдей RAM мәндерін көрсетіңіз. Осы мысалда — `1454740Ki`.

1. Терминалды ашып, `placeholder.yaml` файлын сақтаған каталогке өтіңіз.  
1. Команданы орындаңыз:

   ```console
   kubectl apply -f placeholder.yaml
   ```

   Команда сәтті орындалса, жауапта `PriorityClass` және `Deployment` жасалғанын растайтын хабарлама қайтарылады.

## 2. Баптаулардың қолданылуын тексеріңіз {params[number=1.3;position=prefix;anchor=mk8s-autoscaling-placeholder-check]}

1. VK Cloud жеке кабинетіне [өтіңіз](https://kz.cloud.vk.kz/app/).
1. Қажетті кластер орналасқан жобаны таңдаңыз.
1. **Kubernetes кластерлері → Kubernetes кластерлері** бөліміне өтіңіз.
1. Қажетті кластердің атауын басыңыз.
1. **Кластер ресурстары** қойындысына өтіңіз.
1. **Подтар** тізімін ашып, тізімде `overprovisioning` поды `Running` күйімен қосылғанына көз жеткізіңіз.

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.4;position=prefix;anchor=mk8s-autoscaling-placeholder-delete]}


Жұмыс істеп тұрған кластер тарификацияланады және есептеу ресурстарын тұтынады. Егер сіз кластерді тестілеу мақсатында жасап, ол енді қажет болмаса:

- [тоқтатыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) оны кейінірек пайдалану үшін;
- [жойыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) оны біржола.
