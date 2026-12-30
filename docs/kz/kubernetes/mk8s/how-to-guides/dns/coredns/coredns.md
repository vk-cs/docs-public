# Статикалық DNS жазбаларын қосу {params[number=1;position=prefix;anchor=mk8s-coredns]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

Домендік атау берілген IP мекенжайға үнемі шешілуі үшін, кластердің DNS сервисіне статикалық DNS жазбасын қосу қажет.

Мақалада [СoreDNS](https://coredns.io/manual/toc/) ресурсын пайдаланып, домен мен IP мекенжайды кластердің DNS сервисіне қалай қосу керектігінің мысалы көрсетілген. 

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-coredns-prepare]}


1. [Жасаңыз](/kz/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) Kubernetes кластерін өзекті нұсқада, егер бұл әлі жасалмаған болса.

   Кластер параметрлерін өз қалауыңыз бойынша таңдаңыз.

1. `kubectl` көмегімен кластерге қосыла алатыныңызға [көз жеткізіңіз](../../../connect/kubectl#mk8s-kubectl).

## 1. Хост мекенжайын CoreDNS ресурсының ConfigMap файлына қосыңыз {params[number=1.2;position=prefix;anchor=mk8s-coredns-add-address]}

1. Команданы орындаңыз:

   ```console
   kubectl edit cm coredns -n kube-system
   ```

   CoreDNS ресурсының ConfigMap файлы ашылады.
1. Төменде көрсетілгендей, домен мен IP мекенжайды ресурс сипаттамасына `.:53` блогының алдына қосыңыз:

   ```yaml
   apiVersion: v1
   data:
      Corefile: |
         myhost.com {
            hosts {
               8.8.8.8 myhost.com
               fallthrough
            }
         }
         .:53 {
            errors
            log
            health
            kubernetes cluster.local 10.254.0.0/16 10.100.0.0/16 {
               pods insecure
            }
            prometheus :9153
            forward . /etc/resolv.conf
            cache 30
         }
   ```

   Мұнда:

   - `8.8.8.8` — қосылатын доменнің IP мекенжайы.
   - `myhost.com` — хосттың домендік атауы.
   - `fallthrough` — егер домен ағымдағы аймақта табылмаса, сұрауды келесі плагиндерде өңдеуді жалғастыруға мүмкіндік беретін параметр.

   CoreDNS конфигурацияны 1-2 минут ішінде автоматты түрде қайта жүктейді. Өзгерістердің қолданылғанын күтіңіз.

## 2. Конфигурацияның қолданылуын тексеріңіз {params[number=1.3;position=prefix;anchor=mk8s-coredns-config-check]}

1. Уақытша под жасаңыз:

   ```console
   kubectl run -it --rm dns-test --image=busybox:1.28 --restart=Never -- nslookup myhost.com
   ```

   Күтілетін шығыс:

   ```console
   Server:    10.254.0.10
   Address 1: 10.254.0.10 kube-dns.kube-system.svc.cluster.local

   Name:      myhost.com
   Address 1: 8.8.8.8
   ```

1. Егер жауапта `myhost.com` хосты үшін басқа IP мекенжай қайтарылса:

   1. Барлық CoreDNS подтарын қайта іске қосыңыз:

      ```console
      kubectl rollout restart daemonset/coredns -n kube-system
      ```

      DaemonSet контроллері оларды өзгертілген конфигурация бойынша қайта жасайды.

   1. DNS-ті тексеру үшін уақытша подты қайта жасаңыз:

      ```console
      kubectl run -it --rm dns-test --image=busybox:1.28 --restart=Never -- nslookup myhost.com
      ```

## Пайдаланылмайтын ресурстарды жойыңыз {params[number=1.4;position=prefix;anchor=mk8s-coredns-delete]}


Жұмыс істеп тұрған кластер тарификацияланады және есептеу ресурстарын тұтынады. Егер сіз кластерді тестілеу мақсатында жасап, ол енді қажет болмаса:

- [тоқтатыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) оны кейінірек пайдалану үшін;
- [жойыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) оны біржола.

