Use the [External Secrets Operator](/en/kubernetes/mk8s/concepts/addons-and-settings/addons#mk8s-addons-eso) add-on to set up synchronization with Kubernetes secrets that are stored in the [VK Cloud Secret Manager](/ru/security/secret-manager/concepts/about#sm-about "change-lang").

## Before you begin {params[anchor=prep]}

1. [Create](/en/kubernetes/mk8s/instructions/create-cluster/create-webui-gen-2) a Kubernetes cluster of the latest version, if not done so already.
1. [Verify](/en/kubernetes/mk8s/connect/kubectl) you can connect to the cluster via `kubectl`.
1. [Install the External Secrets Manager add-on](/en/kubernetes/mk8s/instructions/addons/advanced-installation/install-advanced-eso), if not done so already.
1. [Enable API access](/en/tools-for-using-services/api/rest-api/enable-api), if not done so already.

## 1. Create a secret in the secrets manager {params[anchor=eso-kms]}

In the VK Cloud Secret Manager, [create](/ru/security/secret-manager/instructions/manage-secret#sm-manage-create "change-lang") a secret with arbitrary keys. The examples that follow use a secret with the `external-secret` ID.

## 2. Create a Kubernetes secret {params[anchor=eso-create]}

1. Create the `external-secrets-operator` namespace, if not done so already:

   ```console
   kubectl create namespace external-secrets-operator
   ```
   
1. Create the `password.yaml` manifest that will store the password to access the VK Cloud Secret Manager:

   ```yaml
   apiVersion: v1
   kind: Secret
   metadata:
     name: password
     namespace: external-secrets-operator
   type: Opaque
   data:
     password: <PASSWORD>
   ```
   
   Here, `<PASSWORD>` is your password from the VK Cloud management console in the base64 encoding. 

1. Apply the manifest in the cluster:

   ```console
   kubectl apply -f password.yaml
   ```

## 3. Create a SecretStore {params[anchor=eso-store]}

1. [Go to](https://msk.cloud.vk.com/app/en/) your VK Cloud management console.
1. Click the username in the page header and select **Project settings**.
1. Go to the **API access** tab and keep note of the following values:

   - **Project ID**;
   - **User Domain Name**;
   - **Username**.

1. Create the `secretstore.yaml` manifest — an object of the `SecretStore` type that describes how to connect to the VK Cloud Secret Manager:

   ```yaml
   apiVersion: external-secrets.io/v1
   kind: SecretStore
   metadata:
     name: secret-store
     namespace: external-secrets-operator
   spec:
     provider:
       vk:
         projectID: <PROJECT_ID>
         url: <BASE_URL>
         auth:
           domain: <USER_DOMAIN_NAME>
           username: <USERNAME>
           password:
             key: password
             name: password
      ```

   Here:

   - `<PROJECT_ID>`, `<USER_DOMAIN_NAME>`, and `<USERNAME>` are the values from the project settings. 
   - `<BASE_URL>` is an address depending on your [region](https://cloud.vk.com/docs/en/tools-for-using-services/account/concepts/regions):
      - `https://msk.cloud.vk.com` for the Moscow region
      - `https://kz.cloud.vk.com` for the Kazakhstan region

1. Apply the manifest in the cluster:

   ```console
   kubectl apply -f secretstore.yaml
   ```

## 4. Create an ExternalSecret {params[anchor=eso-external]}
   
1. Create the `externalsecret.yaml` manifest — an object of the `ExternalSecret` type that describes what `SecretStore` to load the secret from and how to update it:

   ```yaml
   apiVersion: external-secrets.io/v1
   kind: ExternalSecret
   metadata:
     name: external-secret
     namespace: external-secrets-operator
   spec:
     refreshInterval: 5m
     secretStoreRef:
       name: secret-store
       kind: SecretStore
     target:
       name: external-secret
       creationPolicy: Owner
     data:
       - secretKey: <KEY_NAME_IN_SECRET>
         remoteRef:
           key: "<SECRET_ID>"
           property: <SECRET_KEY>
   ```   
   
   Здесь:

   - `<KEY_NAME_IN_SECRET>` is the name of the key in the Kubernetes secret. Example: `password`.
   - `<SECRET_ID>` is the ID of the secret that you [created](#eso-kms) earlier in the VK Cloud Secret Manager. Must be enclosed in double quotation marks: `""`.
   - `<SECRET_KEY>` is the key in the secret from the VK Cloud Secret Manager the value of which you want to synchronize with the Kubernetes secret.
   
   For example, the VK Cloud Secret Manager has a secret with the `external-secret` ID and the following pairs of values: `key1: value1`, `key2: value2`, `key3: value3`. If you want to set up the Kubernetes secret to synchronize the value of `value2`, use `key2` in the `property` field: 

   ```yaml
   key: external-secret
   property: key2
   ```

1. Apply the manifest in the cluster:

   ```console
   kubectl apply -f externalsecret.yaml
   ```

This will create a new object of the `Secret` type named `external-secret` in Kubernetes. The add-on will check the value of the specified field of the secret in the VK Cloud Secret Manager every five minutes. If the value changes, the add-on will automatically update it in the Kubernetes secret.

## 5. Create an ExternalSecret to synchronize all keys in the secret {params[anchor=eso-secrets-all]}

1. Create the `externalsecretall.yaml` manifest that will synchronize all pairs of values from the secret that you created in the VK Cloud Secret Manager:

   ```yaml
   apiVersion: external-secrets.io/v1
   kind: ExternalSecret
   metadata:
     name: external-secret-all
     namespace: external-secrets-operator
   spec:
     refreshInterval: 5m
     secretStoreRef:
       name: secret-store
       kind: SecretStore
     target:
       name: external-secret-all
       creationPolicy: Owner
     dataFrom:
       - extract:
           key: "<SECRET_ID>"
   ```
   
1. Apply the manifest in the cluster:

   ```console
   kubectl apply -f externalsecretall.yaml
   ```

This will create a new object of the `Secret` type named `external-secret-all` in Kubernetes. The add-on will check all values of the secret in the VK Cloud Secret Manager every five minutes. If the values change, the add-on will automatically update them in the Kubernetes secret.

## 6. Test the add-on {params[anchor=eso-check]}

1. Verify that the External Secrets Operator add-on correctly synchronizes secrets by using the command:

   ```console
   kubectl -n external-secrets-operator get secret
   ```
   
   The command output must have the `external-secret` and `external-secret-all` secrets you created earlier:
   
   ```text
   NAME                       TYPE     DATA    AGE
   external-secret            Opaque   1       ...
   external-secret-all        Opaque   2       ...
   external-secrets-webhook   Opaque   4       ...
   password                   Opaque   1       ...
   ```
 
1. Verify the secrets contain the required data:

   ```console
   kubectl -n external-secrets-operator get secret external-secret -o yaml
   kubectl -n external-secrets-operator get secret external-secret-all -o yaml
   ``` 

## Delete unused resource {params[anchor=eso-delete]}


A running cluster consumes computing resources and is charged accordingly. If you no longer need the Kubernetes resources you created to test the External Secrets Operator, delete them:

1. Delete the `external-secrets-operator` namespace and the resources associated with it:

   ```console
   kubectl delete namespace external-secrets-operator
   ```


1. [Stop](/en/kubernetes/mk8s/instructions/manage-cluster#stop) the cluster you created to use it later or [delete](/en/kubernetes/mk8s/instructions/manage-cluster#k8s-manage-cluster-delete) it permanently.
