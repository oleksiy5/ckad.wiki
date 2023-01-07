# ref
[ckad-remote-desktop](https://killercoda.com/kimwuestkamp/scenario/cks-cka-ckad-remote-desktop)

[k8s docs](https://kubernetes.io/docs/home/)

[kubectl reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#-em-deployment-em-)

[kubernetes-api OnePage](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.26/#configmap-v1-core)


# q1

You are tasked to create a secret and consume the secret in a pod using environment variables as follow:

Task

/1/ Create a secret named `another-secret` with a key/value pair; `key1`/`value4`

/2/ Start an nginx pod named `nginx-secret` using container image `nginx`, and add an environment variable exposing the value of the secret key `key1`,
using `COOL_VARIABLE` as the name for the environment variable inside the pod.

## a1

`kubectl create secret generic another-secret --from-literal=key1=value4`

`k get secrets -oyaml`

`k run nginx-secret --image=nginx --dry-run=client -oyaml > pod.txt`

[pod.txt](https://github.com/oleksiy5/ckad/files/10359531/pod.txt)

`k create -f pod.txt`

k exec -it nginx-secret -- printenv | grep -i cool


# q2

_setup env_

`k create ns prod`

`k -n prod create sa sa-prod`

`k -n prod create deployment app-deploy --image=nginx`

Your application’s namespace requires a specific service account to be used.

Task

Update the `app-deploy` in the `prod` namespace to run as the restricted serviceservice account. The service account has already been created in `prod` namespace.

# a2

`k -n prod get deploy`

`k -n prod get sa`

> name sa-prod

`k explain deploy.spec.template.spec | grep -i serviceAccountName`

`k -n prod edit deploy app-deploy`

> serviceAccountName: sa-prod


# q3

_setup_

[cmd.txt](https://github.com/oleksiy5/ckad/files/10365379/cmd.txt)

`sh cmd.txt`


As a Kubernetes application developer you will often find yourself needing to update a running application. 

_Task_

Please complete the following:

/1/ Update the `app-deploy` in the `prod` namespace with a `maxSurge of 5%` and a `maxUnavailable of 2%` .

/2/ Perform a rolling update of the `app-deploy`, changing the `lfccncf/nginx:1.12.2-alpine` image version to `1.13` .

/3/ Rollback the `app-deploy` to the previous version.


## a3

`k edit deploy/app-deploy`

>   strategy:                                
>     rollingUpdate:            
>       maxSurge: 5%           
>       maxUnavailable: 2% 

`k get deploy/app-deploy -oyaml | grep -C 5 -i rollingUpdate`

`k get deploy/app-deploy -oyaml | grep -C 1 -i image:`

`k set image deploy/app-deploy nginx=lfccncf/nginx:1.13`

`k get deploy/app-deploy -oyaml | grep -C 1 -i image:`

>       containers:
>       - image: lfccncf/nginx:1.13
>         imagePullPolicy: IfNotPresent

`k rollout undo deploy app-deploy`

`k get deploy/app-deploy -oyaml | grep -C 1 -i image:`

>       containers:
>       - image: lfccncf/nginx:1.12.2-alpine
>         imagePullPolicy: IfNotPresent

_help_

> Strategy

> `.spec.strategy` specifies the strategy used to replace old Pods by new ones. `.spec.strategy.type` can be `Recreate` or `RollingUpdate`. `RollingUpdate` is the default value.

> Recreate Deployment

> All existing Pods are killed before new ones are created when `.spec.strategy.type==Recreate`.

> Rolling Update Deployment

> The Deployment updates Pods in a rolling update fashion when `.spec.strategy.type==RollingUpdate`. You can specify `maxUnavailable` and `maxSurge` to control the rolling update process.

> `.spec.strategy.rollingUpdate.maxUnavailable` is an optional field that specifies the maximum number of Pods that can be unavailable during the update process. 

> `.spec.strategy.rollingUpdate.maxSurge` is an optional field that specifies the maximum number of Pods that can be created over the desired number of Pods.

..
.........................
next
https://www.dumpsolutions.com/CKAD-dumps/
