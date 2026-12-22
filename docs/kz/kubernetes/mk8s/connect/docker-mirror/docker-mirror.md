# Docker айнасын баптау {params[number=1;position=prefix;anchor=mk8s-docker-mirror]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

<warn>



Docker Hub үшін үшінші тарап айналарын абайлап пайдаланыңыз. Айна иелері жүктеу кезінде образдың мазмұнын ауыстыра алады.

VK Cloud командасы hub.docker.com үшін ресми айнаны ұсыну бағытында жұмыс істеп жатыр.

</warn>

Docker Hub-ты баптау үшін:

<tabs>
<tablist>
<tab>Docker Registry аддонымен бірге жеке реестр</tab>
<tab>Managed Containers үшін Daemonset</tab>
</tablist>
<tabpanel>



  1. Егер бұл әлі жасалмаса, Docker Registry [аддонын орнатыңыз](../../../k8s/instructions/addons/advanced-installation/install-advanced-registry#mk8s-install-advanced-registry).
  1. Қажетті образды жергілікті компьютерге жүктеп алыңыз. Ол үшін команданы орындаңыз:

      ```console
      docker pull mirror.gcr.io/<имя_образа>
      ```

  1. Жүктеп алынған образды жеке репозиторийге [жүктеңіз](../../../mk8s/quick-start#mk8s-quick-start-upload-to-registry).

  

</tabpanel>
<tabpanel>



  Айна [CRI-O](https://cri-o.io/) конфигурациясында кластердің жұмысшы тораптарында пайдаланылады. Ол үшін келесі манифесті кластерде [`kubectl` көмегімен](../kubectl#mk8s-kubectl) немесе [жеке кабинетте](../../instructions/manage-resources#mk8s-manage-resources) қолданыңыз:

  ```yaml

  ---
  apiVersion: v1
  kind: ConfigMap
  metadata:
    name: vkcs-mirror
    namespace: kube-system
  data:
    100-vkcs-mirrors.conf: |
      [[registry]]
      location = "docker.io"
      insecure = false
      blocked = false
      mirror-by-digest-only = false
      prefix = ""

      [[registry.mirror]]
      location = "mirror.gcr.io"
  ---
  apiVersion: apps/v1
  kind: DaemonSet
  metadata:
    name: vkcs-mirror-ds
    namespace: kube-system
    labels:
      k8s-app: vkcs-mirror-ds
      kubernetes.io/name: "VKCS-Mirror-DS"
  spec:
    selector:
      matchLabels:
        k8s-app: vkcs-mirror-ds
    template:
      metadata:
        labels:
          k8s-app: vkcs-mirror-ds
      spec:
        hostPID: true
        affinity:
          nodeAffinity:
            requiredDuringSchedulingIgnoredDuringExecution:
              nodeSelectorTerms:
              - matchExpressions:
                - key: mcs.mail.ru/mcs-nodepool
                  operator: Exists
        priorityClassName: system-node-critical
        containers:
        - name: vkcs-mirror-installer
          image: registry.infra.mail.ru:5010/busybox:1.31.1
          securityContext:
            privileged: true
            runAsUser: 0
          command:
          - /bin/sh
          - -c
          - |
            cp /tmp/100-vkcs-mirrors.conf /etc/containers
            CRIO_BIN=/usr/bin/crio
            if kill -s SIGHUP "$(pgrep $CRIO_BIN)"; then
              printf '[%s]\tReload:%s\n' "$(date -uIs)" "$CRIO_BIN update config"
            else
              fail "$CRIO_BIN not a valid bin for get pid (\$CRIO_BIN)"
            fi
            sleep 10000000000
          volumeMounts:
          - name: vkcs-mirror
            mountPath: /tmp/
          - mountPath: /etc/containers
            name: registries-conf-d
          resources:
            requests:
              cpu: 50m
              memory: 50Mi
            limits:
              memory: 256Mi
        dnsPolicy: Default
        terminationGracePeriodSeconds: 30
        volumes:
          - name: vkcs-mirror
            configMap:
              name: vkcs-mirror
          - hostPath:
              path: /etc/containers/registries.conf.d
              type: Directory
            name: registries-conf-d
  ```

  

</tabpanel>
</tabs>
