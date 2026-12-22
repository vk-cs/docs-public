# Автоматты масштабтау агентінің журналдарын қарау {params[number=1;position=prefix;anchor=mk8s-autoscaler-logs]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Kubernetes кластерінің](../../concepts/cluster-autoscaler#mk8s-cluster-autoscaler) [автоматты масштабтау агенті](../../concepts/cluster-autoscaler#mk8s-cluster-autoscaler) (Cluster Autoscaler) кластердің worker-түйіндеріне түсетін жүктемені бақылайды және қажет болған жағдайда олардың санын азайтады немесе арттырады. Ақауларды диагностикалау үшін [автоматты масштабтау](../../concepts/scale#mk8s-scale-autoscaling) журналдарын қарай аласыз.

Автоматты масштабтау агенті және онымен жұмыс істеу туралы толығырақ Cluster Autoscaler-дің [ресми құжаттамасында](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/FAQ.md). 

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-autoscaler-logs-prepare]}


1. [Жасаңыз](/kz/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) Kubernetes кластерін өзекті нұсқада, егер бұл әлі жасалмаған болса.
1. Егер бұл әлі жасалмаса, `kubectl` утилитасын [орнатып, баптаңыз](../../connect/kubectl#mk8s-kubectl).
1. `kubectl` көмегімен кластерге [қосылыңыз](../../connect/kubectl#mk8s-kubectl-check-connection).

## 1. Автоматты масштабтау агенті подының атын анықтаңыз {params[number=1.2;position=prefix;anchor=mk8s-autoscaler-logs-review]}

Автоматты масштабтау агенті подының атауы, әдетте, `cluster-autoscaler` деп басталады. Оны анықтау үшін тәсілдердің бірін пайдаланыңыз:

<tabs>
<tablist>
<tab>Жеке кабинет</tab>
<tab>kubectl</tab>
</tablist>
<tabpanel>



VK Cloud жеке кабинетінен кластер подтарының тізімін [қараңыз](../../instructions/manage-resources#mk8s-manage-resources-view-resources).

</tabpanel>
<tabpanel>



`kube-system` кеңістігіндегі подтар тізімін мына пәрменнің көмегімен қараңыз:

```console
   kubectl get pods -n kube-system | grep cluster-autoscaler
```

</tabpanel>
</tabs>

## 2. Автоматты масштабтау агенті подының журналдарын қараңыз {params[number=1.3;position=prefix;anchor=mk8s-autoscaler-logs-autoscaling-agent]}

Пәрменді орындаңыз: 

```console
kubectl logs <ИМЯ_ПОДА> -n kube-system
```

Журналдарды нақты уақыт режимінде бақылау үшін под атауының алдына `-f` опциясын қосыңыз:

```console
kubectl logs -f <ИМЯ_ПОДА> -n kube-system
```

## 3. Кластер оқиғаларын қараңыз {params[number=1.4;position=prefix;anchor=mk8s-autoscaler-logs-cluster-events]}

1. Кластерде болып жатқан оқиғалар туралы ақпаратты алыңыз:

   ```console
   kubectl get events -n kube-system
   ```

1. Оқиғаларды автоматты масштабтау агенті подының атауы бойынша сүзіңіз (әдетте под атауында `cluster-autoscaler` болады):

   ```console
   kubectl get events -n kube-system | grep cluster-autoscaler
   ```

Оқиғалармен жұмыс істеу туралы толығырақ Kubernetes-тің [ресми құжаттамасында](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_events/).

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.5;position=prefix;anchor=mk8s-autoscaler-logs-delete]}


Жұмыс істеп тұрған кластер тарификацияланады және есептеу ресурстарын тұтынады. Егер сіз кластерді тестілеу мақсатында жасап, ол енді қажет болмаса:

- [тоқтатыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) оны кейінірек пайдалану үшін;
- [жойыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) оны біржола.

