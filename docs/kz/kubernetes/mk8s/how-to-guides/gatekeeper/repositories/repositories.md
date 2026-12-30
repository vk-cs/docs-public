# Рұқсат етілген репозиторийлерді баптау {params[number=1;position=prefix;anchor=mk8s-repositories]}



<info>


Жасанды интеллект көмегімен аударылған мақала.

</info>

[Gatekeeper](../../../reference/gatekeeper#mk8s-gatekeeper) көмегімен образдарды жүктеу үшін тек рұқсат етілген репозиторийлерді пайдалануды талап ететін шектеуді орнатуға болады. Мысалы, бұл шектеу компания саясаттары образдарды тек сенімді репозиторийлерден жүктеуді талап етсе, кластер операторлары тексерілмеген көзден сенімсіз қолданбаны кездейсоқ іске қоспауы үшін пайдалы болуы мүмкін.

Gatekeeper жұмысын көрсету үшін мыналар жасалады:

* Шектеу үлгісі және оған сәйкес келетін шектеу. Ол образдарды тек Docker Hub репозиторийінен жүктеуге рұқсат береді.
* Шектеудің жұмысын тексеруге арналған бірнеше Kubernetes ресурсы.

<info>



VK Cloud Kubernetes кластерлерінің 1.23 және одан жоғары нұсқаларында қажетті [қауіпсіздік саясатын](../../../concepts/security-policies#mk8s-security-policies-allowed-repos) жеке кабинет арқылы [жасауға](../../../instructions/manage-security#mk8s-manage-security-add-policy) болады.

Бұл жағдайда Gatekeeper ресурстарымен тікелей жұмыс істеу міндетті емес.

</info>

## Дайындық қадамдары {params[number=1.1;position=prefix;anchor=mk8s-repositories-prepare]}


1. [Жасаңыз](/kz/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2#mk8s-create-webui-gen-2) Kubernetes кластерін өзекті нұсқада, егер бұл әлі жасалмаған болса.

   Кластер параметрлерін өз қалауыңыз бойынша таңдаңыз.

1. [`kubectl` көмегімен кластерге қосыла алатыныңызға көз жеткізіңіз](../../../connect/kubectl#mk8s-kubectl).

## Репозиторийлерді тексеретін шектеуді жасаңыз {params[number=1.2;position=prefix;anchor=mk8s-repositories-create-constraint]}

1. Шектеу үлгісін жасаңыз:

   1. Шектеу үлгісінің манифесін жасаңыз.

      [Осы файлдың мазмұнын](https://github.com/open-policy-agent/gatekeeper-library/blob/master/library/general/allowedrepos/template.yaml) пайдаланыңыз. Бұл — образдардың тек сенімді репозиторийлерден жүктелетінін тексеретін [Gatekeeper кітапханасындағы](https://github.com/open-policy-agent/gatekeeper-library) дайын `K8sAllowedRepos` үлгісі.

   1. Үлгі манифесі негізінде шектеу үлгісін жасаңыз:

      ```yaml
      kubectl apply -f template.yaml
      ```

1. Шектеу жасаңыз:

   1. Бұрын жасалған үлгі негізінде шектеу манифесін жасаңыз:

      <details>
      <summary>constraint.yaml</summary>


      ```yaml
      apiVersion: constraints.gatekeeper.sh/v1beta1
      kind: K8sAllowedRepos
      metadata:
        name: require-docker-hub
      spec:
        match:
          kinds:
            - apiGroups: [""]
              kinds: ["Pod"]
          namespaces:
            - "default"
        parameters:
          repos:
            - "docker.io/"
      ```

      
      </details>

   1. Шектеу манифесі негізінде шектеуді жасаңыз:

      ```yaml
      kubectl apply -f constraint.yaml
      ```

1. Келесі команданы орындап, шектеу үлгісі мен шектеу сәтті жасалғанына көз жеткізіңіз:

   ```yaml
   kubectl get constraints,constrainttemplates
   ```

   Ұқсас ақпарат көрсетілуі керек:

   ```text
   NAME                                                          ENFORCEMENT-ACTION TOTAL-VIOLATIONS
   k8sallowedrepos.constraints.gatekeeper.sh/require-docker-hub  ...                ...

   NAME                                                          AGE
   constrainttemplate.templates.gatekeeper.sh/k8sallowedrepos    ...
   ```

1. Бірнеше pod жасап көру арқылы шектеудің жұмысын тексеріңіз:

   <tabs>
   <tablist>
   <tab>Шектеуге сай келетін pod</tab>
   <tab>Шектеуге сай келмейтін pod</tab>
   </tablist>
   <tabpanel>
   
   

   1. Pod үшін манифест жасаңыз:

      <details>
      <summary>example-allowed.yaml</summary>


      ```yaml
      apiVersion: v1
      kind: Pod
      metadata:
        name: allowed-pod
      spec:
        containers:
          - name: nginx
            image: docker.io/jitesoft/nginx:latest
      ```

      
      </details>

   1. Манифес негізінде pod жасап көріңіз:

      ```yaml
      kubectl apply -f example-allowed.yaml
      ```

      Операция сәтті аяқталуы керек.

   1. Келесі команданы орындап, pod сәтті жасалғанына көз жеткізіңіз:

      ```yaml
      kubectl get pod allowed-pod
      ```

      Ұқсас ақпарат көрсетілуі керек:

      ```text
      NAME          READY   STATUS    RESTARTS   AGE
      allowed-pod   1/1     Running   ...        ...
      ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   1. Pod үшін манифест жасаңыз:

      <details>
      <summary>example-disallowed.yaml</summary>


      ```yaml
      apiVersion: v1
      kind: Pod
      metadata:
        name: disallowed-pod
      spec:
        containers:
          - name: nginx
            image: quay.io/jitesoft/nginx:latest
      ```

      
      </details>

   1. Манифес негізінде pod жасап көріңіз:

      ```yaml
      kubectl apply -f example-disallowed.yaml
      ```

      Операция қателікпен аяқталуы керек:

      ```text
      Error from server (Forbidden): error when creating "example-disallowed.yaml": admission webhook "validation.gatekeeper.sh" denied the request: [require-docker-hub] container <nginx> has an invalid image repo <quay.io/jitesoft/nginx:latest>, allowed repos are ["docker.io/"]
      ```

   1. Келесі команданы орындап, pod жасалмағанына көз жеткізіңіз:

      ```yaml
      kubectl get pod disallowed-pod
      ```

      Ұқсас ақпарат көрсетілуі керек:

      ```text
      Error from server (NotFound): pods "disallowed-pod" not found
      ```

   
   
   </tabpanel>
   </tabs>

## Қолданылмайтын ресурстарды жойыңыз {params[number=1.3;position=prefix;anchor=mk8s-repositories-delete]}

Жұмыс істеп тұрған кластер тарифтеледі және есептеу ресурстарын тұтынады. Егер шектеудің жұмысын тексеру үшін жасалған Kubernetes ресурстары енді қажет болмаса, оларды жойыңыз:

1. Жасалған `allowed-pod` pod-ын, шектеу үлгісін және шектеудің өзін жойыңыз:

   <tabs>
   <tablist>
   <tab>Linux/macOS</tab>
   <tab>Windows</tab>
   </tablist>
   <tabpanel>
   
   

   ```console
   kubectl delete pod allowed-pod
   kubectl delete k8sallowedrepos.constraints.gatekeeper.sh/require-docker-hub
   kubectl delete constrainttemplate.templates.gatekeeper.sh/k8sallowedrepos

   ```

   
   
   </tabpanel>
   <tabpanel>
   
   

   ```console
   kubectl delete pod allowed-pod; `
   kubectl delete k8sallowedrepos.constraints.gatekeeper.sh/require-docker-hub; `
   kubectl delete constrainttemplate.templates.gatekeeper.sh/k8sallowedrepos
   ```

   
   
   </tabpanel>
   </tabs>


1. [Тоқтатыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-stop) жасалған кластерді, оны кейінірек пайдалану үшін, немесе [жойыңыз](/kz/kubernetes/mk8s/instructions/manage-cluster#mk8s-manage-cluster-delete) оны біржола.

