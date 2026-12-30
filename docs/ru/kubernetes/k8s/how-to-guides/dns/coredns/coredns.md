# Добавление статических DNS-записей {params[number=1;position=prefix;anchor=k8s-coredns]}

Чтобы доменное имя постоянно разрешалось в заданный IP-адрес, необходимо добавить статическую DNS-запись в DNS-сервис кластера.

В статье показан пример, как добавить домен и IP-адрес в DNS-сервис кластера, используя ресурс [СoreDNS](https://coredns.io/manual/toc/). 

## Подготовительные шаги {params[number=1.1;position=prefix;anchor=k8s-coredns-prepare]}



1. [Создайте](/ru/kubernetes/k8s/instructions/create-cluster/create-webui#k8s-create-webui) кластер Kubernetes актуальной версии, если это еще не сделано.


   Параметры кластера выберите на свое усмотрение.

1. [Убедитесь](../../../connect/kubectl#k8s-kubectl), что вы можете подключиться к кластеру с помощью `kubectl`.

## 1. Добавьте адрес хоста в ConfigMap ресурса CoreDNS {params[number=1.2;position=prefix;anchor=k8s-coredns-add-address]}

1. Выполните команду:

   ```console
   kubectl edit cm coredns -n kube-system
   ```

   Откроется ConfigMap ресурса CoreDNS.
1. Добавьте домен и IP-адрес в описание ресурса до блока `.:53`, как показано ниже:
  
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

   Здесь:

   - `8.8.8.8` — IP-адрес добавляемого домена.
   - `myhost.com` — доменное имя хоста.
   - `fallthrough` — параметр, который разрешает продолжить обработку запроса в следующих плагинах, если домен не найден в текущей зоне.

   CoreDNS перезагрузит конфигурацию автоматически в течение 1-2 минут. Дождитесь применения изменений.

## 2. Проверьте применение конфигурации {params[number=1.3;position=prefix;anchor=k8s-coredns-config-check]}

1. Создайте временный под:

   ```console
   kubectl run -it --rm dns-test --image=busybox:1.28 --restart=Never -- nslookup myhost.com
   ```

   Ожидаемый вывод:

   ```console
   Server:    10.254.0.10
   Address 1: 10.254.0.10 kube-dns.kube-system.svc.cluster.local

   Name:      myhost.com
   Address 1: 8.8.8.8
   ```
   
1. Если в ответе возвращается другой IP-адрес для хоста `myhost.com`:

   1. Перезапустите все поды CoreDNS:

      ```console
      kubectl rollout restart daemonset/coredns -n kube-system
      ```

      Контроллер DaemonSet создаст их заново по измененной конфигурации.

   1. Повторите создание временного пода для проверки DNS:
   
      ```console
      kubectl run -it --rm dns-test --image=busybox:1.28 --restart=Never -- nslookup myhost.com
      ```

## Удалите неиспользуемые ресурсы {params[number=1.4;position=prefix;anchor=k8s-coredns-delete]}


Работающий кластер тарифицируется и потребляет вычислительные ресурсы. Если вы создали кластер в тестовых целях и он вам больше не нужен:

- [остановите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) его, чтобы воспользоваться им позже;
- [удалите](/ru/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) его навсегда.